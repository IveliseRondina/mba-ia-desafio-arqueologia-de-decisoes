# ADR-004: Processamento assíncrono de lembretes com filas no Redis e worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12

## Contexto

No MVP de 2019, os lembretes de consulta eram enviados de forma síncrona pelo comando `php artisan lembretes:enviar` (`2187466`), agendado a cada 10 minutos no cron. Com apenas três clínicas, o comando rodava em cerca de 20 segundos.

Em fevereiro de 2020, com o crescimento da base e lentidão do SMTP da VPS no período da tarde, a execução do comando passou a levar 14 minutos. Como o cron disparava uma nova instância a cada 10 minutos, duas execuções concorriam pelos mesmos agendamentos, fazendo pacientes receberem o mesmo lembrete duas ou três vezes (reclamação recorrente da Clínica Movimento).

## Opções consideradas

1. **Apenas `withoutOverlapping()` no agendador, mantendo envio síncrono**
   - Descartada como solução definitiva porque apenas pula a execução seguinte e atrasa os lembretes, sem resolver o tempo de processamento.
2. **Fila do Laravel com driver `database` (tabela `jobs` no PostgreSQL)**
   - Descartada porque o polling e os locks constantes do worker sobrecarregariam o PostgreSQL (já pressionado na VPS à tarde), além da ambiguidade sobre em qual schema a tabela `jobs` ficaria na arquitetura multi-schema da época.
3. **Fila do Laravel com Amazon SQS**
   - Descartada porque a Horalis ainda rodava em VPS própria e o time não queria abrir conta na AWS apenas para mensageria naquele momento.
4. **Fila do Laravel com Redis e contêiner de worker dedicado**
   - Escolhida por ser leve, nativa no Laravel e desacoplar o agendamento do envio efetivo.

## Decisão

Substituir o envio síncrono por processamento assíncrono com Redis e worker dedicado:

- O comando `lembretes:enviar` foi renomeado para `lembretes:enfileirar`, passando apenas a selecionar agendamentos elegíveis e despachar jobs (`EnviarLembreteAgendamento`), protegido por `withoutOverlapping()` no `app/Console/Kernel.php`.
- Os jobs são enfileirados na fila dedicada `notificacoes` (separada da `default`) e consumidos por um processo/contêiner `worker` exclusivo.
- Foi adicionada tabela `failed_jobs` para rastreamento e reprocessamento de falhas, além de um lock em cache por agendamento (`lembretes:enfileirado:{id}`) para evitar enfileiramento duplicado caso o worker atrase.

## Consequências

### Positivas

- O tempo de execução do comando agendado caiu de 14 minutos para cerca de 3 segundos.
- Eliminação das reclamações de lembretes duplicados.
- Resiliência operacional: falhas de envio ficam isoladas em jobs que podem ser retentados (como ocorreu no reprocessamento com `queue:retry` durante o incidente de 2022-04-12).
- A introdução do Redis abriu caminho para posteriormente hospedar sessões e cache compartilhados ([ADR-009](ADR-009-externalizacao-de-estado-anexos-s3-e-sessoes-redis.md)).

### Negativas

- Novo componente de infraestrutura (Redis) e processo adicional (worker) para operar, monitorar e reiniciar em deploys.
- Necessidade de calibrar parâmetros operacionais de `timeout`, `tries`, `backoff` e `retry_after` para evitar reexecução prematura em instabilidades de provedores externos (ajustado posteriormente em `83763e2`).

## Evidências

- **Commits:**
  - `e4cf1d5` (2020-02-12) — `redis e worker no docker-compose`
  - `2fb26b9` (2020-02-13) — `job de envio do lembrete`
  - `d79772d` (2020-02-17) — `lembretes:enviar vira lembretes:enfileirar`
  - `6252025` (2020-02-19) — `tabela de failed jobs`
  - `8142e75` (2020-02-27) — `evita lembrete duplicado na fila`
- **Arquivos no repositório:**
  - `app/Console/Commands/EnfileirarLembretes.php`
  - `app/Jobs/EnviarLembreteAgendamento.php`
  - `app/Console/Kernel.php`
  - `config/queue.php`
  - `docker-compose.yml`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (mensagens de 2020-02-11 a 2020-02-18)
  - `docs/postmortems/2022-04-12-deploy-travado.md` (seção "O que funcionou", confirmando reprocessamento via Redis)
