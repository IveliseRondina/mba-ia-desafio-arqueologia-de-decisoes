# ADR-014: WhatsApp via Meta Cloud API direta como canal principal de lembretes com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-05
- **Relações:**
  - amends [ADR-005](ADR-005-abstracao-de-canais-de-lembrete-e-sms-twilio.md)

## Contexto

Embora a adoção de SMS via Twilio ([ADR-005](ADR-005-abstracao-de-canais-de-lembrete-e-sms-twilio.md)) tenha melhorado a entrega em relação ao e-mail, o SMS permanecia caro por mensagem e apresentava taxa de leitura inferior ao WhatsApp. Em um piloto conduzido com 40 clínicas entre julho e agosto de 2023, o envio de lembretes por WhatsApp reduziu a taxa de faltas de 18% (com SMS) para 11%.

Em setembro de 2023, o time decidiu promover o WhatsApp a canal principal de lembretes em todas as clínicas, mantendo SMS como fallback para pacientes sem opt-in ou em caso de falha na entrega. Meses depois (`5b4aca3` em 2023-12-05), o canal legado de e-mail (`EmailCanal`) foi removido do código, e o Mailhog foi retirado do `docker-compose.yml` (`9ca4b39`).

## Opções consideradas

1. **Integração direta com a WhatsApp Cloud API da Meta + cadeia de fallback para SMS (`CanalComFallback`)**
   - Escolhida por evitar intermediação de terceiros (reduzindo custo por mensagem e exposição de dados de pacientes), exigindo apenas template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.
2. **Integração via BSP (Business Solution Provider) intermediário**
   - Avaliados dois BSPs e **descartados** por cobrarem taxa adicional por mensagem sobre o valor da Meta e por introduzirem mais um intermediário armazenando dados de pacientes.
3. **Manter apenas SMS via Twilio**
   - **Descartada** devido ao custo por mensagem e à taxa de faltas significativamente maior (18% contra 11% no piloto de WhatsApp).

## Decisão

Emendar a arquitetura de canais da [ADR-005](ADR-005-abstracao-de-canais-de-lembrete-e-sms-twilio.md) reaproveitando a interface `CanalLembrete`:

- Implementar `App\Lembretes\Canais\WhatsAppCloud` integrando diretamente via HTTP com a Meta Graph/Cloud API usando template aprovado (`pt_BR`).
- Adicionar controle explícito de consentimento (`aceita_whatsapp`) no cadastro de pacientes (`e1dc55f`).
- Introduzir o decorator `App\Lembretes\CanalComFallback` e a fábrica `App\Lembretes\FabricaDeCanais` (`16d93d2`) para tentar o envio na ordem configurada (`['whatsapp', 'sms']`): se o paciente não tiver `aceita_whatsapp` ou se o envio pelo WhatsApp falhar, o sistema registra um warning e cai automaticamente para `SmsTwilio`.
- Descontinuar o canal de e-mail para lembretes (`5b4aca3`, removendo `EmailCanal`).

## Consequências

### Positivas

- Redução expressiva na taxa de faltas comprovada no piloto (de 18% para 11%).
- Eliminação de custos de intermediação de BSP e menor exposição de dados pessoais a terceiros.
- Resiliência na entrega garantida pelo fallback automático para SMS.
- Validação prática da abstração `CanalLembrete` criada em 2020, sem alterações estruturais no job `EnviarLembreteAgendamento`.

### Negativas

- Dependência de aprovação prévia de templates no gerenciador da Meta e de manutenção de credenciais/versão da Graph API.
- Necessidade de coletar e manter atualizado o consentimento (`aceita_whatsapp`) no painel e no aplicativo do paciente.
- Operação simultânea de dois provedores externos de mensageria (Meta Cloud API e Twilio).

## Evidências

- **Commits:**
  - `174d1ba` (2023-09-05) — `feat: canal de whatsapp pela cloud api`
  - `e1dc55f` (2023-09-06) — `feat: opt-in de whatsapp no cadastro do paciente`
  - `16d93d2` (2023-09-12) — `feat: whatsapp como canal principal com fallback para sms`
  - `0e38e8f` (2023-09-19) — `test: fallback dos canais de lembrete`
  - `5b4aca3` (2023-12-05) — `chore: remove canal de e-mail dos lembretes`
- **Arquivos no repositório:**
  - `app/Lembretes/Canais/WhatsAppCloud.php`
  - `app/Lembretes/CanalComFallback.php`
  - `app/Lembretes/FabricaDeCanais.php`
  - `config/lembretes.php`
  - `app/Models/Paciente.php`
  - `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`
- **Rastros:**
  - `contexto/slack/geral.md` (mensagens de 2023-09-12 e 2023-09-13)
