# ADR-006: API REST versionada por URL (/api/v1) dentro do monólito para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md)
  - relates to [ADR-007](ADR-007-autenticacao-api-paciente-com-laravel-sanctum.md)

## Contexto

Em fevereiro de 2021, a Horalis definiu o escopo da primeira versão do aplicativo mobile do paciente (ver horários livres, marcar consulta, consultar agendamentos e cancelar). Até então, toda a interface do sistema era composta apenas por páginas Blade voltadas à recepção das clínicas.

Como aplicativos distribuídos nas lojas (App Store / Google Play) não permitem forçar atualização imediata — havendo pacientes que permanecem meses em versões antigas —, o contrato da API não poderia sofrer quebras incompatíveis sem convivência de versões.

## Opções consideradas

1. **API REST no mesmo monólito Laravel com versão na URL (`/api/v1/...`)**
   - Escolhida por simplicidade de roteamento em `routes/api.php`, visibilidade imediata da versão nos logs HTTP e facilidade de configuração via `base_url` no aplicativo mobile.
2. **API REST com versionamento via cabeçalho HTTP**
   - Considerada por Marcos Teixeira como mais "correta", porém descartada por piorar a legibilidade em logs e complicar o roteamento em comparação ao prefixo na URL.
3. **API GraphQL (mencionada nos "Próximos passos" de `docs/ARQUITETURA.md` em 2019)**
   - **Needs Input:** Embora `docs/ARQUITETURA.md` (julho de 2019) previsse um app React Native consumindo uma API GraphQL, os rastros de 2021 não registram se GraphQL chegou a ser reavaliado nem o motivo pelo qual foi abandonado em favor de REST.
   - **Needs Input:** Também não há registro nas fontes sobre se chegou a ser cogitado criar um serviço/repositório separado para a API em vez de hospedá-la no mesmo monólito.

## Decisão

Expor a API do aplicativo do paciente diretamente a partir do monólito Laravel em `routes/api.php`, seguindo estilo REST JSON com versionamento explícito na URL sob o prefixo `/api/v1` e controllers dedicados em `App\Http\Controllers\Api\V1\`.

Caso mudanças incompatíveis se tornem necessárias no futuro, novos endpoints devem ser publicados sob `/api/v2`, mantendo `/api/v1` ativa até a migração da base de usuários do app.

## Consequências

### Positivas

- Reaproveitamento imediato dos models, banco de dados, filas e regras de negócio já existentes no monólito.
- Rastreabilidade direta da versão nos logs de acesso e simplicidade no cliente mobile.
- Contrato estável: até a versão 3.0 do aplicativo (registrada em agosto de 2023), a `/api/v1` continuou atendendo sem necessidade de criar `/api/v2`.

### Negativas

- O monólito passou a atender dois perfis distintos de cliente (painel web stateful em Blade e API mobile stateless em JSON), exigindo cuidados com duplicação de regras (como ocorreu no cálculo de disponibilidade, unificado apenas em 2025 em `e3b2252`/`8cd4f7d`).
- Incidentes de banco ou deploy no monólito afetam simultaneamente o painel da recepção e o app do paciente (como visto no incidente de 2022-04-12).

## Evidências

- **Commits:**
  - `4381c6b` (2021-03-02) — `feat(api): instala sanctum`
  - `e75f608` (2021-03-04) — `feat(api): login do paciente por token`
  - `c1f87bc` (2021-03-09) — `feat(api): horários livres do profissional`
  - `5d1b376` (2021-03-11) — `feat(api): agendamentos do paciente`
  - `b267361` (2021-03-17) — `feat(api): cancelamento pelo app`
- **Arquivos no repositório:**
  - `routes/api.php`
  - `app/Http/Controllers/Api/V1/AuthController.php`
  - `app/Http/Controllers/Api/V1/AgendamentoController.php`
  - `app/Http/Controllers/Api/V1/HorarioController.php`
  - `app/Http/Resources/AgendamentoResource.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (mensagens de 2021-02-17, 2021-03-24 e 2023-08-01)
  - `docs/ARQUITETURA.md` (seção "Próximos passos", citando GraphQL em 2019)
