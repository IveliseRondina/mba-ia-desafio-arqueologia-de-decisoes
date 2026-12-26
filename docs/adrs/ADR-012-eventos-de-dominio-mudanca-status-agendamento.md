# ADR-012: Desacoplamento de reações à mudança de status de agendamento via evento de domínio

- **Status:** Accepted
- **Data:** 2022-10-04

## Contexto

Até outubro de 2022, alterações de status de agendamentos eram gravadas diretamente nos controllers do painel (`AgendamentoController`) e da API (`Api\V1\AgendamentoController`). Em outubro de 2022, a transição de status foi centralizada no método `Agendamento::alterarStatus()` disparando o evento `App\Events\AgendamentoStatusAlterado`, inicialmente consumido pelo listener `RegistrarMudancaDeStatus` (`9c5c3ab`) e, em novembro de 2023, também pelo listener `AvisarListaEspera` (`3f24942`).

- **Needs Input:** Não existe nenhum rastro em `contexto/` (atas, e-mails ou Slack) discutindo a motivação para introduzir eventos de domínio nesse fluxo. Falta confirmar se havia um plano explícito de auditoria, webhooks ou novas reações futuras que justificou o padrão em outubro de 2022.

## Opções consideradas

- **Evento de domínio síncrono do Laravel (`AgendamentoStatusAlterado`) com listeners registrados em `EventServiceProvider`** — adotada.
- **Needs Input:** As fontes não registram se foram consideradas alternativas como chamadas diretas em um serviço de aplicação, Eloquent Observers ou listeners assíncronos (`ShouldQueue`) processados no worker Redis.

## Decisão

Centralizar a transição de status no método `Agendamento::alterarStatus(string $status)` e disparar o evento `App\Events\AgendamentoStatusAlterado` (carregando o agendamento e o status anterior), com listeners registrados explicitamente em `App\Providers\EventServiceProvider`:

- `App\Listeners\RegistrarMudancaDeStatus` (registra a transição no log de aplicação);
- `App\Listeners\AvisarListaEspera` (quando o status muda para `cancelado`, identifica entradas elegíveis na lista de espera da clínica e marca `avisado_em`).

## Consequências

### Positivas

- Desacoplamento entre a lógica de atualização de status (usada tanto no painel quanto na API) e os efeitos colaterais de auditoria e lista de espera.
- Facilitou adicionar a reação de lista de espera em novembro de 2023 (`3f24942`) sem alterar controllers nem o model `Agendamento`.

### Negativas

- Como os listeners são executados de forma síncrona no mesmo ciclo da requisição HTTP, falhas ou lentidão em listeners futuros podem impactar diretamente a latência ou o sucesso da operação de cancelamento/atualização.
- Fluxos orientados a eventos são menos explícitos na leitura linear do controller, exigindo inspeção do `EventServiceProvider`.

## Evidências

- **Commits:**
  - `8aad4ed` (2022-10-04) — `feat: evento de mudança de status do agendamento`
  - `9c5c3ab` (2022-10-06) — `feat: listener registra mudanças de status no log`
  - `3f24942` (2023-11-14) — `feat: avisa a lista de espera quando um agendamento é cancelado`
- **Arquivos no repositório:**
  - `app/Events/AgendamentoStatusAlterado.php`
  - `app/Models/Agendamento.php`
  - `app/Listeners/RegistrarMudancaDeStatus.php`
  - `app/Listeners/AvisarListaEspera.php`
  - `app/Providers/EventServiceProvider.php`
- **Rastros:** Nenhum rastro em `contexto/` ou `docs/` aborda esta decisão (`Needs Input`).
