# Tutorial de Uso da API REMObs (com autenticação JWT)

**Versão do documento:** 1.38  ·  **Data:** 2026-12-19  ·  **Contato:** equipe REMObs (pelas issues do repositório público de documentação da API)

> Cópia pública deste tutorial, publicada no repositório de documentação da API (endereço público do servidor de dados, sem as seções de uso interno da equipe). Escrita para a API **2.31.0**; onde uma versão anterior se comporta de outro jeito, o texto diz.

> Os blocos "Resposta resumida" ao longo deste documento são exemplos **abreviados**, mostram os campos principais, não todos. A documentação interativa e completa de cada rota (com botão para testar cada chamada) fica em `/docs` no próprio servidor.

Este tutorial mostra como consumir a API REMObs (dados do PNBOIA/REMObs) usando autenticação JWT. Ele documenta a **API REMObs reform 2.x** (superfície `/v2`).

O foco deste documento é cobrir as rotas de:

- `common`: catálogos compartilhados (variáveis, boias)
- `moored`: boias fundeadas
- `glider`: gliders subaquáticos
- `sailbuoy`: sailbuoys de superfície
- `argo`: flutuadores ARGO
- `drifter` - derivadores de superfície (SVP, com e sem âncora de arrasto)
- `drifting_spotter` - Spotters à deriva da parceria com a SOFAR (ondas, vento, TSM e trajetória; só `dados-integrais`)
- `public` - estações fundeadas do PNBOIA para mapas públicos (a única rota sem token)

## Início rápido (3 passos)

A API tem **dois servidores diferentes**: um para o login (obter o token) e outro para os dados, diferente da API antiga, em que tudo ficava numa única URL com `?token=`.

```bash
# 1) Login no servidor de autenticação -> recebe um access_token (validade ~1h)
curl -X POST "https://api-controle-usuarios.remobs.com.br/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "<usuario>", "password": "<senha>"}'
# resposta: {"access_token": "<jwt>", "token_type": "bearer"}

# 2) Copie o access_token devolvido acima.

# 3) Primeira chamada ao servidor de dados, enviando o token no cabeçalho:
curl -X GET "https://api-boias.remobs.com.br/v2/buoys" \
  -H "Authorization: Bearer <access_token>"
```

- **Servidor de autenticação (login):** `https://api-controle-usuarios.remobs.com.br`
- **Servidor de dados (API REMObs):** `https://api-boias.remobs.com.br`

> **Credenciais:** o usuário e a senha são fornecidos pela **equipe do REMObs** (são os mesmos do dashboard). Se ainda não tiver acesso, solicite ao time do REMObs.

## Convenções dos exemplos

Para encurtar os comandos `curl` deste tutorial, assumimos duas variáveis de shell:

```bash
BASE="https://api-boias.remobs.com.br"   # servidor de dados
TOKEN="<seu_token_jwt>"                                               # access_token do login
```

Daqui em diante os exemplos usam `$BASE` e `$TOKEN`. Lembre-se de que o **login é em outro servidor** (`https://api-controle-usuarios.remobs.com.br`), que `$BASE` **não** cobre.

## Glossário rápido

| Termo | Significado |
|---|---|
| `short_name` | Identificador da variável que você passa em `?variable=` (ex.: `wind_speed`). |
| `cf_standard_name` | Nome padrão CF (convenção internacional) da grandeza física. |
| `legacy_names` | Nomes das colunas usadas na API antiga (ex.: `wspd1`), a ponte para a migração. **É uma string separada por vírgulas.** |
| `aggregate_flag` | Flag de qualidade QARTOD da observação (1 = bom … 9 = ausente), ver a seção **Qualificação dos dados com QARTOD** para a legenda completa. |
| `qc_tests` | Inteiro que empacota o resultado de cada teste QARTOD individual em nibbles de 4 bits (ver "Avançado" na seção QARTOD). |
| `data_source` | Rótulo da origem da observação. Glider: `sbd_realtime`, `derived`. Sailbuoy: `iridium_email`, `derived`. |
| `wmo` | Identificador WMO de um flutuador ARGO. |
| `sensor_installation_id` | Identifica qual instalação física de sensor produziu o valor. |
| `registry_id` | Identificador de uma implantação (deployment) de glider/sailbuoy. |
| `device_id` | Identificador de um derivador (o número do dispositivo no OceanTrack). |

## Índice de endpoints

**Use sempre o prefixo `/v2`**, é o que este tutorial cobre e o que você deve usar para construir sua integração; as rotas são detalhadas na seção **Rotas**. O `/v1` genuinamente **legado** (tabelas largas como `bmobr_general`, autenticação `?token=`) está **em processo de descontinuação e não deve ser usado em novas integrações**. Atenção: o prefixo **`/v1/reform/*` NÃO é legado**, ele é um **alias vivo e idêntico** ao `/v2/*` (a mesma implementação montada duas vezes; o `/v1/reform` é mantido para os consumidores existentes e aparece no Swagger com as mesmas tags do `/v2`). Se seu código aponta para `/v1/reform/...`, ele não está sendo descontinuado; ainda assim, novas integrações devem usar `/v2`.

| Grupo | Rota | Retorna |
|---|---|---|
| variáveis | `GET /v2/variables` | Catálogo de variáveis (CF, unidades, `legacy_names`). |
| moored | `GET /v2/buoys` | Catálogo de boias fundeadas (ponto de entrada das rotas `/moored/*`). |
| moored | `GET /v2/moored/variables` | Catálogo de variáveis da boia fundeada (`moored` + `shared` + `platform`). |
| moored | `GET /v2/moored/data` | Todas as variáveis de uma boia numa janela (recomendado p/ ETL). |
| moored | `GET /v2/moored/timeseries` | Série temporal de uma variável. |
| moored | `GET /v2/moored/observations` | Observações brutas (uma, várias ou **todas** as variáveis), paginadas. |
| moored | `GET /v2/moored/latest` | Último valor de uma variável por boia. |
| moored | `GET /v2/moored/adcp` | Perfil ADCP (matriz profundidade × tempo). |
| moored | `GET /v2/moored/metadata` | Ficha técnica da boia. |
| glider | `GET /v2/glider/registries` | Implantações (deployments) do glider. |
| glider | `GET /v2/glider/variables` | Catálogo de variáveis do glider. |
| glider | `GET /v2/glider/data` | Todas as variáveis de um deployment. |
| glider | `GET /v2/glider/observations` | Observações brutas (uma, várias ou **todas** as variáveis), paginadas. |
| glider | `GET /v2/glider/surfacings` | Fixes de GPS reais a cada emersão (o análogo do `/sailbuoy/track`). |
| glider | `GET /v2/glider/surface-reports` | Relatório de cada ligação do glider, lido do diálogo de superfície do SFMC 1 a 2 min depois da ligação: GPS, motivo da emersão, abortos, erros e verificações (`status` ok, aviso ou alerta). |
| glider | `GET /v2/glider/metadata` | Ficha técnica do deployment. |
| sailbuoy | `GET /v2/sailbuoy/registries` | Implantações do sailbuoy. |
| sailbuoy | `GET /v2/sailbuoy/variables` | Catálogo de variáveis do sailbuoy. |
| sailbuoy | `GET /v2/sailbuoy/data` | Todas as variáveis de um deployment. |
| sailbuoy | `GET /v2/sailbuoy/observations` | Observações brutas (uma, várias ou **todas** as variáveis), paginadas. |
| sailbuoy | `GET /v2/sailbuoy/track` | Trajetória GPS **da embarcação** (uma linha por fix). |
| sailbuoy | `GET /v2/sailbuoy/metadata` | Ficha técnica do deployment. |
| argo | `GET /v2/argo/floats` | Frota de flutuadores ARGO. |
| argo | `GET /v2/argo/floats/{wmo}/trajectory` | Trajetória de deriva do flutuador. |
| argo | `GET /v2/argo/floats/{wmo}/profiles` | Lista de perfis (ciclos). |
| argo | `GET /v2/argo/floats/{wmo}/profiles/{cycle}` | Perfil CTD resolvido em profundidade. |
| drifter | `GET /v2/drifter/registries` | Frota de derivadores (dispositivo, IMEI/WMO, tipo, última posição e status). |
| drifter | `GET /v2/drifter/observations` | Trajetória de um derivador (posição + TSM por fix), paginada. |
| drifting_spotter | `GET /v2/drifting_spotter/registries` | Spotters à deriva da parceria com a SOFAR (ID SOFAR, lançamento, última posição, status). **Só `dados-integrais`.** |
| drifting_spotter | `GET /v2/drifting_spotter/observations` | Registros de um Spotter à deriva (ondas, vento, TSM, posição), paginados. **Só `dados-integrais`.** |
| drifting_spotter | `GET /v2/drifting_spotter/track` | Trajetória de um Spotter à deriva, uma posição por passo (a vida inteira por padrão). **Só `dados-integrais`.** |
| public | `GET /public/moored/stations` | Estações fundeadas do PNBOIA para mapas públicos (posição e estado). **Sem token.** |

## Visão Geral

A API é exposta no servidor de dados (`$BASE`) com o prefixo público `/v2`; o **login fica em outro servidor** (`https://api-controle-usuarios.remobs.com.br`, ver "Autenticação com JWT").

O servidor de dados responde em `https://api-boias.remobs.com.br` (HTTPS). Qualquer mudança de endereço será registrada no repositório de documentação da API. Recomendamos manter a URL base configurável (variável de ambiente ou arquivo de configuração) para que uma troca não exija mudança de código.

> **Hoje, não use `dados.pnboia.org`.** Esse endereço ainda aponta para o servidor antigo, que roda uma versão anterior da API e lê outro banco de dados. O Swagger dele se parece com o deste servidor, mas as respostas não são as mesmas, e as rotas de dados `/v2` de lá (como `/v2/moored/data`) respondem `500`. Até o aviso de migração, use sempre `$BASE`.

> **Segurança:** os tokens têm vida curta (~1h). Não grave o token no código nem em arquivos de configuração (ver "Validade").

Documentação OpenAPI:

```
https://api-boias.remobs.com.br/docs
```

No Swagger, você pode:

- colar um Bearer JWT manualmente no botão `Authorize`
- testar cada rota com "Try it out"
- baixar a especificação bruta em `/openapi.json` para gerar clientes (openapi-generator, swagger-codegen)

### Migração incremental (os endpoints antigos continuam ativos)

Para aqueles que já consumiam a API original (autenticação `?token=` e tabelas largas como `bmobr_general`, `axys_general`, com colunas `wspd1`, `swvht1`, etc): esses endpoints antigos continuam respondendo normalmente neste mesmo servidor, e a desativação deles será registrada no repositório de documentação da API.

## Autenticação com JWT

Para acessar os endpoints protegidos, o cliente deve enviar o cabeçalho:

```
Authorization: Bearer <seu_token_jwt>
```

O parâmetro de query legado `?token=` **não** é aceito nas rotas `/v2/*`.

### Como obter o token

O JWT utilizado por esta API deve ser obtido no endpoint de autenticação:

```
https://api-controle-usuarios.remobs.com.br/auth/login
```

> **Dois pontos importantes:**
> - Essa rota só aceita **`POST`**, não dá para testá-la digitando a URL no navegador. Um `GET` (o que o navegador faz na barra de endereços) responde `405 Method Not Allowed`, o que é **normal/esperado**. Use `curl` (exemplo abaixo) ou o seu código.
> - É **o mesmo login do dashboard**: ao entrar em `https://www.dashboard.remobs.com.br/` com usuário e senha, o dashboard chama exatamente esse endpoint por baixo dos panos e guarda o token. Há um único serviço de autenticação para o dashboard e para a API.

O `POST` de login deve enviar as credenciais como JSON:

```json
{"username": "<usuario>", "password": "<senha>"}
```

Exemplo com `curl`:

```bash
curl -X 'POST' \
  'https://api-controle-usuarios.remobs.com.br/auth/login' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{"username": "<usuario>", "password": "<senha>"}'
```

Resposta:

```json
{"access_token": "<jwt>", "token_type": "bearer"}
```

Quando o sistema solicitar, utilize o mesmo usuário e senha do dashboard do REMObs. (Se ainda não tiver acesso, solicite ao time do REMObs.)

### Como obter o token pelo Swagger

No `Swagger UI` em `https://api-boias.remobs.com.br/docs`:

1. clique em `Authorize`
2. cole o JWT no campo `Value` do bloco `HTTPBearer` (sem o prefixo `Bearer `: o Swagger adiciona automaticamente). O usuário e a senha **não** entram aqui: obtenha antes o token pelo `POST /auth/login` (ver "Como obter o token")
3. confirme em `Authorize` e feche o modal
4. todas as próximas chamadas "Try it out" incluirão o cabeçalho automaticamente

### Validade

JWTs têm vida curta (~1 hora). Uma resposta `401 Unauthorized` indica token inválido ou expirado; obtenha um novo via `/auth/login` e tente novamente.

> **Automação:** diferente do `?token=` antigo (estático, que podia ser fixado no código), o JWT **não deve ser fixado** no código ou em arquivo de configuração. Um coletor automatizado deve fazer `POST /auth/login` no início de cada execução (ou sempre que receber `401`), guardar o `access_token` em memória, enviá-lo no cabeçalho e renová-lo dentro da janela de ~1h. O coletor de glider que já entregamos faz exatamente isso.

### Autorização por plataforma e por recurso

Ter um token válido (passar pela autenticação) **não** é o mesmo que ter acesso a tudo. A autorização é granular:

