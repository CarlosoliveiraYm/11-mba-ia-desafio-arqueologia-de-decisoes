# ADR-010: Hospedagem na AWS (RDS, ElastiCache e aplicação atrás de balanceador)

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input (o anúncio é do Rafael Lima, CTO; não há registro de quem decidiu)
- **Relações:**
  - nenhuma declarada nesta ADR

## Contexto e problema

De 2019 a meados de 2021, a produção rodava numa única VPS contratada pelo Rafael, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor e deploy por `scripts/deploy.sh` (ata do kickoff; `docs/ARQUITETURA.md`, "Infraestrutura"). Em 2021-06-07, o Rafael registrou no #arquitetura: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30".

Fatos de contexto anteriores, **sem ligação causal registrada** com a migração: em 2020-02-12 o Rafael disse que não abriria conta na AWS "só pra ter fila. se um dia a gente for pra lá a gente revê"; em 2020-05-06 o disco da VPS chegou a 85%; em 2020-02 o Postgres "já fica apertado na VPS de tarde".

## Opções consideradas

- **Migrar para a AWS** (RDS para o Postgres, ElastiCache para o Redis, aplicação e worker na AWS), a opção executada.
- **Needs Input:** as fontes não registram alternativas avaliadas (outro provedor de nuvem, VPS maior, outro serviço gerenciado).

## Decisão

Mover a produção da VPS para a AWS: Postgres no RDS, Redis no ElastiCache, aplicação e worker na AWS, com a aplicação preparada para rodar atrás de um balanceador (`TrustProxies` com `$proxies = '*'` e log em `stderr`, em `69b2887`). O script de deploy da VPS, o crontab e a configuração do supervisor foram removidos (`cad4e26`), e o scheduler ganhou contêiner próprio (`d93c79b`).

**Needs Input:** o porquê da migração não está em nenhuma fonte. Não há ata, e-mail ou mensagem com a discussão; o #arquitetura só registra a conclusão. Falta saber o motivo (custo, disponibilidade, escala horizontal, backups gerenciados, outra razão), quem decidiu e quando a decisão foi tomada; a data desta ADR é a do registro mais antigo que afirma a decisão.

## Consequências

### Positivas
- Banco e Redis gerenciados: o postmortem de 2022 descreve "Postgres gerenciado na AWS (RDS)" e "Redis gerenciado (ElastiCache) para fila e sessões".
- Permitiu rodar mais de uma instância da aplicação atrás do balanceador (2021-08-09), o que, por sua vez, exigiu as [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) e [ADR-012](ADR-012-sessoes-no-redis.md).
- O deploy passou a ser feito por pipeline (postmortem, "Contexto da infraestrutura").

### Negativas
- O estado local da instância (anexos em disco, sessões em arquivo) quebrou ao subir a segunda instância: anexos com 404 e usuários deslogados (#arquitetura, 2021-08-10).
- Limite de conexões do RDS passou a ser uma preocupação operacional (ata de 2022-05-20, opção b).

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, 2021-06-07 09:35 (conclusão da migração), 2020-02-12 10:19 e 2020-05-06.
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md`, seção "Contexto da infraestrutura".
- Rastro: `docs/ARQUITETURA.md`, seção "Infraestrutura" (estado anterior, na VPS).
- Commit `69b2887` (2021-05-11): "chore: configuração para rodar atrás do load balancer", em `app/Http/Middleware/TrustProxies.php` e `.env.example`.
- Commit `cad4e26` (2021-06-08): "chore: remove script de deploy da vps", que remove `scripts/deploy.sh` e `scripts/crontab`.
- Commit `d93c79b` (2021-06-15): "feat(infra): scheduler em contêiner próprio", em `docker-compose.yml`.
