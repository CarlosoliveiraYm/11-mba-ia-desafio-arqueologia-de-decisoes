# ADR-014: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)

## Contexto e problema

Em 2022-04-12, o deploy da release 2.14 (coluna `convenio` em `agendamentos`) passou por 380 schemas de clínica em cerca de 5h30. Enquanto isso, as clínicas ainda não migradas tinham erro 500 no painel, no app e nos lembretes (`docs/postmortems/2022-04-12-deploy-travado.md`). A primeira ação do postmortem foi "Avaliar o modelo de multi-tenancy".

Na reunião de 2022-05-20, o Rafael listou os dois problemas que qualquer opção precisava resolver:

1. o tempo de migration cresce com o número de clínicas (380 na época, com previsão de passar de 600 até o fim de 2023);
2. durante o deploy há um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Opções consideradas

1. **(a) Manter um schema por clínica, com migrations em paralelo** (protótipo da Juliana: de 5h30 para cerca de 50 min com 8 processos).
2. **(b) Um banco por clínica.**
3. **(c) Schema único com Row Level Security (RLS) do Postgres.**
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.**

## Decisão

Opção (d) (ata de 2022-05-20). Todas as tabelas de clínica passam a ter `tenant_id`; uma trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant atual na requisição; os jobs carregam o `tenant_id` no payload; o `tenants:migrate` deixa de existir e volta o `php artisan migrate` normal.

Motivo da escolha: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto."

Descartes (ata):

- **(a)** "Só reduz o tempo; não muda a natureza do problema": o estado misto continua, e o paralelismo é limitado pela carga do banco no horário de uso; índices em paralelo "podem derrubar o desempenho para todos" (Thiago);
- **(b)** piora a migração (380 bancos) e complica custo e gestão de conexões, já que "o limite de conexões do RDS já é uma preocupação hoje";
- **(c)** conflita com o pool de conexões: uma requisição pode herdar a variável de sessão da anterior e enxergar outra clínica; além disso, "ninguém do time domina RLS". O Rafael registrou que a ideia "pode ser revisitada se o time ganhar experiência".

Condição: a unificação só começaria depois da criptografia de campos em produção e dos dados convertidos ([ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)). A janela de migração foi concluída num sábado, com "contagens batendo em todas as tabelas" (Thiago, #arquitetura, 2022-06-27).

## Divergência entre fontes

O motivo da mudança aparece de dois jeitos:

- **Ata de 2022-05-20:** o motivo é o deploy. A economia de RDS, citada pelo Thiago como "efeito colateral bem-vindo", é registrada como "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."
- **#geral, 2023-10-17:** a CEO, montando a apresentação para o conselho, escreve que "a unificação do banco foi pra economizar no RDS", e o Thiago responde "sim, a conta caiu bastante depois disso".

**Fonte adotada: a ata.** Ela é contemporânea à decisão, foi escrita como registro formal com todos os decisores presentes e trata exatamente esse ponto, negando a economia como motivo. A mensagem de 2023 é posterior em mais de um ano, foi escrita fora do contexto técnico e confirma um efeito (a conta caiu), não o motivo. O efeito de custo fica registrado como consequência positiva, não como razão.

## Consequências

### Positivas
- A migration roda uma vez só, sem estado misto por clínica (ata).
- Menos conexões e metadados no banco; a conta da infraestrutura caiu depois da mudança (Thiago, ata e #geral de 2023-10-17), como efeito, não como motivo.
- Testes de isolamento entre clínicas na suíte (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`), como pediram a ata e a DPO.

### Negativas
- Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. A mitigação combinada foi revisão obrigatória desses usos e testes de isolamento (ata, "Riscos discutidos").
- A separação física deixa de existir, o que aumenta o peso dos dados sensíveis em texto claro, mitigado pela [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md).
- A reescrita do `lembretes:enfileirar` na unificação introduziu um bug de fuso (comparação com o `now()` do Postgres em UTC) que fez lembretes saírem 3h adiantados até 2022-11-08 (#geral; correção em `81c9949`).
- A API identificou o tenant por header na primeira versão da unificação e passou a usar o dono do token Sanctum em `9356b12`.

## Evidências

- Rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md` (ata completa).
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md`.
- Rastro: `contexto/slack/arquitetura.md`, 2022-04-12, 2022-05-20 e 2022-06-27.
- Rastro: `contexto/slack/geral.md`, 2023-10-17 15:00–15:05 (divergência) e 2022-11-08 (bug de fuso).
- Commit `396964c` (2022-06-07): "feat: escopo global de tenant nos models", que cria `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php` e `app/Tenancy/TenantContext.php`.
- Commit `e75b0d0` (2022-06-08): `app/Http/Middleware/IdentificarTenant.php`.
- Commit `08fab1a` (2022-06-09): `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`.
- Commit `f60eb60` (2022-06-14): `app/Console/Commands/UnificarSchemas.php` (removido depois de executado em `d7a7363`).
- Commit `f61f605` (2022-06-21): "test: isolamento entre clínicas".
- Commit `827b1b7` (2022-06-28): "refactor: remove schema por clínica", com `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`.
- Commit `9356b12` (2022-07-12): "fix(api): tenant identificado pelo dono do token".
