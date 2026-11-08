# API REMObs/PNBOIA 2.30.0

Primeira release publicada neste repositório. A 2.30.0 é a versão em produção em `https://api-boias.remobs.com.br`
desde 27/10/2026.

## O que há nesta versão

- Bancadas de testes (estações não públicas com `buoy_id` a partir de 100) visíveis para quem tem a permissão
  `buoys:benches:read`. Para os demais usuários nada muda.
- As versões anteriores estão resumidas no [CHANGELOG.md](CHANGELOG.md). As mais recentes para quem integra:
  flags de QC no NetCDF (2.28.0), missões inteiras de glider e sailbuoy em streaming (2.29.0), posição medida de cada
  fundeio em `/v2/moored/metadata` (2.27.0) e o cabeçalho `X-Data-Periods` (2.26.0).

## Mudanças nos dados

As mudanças recentes nos dados (divisão da estação de Itajaí em 07/11/2026, correções de
hora, posição e ADCP) estão em [MUDANCAS_NOS_DADOS.md](MUDANCAS_NOS_DADOS.md), com os `buoy_id` afetados. As
propostas ainda em discussão estão no topo daquele arquivo.

## Documentação

- Tutorial PT-BR 1.23 e EN 1.20, em markdown e PDF (anexos desta release).
- Especificação OpenAPI: a da versão em produção, em `https://api-boias.remobs.com.br/openapi.json` (a cópia desta
  versão foi retirada; a primeira guardada aqui é a da 2.30.1, em `docs/openapi-2.30.1.json`).

Para ser avisado das próximas versões: **Watch > Custom > Releases**.
