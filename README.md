# Arqueologia de Decisões: a Horalis reconstruída

Este repositório é um fork do desafio [Arqueologia de Decisões](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes) (o enunciado original está no `README.md` desse repositório, no commit `683762f`). O código da Horalis, a configuração, os testes, o histórico e os rastros ficaram intactos. O trabalho entregue está todo em `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e neste README.

## Como navegar a entrega

Ordem de leitura sugerida:

1. **[`docs/adrs/README.md`](docs/adrs/README.md)**: índice das 16 ADRs, linha do tempo, grafo de relações e os candidatos avaliados que não viraram ADR, com a justificativa pelos 3 Es.
2. **ADRs em [`docs/adrs/`](docs/adrs/)**: comece pelas que explicam a forma atual do sistema: [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) (tenancy, com divergência entre fontes), [ADR-005](docs/adrs/ADR-005-fila-redis-com-worker-dedicado.md) (fila), [ADR-016](docs/adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback.md) (lembretes) e [ADR-010](docs/adrs/ADR-010-hospedagem-na-aws.md) (AWS, com Needs Input).
3. **[`docs/HLD.md`](docs/HLD.md)**: o sistema como está no HEAD, com links para as ADRs vigentes, os riscos e uma tabela do que mudou desde o `docs/ARQUITETURA.md` de 2019.
4. **[`docs/c4/`](docs/c4/)**: [`horalis-c1.puml`](docs/c4/horalis-c1.puml) (contexto), [`horalis-c2.puml`](docs/c4/horalis-c2.puml) (containers, com a tecnologia de cada relação) e [`horalis-c3.puml`](docs/c4/horalis-c3.puml) (componentes da aplicação Laravel). Para checar a compilação: `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`.
5. **[`docs/adrs/_diario-ia.md`](docs/adrs/_diario-ia.md)**: o diário bruto dos prompts e dos erros da IA, resumido abaixo.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (CLI, modelo Claude Opus 5.5) | Única ferramenta de IA usada. Leu os rastros e o `git log`, rodou `git show --stat`/diffs para confrontar commit com rastro, leu o código do HEAD, redigiu ADRs, índice, HLD, C4 e este README, e escreveu um script de verificação das evidências. Trabalhou primeiro em **modo de plano** (só leitura) e depois em execução, com cada passo sujeito a revisão. |
| Plugins de ADR e C4 do professor (`claude-mkt-place`) | **Não usados**, por decisão tomada no planejamento. O enunciado avisa que o gerador de ADRs traduz os status e a marcação Needs Input, usa outro formato de data e não cita commits, e que o de C4 parte de um FDD inexistente aqui. Preferi prompts próprios já no formato exigido. |
| PlantUML (jar oficial) + biblioteca C4 da stdlib | Compilação dos diagramas (`!include <C4/...>`). Não é IA; é a mesma checagem do avaliador. |

## Como o trabalho foi organizado

1. **Enunciado e rastros primeiro.** Li `contexto/LEIA-ME.md` (que avisa que o material está incompleto e "as pessoas falam de memória"), depois as duas atas, o e-mail da DPO, os dois canais do Slack, o `docs/ARQUITETURA.md` e o postmortem.
2. **Histórico do git inteiro** (`git log --reverse`, 163 commits, de abril de 2019 a novembro de 2025), cruzado com os rastros para montar a lista de candidatos: data da primeira menção, commits que implementam, rastro do porquê e lacunas.
3. **Confronto commit × rastro com `git show --stat` e diffs** em cada commit-chave. Foi aqui que apareceu o erro E1 abaixo.
4. **Leitura do código do HEAD** (rotas, middleware, `app/Tenancy`, `app/Lembretes`, job, comandos, configs, `docker-compose.yml`, `docker/`, migrations) antes de escrever qualquer coisa sobre o estado atual.
5. **ADRs em ordem cronológica**, cada uma com evidências. Depois, um **script de verificação** (fora do repositório) que confere: nome e numeração; status e data; seções; se cada hash existe (`git cat-file -e`); se cada caminho tem histórico (`git log main -- <caminho>`); se a data bate com um commit ou rastro citado; a simetria de supersedes/amends; e se as setas do Mermaid batem exatamente com os metadados.
6. **Índice** (`docs/adrs/README.md`) com a lista de não-ADR.
7. **HLD** a partir do código, com a seção de riscos e a tabela "o que mudou desde 2019".
8. **C4** nos níveis 1, 2 e 3, coerentes com o HLD.
9. **Este README**, a partir do diário.

Critérios que guiaram o julgamento:

- **Data da ADR** = data do registro mais antigo que afirma a decisão (ata, mensagem ou commit), sempre citado na própria ADR.
- **Needs Input** sempre que o porquê ou as alternativas não estão escritos numa fonte. Exemplos: o motivo da ida para a AWS ([ADR-010](docs/adrs/ADR-010-hospedagem-na-aws.md)) e o da escolha do PostgreSQL ([ADR-002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md)).
- **Divergência** registrada e resolvida pela fonte mais confiável para aquele ponto: na [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md), a ata contemporânea, que nega a economia como motivo, vence a conversa de 2023 no #geral; na [ADR-008](docs/adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md), o #arquitetura de 2021 (REST, que bate com o código) vence a intenção de GraphQL do documento de 2019.
- **Riscos e opiniões** ficam no HLD, nunca nas ADRs.

## Prompts usados

Os prompts abaixo foram escritos para esta tarefa e usados no Claude Code. A versão completa está no [diário](docs/adrs/_diario-ia.md).

**Levantamento sem invenção** (antes de escrever qualquer documento):

```text
Leia o enunciado em "desafio .md". Depois leia TODOS os rastros (contexto/**, docs/ARQUITETURA.md,
docs/postmortems/**) e o git log completo (--reverse, data curta, autor, assunto).
Não escreva nada ainda. Monte uma tabela de candidatos a decisão arquitetural com:
data da primeira menção, commits que implementam (hash curto), rastro que explica o porquê
(arquivo + data/linha), e o que NÃO está explicado em nenhuma fonte.
Regra: se o porquê não estiver escrito numa fonte, marque "Needs Input". Não deduza motivo
a partir do nome do commit.
```

**Confronto commit × rastro** (o que pegou o erro E1):

```text
Para cada candidato da tabela, rode `git show --stat <hash>` nos commits citados e confirme
que os arquivos alterados correspondem ao que o rastro diz. Quando a mensagem do commit
sugerir uma decisão, abra o diff e verifique se a mudança é de fato nova ou se só remove/ajusta
algo já decidido antes. Liste os casos em que commit e rastro divergem.
```

**Redação de ADR no formato exigido:**

```text
Escreva a ADR-NNN em MADR, em português, com: título; metadados (Status em inglês do curso:
Proposed/Accepted/Rejected/Deprecated/Superseded; Data AAAA-MM-DD igual à de um commit ou
rastro citado; Decisores; Relações com os termos supersedes/superseded by/amends/amended by/
depends on/relates to e link relativo); Contexto e problema; Opções consideradas; Decisão;
Consequências positivas e negativas; Evidências (hashes, caminhos que existem no repo, rastros).
Use SOMENTE o que estiver nas fontes que eu passei. Onde a fonte não responde (porquê,
alternativas), escreva "**Needs Input:**" dizendo o que falta saber. Não opine sobre a decisão.
```

**HLD e C4 a partir do HEAD:**

```text
Descreva o sistema como está no HEAD, lendo código e config (routes/, app/, config/,
docker-compose.yml, docker/). Para cada afirmação, indique o arquivo que a sustenta.
Tudo o que aparece no docs/ARQUITETURA.md de 2019 e não existe mais no HEAD deve ser
listado separadamente como "histórico", nunca como estado atual.
```

## Erros da IA que foram pegos

### 1. Uma "decisão" que era só limpeza de código morto

- **O erro:** no plano inicial, o commit `5b4aca3` ("chore: remove canal de e-mail dos lembretes", 2023-12-05) virou uma ADR própria, "Remoção do e-mail como canal de lembrete", com Needs Input sobre o motivo, porque não havia rastro algum. A IA tratou a mensagem do commit como evidência de decisão.
- **A evidência que denunciou:** `git show ecca671 -- config/lembretes.php` mostra o padrão de `LEMBRETES_CANAL` mudando de `email` para `sms` em 2020-03-16, e `git show 16d93d2 -- config/lembretes.php` mostra a configuração virando a lista fixa `['whatsapp', 'sms']` em 2023-09-12. Depois disso, `EmailCanal` era inalcançável; o commit de dezembro só apagou código morto.
- **A correção:** o abandono do e-mail ficou registrado onde aconteceu, na [ADR-007](docs/adrs/ADR-007-sms-via-twilio-como-canal-de-lembrete.md) ("SMS via Twilio como canal de lembrete **no lugar do e-mail**"). `5b4aca3` foi para a lista de não-ADR do índice, como não estrutural. A vaga foi para a escolha do PostgreSQL ([ADR-002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md)), que é estrutural e tem o porquê ausente das fontes.

### 2. A finalidade do health check presumida

- **O erro:** no rascunho do HLD, a seção de observabilidade dizia "`GET /health` para o balanceador". Soava razoável, já que a rota surgiu em junho de 2021, logo depois da migração para a AWS.
- **A evidência que denunciou:** `git show 3f8c39d` só adiciona a rota e um teste; nenhuma ata, mensagem ou arquivo de infraestrutura versionado diz quem chama `/health`.
- **A correção:** o HLD descreve apenas o que a rota faz (`{"status":"ok"}`, sem banco) e marca como **Needs Input** quem a consome em produção.

### Armadilhas evitadas por checagem explícita

Não foram erros cometidos, mas pontos em que a resposta "plausível" estava errada e só a verificação no código e nos rastros evitou o problema:

- A **API identifica a clínica pelo dono do token**, não pelo header `X-Clinica` descrito no #arquitetura de 2021 (`app/Http/Middleware/IdentificarTenant.php`; a mudança está em `9356b12`).
- A ata de 2022 diz que "os jobs carregam o `tenant_id` no payload", mas o `EnviarLembreteAgendamento` atual carrega só o id do agendamento, e o `TenantScope` fica inativo fora do HTTP. Isso foi para os **riscos do HLD**, não para a ADR, que registra o que foi decidido.
- Alguns tokens com cara de caminho citados nas ADRs (`/api/v1`, o diretório não versionado de anexos, nomes de pacote e de imagem) não existem no histórico do git. O script de verificação apontou cada um, e eles saíram das crases para não serem confundidos com caminhos do repositório.
