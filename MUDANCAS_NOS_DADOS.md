# Mudanças nos dados

O que muda nos dados que a API devolve, mesmo sem versão nova da API: estações divididas ou renomeadas, períodos que
mudam de estação, correções em massa, requalificações. A mais nova primeiro. Datas e horas em UTC. "Ref. interna" é o
número da migração no banco, para rastreio pela equipe.

Mudanças da API (rotas, campos, formatos) ficam no [CHANGELOG.md](CHANGELOG.md). Use o `buoy_id` como chave, não o
nome da estação.

## 07/12/2026

- Nomes das estações. As estações da Petrobras passam a usar a sigla da bacia: 2 METOCEAN BS1 e 36 METOCEAN BS2
  (Bacia de Santos), 22 METOCEAN BC1 e 37 METOCEAN BC2 (Bacia de Campos). As estações 43, 45, 46 e 47 perdem o código
  do casco no fim do nome e ficam METOCEAN FOZ DO AMAZONAS, METOCEAN MINUANO, METOCEAN ITAJAI e METOCEAN PELOTAS; o
  casco de cada período continua no nome do período (`operating_history[].name`) e nos metadados. A 39 passa a
  SPOTTER AREIA BRANCA: ela sempre esteve no Terminal Salineiro de Areia Branca (RN), a cerca de 210 km de Natal. Os
  `buoy_id` não mudam. Ref. interna: sql/317.
- Estação nova 21, METOCEAN BC0. O fundeio da AX23 de 16/08 a 18/09/2023, que ficou a cerca de 155 km do ponto em que
  a estação 37 está desde 2025, sai da 37 e passa a ser a estação 21, com a deriva e o recolhimento que vieram em
  seguida, até 25/09/2023. A série da 37 passa a começar em 20/05/2025; os dados de agosto e setembro de 2023 estão agora no
  `buoy_id` 21, com os mesmos valores e flags. Ref. interna: sql/317.
- Controle de qualidade das boias fundeadas, com todo o histórico requalificado. O teste de pico passa a marcar só o
  ponto que sobe e volta, e não mais os vizinhos de um pico nem os degraus; os períodos de pico e médio das ondas
  deixam de passar por ele; e a temperatura da superfície do mar das estações 37, 43, 47, 51 e 54, que vem com passo
  de 0,1 °C, só fica suspeita depois de 24 h sem variar. Cerca de 47 mil valores passam de suspeito ou reprovado para
  bom, sobretudo corrente (estações 4, 5, 9, 10, 17 e 48), ondas, vento, pressão e temperatura da água. A
  requalificação também levou ao histórico regras que já valiam para o dado novo, e cerca de 23 mil valores passam a
  suspeito ou reprovado, quase todos o espalhamento direcional das ondas da 45 em 2002-2004, a altura máxima de onda
  da 11 e o período de pico acima de 20 s da 39. Só as flags mudam. Ref. interna: sql/315.
- Estações 10 (METOCEAN SANTOS) e 16 (METOCEAN RECIFE): a velocidade de corrente das amostras em que a direção vem como
  511, código de falta de dado do ADCP dessas boias, passa a reprovada: 14 valores em 15/10/2014 na 10 e 469 de
  26/09/2013 a 22/04/2014 na 16. Ref. interna: sql/313.
- Estação 41 (SPOTTER PECEM): 10 temperaturas dos sensores da linha de fundeio (1 e 10 m) de 10/06/2025, 20:08 a
  20:48, apareciam como do sensor de 0 m do casco; passam para os sensores certos. Ref. interna: sql/312.
- Estações antárticas: temperatura abaixo de zero deixa de sair suspeita só por estar abaixo de zero. Na estação 54
  (METOCEAN OPERANTAR - PINGUIM), a temperatura do ar entre -4 e 0 °C passa de flag 3 para flag 1 desde o fundeio de
  03/12/2026 (40 leituras). Nas estações 24, 25 e 26 (Spotters OPERANTAR), a temperatura da superfície do mar entre -2 e
  0 °C passa de flag 3 para flag 1 em 1.160 leituras de dez/2021 a fev/2024, quase todas da estação 26 em
  nov/2022 a fev/2023. Os valores não mudam. Ref. interna: sql/314.

