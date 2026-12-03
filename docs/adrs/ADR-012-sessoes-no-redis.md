# ADR-012: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:**
  - depends on [ADR-010](ADR-010-hospedagem-na-aws.md)
  - depends on [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md)
  - relates to [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

No mesmo episódio da [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md), com a segunda instância atrás do balanceador, houve reclamação de "gente sendo deslogada do nada" (Thiago, #arquitetura, 2021-08-10 10:46). Causa: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão" (Juliana, 10:47). O `docs/ARQUITETURA.md` (2019) descrevia a sessão padrão do Laravel em arquivo.

## Opções consideradas

1. **Sessão em arquivo** na instância (o estado de então), viável só com uma instância.
2. **Sessão no Redis**, usando o ElastiCache que já existia para a fila.

**Needs Input:** as fontes não registram outras alternativas, como sessão no banco, em cookie ou com afinidade no balanceador.

## Decisão

Opção 2: "no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" (Rafael, 2021-08-10 11:06); "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (11:13). No mesmo commit, o cache padrão também passou a usar o Redis (`config/cache.php`).

## Consequências

### Positivas
- As instâncias da aplicação não guardam mais sessão localmente, e o painel funciona com várias instâncias atrás do balanceador (#arquitetura, 2021-08-18).
- Nenhum serviço novo: reaproveita a conexão Redis da fila ([ADR-005](ADR-005-fila-redis-com-worker-dedicado.md)).

### Negativas
- O Redis passou a concentrar fila, cache e sessões: uma indisponibilidade dele afeta login, travas de lembrete e envio ao mesmo tempo.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, 2021-08-10 10:46–11:13 e 2021-08-18 08:50.
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md` ("Redis gerenciado (ElastiCache) para fila e sessões").
- Commit `4e96d46` (2021-08-17): "feat: sessões no redis", em `config/session.php`, `config/cache.php` e `.env.example`.
- Arquivos no HEAD: `config/session.php` (`'driver' => env('SESSION_DRIVER', 'redis')`), `.env.example` (`SESSION_DRIVER=redis`).
