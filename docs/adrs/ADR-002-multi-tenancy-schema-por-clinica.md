# ADR-002: Isolamento multi-tenant com um schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - superseded by [ADR-011](ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)
  - relates to [ADR-007](ADR-007-autenticacao-api-paciente-com-laravel-sanctum.md)

## Contexto

A Horalis armazena dados de pacientes e informações de saúde, classificados como dados sensíveis pela LGPD. Durante o kickoff técnico de 2019-04-02, a CEO Helena Duarte trouxe a orientação do advogado da empresa (Dr. Otávio) de isolar os dados de cada clínica da forma mais forte que fosse viável, de modo que um erro de programação não expusesse pacientes de uma clínica para outra.

## Opções consideradas

1. **Um schema PostgreSQL por clínica (`clinica_<slug>`) no mesmo banco de dados**
   - Isolamento estrutural por schema: o schema `public` guarda apenas `tenants` e `users`, enquanto cada clínica recebe seu próprio schema com as tabelas operacionais (profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos).
2. **Banco e schema únicos com coluna `clinica_id` em cada tabela**
   - Descartada em 2019 pelo risco de vazamento entre clínicas caso alguma consulta esquecesse o filtro pela coluna de clínica.

## Decisão

Implementar isolamento multi-tenant via schema por clínica no PostgreSQL:

- Um middleware (`DefinirSchemaTenant`) identifica a clínica do usuário autenticado e altera o `search_path` da conexão para `clinica_<slug>, public`.
- As migrations específicas de clínica ficam separadas em `database/migrations/tenant` e são executadas em todos os schemas pelo comando `php artisan tenants:migrate`.
- O provisionamento de novas clínicas é feito via `php artisan tenants:criar`.

Esta decisão foi posteriormente substituída em 2022 pela unificação em schema único com `tenant_id` ([ADR-011](ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)) após o incidente de deploy travado em 380 schemas.

## Consequências

### Positivas

- Forte isolamento lógico/estrutural entre clínicas: uma query sem filtro explícito não acessa tabelas de outra clínica.
- Atendimento direto à recomendação jurídica inicial sob a LGPD para o lançamento do MVP.

### Negativas

- Complexidade operacional adicional para gerenciar migrations separadas (`tenants:migrate`) e criação de novos tenants (`tenants:criar`).
- Tempo de execução de migrations cresce linearmente com o número de clínicas, culminando no incidente de 2022-04-12 em que o deploy em 380 schemas levou 5h30 e gerou estado misto com erros 500.
- Dificultou a autenticação inicial na API do paciente, exigindo o cabeçalho `X-Clinica` para ajustar o `search_path` antes do Laravel Sanctum consultar `personal_access_tokens`.

## Evidências

- **Commits:**
  - `3b304c1` (2019-05-06) — `wip tenancy`
  - `7a4da6a` (2019-05-08) — `schema por clinica: migrations da clinica separadas e search_path no middleware`
  - `797ec44` (2019-05-10) — `comando tenants:migrate`
  - `47031f4` (2019-05-17) — `comando pra criar clinica nova (tenants:criar)`
- **Arquivos no repositório (histórico do git):**
  - `app/Http/Middleware/DefinirSchemaTenant.php`
  - `app/Tenancy/GerenciadorSchemas.php`
  - `app/Console/Commands/TenantsMigrate.php`
  - `app/Console/Commands/CriarTenant.php`
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3: "Dados das clínicas e LGPD")
  - `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas")
  - `contexto/slack/arquitetura.md` (mensagens de 2019-05-14)
  - `docs/postmortems/2022-04-12-deploy-travado.md` (evidência das consequências negativas em escala)
