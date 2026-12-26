# High Level Design (HLD) — Horalis

> Retrato da arquitetura atual da Horalis conferido no `HEAD` do repositório (PHP 8.2, Laravel 10). Este documento descreve exclusivamente os componentes, fluxos e tecnologias vigentes hoje e referencia as [ADRs](adrs/README.md) correspondentes.

---

## 1. Objetivo técnico

A Horalis é uma plataforma SaaS multi-tenant de agendamento para clínicas médicas e odontológicas (mais de 900 clínicas ativas em 2025). Do ponto de vista técnico, o sistema atende a três frentes integradas:

1. **Painel web da clínica (Blade SSR):** usado pela equipe interna (admin, recepção e profissionais) para gerir agenda diária, pacientes, profissionais, serviços, bloqueios, lista de espera e anexos clínicos.
2. **API REST versionada (`/api/v1`):** consumida pelo aplicativo mobile do paciente (mantido em repositório externo) para autenticação, consulta de horários livres, marcação, reagendamento e cancelamento.
3. **Motor assíncrono de lembretes:** enfileiramento periódico e envio automático de lembretes de consulta com 24 horas de antecedência via WhatsApp (canal principal com opt-in) e SMS (fallback).

---

## 2. Arquitetura geral

A Horalis adota uma arquitetura de **monólito modular em PHP 8.2 / Laravel 10** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)) operando de forma *stateless* atrás de balanceador de carga na AWS ([ADR-008](adrs/ADR-008-migracao-de-vps-para-aws.md), [ADR-009](adrs/ADR-009-externalizacao-de-estado-anexos-s3-e-sessoes-redis.md)).

### Topologia de containers vigentes

Os containers que compõem o sistema hoje (refletidos em `docker-compose.yml` e na arquitetura de produção na AWS):

| Container | Tecnologia | Papel |
|-----------|------------|-------|
| **Proxy / Servidor Web (`nginx`)** | Nginx 1.27 (`alpine`) | Terminação HTTP local/upstream, entrega de ativos estáticos (`public/`), compressão `gzip` e encaminhamento FastCGI para `app:9000`. |
| **Aplicação (`app`)** | PHP 8.2-FPM / Laravel 10 | Serve o painel web Blade, a API REST `/api/v1` e a rota `/health`. Sem estado persistente em disco local. |
| **Worker (`worker`)** | PHP 8.2 / Laravel 10 (`queue:work`) | Consome assincronamente as filas `notificacoes` e `default` no Redis (`--tries=3 --timeout=60`) ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis.md)). |
| **Scheduler (`scheduler`)** | PHP 8.2 / Laravel 10 (`schedule:work`) | Executa tarefas agendadas (atualmente `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping()`). |
| **Banco de Dados (`postgres`)** | PostgreSQL 16 (RDS em produção) | Armazenamento relacional em schema único (`public`) com isolamento lógico por `tenant_id` ([ADR-011](adrs/ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)). |
| **Cache, Sessões e Filas (`redis`)** | Redis 7.2 (ElastiCache em produção) | Broker de filas, driver de cache (locks de deduplicação) e armazenamento centralizado de sessões do painel web ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis.md), [ADR-009](adrs/ADR-009-externalizacao-de-estado-anexos-s3-e-sessoes-redis.md)). |
| **Armazenamento de Objetos (`s3`)** | Amazon S3 (S3Mock 4.7 em dev) | Bucket privado (`horalis-anexos`) para exames e documentos anexados a agendamentos, acessados via URL temporária pré-assinada ([ADR-009](adrs/ADR-009-externalizacao-de-estado-anexos-s3-e-sessoes-redis.md)). |

### Integrações externas vigentes