- **Permissão por plataforma.** Cada família exige uma permissão específica no token: `/v2/moored` e `/v2/buoys` → `buoys:read`; `/v2/glider` → `glider:read`; `/v2/sailbuoy` → `sailbuoy:read`; `/v2/argo` → `argos:read` (desde a 2.20.1); `/v2/drifter` → `derivadores:read` (desde a 2.21.0); `/v2/drifting_spotter` → perfil `dados-integrais` (desde a 2.40.0). Já **`/v2/variables` exige apenas um token válido** (catálogo compartilhado), e **`/public/*` não exige token**. No ARGO e nos derivadores não há escopo por flutuador ou por derivador. A equipe REMObs define as permissões do seu usuário ao criar a conta; uma rota que o token não pode ler → **403**.
- **Escopo por recurso (ID).** Um token pode ser limitado a um subconjunto de boias/missões. Pedir um `buoy_id`/`registry_id` fora do conjunto permitido → **403**. Por isso o passo 2 do "Fluxo recomendado" diz "descobrir os `buoy_id` que o token pode acessar": a lista pode ser menor que a frota total.

> **Boias com `open_data = FALSE` (acesso restrito).** Algumas boias (ex.: o protótipo SIODOC da Marinha) não são públicas. Para um token **não-admin**: em `/v2/moored/timeseries|observations|adcp|data|metadata`, uma boia restrita retorna **403** (e uma boia inexistente, **404**, são situações distintas); já `/v2/buoys` e `/v2/moored/latest` simplesmente **filtram** essas boias da lista (elas "somem" em vez de dar erro). Admins veem tudo. Exceção (desde a 2.30.0): as bancadas de testes do pátio do CHM (`buoy_id` 100 em diante) também aparecem, nas mesmas rotas, para quem tem a permissão `buoys:benches:read` (concedida junto com o acesso aos dados integrais); as demais boias restritas continuam só para a equipe.

## Qualificação dos dados com QARTOD

A qualificação segue o **QARTOD** (*Quality Assurance/Control of Real-Time Oceanographic Data*, um padrão internacional do IOOS/NOAA), que indica a condição de qualidade de cada medição.

> **Para a maioria dos usos, basta o campo `aggregate_flag`** (1 = bom). Atenção: **sem o parâmetro `max_flag`, a resposta inclui todos os níveis** (inclusive suspeito = 3 e ruim = 4), ou seja, os dados **não** vêm pré-filtrados por qualidade. Para receber apenas o que passou, filtre com `max_flag` (ver abaixo).

Toda observação **das plataformas moored, glider e sailbuoy** carrega dois campos: `aggregate_flag` (um único inteiro resumindo a qualidade) e `qc_tests` (um inteiro que codifica o resultado de cada teste individual, detalhado na seção Avançado abaixo). O **ARGO é a exceção**: chega já qualificado pelo programa internacional e usa a escala QC do Argo (0-9) por campo (`position_qc`, `date_qc`, `pressure_qc`, `temperature_qc`, `salinity_qc`), `max_flag` e o `qc_tests`/`aggregate_flag` do QARTOD **não se aplicam** às rotas `/v2/argo/*`.

As flags devem ser interpretadas da seguinte forma:

| Flag | Nome curto | Definição |
|------|------------|-----------|
| `1` | Aprovado / Bom | Os dados passaram pelos testes críticos de controle de qualidade em tempo real e são considerados adequados para uso como dados preliminares. |
| `2` | Não avaliado, indisponível ou desconhecido | Os dados não foram submetidos a testes de controle de qualidade ou não há informação disponível sobre sua qualidade. |
| `3` | Questionável / Suspeito | Os dados são considerados suspeitos ou de alto interesse para provedores e usuários. Essa flag é aplicada para chamar a atenção de operadores e analistas para uma avaliação adicional. |
| `4` | Reprovado / Ruim | Os dados falharam em um ou mais testes críticos de controle de qualidade em tempo real. Se forem disponibilizados, deve ficar evidente que não possuem qualidade aceitável para uso regular. |
| `9` | Dado ausente | Utilizada como marcador quando o dado está ausente. |

A escala é monotônica: `max_flag=N` retorna observações com `aggregate_flag ≤ N` (ex.: `max_flag=1` só PASS; `max_flag=3` inclui PASS, não-avaliado e suspeito). Aceito por `/moored/timeseries`, `/moored/adcp`, `/glider/observations` e `/sailbuoy/observations`. **`/moored/observations` não aceita `max_flag`**, filtre pelo campo `aggregate_flag` de cada linha, ou use `/moored/timeseries` se precisar do filtro no servidor.

#### Avançado (opcional): detalhe por teste (`qc_tests`)

O campo `qc_tests` empacota o resultado de cada teste individual em nibbles (4 bits) lidos do menos para o mais significativo:

```python
gross_range    =  qc_tests        & 0xF
spike          = (qc_tests >> 4)  & 0xF
flat_line      = (qc_tests >> 8)  & 0xF
rate_of_change = (qc_tests >> 12) & 0xF
missing        = (qc_tests >> 16) & 0xF
```

Cada nibble segue a mesma escala do `aggregate_flag`. Nibbles de testes que não rodaram para aquela variável são `0` (não confundir com NOT_EVALUATED).

> Os cinco testes acima são os do QARTOD de série única e ocupam os bits 0-19. O campo é um inteiro de 64 bits e **novos testes são acrescentados em nibbles mais altos** conforme entram em produção (testes multivariados e de vizinhança já aparecem em algumas boias, com valores como `0x20200011143`). Um decodificador que leia apenas os 5 nibbles documentados continua correto para esses testes, mas ignora silenciosamente os demais, se for depender disso, itere sobre todos os nibbles em vez de fixar cinco.

## Como usar nas requisições

Exemplo com `curl`:

```bash
curl -X GET "$BASE/v2/buoys" -H "Authorization: Bearer $TOKEN"
```

Exemplo com JavaScript:

```javascript
const response = await fetch(
  "https://api-boias.remobs.com.br/v2/moored/latest?variable=sea_surface_temperature",
  {
    headers: {
      Authorization: "Bearer <seu_token_jwt>",
    },
  }
);

const data = await response.json();
console.log(data);
```

Exemplo com Python (script completo: login, lista de boias, download em CSV e leitura com pandas):

```python
import requests
import pandas as pd

AUTH = "https://api-controle-usuarios.remobs.com.br/auth/login"
BASE = "https://api-boias.remobs.com.br"

# 1) Login: troca usuário/senha por um token (vale ~1 h; se der 401, faça login de novo)
login = requests.post(AUTH, json={"username": "SEU_USUARIO", "password": "SUA_SENHA"}, timeout=30)
login.raise_for_status()
headers = {"Authorization": f"Bearer {login.json()['access_token']}"}

# 2) Boias que o seu usuário pode acessar (o identificador é o campo "id")
boias = requests.get(f"{BASE}/v2/buoys", headers=headers, timeout=60)
boias.raise_for_status()
for b in boias.json():
    print(b["id"], b["name"], b["status"])

# 3) Dados de uma boia numa janela, em CSV largo
r = requests.get(
    f"{BASE}/v2/moored/data",
    params={"buoy_id": 43, "start_date": "2026-08-01", "end_date": "2026-08-10",
            "response_type": "csv_wide"},
    headers=headers,
    timeout=300,
)
r.raise_for_status()
print("Resolução:", r.headers.get("X-Data-Resolution"))  # integral ou synoptic
print("Períodos:", r.headers.get("X-Data-Periods"))  # public ou all
with open("boia43.csv", "wb") as f:  # binário: preserva as quebras de linha originais
    f.write(r.content)

# 4) Leitura: o arquivo começa com um bloco de metadados comentado com '#'
df = pd.read_csv("boia43.csv", comment="#", parse_dates=["date_time"])
print(df.head())
```

> Grave o CSV em modo **binário** (`"wb"` + `r.content`), não em modo texto com `r.text`: as linhas de dados terminam em `\r\n` e, no Windows, o modo texto as converte em `\r\r\n`, o que faz o Excel mostrar uma linha em branco entre cada registro.

## Rotas

### Variáveis

O catálogo de variáveis é compartilhado por todas as plataformas.

#### Listar variáveis

**Rota:** `GET /v2/variables`

**O que faz:** retorna o catálogo de variáveis físicas (nomes CF, unidades, escopo).

**Parâmetros de query:**

- `scope`: filtra por escopo: `moored`, `glider`, `sailbuoy`, `shared` ou `platform`. Omita para todas.

