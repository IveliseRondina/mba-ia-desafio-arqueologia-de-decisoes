# ADR-013: Busca full-text de pacientes com Laravel Scout e Meilisearch

- **Status:** Rejected
- **Data:** 2023-05-09

## Contexto

Em maio de 2023, clínicas maiores relataram limitações na busca de pacientes por nome no painel: quando a recepção digitava o nome com erros de grafia ou sem acentuação (por exemplo, "Joao Sauza" em vez de "João Souza"), o registro não era encontrado.

Marcos Teixeira e Thiago Fonseca propuseram realizar uma prova de conceito de duas semanas utilizando Laravel Scout com o motor de busca Meilisearch para avaliar tolerância a erros de digitação e acentos.

## Opções consideradas

1. **Adotar Laravel Scout + Meilisearch como serviço dedicado de busca**
   - Testada em PoC entre 2023-05-16 e 2023-06-06 (contêiner Meilisearch ao lado do worker e indexação do model `Paciente`). **Rejeitada** ao fim do experimento.
2. **Manter a busca de pacientes diretamente no PostgreSQL (com eventual melhoria futura do filtro no banco)**
   - **Mantida** após a rejeição da PoC, considerada suficiente para a volumetria atual (maior clínica com cerca de 30 mil pacientes).

## Decisão

**Rejeitar** a adoção de Laravel Scout e Meilisearch em produção e reverter integralmente os commits da PoC (`a9de541`, `307e564`, `c99efbb`), mantendo a busca por nome diretamente no PostgreSQL.

Durante o teste de duas semanas, o Meilisearch reiniciou de madrugada e perdeu atualizações do índice da clínica Serra Azul, deixando pacientes recém-cadastrados invisíveis na busca até reindexação manual. O time concluiu que o ganho prático para o volume atual não compensava o custo operacional de manter um novo serviço com estado (gerenciamento de índice, reindexação em falhas, backup e alertas).

## Consequências

### Positivas

- Evitou adicionar um novo serviço stateful à infraestrutura de produção (menos superfície de falha, monitoramento e backup).
- Eliminou o risco de inconsistência entre o banco PostgreSQL e um índice de busca externo.

### Negativas

- A busca por nome no painel continua sem tolerância nativa a erros de digitação (typos) e acentuação enquanto não forem implementadas melhorias diretamente no PostgreSQL (como `unaccent` ou `pg_trgm`).

## Evidências

- **Commits:**
  - `a08461f` (2023-05-16) — `feat: busca de pacientes com scout (poc)`
  - `0494bd3` (2023-05-16) — `chore: meilisearch no compose`
  - `8629f57` (2023-05-18) — `feat: indexa pacientes no meilisearch`
  - `a9de541` (2023-06-06) — `Revert "feat: indexa pacientes no meilisearch"`
  - `307e564` (2023-06-06) — `Revert "chore: meilisearch no compose"`
  - `c99efbb` (2023-06-06) — `Revert "feat: busca de pacientes com scout (poc)"`
- **Arquivos no repositório:**
  - `config/scout.php` (histórico do git)
  - `docker-compose.yml`
  - `app/Models/Paciente.php`
  - `app/Http/Controllers/PacienteController.php`
- **Rastros:**
  - `contexto/slack/geral.md` (mensagens de 2023-05-09, 2023-05-18, 2023-05-24, 2023-06-06 e 2023-06-07)
