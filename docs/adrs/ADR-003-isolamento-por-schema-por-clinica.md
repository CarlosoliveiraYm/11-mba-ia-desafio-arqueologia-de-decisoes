# ADR-003: Isolamento de dados com um schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO)
- **Relações:**
  - superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema guarda dados de saúde de pacientes, que a LGPD trata como sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra" (ata do kickoff, seção 3).

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`) no mesmo banco, com as mesmas tabelas em cada um.
2. **Banco único com uma coluna `clinica_id`** em cada tabela, filtrada nas consultas.

## Decisão

Opção 1. Cada clínica ganha o próprio schema, e a aplicação identifica a clínica pelo usuário logado e aponta para o schema certo em cada requisição.

A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica" (ata). O `docs/ARQUITETURA.md` repete o motivo: "um filtro esquecido numa consulta não tem como mostrar o paciente de outra clínica. Essa foi a orientação do advogado da empresa."

Implementação: o middleware `DefinirSchemaTenant` troca o `search_path` para `clinica_<slug>, public`; as migrations das tabelas da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `tenants:migrate`; clínicas novas são criadas por `tenants:criar`.

## Consequências

### Positivas
- Uma consulta sem filtro não enxerga dados de outra clínica (ata; ARQUITETURA).

### Negativas
- Já na ata, o Rafael previu a necessidade de rodar migrations em todos os schemas e de criar schema para cada clínica nova.
- O tempo de migração cresce com o número de clínicas. Em 2022-04-12, com 380 schemas a ~50 s cada, o `tenants:migrate` levou cerca de 5h30, e as clínicas ainda não migradas ficaram com erro 500 durante o processo (`docs/postmortems/2022-04-12-deploy-travado.md`).
- Durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo (postmortem; ata de 2022-05-20).
- Esses problemas levaram à substituição desta decisão pela [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md), cuja migração terminou em 2022-06-27 (#arquitetura) e cujo código removeu o schema por clínica em `827b1b7`.

## Evidências

- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção "3. Dados das clínicas e LGPD".
- Rastro: `docs/ARQUITETURA.md`, seção "Banco de dados e clínicas".
- Rastro: `contexto/slack/arquitetura.md`, 2019-05-14 (middleware setando o `search_path`; `tenants:migrate` funcionando).
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md`.
- Commit `3b304c1` (2019-05-06): "wip tenancy", que cria `database/migrations/2019_05_06_140000_create_tenants_table.php`.
- Commit `7a4da6a` (2019-05-08): "schema por clinica: migrations da clinica separadas e search_path no middleware", que cria `app/Http/Middleware/DefinirSchemaTenant.php` e `app/Tenancy/GerenciadorSchemas.php`.
- Commit `797ec44` (2019-05-10): `app/Console/Commands/TenantsMigrate.php`.
- Commit `47031f4` (2019-05-17): comando para criar clínica nova (`tenants:criar`).
- Commit `827b1b7` (2022-06-28): "refactor: remove schema por clínica".
