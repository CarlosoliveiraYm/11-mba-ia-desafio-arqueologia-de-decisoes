# Diário de condução da IA (artefato intermediário)

Registro dos prompts usados e dos erros da IA que foram pegos durante o trabalho. Este arquivo alimenta o README da raiz e não é uma ADR.

## Prompts

### P1: leitura das fontes e mapeamento inicial

```text
Leia o enunciado em "desafio .md". Depois leia TODOS os rastros (contexto/**, docs/ARQUITETURA.md,
docs/postmortems/**) e o git log completo (--reverse, data curta, autor, assunto).
Não escreva nada ainda. Monte uma tabela de candidatos a decisão arquitetural com:
data da primeira menção, commits que implementam (hash curto), rastro que explica o porquê
(arquivo + data/linha), e o que NÃO está explicado em nenhuma fonte.
Regra: se o porquê não estiver escrito numa fonte, marque "Needs Input". Não deduza motivo
a partir do nome do commit.
```

### P2: confronto commit × rastro

```text
Para cada candidato da tabela, rode `git show --stat <hash>` nos commits citados e confirme
que os arquivos alterados correspondem ao que o rastro diz. Quando a mensagem do commit
sugerir uma decisão, abra o diff e verifique se a mudança é de fato nova ou se só remove/ajusta
algo já decidido antes. Liste os casos em que commit e rastro divergem.
```

### P3: redação de uma ADR (MADR, em português)

```text
Escreva a ADR-NNN em MADR, em português, com: título; metadados (Status em inglês do curso:
Proposed/Accepted/Rejected/Deprecated/Superseded; Data AAAA-MM-DD igual à de um commit ou
rastro citado; Decisores; Relações com os termos supersedes/superseded by/amends/amended by/
depends on/relates to e link relativo); Contexto e problema; Opções consideradas; Decisão;
Consequências positivas e negativas; Evidências (hashes, caminhos que existem no repo, rastros).
Use SOMENTE o que estiver nas fontes que eu passei. Onde a fonte não responde (porquê,
alternativas), escreva "**Needs Input:**" dizendo o que falta saber. Não opine sobre a decisão.
```

### P4: HLD/C4 a partir do HEAD

```text
Descreva o sistema como está no HEAD, lendo código e config (routes/, app/, config/,
docker-compose.yml, docker/). Para cada afirmação, indique o arquivo que a sustenta.
Tudo o que aparece no docs/ARQUITETURA.md de 2019 e não existe mais no HEAD deve ser
listado separadamente como "histórico", nunca como estado atual.
```

## Erros da IA pegos

### E1: a remoção do canal de e-mail tratada como decisão (ADR-016 do plano inicial)
- **O que a IA afirmou:** no primeiro plano, `5b4aca3` ("chore: remove canal de e-mail dos lembretes", 2023-12-05) virou uma ADR própria, "Remoção do e-mail como canal de lembrete", com Needs Input sobre o motivo.
- **Evidência que desmentiu:** `git show ecca671 -- config/lembretes.php` mostra que o canal padrão passou de `email` para `sms` em 2020-03-16, e `git show 16d93d2 -- config/lembretes.php` mostra que, em 2023-09-12, a configuração virou a lista fixa `['whatsapp', 'sms']`. Desde então, `EmailCanal` não tinha mais como ser escolhido. O commit de dezembro só apagou código morto.
- **Correção:** a decisão de abandonar o e-mail está na [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md), de 2020. `5b4aca3` foi para a lista de candidatos que não pediram ADR. A vaga foi para a escolha do PostgreSQL ([ADR-002](ADR-002-postgresql-como-banco-de-dados.md)).

### E2: finalidade do `/health` presumida no HLD
- **O que a IA afirmou:** no primeiro rascunho da seção de observabilidade do HLD, "`GET /health` para o balanceador".
- **Evidência que desmentiu:** `git show 3f8c39d` ("feat: rota de health check", 2021-06-22) só adiciona a rota e um teste. Nenhum rastro diz quem consome a rota. A ligação com o balanceador era plausível (a migração para a AWS é de junho de 2021), mas não estava provada.
- **Correção:** o HLD descreve só o que a rota faz e marca como **Needs Input** quem a consome em produção.
