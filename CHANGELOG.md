# Mudanças da API

Uma entrada por versão, a mais nova primeiro. A data é a da versão. Mudanças nos **dados** (estações divididas,
correções, requalificações) ficam em [MUDANCAS_NOS_DADOS.md](MUDANCAS_NOS_DADOS.md). Desde a 2.30.1,
`GET https://api-boias.remobs.com.br/changelog` devolve este mesmo arquivo; a versão em produção aparece em
`/openapi.json` (`info.version`).

## 2.40.1 (19/12/2026)

- `GET /public/moored/stations` (a rota sem token) passa a listar só as estações do PNBOIA. As estações do REMObs
  aparecem em `/v2/buoys`, com token, para os usuários com acesso autorizado a elas. O formato da resposta não muda.
- Tutoriais PT 1.38 / EN 1.35.

## 2.40.0 (16/12/2026)

- Novas rotas `GET /v2/drifting_spotter/registries`, `/observations` e `/track`: os Spotters à deriva da parceria
  com a SOFAR (ondas, vento, temperatura da superfície do mar e trajetória). Só para usuários com o perfil
  `dados-integrais`.
- As rotas `/v1/drift` (legado) foram desativadas; os dados dos Spotters à deriva estão nas rotas novas.
- Tutoriais PT 1.36 / EN 1.33.

## 2.39.1 (14/12/2026)

- `/v1` (legado): `qualified_data/bmobr_qartod` passa a aceitar as estações 21, 47 e 54, que antes recebiam erro 400.
  `/v1/info/metadata?response_type=txt` voltou a funcionar (dava erro 500 em todas as estações) e lista as flags
  QARTOD (1, 2, 3, 4 e 9). No catálogo da v1 (`/v1/info/available_buoys`), o campo `api_endpoint` passou a apontar
  para rotas que existem; antes algumas não existiam ou não tinham dados.

## 2.39.0 (07/12/2026)

- `GET /v2/moored/metadata`: novo campo `hull.hull_number`, o número do casco ("AX19", "BM03", "SPOT-30404R") do
  período escolhido ou, sem `register_id`, o casco atual da estação. O `.txt` de metadados ganha a linha "Casco". Desde
  07/12/2026 o nome da estação não termina mais no código do casco (ver MUDANCAS_NOS_DADOS.md).
- Tutoriais PT 1.35 / EN 1.32.

## 2.38.0 (07/12/2026)

- `GET /v2/moored/metadata`: no histórico de funcionamento, o mesmo sensor instalado em várias alturas ou
  profundidades num período vira uma entrada só, com as posições em `depths_m` / `heights_m`. Novos campos
  `depths_without_data_m` / `heights_without_data_m` (posições instaladas que não mandaram dado no período) e
  `has_data`. Posições que nunca mandaram dado na estação deixam de aparecer. O `.txt` de metadados segue o mesmo
  formato ("profundidades 1 e 10 m; 20 m sem dados").
- Tutoriais PT 1.34 / EN 1.31.

## 2.37.2 (02/12/2026)

- `GET /v2/moored/data?response_type=bufr`: a mensagem passa a usar só os períodos em que a boia está fundeada (a
  posição enviada é a de referência do fundeio; uma boia à deriva não gera BUFR). O nome da estação, limitado a 20
  caracteres, perde o código do casco e o tipo de plataforma quando não cabe, em vez de ser cortado. O cabeçalho
  passa a indicar observação de boia (subcategoria internacional 25).
- Tutoriais PT 1.33 / EN 1.30.

## 2.37.1 (30/11/2026)

- `GET /v2/moored/data?response_type=bufr`: os valores marcados como suspeitos pelo controle de qualidade (flag 3)
  passam a ir na mensagem. Continuam ausentes os reprovados (flag 4) e os não avaliados (flag 2).
- Tutoriais PT 1.32 / EN 1.29.

## 2.37.0 (30/11/2026)

- `GET /v2/moored/data?response_type=bufr`: nas estações do PNBOIA a mensagem BUFR passa a ser horária (a leitura mais
  próxima de cada hora, carimbada na hora cheia); nas demais continua sinótica (00/06/12/18 UTC). O cabeçalho
  `X-Data-Resolution` diz `hourly` ou `synoptic`.
