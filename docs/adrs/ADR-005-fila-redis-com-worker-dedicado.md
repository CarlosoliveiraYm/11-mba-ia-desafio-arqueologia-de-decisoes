# ADR-005: Fila no Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - supersedes [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md)

## Contexto e problema

Em fevereiro de 2020, o comando síncrono de lembretes ([ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md)) passou a levar mais que o intervalo do cron: 14 minutos numa execução, contra o intervalo de 10. Execuções sobrepostas pegavam os mesmos agendamentos, e pacientes recebiam o lembrete duas ou três vezes. A Clínica Movimento reclamou (#arquitetura, 2020-02-11).

O paliativo `withoutOverlapping` foi avaliado: "resolve a duplicação, não o tempo", porque a execução seguinte só pula e os lembretes atrasam (Juliana). A decisão foi "tirar o envio de dentro do comando", com o `withoutOverlapping` entrando junto (Rafael).

## Opções consideradas

1. **Fila com driver `database`** (tabela `jobs` no Postgres).
2. **Fila no Amazon SQS.**
3. **Fila no Redis** com um worker em contêiner separado.

## Decisão

Opção 3: Redis + worker dedicado. O comando passa a se chamar `lembretes:enfileirar`, só seleciona o que precisa sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá". Uma trava no cache por agendamento evita despachar o mesmo lembrete duas vezes se o worker atrasar.

Motivos do descarte das outras opções (#arquitetura, 2020-02-12):

- **database:** "o worker fica fazendo polling e lock na tabela jobs o tempo todo, isso pesaria no Postgres, que já fica apertado na VPS de tarde", além da dúvida sobre em qual schema a tabela ficaria (Rafael);
- **SQS:** "a gente nem tá na aws"; "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Juliana e Rafael);
- **Redis:** "é leve" (Juliana); sobe um contêiner na VPS (Marcos).

## Consequências

### Positivas
- O `lembretes:enfileirar` passou a rodar em 3 segundos (Juliana, 2020-02-17), e não houve mais reclamação de duplicado (Marcos, 2020-02-18).
- Os jobs falhos ficaram no Redis e puderam ser reprocessados com `queue:retry` no incidente de 2022-04-12 (postmortem, "O que funcionou").
- O Redis virou infraestrutura disponível para outros usos, como sessões ([ADR-012](ADR-012-sessoes-no-redis.md)) e cache.

### Negativas
- Mais um processo para operar: o worker, mantido de pé com supervisor na VPS (#arquitetura, 2020-02-17) e hoje no serviço `worker` do `docker-compose.yml`.
- Timeouts mal alinhados entre job e worker causaram jobs presos e SMS repetidos em 2024-03-11, com o Twilio instável, o que exigiu ajuste de `timeout`, `tries` e `backoff` (#arquitetura, 2024-03-12; commit `83763e2`).

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, de 2020-02-11 a 2020-02-18.
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md` ("Os jobs de lembrete ficaram no Redis e puderam ser reprocessados").
- Commit `e4cf1d5` (2020-02-12): "redis e worker no docker-compose", com `docker-compose.yml` e `scripts/supervisor/horalis-worker.conf`.
- Commit `2fb26b9` (2020-02-13): "job de envio do lembrete", que cria `app/Jobs/EnviarLembreteAgendamento.php` e altera `config/queue.php`.
- Commit `d79772d` (2020-02-17): "lembretes:enviar vira lembretes:enfileirar", que cria `app/Console/Commands/EnfileirarLembretes.php`.
- Commit `6252025` (2020-02-19): tabela de failed jobs.
- Commit `8142e75` (2020-02-27): "evita lembrete duplicado na fila" (trava no cache).
- Arquivos no HEAD: `app/Console/Kernel.php` (`everyTenMinutes()->withoutOverlapping()`), `app/Jobs/EnviarLembreteAgendamento.php` (`onQueue('notificacoes')`), `docker-compose.yml` (serviço `worker`).
