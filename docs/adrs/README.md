# Índice de ADRs — Horalis (2019–2025)

Este diretório reúne as **Architecture Decision Records (ADRs)** reconstruídas a partir do código-fonte, do histórico Git (abril de 2019 a novembro de 2025) e dos rastros preservados em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`.

Cada ADR segue o formato MADR, referencia apenas evidências verificáveis no repositório, sinaliza lacunas como `Needs Input` e documenta divergências entre fontes quando existentes.

## Linha do tempo das ADRs

| Nº | Título | Status | Data | Relações principais |
|----|--------|--------|------|---------------------|
| 001 | [Arquitetura em monólito Laravel com renderização server-side em Blade](ADR-001-monolito-laravel-com-blade.md) | `Accepted` | 2019-04-01 | relates to ADR-006 |
| 002 | [Isolamento multi-tenant com um schema PostgreSQL por clínica](ADR-002-multi-tenancy-schema-por-clinica.md) | `Superseded` | 2019-04-02 | superseded by ADR-011, relates to ADR-007 |
| 003 | [Rastreamento centralizado de erros com Sentry](ADR-003-rastreamento-de-erros-com-sentry.md) | `Accepted` | 2019-09-10 | — *(Needs Input)* |
| 004 | [Processamento assíncrono de lembretes com filas no Redis e worker dedicado](ADR-004-processamento-assincrono-de-lembretes-com-redis.md) | `Accepted` | 2020-02-12 | — |
| 005 | [Abstração de canais de lembrete (CanalLembrete) e adoção de SMS via Twilio](ADR-005-abstracao-de-canais-de-lembrete-e-sms-twilio.md) | `Accepted` | 2020-03-10 | depends on ADR-004, amended by ADR-014 |
| 006 | [API REST versionada por URL (/api/v1) dentro do monólito para o app do paciente](ADR-006-api-rest-versionada-por-url-no-monolito.md) | `Accepted` | 2021-02-17 | relates to ADR-001, relates to ADR-007 |
| 007 | [Autenticação da API do paciente com tokens opacos via Laravel Sanctum](ADR-007-autenticacao-api-paciente-com-laravel-sanctum.md) | `Accepted` | 2021-02-17 | depends on ADR-006, relates to ADR-002, relates to ADR-011 |
| 008 | [Migração da infraestrutura de VPS única para AWS com serviços gerenciados](ADR-008-migracao-de-vps-para-aws.md) | `Accepted` | 2021-05-11 | — *(Needs Input)* |
| 009 | [Externalização de estado para escala horizontal (anexos no S3 e sessões no Redis)](ADR-009-externalizacao-de-estado-anexos-s3-e-sessoes-redis.md) | `Accepted` | 2021-08-10 | depends on ADR-008 |
| 010 | [Criptografia em nível de campo para CPF e notas clínicas com busca via hash HMAC-SHA256](ADR-010-criptografia-de-campos-sensiveis-e-hash-cpf.md) | `Accepted` | 2022-05-03 | relates to ADR-011 |
| 011 | [Migração de multi-tenancy para schema único com tenant_id e escopo global](ADR-011-multi-tenancy-schema-unico-com-tenant-id.md) | `Accepted` | 2022-05-20 | supersedes ADR-002, depends on ADR-010, relates to ADR-007 |
| 012 | [Desacoplamento de reações à mudança de status de agendamento via evento de domínio](ADR-012-eventos-de-dominio-mudanca-status-agendamento.md) | `Accepted` | 2022-10-04 | — *(Needs Input)* |
| 013 | [Busca full-text de pacientes com Laravel Scout e Meilisearch](ADR-013-busca-de-pacientes-com-scout-e-meilisearch.md) | `Rejected` | 2023-05-09 | — |
| 014 | [WhatsApp via Meta Cloud API direta como canal principal de lembretes com fallback para SMS](ADR-014-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) | `Accepted` | 2023-09-05 | amends ADR-005 |

## Grafo de relações entre ADRs

```mermaid
flowchart TD
    ADR001["ADR-001: Monólito Laravel + Blade"]
    ADR002["ADR-002: Schema por clínica (Superseded)"]
    ADR003["ADR-003: Rastreamento de erros com Sentry"]
    ADR004["ADR-004: Lembretes assíncronos com Redis"]
    ADR005["ADR-005: CanalLembrete + SMS Twilio"]
    ADR006["ADR-006: API REST /api/v1 no monólito"]
    ADR007["ADR-007: Autenticação API com Sanctum"]
    ADR008["ADR-008: Migração VPS para AWS"]
    ADR009["ADR-009: Anexos S3 + Sessões Redis"]
    ADR010["ADR-010: Criptografia CPF/notas + hash"]
    ADR011["ADR-011: Schema único com tenant_id"]
    ADR012["ADR-012: Evento AgendamentoStatusAlterado"]
    ADR013["ADR-013: Scout + Meilisearch (Rejected)"]
    ADR014["ADR-014: WhatsApp Cloud API + fallback SMS"]

    ADR006 -. "relates to" .-> ADR001
    ADR005 -->|depends on| ADR004
    ADR007 -->|depends on| ADR006
    ADR007 -. "relates to" .-> ADR002
    ADR007 -. "relates to" .-> ADR011
    ADR009 -->|depends on| ADR008
    ADR011 -->|supersedes| ADR002
    ADR011 -->|depends on| ADR010
    ADR014 -->|amends| ADR005

    classDef superseded fill:#f3f4f6,stroke:#9ca3af,stroke-dasharray: 5 5,color:#6b7280
    classDef rejected fill:#fef2f2,stroke:#ef4444,stroke-dasharray: 5 5,color:#991b1b
    class ADR002 superseded
    class ADR013 rejected
