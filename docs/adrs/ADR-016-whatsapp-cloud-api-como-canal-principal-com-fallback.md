# ADR-016: WhatsApp (Cloud API da Meta) como canal principal de lembrete, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado, Beatriz Nogueira
- **Relações:**
  - amends [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md)
  - depends on [ADR-006](ADR-006-interface-canal-lembrete-para-canais-plugaveis.md)

## Contexto e problema

Desde 2020 o SMS era o canal dos lembretes ([ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md)). As clínicas pediam WhatsApp desde então, mas a opção tinha ficado de lado por ser "bem burocrático" (2020-03-10). Em 2023 houve um piloto com 40 clínicas em julho e agosto (#geral, 2023-09-12).

## Opções consideradas

1. **Ficar só no SMS.**
2. **WhatsApp por meio de um BSP** (provedor intermediário), "o caminho mais comum" segundo o Thiago.
3. **WhatsApp direto na Cloud API da Meta.**

## Decisão

Opção 3, com fallback: "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback. o whatsapp só vai pra paciente com `aceita_whatsapp` marcado. sem aceite, ou se a mensagem falhar, sai SMS como antes" (Rafael, #geral, 2023-09-12).

Motivos registrados (#geral, 2023-09-12):

- contra a opção 1: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael); no piloto, as faltas caíram de 18% para 11%;
- contra a opção 2: "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana);
- a favor da opção 3: "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

Implementação: `WhatsAppCloud` como mais uma implementação de `CanalLembrete` ([ADR-006](ADR-006-interface-canal-lembrete-para-canais-plugaveis.md)); `CanalComFallback` percorre os canais na ordem de `config/lembretes.php` (`['whatsapp', 'sms']`), pulando os que não aceitam o paciente e tentando o próximo em caso de exceção; opt-in `aceita_whatsapp` no cadastro do paciente no painel.

Esta ADR **emenda** a [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md): o SMS via Twilio continua em uso, mas como canal de fallback, e não mais como o único canal.

## Consequências

### Positivas
- Faltas caíram de 18% para 11% nas clínicas do piloto (Rafael, 2023-09-12).
- Entrou "quase sem mexer no job", graças à interface de 2020 (Marcos e Juliana).
- Sem intermediário extra guardando dado de paciente.

### Negativas
- Dependência de dois provedores externos (Meta e Twilio) e de um template aprovado no gerenciador da Meta.
- O canal só atinge pacientes com opt-in; no lançamento, o aceite existia só no painel, e o app ficaria para "a próxima versão" (Beatriz).
- O fallback depende de exceção: se o WhatsApp aceitar a chamada e a mensagem não chegar, o SMS não é enviado. **Needs Input:** as fontes não dizem se há tratamento de status de entrega (webhooks) da Meta.
- A lista de canais passou a ser fixa em `config/lembretes.php`; a implementação `EmailCanal` ficou inalcançável e foi apagada depois (`5b4aca3`).

## Evidências

- Rastro: `contexto/slack/geral.md`, 2023-09-12 10:00–10:32.
- Rastro: `contexto/slack/arquitetura.md`, 2020-03-10 (pedido original de WhatsApp).
- Commit `174d1ba` (2023-09-05): "feat: canal de whatsapp pela cloud api", que cria `app/Lembretes/Canais/WhatsAppCloud.php`.
- Commit `e1dc55f` (2023-09-06): opt-in, com `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Commit `16d93d2` (2023-09-12): "feat: whatsapp como canal principal com fallback para sms", que cria `app/Lembretes/CanalComFallback.php` e `app/Lembretes/FabricaDeCanais.php` e altera `config/lembretes.php`.
- Commit `0e38e8f` (2023-09-19): testes do fallback (`tests/Unit/CanalComFallbackTest.php`).