## 30/11/2026

- As estações 31 (SPOTTER CABO FRIO - UFF), 39 (SPOTTER NATAL), 40 (SPOTTER SAO MIGUEL), 41 (SPOTTER PECEM), 49
  (SPOTTER PORTO DE MACEIO) e 50 (SPOTTER NATAL - UFRN) passam do REMObs para o PNBOIA desde 30/11/2026 18:47: o campo
  `project` de `/v2/buoys` e de `/public/moored/stations` muda de `REMOBS` para `PNBOIA`, e os dados dessas estações
  seguem a regra de acesso das estações do PNBOIA. Ref. interna: sql/296.
- As estações 2 (METOCEAN BACIA DE SANTOS), 24 (SPOTTER OPERANTAR - KELLER), 51 (TRIAXYS PARANAGUA) e 54 (METOCEAN
  OPERANTAR - PINGUIM) ganharam número WMO, registrado no OceanOPS: 3101726, 3801963, 3101725 e 7101624. Desde
  30/11/2026 15:59 o campo `wmo_number` de `/v2/buoys` traz esses números. Ref. interna: sql/295.
- A estação 54 (METOCEAN OPERANTAR - PINGUIM, boia OCAS) volta do PNBOIA para o REMObs desde 30/11/2026 12:49,
  desfazendo a mudança de 26/11: o campo `project` de `/v2/buoys` volta a `REMOBS`, e os dados da estação seguem a
  regra de acesso das estações do REMObs. Ref. interna: sql/293.
- Os barômetros, o termo-higrômetro Rotronic e o sensor de temperatura da superfície dos ondógrafos (Spotter e Triaxys)
  ganharam altura ou profundidade nos metadados, em todos os fundeios: barômetros Vaisala PTB110 e o RM Young 61402
  da estação 48 a 0,5 m, barômetro do Spotter a 0 m, Rotronic a 2 m, temperatura da superfície do Spotter e do Triaxys
  a 0 m. Os valores aparecem em `height_m` e `depth_m` no bloco `metadata` das séries e no cabeçalho do CSV; os dados
  e as flags não mudam. Ref. interna: sql/292.

## 26/11/2026

- A estação 54 (METOCEAN OPERANTAR - PINGUIM, boia OCAS) passa do REMObs para o PNBOIA desde 26/11/2026 12:05: o
  campo `project` de `/v2/buoys` muda de `REMOBS` para `PNBOIA`, e os dados da estação seguem a regra de acesso das
  estações do PNBOIA. A estação continua em `LANCAMENTO`. Ref. interna: sql/291.

## 19/11/2026

- **Glider unit_1094, missão 5 (`registry_id` 5):** lançado na Bacia de Campos em 19/11/2026 às 17:00, perto de
  -22,32 / -39,79. O registro aparecia desde 18/11 como inativo e sem dados; agora está ativo e recebe os dados a cada
  emersão do glider. Ref. interna: sql/274 e sql/278.
- **Sailbuoy SB2433, missão 3 (`registry_id` 20):** recolhido em 19/11/2026 às 23:00, depois de um vazamento no casco.
  O registro passou a inativo, com fim às 23:00, e as mensagens enviadas depois disso, já a bordo do navio, foram
  retiradas. Ref. interna: sql/281.

## 15/11/2026

- **Estação 49 (SPOTTER PORTO DE MACEIO):** a Spotter SPOT-32903C saiu do fundeio em 12/11/2026 e não foi recolhida.
  A estação passa de `DERIVA` a `MANUTENCAO` desde 12/11/2026 20:50. Os períodos ficam assim: fundeio de 05/11/2026
  12:30 a 12/11/2026 18:20 (primeira leitura fora do fundeio; antes terminava às 19:50, hora em que o alarme de deriva
  a detectou), deriva de 18:20 a 20:50 e manutenção desde 20:50, quando a boia chegou a terra. As medições de 18:20 a
  19:50 passaram do período de fundeio para o de deriva, onde ficam sem avaliação de qualidade (`aggregate_flag` 2),
  exceto as posições, que passam pelo teste de localização. As medições em terra (20:50 a 23:50 de 12/11/2026, última
  transmissão) foram removidas. Ref. interna: sql/269.

