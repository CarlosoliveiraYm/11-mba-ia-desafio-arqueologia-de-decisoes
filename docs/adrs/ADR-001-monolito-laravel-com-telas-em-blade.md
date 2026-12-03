# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO)
- **Relações:**
  - relates to [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)

## Contexto e problema

O MVP da Horalis precisava estar em produção para três clínicas parceiras no começo de julho de 2019, com prazo de três meses que a CEO tratou como "inegociável", porque a primeira mensalidade das parceiras começava a contar em julho. O escopo era agenda, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e relatório simples. O time técnico tinha duas pessoas, Rafael e Juliana (ata do kickoff, seções 1 e 2).

Era preciso decidir a stack e a forma de construir o sistema.

## Opções consideradas

1. **Monólito PHP com Laravel e telas em Blade**, sem front-end separado.
2. **Back-end em Node com uma SPA em React.**

## Decisão

Opção 1: um monólito em PHP com Laravel e telas renderizadas no servidor em Blade, sem front-end separado. Motivos registrados na ata:

- o time domina PHP e Laravel e já entregou projetos assim;
- com três meses de prazo, não havia espaço para aprender uma stack nova nem para manter dois projetos (API + front);
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

A opção 2 foi descartada porque "ninguém do time tem experiência real com essa combinação e o prazo do MVP não comporta a curva de aprendizado". Rafael registrou que poderia fazer sentido rever "se houver app ou front mais rico, mas não agora".

O primeiro dia do repositório reflete a decisão: o scaffolding de front-end do Laravel (Vue, Sass, webpack) foi removido com a mensagem "vamos de blade puro".

## Consequências

### Positivas
- Um único projeto para desenvolver, testar e publicar, coerente com o time de duas pessoas e o prazo do MVP (ata).
- Não há build de JavaScript: o visual vem de um CSS simples em `public/css/painel.css` (`docs/ARQUITETURA.md`, seção "Visão geral").
- Quando o app do paciente surgiu, a API foi acrescentada no mesmo monólito, em vez de num serviço novo ([ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)).

### Negativas
- A própria ata deixa a revisão em aberto para um front "mais rico", o que mostra que a escolha limita a interatividade do painel.
- O `docs/ARQUITETURA.md` (2019) listava como próximo passo "separar a agenda num microsserviço em 2020". Nenhum commit implementa essa separação. Em 2025 a regra de disponibilidade foi extraída para um serviço interno do próprio monólito (`app/Agenda/Disponibilidade.php`, commit `e3b2252`). **Needs Input:** não há registro de que o microsserviço tenha sido avaliado e descartado; falta saber se a ideia foi abandonada formalmente ou só esquecida.

## Evidências

- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção "2. Stack e forma de construir o sistema".
- Rastro: `docs/ARQUITETURA.md`, seções "Visão geral" e "Próximos passos".
- Commit `c5c258b` (2019-04-01): "projeto inicial (laravel 5.8)", que cria `composer.json` e `app/Http/Kernel.php`.
- Commit `92b00f0` (2019-04-01): "remove frontend do skeleton, vamos de blade puro", que remove `webpack.mix.js`, `package.json` e `resources/js/app.js`.
- Arquivos no HEAD: `resources/views/layouts/painel.blade.php`, `routes/web.php`.
