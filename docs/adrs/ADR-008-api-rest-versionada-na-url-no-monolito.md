# ADR-008: API REST versionada na URL (/api/v1) dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Marcos Teixeira
- **Relações:**
  - relates to [ADR-001](ADR-001-monolito-laravel-com-telas-em-blade.md)

## Contexto e problema

Em fevereiro de 2021, Rafael e Beatriz fecharam o escopo do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então "tudo é Blade" ([ADR-001](ADR-001-monolito-laravel-com-telas-em-blade.md)), e era preciso uma API. Um app de loja não pode forçar atualização: "tem paciente que vai ficar meses com a versão velha instalada" (Beatriz, #arquitetura, 2021-02-17).

## Opções consideradas

1. **Versão na URL** (/api/v1/...), proposta da Beatriz.
2. **Versão no header**, levantada pelo Marcos como mais "correta".

Onde hospedar a API: no mesmo monólito, em `routes/api.php` (Rafael).

## Decisão

API REST com a versão na URL, /api/v1, morando no próprio monólito Laravel (`routes/api.php`). Mudanças que quebrem contrato criariam uma /api/v2, com a `v1` viva até os pacientes atualizarem.

Motivos: a versão na URL "é mais fácil de enxergar no log e de rotear. e no app é só a base url" (Beatriz); "vai de URL. simples" (Rafael). O contrato da v1 foi rascunhado no Postman (2021-02-22) e a API entrou em produção em 2021-03-24.

## Divergência entre fontes

O `docs/ARQUITETURA.md` (2019) previa, em "Próximos passos", um "App do paciente em React Native, consumindo uma API GraphQL". O #arquitetura de 2021 registra a decisão por REST sem mencionar GraphQL. **Fonte adotada:** o #arquitetura, porque registra a decisão efetivamente tomada, é posterior e bate com o código (`routes/api.php` com prefixo `v1` e controllers em `app/Http/Controllers/Api/V1`). O documento de 2019 expressa só uma intenção.

**Needs Input:** não há registro de que o GraphQL tenha sido avaliado e descartado em 2021, nem de qual tecnologia o app usa (o app está fora do repositório).

## Consequências

### Positivas
- Contrato estável: o app 3.0 "continua usando /api/v1, não precisou de v2" (Beatriz, 2023-08-01), e o upgrade para Laravel 10 "não mudou nada pra fora" (Rafael, 2023-07-05).
- Painel e API compartilham models, regras de tenant e, desde 2025, o serviço de disponibilidade (`8cd4f7d`).

### Negativas
- O compromisso de não quebrar a v1 vale enquanto houver app antigo instalado; toda mudança na API precisa ser compatível ou virar uma v2.
- A API divide o processo e o deploy com o painel: no incidente de 2022-04-12, o app teve erro 500 junto com o painel (postmortem, "Impacto").

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, de 2021-02-17 10:00 a 10:30, 2021-02-22, 2021-03-24, 2023-07-05 e 2023-08-01.
- Rastro: `docs/ARQUITETURA.md`, seção "Próximos passos".
- Commit `e75f608` (2021-03-04): "feat(api): login do paciente por token", que cria `app/Http/Controllers/Api/V1/AuthController.php` e altera `routes/api.php`.
- Commits `c1f87bc`, `5d1b376`, `b267361` (de 2021-03-09 a 2021-03-17): endpoints de horários, agendamentos e cancelamento.
- Commit `4f09b9c` (2021-03-23): testes dos endpoints da v1.
- Arquivos no HEAD: `routes/api.php`, `app/Http/Controllers/Api/V1/HorarioController.php`.
