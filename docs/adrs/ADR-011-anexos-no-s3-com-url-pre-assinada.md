# ADR-011: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:**
  - depends on [ADR-010](ADR-010-hospedagem-na-aws.md)

## Contexto e problema

Em 2021-08-09, uma segunda instância da aplicação subiu atrás do balanceador ([ADR-010](ADR-010-hospedagem-na-aws.md)). No dia seguinte, a Clínica Movimento relatou que "o anexo sumiu": o exame enviado de manhã dava 404, e o erro se reproduzia "uma vez sim uma vez não". Causa: os anexos ficavam na pasta `anexos` dentro de `storage/app` (o conteúdo não é versionado), no disco local do servidor; "upload caiu numa instância e o download na outra" (Juliana, #arquitetura, 2021-08-10). A segunda instância foi retirada até a correção.

## Opções consideradas

1. **Manter o disco local e operar com uma instância só**, a medida temporária adotada no mesmo dia ("tira a segunda instância por enquanto").
2. **Mover os anexos para o S3**, com download por URL pré-assinada.

**Needs Input:** as fontes não registram outras alternativas, como sistema de arquivos compartilhado ou afinidade de sessão no balanceador.

## Decisão

Opção 2: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (Rafael, 2021-08-10 11:05). O bucket foi criado com bloqueio de acesso público e criptografia, e a aplicação ganhou uma role só com permissão de gravar e ler objetos nele (Thiago, 11:08). Os arquivos existentes foram copiados por um comando de migração (`anexos:migrar-para-s3`), cerca de 41 mil, e o disco local foi apagado depois da conferência das contagens (2021-08-18 e 2021-08-19).

## Consequências

### Positivas
- A aplicação deixou de depender do disco da instância para anexos, e as duas instâncias voltaram ao balanceador em 2021-08-18, com upload e download testados alternando instâncias.
- O arquivo nunca é público: o download usa uma URL temporária, hoje com 10 minutos de validade (`ArmazenamentoAnexos::VALIDADE_MINUTOS`).
- Os caminhos no bucket são separados por tenant (prefixo "tenants", seguido do id da clínica e do id do agendamento) em `app/Anexos/ArmazenamentoAnexos.php`.

### Negativas
- Mais uma dependência externa, e o desenvolvimento local precisa de um S3 simulado: hoje o S3Mock da Adobe no `docker-compose.yml`, com o bucket criado na subida (`23ac85a`).
- O download deixou de passar pelo Laravel conferindo o login a cada byte: quem tiver a URL pré-assinada a usa até ela expirar.
- Ajustes posteriores de `content-type` (`6ac7756`) e do Flysystem 3 (`d83fcc2`).

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, de 2021-08-10 09:12 a 2021-08-19 11:40.
- Rastro: `docs/ARQUITETURA.md`, seção "Anexos" (estado anterior, em disco local).
- Commit `72295a3` (2021-08-10): "feat: disco s3 e serviço s3 local no compose", em `docker-compose.yml`.
- Commit `1eec607` (2021-08-11): "feat: anexos no s3 com url temporária", que cria `app/Anexos/ArmazenamentoAnexos.php` e altera `app/Http/Controllers/AnexoController.php` e `config/filesystems.php`.
- Commit `220dd2e` (2021-08-12): `app/Console/Commands/MigrarAnexosParaS3.php` (removido depois de executado em `d7a7363`).
- Commit `e1f518b` (2021-09-14): testes de anexos com storage fake.