```

## Candidatos avaliados que não pedem ADR (Regra dos 3 Es)

Para decidir o que entra como ADR, aplicou-se a **regra dos 3 Es**: uma decisão pede ADR quando é **Estrutural** (altera a arquitetura, limites, integrações ou atributos de qualidade do sistema), **Evidente** (tem impacto claro e observável no sistema ou na operação) e **Estável** (difícil/cara de reverter e relevante no médio/longo prazo).

Os itens abaixo foram investigados no histórico e nos rastros, mas **ficaram de fora**:

| Candidato | Evidência (commit / rastro) | Justificativa pela regra dos 3 Es |
|-----------|-----------------------------|-----------------------------------|
| **Troca de `php-cs-fixer` pelo Laravel Pint** | Commits `d179407`, `97ab0bf` (2023-01-10); `contexto/slack/geral.md` (2023-01-10) | **Não é estrutural nem difícil de reverter:** trata-se apenas de ferramenta de formatação de estilo de código (`pint.json`), sem qualquer impacto em runtime, arquitetura ou integrações. |
| **Correção do fuso horário nos lembretes (UTC vs Brasília)** | Commit `81c9949` (2022-11-08); `contexto/slack/geral.md` (2022-11-08) | **Não é estrutural:** foi um hotfix pontual para corrigir um bug introduzido na reescrita do comando `lembretes:enfileirar` (uso de `now()` do Postgres em UTC em vez do fuso da clínica). |
| **Ajuste de `timeout`, `tries` e `backoff` no job de lembretes** | Commit `83763e2` (2024-03-12); `contexto/slack/arquitetura.md` (2024-03-12) | **Não é estrutural nem estável:** calibração operacional de parâmetros de retry/timeout (`$timeout = 30`, `$tries = 3`, `$backoff = [30, 120, 300]`) facilmente reversível, sem alterar a arquitetura de filas definida na ADR-004. |
| **Upgrades de versão de Laravel, PHP, PostgreSQL e Redis** | Commits `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `3962b4f`, `c83bd4a`; `contexto/slack/arquitetura.md` (2023-07-05) | **Não é estrutural:** manutenção evolutiva de versões da mesma stack (como o próprio Rafael registrou em 2023-07-05: *"nada, só dependência"*), sem mudança de contratos externos ou topologia. |
| **Extração da lógica de disponibilidade para `App\Agenda\Disponibilidade`** | Commits `e3b2252` (2025-01-21), `a09664a`, `8cd4f7d` (2025-02-18) | **Não é estrutural em nível de arquitetura de sistema:** refatoração interna para eliminar duplicação de regras entre controllers do painel e da API, sem alterar fronteiras de containers, persistência ou contratos públicos. |
| **Ativação de compressão `gzip` no Nginx e ajustes de ambiente de dev** | Commits `239b90b` (2024-11-12), `eff7ee9` (2025-03-11), `989d7cc` (2025-11-18) | **Não é estrutural nem custoso de reverter:** ajustes pontuais de configuração de servidor web e ergonomia do `docker-compose.yml` de desenvolvimento. |
