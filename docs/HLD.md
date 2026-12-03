# HLD: Horalis (estado atual)

> Retrato do sistema no HEAD do repositório (último commit do código: `989d7cc`, 2025-11-18), conferido no código e na configuração. O `docs/ARQUITETURA.md` é de 2019 e está desatualizado; as diferenças estão na seção [O que mudou em relação ao ARQUITETURA.md](#o-que-mudou-em-relação-ao-arquiteturamd). As decisões por trás de cada escolha estão em [`docs/adrs/`](adrs/README.md). Diagramas C4 em [`docs/c4/`](c4/).

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. Tecnicamente, o sistema precisa:

- servir o **painel web** da equipe da clínica (recepção, profissionais, admin): agenda do dia, agendamentos, pacientes, anexos e lista de espera;
- expor uma **API versionada** para o app do paciente: login, horários livres, marcação, reagendamento, listagem e cancelamento;
- enviar **lembretes automáticos** de consulta com 24h de antecedência por WhatsApp, com fallback para SMS;
- manter os dados de cada clínica **isolados logicamente** num banco compartilhado e proteger dados sensíveis (CPF, notas clínicas) com criptografia de campo;
- rodar com **mais de uma instância** da aplicação atrás de um balanceador, sem estado local.

## 2. Arquitetura geral

Monólito Laravel 10 / PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-em-blade.md)) com painel renderizado no servidor em Blade e uma API REST em /api/v1 no mesmo código ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md)). O mesmo artefato (imagem `docker/Dockerfile`) roda em três papéis: **app** (PHP-FPM atendendo HTTP), **worker** (`queue:work`) e **scheduler** (`schedule:work`).

```
Equipe da clínica (navegador) ─┐
                               ├─ HTTPS ─> balanceador / nginx ─ FastCGI ─> app (PHP-FPM, Laravel)
App do paciente (mobile) ──────┘                                             │
                                                                              ├─ SQL ─> PostgreSQL (RDS em produção)
scheduler (schedule:work) ─ lembretes:enfileirar ─┐                           ├─ Redis ─> Redis (ElastiCache): fila, cache, sessões
                                                  ├─ SQL/Redis ───────────────┤
worker (queue:work redis, fila notificacoes) ─────┘                           └─ S3 API ─> bucket S3 de anexos
        │
        ├─ HTTPS ─> WhatsApp Cloud API (Meta)   [canal principal]
        └─ HTTPS ─> Twilio SMS API               [fallback]
app/worker ─ HTTPS ─> Sentry (erros)
```

Em produção: banco PostgreSQL gerenciado (RDS), Redis gerenciado (ElastiCache), aplicação e worker na AWS atrás de balanceador ([ADR-010](adrs/ADR-010-hospedagem-na-aws.md)). Em desenvolvimento, o `docker-compose.yml` sobe `nginx`, `app`, `worker`, `scheduler`, `postgres` (16.15), `redis` (7.2.16) e `s3` (adobe/s3mock como S3 local).

**Needs Input:** a topologia de produção (quantidade de instâncias hoje, tipo de balanceador, onde roda o scheduler, pipeline de deploy) não está versionada no repositório. O que se sabe vem do #arquitetura (2021) e do postmortem (2022): duas instâncias atrás de balanceador, um worker, RDS, ElastiCache, deploy por pipeline.

## 3. Componentes