- A mensagem usa um só sensor de referência por grupo de grandezas (Gill para vento, pressão, temperatura e umidade;
  Triaxys G3 para ondas) e passa a trazer a altura dos sensores, a profundidade da TSM, o período de média do vento, o
  tipo de boia, a altura máxima de onda, o espalhamento e a duração do registro de ondas. Blocos que a boia não mede
  saem ausentes.

## 2.36.0 (23/11/2026)

- `GET /v2/moored/timeseries`: novo parâmetro `by_sensor`. Com `by_sensor=true` a resposta traz uma série por sensor,
  com todos os fundeios da estação no período, em vez da série da estação (um sensor de referência por fundeio). Cada
  linha vem com `sensor_id`, `sensor_name` e `sensor_index` (1 para a primeira unidade daquele modelo no fundeio, 2
  para uma segunda); separe as séries por `sensor_id` e `sensor_index`. Com `synoptic=true`, um registro por horário
  sinótico para cada sensor. Pedidos sem `by_sensor` não mudam.
- Tutoriais PT 1.30 / EN 1.27.

## 2.35.0 (21/11/2026)

- Nova `GET /v2/glider/surface-reports`: o relatório de cada ligação do glider, lido do diálogo de superfície do
  SFMC 1 a 2 min depois da ligação, com o GPS, o motivo da emersão, os abortos, os erros e as verificações
  (`status` ok, aviso ou alerta).
- Tutoriais PT 1.29 / EN 1.26.

## 2.34.0 (20/11/2026)

- `GET /v2/moored/metadata`: cada período de `operating_history` passa a trazer também `start_datetime` e
  `end_datetime`, o início e o fim com a hora (UTC). `start_date` e `end_date` continuam só com o dia.
- Tutoriais PT 1.28 / EN 1.25.

## 2.33.0 (20/11/2026)

- `GET /v2/moored/metadata`: cada período de `operating_history` passa a trazer `antenna_id`, a antena que
  transmitiu naquele período. A antena acompanha o casco, então um fundeio anterior pode ter outra; o `antenna_id`
  de `/v2/buoys` continua sendo o da configuração atual. Vem `null` quando a antena do período não foi registrada.
- Tutoriais PT 1.27 / EN 1.24.

## 2.32.0 (18/11/2026)

- A série sinótica das boias fundeadas e do sailbuoy passa a ter um registro a cada 6 horas, nos horários 00, 06, 12
  e 18 UTC (antes eram 8 por dia, de 3 em 3 horas). A regra de escolha não muda: a leitura mais próxima de cada
  horário, até 30 minutos antes ou depois, com a data do horário nominal. Vale para `synoptic=true`, para quem não
  tem a permissão de resolução integral e para o `response_type=bufr`. As séries integrais, as estações PNBOIA e o
  glider não mudam.
- `response_type=bufr` volta a funcionar (respondia `500` desde a 2.31.0).
- Tutoriais PT 1.26 / EN 1.23.

## 2.31.0 (16/11/2026)

- `GET /v2/buoys` passa a trazer `project`, o programa da estação: `PNBOIA` ou `REMOBS`, o mesmo campo que
  `/public/moored/stations` já trazia. As séries das estações PNBOIA são integrais para qualquer usuário; as REMOBS
  dependem da permissão de resolução integral. Os demais campos não mudam.
- Tutoriais PT 1.25 / EN 1.22.

## 2.30.1 (08/11/2026)

- Datas em `start_date`/`end_date`: além de `YYYY-MM-DD` e `YYYY-MM-DDTHH:MM:SS`, passam a ser aceitos frações de
  segundo, o sufixo `Z`, um fuso `+HH:MM`/`-HH:MM` (convertido para UTC) e o espaço no lugar do `T`
  (`2026-11-05 12:00:00`, a forma em que a API devolve as datas). Antes essas formas davam `422`. As formas já aceitas
  não mudam, e uma janela com início depois do fim continua devolvendo `200` sem dados.
