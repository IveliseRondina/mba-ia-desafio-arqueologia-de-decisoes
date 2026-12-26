# ADR-003: Rastreamento centralizado de erros com Sentry

- **Status:** Accepted
- **Data:** 2019-09-10

## Contexto

Pouco mais de dois meses após a entrada do MVP em produção (julho de 2019), a aplicação passou a precisar de visibilidade sobre exceções em produção além dos arquivos de log diários no servidor (introduzidos em `abd9fdd`).

- **Needs Input:** Os rastros em `contexto/` não registram o incidente ou gatilho específico que motivou a adoção do Sentry em setembro de 2019. Falta confirmar com a equipe original se houve algum incidente silencioso em produção que motivou a instalação.

## Opções consideradas

- **Sentry (`sentry/sentry-laravel`)** — adotado e mantido até o estado atual do repositório (atualizado para `sentry-laravel` 4 em `4e03756`).
- **Needs Input:** As fontes não registram quais outras ferramentas de rastreamento de erros ou APM (por exemplo, Bugsnag, Rollbar, Honeybadger ou apenas logs locais) foram avaliadas antes da escolha do Sentry.

## Decisão

Integrar o SDK oficial `sentry/sentry-laravel` ao `App\Exceptions\Handler` e configurá-lo via `config/sentry.php` e variável de ambiente `SENTRY_LARAVEL_DSN` para captura e agrupamento centralizado de exceções em produção.

## Consequências

### Positivas

- Detecção rápida e agrupamento automático de exceções em produção — no incidente de 2022-04-12, o Sentry detectou o erro de coluna ausente em dois minutos e permitiu identificar imediatamente a causa.
- Redução da dependência de inspeção manual de arquivos de log em servidores.

### Negativas

- Dependência de serviço externo de terceiros para observabilidade de erros (e potencial custo conforme volume de eventos).
- **Needs Input:** Não há registro nas fontes sobre políticas de sanitização/PII configuradas no envio de eventos ao Sentry para dados de pacientes.

## Evidências

- **Commits:**
  - `2bc64ae` (2019-09-10) — `sentry`
  - `4e03756` (2024-09-24) — `chore(deps): sentry-laravel 4`
- **Arquivos no repositório:**
  - `config/sentry.php`
  - `app/Exceptions/Handler.php`
  - `composer.json`
  - `.env.example`
- **Rastros:**
  - `docs/postmortems/2022-04-12-deploy-travado.md` (seções "Contexto da infraestrutura", "Linha do tempo" e "O que funcionou")
  - `contexto/slack/arquitetura.md` (menções operacionais em 2022-04-12 e 2022-06-27)
