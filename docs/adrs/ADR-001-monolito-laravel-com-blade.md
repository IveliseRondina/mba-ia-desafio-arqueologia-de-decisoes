# ADR-001: Arquitetura em monólito Laravel com renderização server-side em Blade

- **Status:** Accepted
- **Data:** 2019-04-01
- **Relações:**
  - relates to [ADR-006](ADR-006-api-rest-versionada-por-url-no-monolito.md)

## Contexto

Em abril de 2019, a Horalis iniciou o desenvolvimento de seu MVP para três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar), com prazo inegociável de três meses para entrada em produção no início de julho — quando passaria a vigorar a primeira mensalidade.

O time técnico era composto por apenas duas pessoas (Rafael Lima, CTO, e Juliana Prado, desenvolvedora). O escopo inicial consistia em telas administrativas de formulários e listagens para a recepção (agenda por profissional, cadastro de pacientes, marcação/cancelamento e relatórios simples), sem exigência de interface altamente dinâmica.

## Opções consideradas

1. **Monólito em PHP com Laravel e telas server-side em Blade (sem front-end separado)**
   - Stack já dominada por Rafael e Juliana, permitindo entrega imediata sem curva de aprendizado nem manutenção de dois projetos distintos (API + SPA).
2. **Back-end em Node.js com SPA em React**
   - Descartada porque ninguém no time possuía experiência prática com essa combinação e o prazo de três meses do MVP não comportava a curva de aprendizado.

## Decisão

Adotar uma arquitetura monolítica em PHP com o framework Laravel e renderização server-side usando templates Blade, removendo o scaffolding de front-end JavaScript/Vue do skeleton inicial (`package.json`, `webpack.mix.js`, `resources/js/`).

A decisão incluiu PostgreSQL como banco de dados relacional e hospedagem inicial em VPS única. Embora `docs/ARQUITETURA.md` (julho de 2019) tenha listado nos "Próximos passos" a intenção de separar a agenda em um microsserviço em 2020, essa separação nunca ocorreu e o sistema permanece como monólito Laravel + Blade no painel web.

## Consequências

### Positivas

- Entrega do MVP dentro do prazo de três meses (em produção em 2019-07-01).
- Simplicidade operacional e de desenvolvimento: um único repositório, um único ciclo de deploy e ausência de pipeline de build de front-end.
- Produtividade imediata aproveitando a experiência prévia do time com PHP e Laravel.

### Negativas

- Menor interatividade no painel web em comparação a uma SPA.
- Quando surgiu a necessidade do aplicativo mobile do paciente em 2021, foi preciso introduzir uma camada de API JSON dedicada no mesmo monólito ([ADR-006](ADR-006-api-rest-versionada-por-url-no-monolito.md)), convivendo com as rotas Blade.

## Evidências

- **Commits:**
  - `c5c258b` (2019-04-01) — `projeto inicial (laravel 5.8)`
  - `92b00f0` (2019-04-01) — `remove frontend do skeleton, vamos de blade puro`
- **Arquivos no repositório:**
  - `composer.json`
  - `routes/web.php`
  - `resources/views/layouts/painel.blade.php`
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2: "Stack e forma de construir o sistema")
  - `docs/ARQUITETURA.md` (seções "Visão geral" e "Próximos passos")
  - `contexto/slack/arquitetura.md` (mensagem de 2019-07-01 confirmando o MVP no ar)