## 11/11/2026

- **Estação nova 54, METOCEAN OPERANTAR - PINGUIM** (boia meteoceanográfica OCAS), em `LANCAMENTO` (a bordo, a
  caminho da Antártica, Operação Antártica 2026-27) desde 11/11/2026 00:00. Fundeio previsto na entrada da Baía do Rei
  George (Ilha do Rei George), perto da Ilha Pinguim, na posição planejada -62,1555 / -57,9699, a cerca de 400 m de
  profundidade. Fica a cerca de 3 km da estação 26 (SPOTTER OPERANTAR - PINGUIM), mas é uma estação própria por ser
  de outra família de plataforma (como as estações 27 e 44, em Alcatrazes). Os dados do lançamento são de convés, sem
  controle de qualidade (`aggregate_flag` 2). Ref. interna: sql/266.
- **Estação 24, SPOTTER OPERANTAR - KELLER**, passa de `MANUTENCAO` a `LANCAMENTO` desde 11/11/2026 00:00, com a
  Spotter SPOT-32902C a bordo, a caminho da Antártica. Fundeio previsto a oeste da Península Keller (Baía do
  Almirantado), na posição planejada -62,0920 / -58,4242, a cerca de 90 m de profundidade e a 126 m do fundeio de 2024.
  Os dados do lançamento são de convés, sem controle de qualidade (`aggregate_flag` 2). Ref. interna: sql/266.

## 08/11/2026

- **Derivador BD07** encalhou em Jacksonville Beach (Flórida, EUA) em 05/11/2026 por volta das
  11:00; última mensagem às 15:00 do mesmo dia (linha de satélite desativada). Em `/v2/drifter/observations`, a TSM das
  5 mensagens de 05/11/2026 11:00 a 15:00 foi anulada (temperatura de praia ao sol); as posições ficam. Ref. interna:
  sql/250.
- **Regra para a posição das estações fundeadas.** A posição de uma estação (`latitude`/`longitude` em `/v2/buoys` e
  no período atual de `/v2/moored/metadata`) passa a ser a posição planejada no dia do fundeio e, com 3 dias de dados,
  o centro medido pelo GPS da boia. Depois disso não muda mais até o fim do fundeio. O centro medido do
  período em andamento aparece em `measured_positions` (`source` `gps_orbit`, centro da circunferência que a boia
  descreve em volta do peso).
- **Posição das estações fundeadas passou ao centro medido** (aplicação única da regra acima, 08/11/2026 17:06). Muda
  a `latitude`/`longitude` da estação em `/v2/buoys` e no período atual. Nas estações 38 e 45 muda também o raio do
  alarme de deriva (`watch_circle_distance` em `/v2/buoys`): 38 de 2.000 para 200 m e 45 de 2.000 para 500 m; nas
  demais o raio não muda. As medições não mudam.

  | Estação | Deslocamento | Raio do alarme de deriva (`watch_circle_distance`) |
  |---|---|---|
  | 2 (Bacia de Santos) | 954 m | 4.000 m |
  | 38 (Ponta do Ubu) | 147 m | 200 m (era 2.000 m) |
  | 43 (Foz do Amazonas) | 133 m | 2.000 m |
  | 44 (Alcatrazes) | 22 m | 400 m |
  | 45 (Minuano) | 865 m | 500 m (era 2.000 m) |
  | 47 (Pelotas) | 216 m | 3.000 m |
  | 48 (Cabo Frio) | 267 m | 1.000 m |
  | 51 (Paranaguá) | 80 m | 400 m |

  O teste de localização do controle de qualidade de cada uma passou a usar o mesmo raio do alarme. Ref. interna:
  sql/252 e 253.
- **Estação 49 (Porto de Maceió)** passou ao centro medido do fundeio de 05/11/2026 (08/11/2026 18:14): 47 m a
  noroeste da posição planejada. O raio do alarme (`watch_circle_distance`) segue em 200 m, sem mudança. Ref. interna:
  sql/254.
