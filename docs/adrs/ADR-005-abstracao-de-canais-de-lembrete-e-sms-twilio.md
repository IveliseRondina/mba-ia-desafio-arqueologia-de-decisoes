# ADR-005: Abstração de canais de lembrete (CanalLembrete) e adoção de SMS via Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - depends on [ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis.md)
  - amended by [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)

## Contexto

Em março de 2020, seis clínicas relataram à CEO Helena Duarte que os pacientes não liam os lembretes por e-mail; a Odonto Vila Mariana registrou aumento da taxa de faltas para 22% em fevereiro. As clínicas passaram a pedir envio por SMS e, idealmente, WhatsApp.

## Opções consideradas

1. **Manter apenas e-mail, melhorando texto e horários (ex.: 24h e 2h antes)**
   - Descartada porque o problema era baixa taxa de abertura de e-mail pelos pacientes, não o texto ou horário.
2. **Integrar WhatsApp oficial imediatamente**
   - Descartada em 2020 por ser considerada burocrática naquele momento, embora prevista como evolução futura.
3. **Adotar SMS via provedor externo (Twilio) atrás de uma interface de canal (`CanalLembrete`)**
   - Escolhida por oferecer API simples com número brasileiro, rápida implantação e extensibilidade para futuros canais (como WhatsApp).

## Decisão

Desacoplar o job `EnviarLembreteAgendamento` do mecanismo concreto de envio por meio da interface `App\Lembretes\CanalLembrete`, configurável via `config/lembretes.php` e `.env`:

- O envio por e-mail tornou-se uma implementação (`EmailCanal`, posteriormente removida em `5b4aca3`).
- Foi implementada a integração com a API do Twilio (`App\Lembretes\Canais\SmsTwilio`) para envio de SMS, inicialmente selecionada globalmente via variável de ambiente (e complementada por `LogCanal` em desenvolvimento em `8e6ba6a`).

Esta arquitetura foi posteriormente emendada em 2023 pela [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md), que adicionou WhatsApp como canal principal em uma cadeia de fallback sobre a mesma interface `CanalLembrete`.

## Consequências

### Positivas

- Viabilizou a entrada rápida de lembretes por SMS para atacar o índice de faltas das clínicas.
- A abstração `CanalLembrete` pagou-se em 2023 ao permitir adicionar WhatsApp e fallback sem reescrever o job de envio.
- Facilitou testes automatizados e execução local via `LogCanal`.

### Negativas

- Custo variável por mensagem enviada (cobrança por SMS no Twilio).
- Dependência de API externa (instabilidades do Twilio exigiram ajustes posteriores de timeout e retry nos jobs).
- Na configuração inicial, o canal era global via `.env`, sem escolha individual por clínica.

## Evidências

- **Commits:**
  - `850b301` (2020-03-10) — `interface de canal pros lembretes`
  - `8aad430` (2020-03-12) — `canal de sms (twilio)`
  - `ecca671` (2020-03-16) — `config dos lembretes no env`
  - `8e6ba6a` (2020-07-08) — `canal log pros lembretes em dev`
- **Arquivos no repositório:**
  - `app/Lembretes/CanalLembrete.php`
  - `app/Lembretes/Canais/SmsTwilio.php`
  - `app/Lembretes/Canais/LogCanal.php`
  - `config/lembretes.php`
  - `app/Jobs/EnviarLembreteAgendamento.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (mensagens de 2020-03-10 a 2020-03-16)
  - `contexto/slack/geral.md` (confirmação em 2023-09-12 de que "a interface de 2020 se pagou")