- `GET /changelog` e a seção changelog do `/docs` passam a mostrar este arquivo.
- Descrições no `/docs`: `source` de `measured_positions` lista os cinco valores (`gps_orbit`, `gps`,
  `planned_verified`, `planned_launch_fix`, `planned_unverified`); `kind`, `drogue` e `drogue_depth_m` dos derivadores
  explicam que todos são SVP e que `drogue` separa os com âncora dos sem âncora. O filtro `kind` aceita os mesmos
  valores de antes.
- Rotas internas da equipe deixam de aparecer no `/docs` e no `/openapi.json`. Nada muda nas rotas documentadas.
- Tutoriais PT 1.24 / EN 1.21.

## 2.30.0 (27/10/2026)

- As bancadas de testes (estações com `buoy_id` a partir de 100, não públicas) ficam visíveis para quem tem a
  permissão `buoys:benches:read`, em `/v2/buoys`, `/v2/moored/latest` e nas rotas por boia. As demais estações não
  públicas seguem restritas.

## 2.29.0 (26/10/2026)

- `/v2/glider/data` e `/v2/sailbuoy/data` em `csv_wide` e `json` passam a ser transmitidos aos poucos (streaming),
  como `/v2/moored/data`: dá para baixar missões inteiras. O conteúdo é o mesmo da 2.28.0.
- O aviso de colisão de colunas do `csv_wide` passa a vir no fim do arquivo.
- O filtro `variables` também reduz a leitura no servidor (respostas filtradas mais rápidas).
- Valores ou posições inválidos (NaN) no JSON de glider e sailbuoy saem como campo ausente, sem quebrar a resposta.

## 2.28.0 (26/10/2026)

- NetCDF de `/v2/moored/data`, `/v2/glider/data` e `/v2/sailbuoy/data`: cada variável ganha a variável auxiliar
  `<variável>_qc` (int8) com a flag agregada do QARTOD (`1` aprovado, `2` não avaliado, `3` suspeito, `4` reprovado,
  `9` ausente; instante sem observação = `9`). Antes o NetCDF trazia só os valores.
- CORS: `Content-Disposition` exposto, para o navegador salvar o arquivo com o nome que a API dá.
- `X-Data-Resolution` também nos `csv`/`html` de glider e sailbuoy.

## 2.27.0 (25/10/2026)

- `/v2/moored/metadata`: cada período de `operating_history` ganha `latitude`/`longitude` (posição registrada do
  período) e `measured_positions`, a posição medida pelo GPS por trecho estável do fundeio (`latitude`, `longitude`,
  `r50_m`, `r95_m`, `n_fixes`, `source`, `uncertainty_m`). Lista vazia nos períodos que não são `FUNDEADA` e nos
  fundeios cuja posição medida ainda não foi calculada. Aditivo.

## 2.26.0 (23/10/2026)

- Visão pública dos períodos de boias fundeadas, entregue desligada: quando for ligada, quem não tem a permissão de
  períodos lê dados só dos períodos `FUNDEADA` e `DERIVA`. Novo cabeçalho `X-Data-Periods: public|all` nas respostas
  de dados de boias. Enquanto estiver desligada, todas as respostas trazem `all`.
- `/v2/moored/data` com `register_id` de um período fora da visão pública responde `404`.
- Correção: `X-Data-Resolution` voltou aos `csv`/`html` de `/v2/moored/timeseries` e `/v2/moored/observations`.

## 2.25.0 (19/10/2026)

- Rotas internas da equipe. Nada muda para quem usa a API.

## 2.24.0 (19/10/2026)

- Rotas internas da equipe. Nada muda para quem usa a API.

## 2.23.2 (18/10/2026)

- Correção: `/v1/info/metadata` em `html` voltou a funcionar para as boias com ficha de casco.

## 2.23.1 (09/10/2026)

- `last_date_time` de `/v2/glider/metadata` e `/v2/sailbuoy/metadata` passa a ser o último dado daquela implantação
  (antes vinha de um campo por equipamento, desatualizado). Mesmo nome e formato.

## 2.23.0 (05/10/2026)

