# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:**
  - nenhuma declarada nesta ADR

## Contexto e problema

O MVP precisava de um banco relacional para agenda, pacientes e agendamentos. Na ata do kickoff, o banco aparece em "Outros pontos de stack" como algo já resolvido: "Banco: Postgres (o Rafael já deixou configurado)". O commit inicial, um dia antes da reunião, já trazia `DB_CONNECTION=pgsql` e um serviço `postgres:11` no `docker-compose.yml`.

## Opções consideradas

- **PostgreSQL**, a escolhida.
- **Needs Input:** as fontes não registram nenhuma alternativa avaliada (MySQL, por exemplo, padrão comum do Laravel) nem se houve comparação.

## Decisão

Usar PostgreSQL como banco único da aplicação.

**Needs Input:** o motivo da escolha não está em nenhuma fonte. A ata só registra que o Rafael "já deixou configurado", e o `docs/ARQUITETURA.md` diz apenas "O banco é PostgreSQL". Falta saber se a escolha veio de experiência prévia, de algum recurso específico do Postgres (como os schemas usados na [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)) ou de outro fator. Não se deve presumir que os schemas foram o motivo: a decisão pelo isolamento por schema aparece na mesma ata, mas depois e sem ligação explícita com a escolha do banco.

## Consequências

### Positivas
- Viabilizou o isolamento por schema (`search_path`) adotado na [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md).
- O banco seguiu o mesmo ao longo de toda a história, com upgrades de versão (13 em `ea99585`, 15 em `3962b4f`, 16 em `c83bd4a`) e migração para o RDS gerenciado ([ADR-010](ADR-010-hospedagem-na-aws.md)).

### Negativas
- O `now()` do Postgres roda em UTC, e uma comparação feita no banco contra horários gravados no horário de Brasília fez lembretes saírem 3h adiantados em 2022 (#geral, 2022-11-08; correção em `81c9949`). Esse é um efeito do uso, não da escolha em si.

## Evidências

- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2, "Outros pontos de stack".
- Rastro: `docs/ARQUITETURA.md`, seção "Banco de dados e clínicas".
- Commit `c5c258b` (2019-04-01): `.env.example` com `DB_CONNECTION=pgsql` e `docker-compose.yml` com `postgres:11`.
- Arquivos no HEAD: `config/database.php`, `docker-compose.yml` (serviço `postgres`, `postgres:16.15-alpine`).