- **Meta WhatsApp Cloud API (`graph.facebook.com/v18.0`):** canal primário de lembretes via templates aprovados ([ADR-014](adrs/ADR-014-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
- **Twilio SMS API (`api.twilio.com`):** canal de fallback para lembretes ([ADR-005](adrs/ADR-005-abstracao-de-canais-de-lembrete-e-sms-twilio.md), [ADR-014](adrs/ADR-014-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
- **Sentry:** captura e agrupamento centralizado de exceções não tratadas ([ADR-003](adrs/ADR-003-rastreamento-de-erros-com-sentry.md)).

> Diagramas visuais correspondentes nos níveis de contexto, containers e componentes encontram-se em [`docs/c4/`](c4/).

---

## 3. Componentes

Dentro do monólito Laravel (`app/`), as responsabilidades estão organizadas nos seguintes componentes:

- **Multi-Tenancy (`App\Tenancy\*` e `App\Http\Middleware\IdentificarTenant`):** mantém o tenant corrente na requisição via singleton `TenantContext` e aplica filtragem/preenchimento automático de `tenant_id` nos models através da trait `BelongsToTenant` e do escopo global `TenantScope` ([ADR-011](adrs/ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)).
- **Painel Web (`App\Http\Controllers\*` + `resources/views/`):** controllers SSR em Blade para login (`LoginController`), agenda diária (`AgendaController`), marcação e mudança de status (`AgendamentoController`), pacientes (`PacienteController`), anexos (`AnexoController`), profissionais (`ProfissionalController`) e lista de espera (`ListaEsperaController`) ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)).
- **API v1 (`App\Http\Controllers\Api\V1\*` + `AgendamentoResource`):** endpoints JSON versionados para autenticação de pacientes (`AuthController`), consulta de horários (`HorarioController`) e gestão de agendamentos (`AgendamentoController`) ([ADR-006](adrs/ADR-006-api-rest-versionada-por-url-no-monolito.md), [ADR-007](adrs/ADR-007-autenticacao-api-paciente-com-laravel-sanctum.md)).
- **Serviço de Disponibilidade (`App\Agenda\Disponibilidade`):** centraliza o cálculo de horários livres, verificação de conflitos de agenda e checagem de bloqueios/feriados (`config/feriados.php`), compartilhado entre o painel web e a API v1.
- **Armazenamento de Anexos (`App\Anexos\ArmazenamentoAnexos`):** abstrai o upload para o disco `s3` (chave `tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}`) e a geração de URLs pré-assinadas válidas por 10 minutos ([ADR-009](adrs/ADR-009-externalizacao-de-estado-anexos-s3-e-sessoes-redis.md)).
- **Criptografia e Hash de CPF (`App\Criptografia\HashCpf` + casts `encrypted`):** gera HMAC-SHA256 determinístico para busca por CPF (`cpf_hash`) enquanto `Paciente::$cpf` e `Agendamento::$notas_clinicas` são criptografados em nível de campo ([ADR-010](adrs/ADR-010-criptografia-de-campos-sensiveis-e-hash-cpf.md)).
- **Eventos e Listeners de Domínio (`App\Events\AgendamentoStatusAlterado`, `App\Listeners\*`):** desacopla transições de status centralizadas em `Agendamento::alterarStatus()`, acionando `RegistrarMudancaDeStatus` (auditoria em log) e `AvisarListaEspera` (em cancelamentos) ([ADR-012](adrs/ADR-012-eventos-de-dominio-mudanca-status-agendamento.md)).
- **Módulo de Lembretes (`App\Console\Commands\EnfileirarLembretes`, `App\Jobs\EnviarLembreteAgendamento`, `App\Lembretes\*`):** agenda, enfileira e envia lembretes usando a interface `CanalLembrete`, a fábrica `FabricaDeCanais` e o decorator `CanalComFallback` (`WhatsAppCloud` -> `SmsTwilio`, com `LogCanal` em dev) ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis.md), [ADR-005](adrs/ADR-005-abstracao-de-canais-de-lembrete-e-sms-twilio.md), [ADR-014](adrs/ADR-014-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
- **Comandos Operacionais (`App\Console\Commands\*`):** além de `lembretes:enfileirar`, inclui `RelatorioFaltas` (relatório consolidado de faltas por profissional) e `CriptografarDadosPacientes`.

---

## 4. Fluxo de requisição

### 4.1 Requisição no painel web (ex.: download de anexo ou atualização de status)

1. O navegador da recepção envia requisição HTTP/HTTPS ao balanceador/Nginx, que encaminha via FastCGI para uma instância PHP-FPM (`app`).
2. O stack `web` carrega a sessão a partir do Redis (`SESSION_DRIVER=redis`) e valida o token CSRF.
3. O middleware `auth` autentica o `User`; em seguida, `IdentificarTenant` carrega o `Tenant` de `$request->user()->tenant_id` e popula `TenantContext`.
4. O controller executa queries Eloquent automaticamente filtradas pelo `TenantScope`:
   - No download de anexo (`GET /anexos/{id}`), `ArmazenamentoAnexos::urlTemporaria()` gera uma URL pré-assinada do S3 (10 min) e responde com redirecionamento HTTP `302` direto para o S3.
   - Na alteração de status (`PATCH /agendamentos/{id}/status`), `Agendamento::alterarStatus()` persiste o novo status e dispara `AgendamentoStatusAlterado`, executando `RegistrarMudancaDeStatus` e `AvisarListaEspera` de forma síncrona.

### 4.2 Requisição na API do paciente (ex.: marcação/reagendamento via app)

1. O app mobile envia `POST /api/v1/agendamentos` com cabeçalho `Authorization: Bearer <token>`.
2. O middleware `auth:sanctum` valida o token opaco em `personal_access_tokens` no PostgreSQL e resolve o model `Paciente`.
3. O middleware `IdentificarTenant` define `TenantContext` a partir de `$paciente->tenant_id` (sem necessidade de cabeçalho externo).
4. `Api\V1\AgendamentoController::store` abre `DB::transaction`, aplica `lockForUpdate()` no `Profissional`, valida conflito e grade via `Disponibilidade`, cria o agendamento (retornando `409` se ocupado ou `422` se fora da grade), cancela o agendamento anterior em caso de `reagendar_de` e retorna `201 Created` com `AgendamentoResource`.

### 4.3 Fluxo assíncrono de lembretes

1. A cada 10 minutos, o container `scheduler` executa `php artisan lembretes:enfileirar` com `withoutOverlapping()`.
2. O comando itera os tenants, calcula a janela de 24h no fuso horário de cada clínica (`$tenant->agora()`), busca agendamentos ativos sem `lembrete_enviado_em` e usa `Cache::add("lembretes:enfileirado:{$id}", true, now()->addHour())` no Redis para evitar duplicidade antes de despachar `EnviarLembreteAgendamento` na fila `notificacoes`.
3. O container `worker` consome o job (até 3 tentativas, timeout de 30s no job / 60s no worker, backoff `[30, 120, 300]s`), revalida o status do agendamento e chama `CanalComFallback::enviar()`:
   - Tenta `WhatsAppCloud` se `$paciente->aceita_whatsapp` for verdadeiro e houver telefone;
   - Em caso de ausência de opt-in ou exceção HTTP, registra warning em log e faz fallback para `SmsTwilio`;
   - Após envio bem-sucedido, grava `lembrete_enviado_em`.

---

## 5. Modelo de dados

O banco PostgreSQL opera em **schema único (`public`)** ([ADR-011](adrs/ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)). Todas as tabelas de domínio clínico possuem chave estrangeira `tenant_id` referenciando `tenants.id`.

```mermaid
erDiagram
    tenants ||--o{ users : "possui"
    tenants ||--o{ profissionais : "possui"
    tenants ||--o{ servicos : "possui"
    tenants ||--o{ pacientes : "possui"
    tenants ||--o{ agendamentos : "possui"
    tenants ||--o{ bloqueios : "possui"
    tenants ||--o{ lista_espera : "possui"
    profissionais ||--o{ disponibilidades : "define"
    profissionais ||--o{ bloqueios : "pode ter"
    profissionais ||--o{ agendamentos : "atende"
    servicos ||--o{ agendamentos : "compõe"
    pacientes ||--o{ agendamentos : "agenda"
    agendamentos ||--o{ anexos : "contém"
    pacientes ||--o{ lista_espera : "aguarda"
    profissionais ||--o{ lista_espera : "opcional"
```

### Tabelas principais

| Tabela | Escopo | Campos relevantes / observações |
|--------|--------|----------------------------------|
| `tenants` | Global | `id`, `nome`, `slug` (único), `timezone` (padrão `America/Sao_Paulo`). Coluna `schema` foi removida em 2022. |
| `users` | Global (com `tenant_id`) | Equipe da clínica (`nome`/`name`, `email`, `password`, `papel`, `tenant_id`). |
| `profissionais` | Por tenant | `tenant_id`, `nome`, `especialidade`, `ativo`. |
| `servicos` | Por tenant | `tenant_id`, `nome`, `duracao_minutos`. |
| `disponibilidades` | Por tenant | `tenant_id`, `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim`. |
| `bloqueios` | Por tenant | `tenant_id`, `profissional_id` (nullable = clínica toda), `data`, `data_fim`, `motivo`. |
| `pacientes` | Por tenant | `tenant_id`, `nome`, `cpf` (**criptografado**, `text`), `cpf_hash` (HMAC-SHA256 indexado para busca), `telefone`, `email`, `data_nascimento`, `senha` (hash para app), `aceita_whatsapp` (boolean) ([ADR-010](adrs/ADR-010-criptografia-de-campos-sensiveis-e-hash-cpf.md), [ADR-014](adrs/ADR-014-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)). |
| `agendamentos` | Por tenant | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `lembrete_enviado_em`, `link_teleconsulta`, `convenio`, `notas_clinicas` (**criptografado**). |
| `anexos` | Por tenant | `tenant_id`, `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho`. |
| `lista_espera` | Por tenant | `tenant_id`, `paciente_id`, `profissional_id` (nullable), `data_desejada`, `avisado_em`. |
| `personal_access_tokens` | Infra / Sanctum | Tokens opacos da API vinculáveis polimorficamente a `Paciente` ([ADR-007](adrs/ADR-007-autenticacao-api-paciente-com-laravel-sanctum.md)). |
| `failed_jobs` | Infra / Filas | Registro de falhas definitivas de jobs assíncronos ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis.md)). |