- **Posição medida dos fundeios = posição do peso** (08/11/2026 18:38). Em `measured_positions`, a posição de cada
  trecho de fundeio com GPS passa a ser o centro da circunferência que a boia descreve em volta do peso (`source`
  `gps_orbit`, 101 trechos), no lugar da mediana das posições, que cai do lado para onde a corrente empurra a boia.
  Onde o ajuste da circunferência não é confiável (órbita irregular ou poucas posições), fica a mediana (`source`
  `gps`, 35 trechos). **Quem filtra `source == "gps"` precisa aceitar também `gps_orbit`:** as duas são posições
  medidas (até esta data todo trecho medido vinha como `gps`). Com `gps_orbit`, `r50_m`/`r95_m` (e `uncertainty_m`,
  igual ao `r95_m`) dão o tamanho da órbita em volta do peso, não o erro do centro. As medições não mudam. Ref.
  interna: sql/255.
- **Teste de localização só com a boia fundeada ou à deriva** (08/11/2026 19:57). As posições (`sensor_latitude`,
  `sensor_longitude`) dos períodos de lançamento, recolhimento, transporte, testes, manutenção e falha de telemetria
  passam a `aggregate_flag` 2 (não avaliado), como as demais variáveis desses períodos; antes eram comparadas com o
  ponto da estação e saíam com flag 4. 18.584 posições
  do histórico mudaram. Ref. interna: sql/257.
- **Estações 17 (Fortaleza) e 3 (Antártica)**, ambas encerradas, passaram ao centro medido do último fundeio
  (08/11/2026 19:57): a 17 de -3,2145 / -38,3987 para -3,2132 / -38,4329 (3,8 km a oeste, onde as duas boias de fato
  ficaram); a 3 de -62,2095 / -58,2801 para -62,0691 / -57,7809. Muda a `latitude`/`longitude` em `/v2/buoys` e no
  período atual. Na estação 3, o 1º fundeio (dezembro de 2020, junto à Ilha do Pinguim) e um fundeio de 12 h da
  estação 32 (Trindade, 10/12/2022) tinham o ponto de referência errado; com o ponto corrigido, as posições desses
  fundeios passaram de flag 4 a flag 1. Ref. interna: sql/258.
- **Estação 3 (SPOTTER ANTARTICA - 1):** o `local` passou de "Baía do Almirantado, Ilha do Rei George, Antártica" a
  "Baía do Rei George, Ilha do Rei George, Antártica" (08/11/2026 20:28). Pelo GPS, o 1º fundeio foi na Baía do Rei
  George, junto à Ilha do Pinguim, e o 2º a leste dela; nenhum na Baía do Almirantado, onde ficam as estações 24 e 33.
  Ref. interna: sql/260.
- **Derivadores encalhados: TSM da praia anulada em 16 derivadores** (08/11/2026 19:57), como já era no BD07 e no
  BD19: BX01, BX03, BX06, BX07, BX08, BX09, BX10, BX11, BX12, BX14, BX15, BX19, BX20, BD02, BD17 e BD18. Em
  `/v2/drifter/observations`, a TSM fica nula a partir do início do encalhe (o derivador parado a menos de 2 km da
  última posição por 24 h ou mais, a até 5 km da costa); as posições ficam. 1.384 valores, com até 35,7 °C (sol na
  areia). Ref. interna: sql/259.

## 07/11/2026

- **Itajaí dividida em duas estações.** O `buoy_id` 46 juntava dois sítios a cerca de 120 km um do outro. Os fundeios
  de 23/04/2009 a 03/02/2017, ao largo de Laguna (SC), voltaram ao `buoy_id` 4, com o nome METOCEAN LAGUNA (ITAJAI I)
  (1.372.470 observações). O `buoy_id` 46 (METOCEAN ITAJAI) fica com o ponto de Itajaí, de 04/02/2017 em diante. Efeito
  na API: a série da 46 passa a começar em 04/02/2017, e a 4 volta a aparecer em `/v2/buoys`. Desfaz em parte a fusão
  de 14/07/2026 (API 2.13.0). Ref. interna: sql/246, aplicada às 01:39.

