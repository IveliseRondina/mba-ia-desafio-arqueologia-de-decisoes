# Arqueologia de Decisões — Horalis

Documentação arquitetural reconstruída do sistema legado **Horalis** (2019–2025), elaborada para o desafio do módulo **Design Docs com IA** (MBA em Engenharia de Software com IA — Full Cycle).

> Enunciado original do desafio: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes)

---

## Como navegar esta entrega (ordem sugerida de leitura)

1. **[`docs/HLD.md`](docs/HLD.md)** — Comece pelo retrato da arquitetura **atual** (`HEAD`), cobrindo objetivo técnico, topologia de containers, componentes internos, fluxos de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos técnicos identificados no código.
2. **[`docs/c4/`](docs/c4/)** — Visualize o mesmo sistema atual nos três níveis do modelo C4 (PlantUML):
   - [`docs/c4/horalis-c1.puml`](docs/c4/horalis-c1.puml) — Nível 1: Contexto do Sistema (pessoas e sistemas externos atuais).
   - [`docs/c4/horalis-c2.puml`](docs/c4/horalis-c2.puml) — Nível 2: Containers (com tecnologias e protocolos em todas as relações).
   - [`docs/c4/horalis-c3.puml`](docs/c4/horalis-c3.puml) — Nível 3: Componentes do container da aplicação Laravel.
3. **[`docs/adrs/README.md`](docs/adrs/README.md)** — Porta de entrada das decisões arquiteturais: linha do tempo completa (2019–2025), grafo Mermaid de relações (`supersedes`, `amends`, `depends on`, `relates to`) e a tabela de candidatos descartados pela **regra dos 3 Es**.
4. **[`docs/adrs/ADR-001` a `ADR-014`](docs/adrs/)** — As 14 ADRs individuais em formato MADR, cada uma ancorada em hashes de commit verificados, caminhos de arquivo reais, rastros de `contexto/` e `docs/`, marcações `Needs Input` onde há lacunas e registro de divergência entre fontes.

---

## Ferramentas de IA utilizadas e papel de cada uma

| Ferramenta | Papel no processo |
|------------|-------------------|
| **Antigravity (agente com Gemini + acesso a terminal e leitura de arquivos)** | Condução integrada da investigação: execução de comandos `git log` / `git show`, leitura integral dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`), inspeção do código no `HEAD`, redação iterativa das ADRs, HLD e diagramas C4, além da execução dos scripts de validação de evidências. |
| **Kroki / compilador PlantUML (validação automatizada)** | Compilação remota dos arquivos `docs/c4/horalis-c{1,2,3}.puml` com a biblioteca oficial `C4-PlantUML` para garantir ausência de erros de sintaxe. |
| **Revisão humana (condução crítica)** | Definição do método de investigação, aplicação da regra dos 3 Es, confronto de cada afirmação da IA contra os commits e rastros primários, identificação de `Needs Input` e validação final das restrições do repositório. |

---

## Como o trabalho foi organizado

A investigação seguiu uma sequência rigorosa de **coleta → cruzamento → escrita → validação**, evitando escrever qualquer documentação antes de conhecer tanto o passado (histórico Git + rastros) quanto o presente (`HEAD`):

1. **Clonagem completa e inventário do histórico Git:** extração dos 163 commits em ordem cronológica (`git log --reverse --format="%h | %ad | %an | %s" --date=short`), preservando o histórico base intacto.
2. **Leitura integral dos rastros:** leitura de `contexto/LEIA-ME.md`, das atas de 2019 e 2022, do e-mail da DPO (2022-05-03), do postmortem de 2022-04-12, de `docs/ARQUITETURA.md` (2019) e dos exports completos de `#arquitetura` e `#geral`.
3. **Inspeção do estado atual (`HEAD`) e dos diffs históricos:** mapeamento de `app/`, `routes/`, `config/`, `database/migrations/`, `docker-compose.yml` e `.env.example`, além de `git show --stat` nos commits candidatos para separar decisões estruturais de refatorações, bugfixes e ajustes operacionais.
4. **Triagem pela regra dos 3 Es e redação das ADRs (`docs/adrs/`):** consolidação de 14 ADRs em ordem cronológica (uma decisão por ADR), garantindo relações bidirecionais (`supersedes`/`superseded by`, `amends`/`amended by`) e criação do índice `docs/adrs/README.md` com grafo Mermaid sincronizado e 6 candidatos descartados justificados.
5. **Produção do HLD e dos diagramas C4 (níveis 1 a 3):** redação de `docs/HLD.md` linkando as ADRs vigentes e modelagem dos arquivos `horalis-c1.puml`, `horalis-c2.puml` e `horalis-c3.puml` refletindo estritamente o `HEAD`.
6. **Validação automatizada de evidências, PlantUML e restrições:** checagem de 100% dos hashes com `git cat-file -e`, de 100% dos caminhos com `git log main --oneline -- <caminho>`, compilação dos `.puml` e verificação de `git diff --stat` fora dos arquivos permitidos.

---

## Prompts utilizados / adaptados

### Prompt 1 — Levantamento de candidatas a ADR com trava anti-alucinação

