# ADR-007: SMS via Twilio como canal de lembrete no lugar do e-mail

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - amended by [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback.md)
  - depends on [ADR-006](ADR-006-interface-canal-lembrete-para-canais-plugaveis.md)

## Contexto e problema

Os lembretes saíam só por e-mail. Em março de 2020, seis clínicas disseram à CEO que "paciente não lê e-mail". A Odonto Vila Mariana mediu as faltas, que subiram para 22% em fevereiro. As clínicas pediam SMS, e muitas também WhatsApp (#arquitetura, 2020-03-10).

## Opções consideradas

1. **Continuar só no e-mail**, melhorando texto e horário (por exemplo, 24h e 2h antes), proposta do Marcos.
2. **SMS por provedor externo.**
3. **WhatsApp.**

## Decisão

Opção 2, com o Twilio como provedor. O SMS passou a ser o canal de todas as clínicas, configurado no `.env` (`LEMBRETES_CANAL=sms`, padrão alterado de `email` para `sms` em `ecca671`). O rollout começou pelas três parceiras e foi estendido às demais na semana seguinte (Marcos, 2020-03-16).

Motivos registrados (#arquitetura, 2020-03-10):

- opção 1 descartada: "o paciente não abre o e-mail, não é questão de horário" (Helena); "ficar só no e-mail não resolve as faltas. vamos de SMS" (Rafael);
- opção 3 adiada: "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido" (Juliana);
- provedor: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro" (Rafael).

**Needs Input:** não há registro de outros provedores de SMS avaliados além do Twilio, nem de comparação de preço; a CEO perguntou o custo por SMS e a resposta foi "uns centavos, te mando a planilha", planilha que não está nas fontes.

## Consequências

### Positivas
- O canal entrou como implementação da interface da [ADR-006](ADR-006-interface-canal-lembrete-para-canais-plugaveis.md), sem acoplar o job ao Twilio.

### Negativas
- Custo por mensagem ("uns centavos" por SMS).
- Dependência de um provedor externo: em 2024-03-11, o Twilio instável estourou timeouts e gerou jobs presos e SMS repetidos (#arquitetura, 2024-03-12).
- Telefones sem DDD exigiram normalização (`13eb367`; hoje `app/Lembretes/Telefone.php`).
- Em 2023, a taxa de faltas do SMS (18% no piloto) motivou a troca do canal principal para o WhatsApp, e o SMS virou fallback ([ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback.md), que emenda esta ADR).
- O e-mail deixou de ser o canal em uso, mas a implementação `EmailCanal` continuou no código até `5b4aca3` (2023-12-05).

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, de 2020-03-10 a 2020-03-16.
- Commit `8aad430` (2020-03-12): "canal de sms (twilio)", que cria `app/Lembretes/Canais/SmsTwilio.php` e `config/lembretes.php`.
- Commit `ecca671` (2020-03-16): "config dos lembretes no env", que muda o padrão de `LEMBRETES_CANAL` de `email` para `sms` em `config/lembretes.php` e `.env.example`.
- Commit `4c4d6a8` (2020-05-06): testes dos canais de lembrete.
- Arquivo no HEAD: `app/Lembretes/Canais/SmsTwilio.php`.
