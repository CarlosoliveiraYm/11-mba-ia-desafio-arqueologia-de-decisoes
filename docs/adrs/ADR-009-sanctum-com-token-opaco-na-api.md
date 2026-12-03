# ADR-009: Autenticação da API com Laravel Sanctum (token opaco por dispositivo)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Juliana Prado
- **Relações:**
  - depends on [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)

## Contexto e problema

A API do app do paciente ([ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)) precisava autenticar pacientes. Um requisito apareceu na discussão: poder derrubar o acesso quando o "paciente perde o celular" ou quando a "clínica bloqueia o paciente" (Juliana, #arquitetura, 2021-02-17).

## Opções consideradas

1. **JWT com o pacote jwt-auth (de tymon)**, que a Beatriz usava no emprego anterior, com revogação por blacklist no cache ou token curto com refresh.
2. **Laravel Sanctum**, com token opaco guardado no banco.

## Decisão

Opção 2: "REST, /api/v1, Sanctum com um token por dispositivo" (Rafael, 2021-02-17 10:30).

Motivos registrados:

- "jwt stateless é chato de revogar" (Juliana); com blacklist ou refresh, "a gente reinventa sessão em cima de jwt. o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha" (Rafael);
- "é oficial do laravel, menos uma dependência de terceiro" (Beatriz).

## Consequências

### Positivas
- Revogação simples: apagar o registro em `personal_access_tokens`.
- Um token por dispositivo: o login aceita o campo `dispositivo` e cria o token com esse nome (`app/Http/Controllers/Api/V1/AuthController.php`).

### Negativas
- Cada requisição autenticada consulta a tabela de tokens no banco.
- Com o schema por clínica ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)), a tabela de tokens ficava no schema da clínica, e o app precisava mandar o slug da clínica no login e no header `X-Clinica` para o middleware ajustar o `search_path` antes do Sanctum (Rafael, 2021-02-18). Depois da unificação ([ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)), o tenant passou a ser identificado pelo dono do token (`9356b12`).
- A expiração de tokens só ganhou coluna própria (`expires_at`) no upgrade de 2023 (`database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`). **Needs Input:** as fontes não dizem qual política de expiração está configurada em produção.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, 2021-02-17 10:20–10:30 e 2021-02-18 15:12–15:20.
- Commit `4381c6b` (2021-03-02): "feat(api): instala sanctum", com `config/sanctum.php` e `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Commit `e75f608` (2021-03-04): login do paciente por token (`app/Models/Paciente.php` com `HasApiTokens`).
- Commit `9356b12` (2022-07-12): tenant identificado pelo dono do token.
- Arquivo no HEAD: `routes/api.php` (`auth:sanctum`).
