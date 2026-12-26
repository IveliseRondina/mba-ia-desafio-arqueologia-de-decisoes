# ADR-007: Autenticação da API do paciente com tokens opacos via Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - depends on [ADR-006](ADR-006-api-rest-versionada-por-url-no-monolito.md)
  - relates to [ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md)
  - relates to [ADR-011](ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)

## Contexto

Com a criação da API `/api/v1` para o aplicativo mobile do paciente ([ADR-006](ADR-006-api-rest-versionada-por-url-no-monolito.md)), foi necessário definir o mecanismo de autenticação dos pacientes, distinto do login por sessão/cookie usado pela equipe da clínica no painel Blade. Um requisito chave levantado pelo time foi a capacidade de revogar imediatamente o acesso em casos como perda de celular ou bloqueio do paciente pela clínica.

## Opções consideradas

1. **Tokens opacos persistidos em banco via Laravel Sanctum (`laravel/sanctum`)**
   - Pacote oficial do ecossistema Laravel; emite um token por dispositivo na tabela `personal_access_tokens`, permitindo revogação imediata simplesmente removendo o registro.
2. **JWT stateless com `tymon/jwt-auth` (com blacklist em cache ou refresh token curto)**
   - Proposta inicial de Beatriz Nogueira baseada em experiência prévia. Descartada porque revogar tokens stateless exigiria manter blacklist ou refresh tokens — o que, nas palavras de Rafael Lima, "reinventa sessão em cima de JWT" — além de adicionar dependência mantida por terceiros.

## Decisão

Adotar o Laravel Sanctum (`laravel/sanctum`) para autenticação da API `/api/v1` usando Bearer tokens opacos (um token por dispositivo), vinculados ao model `App\Models\Paciente` (`HasApiTokens`), emitidos via `POST /api/v1/auth/token`.

- **Evolução com o multi-tenancy:** Inicialmente (2021, sob [ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md)), `personal_access_tokens` residia no schema da clínica e o app enviava o cabeçalho `X-Clinica` em cada requisição. Após a unificação para schema único em 2022 ([ADR-011](ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)), o cabeçalho foi eliminado (`9356b12`) e o middleware `IdentificarTenant` passou a identificar a clínica diretamente pelo `tenant_id` do paciente dono do token.

## Consequências

### Positivas

- Revogação imediata e simples de tokens individuais por dispositivo.
- Pacote oficial do Laravel, reduzindo risco de abandono de dependência em upgrades do framework.
- Integração nativa com o middleware `auth:sanctum` e com o model `Paciente`.

### Negativas

- Toda requisição autenticada na API realiza consulta à tabela `personal_access_tokens` no banco de dados (ao contrário de uma validação puramente criptográfica em memória).
- No modelo inicial por schema, exigiu coordenação extra com o cabeçalho `X-Clinica` até a unificação do banco em 2022.

## Evidências

- **Commits:**
  - `4381c6b` (2021-03-02) — `feat(api): instala sanctum`
  - `e75f608` (2021-03-04) — `feat(api): login do paciente por token`
  - `9356b12` (2022-07-12) — `fix(api): tenant identificado pelo dono do token`
- **Arquivos no repositório:**
  - `config/sanctum.php`
  - `app/Http/Controllers/Api/V1/AuthController.php`
  - `app/Models/Paciente.php`
  - `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
  - `routes/api.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (mensagens de 2021-02-17 e 2021-02-18)
