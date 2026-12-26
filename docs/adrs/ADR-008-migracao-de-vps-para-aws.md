# ADR-008: Migração da infraestrutura de VPS única para AWS com serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-05-11

## Contexto

Desde o MVP de 2019, toda a produção da Horalis rodava em uma única VPS administrada manualmente pelo CTO Rafael Lima (Nginx, PHP-FPM, PostgreSQL, Redis/worker e cron no mesmo servidor, com deploy via `scripts/deploy.sh`). Em 2020 já havia ocorrido alerta operacional de disco da VPS atingindo 85% por dumps acumulados.

Entre maio e junho de 2021, a infraestrutura foi migrada da VPS para a AWS com banco gerenciado (RDS), cache/fila gerenciados (ElastiCache), balanceador de carga na frente da aplicação, rota de health check (`/health`), contêiner próprio para o `scheduler` e remoção dos scripts legados de deploy da VPS.

- **Needs Input:** Os rastros em `contexto/` registram a migração apenas após sua conclusão (em 2021-06-07 no `#arquitetura`, quando Rafael informa que a migração para a AWS terminou na sexta anterior e a VPS seria desligada no dia 30). As fontes não explicam o gatilho exato da migração nem os critérios que levaram à escolha da AWS.

## Opções consideradas

- **AWS com serviços gerenciados (RDS para PostgreSQL, ElastiCache para Redis, balanceador de carga, aplicação, worker e scheduler em contêineres)** — adotada.
- **Needs Input:** Não há registro nas fontes sobre quais alternativas foram avaliadas (por exemplo, escalar verticalmente a VPS, migrar para GCP, Azure, DigitalOcean ou plataformas PaaS), nem sobre qual serviço de orquestração/compute da AWS foi adotado (ECS, EC2, EKS etc.).

## Decisão

Descontinuar a hospedagem em VPS única e operar a Horalis na AWS utilizando:

- PostgreSQL gerenciado (Amazon RDS) e Redis gerenciado (Amazon ElastiCache);
- Instâncias da aplicação atrás de balanceador de carga (com `TrustProxies` configurado em `69b2887` e rota `GET /health` em `3f8c39d`);
- Separação do agendador de tarefas (`php artisan schedule:work`) em contêiner próprio (`d93c79b`), substituindo o crontab da VPS;
- Remoção dos scripts de operação da VPS (`scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` em `cad4e26`).

## Consequências

### Positivas

- Redução da carga operacional de gerenciar banco de dados, backups, Redis e cron manualmente em uma única máquina.
- Base pronta para escalar horizontalmente a camada de aplicação atrás de um balanceador de carga (viabilizando a subida da segunda instância em agosto de 2021, após [ADR-009](ADR-009-externalizacao-de-estado-anexos-s3-e-sessoes-redis.md)).
- Integração facilitada com outros serviços gerenciados da AWS, como o Amazon S3.

### Negativas

- Maior custo fixo de infraestrutura e dependência do ecossistema AWS.
- Exigiu adaptação da aplicação para operar de forma stateless atrás do load balancer (incidente inicial com anexos locais e sessões em arquivo em 2021-08-10).
- Limites do serviço gerenciado (como limite de conexões do RDS) passaram a ser uma restrição arquitetural relevante em 2022.

## Evidências

- **Commits:**
  - `69b2887` (2021-05-11) — `chore: configuração para rodar atrás do load balancer`
  - `cad4e26` (2021-06-08) — `chore: remove script de deploy da vps`
  - `d93c79b` (2021-06-15) — `feat(infra): scheduler em contêiner próprio`
  - `3f8c39d` (2021-06-22) — `feat: rota de health check`
- **Arquivos no repositório:**
  - `app/Http/Middleware/TrustProxies.php`
  - `docker-compose.yml`
  - `routes/web.php`
  - `scripts/deploy.sh` (histórico do git)
- **Rastros:**
  - `contexto/slack/arquitetura.md` (mensagens de 2020-05-06 e 2021-06-07)
  - `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura")
  - `docs/ARQUITETURA.md` (seção "Infraestrutura", registrando o estado anterior em VPS)