```text
Analise o histórico completo do git (163 commits) e todos os arquivos de contexto/ e docs/
da Horalis. Liste todas as decisões candidatas a ADR em ordem cronológica, separando-as
em dois grupos pela regra dos 3 Es (Estrutural, Evidente, Estável):
1) Decisões que pedem ADR (uma decisão por item, sem juntar decisões distintas).
2) Candidatos descartados (bugfixes, formatação, upgrades de versão, ajustes operacionais
   ou refatorações internas), com a justificativa pelos 3 Es.

Regras obrigatórias:
- Para cada item, cite apenas hashes de commit e caminhos de arquivo verificados no git.
- Para cada afirmação sobre "por quê" ou "alternativas consideradas", cite o arquivo e a
  data exata do rastro. Se não houver rastro sustentando o motivo ou as alternativas,
  marque explicitamente como Needs Input em vez de inferir.
- Sinalize qualquer contradição entre fontes (ex.: ata vs Slack).
```

### Prompt 2 — Auditoria do estado atual (HEAD) para HLD e C4

```text
Inspecione exclusivamente o código no HEAD (docker-compose.yml, composer.json, .env.example,
routes/, app/, config/ e database/migrations/) e produza o docs/HLD.md e os diagramas
PlantUML C4 (horalis-c1.puml, horalis-c2.puml e horalis-c3.puml).

Regras obrigatórias:
- Não inclua nenhum componente, canal ou serviço descontinuado no histórico (como schema
  por clínica, Mailhog, EmailCanal, Meilisearch/Scout, scripts de VPS ou GraphQL).
- No C2, informe protocolo/tecnologia em todas as relações.
- Linke as ADRs vigentes em cada decisão arquitetural descrita no HLD.
- Na seção de Riscos do HLD, liste apenas riscos comprováveis diretamente no código do HEAD
  (sem propor nem aplicar alterações no código-fonte).
```

---

## Erros concretos da IA identificados e corrigidos

### 1. Confundir efeito colateral (economia no RDS) com o motivo real da unificação do banco (ADR-011)

- **O que a IA tendeu a afirmar:** Ao resumir as mensagens do Slack `#geral`, a primeira síntese listou "redução de custos no Amazon RDS" como um dos motivos principais para abandonar o modelo de um schema por clínica.
- **Evidência que denunciou o erro:** Em `contexto/slack/geral.md` (2023-10-17), Helena Duarte realmente afirma que *"a unificação do banco foi pra economizar no RDS"*. Porém, a ata contemporânea da decisão (`contexto/atas/2022-05-20-reuniao-tenancy.md`) registra explicitamente: ***"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy"*** — corroborado pelo postmortem `docs/postmortems/2022-04-12-deploy-travado.md` (5h30 de indisponibilidade parcial em 380 schemas).
- **Correção feita:** A `ADR-011` passou a adotar a ata de 2022-05-20 e o postmortem como fontes primárias, documentando a fala de 2023-10-17 na seção dedicada **Divergência entre fontes**.

### 2. Preencher lacunas sem rastro com justificativas "plausíveis" (AWS e eventos de domínio)

- **O que a IA tendeu a afirmar:** Ao rascunhar as decisões de migração para AWS (`ADR-008`) e de adoção do evento `AgendamentoStatusAlterado` (`ADR-012`), a tendência natural do modelo foi justificar a AWS por "requisitos de SLA e escalabilidade multi-região" e o evento por "preparação para arquitetura orientada a eventos / webhooks", explicações plausíveis mas inexistentes nos arquivos.
- **Evidência que denunciou o erro:** Em `contexto/slack/arquitetura.md` (2021-06-07), Rafael apenas comunica o fato consumado (*"a migração da VPS pra AWS terminou na sexta"*), sem discutir critérios ou provedores alternativos. Para `AgendamentoStatusAlterado` (`8aad4ed`, `9c5c3ab`, `3f24942`), uma busca em toda a pasta `contexto/` não retornou nenhuma menção.
- **Correção feita:** Removemos qualquer inferência não comprovada e inserimos marcações explícitas de **`Needs Input`** detalhando exatamente quais perguntas seguem em aberto nas `ADR-003`, `ADR-006`, `ADR-008`, `ADR-009` e `ADR-012`.

### 3. Classificar ajustes operacionais e refatorações internas como ADRs

- **O que a IA tendeu a afirmar:** Em uma triagem inicial do histórico, a IA sugeriu criar ADRs para a troca do `php-cs-fixer` pelo Laravel Pint (`d179407`), para o ajuste de `timeout`/`tries`/`backoff` nos jobs (`83763e2`) e para a extração de `App\Agenda\Disponibilidade` (`e3b2252`), por possuírem commits dedicados ou threads no Slack.
- **Evidência que denunciou o erro:** A inspeção dos diffs (`git show --stat`) e o filtro pela **regra dos 3 Es** mostraram que formatação de código, calibração reversível de parâmetros de worker e extração de serviço interno não alteram fronteiras arquiteturais, topologia ou contratos públicos.
- **Correção feita:** Todos esses casos foram excluídos do conjunto de ADRs e documentados com evidências na tabela de **Candidatos avaliados que não pedem ADR** em [`docs/adrs/README.md`](docs/adrs/README.md).
