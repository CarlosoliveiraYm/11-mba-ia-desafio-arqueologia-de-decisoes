# ADR-013: Criptografia de CPF e notas clínicas em nível de campo, com hash do CPF para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), por orientação de Paula Mendes (DPO, consultoria externa)
- **Relações:**
  - nenhuma declarada nesta ADR

## Contexto e problema

Depois do incidente de 2022-04-12, a equipe passou a avaliar a unificação dos dados das clínicas num único schema (ver [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)). A DPO foi consultada. Em e-mail de 2022-05-03, ela disse que a unificação "não é proibida, mas muda o nível de proteção que hoje vem 'de graça' pela separação".

## Opções consideradas

1. **Contar só com a criptografia em repouso do banco gerenciado** (disco do RDS já criptografado).
2. **Criptografia em nível de campo** do CPF e das notas clínicas pela aplicação, com um hash com chave (HMAC) do CPF para permitir a busca.

## Decisão

Opção 2. Na resposta de 2022-05-04, o Rafael escreveu: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu."

Motivos (e-mail da DPO):

- a opção 1 "protege contra outro tipo de risco (alguém levar o disco ou um backup)", mas "não protege contra acesso pela aplicação nem contra consultas", inclusive "uma consulta mal escrita que traga registros de outra clínica";
- a busca por CPF precisa continuar funcionando, daí a "impressão digital" do CPF com chave secreta separada do banco;
- a ordem importa: "Unificar só depois que isso estiver pronto", sem "criptografar depois".

Implementação: cast `encrypted` do Laravel em `pacientes.cpf` e `agendamentos.notas_clinicas`; coluna `cpf_hash` com HMAC-SHA256 e chave própria (`CPF_HASH_KEY`, `config('app.cpf_hash_key')`); comando para converter os dados existentes. A ata de 2022-05-20 registra os casts e o `cpf_hash` em produção desde 17/05.

## Consequências

### Positivas
- Quem acessa a tabela diretamente vê só o texto cifrado do CPF e das notas clínicas (e-mail da DPO, item 1).
- A busca exata por CPF continua funcionando pelo `cpf_hash` (`app/Criptografia/HashCpf.php`).
- Condição cumprida para a unificação do schema ([ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).

### Negativas
- Não é possível buscar por parte do CPF nem ordenar ou filtrar por ele no banco, só por igualdade de hash.
- Duas chaves para guardar fora do banco (a do `APP_KEY` para o cast `encrypted` e a do `CPF_HASH_KEY`). Perder ou trocar uma delas sem reprocessar os dados torna os dados ilegíveis ou a busca inútil.
- A coluna `cpf` teve de virar `text` para caber o valor cifrado (`database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`).

## Evidências

- Rastro: `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail da DPO de 2022-05-03, resposta do Rafael e encaminhamento ao time de 2022-05-04).
- Rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md`, seção "Condição para a migração".
- Commit `1be1d22` (2022-05-10): "feat: criptografia de cpf e notas clínicas", em `app/Models/Paciente.php` e `app/Models/Agendamento.php`.
- Commit `98ff77d` (2022-05-12): "feat: busca de paciente por cpf com hash", que cria `app/Criptografia/HashCpf.php` e `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Commit `1896d92` (2022-05-17): `app/Console/Commands/CriptografarDadosPacientes.php`.
- Commit `0b019de` (2022-05-24): testes de criptografia e busca por CPF.