| Componente | Onde | Responsabilidade | ADR |
|------------|------|------------------|-----|
| Controllers do painel | `app/Http/Controllers/{Agenda,Agendamento,Paciente,Profissional,Anexo,ListaEspera}Controller.php`, `Auth/LoginController.php` | Telas Blade (`resources/views`), formulários e ações da recepção | [ADR-001](adrs/ADR-001-monolito-laravel-com-telas-em-blade.md) |
| Controllers da API v1 | `app/Http/Controllers/Api/V1/{Auth,Horario,Agendamento}Controller.php`, `app/Http/Resources/AgendamentoResource.php` | JSON para o app do paciente | [ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md), [ADR-009](adrs/ADR-009-sanctum-com-token-opaco-na-api.md) |
| Identificação de tenant | `app/Http/Middleware/IdentificarTenant.php` (alias `tenant`) | Lê o `tenant_id` do usuário autenticado (sessão ou dono do token) e define o tenant da requisição | [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) |
| Tenancy | `app/Tenancy/{TenantContext,TenantScope,BelongsToTenant}.php` | Contexto do tenant e escopo global que filtra e preenche `tenant_id` nos models | [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) |
| Agenda / disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres, conflito de horário e bloqueios, usados pelo painel e pela API | (refatoração interna, sem ADR; ver [índice](adrs/README.md#candidatos-avaliados-que-não-viraram-adr)) |
| Lembretes: agendamento | `app/Console/Kernel.php`, `app/Console/Commands/EnfileirarLembretes.php` | A cada 10 min (`withoutOverlapping`), seleciona por clínica os agendamentos das próximas 24h no fuso da clínica e despacha um job por lembrete, com trava no cache | [ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md) |
| Lembretes: envio | `app/Jobs/EnviarLembreteAgendamento.php` (fila `notificacoes`) | Monta a mensagem e envia pelo canal; grava `lembrete_enviado_em` | [ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md) |
| Canais de lembrete | `app/Lembretes/{CanalLembrete,FabricaDeCanais,CanalComFallback}.php`, `app/Lembretes/Canais/{WhatsAppCloud,SmsTwilio,LogCanal}.php` | Interface de canal, cadeia WhatsApp → SMS, driver `log` para desenvolvimento | [ADR-006](adrs/ADR-006-interface-canal-lembrete-para-canais-plugaveis.md), [ADR-007](adrs/ADR-007-sms-via-twilio-como-canal-de-lembrete.md), [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback.md) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php`, `AnexoController` | Upload para o S3 e download por URL pré-assinada de 10 min | [ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md) |
| Criptografia | casts `encrypted` em `app/Models/Paciente.php` e `app/Models/Agendamento.php`; `app/Criptografia/HashCpf.php` | Cifra o CPF e as notas clínicas; HMAC do CPF para busca | [ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) |
| Eventos de agendamento | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/{RegistrarMudancaDeStatus,AvisarListaEspera}.php` | Registra a mudança de status no log; ao cancelar, marca como avisadas as entradas da lista de espera do dia (síncrono) | sem ADR |
| Comandos operacionais | `relatorios:faltas`, `pacientes:criptografar` | Relatório de faltas por clínica (CLI) e conversão de dados legados | — |

## 4. Fluxo de requisição

**Painel (web):** navegador → balanceador/nginx → PHP-FPM → middleware `web` (sessão no Redis, CSRF) → `auth` → `tenant` (`IdentificarTenant` define o `TenantContext` a partir de `users.tenant_id`) → controller → models com `BelongsToTenant` (consultas filtradas por `tenant_id`) → view Blade.

**API (app do paciente):**
1. `POST /api/v1/auth/token` com `email`, `senha`, `clinica` (slug) e `dispositivo`: o controller resolve o tenant pelo slug, valida o paciente e emite um token Sanctum por dispositivo ([ADR-009](adrs/ADR-009-sanctum-com-token-opaco-na-api.md)).
2. Demais rotas: `throttle:api` → `auth:sanctum` → `tenant` (o tenant vem do `tenant_id` do paciente dono do token) → controller → `Disponibilidade` / models.
3. Marcação concorrente: a criação roda em transação, com `lockForUpdate` no profissional, e responde **409** quando o horário acabou de ser ocupado.

**Lembretes (assíncrono):** `scheduler` → `lembretes:enfileirar` (a cada 10 min) → para cada tenant, calcula o "agora" no fuso da clínica (`Tenant::agora()`) → `Cache::add` como trava por agendamento → job na fila `notificacoes` do Redis → `worker` (`--tries=3 --timeout=60`; job com `timeout=30`, `backoff` de 30/120/300 s) → `CanalComFallback`: WhatsApp se o paciente tem `aceita_whatsapp` e telefone, senão (ou em caso de falha) SMS → grava `lembrete_enviado_em`.

**Anexos:** upload `POST /agendamentos/{id}/anexos` (máx. 10 MB; pdf, jpg, jpeg, png, txt) → S3 em `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}`; download `GET /anexos/{id}` → redirect para uma URL pré-assinada válida por 10 minutos.

## 5. Modelo de dados

Um único banco PostgreSQL ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)) e um único schema (`public`), com isolamento por coluna `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).

| Tabela | Principais colunas | Observações |
|--------|--------------------|-------------|
| `tenants` | `nome`, `slug` (único), `timezone` | A clínica. A coluna `schema` foi removida em 2022. |
| `users` | `tenant_id`, `name`, `email`, `password`, `papel` (admin, recepcao, profissional) | Equipe da clínica (login do painel). |
| `profissionais` | `tenant_id`, `nome`, `especialidade`, `registro`, `ativo` | |
| `servicos` | `tenant_id`, `nome`, `duracao_minutos` | A duração define o fim do agendamento. |
| `disponibilidades` | `tenant_id`, `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | |
| `bloqueios` | `tenant_id`, `profissional_id` (nulo = clínica inteira), `data`, `data_fim`, `motivo` | |
| `pacientes` | `tenant_id`, `nome`, `cpf` (**cifrado**), `cpf_hash` (HMAC, indexado), `telefone`, `email` (único por tenant), `senha` (hash, para o app), `aceita_whatsapp` | [ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) |
| `agendamentos` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (agendado, confirmado, cancelado, faltou, realizado), `notas_clinicas` (**cifrado**), `convenio`, `link_teleconsulta`, `lembrete_enviado_em` | Índice em (`profissional_id`, `inicio`). |
| `anexos` | `tenant_id`, `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | O arquivo fica no S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)). |
| `lista_espera` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `data_desejada`, `observacao`, `avisado_em` | |
| `personal_access_tokens` | `tokenable` (paciente), `name` (dispositivo), `token`, `last_used_at`, `expires_at` | Sanctum. |
| `failed_jobs`, `password_resets` | — | Padrão do Laravel. |

Fora do banco: fila, cache (travas de lembrete) e sessões no Redis ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md)); arquivos de anexo no S3.

## 6. Interfaces públicas

**API REST v1** (`routes/api.php`, prefixo /api/v1, JSON, autenticação Bearer do Sanctum):

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| POST | `/api/v1/auth/token` | — | Login do paciente (`email`, `senha`, `clinica`, `dispositivo`) e emissão do token |
| GET | `/api/v1/horarios` | Bearer | Horários livres de um profissional/serviço numa data (rejeita data no passado) |
| GET | `/api/v1/agendamentos` | Bearer | Agendamentos do paciente (paginado) |
| POST | `/api/v1/agendamentos` | Bearer | Marca ou reagenda (`reagendar_de`); 409 se o horário foi ocupado |
| DELETE | `/api/v1/agendamentos/{id}` | Bearer | Cancela; 404 se o agendamento for de outro paciente |

Compatibilidade: mudanças que quebrem contrato iriam para uma /api/v2, mantendo a v1 ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md)).

**Painel web** (`routes/web.php`): `/login`, `/logout`, `/agenda`, `/agendamentos/*`, `/anexos/{id}`, `/pacientes/*` (incluindo a busca por CPF via hash), `/profissionais`, `/lista-espera`. **`GET /health`** devolve `{"status":"ok"}` sem autenticação.

**Integrações de saída:** WhatsApp Cloud API (`graph.facebook.com/{versao}/{phone_number_id}/messages`, mensagem de template `lembrete_consulta` em `pt_BR`); Twilio (`api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`); S3 (API S3 via Flysystem); Sentry.

**CLI:** `lembretes:enfileirar` (agendado), `relatorios:faltas {clinica} --mes=AAAA-MM`, `pacientes:criptografar`.

## 7. Escalabilidade

- **App sem estado local:** sessão no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)) e anexos no S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)) permitem várias instâncias atrás do balanceador (`TrustProxies` com `$proxies = '*'`).
- **Trabalho assíncrono:** o envio de lembretes sai da requisição e vai para a fila `notificacoes`, escalável com mais processos `worker` ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md)). O enfileiramento é protegido contra sobreposição (`withoutOverlapping`) e duplicidade (`Cache::add`).
- **Migrations em O(1) clínicas:** com schema único, um deploy roda cada migration uma vez, independentemente do número de clínicas (900 ativas em 2025-02, segundo o #geral), em vez das ~5h30 com 380 schemas de 2022 ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Limites conhecidos:** um único banco para todas as clínicas (o limite de conexões do RDS já era preocupação em 2022); o `lembretes:enfileirar` percorre todos os tenants em sequência num só processo; busca de pacientes por `ilike` no banco ([ADR-015](adrs/ADR-015-busca-de-pacientes-com-scout-e-meilisearch.md) rejeitou um motor de busca dedicado).

## 8. Segurança

- **Autenticação:** painel com sessão (e-mail/senha, papéis admin/recepcao/profissional); API com token opaco Sanctum por dispositivo, revogável apagando o registro ([ADR-009](adrs/ADR-009-sanctum-com-token-opaco-na-api.md)); API com rate limit (`throttle:api`).
- **Isolamento entre clínicas:** `tenant_id` em todas as tabelas de clínica, escopo global `TenantScope` e middleware `IdentificarTenant`; testes em `tests/Feature/Tenancy/` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Dados sensíveis (LGPD):** CPF e notas clínicas cifrados pela aplicação (cast `encrypted`, chave `APP_KEY`); busca por CPF por HMAC-SHA256 com chave própria (`CPF_HASH_KEY`) ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)). CPF, `cpf_hash` e senha ficam ocultos na serialização do model.
- **Anexos:** bucket privado; download só por URL pré-assinada de 10 minutos, emitida após login e escopo de tenant ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)).
- **Segredos** por variável de ambiente: `APP_KEY`, `CPF_HASH_KEY`, credenciais de Twilio, WhatsApp, AWS e Sentry.

## 9. Observabilidade

- **Erros:** Sentry (`sentry/sentry-laravel` 4, `config/sentry.php`, integração em `app/Exceptions/Handler.php`); `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`, ou seja, sem tracing de performance por padrão.
- **Logs:** canal configurável por `LOG_CHANNEL` (`stderr` no `.env.example`, adequado a contêiner). Eventos de negócio registrados em log: mudança de status do agendamento (`RegistrarMudancaDeStatus`), aviso à lista de espera, falha de canal de lembrete (`CanalComFallback`, nível warning) e lembretes no driver `log` em desenvolvimento.
- **Saúde:** `GET /health` responde `{"status":"ok"}` sem tocar no banco (`3f8c39d`); healthcheck dos contêineres no `docker-compose.yml`. **Needs Input:** as fontes não dizem quem consome a rota em produção (balanceador, monitor externo).
- **Fila:** jobs que esgotam as tentativas vão para `failed_jobs` e podem ser reprocessados com `queue:retry`.
- **Needs Input:** não há métricas (latência, tamanho de fila, taxa de entrega por canal) nem dashboards versionados no repositório; as fontes citam só um alerta de volume no Sentry criado depois do postmortem de 2022.

## 10. Riscos

| Risco | Evidência no código / fontes | Impacto |
|-------|------------------------------|---------|
| **Escopo de tenant inativo fora de requisições HTTP.** O `TenantScope` só filtra quando o `TenantContext` está ativo, e ele só é definido pelo middleware e pelo login da API. Comandos, jobs e listeners (`EnfileirarLembretes`, `EnviarLembreteAgendamento`, `AvisarListaEspera`, `RelatorioFaltas`) rodam sem contexto e dependem de `where('tenant_id', ...)` escrito à mão. A ata de 2022-05-20 previa que "os jobs carregam o `tenant_id` no payload", mas o job atual carrega só o `agendamentoId`. | `app/Tenancy/TenantScope.php`, `app/Jobs/EnviarLembreteAgendamento.php` | Um filtro esquecido em código assíncrono expõe ou altera dados de outra clínica, justamente o risco que a [ADR-003](adrs/ADR-003-isolamento-por-schema-por-clinica.md) evitava. |
| **Fuga do escopo global** por `DB::table`, SQL cru ou `withoutGlobalScopes`. Hoje `DB::table` aparece em `app/Console/Commands/CriptografarDadosPacientes.php`, que percorre os pacientes de todas as clínicas. | ata de 2022-05-20, "Riscos discutidos" | Mesmo vazamento; a mitigação é revisão de código e os testes de isolamento. |
| **`tenant_id` aceita nulo** nas tabelas de clínica (`foreignId('tenant_id')->nullable()` na migration de 2022-06-09). | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` | Registros sem clínica ficam invisíveis no escopo ou escapam dele em código sem contexto. |
| **Gestão das chaves de criptografia.** Perder ou rotacionar `APP_KEY` ou `CPF_HASH_KEY` sem reprocessar os dados torna CPF e notas ilegíveis ou quebra a busca por CPF. | [ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) | Perda de dados sensíveis ou da busca. |
| **Fallback de lembrete só por exceção.** Se o WhatsApp aceitar a chamada e não entregar, o SMS não sai; não há webhook de status. Pacientes sem opt-in dependem do SMS. | `app/Lembretes/CanalComFallback.php` | Lembretes não entregues, mais faltas. |
| **Redis como ponto único** de fila, cache (travas de lembrete) e sessão. | `config/queue.php`, `config/cache.php`, `config/session.php` | Uma indisponibilidade derruba login, envio de lembretes e a proteção contra duplicados ao mesmo tempo. |
| **Lista de espera não notifica o paciente.** O `AvisarListaEspera` só grava `avisado_em` e escreve no log; nenhum canal é acionado. | `app/Listeners/AvisarListaEspera.php` | Funcionalidade pode ser percebida como entregue sem estar. **Needs Input:** não se sabe se o aviso é feito manualmente pela recepção. |
| **Fuso horário.** Horários gravados no fuso da clínica e `now()` do Postgres em UTC já causaram lembretes 3h adiantados (2022-11-08). | `app/Models/Tenant.php` (`agora()`), `81c9949` | Regressão em qualquer novo código que compare horário no banco. |
| **Compromisso de não quebrar a /api/v1** com apps antigos instalados, sem versionamento formal de contrato no repositório (o contrato ficava no Postman). | [ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md) | Mudança inadvertida quebra pacientes que não atualizam o app. |
| **Documentação de 2019 desatualizada.** `docs/ARQUITETURA.md` descreve schema por clínica, e-mail por SMTP, disco local, VPS e GraphQL. | `docs/ARQUITETURA.md` | Agentes e pessoas novas tomam o obsoleto como vigente; este HLD e as ADRs são a referência atual. |

## O que mudou em relação ao ARQUITETURA.md

| ARQUITETURA.md (2019) | Hoje | ADR |
|-----------------------|------|-----|
| Um schema por clínica, `search_path`, `tenants:migrate`, `tenants:criar` | Schema único com `tenant_id` e escopo global; `php artisan migrate` | [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) (substitui a [ADR-003](adrs/ADR-003-isolamento-por-schema-por-clinica.md)) |
| `lembretes:enviar` síncrono, por e-mail/SMTP, no cron | `lembretes:enfileirar` + fila Redis + worker; WhatsApp com fallback para SMS | [ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md), [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback.md) |
| Anexos no disco local, download pelo Laravel | S3 com URL pré-assinada | [ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md) |
| Sessão em arquivo | Sessão no Redis | [ADR-012](adrs/ADR-012-sessoes-no-redis.md) |
| Uma VPS; deploy com `scripts/deploy.sh`; mailhog no compose | AWS (RDS, ElastiCache, balanceador); contêineres `worker` e `scheduler`; sem mailhog | [ADR-010](adrs/ADR-010-hospedagem-na-aws.md) |
| Pacientes não acessam o sistema; "App em React Native com GraphQL" como próximo passo | App do paciente consumindo REST /api/v1 com Sanctum | [ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md), [ADR-009](adrs/ADR-009-sanctum-com-token-opaco-na-api.md) |
| "Microsserviço da agenda em 2020" | Agenda continua no monólito (`app/Agenda/Disponibilidade.php`) | [ADR-001](adrs/ADR-001-monolito-laravel-com-telas-em-blade.md) |
