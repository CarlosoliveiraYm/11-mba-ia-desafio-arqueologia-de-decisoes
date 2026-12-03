# Decisões arquiteturais da Horalis (ADRs)

Porta de entrada das decisões arquiteturais da Horalis de 2019 a 2025, reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). Cada ADR segue o MADR em português e cita os commits, arquivos e rastros em que se apoia. Onde as fontes não respondem, a ADR traz **Needs Input**.

Status usados: `Proposed`, `Accepted`, `Rejected`, `Deprecated`, `Superseded`.

## Índice

| Nº | Título | Status | Data |
|----|--------|--------|------|
| [ADR-001](ADR-001-monolito-laravel-com-telas-em-blade.md) | Monólito Laravel com telas renderizadas no servidor em Blade | Accepted | 2019-04-02 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-02 |
| [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) | Isolamento de dados com um schema PostgreSQL por clínica | Superseded | 2019-04-02 |
| [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md) | Lembretes enviados de forma síncrona por um comando agendado | Superseded | 2019-06-03 |
| [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md) | Fila no Redis com worker dedicado para o envio de lembretes | Accepted | 2020-02-12 |
| [ADR-006](ADR-006-interface-canal-lembrete-para-canais-plugaveis.md) | Interface `CanalLembrete` para canais de lembrete plugáveis | Accepted | 2020-03-10 |
| [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md) | SMS via Twilio como canal de lembrete no lugar do e-mail | Accepted | 2020-03-10 |
| [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md) | API REST versionada na URL (/api/v1) dentro do monólito | Accepted | 2021-02-17 |
| [ADR-009](ADR-009-sanctum-com-token-opaco-na-api.md) | Autenticação da API com Laravel Sanctum (token opaco por dispositivo) | Accepted | 2021-02-17 |
| [ADR-010](ADR-010-hospedagem-na-aws.md) | Hospedagem na AWS (RDS, ElastiCache e aplicação atrás de balanceador) | Accepted | 2021-06-07 |
| [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3 com download por URL pré-assinada | Accepted | 2021-08-10 |
| [ADR-012](ADR-012-sessoes-no-redis.md) | Sessões do painel no Redis | Accepted | 2021-08-10 |
| [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) | Criptografia de CPF e notas clínicas em nível de campo, com hash do CPF para busca | Accepted | 2022-05-04 |
| [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 |
| [ADR-015](ADR-015-busca-de-pacientes-com-scout-e-meilisearch.md) | Busca de pacientes com Laravel Scout e Meilisearch | Rejected | 2023-06-06 |
| [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback.md) | WhatsApp (Cloud API da Meta) como canal principal de lembrete, com fallback para SMS | Accepted | 2023-09-12 |

### Onde há Needs Input ou divergência

- **Needs Input no porquê:** [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) (por que PostgreSQL) e [ADR-010](ADR-010-hospedagem-na-aws.md) (por que AWS e quem decidiu).
- **Needs Input em alternativas ou detalhes:** [ADR-001](ADR-001-monolito-laravel-com-telas-em-blade.md), [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md), [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md), [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md), [ADR-009](ADR-009-sanctum-com-token-opaco-na-api.md), [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md), [ADR-012](ADR-012-sessoes-no-redis.md), [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback.md).
- **Divergência entre fontes:** [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) (deploy × economia de RDS; adotada a ata) e [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md) (GraphQL previsto em 2019 × REST decidido em 2021; adotado o #arquitetura).

## Linha do tempo

```mermaid
timeline
    title Decisões arquiteturais da Horalis
    2019 : ADR-001 Monólito Laravel/Blade
         : ADR-002 PostgreSQL
         : ADR-003 Schema por clínica (superseded)
         : ADR-004 Lembretes síncronos (superseded)
    2020 : ADR-005 Fila Redis + worker
         : ADR-006 Interface CanalLembrete
         : ADR-007 SMS via Twilio
    2021 : ADR-008 API REST /api/v1
         : ADR-009 Sanctum
         : ADR-010 AWS
         : ADR-011 Anexos no S3
         : ADR-012 Sessões no Redis
    2022 : ADR-013 Criptografia de campos
         : ADR-014 Schema único com tenant_id
    2023 : ADR-015 Meilisearch (rejected)
         : ADR-016 WhatsApp com fallback SMS
```

Nenhuma decisão de 2024 ou 2025 passou no filtro dos 3 Es; os candidatos desse período estão na lista de descartados abaixo.

## Relações entre as ADRs

Cada seta corresponde a uma relação declarada nos metadados das ADRs (uma seta por par). A origem é a ADR que declara a relação.

```mermaid
flowchart LR
    A001["ADR-001 Monólito Laravel/Blade"]
    A002["ADR-002 PostgreSQL"]
    A003["ADR-003 Schema por clínica<br/>(Superseded)"]
    A004["ADR-004 Lembretes síncronos<br/>(Superseded)"]
    A005["ADR-005 Fila Redis + worker"]
    A006["ADR-006 Interface CanalLembrete"]
    A007["ADR-007 SMS via Twilio"]
    A008["ADR-008 API REST /api/v1"]
    A009["ADR-009 Sanctum"]
    A010["ADR-010 AWS"]
    A011["ADR-011 Anexos no S3"]
    A012["ADR-012 Sessões no Redis"]
    A013["ADR-013 Criptografia de campos"]
    A014["ADR-014 Schema único tenant_id"]
    A015["ADR-015 Meilisearch<br/>(Rejected)"]
    A016["ADR-016 WhatsApp + fallback"]

    A005 -->|supersedes| A004
    A014 -->|supersedes| A003
    A016 -->|amends| A007
    A003 -.->|depends on| A002
    A007 -.->|depends on| A006
    A016 -.->|depends on| A006
    A009 -.->|depends on| A008
    A011 -.->|depends on| A010
    A012 -.->|depends on| A010
    A012 -.->|depends on| A005
    A014 -.->|depends on| A013
    A008 ---|relates to| A001
    A006 ---|relates to| A005
    A012 ---|relates to| A011

    classDef superseded fill:#eee,stroke:#999,color:#666
    classDef rejected fill:#fdecea,stroke:#c0392b,color:#7b241c
    class A003,A004 superseded
    class A015 rejected
```

Legenda: seta cheia = `supersedes`/`amends` (registradas nas duas ADRs do par); seta tracejada = `depends on`; linha sem seta = `relates to`.

## Candidatos avaliados que não viraram ADR

Critério: pela regra dos 3 Es, a decisão precisa ser **estrutural** (molda a arquitetura: containers, dados, integração, contratos), **evidente** (há rastro de que foi uma escolha, não um acidente) e **estável** (vale por tempo relevante). Faltando um dos três, o candidato fica de fora.

| Candidato | Evidência | Por que não é ADR (3 Es) |
|-----------|-----------|--------------------------|
| Remoção do canal de e-mail dos lembretes | `5b4aca3` (2023-12-05) | **Não estrutural:** só apaga `EmailCanal`, que já era código morto. O e-mail deixou de ser o canal em 2020 (`ecca671`, [ADR-007](ADR-007-sms-via-twilio-como-canal-de-lembrete.md)), e desde `16d93d2` a lista de canais é fixa em `['whatsapp', 'sms']` ([ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback.md)). É limpeza, não decisão. O mesmo vale para a retirada do mailhog do compose (`9ca4b39`). |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; #geral 2023-01-10 | **Não estrutural:** ferramenta de formatação de código, sem efeito na arquitetura em execução. |
| Upgrades de Laravel e PHP (6/7.4, 8/8.0, 9/8.1, 10/8.2) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; #arquitetura 2023-07-05 | **Não estrutural:** manutenção de versão do framework já escolhido ([ADR-001](ADR-001-monolito-laravel-com-telas-em-blade.md)); a própria equipe registra que "a api não mudou nada pra fora". Também não há escolha entre alternativas. |
| Versões de Postgres e Redis (13, 15, 16; Redis 7) e imagens com tag fixa | `ea99585`, `3962b4f`, `c83bd4a`, `989d7cc` | **Não estrutural:** atualização de versão das tecnologias já decididas ([ADR-002](ADR-002-postgresql-como-banco-de-dados.md), [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md)). |
| Ajuste de `timeout`, `tries` e `backoff` dos jobs | `83763e2`; #arquitetura 2024-03-12 | **Não estrutural:** parâmetros operacionais da fila existente, corrigidos depois de um incidente. Nada muda em containers, dados ou contratos. |
| Janela de deploy fora do horário comercial e congelamento de fim de ano | postmortem 2022-04-12 ("Ações"); #arquitetura 2022-12-15; #geral 2024-12-13 | **Não estrutural:** é processo de operação, não arquitetura do sistema. |
| Rota de health check e gzip no nginx | `3f8c39d`, `239b90b` | **Não estrutural:** ajustes pontuais de operação sem alternativa discutida. Também não é **evidente** como decisão: não há rastro. |
| Evento `AgendamentoStatusAlterado` com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não evidente:** não há rastro de discussão, só o commit. Também é pouco **estrutural**: é um mecanismo interno do monólito (eventos síncronos do Laravel) que não cria container nem integração. |
| Extração da disponibilidade para um serviço (`app/Agenda/Disponibilidade.php`) | `e3b2252`, `a09664a`, `8cd4f7d` | **Não estrutural** no nível arquitetural: refatoração interna que reorganiza código entre painel e API sem mudar containers, dados ou contratos. Também **não evidente:** nenhum rastro registra a discussão. |
| "Próximos passos" do ARQUITETURA.md: API GraphQL e microsserviço da agenda | `docs/ARQUITETURA.md` (`fd9a487`, `dd800dc`) | **Não estável e não evidente como decisão:** são intenções de 2019 nunca implementadas. A API saiu REST ([ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)) e a agenda continua no monólito. |
| Sentry para erros e log diário | `2bc64ae`, `abd9fdd` | **Não evidente:** não há rastro do porquê nem de alternativas. É ferramenta de observabilidade plugada ao framework, sem efeito na estrutura. Está descrito no [HLD](../HLD.md) como estado atual. |

## Arquivos auxiliares

- [`_diario-ia.md`](_diario-ia.md): prompts usados e erros da IA pegos durante a reconstrução.