- **Estação 39 (SPOTTER NATAL, Areia Branca):** modo `GAP` passa a `MANUTENCAO` desde 12/04/2026 (a boia saiu do
  ponto e foi para terra; não era falha de telemetria). Ref. interna: sql/247.
- **Estação 24 (SPOTTER OPERANTAR - KELLER):** modo `TESTES` passa a `MANUTENCAO`, sem boia. Ref. interna: sql/248.
- **Estações 46, 52 e 20 sem os dados de boias em terra.** Boias que transmitem em terra ou na base, à espera de
  fundeio, deixam de ficar na estação: a AX25 em Rio Grande (desde 31/10/2026, era da 46), a Triaxys em Aratu (desde
  14/09/2026, era da 52) e a Spotter SPOT-30400R em Aratu (desde 24/09/2026, era da 20) passaram para bancadas de
  testes (estações não públicas). As estações 46, 52 e 20 ficam em `MANUTENCAO`. Ref. interna: sql/249.

## 05/11/2026

- **Estação 49 (SPOTTER PORTO DE MACEIO):** nova Spotter (SPOT-32903C) fundeada às 12:30, no lugar da SPOT-32901C. As
  medições do período de espera em terra (26/10 a 05/11/2026) foram removidas; as posições ficam. Ref. interna:
  sql/243.
- **Estação 29 (SPOTTER IMBITUBA):** fica sem Spotter (a SPOT-32903C foi para Maceió). Ref. interna: sql/245.

## 03/11/2026

- **Sailbuoy SB2433, missão 3** (Comissão LHFC/PSFMAN 2026): registro novo em `/v2/sailbuoy/registries`. Ref. interna:
  sql/242.
- **Estação 46:** campo `local` corrigido para "Itajaí, SC". Ref. interna: sql/241.

## 30/10/2026

- **Estação 47 (Bacia de Pelotas):** a BM03 foi fundeada às 15:40, depois do trânsito desde 20/10/2026. O relógio do
  datalogger estava 6 h atrasado: as horas dessa boia foram corrigidas (+6 h) antes da carga. As medições do trânsito
  (ondas, vento, correntes medidos no navio) foram removidas; o rastro do GPS fica. Ref. interna: sql/236 a 239.

## 27/10/2026

- **Estação 43 (Foz do Amazonas):** a posição de referência do fundeio atual passou ao centro da órbita da boia, e o
  raio do círculo de fundeio (`watch_circle_distance`) a 2.000 m; a posição medida dos dois fundeios da estação passou
  a ser o centro da órbita (`source` `gps_orbit`). Ref. interna: sql/234 e 235.
- **Sailbuoy SB2433, missão 3 da 157ª Comissão Logística:** missão cancelada, registro removido de
  `/v2/sailbuoy/registries` (nunca teve dado). Ref. interna: sql/231.

## 25/10/2026

- **Estação 2 (Bacia de Santos):** a AX23 foi fundeada às 12:20, depois do trânsito desde 19/10/2026 16:30. As
  medições do trânsito foram removidas; o rastro do GPS e a bateria ficam. Ref. interna: sql/227 e 228.

## 24/10/2026

- **Observações na borda dos períodos:** 2.917 observações que estavam até 12 h antes do início ou depois do fim do
  próprio período passaram para o período certo, e 16.917 foram removidas (horas de recolhimento, de lançamento ou sem
  período). Afeta várias estações; o dado bruto continua guardado. Ref. interna: sql/226.
- **Estações 19, 23, 29 e 32:** modo em `/v2/buoys` acertado com o período em aberto. Ref. interna: sql/225.

## 23/10/2026

- **Estação 38 (Ponta do Ubu):** Spotter fundeada às 14:00. As medições do trânsito foram removidas; o rastro do GPS
  fica. Ref. interna: sql/224.

## 21/10/2026

