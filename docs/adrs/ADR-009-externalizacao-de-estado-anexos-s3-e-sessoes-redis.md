# ADR-009: Externalização de estado para escala horizontal (anexos no S3 e sessões no Redis)

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on [ADR-008](ADR-008-migracao-de-vps-para-aws.md)

## Contexto

Em 2021-08-09, Thiago Fonseca subiu uma segunda instância da aplicação Laravel atrás do balanceador de carga na AWS. Na manhã seguinte (2021-08-10), clientes relataram dois problemas intermitentes: exames/anexos recém-enviados retornando erro 404 (Clínica Movimento) e usuários da recepção sendo deslogados aleatoriamente.

A causa era que tanto os anexos (`storage/app/anexos`, desde `33e9bfb`) quanto as sessões (`storage/framework/sessions`) ainda eram gravados no disco local de cada instância. Quando uma requisição subsequente caía na outra instância atrás do balanceador, o arquivo ou a sessão não existia ali. A segunda instância foi temporariamente retirada do ar até a correção.

## Opções consideradas

1. **Externalizar anexos para Amazon S3 (bucket privado + URL pré-assinada) e sessões para Redis (ElastiCache já existente)**
   - Escolhida por tornar as instâncias da aplicação efetivamente stateless, aproveitar o ElastiCache já em operação e evitar exposição pública de exames/documentos de saúde.
2. **Needs Input:** Os rastros não registram se alternativas como sistema de arquivos compartilhado (ex.: Amazon EFS/NFS) para anexos, sessões no PostgreSQL ou *sticky sessions* no balanceador de carga foram avaliadas e formalmente descartadas.

## Decisão

Remover estado local persistente das instâncias da aplicação no mesmo movimento:

- **Anexos no Amazon S3:** Configurar o disco `s3` (`league/flysystem-aws-s3-v3`, com emulador S3 local no `docker-compose.yml`), gravar arquivos em bucket privado com bloqueio de acesso público, criptografia e IAM role restrita a `put`/`get`, e servir downloads exclusivamente via URL temporária pré-assinada (`temporaryUrl` com validade de 10 minutos, em `App\Anexos\ArmazenamentoAnexos`). Os cerca de 41 mil arquivos legados foram migrados por comando dedicado (`220dd2e`, posteriormente removido em `d7a7363`).
- **Sessões no Redis:** Alterar `SESSION_DRIVER` e `CACHE_DRIVER` para `redis` (`4e96d46`), reutilizando a instância gerenciada de Redis (ElastiCache).

## Consequências

### Positivas

- Habilitou a operação estável de múltiplas instâncias da aplicação atrás do balanceador de carga (duas instâncias restabelecidas em 2021-08-18).
- Maior segurança para documentos de saúde: o bucket permanece privado e os downloads expiram automaticamente em 10 minutos sem trafegar o binário pelo PHP-FPM no download.
- Eliminação do risco de perda de anexos ou sessões ao recriar contêineres da aplicação.

### Negativas

- Dependência adicional de armazenamento de objetos (Amazon S3 em produção e serviço S3 local no ambiente de desenvolvimento).
- Aumento do papel crítico do Redis, que passa a sustentar simultaneamente filas, cache e sessões de usuários do painel.

## Evidências

- **Commits:**
  - `72295a3` (2021-08-10) — `feat: disco s3 e serviço s3 local no compose`
  - `1eec607` (2021-08-11) — `feat: anexos no s3 com url temporária`
  - `220dd2e` (2021-08-12) — `chore: comando para migrar anexos locais para o s3`
  - `4e96d46` (2021-08-17) — `feat: sessões no redis`
- **Arquivos no repositório:**
  - `app/Anexos/ArmazenamentoAnexos.php`
  - `app/Http/Controllers/AnexoController.php`
  - `config/filesystems.php`
  - `config/session.php`
  - `docker-compose.yml`
  - `.env.example`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (mensagens de 2021-08-10 a 2021-08-19)