---

## 6. Interfaces públicas

### 6.1 API REST do aplicativo do paciente (`routes/api.php`)

Base path: `/api/v1` ([ADR-006](adrs/ADR-006-api-rest-versionada-por-url-no-monolito.md)). Formato JSON; rotas autenticadas exigem `Authorization: Bearer <token>` ([ADR-007](adrs/ADR-007-autenticacao-api-paciente-com-laravel-sanctum.md)) e passam por throttle padrão `api`.

| Método e Rota | Autenticação | Descrição |
|---------------|--------------|-----------|
| `POST /api/v1/auth/token` | Pública | Autentica paciente (`email`, `senha`, `clinica`, `dispositivo?`) e retorna Bearer token opaco (`201`) ou `422`. |
| `GET /api/v1/horarios` | `auth:sanctum`, `tenant` | Retorna horários livres (`HH:MM`) para `profissional_id`, `servico_id` e `data` (não aceita data passada). |
| `GET /api/v1/agendamentos` | `auth:sanctum`, `tenant` | Lista agendamentos do paciente autenticado paginados (20 por página) com dados de profissional e serviço. |
| `POST /api/v1/agendamentos` | `auth:sanctum`, `tenant` | Cria agendamento ou reagenda (`reagendar_de`). Retorna `201`, `409` (conflito) ou `422` (fora da grade). |
| `DELETE /api/v1/agendamentos/{id}` | `auth:sanctum`, `tenant` | Cancela agendamento pertencente ao paciente autenticado (`204`, ou `404` se pertencer a outro paciente). |