> **Atenção: `scope` é um filtro exato.** `?scope=moored` devolve **apenas** as variáveis com
> `scope='moored'`; não inclui as `shared` nem as `platform`. Para "tudo o que é utilizável nesta
> plataforma", use os catálogos por plataforma: `/v2/moored/variables`, `/v2/glider/variables`
> ou `/v2/sailbuoy/variables`, cada um já devolve o próprio escopo **+ `shared` + `platform`**.
>
> O escopo **`platform`** reúne a telemetria de housekeeping comum a todas as plataformas,
> incluindo **`sensor_latitude` / `sensor_longitude`**, o fix de GPS da própria plataforma a cada
> transmissão (ver *[Posição por instante](#posição-por-instante-sensor_latitude--sensor_longitude)*),
> além de `battery_voltage`, `panel_voltage`, `supply_voltage`, `battery_power`,
> `datalogger_temperature`, `platform_internal_humidity`, `gps_speed`, `gps_heading`, `gps_height`,
> `gps_fix_status`, `watch_circle_status`, `water_intrusion_voltage`, `instrument_node_current`,
> `iridium_terminal_cnr`, `message_id`. São 17 variáveis, servidas normalmente por `/data`,
> `/timeseries`, `/observations` e `/latest`.

**Exemplo:**

```bash
curl -X GET "$BASE/v2/variables?scope=moored" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
[
  {
    "id": 23,
    "short_name": "wind_speed",
    "cf_standard_name": "wind_speed",
    "units": "m/s",
    "long_name": "Wind speed at sensor height",
    "scope": "shared",
    "legacy_names": "wspd1, wspd2, wspd_gill, wspd_young, wspd_metpak, ft_windspeed"
  }
]
```

**Quando usar:**

- para descobrir os `short_name` aceitos pelos endpoints `/timeseries`, `/observations`, `/latest`
- para mapear colunas legadas (`legacy_names`) para o novo `short_name`
- para conferir `units` e `cf_standard_name` antes de plotar

### Mapeamento de colunas antigas → `short_name`

Para quem vem da API antiga, esta tabela mapeia as colunas das tabelas largas (`bmobr_general`, `axys_general`, etc.) para os novos `short_name`. A lista **completa** de nomes antigos de cada variável está sempre no campo `legacy_names` de `GET /v2/variables` (uma string separada por vírgulas, divida por `,`, não itere caractere a caractere).

| `short_name` (novo) | Colunas antigas (exemplos de `legacy_names`) | Unid. |
|---|---|---|
| `wind_speed` | `wspd1, wspd2, wspd_gill, wspd_young, wspd_metpak` | `m/s` |
| `wind_from_direction` | `wdir1, wdir2, wdir_gill, wdir_young` | `°` |
| `wind_speed_of_gust` | `gust1, gust2, gust_gill, gust_young` | `m/s` |
| `air_temperature` | `atmp, atmp1, atmp_metpak, temp_rotronic` | `°C` |
| `air_pressure` | `pres, pres1, pres_vaisala, pres_metpak` | `hPa` |
| `relative_humidity` | `rh, rh1, rh_metpak, rh_rotronic` | `%` |
| `dew_point_temperature` | `dewpt, dewpt_rotronic` | `°C` |
| `sea_surface_temperature` | `sst, sst_buoy_nortek, sst_adcp_nortek` | `°C` |
| `sig_wave_height` | `swvht1, swvht2, swvht_g3, hs` | `m` |
| `spectral_sig_wave_height` | `hm0, hm0_g3` | `m` |
| `peak_wave_period` | `tp1, tp2, tp1_g3` | `s` |
| `peak_wave_direction` | `tp_dir, tp_dir_g3, pkdir1` | `°` |
| `sea_water_speed` | `cspd1 … cspd25` (perfil ADCP) | `m/s` |
| `direction_of_sea_water_velocity` | `cdir1 … cdir25` (perfil ADCP) | `°` |
| `solar_radiation` | `srad, srad1, srad_licor` | `W/m²` |

> As correntes do ADCP (antigas colunas `cspd1…cspd25` / `cdir1…cdir25`) deixam de ser colunas indexadas e passam a ser observações com `depth_m` por célula, ver `GET /v2/moored/adcp`.

### Moored (boias fundeadas)

As rotas a seguir cobrem o catálogo de boias e os dados das boias fundeadas.

#### Variáveis disponíveis (moored)

**Rota:** `GET /v2/moored/variables`, é o mesmo catálogo de `GET /v2/variables` (ver "Variáveis"),
já pré-filtrado para `scope IN ('moored', 'shared', 'platform')`, com `legacy_names`. Dispensa o
parâmetro `scope`.

Prefira esta rota a `GET /v2/variables?scope=moored`: aquele é um filtro **exato** sobre a coluna
`scope` e devolve apenas as variáveis `moored`, deixando de fora as `shared` (vento, temperatura do
ar, onda…) e as `platform` (posição GPS, baterias…).

#### Posição por instante (`sensor_latitude` / `sensor_longitude`)

O bloco `station` das respostas de `/moored/*` (e `latitude`/`longitude` em `/v2/buoys`) traz a **posição de
referência da estação**, definida por uma regra: no fundeio é o **ponto planejado**; quando a boia completa **3 dias
de dados** no local, passa, uma única vez, ao **centro medido da órbita** (o peso do fundeio, o mesmo ponto que
`measured_positions` informa com `source: "gps_orbit"`, ver a rota de metadados); daí em diante fica **fixa até o fim
do fundeio**. Ela **não** varia com a janela consultada: serve para identificar e posicionar a estação no mapa.

A **posição a cada instante** (o fix de GPS da própria boia em cada transmissão, com as
microvariações do *watch circle*) está disponível como duas variáveis normais do catálogo:

| `short_name` | `legacy_names` (colunas da API antiga) | Unid. |
|---|---|---|
| `sensor_latitude` | `latitude1, latitude, latitude_gps, m_lat, dl_lat, ap_lat` | ° |
| `sensor_longitude` | `longitude1, longitude, longitude_gps, m_lon, dl_long, ap_long` | ° |

```bash
# série temporal da posição
curl -X GET "$BASE/v2/moored/timeseries?buoy_id=43&variable=sensor_latitude&start_date=2026-08-05&end_date=2026-08-06" -H "Authorization: Bearer $TOKEN"

# última posição conhecida de toda a frota ativa
curl -X GET "$BASE/v2/moored/latest?variable=sensor_latitude" -H "Authorization: Bearer $TOKEN"
```

```json
[
  {"date_time": "2026-08-05 00:00:00", "value": -22.2404, "variable_units": "°", "aggregate_flag": 1},
  {"date_time": "2026-08-05 01:00:00", "value": -22.2418, "variable_units": "°", "aggregate_flag": 1},
  {"date_time": "2026-08-05 02:00:00", "value": -22.2428, "variable_units": "°", "aggregate_flag": 1}
]
```

Também aparecem em `/v2/moored/data` (como qualquer outra variável, com a série do datalogger que
produziu o fix) e em `/v2/moored/observations`.

> A diferença entre a posição registrada da estação e o GPS instantâneo é a **excursão real de
> fundeio**, e deve ficar dentro do `watch_circle_distance` publicado em `/v2/buoys` (raio da
> geocerca, em metros). Ex.: boia 37, estação registrada em −22,2407 / −39,5835; média do GPS nos
> últimos 30 dias em −22,2448 / −39,5837; `watch_circle_distance` = 2000 m.

#### Listar boias

**Rota:** `GET /v2/buoys`

**O que faz:** retorna o registro de boias fundeadas (id, nome, tipo, posição, status, programa).

**Parâmetros de query:**

- `status`: `true` retorna apenas boias ativas; omita para todas
- `buoy_type`: filtra por tipo: `BMOBR`, `AXYS`, `AXYS_260`, `TRIAXYS`, `SPOTTER`, `CRIOSFERA`

**Exemplo:**

```bash
curl -X GET "$BASE/v2/buoys?status=true" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
[
  {
    "id": 43,
    "name": "METOCEAN FOZ DO AMAZONAS",
    "buoy_type": "BMOBR",
    "latitude": 4.0416,
    "longitude": -47.7224,
    "water_depth": 2258.0,
    "status": true,
    "mode": "FUNDEADA",
    "local": "Campo Morfo, AP",
    "metarea_section": "H",
    "watch_circle_distance": 2000,
    "last_date_time": "2026-11-08 17:00:00",
    "wmo_number": "3101720",
    "project": "REMOBS"
  }
]
```

**Quando usar:**

- para descobrir os identificadores das boias antes de consultar dados
- para construir a camada de marcadores do dashboard
- para saber quais boias já têm número WMO registrado (prontas para `response_type=bufr` / GTS)

> O catálogo `/buoys` nomeia o identificador como **`id`**; é esse mesmo valor que você passa como o parâmetro **`buoy_id`** nas rotas `/moored/*`.
>
> `wmo_number` é o identificador WMO da boia (descritor BUFR `0 01 087`), presente **apenas** quando registrado; boias sem esse número não geram BUFR (`422`). Combine com `?status=true` para ver, a qualquer momento, quais boias ativas estão prontas para o GTS.
>
> `project` é o programa da estação, `PNBOIA` ou `REMOBS` (desde a 2.31.0). As séries das estações `PNBOIA` são integrais para qualquer chamador; as `REMOBS` só com a permissão `buoys:integral:read` (ver "Resolução dos dados: integral × sinótica"). O campo fica ausente quando a estação não tem programa registrado.
>
> `watch_circle_distance` é o raio do *watch circle* (geocerca, o alarme de deriva) da boia, em metros, em volta da posição de referência da estação; o dashboard o usa para desenhar o círculo de fundeio.
>
> Na visão pública (`X-Data-Periods: public`), `last_date_time` é o horário do último dado **de um período público**: para uma estação que está agora em outro modo (ex.: `MANUTENCAO`), é o fim do seu último período `FUNDEADA`/`DERIVA`, ou vazio se nunca teve um. Ver "Períodos públicos e internos".

#### Janela de dados (todas as variáveis)

**Rota:** `GET /v2/moored/data`

**O que faz:** retorna todas as variáveis de uma boia em uma janela, indexadas por `short_name` (formato CF `timeSeries`). Mescla automaticamente registros consecutivos do mesmo sensor físico em séries contínuas.

**Parâmetros de query:**

- `buoy_id` (obrigatório): ID da boia
- `start_date`: data inicial em UTC (formas aceitas em "Observações importantes"; default: `agora − 10 dias`, contado a partir de agora mesmo quando `end_date` está no passado: envie as duas datas)
- `end_date`: data final em ISO 8601 (default: `agora`)
- `variables`: lista de `short_name` separados por vírgula (filtra subconjunto; default: todas)
- `register_id` (opcional): restringe a uma implantação específica; por padrão a resposta cobre **todas** as implantações da janela e mescla deployments consecutivos do mesmo sensor físico numa série contínua. Na visão pública, um `register_id` de um período fora dela retorna `404`, igual a um inexistente (ver "Períodos públicos e internos")
- `response_type`: `json` (default), `csv_wide`, `netcdf`, `html` ou **`bufr`** (mensagem WMO BUFR FM-94 para inserção no GTS/WIS, ver nota abaixo)
- `synoptic` (opcional): se `true`, subamostra a série para os **horários sinóticos principais** WMO (00/06/12/18 UTC, um registro a cada 6 horas; até a 2.31.0 eram 3 horas): seleciona a observação mais próxima de cada horário (±30 min), carimbada no horário nominal
- `max_days` (opcional): define o **limite (cap) de janela**, de `1` a **7305 dias** (~20 anos); default `365`. É um teto da amplitude da janela, pode tanto ampliá-lo (ex.: `max_days=4000` para baixar todo o histórico) quanto reduzi-lo, **não** apenas ampliar.

> **`response_type=bufr` (GTS/WIS2).** Gera uma mensagem **WMO BUFR FM-94, template `3 15 008`** (boia fundeada) com um único instante da boia: o mais recente que tem dado aprovado (flag 1/PASS) ou suspeito (flag 3/SUSPECT) no QARTOD; os valores reprovados (flag 4/FAIL) ou não avaliados (flag 2) vão como ausentes, porque o template não tem campo para o flag (desde a 2.37.1 os suspeitos também vão; antes, só os aprovados). A posição é a de referência do fundeio, por isso a mensagem só usa os períodos FUNDEADA (desde a 2.37.2; uma boia à deriva não gera BUFR), e o nome da estação, limitado a 20 caracteres, perde o código do casco e o tipo de plataforma quando não cabe (`METOCEAN MINUANO - AX39` vai como `METOCEAN MINUANO`). Nas estações do **PNBOIA** a mensagem é **horária** (a leitura mais próxima de cada hora, ±30 min, carimbada na hora cheia); nas demais, **sinótica** (00/06/12/18 UTC), como sempre. O cabeçalho `X-Data-Resolution` diz `hourly` ou `synoptic`. Desde a 2.37.0, cada grupo de grandezas vem de **um só sensor de referência**: o Gill (Maximet, Metpak, WS60) para vento, pressão, temperatura e umidade, nunca o RM Young quando há um Gill, e o Triaxys G3 antes do SBG para ondas. A mensagem traz a altura dos sensores acima da água, a profundidade da TSM, a média de 10 minutos do vento (a rajada é a maior média de 3 s nesses 10 minutos), a altura máxima, o espalhamento e a duração do registro de ondas, e o tipo de boia (`0 02 149`); o vento do Spotter, estimado a partir do espectro de ondas, vai sem altura nem período. Os blocos que a boia não mede saem ausentes. A boia é identificada pelo descritor `0 01 087` (o número WMO, também exposto em `/v2/buoys`); uma boia sem número WMO retorna `422`. Exemplo: `GET /v2/moored/data?buoy_id=45&response_type=bufr`.

> A janela padrão é de **10 dias** (sem datas) e o limite padrão por requisição é de **365 dias** (ajustável por `max_days`). Quando a janela excede o limite, ela é recortada **mantendo a extremidade mais recente** (`start_date` passa a ser `end_date − limite`), ou seja, retorna os dados **mais recentes**, e não um intervalo vazio. Para baixar o histórico completo de uma só vez, use **`max_days`** (até 7305 dias); a resposta é transmitida em *streaming* nos formatos `csv_wide` e `json` (o `netcdf` e o `html` **não** são: montam o arquivo inteiro em memória antes de responder, evite janelas muito longas nesses dois formatos), então mesmo as boias mais pesadas (~1,5 milhão de observações) são baixadas sem estourar a memória do servidor.

> **Flags de QC no NetCDF (v2.28.0).** Nas três plataformas (`/moored/data`, `/glider/data` e `/sailbuoy/data`), cada variável de dado do `netcdf` vem acompanhada de uma variável auxiliar `<variável>_qc` (inteiro de 8 bits, mesmas dimensões), apontada pelo atributo `ancillary_variables`. Ela traz a mesma flag agregada do QARTOD que o `csv_wide` põe na coluna `flag_<coluna>`, com os atributos CF `flag_values = 1, 2, 3, 4, 9` e `flag_meanings = pass not_evaluated suspect fail missing`. Instante sem observação vem com `9`; observação ainda sem QC vem com `2`. Antes desta versão o NetCDF levava só os valores. Navegadores agora também conseguem ler o cabeçalho `Content-Disposition` (o nome do arquivo) em pedidos de outra origem, como os do painel.

> **Variável canônica e `value`.** No modo default, `/data` (e `/timeseries`) **remapeia** a variável-fonte para a variável-conceito (ex.: `corrected_wind_speed` → `wind_speed`); `/timeseries` reporta `canonical: true/false` por linha. Por causa disso, `/data` aplica **shadow-exclusion**: quando o mapeamento canônico já cobre um conceito por uma instalação, a variável-fonte de outra install para o mesmo conceito é descartada, ela "some" de `/data`, mas continua acessível em `/observations`. Passar `sensor_installation_id` faz bypass do remapeamento. (Glider e sailbuoy **não** têm camada canônica.) O campo **`value` é sempre `COALESCE(adjusted_value, value)`**: `/moored/data` e `/sailbuoy/data` expõem **apenas `value`** (já coalescido); para obter o `raw_value`/`adjusted_value` separados, use `/observations` (sempre traz os três) ou `/timeseries` com `include_adjusted=true`.

**Exemplo:**

```bash
curl -X GET "$BASE/v2/moored/data?buoy_id=43&start_date=2026-08-01&end_date=2026-08-10" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida (json):**

```json
{
  "station": {
    "buoy_id": 43,
    "name": "METOCEAN FOZ DO AMAZONAS",
    "latitude": 4.0416,
    "longitude": -47.7224
  },
  "period": {
    "start": "2026-08-01T00:00:00",
    "end": "2026-08-10T00:00:00"
  },
  "variables": {
    "air_temperature": [
      {
        "metadata": {
          "sensor": "Weather Station Gill Maximet Gmx551",
          "sensor_installation_id": 2222,
          "height_m": 3.2,
          "cf_standard_name": "air_temperature",
          "long_name": "Air Temperature",
          "units": "°C",
          "register_ids": [505]
        },
        "values": [
          {
            "date_time": "2026-08-01 00:00:00",
            "value": 27.9,
            "sensor_installation_id": 2222,
            "aggregate_flag": 1,
            "qc_tests": 1099511697681
          }
        ]
      }
    ]
  }
}
```

> O `metadata` da série pode trazer também `depth_m` e `serial_number` (quando aplicáveis); cada item de `values` pode trazer `depth_m`, `latitude`, `longitude` e `data_source` além dos campos acima.

**Quando usar:**

- para baixar tudo o que uma boia mediu em uma janela com um único request
- para gerar arquivos `.nc` (CF-compliant) ou planilhas `.csv` largas
- como insumo de dashboard que renderiza várias séries lado a lado

#### Série temporal de uma variável

**Rota:** `GET /v2/moored/timeseries`

**O que faz:** retorna uma série temporal de uma única variável para uma boia, em formato de lista plana (uma linha por observação).

**Parâmetros de query:**

- `buoy_id` (obrigatório): ID da boia
- `variable` (obrigatório): `short_name` da variável
- `start_date`: UTC, formas aceitas em "Observações importantes" (default: `agora − 10 dias`, contado a partir de agora mesmo quando `end_date` está no passado)
- `end_date`: ISO 8601 (default: `agora`)
- `depth`: filtra para uma profundidade específica (m), útil para bins de ADCP
- `limit`: número máximo de linhas (`1`-`10000`; sem default, retorna toda a janela). Um valor **acima de 10000 é rejeitado com `422`** (não é clampado silenciosamente).
- `order`: `asc` (default) ou `desc`
- `include_adjusted`: `true` para receber `raw_value` e `adjusted_value` junto com `value`
- `max_flag`: descarta linhas com `aggregate_flag` acima do valor
- `sensor_installation_id`: restringe a uma instalação específica
- `by_sensor` (desde a 2.36.0): `true` devolve uma série por sensor, com todos os fundeios da estação na janela, no lugar da série da estação (um sensor de referência por fundeio). Cada linha traz `sensor_id`, `sensor_name` e `sensor_index` (1 para a primeira unidade daquele modelo no fundeio, 2 para uma segunda, pela profundidade e depois pela altura); separe as séries por `sensor_id` e `sensor_index`. Cada instalação lê a variável que o mapeamento canônico indica para essa grandeza (a corrigida pelo próprio sensor, como `mean_corrected_wind_speed` no Gill Maximet), ou a variável pedida quando não há mapeamento. É ignorado quando `sensor_installation_id` é informado.
- `synoptic`: `true` subamostra nos horários sinóticos (ver "Resolução dos dados: integral × sinótica"); com `by_sensor=true`, um registro por horário sinótico para cada sensor
- `max_days` (opcional): limite de janela `1`-`7305` dias (default `365`), ver `/moored/data`
- `response_type`: `json` (default), `csv` ou `html`

**Exemplo:**

```bash
curl -X GET "$BASE/v2/moored/timeseries?buoy_id=43&variable=sea_surface_temperature&start_date=2026-08-01&end_date=2026-08-10" -H "Authorization: Bearer $TOKEN"
```

Toda a série de direção de onda da estação 37, sinótica, um sensor por série:

```bash
curl -X GET "$BASE/v2/moored/timeseries?buoy_id=37&variable=wave_from_direction&start_date=2023-01-01&end_date=2026-11-23&max_days=1500&by_sensor=true&synoptic=true" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
[
  {
    "date_time": "2026-05-01T00:00:00",
    "value": 22.41,
    "variable_short_name": "sea_surface_temperature",
    "variable_units": "°C",
    "canonical": true,
    "aggregate_flag": 1,
    "qc_tests": 4369
  }
]
```

#### Observações brutas (paginado)

**Rota:** `GET /v2/moored/observations`

**O que faz:** retorna observações brutas de **uma, várias ou todas** as variáveis, com proveniência completa por linha (`sensor_installation_id`, `raw_value`, `adjusted_value`, `value`, `depth`, `variable_id`).

**Parâmetros de query:**

- `buoy_id` (obrigatório)
- `variable` (**opcional**): um `short_name`, ou vários separados por vírgula. **Omita para receber todas as variáveis.** Nomes desconhecidos devolvem `404` listando **todos** os inválidos de uma vez
- `start_date`: default `agora − 10 dias`
- `end_date`: default `agora`
- `sensor_installation_id`, `depth`: filtros opcionais
- `limit`: default `1000`, máximo `10000`
- `offset`: default `0`
- `order`: `asc` (default) ou `desc`
- `max_days` (opcional): limite de janela `1`-`7305` dias (default `365`), ver `/moored/data`
- `response_type`: `json` (default), `csv` ou `html`

**Exemplo:**

```bash
curl -X GET "$BASE/v2/moored/observations?buoy_id=43&variable=wind_speed&limit=100" -H "Authorization: Bearer $TOKEN"

# várias variáveis numa chamada
curl -X GET "$BASE/v2/moored/observations?buoy_id=43&variable=wind_speed,air_temperature,sig_wave_height" -H "Authorization: Bearer $TOKEN"

# TODAS as variáveis da boia na janela (omitindo o parâmetro)
curl -X GET "$BASE/v2/moored/observations?buoy_id=43&start_date=2026-08-01&end_date=2026-08-02" -H "Authorization: Bearer $TOKEN"
```

> A ordenação é **total e determinística** (`date_time`, depois variável, instalação de sensor e profundidade), para que `limit`/`offset` percorram as páginas sem repetir nem pular linhas, relevante em boias com ADCP, onde dezenas de células compartilham o mesmo instante.

**Resposta resumida:**

```json
[
  {
    "date_time": "2026-05-20T00:00:00",
    "raw_value": 8.4,
    "adjusted_value": 8.5,
    "value": 8.5,
    "depth": null,
    "sensor_installation_id": 14,
    "variable_id": 23,
    "variable_short_name": "wind_speed",
    "variable_units": "m/s",
    "aggregate_flag": 1,
    "qc_tests": 7
  }
]
```

**Quando usar:**

- quando precisar do `raw_value` (antes da correção de altura ou de true-north)
- para reproduzir um pipeline ETL próprio
- para auditar uma linha específica via `sensor_installation_id`

#### Último valor por boia

**Rota:** `GET /v2/moored/latest`

**O que faz:** retorna o último valor de uma variável para cada boia ativa. Útil para mapas e dashboards de tempo real.

**Parâmetros de query:**

- `variable` (obrigatório): `short_name`
- `max_age_hours`: idade máxima da observação mais recente (default `48`, intervalo `1`-`720`)

**Exemplo:**

```bash
curl -X GET "$BASE/v2/moored/latest?variable=sea_surface_temperature" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
[
  {
    "buoy_id": 43,
    "buoy_name": "METOCEAN FOZ DO AMAZONAS",
    "buoy_type": "BMOBR",
    "latitude": 4.0416,
    "longitude": -47.7224,
    "date_time": "2026-05-31 22:00:00",
    "value": 22.4,
    "variable_units": "°C",
    "depth": null,
    "aggregate_flag": 1,
    "qc_tests": 7
  }
]
```

> O campo `depth` aparece preenchido quando a variável tem profundidade associada (ex.: bins de ADCP); para variáveis de superfície vem `null`.

**Quando usar:**

- para alimentar marcadores de mapa coloridos pelo valor mais recente
- como heartbeat das boias ativas

> Este endpoint é por **frota**: recebe `variable` (+ `max_age_hours`) e retorna a última observação de **todas** as boias permitidas, não recebe `buoy_id`. Para o último valor de **uma** boia específica, use `/moored/timeseries?buoy_id=...&variable=...&order=desc&limit=1`.

#### Perfil ADCP (matriz profundidade × tempo)

**Rota:** `GET /v2/moored/adcp`

**O que faz:** retorna observações de ADCP pivotadas em uma matriz `(profundidade × tempo)`, pronta para `Heatmap` ou diagrama Hovmöller.

**Parâmetros de query:**

- `buoy_id` (obrigatório)
- `variable`: `short_name` da variável ADCP (default: `sea_water_speed`)
- `start_date`: default `agora − 10 dias`
- `end_date`: default `agora`
- `max_flag`: filtro opcional
- `max_days` (opcional): limite de janela `1`-`7305` dias (default `365`), ver `/moored/data`

**Exemplo:** (o exemplo usa `buoy_id=43`, uma boia que carrega ADCP; nem toda boia tem o sensor, então confirme em `/moored/metadata` antes)

```bash
curl -X GET "$BASE/v2/moored/adcp?buoy_id=43&variable=sea_water_speed" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
{
  "times":  ["2026-05-20T00:00:00", "2026-05-20T01:00:00"],
  "depths": [4.5, 8.0, 11.5],
  "z":      [[0.31, 0.29], [0.28, 0.27], [0.25, 0.24]]
}
```

`z[i][j]` é o valor em `depths[i]`, `times[j]`. Células sem observação aparecem como `null`. A matriz é sempre retangular.

#### Metadados ricos da boia

**Rota:** `GET /v2/moored/metadata`

**O que faz:** retorna metadados completos de uma boia em um único documento: identidade da estação, casco (número do casco/fabricante/modelo/diâmetro/peso), parâmetros efetivamente medidos (lista plana e agrupados por sensor), histórico de operação por período com configuração de sensores em cada período e a legenda dos flags QARTOD.

Esta rota **não** é restrita aos períodos públicos: o `operating_history` lista sempre **todos** os períodos da estação (inclusive `LANCAMENTO`, `MANUTENCAO`, `GAP` etc.), como seu histórico de operação. Só as rotas de dados aplicam a visão pública (ver "Períodos públicos e internos").

**Parâmetros de query:**

- `buoy_id` (obrigatório)
- `register_id` (opcional): id de um período de fundeio (exposto em `operating_history[].register_id`). Quando informado, o documento descreve **aquele período**: `station` (modo, posição, profundidade, datas do período), `hull` (o casco daquele período, cascos rodam entre estações), o `name` (nome do registro do período, ex. "METOCEAN FOZ DO AMAZONAS - BM01") e os parâmetros (plano e por sensor) ficam restritos ao período. Sem `register_id`, a resposta é o snapshot atual + união histórica (comportamento original).
- `response_type`: `json` (default, estruturado) ou `txt` (download `.txt`)

`hull.hull_number` (desde a 2.39.0) é o número do casco ("AX26", "BM03", "SPOT-30404R"). Desde 07/12/2026 o nome da estação não termina mais no código do casco (a 37 é METOCEAN BC2); o casco de cada período continua no nome do período (`operating_history[].name`).

**Exemplo:**

```bash
curl -X GET "$BASE/v2/moored/metadata?buoy_id=43" -H "Authorization: Bearer $TOKEN"
# ficha de um período específico (fundeio anterior):
curl -X GET "$BASE/v2/moored/metadata?buoy_id=43&register_id=424" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
{
  "station": {
    "buoy_id": 43,
    "name": "METOCEAN FOZ DO AMAZONAS",
    "situacao": "FUNDEADA",
    "status": true,
    "last_date_time": "2026-11-08 17:00:00",
    "latitude": 4.0416,
    "longitude": -47.7224,
    "local": "Campo Morfo, AP",
    "mooring_depth_m": 2258.0,
    "generated_at": "2026-11-08 18:58:37 UTC"
  },
  "hull": {
    "hull_number": "AX26",
    "manufacturer": "AXYS",
    "model": "AXYS-3M",
    "diameter_m": 3.4,
    "weight_kg": 1500.0
  },
  "parameters": [
    {"short_name": "air_temperature", "long_name": "Air Temperature", "units": "°C", "cf_standard_name": "air_temperature"},
    {"short_name": "wind_speed", "long_name": "Wind Speed", "units": "m/s", "cf_standard_name": "wind_speed"}
  ],
  "parameters_by_sensor": [
    {"sensor": "Weather Station Gill Maximet Gmx551",
     "parameters": [{"short_name": "air_temperature", "long_name": "Air Temperature", "units": "°C", "cf_standard_name": "air_temperature"}, "…"]},
    {"sensor": "Anemometer Rm Young Hd",
     "parameters": [{"short_name": "wind_speed", "long_name": "Wind Speed", "units": "m/s", "cf_standard_name": "wind_speed"}, "…"]}
  ],
  "operating_history": [
    "…",
    {
      "period": 5,
      "register_id": 505,
      "name": "METOCEAN FOZ DO AMAZONAS - AX26",
      "mode": "FUNDEADA",
      "start_date": "2026-07-14",
      "start_datetime": "2026-07-14 12:30:00",
      "end_datetime": null,
      "current": true,
      "depth_m": 2258.0,
      "antenna_id": "01088905SKYA5EA",
      "latitude": 4.0416,
      "longitude": -47.7224,
      "measured_positions": [
        {"start_date": "2026-07-14 12:30:00", "latitude": 4.04159, "longitude": -47.72239,
         "r50_m": 1166.0, "r95_m": 1311.0, "n_fixes": 2118, "source": "gps_orbit", "uncertainty_m": 1311.0}
      ],
      "sensor_config": [
        {"sensor": "Weather Station Gill Maximet Gmx551", "height_m": 3.82},
        {"sensor": "Adcp Nortek Signature 500", "cell_size_m": 3.5, "n_cells": 18, "cell_depth_min_m": 2.25, "cell_depth_max_m": 61.75, "cell_depths_m": [2.25, 5.75, 9.25, "…", 58.25, 61.75]}
      ]
    }
  ],
  "qc_flags": [
    {"flag": 1, "label": "Bom (pass)", "description": "..."},
    "…"
  ],
  "observacoes": "Atentar ao início/fim de cada série temporal, que podem conter dados de trajeto do navio durante o lançamento/recolhimento da boia."
}
```

> **Posição de cada período (v2.27.0; `gps_orbit` desde 08/11/2026).** Cada item de `operating_history` traz
> `latitude`/`longitude` (a posição registrada do período: planejada ou, depois da regra de "Posição por instante",
> o centro medido) e `measured_positions`, a posição **medida** do fundeio, por trecho estável (um fundeio que saltou
> tem mais de um trecho). O campo `source` diz como cada ponto foi obtido:
>
> | `source` | Significado |
> |---|---|
> | `gps_orbit` | **Medida.** O peso do fundeio: o centro da circunferência que a boia descreve em volta dele, por ajuste robusto de círculo às posições GPS do trecho. É o caso normal (101 dos 136 trechos com GPS em 08/11/2026). |
> | `gps` | **Medida.** Mediana robusta das posições GPS do trecho, usada quando o ajuste da circunferência não é confiável (órbita irregular ou poucas posições). A mediana cai do lado para onde a corrente empurra a boia. |
> | `planned_verified` | Não medida (trecho sem GPS): posição planejada, conferida. |
> | `planned_launch_fix` | Não medida: posição anotada no lançamento. |
> | `planned_unverified` | Não medida: posição planejada, não conferida. |
>
> **Trate `gps_orbit` e `gps` igualmente como posições medidas** (até 08/11/2026 todo trecho medido era `gps`;
> código que filtra `source == "gps"` precisa aceitar também `gps_orbit`) e leia qualquer valor que você não conheça
> como não medido. Com fonte GPS, `n_fixes` é quantas posições entraram e `r50_m`/`r95_m` são os raios, em volta do
> ponto, que contêm 50% e 95% delas; com `gps_orbit` as posições ficam sobre a circunferência, então esses raios dão o
> tamanho da órbita (o quanto a boia se afasta do peso, cerca de 1,2 km na estação 43), não o erro do centro.
> `uncertainty_m` repete o `r95_m` nas fontes GPS e, em `planned_launch_fix`/`planned_verified`, é o erro estimado,
> quando conhecido. A lista fica vazia nos períodos que não são `FUNDEADA` e num fundeio recente, até o próximo
> cálculo. Serve para comparar os fundeios de uma estação, por exemplo para avaliar se podem ser tratados como um
> único ponto. A renderização `.txt` não muda.

> **Início e fim com hora (v2.34.0).** Cada item de `operating_history` traz também `start_datetime` e
> `end_datetime` (UTC, `AAAA-MM-DD HH:MM:SS`): `start_date` e `end_date` têm só o dia, e um lançamento às 21:00 ou um
> fundeio às 12:30 não começam à meia-noite. `end_datetime` é `null` no período em curso.

> **Antena de cada período (v2.33.0).** Cada item de `operating_history` traz `antenna_id`, a antena de satélite que
> transmitiu naquele período. A antena acompanha o casco, então um fundeio anterior pode ter outra antena; o
> `antenna_id` de `GET /v2/buoys` é sempre o da configuração atual. Fica `null` nos períodos em que a antena não foi
> registrada (a maioria dos períodos antigos).

> **Parâmetros agrupados por sensor (v2.11.x).** `parameters_by_sensor` lista,
> para cada sensor, as variáveis que ele produz na **configuração atual** (o
> registro com `current_configuration=true`) - sensores homônimos de fundeios/
> cascos anteriores nunca se misturam no agrupamento. Uma variável medida por
> mais de um sensor (ex.: `air_pressure` do Maximet e do barômetro Vaisala
> independente) aparece em **cada** um deles; a lista plana `parameters`
> continua sendo a união histórica da estação, sem duplicatas. Na renderização
> `.txt` a seção Parâmetros usa esse agrupamento, e a configuração de sensores
> por período é impressa apenas para períodos `FUNDEADA`.

> **Sensores de perfil (ADCP).** No banco, cada célula do ADCP é uma instalação
> separada (mesmo sensor e `cell_size_m`, profundidade distinta). O endpoint
> **agrupa as células em uma única entrada** por sensor: `n_cells` passa a ser o
> número de células e a geometria é resumida por `cell_depth_min_m` /
> `cell_depth_max_m` (faixa) mais a lista completa e ordenada em `cell_depths_m`.
> Para um ADCP resumido, `depth_m` fica ausente (use a faixa). Sensores pontuais
> (anemômetro, barômetro etc.) permanecem como uma entrada cada, com `height_m`
> ou `depth_m`.

> **Mesmo sensor em várias posições (desde a 2.38.0).** Quando um período tem o
> mesmo sensor (modelo e número de série) instalado em mais de uma altura ou
> profundidade, como os três sensores de temperatura da linha de fundeio de uma
> Spotter, ele vira **uma entrada só**, com as posições em `depths_m` /
> `heights_m` (e `depth_m` / `height_m` ausentes). Essas listas trazem só as
> posições que **mandaram dado no período**; as que estavam instaladas mas não
> mandaram nada vão em `depths_without_data_m` / `heights_without_data_m`.
> `has_data` diz se o sensor mandou ao menos um dado aproveitável (flag 1 a 3) no
> período; num sensor de posição única, `has_data: false` marca o sensor mudo.
> Uma posição que nunca mandou dado em nenhum período da estação não aparece.
> Num período sem dado nenhum, a lista sai como cadastrada, sem essas marcas.
> Exemplo (estação 41, Spotter Pecém, período de 06/04 a 10/06/2025):
> `{"sensor": "SOFAR Temperature Sensor", "depths_m": [1.0, 10.0], "depths_without_data_m": [20.0], "has_data": true}`.

**Quando usar:**

- para gerar a ficha técnica da boia (relatório, popup do dashboard, download offline)
- para auditar a configuração de sensores ao longo dos deployments

### Glider

As rotas a seguir cobrem os dados dos gliders.

#### Listar registros (deployments)

**Rota:** `GET /v2/glider/registries`

**O que faz:** lista os registros (deployments) do glider, um por `(glider_id, deployment)`.

**Parâmetros de query:**

- `glider_id`: filtra por identificador do glider
- `active_only`: `true` para retornar apenas `is_active = TRUE`

Cada registro traz, além dos campos do deployment, a **identidade física da unidade** vinda de `glider.equipment`: `glider_serial` (ex.: `unit_1094`) e `model` (ex.: `TELEDYNE - SLOCUM G3`). Ambos são opcionais (omitidos quando nulos). Disponível a partir da `2.4.0`.

**Exemplo:**

```bash
curl -X GET "$BASE/v2/glider/registries" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
[
  {
    "registry_id": 4,
    "glider_id": "1",
    "glider_serial": "unit_1094",
    "model": "TELEDYNE - SLOCUM G3",
    "mission_id": 4,
    "current_mission": "Comissão Oceano N - 2026 - Rádio Farol Costa Norte",
    "current_deployment_region": "Margem Equatorial",
    "is_active": true,
    "start_date": "2026-06-19",
    "end_date": null,
    "duration": "30 days"
  }
]
```

**Quando usar:**

- para descobrir o `registry_id` antes de consultar `/glider/data` ou `/glider/observations`

#### Variáveis disponíveis (glider)

**Rota:** `GET /v2/glider/variables`, é o mesmo catálogo de `GET /v2/variables` (ver "Variáveis"), já pré-filtrado para `scope IN ('glider', 'shared', 'platform')`. Deltas: dispensa o parâmetro `scope` e não traz `legacy_names` (sem equivalência em coluna legada para glider).

#### Janela de dados (todas as variáveis)

**Rota:** `GET /v2/glider/data`

**O que faz:** retorna todas as variáveis de um deployment de glider em uma janela, indexadas por `short_name` (formato CF `trajectoryProfile`). Cada valor carrega `latitude`, `longitude` e `depth` porque o glider se move horizontal e verticalmente.

**Parâmetros de query:**

- `registry_id` (obrigatório)
- `start_date`: default `end_date − 1 dia` (note: glider usa **1 dia**, não 10)
- `end_date`: default `agora`
- `variables`: lista de `short_name` separados por vírgula (default: todas)
- `max_days` (opcional): limite de janela `1`-`7305` dias (default `365`), ver `/moored/data`
- `response_type`: `json` (default), `csv_wide`, `netcdf` ou `html`

> **Missão inteira (v2.29.0).** `csv_wide` e `json` são transmitidos em *streaming* e o `netcdf` é montado a partir de vetores, como em `/moored/data`, então pedir a missão inteira (com `max_days` acima de 365, se for o caso) não pesa no servidor. O conteúdo dos arquivos não mudou.

**Exemplo:**

```bash
curl -X GET "$BASE/v2/glider/data?registry_id=4&start_date=2026-06-25&end_date=2026-06-26" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
{
  "registry": {
    "registry_id": 4,
    "glider_id": "1",
    "mission_id": 7,
    "current_mission": "...",
    "current_deployment_region": "...",
    "start_date": "...",
    "end_date": null
  },
  "period": {
    "start": "2026-05-29T14:22:01",
    "end": "2026-05-30T14:22:01"
  },
  "variables": {
    "sea_water_temperature": [
      {
        "metadata": {
          "sensor": "RBR CTD",
          "serial_number": "..."
        },
        "values": [
          {
            "date_time": "2026-05-30T14:22:01",
            "value": 18.6,
            "depth_m": 42.1,
            "latitude": -23.49,
            "longitude": -40.52,
            "aggregate_flag": 1
          }
        ]
      }
    ]
  }
}
```

> Como em moored/sailbuoy, a resposta traz um bloco top-level `period` (`start`/`end`) com a janela efetivamente consultada, e o `registry` completo (`current_mission`, `current_deployment_region`, `start_date`, `end_date`).

**Quando usar:**

- para reconstruir perfis verticais e a trajetória completa do glider
- para gerar `.nc` CF-compliant

#### Observações brutas (paginado)

**Rota:** `GET /v2/glider/observations`

**O que faz:** retorna observações brutas de uma variável para um deployment, paginado.

**Parâmetros de query:**

- `registry_id` (obrigatório)
- `variable` (**opcional**): um `short_name`, ou vários separados por vírgula. **Omita para receber todas as variáveis.** Nomes desconhecidos devolvem `404` listando **todos** os inválidos de uma vez
- `start_date`, `end_date`: opcionais, **sem janela padrão e sem `max_days`**; se omitir as datas, retorna desde o início do deployment, controlado apenas por `limit`/`offset`
- `min_depth`, `max_depth`: filtros verticais
- `max_flag`: filtro de qualidade
- `data_source`: rótulo da origem, no glider os valores reais são `sbd_realtime` e `derived`
- `limit`: default `1000`, máximo `10000`
- `offset`: default `0`
- `order`: `asc` (default) ou `desc`
- `response_type`: `json` (default), `csv` ou `html`

**Exemplo:**

```bash
curl -X GET "$BASE/v2/glider/observations?registry_id=4&variable=sea_water_temperature&max_depth=100" -H "Authorization: Bearer $TOKEN"

# várias variáveis numa chamada
curl -X GET "$BASE/v2/glider/observations?registry_id=4&variable=sea_water_temperature,sea_water_practical_salinity" -H "Authorization: Bearer $TOKEN"

# TODAS as variáveis (omitindo o parâmetro)
curl -X GET "$BASE/v2/glider/observations?registry_id=4&limit=5000" -H "Authorization: Bearer $TOKEN"
```

> **Posição do glider.** Ao contrário do sailbuoy, o glider **não** tem divergência de posição entre sensores: o ETL interpola **uma única trajetória** (`m_lat`/`m_lon` da série de engenharia, vizinho mais próximo com teto de 5 min) e aplica a **todas** as observações do mesmo instante. Para os fixes de GPS **reais** (adquiridos na superfície, sem *dead reckoning*), use `/v2/glider/surfacings`, é o análogo de `/v2/sailbuoy/track` para o glider.

> Cada linha (`GliderObservationRow`) traz `date_time`, `value`, `depth`, `latitude`, `longitude`, `data_source`, **`variable_id`**, `variable_short_name`, `variable_units`, `aggregate_flag` e `qc_tests`.
>
> **`variable_id` (a partir de 2.20.0).** É o `id` da variável no catálogo (`/v2/variables`), o mesmo identificador já exposto por `/v2/moored/observations`. Use-o como chave estável ao cruzar observações com o catálogo: `variable_short_name` é nome de exibição e pode ser renomeado, o `id` não. As três plataformas agora expõem o campo na mesma posição da linha.

#### Metadados ricos do deployment

**Rota:** `GET /v2/glider/metadata`

**O que faz:** retorna metadados completos de um deployment de glider, identidade da unidade (glider_id, serial, modelo, missão, região, datas, situação), parâmetros científicos medidos, configuração de sensores no período (com `serial_number` e `calibration_date`) e legenda dos flags QARTOD. Em `station`, `last_date_time` é a hora da última observação **deste** deployment (UTC, `YYYY-MM-DD HH:MM:SS`).

**Parâmetros de query:**

- `registry_id` (obrigatório)
- `response_type`: `json` (default) ou `txt`

**Exemplo:**

```bash
curl -X GET "$BASE/v2/glider/metadata?registry_id=4" -H "Authorization: Bearer $TOKEN"
```

**Quando usar:**

- para gerar a ficha técnica do deployment
- para conferir números de série e datas de calibração dos sensores

### Sailbuoy

Sailbuoy é uma plataforma de superfície, então não há filtros de profundidade, cada valor carrega apenas `latitude`/`longitude`.

#### Listar registros (deployments)

**Rota:** `GET /v2/sailbuoy/registries`

**O que faz:** lista os registros (deployments) do sailbuoy.

**Parâmetros de query:**

- `sailbuoy_unit`: filtra por unidade (ex.: `SB2432`)
- `active_only`: `true` retorna apenas registros com `end_date IS NULL`

**Exemplo:**

```bash
curl -X GET "$BASE/v2/sailbuoy/registries?active_only=true" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
[
  {
    "id": 43,
    "sailbuoy_unit": "SB2432",
    "mission_id": 1,
    "current_mission": "Comissão Costa E - 2025 - Bacia de Campos",
    "current_deployment_region": "Bacia de Campos, RJ",
    "is_active": false,
    "start_date": "2025-07-23 11:25:00",
    "end_date": "2025-09-07 13:20:00"
  }
]
```

> Atenção à assimetria: o glider devolve o identificador como `registry_id`, mas o sailbuoy devolve como **`id`**. Em ambos os casos, é esse valor que você passa como o parâmetro `registry_id` nas rotas `/data` e `/observations`.

#### Variáveis disponíveis (sailbuoy)

**Rota:** `GET /v2/sailbuoy/variables`, é o mesmo catálogo de `GET /v2/variables` (ver "Variáveis"), já pré-filtrado para `scope IN ('sailbuoy', 'shared', 'platform')`. Deltas: dispensa o parâmetro `scope` e não traz `legacy_names`.

#### Janela de dados (todas as variáveis)

**Rota:** `GET /v2/sailbuoy/data`

**O que faz:** retorna todas as variáveis de um deployment de sailbuoy (formato CF `trajectory`). Cada valor carrega `latitude` e `longitude`.

> **Os dois GPS do Sailbuoy, por que a posição pode diferir no mesmo `date_time`.**
> O Sailbuoy carrega dois computadores independentes, cada um com **seu próprio receptor GPS** e
> seu próprio modem Iridium:
>
> | Componente | Sensores associados | Cadência |
> |---|---|---|
> | `Sailbuoy Autopilot Computer` | telemetria de navegação/vela do autopiloto | **variável**, ajustada de terra para pilotagem (30/15/10/5 min observados) |
> | `Sailbuoy Datalogger Computer` | **todos os sensores científicos** (CT, anemômetro, fluorômetro, ADCP, ondógrafo) | estável, 15 min |
>
> Cada observação carrega o fix daquele computador. Os dois carimbam o minuto nominal do próprio
> RTC, mas o **instante real do fix** difere pelo tempo de aquisição do sinal, publicado como a
> variável `time_to_gps_fix`. Enquanto um receptor procura satélite, o veículo navega. Logo:
>
> ```
> distância entre as duas posições  ≈  platform_speed × Δ(time_to_gps_fix)
> ```
>
> Não é inconsistência: são duas medições honestas de posição em instantes ligeiramente
> diferentes, limitadas pela velocidade do veículo (~0,65 m/s). Em toda a missão do registry 15
> a divergência tem mediana de **3 m** e máximo de **52 m**.
>
> **Qual usar:** a que vem anexada à observação que você está consumindo, ela é a posição
> correta *daquela medição*. Se precisar de **uma** trajetória para a embarcação, use a do
> **Datalogger**: é o stream de todos os sensores científicos e o de cadência estável. Nos
> formatos `csv_wide` e `netcdf`, onde a linha tem uma única `latitude`/`longitude`, a API já
> escolhe o Datalogger para você.

> **Vento corrigido para 10 m (a partir de 2.0.1):** `wind_speed` e `wind_speed_of_gust` retornam por padrão o valor normalizado para 10 m (`value = COALESCE(adjusted_value, value)`; lei de potência, expoente 0,11). O anemômetro FT742 fica a 0,6 m da linha d'água, então esses valores sobem ~36% em relação à leitura bruta. A **direção** do vento não muda (já vem em True North do datalogger). Para a leitura bruta, use `/sailbuoy/observations` (campo `raw_value`).

**Parâmetros de query:**

- `registry_id` (obrigatório)
- `start_date`: default `end_date − 10 dias` (ancorado em `end_date`, **não** em "agora", relevante se `end_date` estiver no passado)
- `end_date`: default `agora`
- `variables`: lista de `short_name` separados por vírgula (default: todas)
- `max_days` (opcional): limite de janela `1`-`7305` dias (default `365`), ver `/moored/data`
- `response_type`: `json` (default), `csv_wide`, `netcdf` ou `html`

> **Missão inteira (v2.29.0).** `csv_wide` e `json` são transmitidos em *streaming* e o `netcdf` é montado a partir de vetores, como em `/moored/data`, então pedir a missão inteira (com `max_days` acima de 365, se for o caso) não pesa no servidor. O conteúdo dos arquivos não mudou.

**Exemplo:**

```bash
curl -X GET "$BASE/v2/sailbuoy/data?registry_id=15" -H "Authorization: Bearer $TOKEN"
```

#### Observações brutas (paginado)

**Rota:** `GET /v2/sailbuoy/observations`

**O que faz:** retorna observações brutas de **uma, várias ou todas** as variáveis de um deployment, em formato plano (uma linha por observação), paginado.

**Parâmetros de query:**

- `registry_id` (obrigatório)
- `variable` (**opcional**): um `short_name`, ou vários separados por vírgula. **Omita para receber todas as variáveis.** Nomes desconhecidos devolvem `404` listando **todos** os inválidos de uma vez
- `start_date`, `end_date`: opcionais, **sem janela padrão e sem `max_days`**; se omitir as datas, retorna desde o início do deployment, controlado apenas por `limit`/`offset`
- `sensor` (opcional): restringe a **um sensor físico**, pelo nome (exato, sem distinção de maiúsculas). Ex.: `Sailbuoy Datalogger Computer`. Um nome não instalado naquele registry devolve `404` (para distinguir erro de digitação de sensor que não reportou nada na janela). Os nomes saem de `/v2/sailbuoy/metadata`.
- `max_flag`: filtro de qualidade
- `limit`: default `1000`, máximo `10000`
- `offset`: default `0`
- `order`: `asc` (default) ou `desc`
- `response_type`: `json` (default), `csv` ou `html`

**Exemplo:**

```bash
curl -X GET "$BASE/v2/sailbuoy/observations?registry_id=15&variable=sea_water_temperature" -H "Authorization: Bearer $TOKEN"

# várias variáveis numa chamada
curl -X GET "$BASE/v2/sailbuoy/observations?registry_id=15&variable=wind_speed,sea_water_temperature,turbidity" -H "Authorization: Bearer $TOKEN"

# TODAS as variáveis (omitindo o parâmetro)
curl -X GET "$BASE/v2/sailbuoy/observations?registry_id=15&start_date=2026-08-04&end_date=2026-08-05" -H "Authorization: Bearer $TOKEN"

# apenas o stream do datalogger
curl -X GET "$BASE/v2/sailbuoy/observations?registry_id=15&variable=battery_current&sensor=Sailbuoy%20Datalogger%20Computer" -H "Authorization: Bearer $TOKEN"
```

> **Multi-variável e paginação.** Cada linha é auto-descritiva (traz `variable_short_name` e `variable_units`), então misturar variáveis numa mesma resposta não muda o formato, só aumenta o número de linhas. Dimensione: o registry 15 acumulava ~60 variáveis e ~373 mil observações em pouco mais de dois meses de missão; pedir **uma** variável nessa janela dá alguns milhares de linhas (uma ou duas páginas), pedir **todas** passa de 370 mil (~38 páginas no `limit` máximo de 10000), e esse número cresce enquanto a missão estiver no mar. Se o objetivo é *o histórico inteiro de todas as variáveis*, `/v2/sailbuoy/data?response_type=csv_wide` costuma ser mais eficiente, é transmitido em streaming e não pagina.
>
> A ordenação é **total e determinística** (`date_time`, depois variável, depois sensor), justamente para que `limit`/`offset` percorram as páginas sem repetir nem pular linhas quando muitas observações compartilham o mesmo instante.

> Cada linha (`SailbuoyObservationRow`) traz `date_time`, **`sensor`**, `raw_value`, `adjusted_value`, `value` (= `COALESCE(adjusted_value, value)`), `latitude`, `longitude`, `data_source`, **`variable_id`**, `variable_short_name`, `variable_units`, `aggregate_flag` e `qc_tests`. É a rota para obter o vento **bruto** (`raw_value`), antes da correção para 10 m.

> **Por que existe o campo `sensor`.** O Sailbuoy carrega **dois computadores independentes**, o *Autopilot* e o *Datalogger*, e **8 variáveis de housekeeping são reportadas pelos dois**: `battery_current`, `battery_voltage`, `commands_received`, `message_sequence_number`, `platform_internal_temperature`, `platform_on_time`, `time_to_gps_fix` e `transmission_attempts`. Nesses casos chegam **duas linhas com o mesmo `date_time`**, com valores e posições diferentes, são medições de subsistemas distintos, não duplicatas. Use `sensor` para separá-las. **Nenhuma variável científica é ambígua**: cada sensor científico pertence a um único stream.
>
> Usamos o **nome** do sensor, e não o `sensor_installation_id`, como chave de cliente: o nome é único dentro do registry e estável entre deployments, enquanto o `sensor_installation_id` é um identificador interno que muda quando um sensor é trocado ou reposicionado, não o persista como chave estrangeira. Para saber quais sensores estavam instalados em cada período (com `serial_number` e `calibration_date`), use `/v2/sailbuoy/metadata`.

#### Trajetória GPS da embarcação

**Rota:** `GET /v2/sailbuoy/track`

**O que faz:** retorna a posição **da embarcação**, uma linha por fix de GPS, sem variável científica associada.

Em todo o resto da API a posição vem **junto de uma observação** (`/data` e `/observations` carregam `latitude`/`longitude` em cada valor), o que responde *"onde esta medição foi feita"*. Esta rota responde a outra pergunta: *"onde o barco estava às 08:00"*.

**Parâmetros de query:**

- `registry_id` (obrigatório)
- `source`: qual receptor GPS reportar, `datalogger` (default), `autopilot`, ou `all` para **os dois computadores** (apenas eles: os sensores científicos não têm GPS próprio, apenas repetem o fix do datalogger, e são omitidos)
- `start_date`, `end_date`: opcionais
- `limit`: default `10000`, máximo `10000`
- `offset`: default `0`
- `order`: `asc` (default) ou `desc`
- `response_type`: `json` (default), `csv` ou `html`

**Exemplo:**

```bash
curl -X GET "$BASE/v2/sailbuoy/track?registry_id=15&start_date=2026-08-04&end_date=2026-08-05" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
[
  {"date_time": "2026-08-04 08:00:00", "sensor": "Sailbuoy Datalogger Computer",
   "latitude": -25.40769, "longitude": -42.50073, "time_to_gps_fix": 11},
  {"date_time": "2026-08-04 08:15:00", "sensor": "Sailbuoy Datalogger Computer",
   "latitude": -25.41258, "longitude": -42.50529, "time_to_gps_fix": 11}
]
```

> **Os dois GPS do Sailbuoy.** O casco carrega **dois computadores independentes**, cada um com receptor GPS e modem Iridium próprios: o **Datalogger** (todos os sensores científicos penduram nele; cadência estável de 15 min) e o **Autopilot** (navegação; a cadência é alterada de terra para pilotagem, 30/15/10/5 min já observados no registry 15).
>
> Cada um carimba o relatório no minuto nominal do **seu** RTC, mas o fix por trás dele foi adquirido depois do *time-to-first-fix* daquele receptor. Por isso, num mesmo `date_time`, as duas posições diferem em aproximadamente **velocidade × Δ`time_to_gps_fix`**, mediana de 3 m e máximo de ~52 m no registry 15. Não é erro: são dois instantes de aquisição distintos.
>
> `source=datalogger` (o default) é, portanto, a **trajetória canônica da embarcação**, e é o mesmo stream que alimenta a coluna de posição do `csv_wide` e as coordenadas do NetCDF.
>
> **`time_to_gps_fix` vem em toda linha de propósito.** O receptor acorda no horário nominal e leva esse tempo para adquirir sinal, então a posição é onde o barco estava por volta de **`date_time` + `time_to_gps_fix`**, e não em `date_time`. Para casar a posição com uma variável física do mesmo ciclo, esse é o deslocamento a considerar.
>
> Verificado no registry 15 (n=287 instantes coincidentes com |Δttff| > 15 s): o computador de **maior** `ttff` é o que está **mais adiante** na trajetória, 276 vezes contra 11, e o deslocamento ao longo da rota por segundo de Δttff dá 0,641 m/s contra velocidade média medida de 0,651 m/s. Abaixo de ~15 s de Δttff o sinal se perde no ruído de GPS (poucos metros).

#### Metadados ricos do deployment

**Rota:** `GET /v2/sailbuoy/metadata`

**O que faz:** retorna metadados completos de um deployment de sailbuoy, identidade da unidade, parâmetros medidos, configuração de sensores no período (com `serial_number` e `calibration_date`) e legenda dos flags QARTOD. Em `station`, `last_date_time` é a hora da última observação **deste** deployment (UTC, `YYYY-MM-DD HH:MM:SS`).

**Parâmetros de query:**

- `registry_id` (obrigatório)
- `response_type`: `json` (default) ou `txt`

**Exemplo:**

```bash
curl -X GET "$BASE/v2/sailbuoy/metadata?registry_id=15" -H "Authorization: Bearer $TOKEN"
```

### Argo

As rotas `/v2/argo/*` expõem a frota de flutuadores ARGO da Marinha do Brasil (NKE ARVOR). Desde a versão 2.20.1 elas exigem a permissão `argos:read`; um token válido sem ela recebe `403`. A permissão vale para a frota inteira: não há escopo por flutuador.

> **QC e modos de dado no ARGO.** O ARGO **não** usa QARTOD: `max_flag`, `aggregate_flag` e `qc_tests` **não se aplicam** a estas rotas. Em vez disso, cada campo carrega o seu próprio flag na escala QC do Argo (0-9): `position_qc` e `date_qc` na trajetória; `pressure_qc`, `temperature_qc` e `salinity_qc` nos níveis do perfil. Cada perfil/nível também traz `data_mode`: **`R`** (real-time), **`A`** (real-time ajustado) ou **`D`** (delayed-mode, com QC de modo retardado), use-o para saber a maturidade do dado.

#### Listar flutuadores

**Rota:** `GET /v2/argo/floats`

**O que faz:** retorna a frota com a última posição e o status de atividade (apto para marcadores de mapa).

**Parâmetros de query:**

- `active_only`: `true` retorna apenas flutuadores com perfil nos últimos 30 dias

**Exemplo:**

```bash
curl -X GET "$BASE/v2/argo/floats?active_only=true" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
[
  {
    "wmo": 5907207,
    "float_serial_no": "AI2600-24BR001",
    "imei": "...",
    "platform_type": "ARVOR",
    "platform_maker": "NKE",
    "project_name": "Argo BRAZIL Navy",
    "data_centre": "IF",
    "pi_name": "...",
    "float_owner": "BRAZILIAN NAVY",
    "operating_institution": "Brazilian Navy Hydrographic Center",
    "launch_date": "2025-07-08 00:54:00",
    "launch_latitude": -14.6283,
    "launch_longitude": -37.6283,
    "last_cycle_number": 45,
    "last_profile_date": "2026-10-16 01:40:00",
    "last_latitude": -4.9111666666666665,
    "last_longitude": -33.195276666666665,
    "n_profiles": 44,
    "is_active": true
  }
]
```

**Quando usar:**

- para alimentar marcadores da frota ARGO no dashboard
- para descobrir o `wmo` antes de pedir trajetória ou perfis

#### Trajetória do flutuador

**Rota:** `GET /v2/argo/floats/{wmo}/trajectory`

**O que faz:** retorna uma posição por perfil (ambas as direções), em ordem cronológica, a trajetória de deriva do flutuador.

**Parâmetros de rota:**

- `wmo`: identificador WMO do flutuador

**Exemplo:**

```bash
curl -X GET "$BASE/v2/argo/floats/5907207/trajectory" -H "Authorization: Bearer $TOKEN"
```

**Resposta resumida:**

```json
[
  {
    "cycle_number": 2,
    "direction": "A",
    "date_time": "2025-08-21 00:46:00",
    "latitude": -13.594878333333334,
    "longitude": -38.28700166666667,
    "position_qc": 1,
    "date_qc": 1
  }
]
```

Cada ponto inclui `position_qc` e `date_qc` (escala QC do ARGO 0-9). Os perfis descendentes (`direction = "D"`) aparecem antes dos ascendentes (`direction = "A"`) dentro do mesmo ciclo.

**Quando usar:**

- para desenhar a linha de deriva no mapa
- para numerar os pontos por ciclo (sufixo `- D` nos descendentes)

#### Listar perfis (ciclos) do flutuador

**Rota:** `GET /v2/argo/floats/{wmo}/profiles`

**O que faz:** retorna a lista de perfis (ciclos) com metadados, sem os níveis verticais.

**Parâmetros de rota:**

- `wmo`: identificador WMO do flutuador

**Exemplo:**

```bash
curl -X GET "$BASE/v2/argo/floats/5907207/profiles" -H "Authorization: Bearer $TOKEN"
```

**Quando usar:**

- para popular um seletor de "ciclo" antes de pedir o detalhe de um perfil

#### Detalhe de um perfil

**Rota:** `GET /v2/argo/floats/{wmo}/profiles/{cycle}`

**O que faz:** retorna um perfil CTD resolvido em profundidade (`PRES`, `TEMP`, `PSAL`, mais os flags QC ARGO de cada nível).

**Parâmetros de rota:**

- `wmo`: identificador WMO do flutuador
- `cycle`: número do ciclo

**Parâmetros de query:**

- `direction`: `A` (ascendente, default) ou `D` (descendente). Padrão `^[AD]$`, qualquer outro valor é rejeitado com `422`.

**Exemplo:**

```bash
curl -X GET "$BASE/v2/argo/floats/5907207/profiles/2?direction=A" -H "Authorization: Bearer $TOKEN"
```

**Quando usar:**

- para plotar perfis T/S vs profundidade
- para diagramas T/S do conjunto de ciclos

### Derivadores (drifters)

As rotas `/v2/drifter/*` expõem a frota de derivadores de superfície rastreados pelo OceanTrack (Iridium): **40 derivadores SVP da MetOcean**, lançados em pares: **20 com âncora de arrasto** (*drogue*) centrada a **15 m** (`BD01` a `BD20`) e **20 sem âncora** (`BX01` a `BX20`). O `kind` é sempre `SVP`; o que os distingue é `drogue` (`true`/`false`) e `drogue_depth_m` (`15` nos com âncora, ausente nos demais). Um derivador com âncora acompanha a corrente a cerca de 15 m; um sem âncora acompanha a camada de superfície e sente mais o vento, então não misture os dois ao estimar correntes. Desde a versão 2.21.0 estas rotas exigem a permissão `derivadores:read`; um token válido sem ela recebe `403`. A permissão vale para a frota inteira: não há escopo por derivador.

> **Sem QARTOD.** As observações de derivadores **não** passam pelo controle de qualidade QARTOD: não há `aggregate_flag`, `qc_tests` nem `max_flag` nestas rotas. Trate os valores como dado bruto de telemetria.

#### Listar derivadores

**Rota:** `GET /v2/drifter/registries`

**O que faz:** retorna um item por derivador, com identificação, dados de lançamento, última posição e status.

**Parâmetros de query:**

- `kind` (opcional): `SVP`, o único valor (devolve a frota inteira); para separar os derivadores com âncora dos sem âncora, use o campo `drogue` de cada item
- `status` (opcional): `ativa` (transmitiu dentro de `active_hours`), `silenciada` (já transmitiu, mas não dentro de `active_hours`) ou `sem_dados` (nunca transmitiu)
- `active_only` (opcional): se `true`, só os que transmitiram dentro de `active_hours` (default `false`)
- `active_hours` (opcional): limiar, em horas, para considerar o derivador ativo (default `72`, de `1` a `8760`)

**Campos de cada item:** `device_id`, `name`, `imei`, `wmo`, `wigos_id`, `kind`, `drogue`, `drogue_depth_m`, `deploy_date`, `deploy_vessel`, `deploy_datetime_utc`, `deploy_latitude`, `deploy_longitude`, `last_date_time`, `last_latitude`, `last_longitude`, `status` e `is_active`. Campos sem valor são omitidos do JSON (ex.: `drogue_depth_m` nos derivadores sem âncora).

**Exemplo:**

```bash
curl -X GET "$BASE/v2/drifter/registries?kind=SVP&status=ativa" -H "Authorization: Bearer $TOKEN"
```

**Quando usar:**

- para descobrir o `device_id` antes de pedir a trajetória
- para um painel de situação da frota (ativos, silenciados, sem dados)

#### Trajetória de um derivador

**Rota:** `GET /v2/drifter/observations`

**O que faz:** retorna as observações de um derivador, uma linha por fix, em ordem cronológica.

**Parâmetros de query:**

- `device_id` (obrigatório): identificador do derivador (obtido em `/v2/drifter/registries`)
- `start_date` / `end_date` (opcionais): janela em UTC, `YYYY-MM-DD` ou `YYYY-MM-DDTHH:MM:SS`. **Não há janela default**: sem datas, a rota devolve desde o início da série, controlada só por `limit`/`offset`
- `limit` (opcional): máximo de linhas (default e teto `10000`)
- `offset` (opcional): deslocamento para paginação (default `0`)
- `order` (opcional): `asc` (default) ou `desc`
- `response_type` (opcional): `json` (default), `csv` (download) ou `html`

**Campos de cada linha:** `date_time`, `latitude`, `longitude`, `sst` (temperatura da superfície do mar, °C), `subm` (sensor de submersão, indicador da presença da âncora de arrasto), `vbat` (tensão da bateria, V), `sn_ratio` (relação sinal-ruído do Iridium), `sbdtime` e `data_source`.

**Exemplo:**

```bash
# os 100 fixes mais recentes do derivador 1800
curl -X GET "$BASE/v2/drifter/observations?device_id=1800&order=desc&limit=100" -H "Authorization: Bearer $TOKEN"

# uma janela específica, em CSV
curl -X GET "$BASE/v2/drifter/observations?device_id=1800&start_date=2026-09-01&end_date=2026-09-30&response_type=csv" -H "Authorization: Bearer $TOKEN"
```

Um `device_id` inexistente retorna `404`.

**Quando usar:**

- para desenhar a trajetória de deriva no mapa
- para séries de TSM ao longo da trajetória

### Spotters à deriva (parceria SOFAR)

As rotas `/v2/drifting_spotter/*` servem as boias de ondas Spotter que o PNBOIA lançou para a **SOFAR Ocean**: as unidades são da SOFAR, que compartilha os dados delas com o PNBOIA. Elas derivam livres (a maioria no Atlântico Sul e no Oceano Austral) e mandam ondas, vento, temperatura da superfície do mar e posição. O acesso exige login no controle de usuários (JWT) com o perfil **`dados-integrais`**; qualquer outro token recebe `403`, inclusive os tokens antigos da API. Desde a versão 2.40.0. As rotas antigas `/v1/drift/*` foram fechadas na mesma versão.

> **De onde vêm os dados.** Os dados são lidos da API da SOFAR a cada 10 minutos. A SOFAR só serve os **últimos 30 dias** de um Spotter compartilhado, então o histórico anterior só existe aqui. A SOFAR publica ondas, vento, TSM e posição em horários próprios: uma linha pode trazer só parte dos campos. O vento é **estimado pela SOFAR a partir do espectro de ondas** (o Spotter não tem anemômetro). Sem QARTOD.

#### Listar os Spotters à deriva

**Rota:** `GET /v2/drifting_spotter/registries`

**Parâmetros de query:**

- `status` (opcional): `ativa`, `silenciada` ou `sem_dados`
- `active_only` (opcional): só os Spotters com posição dentro de `active_hours`
- `active_hours` (opcional): limiar, em horas (padrão `72`, de `1` a `8760`)

**Campos de cada item:** `buoy_id`, `spotter_id` (ID da SOFAR, `SPOT-...`), `model`, `partnership` (sempre `SOFAR`), `deploy_date`, `deploy_latitude`, `deploy_longitude` (ausentes nas unidades lançadas em 2021 e 2022 cujo lançamento nunca foi registrado), `first_date_time`, `last_date_time` (último registro com posição), `last_latitude`, `last_longitude`, `status` e `is_active`. Um Spotter que parou antes de outubro de 2022 não tem registro aqui (`sem_dados`).

```bash
curl -X GET "$BASE/v2/drifting_spotter/registries?status=ativa" -H "Authorization: Bearer $TOKEN"
```

#### Registros de um Spotter à deriva

**Rota:** `GET /v2/drifting_spotter/observations`

**Parâmetros de query:**

- `buoy_id` (obrigatório): obtido em `/v2/drifting_spotter/registries`
- `start_date` / `end_date` (opcionais): janela em UTC. **Sem nenhuma das datas: os 30 dias que terminam no último registro da unidade** (num Spotter que parou, os seus 30 últimos dias de dados)
- `limit` (opcional, padrão e teto `10000`), `offset` (padrão `0`), `order` (`asc`, padrão, ou `desc`)
- `response_type` (opcional): `json` (padrão), `csv` (download) ou `html`

**Campos de cada linha:** `date_time`, `latitude`, `longitude`, `sig_wave_height` (m), `peak_wave_period` e `mean_wave_period` (s), `peak_wave_direction` e `wave_from_direction` (graus, direção de onde vêm as ondas), `peak_wave_directional_spread` e `wave_directional_spread` (graus), `wind_speed` (m/s), `wind_from_direction` (graus) e `sea_surface_temperature` (°C). Os nomes seguem as variáveis das fundeadas (`/v2/variables`). `sea_surface_temperature` fora de -2,5 a 40 °C vem `null`: são os códigos de falta de dado do sensor (-19,98 e 61,88) e leituras de casco preso no gelo ou fora d'água.

```bash
# os últimos 30 dias da boia 144
curl -X GET "$BASE/v2/drifting_spotter/observations?buoy_id=144" -H "Authorization: Bearer $TOKEN"

# uma janela específica, em CSV
curl -X GET "$BASE/v2/drifting_spotter/observations?buoy_id=144&start_date=2025-06-01&end_date=2025-06-30&response_type=csv" -H "Authorization: Bearer $TOKEN"
```

#### Trajetória de um Spotter à deriva

**Rota:** `GET /v2/drifting_spotter/track`

**O que faz:** uma posição a cada `step_hours` (a primeira de cada passo), do primeiro ao último registro por padrão; basta para desenhar a deriva inteira num mapa (cerca de 4 pontos por dia em 4 anos dá menos de 6.000 pontos).

**Parâmetros de query:** `buoy_id` (obrigatório), `start_date` / `end_date` (opcionais), `step_hours` (opcional, padrão `6`, de `1` a `168`), `response_type` (`json`, padrão, ou `csv`). Campos: `date_time`, `latitude`, `longitude`. Alguns Spotters cruzam o meridiano de 180° (a longitude salta de 180 para -180): quebre a linha ali ao desenhar.

Um `buoy_id` inexistente retorna `404` nas duas rotas.

### Rota pública (sem token)

#### Estações fundeadas para mapas públicos

**Rota:** `GET /public/moored/stations`

**O que faz:** retorna uma linha por estação fundeada do PNBOIA, com posição nominal, estado, programa e a hora do último dado recebido. É a **única rota da API que não exige token**: foi criada para mapas embutidos em páginas públicas (como o mapa do PNBOIA no site da Marinha), que não podem carregar um token sem expô-lo a qualquer visitante.

**Só estações do PNBOIA (desde a 2.40.1).** As estações do REMObs não entram nesta lista: aparecem em `/v2/buoys`, com token, para os usuários com acesso autorizado a elas.

**Nunca traz medições.** Para dados, use as rotas `/v2/moored/*` com token. A lista também segue as mesmas regras de visibilidade de `/v2/buoys` para um usuário comum: estações restritas (`open_data = false`) não aparecem.

**Campos de cada item:** `id` (o mesmo `buoy_id` das demais rotas), `name`, `local`, `latitude`, `longitude`, `mode` (o modo atual da estação, com as mesmas palavras dos períodos em "Períodos públicos e internos": `FUNDEADA`, `DERIVA`, `LANCAMENTO`, `RECOLHIMENTO`, `MANUTENCAO`, `TESTES`, `GAP`, `INOPERANTE`, `TRANSPORTE`), `buoy_type`, `project` (sempre `PNBOIA` nesta rota), `deploy_date` (`YYYY-MM-DD`), `water_depth` (m) e `last_date_time` (ISO 8601 em UTC, **com** o sufixo `Z`).

**Exemplo:**

```bash
curl -X GET "$BASE/public/moored/stations"
```

**Resposta resumida:**

```json
[
  {
    "id": 44,
    "name": "TRIAXYS ALCATRAZES",
    "local": "Arquipélago de Alcatrazes, SP",
    "latitude": -24.1063,
    "longitude": -45.6463,
    "mode": "FUNDEADA",
    "buoy_type": "TRIAXYS",
    "project": "PNBOIA",
    "deploy_date": "2025-09-22",
    "water_depth": null,
    "last_date_time": "2026-12-19T15:21:40Z"
  }
]
```

> A resposta é guardada em cache por 60 segundos (`Cache-Control: public, max-age=60`): chamadas repetidas dentro desse intervalo devolvem o mesmo conteúdo.
>
> Esta rota é sempre a visão pública (`X-Data-Periods: public` quando a regra estiver ativa no servidor): `last_date_time` segue a mesma regra de `/v2/buoys` e reflete só dados de períodos `FUNDEADA`/`DERIVA`.

**Quando usar:**

- para mapas e páginas públicas que mostram onde estão as estações e se estão operando
- **não** para baixar dados: para isso, use `/v2/moored/data` com token

## Relacionamentos

O modelo de dados principal da API é o seguinte:

```
Buoy            (1) -> (N) RegisterBuoy
RegisterBuoy    (1) -> (N) SensorInstallation
SensorInstallation (1) -> (N) Observation
Variable        (1) -> (N) Observation
Glider          (1) -> (N) Registry
SailBuoy        (1) -> (N) Registry
Registry        (1) -> (N) Observation
ArgoFloat       (1) -> (N) ArgoProfile
ArgoProfile     (1) -> (N) ArgoLevel
```

### O que cada relacionamento significa

#### Buoy -> RegisterBuoy

Uma boia tem zero, um ou vários registros de operação (períodos de fundeio, deriva, recolhimento).

Na prática: `/moored/metadata` traz o `operating_history` (cada `register_id` e seu intervalo); o `/moored/data` mescla automaticamente implantações consecutivas do mesmo sensor físico.

#### SensorInstallation -> Observation

Cada observação carrega o `sensor_installation_id` que identifica qual sensor físico produziu o valor naquele período.

Na prática:

- em `/moored/observations`, cada linha expõe `sensor_installation_id` por valor
- em `/moored/data`, o campo aparece tanto no `metadata` da série (sensor representativo) quanto em cada `value` (proveniência por observação)

#### Variable -> Observation

Cada observação aponta para uma variável do catálogo (`moored.variables`).

Na prática:

- `/v2/variables` é o catálogo canônico de `short_name`, `cf_standard_name`, `units` e `scope`
- os nomes antigos de cada variável ficam em `variable.legacy_names` (uma string separada por vírgulas, ver a tabela "Mapeamento de colunas antigas → `short_name`")

#### Glider -> Registry -> Observation

Cada glider pode ter vários deployments; cada deployment produz observações. `/glider/data` e `/glider/observations` recebem `registry_id` (obtido em `/glider/registries`).

#### SailBuoy -> Registry -> Observation

Igual ao glider, mas para a plataforma de superfície (sem `depth_m`).

#### ArgoFloat -> ArgoProfile -> ArgoLevel

Cada flutuador ARGO realiza ciclos (perfis verticais); cada perfil tem múltiplos níveis (`PRES`, `TEMP`, `PSAL`), acessíveis via `/argo/floats` → `/profiles` → `/profiles/{cycle}`.

## Fluxo recomendado de consumo

Um fluxo comum de integração é:

1. Obter o JWT via `POST /auth/login` (o mesmo login do dashboard, ver "Autenticação com JWT").
2. Consultar `GET /v2/buoys` para descobrir os `buoy_id` que o token pode acessar.
3. Consultar `GET /v2/variables` (ou `/glider/variables`, `/sailbuoy/variables`) para descobrir os `short_name` aceitos.
4. Para boias fundeadas:
   - usar `GET /v2/moored/data?buoy_id=...` para baixar uma janela com várias variáveis
   - ou `GET /v2/moored/timeseries?buoy_id=...&variable=...` para uma única série
   - ou `GET /v2/moored/latest?variable=...` para mapas de tempo real
5. Para gliders e sailbuoys:
   - consultar `/v2/{glider,sailbuoy}/registries` para descobrir o `registry_id`
   - chamar `/data` ou `/observations` com `registry_id`
6. Para flutuadores ARGO:
   - consultar `/v2/argo/floats` para descobrir o `wmo`
   - chamar `/trajectory`, `/profiles` ou `/profiles/{cycle}`
7. Para derivadores:
   - consultar `/v2/drifter/registries` para descobrir o `device_id`
   - chamar `/v2/drifter/observations` com `device_id`
8. Para os Spotters à deriva (só `dados-integrais`):
   - consultar `/v2/drifting_spotter/registries` para descobrir o `buoy_id`
   - chamar `/v2/drifting_spotter/observations` ou `/track` com `buoy_id`
9. Se necessário, consultar `GET /v2/{moored,glider,sailbuoy}/metadata` para obter a ficha técnica.

## Observações importantes

- **Datas na consulta** (`start_date`, `end_date`) são em UTC. Aceitas: `YYYY-MM-DD` (meia-noite) e `YYYY-MM-DDTHH:MM:SS`. **A partir da 2.30.1**, também: frações de segundo (`2026-11-05T12:00:00.250`), o sufixo `Z` (`2026-11-05T12:00:00Z`, o que o `toISOString()` do JavaScript produz), um fuso `+HH:MM`/`-HH:MM`, convertido para UTC (`2026-11-05T09:00:00-03:00` é 12:00 UTC; escreva o `+` como `%2B` na URL) e um espaço no lugar do `T` (`2026-11-05 12:00:00`, a forma do `date_time` nas respostas). Até a 2.30.0 essas formas dão `422` (`Invalid date format`); qualquer outra forma dá `422` em todas as versões. Uma janela com início depois do fim não é erro: devolve `200` sem dados. Nas rotas de boias fundeadas, o início default é `agora − 10 dias` mesmo quando `end_date` está no passado: envie as duas datas. Todos os timestamps de resposta são UTC, sem sufixo de fuso (exceto o `last_date_time` de `/public/moored/stations`, que traz `Z`). Nas respostas, o `date_time` das observações usa **espaço** como separador (`YYYY-MM-DD HH:MM:SS`); já os campos `period.start` e `period.end` usam **`T`** (`2026-08-10T00:00:00`). Um parser de datas deve aceitar as duas formas.
- **Campo ausente e campo `null` significam a mesma coisa; aceite os dois.** A maioria das rotas descarta as chaves nulas (em uma observação de superfície a chave `depth` em geral **não existe**, em vez de aparecer como `"depth": null`; o mesmo vale para `adjusted_value` quando não há correção), mas algumas enviam `null` (ex.: `water_depth` em `/public/moored/stations`, e alguns exemplos deste tutorial). Em Python, use `linha.get("depth")` e não `linha["depth"]`, que levanta `KeyError`. Nos formatos `csv`/`csv_wide` a coluna existe e vem vazia.
- Os campos `period.start` e `period.end` nas respostas de `/data` refletem a **janela efetivamente consultada** após aplicação de defaults e do limite de janela. O limite padrão é de **365 dias** e pode ser **ajustado** (ampliado ou reduzido) via **`max_days`** (`1`-**7305** dias / ~20 anos) nos endpoints de janela: `moored/data`, `moored/timeseries`, `moored/observations`, `moored/adcp`, `glider/data` e `sailbuoy/data`. Sem intervalo informado, a janela default é de 10 dias (glider/data usa 1 dia). **`glider/observations` e `sailbuoy/observations` não têm janela default nem `max_days`**, são open-ended, controlados só por `limit`/`offset`.
- Janelas que excedem o limite são recortadas **mantendo a extremidade mais recente** (`start_date` passa a ser `end_date − limite`), de modo que uma janela longa demais retorna os dados **mais recentes** em vez de um intervalo vazio. Para o histórico completo em uma única chamada, use `max_days`.
- **`response_type`** não é aceito por toda rota: os endpoints de janela (`/data`) aceitam `json`/`csv_wide`/`netcdf`/`html`; `/timeseries` e `/observations` aceitam `json`/`csv`/`html`; `/metadata` aceita `json`/`txt`. Já `/latest`, `/adcp`, os `registries`, os `variables`, **todas** as rotas `/argo/*` e `/public/moored/stations` são **somente JSON** (um `response_type` enviado a elas é ignorado). `/drifter/observations` e `/drifting_spotter/observations` aceitam `json`/`csv`/`html`; `/drifting_spotter/track` aceita `json`/`csv`.
- **Formato `csv_wide`:** header auto-descritivo + uma coluna por (variável, sensor), nomeada `<variável>__<sensor_slug>` (com sufixo `_<profundidade>m` para dados em bins fixos como ADCP), e uma coluna irmã `flag_<coluna>` carregando o `aggregate_flag`. As colunas são determinadas dinamicamente a partir dos dados da janela. O header auto-descritivo (estação, legenda das colunas, flags) vem em linhas iniciadas por `#`, e eventuais avisos de rodapé também: leia com `pandas.read_csv(arquivo, comment="#")`. Sem o `comment="#"`, o pandas tenta interpretar o header como dado e falha.
- **`NaN`/±`Inf` nunca chegam ao JSON como `NaN`.** Valores não-finitos em `value`/`adjusted_value`/`raw_value` vêm como `null` (boias fundeadas) ou como campo ausente (JSON de glider e sailbuoy, desde a 2.29.0); um ETL com parse estrito de float deve tratar os dois casos.
- O campo `units` é uma string de texto livre, em geral em formato simples (`m/s`, `hPa`, `°C`, `dbar`, `°`, `W/m²`), **não** assuma o formato CF com espaço (`m s-1`). Para a grandeza canônica/CF, use o `cf_standard_name`; quando não há nome CF aplicável, o campo é `null`.
- **Um `variable` que a plataforma não tem: as rotas não respondem todas igual.** `/v2/{moored,glider,sailbuoy}/observations` conferem `variable` contra o catálogo **da plataforma** (as variáveis dela mais as `shared` e as `platform`): um nome fora dele dá `404`, com a lista dos nomes desconhecidos, mesmo que exista em outra plataforma. `/v2/moored/timeseries` e `/v2/moored/latest` conferem contra o catálogo **global**: um nome de outra plataforma devolve `200` com lista vazia, e só um nome que não existe em nenhuma plataforma dá `404`. As rotas `/data` **não** conferem `variables`: nomes desconhecidos são ignorados (`200`; eles só não aparecem na resposta). Ao montar um ETL, confira os nomes contra o catálogo da **sua** plataforma (`/v2/{moored,glider,sailbuoy}/variables`), e trate "200 com zero linhas" como um possível erro de digitação, não necessariamente como ausência de dado.

### Períodos públicos e internos

O histórico de uma estação é uma sequência de **períodos** (registros de operação), cada um com um modo: `FUNDEADA`, `DERIVA` (à deriva), `LANCAMENTO` (no navio durante o lançamento), `RECOLHIMENTO`, `MANUTENCAO`, `TESTES`, `GAP`, `INOPERANTE` e `TRANSPORTE`. Os dados de boias fundeadas da **visão pública** vêm apenas dos períodos **`FUNDEADA` e `DERIVA`**: leituras feitas no convés do navio, em testes ou em manutenção não fazem parte dela. As posições dos períodos de `DERIVA` são mantidas, e o teste de localização do QC já as sinaliza (veja o `aggregate_flag`).

A API **informa qual visão foi entregue no cabeçalho de resposta `X-Data-Periods`**:

- `public`: apenas períodos `FUNDEADA` e `DERIVA`;
- `all`: todos os períodos.

O que muda na visão pública:

- `/moored/data`, `/moored/timeseries`, `/moored/observations`, `/moored/adcp` e `/moored/latest` retornam apenas observações de períodos públicos, em todos os formatos (`json`, `csv`, `csv_wide`, `netcdf`, `html`, `bufr`) e também com `synoptic=true`. `/moored/latest` retorna, para cada boia, a leitura mais recente de um período público dentro de `max_age_hours`, mesmo que a boia esteja agora em outro modo.
- `/moored/data` com um `register_id` de um período fora da visão pública retorna `404`, a mesma resposta de um `register_id` inexistente.
- Em `/buoys` e `/public/moored/stations`, identificação, modo e coordenadas não mudam; `last_date_time` é o horário do último dado **de um período público** (para uma estação que está agora em outro modo, o fim do seu último período `FUNDEADA`/`DERIVA`, ou vazio se nunca teve um).
- `/moored/metadata` **não** é filtrado: o `operating_history` lista **todos** os períodos, como histórico de operação da estação.

Usuários da equipe REMObs cuja permissão abrange todos os períodos recebem `X-Data-Periods: all` e veem todos os períodos, como no painel interno. Usuários sem essa permissão recebem sempre a visão pública, sem erro, apenas sem os demais períodos. A regra está sendo introduzida aos poucos: enquanto não estiver ativa no servidor, todas as respostas trazem `X-Data-Periods: all`.

### Resolução dos dados: integral × sinótica

A API serve as séries em duas resoluções, e **informa qual foi entregue no cabeçalho de resposta `X-Data-Resolution`** (`integral` ou `synoptic`):

- **integral**, a cadência nativa do equipamento (horária nas boias, 10-15 min no sailbuoy);
- **synoptic**, subamostragem nos horários sinóticos principais WMO (00/06/12/18 UTC), com a observação mais próxima de cada horário (±30 min), carimbada no horário nominal: um registro a cada 6 horas desde a 2.32.0 (antes, a cada 3 horas). Horário sem leitura dentro de ±30 min fica de fora. No glider, a versão sinótica é outra: uma janela diária de 4 horas em resolução integral.

Você pode pedir explicitamente a versão sinótica com `synoptic=true`, aceito por `/moored/data`, `/moored/timeseries`, `/moored/observations`, `/moored/adcp`, `/glider/data`, `/glider/observations`, `/sailbuoy/data` e `/sailbuoy/observations`.

> **Importante:** o inverso não é garantido. Um token sem a permissão de resolução integral da plataforma (`buoys:integral:read`, `glider:integral:read`, `sailbuoy:integral:read`) recebe **sempre** a subamostragem sinótica, mesmo passando `synoptic=false`, sem erro, apenas com menos pontos. As boias do programa PNBOIA são exceção: são integrais para qualquer chamador.
>
> Por isso, **verifique o cabeçalho `X-Data-Resolution` na sua primeira chamada**. Se vier `synoptic` e você esperava a série completa, fale com a equipe do REMObs para ajustar as permissões do seu usuário.
- Erros mais comuns:
  - `401 Unauthorized`: JWT ausente, inválido ou expirado.
  - `403 Forbidden`: o token não tem a permissão da plataforma (`buoys`/`glider`/`sailbuoy`/`argos`/`derivadores`, ou o perfil `dados-integrais` nos Spotters à deriva), está fora do escopo de recursos do token, ou a boia é restrita (`open_data=false`). Ver "Autorização por plataforma e por recurso".
  - `404 Not Found`: `buoy_id`, `registry_id`, `wmo`, `device_id` ou `short_name` desconhecido (boia restrita dá `403`, não `404`); na visão pública, também um `register_id` fora dos períodos públicos.
  - `422 Unprocessable Entity`: parâmetro reprovou na validação (pattern, faixa, tipo, ex.: `limit > 10000`, `direction` fora de `^[AD]$`). Nas violações de pattern, faixa e tipo, o `detail` é uma lista com um objeto por violação; os erros que a própria rota levanta (ex.: `Invalid date format: ...`) vêm como um texto único.

## Documentos relacionados

- **Especificação OpenAPI (fonte da verdade do contrato):** `https://api-boias.remobs.com.br/openapi.json`, também navegável de forma interativa em `/docs` (Swagger UI).