- `/public/moored/stations` ganha `name`, `local`, `deploy_date`, `water_depth` e `last_date_time` (ISO 8601 com `Z`).

## 2.22.0 (05/10/2026)

- Nova rota sem token `GET /public/moored/stations`: posição, modo, tipo e programa (PNBOIA/REMObs) de cada estação
  fundeada pública, para mapas em páginas públicas. Nunca devolve medições. Atualizada a cada 60 s.

## 2.21.0 (23/09/2026)

- Derivadores (`/v2/drifter/*`) passam a exigir a permissão `derivadores:read`.

## 2.20.1 (23/09/2026)

- Flutuadores Argo (`/v2/argo/*`) passam a exigir a permissão `argos:read`.

## 2.20.0 (14/09/2026)

- `variable_id` em `/v2/glider/observations` e `/v2/sailbuoy/observations`, logo antes de `variable_short_name`, como
  em `/v2/moored/observations`. Quem lê o CSV pela posição da coluna vê um deslocamento de uma coluna.

## 2.19.0 (24/08/2026)

- Correção: `/v2/moored/timeseries` podia devolver série vazia de vento (boia 43) por usar o mapeamento de série
  canônica de um período antigo. Agora vale só o mapeamento do período consultado e, se a série canônica vier vazia, a
  rota devolve a série direta (`canonical: false`).

## 2.18.1 e 2.18.2 (24/08/2026)

- Correções no `/v1` antigo: datas `YYYY-MM-DD` aceitas em todo o `/v1/qualified_data`; `/v1/info/metadata` não
  responde mais `500` para boias sem ficha de casco completa.

## 2.18.0 (13/08/2026)

- NetCDF do glider: a profundidade passa a ser coordenada de cada observação (arquivos centenas de vezes menores, sem
  truncar).
- `csv_wide` de boias fundeadas não escreve mais o texto `nan`; aviso `#` quando duas instalações do mesmo sensor
  caem na mesma coluna; linha de cabeçalho das colunas também em janela sem dado (glider e sailbuoy); o `csv_wide` do
  sailbuoy diz que o vento vem normalizado a 10 m.
- `sensor_latitude` e `sensor_longitude` saem dos catálogos de glider e sailbuoy (nessas plataformas a posição é
  coluna de cada observação).
- `variable` de `/v2/{moored,glider,sailbuoy}/observations` passa a ser validado contra o catálogo da plataforma: nome
  de outra plataforma responde `404` apontando o catálogo certo (`/v2/moored/timeseries` e `/v2/moored/latest` seguem
  conferindo contra o catálogo global).

## 2.17.0 (10/08/2026)

- Nova `GET /v2/sailbuoy/track`: a posição da embarcação, um fix por linha (`source=datalogger|autopilot|all`), com
  `time_to_gps_fix`.
- `/observations` de boias, glider e sailbuoy com várias variáveis numa chamada (`variable` opcional, lista separada
  por vírgulas; sem o parâmetro, todas).
- Correção: paginação estável em `/observations` (ordem total; antes `limit`/`offset` podiam repetir ou pular linhas).

## 2.16.0 (06/08/2026)

- As variáveis de escopo `platform` (posição do GPS da boia, bateria, umidade interna e outras) aparecem nos
  catálogos; nova `GET /v2/moored/variables`.
- `/v2/sailbuoy/observations`: campo `sensor` em cada linha e filtro `sensor=`.
- Correções: posição nula congelada em linhas do `csv_wide`; coordenadas NaN no NetCDF de trajetória; posição do
  `csv_wide` do sailbuoy fixada no datalogger.

## 2.15.2 (27/07/2026)

- Interna: medição do tempo de resposta e da disponibilidade do servidor. Nada muda nas rotas nem nas respostas.

## 2.15.0 e 2.15.1 (22/07/2026)

- As boias do PNBOIA passam a ser servidas em resolução integral para qualquer usuário; as do REMObs seguem a
  permissão `buoys:integral:read` (sem ela, resolução sinótica).
- `X-Data-Resolution` legível por aplicações no navegador (CORS).

## 2.14.0 (20/07/2026)

