# ADR-010: Criptografia em nível de campo para CPF e notas clínicas com busca via hash HMAC-SHA256

- **Status:** Accepted
- **Data:** 2022-05-03
- **Relações:**
  - relates to [ADR-011](ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)

## Contexto

Após o incidente de 2022-04-12 com o deploy em 380 schemas, a liderança consultou a Encarregada de Dados externa (DPO Paula Mendes, da Privacidade Consultoria) sobre a viabilidade jurídica, sob a LGPD, de abandonar a separação por schema por clínica e unificar os dados em um único schema.

Em 2022-05-03, a DPO respondeu por e-mail que a unificação não é proibida pela LGPD, mas remove a camada de proteção que vinha da separação física entre schemas. Por isso, impôs como condição prévia obrigatória que dados sensíveis e identificadores críticos — especificamente `cpf` e `notas_clinicas` — fossem criptografados pela aplicação em nível de campo antes de qualquer migração estrutural, preservando a funcionalidade de busca por CPF usada diariamente pela recepção.

## Opções consideradas

1. **Criptografia em nível de campo na aplicação (`encrypted` cast do Laravel) + coluna `cpf_hash` (HMAC-SHA256 com chave própria)**
   - Escolhida por atender exatamente às diretrizes da DPO: impede leitura em texto claro por acesso direto ao banco ou vazamento de query, mantém chave de hash separada do banco (`CPF_HASH_KEY`) e preserva busca exata por CPF.
2. **Confiar apenas na criptografia em repouso (disco) do Amazon RDS**
   - Explicitamente descartada pela DPO: protege apenas contra roubo físico de disco ou backup, mas não protege contra acesso direto via SQL, rotinas administrativas ou consultas mal escritas que exponham registros de outra clínica.
3. **Unificar o banco primeiro e criptografar os dados depois (ou fazer ambos simultaneamente)**
   - Explicitamente desencorajada pela DPO; adotou-se a execução sequencial (criptografia em produção e dados legados convertidos antes da unificação).

## Decisão

Implementar criptografia em nível de campo na camada de aplicação e busca determinística por hash:

- Aplicar o cast `encrypted` do Laravel nos atributos `Paciente::$cpf` e `Agendamento::$notas_clinicas` (alterando `cpf` para `text` na migration `2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`).
- Adicionar a coluna `cpf_hash` em `pacientes` (`2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`), calculada automaticamente no hook `saving` do model via `App\Criptografia\HashCpf::gerar()` usando `hash_hmac('sha256', $digitos, config('app.cpf_hash_key'))`.
- Criar o comando `App\Console\Commands\CriptografarDadosPacientes` (`1896d92`) para converter os dados existentes em todos os schemas antes da unificação de multi-tenancy ([ADR-011](ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)).

## Consequências

### Positivas

- Proteção efetiva de `cpf` e `notas_clinicas` contra leitura direta no banco de dados ou exposição em dumps/consultas SQL.
- Manutenção da busca exata por CPF no painel sem expor o valor em texto claro no banco.
- Cumprimento do pré-requisito da DPO que destravou a unificação do multi-tenancy ([ADR-011](ADR-011-multi-tenancy-schema-unico-com-tenant-id.md)).

### Negativas

- Impossibilidade de realizar buscas parciais (`LIKE`) ou ordenação no banco diretamente sobre `cpf` e `notas_clinicas`.
- Gestão adicional de segredos críticos (`APP_KEY` e `CPF_HASH_KEY`): perda ou rotação descoordenada dessas chaves compromete a leitura dos dados e a busca por CPF.
- Sobrecarga leve de CPU na serialização/criptografia de registros na aplicação.

## Evidências

- **Commits:**
  - `1be1d22` (2022-05-10) — `feat: criptografia de cpf e notas clínicas`
  - `98ff77d` (2022-05-12) — `feat: busca de paciente por cpf com hash`
  - `1896d92` (2022-05-17) — `chore: comando para criptografar dados existentes`
  - `0b019de` (2022-05-24) — `test: criptografia de campos e busca por cpf`
- **Arquivos no repositório:**
  - `app/Criptografia/HashCpf.php`
  - `app/Models/Paciente.php`
  - `app/Models/Agendamento.php`
  - `app/Console/Commands/CriptografarDadosPacientes.php`
  - `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`
  - `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
- **Rastros:**
  - `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail de Paula Mendes em 2022-05-03 e aceite de Rafael Lima em 2022-05-04)
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração")
