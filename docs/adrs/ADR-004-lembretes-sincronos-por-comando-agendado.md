# ADR-004: Lembretes enviados de forma síncrona por um comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **Decisores:** Rafael Lima (CTO), Juliana Prado
- **Relações:**
  - superseded by [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md)

## Contexto e problema

O MVP precisava mandar um lembrete de consulta por e-mail ao paciente (ata do kickoff, seção 1). A ata já indicava a forma: "Lembretes: comando agendado no cron (detalhes com a Juliana)". Na época eram três clínicas.

## Opções consideradas

- **Comando agendado que envia os e-mails na hora (síncrono)**, a escolhida.
- **Needs Input:** as fontes não registram outra alternativa avaliada em 2019. O "por enquanto síncrono mesmo" do Rafael sugere que o envio assíncrono foi lembrado, mas não há registro de que tenha sido discutido nem de por que ficou de fora além do número de clínicas.

## Decisão

O comando `lembretes:enviar`, agendado no `app/Console/Kernel.php` para rodar a cada 10 minutos (o cron do servidor chama `schedule:run` a cada minuto), busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail de forma síncrona pelo SMTP configurado e grava `lembrete_enviado_em`.

Motivo registrado: "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, #arquitetura, 2019-06-03).

## Consequências

### Positivas
- Simples de implementar e de operar numa única VPS, sem serviço extra (ARQUITETURA, "Lembretes" e "Infraestrutura").

### Negativas
- O tempo de execução cresce com o volume. Em 2020-02-10, o comando levou 14 minutos. Como o cron chama a cada 10, duas execuções se sobrepuseram e pacientes receberam o lembrete duas ou três vezes (#arquitetura, 2020-02-11).
- O envio depende da velocidade do SMTP, já que é aberta uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde (Juliana, 2020-02-11).
- Esses problemas levaram à [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md), que tirou o envio de dentro do comando.

## Evidências

- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2 ("Lembretes: comando agendado no cron").
- Rastro: `contexto/slack/arquitetura.md`, 2019-06-03 15:40–15:42 e 2020-02-11.
- Rastro: `docs/ARQUITETURA.md`, seção "Lembretes".
- Commit `2187466` (2019-06-04): "lembrete de consulta por email", que cria `app/Console/Commands/EnviarLembretes.php` e `app/Mail/LembreteConsulta.php` e altera `app/Console/Kernel.php`.
- Commit `4115d91` (2019-07-05): não manda lembrete para agendamento cancelado.
- Commit `d79772d` (2020-02-17): remove `app/Console/Commands/EnviarLembretes.php` (substituição).