- Resolução integral ou sinótica conforme a permissão do usuário, em todas as rotas de série do `/v2`, informada no
  cabeçalho `X-Data-Resolution`. Sem a permissão integral, a série vem sinótica, sem erro. `synoptic=true` também nos
  formatos `json`, `csv_wide` e `netcdf` de `/v2/moored/data`.

## 2.13.0 (14/07/2026)

- `/v2/buoys` deixa de listar estações sem nenhum período (na época, as antigas 4 e 12, fundidas na 46 e na 45; ver
  [MUDANCAS_NOS_DADOS.md](MUDANCAS_NOS_DADOS.md): a 4 voltou em 07/11/2026).

## 2.12.x (14/07/2026)

- `/v2/moored/metadata` aceita `register_id` e devolve a ficha daquele período (fundeio anterior); cada período de
  `operating_history` traz `register_id` e `name`.

## 2.11.x (14/07/2026)

- `parameters_by_sensor` em `/v2/moored/metadata` (parâmetros agrupados pelo sensor, do período atual); `.txt`
  agrupado por sensor.

## 2.10.0 (13/07/2026)

- `antenna_id` em `/v2/buoys`.

## 2.9.0 e 2.9.1 (09 e 11/07/2026)

- `/v2/drifter/registries`: instante e posição do lançamento (`deploy_datetime_utc`, `deploy_latitude`,
  `deploy_longitude`).
- Estabilidade: menos erros `500` em picos de acesso, e erros `500` legíveis por aplicações no navegador.

## 2.8.0 (08/07/2026)

- Rotas de derivadores: `/v2/drifter/registries` e `/v2/drifter/observations`.

## 2.6.0 a 2.7.0 (02 a 06/07/2026)

- `synoptic=true` em `/v2/moored/data` (horários sinóticos da OMM, a leitura mais próxima de cada horário em até 30
  min).
- `response_type=bufr` (mensagem BUFR para o GTS) nas boias com número WMO, sempre sinótico e só com dado aprovado no
  QC; `wmo_number` em `/v2/buoys`.

## 2.5.0 (26/06/2026)

- Nova `GET /v2/glider/surfacings`: os fixes de GPS do glider na superfície, com `is_emergence`.

## 2.4.0 (19/06/2026)

- `glider_serial` e `model` em `/v2/glider/registries`.

## 2.3.x (12 a 18/06/2026)

- `/v2/moored/data` transmitido aos poucos: histórico completo sem erro de memória.
- O limite de janela passa a manter a ponta mais recente (antes podia devolver uma janela antiga e vazia); novo
  parâmetro `max_days` (até cerca de 20 anos).

## 2.2.0 (12/06/2026)

- `csv_wide` com cabeçalho autodescritivo em linhas `#` (estação, sensores, legenda das colunas, flags).
- Colunas do `csv_wide` e variáveis do NetCDF nomeadas `<variável>__<sensor>`, para não sobrescrever um sensor com
  outro quando a boia tem dois (por exemplo, dois anemômetros).

## 2.1.0 (11/06/2026)

- ADCP resumido numa entrada só em `/v2/moored/metadata` (`n_cells` e profundidades das células).
- Histórico de versões em `GET /changelog`.

## 2.0.0 e 2.0.1 (08/06/2026)

- `/v2` passa a ser a superfície anunciada no Swagger. `/v1/reform` segue funcionando igual.
- Sailbuoy: `raw_value` e `adjusted_value` em `/v2/sailbuoy/observations`; o vento de `/v2/sailbuoy/data` passa a vir
  normalizado a 10 m (cerca de 36 % maior que o bruto; a direção não muda).

## Antes da 2.0.0 (03 a 06/2026)

Versões 1.x: a API antiga `/v1` (tabelas por tipo de boia, autenticação por `?token=`), o login pelo controle de
usuários (JWT, 1.1 a 1.4), as primeiras rotas `/v1/reform` (1.7.0, 03/05/2026), os formatos `csv_wide`, `netcdf` e
`html` (1.9 e 1.10), as fichas de metadados (1.12 e 1.13), os flutuadores Argo (1.14) e o alias `/v2` (1.15).
