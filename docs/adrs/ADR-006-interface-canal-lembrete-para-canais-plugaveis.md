# ADR-006: Interface `CanalLembrete` para canais de lembrete plugáveis

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - relates to [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md)

## Contexto e problema

Em março de 2020 ficou decidido acrescentar o SMS aos lembretes ([ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md)). A CEO pediu que o sistema ficasse preparado para o WhatsApp: "e um dia vai ter WhatsApp, deixa preparado" (#arquitetura, 2020-03-10 10:22). O job de envio, criado na [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md), chamava o envio de e-mail diretamente.

## Opções consideradas

1. **O job chama o provedor (Twilio) diretamente.**
2. **Uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`**, com e-mail e SMS como implementações.

Sobre a escolha do canal, também foram consideradas:

- (a) **canal configurado pela clínica** nas configurações (pergunta da Juliana);
- (b) **um canal para todo mundo, configurado no `.env`**.

## Decisão

Opção 2: "o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela. O SMS é outra implementação. quando vier whatsapp é só mais uma" (Rafael, 2020-03-10 10:24).

Para a escolha do canal, a opção (b): "por enquanto simples: um canal pra todo mundo, configurado no .env" (Rafael, 10:27).

## Consequências

### Positivas
- O WhatsApp, em 2023, entrou "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job" (Marcos, #geral, 2023-09-12). "a interface de 2020 se pagou" (Juliana). Ver [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback.md).
- Permitiu um canal de log para desenvolvimento (`8e6ba6a`, 2020-07-08), hoje `app/Lembretes/Canais/LogCanal.php`.

### Negativas
- Sem configuração por clínica: o canal é global. A configuração por `.env` (`LEMBRETES_CANAL`) foi trocada em 2023 por uma lista fixa em `config/lembretes.php` (`'canais' => ['whatsapp', 'sms']`), ainda global.
- A interface ganhou um método `aceita(Paciente)` e um `nome()` quando o fallback foi introduzido (`16d93d2`), uma mudança de contrato que afetou todas as implementações.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, 2020-03-10 10:22–10:31.
- Rastro: `contexto/slack/geral.md`, 2023-09-12 10:05–10:06.
- Commit `850b301` (2020-03-10): "interface de canal pros lembretes", que cria `app/Lembretes/CanalLembrete.php` e `app/Lembretes/Canais/EmailCanal.php` e altera `app/Jobs/EnviarLembreteAgendamento.php`.
- Commit `16d93d2` (2023-09-12): estende a interface e cria `app/Lembretes/FabricaDeCanais.php` e `app/Lembretes/CanalComFallback.php`.
- Arquivos no HEAD: `app/Lembretes/CanalLembrete.php`, `config/lembretes.php`.