- **ADCP das boias BMO-BR (estações 2, 22, 36, 37, 43 e 47):** a profundidade de cada célula passa a incluir a
  profundidade do transdutor (0,8 m): todas as células ficaram 0,8 m mais fundas (a primeira, de 2,75 m para 3,55 m).
  Em seis fundeios da estação 2, que estavam sem a distância de blanking registrada, as células desceram mais 0,5 m
  (blanking de 1,0 m). Cerca de 1,42 milhão de linhas. Ref. interna: sql/215.
- **ADCP das estações 22 (abril de 2022) e 37 (setembro de 2023):** 11.180 linhas que estavam na instalação de outra
  célula passaram para a célula certa (a profundidade já estava certa); 774 duplicadas removidas. Ref. interna:
  sql/221.
- **Posição medida dos fundeios:** calculada para todos os fundeios com GPS e publicada em `measured_positions` de
  `/v2/moored/metadata`. Ref. interna: sql/214.
- **Estação 10 (Santos), 08 a 18/08/2018:** 4.939 observações passaram para o fundeio certo (a boia nova daquele mês).
  **Estação 11 (Cabo Frio), 14/10/2009:** 204 observações do convés, antes do fundeio, removidas. Ref. interna:
  sql/213.
- **Estações 5 (Rio Grande, 2009 a 2019), 6 (Niterói-2, 2018-2019) e 16 (Recife, 2014 a 2016):** 88.274 posições de
  GPS que faltavam foram recuperadas da cópia original. Ref. interna: sql/210.

## 20/10/2026

Revisão geral dos dados. O dado bruto continua guardado, e toda linha alterada ou removida tem cópia.

- **Hora:** as observações das estações 2 (10/12/2020 a 01/12/2021) e 22 (02/02 a 29/04/2022) estavam 3 h adiantadas
  em relação à hora real (hora de Brasília gravada como UTC); foram deslocadas +3 h (585.967 observações). O mesmo na
  estação 9 (Niterói), de 28/08 a 22/11/2017. Ref. interna: sql/205 e 207.
- **Posições que não eram medidas:** nas boias AXYS históricas (estações 4 a 17 e as antigas 4 e 12), saíram as
  posições que só repetiam a coordenada nominal da estação, sem GPS por trás (101.389 pares de latitude e longitude),
  e posições inválidas da Recife (GPS parado e valores que não eram latitude). Ref. interna: sql/204.
- **ADCP:** saíram as células vazias do ADCP das BMO-BR (velocidade 46,34 m/s com direção 225°) e, na estação 48, as
  células abaixo de 145 m (eco do fundo, não corrente). Ref. interna: sql/202.
- **Direção do vento:** saíram as direções do vento referidas ao casco da boia (sem a bússola) nas estações 2, 37 e
  43; ficam as direções corrigidas. Na estação 43 (fundeio atual), a série de direção do vento passa a ser a da rajada
  corrigida pela bússola. Na estação 45 (Minuano), a série principal de vento passa a ser a do anemômetro RM Young. Na
  estação 46, o vento do período de deriva de 2026 foi corrigido (estava cerca de 41 % baixo). Ref. interna: sql/202.
- **Limites dos períodos:** dados de navio, porto, terra ou barco que estavam dentro de períodos de fundeio ou deriva
  foram removidos (93.538 observações), e trechos de deriva dentro de períodos de fundeio passaram para períodos de
  deriva (44.269). Exemplo: na estação 2, o fundeio termina em 11/05/2026 06:00 e o que vem depois é deriva. Na
  estação 20 (Abrolhos), 5.965 observações de 03 a 12/12/2025, feitas a bordo de um barco de pesca, foram removidas.
  Ref. interna: sql/203 e 206.
- **Posição registrada de dois fundeios** trocada pelo centro do GPS: estação 11 (Cabo Frio, junho e julho de 2009) e
  estação 27 (Alcatrazes, abril e maio de 2024). Ref. interna: sql/207.
- **Derivadores** (`/v2/drifter/observations`): saíram 3.180 posições de antes do lançamento (porto de Belém e
  convés); TSM inválida anulada (BD20 inteiro, BD10 desde 24/06/2026 21:00, BD19 desde o encalhe em 18/10/2026 15:00 e
  as leituras de 35,95 °C, saturação do sensor). As posições ficam. Ref. interna: sql/201 e 208.
