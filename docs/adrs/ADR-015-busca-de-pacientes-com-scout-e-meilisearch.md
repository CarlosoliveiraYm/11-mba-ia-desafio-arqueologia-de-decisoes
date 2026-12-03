# ADR-015: Busca de pacientes com Laravel Scout e Meilisearch

- **Status:** Rejected
- **Data:** 2023-06-06
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Thiago Fonseca
- **Relações:**
  - nenhuma declarada nesta ADR

## Contexto e problema

As clínicas grandes reclamavam da busca de pacientes: "se a recepção digita o nome com erro ou sem acento não acha" (Marcos, #geral, 2023-05-09). A busca era feita no banco, com filtro por nome (`81630eb`, 2020-04-15).

Marcos e Thiago propuseram testar a busca com Laravel Scout + Meilisearch, "um buscador que entende quando a pessoa digita 'Joao Sauza' querendo dizer 'João Souza'". O Rafael aprovou como teste com prazo: "ok, mas é teste. duas semanas e a gente decide."

## Opções consideradas

1. **Manter a busca no banco**, melhorando o filtro por nome se preciso.
2. **Scout + Meilisearch**, com o Meilisearch num contêiner ao lado do worker e índice dos pacientes.

## Decisão

A opção 2 foi **rejeitada** depois da prova de conceito, e a busca continua no banco (opção 1). Resultado registrado por Marcos em 2023-06-06: "não compensou. é mais um serviço pra manter (índice, reindexação quando falha, backup, alerta), e pro volume atual a diferença foi pequena." O Thiago complementou: "a maior clínica tem uns 30 mil pacientes. a busca de hoje no banco dá conta, e se precisar dá pra melhorar o filtro por nome." O Rafael concluiu: "era pra isso que servia o teste. pode reverter".

Durante o teste, uma reinicialização do Meilisearch perdeu atualizações e deixou o índice de uma clínica desatualizado, com paciente novo fora da busca (#geral, 2023-05-24).

O código da PoC chegou à `main` e foi revertido com três commits; o contêiner foi desligado em 2023-06-07.

## Consequências

### Positivas
- Nenhum serviço novo para operar: sem índice, reindexação, backup ou alerta adicionais.
- Sem risco de índice desatualizado em relação ao banco.

### Negativas
- A busca por nome continua sem tolerância a erro de digitação ou falta de acento, o problema que motivou o teste.

## Evidências

- Rastro: `contexto/slack/geral.md`, de 2023-05-09 11:00 a 2023-06-07 14:10.
- Commit `a08461f` (2023-05-16): "feat: busca de pacientes com scout (poc)", que cria `config/scout.php` e altera `app/Models/Paciente.php`.
- Commit `0494bd3` (2023-05-16): "chore: meilisearch no compose", em `docker-compose.yml`.
- Commit `8629f57` (2023-05-18): "feat: indexa pacientes no meilisearch", em `app/Http/Controllers/PacienteController.php`.
- Commits `a9de541`, `307e564` e `c99efbb` (2023-06-06): os três reverts.
- Arquivo no HEAD: `app/Http/Controllers/PacienteController.php` (busca no banco).