### 6.2 Rotas web e operacionais (`routes/web.php`)

- **Health check público:** `GET /health` -> `200 {"status":"ok"}` ([ADR-008](adrs/ADR-008-migracao-de-vps-para-aws.md)).
- **Autenticação do painel:** `GET /login`, `POST /login`, `POST /logout`.
- **Painel autenticado (`auth`, `tenant`):** `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `/profissionais`, `/lista-espera`.

---

## 7. Escalabilidade

- **Camada de aplicação (horizontal):** como sessões residem no Redis e anexos residem no Amazon S3 ([ADR-009](adrs/ADR-009-externalizacao-de-estado-anexos-s3-e-sessoes-redis.md)), múltiplas instâncias PHP-FPM/Nginx podem rodar atrás do load balancer (`TrustProxies` configurado em `app/Http/Middleware/TrustProxies.php`) ([ADR-008](adrs/ADR-008-migracao-de-vps-para-aws.md)).
- **Processamento assíncrono:** o container `worker` pode ser escalado horizontalmente consumindo a fila `notificacoes` no Redis, respeitando rate limits da Meta Cloud API e do Twilio. O `scheduler` deve permanecer como instância única para evitar duplicação de disparos (mitigado adicionalmente por `withoutOverlapping()` e lock no cache por agendamento).
- **Banco de dados:** a migração para schema único ([ADR-011](adrs/ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)) eliminou o gargalo linear de migrations (que travou em 380 schemas), permitindo escalar para mais de 900 clínicas com migrations O(1) em número de tenants e menor consumo de conexões/metadados no RDS.
- **Armazenamento de arquivos:** downloads de anexos são servidos diretamente pelo S3 via URL pré-assinada, sem consumir largura de banda nem workers PHP-FPM.

---

## 8. Segurança

- **Isolamento multi-tenant:** middleware `IdentificarTenant` identifica o tenant exclusivamente pelo usuário autenticado (sessão) ou paciente dono do token Sanctum (API), nunca por parâmetro/cabeçalho arbitrário enviado pelo cliente. Queries Eloquent recebem filtro automático de `tenant_id` via `TenantScope`, coberto por testes automatizados de isolamento ([ADR-011](adrs/ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)).
- **Proteção de dados sensíveis (LGPD):** `cpf` e `notas_clinicas` são criptografados em nível de campo na aplicação (`encrypted` cast com `APP_KEY`), complementando a criptografia de disco do RDS; a busca por CPF usa `cpf_hash` (HMAC-SHA256 com `CPF_HASH_KEY` segregada) ([ADR-010](adrs/ADR-010-criptografia-de-campos-sensiveis-e-hash-cpf.md)). Atributos sensíveis (`cpf`, `cpf_hash`, `senha`) ficam em `$hidden` no model `Paciente`.
- **Autenticação:** painel web usa sessão em Redis com cookies criptografados e proteção CSRF (`VerifyCsrfToken`); API usa Bearer tokens opacos via Laravel Sanctum com revogação imediata por registro ([ADR-007](adrs/ADR-007-autenticacao-api-paciente-com-laravel-sanctum.md)). Senhas de usuários e pacientes usam hashing seguro do Laravel.
- **Anexos privados:** bucket S3 com bloqueio de acesso público, criptografia em repouso, IAM role restrita a `put`/`get`, validação de MIME/tamanho (máx. 10 MB; `pdf,jpg,jpeg,png,txt`) e entrega exclusivamente via URL pré-assinada com expiração de 10 minutos ([ADR-009](adrs/ADR-009-externalizacao-de-estado-anexos-s3-e-sessoes-redis.md)).
- **Consentimento de mensageria:** envio de lembretes por WhatsApp exige opt-in explícito (`aceita_whatsapp = true`) ([ADR-014](adrs/ADR-014-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).

---

## 9. Observabilidade

- **Rastreamento de erros:** exceções não tratadas são enviadas ao **Sentry** via `Sentry\Laravel\Integration::captureUnhandledException` no `App\Exceptions\Handler` ([ADR-003](adrs/ADR-003-rastreamento-de-erros-com-sentry.md)). Em produção, existem alertas configurados para picos de um mesmo erro (ação do postmortem de 2022).
- **Logs estruturados:** logs da aplicação são emitidos no canal configurado (`stderr` em container, conforme `.env.example`), registrando:
  - auditoria de mudanças de status de agendamento (`RegistrarMudancaDeStatus`);
  - acionamento da lista de espera (`AvisarListaEspera`);
  - warnings de falha de canal primário antes do fallback (`CanalComFallback`).
- **Saúde e filas:** endpoint `GET /health` para sondas de load balancer/orquestrador; tabela `failed_jobs` no PostgreSQL para inspeção e reprocessamento (`queue:retry`) de falhas definitivas de lembretes.

---

## 10. Riscos

Os riscos técnicos abaixo foram identificados diretamente pela leitura do código no `HEAD` e dos rastros históricos:

1. **Vazamento multi-tenant fora do Eloquent:** `TenantScope` protege apenas consultas Eloquent quando `TenantContext::ativo()` é verdadeiro. Qualquer uso futuro de `DB::table()`, SQL cru, `withoutGlobalScopes()` ou jobs/comandos que esqueçam o filtro por `tenant_id` pode expor dados de outra clínica ([ADR-011](adrs/ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)).
2. **Condição de corrida (overbooking) na marcação pelo painel web:** enquanto a API (`Api\V1\AgendamentoController::store`) envolve a verificação de conflito e criação em `DB::transaction()` com `lockForUpdate()`, o controller do painel (`App\Http\Controllers\AgendamentoController::store`) verifica `$disponibilidade->conflita()` sem transação nem lock pessimista, permitindo agendamentos simultâneos no mesmo horário.
3. **Ausência de controle de acesso por papel (RBAC) nas rotas do painel:** embora `users` possua perfis (`admin`, `recepcao`, `profissional`), `routes/web.php` aplica apenas `['auth', 'tenant']` sem Policies/Gates diferenciando permissões por papel.
4. **Acoplamento síncrono nos listeners de `AgendamentoStatusAlterado` e lista de espera incompleta:** os listeners rodam na mesma requisição HTTP (impactando latência se ganharem I/O externo no futuro) e `AvisarListaEspera` atualmente apenas grava `avisado_em` e um log, sem enviar notificação ativa aos pacientes aguardando vaga ([ADR-012](adrs/ADR-012-eventos-de-dominio-mudanca-status-agendamento.md)).
5. **Redis como ponto único crítico para sessões, cache e filas:** uma indisponibilidade ou pressão de memória (eviction) no Redis derruba simultaneamente as sessões ativas da recepção, os locks de deduplicação e o enfileiramento de lembretes ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis.md), [ADR-009](adrs/ADR-009-externalizacao-de-estado-anexos-s3-e-sessoes-redis.md)).
6. **Gestão de chaves criptográficas sem rotação documentada:** `APP_KEY` (usada no cast `encrypted` de `cpf` e `notas_clinicas`) e `CPF_HASH_KEY` (usada em `HashCpf`) não possuem mecanismo documentado de rotação de chaves no repositório; a perda de qualquer uma compromete a leitura ou busca de dados ([ADR-010](adrs/ADR-010-criptografia-de-campos-sensiveis-e-hash-cpf.md)).
7. **Degradação da busca por nome de paciente:** após a rejeição do Meilisearch ([ADR-013](adrs/ADR-013-busca-de-pacientes-com-scout-e-meilisearch.md)), `PacienteController::index` realiza busca com `ILIKE '%termo%'` sem índice trigrama (`pg_trgm`) nem `unaccent`, o que tende a degradar em clínicas maiores e mantém sensibilidade a acentos e erros de digitação.
8. **Ciclo de vida de tokens Sanctum na API:** não há endpoint de logout/revogação de token em `routes/api.php` nem expiração configurada por padrão em `config/sanctum.php`.
9. **Baixa visibilidade de métricas operacionais:** o tracing do Sentry está desabilitado por padrão (`SENTRY_TRACES_SAMPLE_RATE=0`) e não há instrumentação de métricas (como taxa de fallback WhatsApp -> SMS ou tamanho da fila `notificacoes`).
