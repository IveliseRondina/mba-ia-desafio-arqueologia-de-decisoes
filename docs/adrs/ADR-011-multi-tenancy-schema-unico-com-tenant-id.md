# ADR-011: Migração de multi-tenancy para schema único com tenant_id e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relações:**
  - supersedes [ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md)
  - depends on [ADR-010](ADR-010-criptografia-de-campos-sensiveis-e-hash-cpf.md)
  - relates to [ADR-007](ADR-007-autenticacao-api-paciente-com-laravel-sanctum.md)

## Contexto

Em 2022-04-12, o deploy da release 2.14 (que adicionava a coluna `convenio` e um índice em `agendamentos`) travou em produção por aproximadamente 5h30. Sob o modelo de um schema por clínica ([ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md)), o comando `php artisan tenants:migrate` precisou percorrer 380 schemas sequencialmente (~50s por schema), deixando o sistema em estado misto com erros 500 no painel, na API do app e nos lembretes, gerando 112 chamados de suporte.

Com a previsão comercial de superar 600 clínicas até o fim de 2023, o postmortem (`docs/postmortems/2022-04-12-deploy-travado.md`) determinou a reavaliação do modelo de multi-tenancy para resolver dois problemas centrais: (1) tempo de migration crescente com o número de clínicas e (2) janela de estado misto durante deploys. A reunião de decisão ocorreu em 2022-05-20, após a definição da condição de criptografia pela DPO ([ADR-010](ADR-010-criptografia-de-campos-sensiveis-e-hash-cpf.md)).

## Opções consideradas

1. **Manter um schema por clínica, executando migrations em paralelo via workers**
   - Protótipo de Juliana reduzia 5h30 para ~50 minutos com 8 processos. **Descartada** porque apenas mitiga o tempo sem mudar a natureza do problema: continua escalando com o número de clínicas, mantém estado misto e corre risco de degradar o RDS com criação paralela de índices.
2. **Um banco de dados por clínica**
   - **Descartada** por agravar o problema de migrations e explodir o número de conexões abertas no RDS (que já era uma preocupação operacional).
3. **Schema único com Row Level Security (RLS) do PostgreSQL**
   - **Descartada** por conflitar com pool de conexões (risco de uma requisição herdar a variável de sessão do tenant de outra requisição ou job) e pela falta de domínio do time em operar e testar políticas RLS com segurança em produção.
4. **Schema único com coluna `tenant_id` e escopo global na aplicação (`BelongsToTenant`)**
   - **Escolhida** por fazer cada migration rodar uma única vez, eliminar o estado misto em deploys e permitir isolamento previsível na camada Eloquent com testes automatizados.

## Decisão

Substituir o isolamento por schema ([ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md)) por schema único (`public`) com discriminador `tenant_id` em todas as tabelas operacionais de clínica, condicionado à conclusão prévia da criptografia de `cpf` e `notas_clinicas` ([ADR-010](ADR-010-criptografia-de-campos-sensiveis-e-hash-cpf.md)):

- Introduzir a trait `App\Tenancy\BelongsToTenant`, o escopo global `App\Tenancy\TenantScope` e o contêiner de contexto `App\Tenancy\TenantContext`.
- Identificar o tenant da requisição no middleware `App\Http\Middleware\IdentificarTenant` a partir do usuário autenticado (painel web) ou do paciente dono do token Sanctum (API, removendo o cabeçalho `X-Clinica` em `9356b12`).
- Migrar as tabelas da clínica para o schema `public` com `tenant_id`, copiar os dados de todos os schemas em janela de manutenção (concluída em 2022-06-27) e remover os artefatos legados (`tenants:migrate`, `tenants:criar`, `DefinirSchemaTenant`, `GerenciadorSchemas` e coluna `schema` de `tenants` em `827b1b7`).
- Instituir testes automatizados de isolamento entre clínicas (`f61f605`, `e5cb391`) e revisão obrigatória de usos de `DB::table` ou `withoutGlobalScopes`.

## Divergência entre fontes

Há uma divergência explícita entre duas fontes do repositório sobre o motivo desta decisão:

- Em `contexto/slack/geral.md` (2023-10-17), mais de um ano depois, Helena Duarte escreve ao montar uma apresentação para o conselho: *"a unificação do banco foi pra economizar no RDS"*, ao que Thiago Fonseca responde apenas *"sim, a conta caiu bastante depois disso"*.
- Em contrapartida, a ata contemporânea da decisão (`contexto/atas/2022-05-20-reuniao-tenancy.md`) registra literalmente que a redução de conexões/metadados e a possível redução da instância de RDS foram um **efeito colateral bem-vindo**, e acrescenta em destaque: ***"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."***

**Fonte adotada:** Adotou-se `contexto/atas/2022-05-20-reuniao-tenancy.md` em conjunto com `docs/postmortems/2022-04-12-deploy-travado.md` por serem documentos primários e contemporâneos à decisão, enquanto a mensagem no `#geral` de 2023-10-17 é uma reconstrução retrospectiva informal que confundiu um efeito colateral positivo (menor custo no RDS) com a causa raiz (incidente de deploy de 5h30).

## Consequências

### Positivas

- Migrations passaram a rodar uma única vez via `php artisan migrate`, independentemente do número de clínicas (suportando o crescimento para 900 clínicas ativas em 2025).
- Eliminação do estado misto durante deploys.
- Simplificação da API do paciente, que deixou de exigir o cabeçalho `X-Clinica` (`9356b12`).
- Efeito colateral positivo: redução no volume de metadados, conexões e custo de instância do RDS.

### Negativas

- Perda da barreira física por schema: qualquer consulta que contorne o Eloquent (`DB::table`, SQL cru ou `withoutGlobalScopes`) pode vazar dados entre clínicas se não filtrar explicitamente por `tenant_id`.
- Dependência contínua de disciplina de revisão de código e da suíte de testes de isolamento.
- A reescrita de comandos durante a unificação introduziu temporariamente um bug de fuso horário nos lembretes (corrigido em `81c9949`).

## Evidências

- **Commits:**
  - `396964c` (2022-06-07) — `feat: escopo global de tenant nos models`
  - `e75b0d0` (2022-06-08) — `feat: middleware IdentificarTenant`
  - `08fab1a` (2022-06-09) — `feat: tabelas da clínica no schema public com tenant_id`
  - `f60eb60` (2022-06-14) — `chore: comando para copiar os dados dos schemas`
  - `f61f605` (2022-06-21) — `test: isolamento entre clínicas`
  - `827b1b7` (2022-06-28) — `refactor: remove schema por clínica`
  - `9356b12` (2022-07-12) — `fix(api): tenant identificado pelo dono do token`
- **Arquivos no repositório:**
  - `app/Tenancy/BelongsToTenant.php`
  - `app/Tenancy/TenantScope.php`
  - `app/Tenancy/TenantContext.php`
  - `app/Http/Middleware/IdentificarTenant.php`
  - `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
  - `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`
- **Rastros:**
  - `docs/postmortems/2022-04-12-deploy-travado.md`
  - `contexto/atas/2022-05-20-reuniao-tenancy.md`
  - `contexto/slack/arquitetura.md` (mensagem de 2022-06-27 confirmando conclusão da janela de migração)
  - `contexto/slack/geral.md` (mensagem de 2023-10-17 registrando a divergência sobre economia no RDS)
