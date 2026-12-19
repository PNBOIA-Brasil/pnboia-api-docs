# REMObs API Usage Tutorial (with JWT authentication)

**Document version:** 1.35  ·  **Date:** 2026-12-19  ·  **Contact:** REMObs team (through the issues of the public API documentation repository)

> Public copy of this tutorial, published in the API documentation repository (public address of the data server, without the team's internal-use sections). Written for API **2.31.0**; where an earlier version behaves differently, the text says so.

> The "Abbreviated response" blocks throughout this document are **shortened** examples: they show the main fields, not all of them. The complete, interactive documentation for each route (with a button to test every call) lives at `/docs` on the server itself.

This tutorial shows how to consume the REMObs API (PNBOIA/REMObs data) using JWT authentication. It documents the **REMObs reform 2.x API** (`/v2` surface).

The focus of this document is to cover the routes for:

- `common` - shared catalogs (variables, buoys)
- `moored` - moored buoys
- `glider` - underwater gliders
- `sailbuoy` - surface sailbuoys
- `argo` - ARGO floats
- `drifter` - surface drifters (SVP, with and without drogue)
- `drifting_spotter` - drifting Spotters of the SOFAR partnership (waves, wind, SST and track; `dados-integrais` only)
- `public` - PNBOIA moored stations for public maps (the only route without a token)

## Quick start (3 steps)

The API has **two different servers**: one for login (to get the token) and another for the data, unlike the old API, where everything lived at a single URL with `?token=`.

```bash
# 1) Log in on the authentication server -> receive an access_token (valid for ~1h)
curl -X POST "https://api-controle-usuarios.remobs.com.br/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "<username>", "password": "<password>"}'
# response: {"access_token": "<jwt>", "token_type": "bearer"}

# 2) Copy the access_token returned above.

# 3) First call to the data server, sending the token in the header:
curl -X GET "https://api-boias.remobs.com.br/v2/buoys" \
  -H "Authorization: Bearer <access_token>"
```

- **Authentication server (login):** `https://api-controle-usuarios.remobs.com.br`
- **Data server (REMObs API):** `https://api-boias.remobs.com.br`

> **Credentials:** the username and password are provided by the **REMObs team** (they are the same as the dashboard). If you do not yet have access, request it from the REMObs team.

## Conventions used in the examples

To shorten the `curl` commands in this tutorial, we assume two shell variables:

```bash
BASE="https://api-boias.remobs.com.br"   # data server
TOKEN="<your_jwt_token>"                                              # access_token from login
```

From here on the examples use `$BASE` and `$TOKEN`. Remember that **login is on a different server** (`https://api-controle-usuarios.remobs.com.br`), which `$BASE` does **not** cover.

## Quick glossary

| Term | Meaning |
|---|---|
| `short_name` | Identifier of the variable that you pass in `?variable=` (e.g., `wind_speed`). |
| `cf_standard_name` | Standard CF name (international convention) of the physical quantity. |
| `legacy_names` | Names of the columns used in the old API (e.g., `wspd1`): the bridge for migration. **It is a comma-separated string.** |
| `aggregate_flag` | QARTOD quality flag of the observation (1 = good … 9 = missing); see the **Data qualification with QARTOD** section for the full legend. |
| `qc_tests` | Integer that packs the result of each individual QARTOD test into 4-bit nibbles (see "Advanced" in the QARTOD section). |
| `data_source` | Label for the origin of the observation. Glider: `sbd_realtime`, `derived`. Sailbuoy: `iridium_email`, `derived`. |
| `wmo` | WMO identifier of an ARGO float. |
| `sensor_installation_id` | Identifies which physical sensor installation produced the value. |
| `registry_id` | Identifier of a glider/sailbuoy deployment. |
| `device_id` | Identifier of a drifter (the device number in OceanTrack). |

## Endpoint index

**Always use the `/v2` prefix**: it is what this tutorial covers and what you should use to build your integration; the routes are detailed in the **Routes** section. The genuinely **legacy** `/v1` (wide tables such as `bmobr_general`, `?token=` authentication) is **being deprecated and should not be used in new integrations**. Note: the **`/v1/reform/*` prefix is NOT legacy**. It is a **live alias identical** to `/v2/*` (the same implementation mounted twice; `/v1/reform` is kept for existing consumers and appears in Swagger under the same tags as `/v2`). If your code points to `/v1/reform/...`, it is not being deprecated; even so, new integrations should use `/v2`.

| Group | Route | Returns |
|---|---|---|
| variables | `GET /v2/variables` | Variable catalog (CF, units, `legacy_names`). |
| moored | `GET /v2/buoys` | Catalog of moored buoys (entry point of the `/moored/*` routes). |
| moored | `GET /v2/moored/variables` | Moored buoy variable catalog (`moored` + `shared` + `platform`). |
| moored | `GET /v2/moored/data` | All variables of a buoy within a window (recommended for ETL). |
| moored | `GET /v2/moored/timeseries` | Time series of a single variable. |
| moored | `GET /v2/moored/observations` | Raw observations (one, several, or **all** variables), paginated. |
| moored | `GET /v2/moored/latest` | Latest value of a variable per buoy. |
| moored | `GET /v2/moored/adcp` | ADCP profile (depth × time matrix). |
| moored | `GET /v2/moored/metadata` | Buoy technical sheet. |
| glider | `GET /v2/glider/registries` | Glider deployments. |
| glider | `GET /v2/glider/variables` | Glider variable catalog. |
| glider | `GET /v2/glider/data` | All variables of a deployment. |
| glider | `GET /v2/glider/observations` | Raw observations (one, several, or **all** variables), paginated. |
| glider | `GET /v2/glider/surfacings` | Real GPS fixes at each surfacing (the counterpart of `/sailbuoy/track`). |
| glider | `GET /v2/glider/surface-reports` | Report of each glider call, read from the SFMC surface dialog 1 to 2 min after the call: GPS, why it surfaced, aborts, errors and checks (`status` ok, aviso or alerta). |
| glider | `GET /v2/glider/metadata` | Deployment technical sheet. |
| sailbuoy | `GET /v2/sailbuoy/registries` | Sailbuoy deployments. |
| sailbuoy | `GET /v2/sailbuoy/variables` | Sailbuoy variable catalog. |
| sailbuoy | `GET /v2/sailbuoy/data` | All variables of a deployment. |
| sailbuoy | `GET /v2/sailbuoy/observations` | Raw observations (one, several, or **all** variables), paginated. |
| sailbuoy | `GET /v2/sailbuoy/track` | GPS track **of the vessel** (one row per fix). |
| sailbuoy | `GET /v2/sailbuoy/metadata` | Deployment technical sheet. |
| argo | `GET /v2/argo/floats` | ARGO float fleet. |
| argo | `GET /v2/argo/floats/{wmo}/trajectory` | Float drift trajectory. |
| argo | `GET /v2/argo/floats/{wmo}/profiles` | List of profiles (cycles). |
| argo | `GET /v2/argo/floats/{wmo}/profiles/{cycle}` | Depth-resolved CTD profile. |
| drifter | `GET /v2/drifter/registries` | Drifter fleet (device, IMEI/WMO, type, last position, and status). |
| drifter | `GET /v2/drifter/observations` | Trajectory of a drifter (position + SST per fix), paginated. |
| drifting_spotter | `GET /v2/drifting_spotter/registries` | Drifting Spotters of the SOFAR partnership (SOFAR id, launch, last position, status). **`dados-integrais` only.** |
| drifting_spotter | `GET /v2/drifting_spotter/observations` | Records of one drifting Spotter (waves, wind, SST, position), paginated. **`dados-integrais` only.** |
| drifting_spotter | `GET /v2/drifting_spotter/track` | Track of one drifting Spotter, one position per step (whole life by default). **`dados-integrais` only.** |
| public | `GET /public/moored/stations` | PNBOIA moored stations for public maps (position and state). **No token.** |

## Overview

The API is exposed on the data server (`$BASE`) under the public prefix `/v2`; the **login is on a different server** (`https://api-controle-usuarios.remobs.com.br`, see "Authentication with JWT").

The data server responds at `https://api-boias.remobs.com.br` (HTTPS). Any address change will be recorded in the API documentation repository. We recommend keeping the base URL configurable (environment variable or configuration file) so that a switch does not require a code change.

> **For now, do not use `dados.pnboia.org`.** That address still points to the old server, which runs an earlier version of the API and reads a different database. Its Swagger looks like this server's, but the responses are not the same, and the `/v2` data routes there (such as `/v2/moored/data`) respond `500`. Until the migration notice, always use `$BASE`.

> **Security:** tokens are short-lived (~1h). Do not store the token in code or in configuration files (see "Validity").

OpenAPI documentation:

```
https://api-boias.remobs.com.br/docs
```

In Swagger, you can:

- paste a Bearer JWT manually into the `Authorize` button
- test each route with "Try it out"
- download the raw specification at `/openapi.json` to generate clients (openapi-generator, swagger-codegen)

### Incremental migration (the old endpoints remain active)

For those who already consumed the original API (`?token=` authentication and wide tables such as `bmobr_general`, `axys_general`, with columns `wspd1`, `swvht1`, etc.): those old endpoints continue to respond normally on this same server, and their shutdown will be recorded in the API documentation repository.

## Authentication with JWT

To access the protected endpoints, the client must send the header:

```
Authorization: Bearer <your_jwt_token>
```

The legacy `?token=` query parameter is **not** accepted on the `/v2/*` routes.

### How to obtain the token

The JWT used by this API must be obtained from the authentication endpoint:

```
https://api-controle-usuarios.remobs.com.br/auth/login
```

> **Two important points:**
> - This route only accepts **`POST`**: you cannot test it by typing the URL in the browser. A `GET` (what the browser does in the address bar) responds with `405 Method Not Allowed`, which is **normal/expected**. Use `curl` (example below) or your own code.
> - It is **the same login as the dashboard**: when you sign in at `https://www.dashboard.remobs.com.br/` with username and password, the dashboard calls exactly this endpoint under the hood and stores the token. There is a single authentication service for both the dashboard and the API.

The login `POST` must send the credentials as JSON:

```json
{"username": "<username>", "password": "<password>"}
```

Example with `curl`:

```bash
curl -X 'POST' \
  'https://api-controle-usuarios.remobs.com.br/auth/login' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{"username": "<username>", "password": "<password>"}'
```

Response:

```json
{"access_token": "<jwt>", "token_type": "bearer"}
```

When the system prompts you, use the same username and password as the REMObs dashboard. (If you do not yet have access, request it from the REMObs team.)

### How to obtain the token via Swagger

In the `Swagger UI` at `https://api-boias.remobs.com.br/docs`:

1. click `Authorize`
2. paste the JWT into the `Value` field of the `HTTPBearer` block (without the `Bearer ` prefix: Swagger adds it automatically). The username and password do **not** go here: first obtain the token via `POST /auth/login` (see "How to obtain the token")
3. confirm with `Authorize` and close the modal
4. all subsequent "Try it out" calls will include the header automatically

### Validity

JWTs are short-lived (~1 hour). A `401 Unauthorized` response indicates an invalid or expired token; obtain a new one via `/auth/login` and try again.

> **Automation:** unlike the old `?token=` (static, which could be hardcoded), the JWT **must not be hardcoded** in the code or in a configuration file. An automated collector should `POST /auth/login` at the start of each run (or whenever it receives a `401`), keep the `access_token` in memory, send it in the header, and renew it within the ~1h window. The glider collector we already delivered does exactly this.

### Authorization by platform and by resource

Having a valid token (passing authentication) is **not** the same as having access to everything. Authorization is granular:

- **Permission by platform.** Each family requires a specific permission in the token: `/v2/moored` and `/v2/buoys` → `buoys:read`; `/v2/glider` → `glider:read`; `/v2/sailbuoy` → `sailbuoy:read`; `/v2/argo` → `argos:read` (since 2.20.1); `/v2/drifter` → `derivadores:read` (since 2.21.0); `/v2/drifting_spotter` → the `dados-integrais` profile (since 2.40.0). On the other hand, **`/v2/variables` only requires a valid token** (shared catalog), and **`/public/*` does not require a token**. ARGO and the drifters have no per-float or per-drifter scope. The REMObs team sets your user's permissions when it creates the account; a route your token may not read → **403**.
- **Scope by resource (ID).** A token can be limited to a subset of buoys/missions. Requesting a `buoy_id`/`registry_id` outside the allowed set → **403**. This is why step 2 of the "Recommended flow" says "discover the `buoy_id` the token can access": the list may be smaller than the full fleet.

> **Buoys with `open_data = FALSE` (restricted access).** Some buoys (e.g., the Navy's SIODOC prototype) are not public. For a **non-admin** token: on `/v2/moored/timeseries|observations|adcp|data|metadata`, a restricted buoy returns **403** (and a nonexistent buoy, **404**; these are distinct situations); whereas `/v2/buoys` and `/v2/moored/latest` simply **filter** those buoys out of the list (they "disappear" instead of erroring). Admins see everything. Exception (since 2.30.0): the CHM patio test benches (`buoy_id` 100 and up) also appear, on the same routes, for tokens with the `buoys:benches:read` permission (granted together with full-data access); every other restricted buoy stays restricted to the team.

## Data qualification with QARTOD

The qualification follows **QARTOD** (*Quality Assurance/Control of Real-Time Oceanographic Data*, an international standard from IOOS/NOAA), which indicates the quality condition of each measurement.

> **For most uses, the `aggregate_flag` field is enough** (1 = good). Note: **without the `max_flag` parameter, the response includes all levels** (including suspect = 3 and bad = 4), that is, the data is **not** pre-filtered by quality. To receive only what passed, filter with `max_flag` (see below).

Every observation **from the moored, glider, and sailbuoy platforms** carries two fields: `aggregate_flag` (a single integer summarizing the quality) and `qc_tests` (an integer that encodes the result of each individual test, detailed in the Advanced section below). **ARGO is the exception**: it arrives already qualified by the international program and uses the Argo QC scale (0-9) per field (`position_qc`, `date_qc`, `pressure_qc`, `temperature_qc`, `salinity_qc`), so QARTOD's `max_flag` and `qc_tests`/`aggregate_flag` do **not** apply to the `/v2/argo/*` routes.

The flags should be interpreted as follows:

| Flag | Short name | Definition |
|------|------------|-----------|
| `1` | Pass / Good | The data passed the critical real-time quality control tests and are considered suitable for use as preliminary data. |
| `2` | Not evaluated, unavailable, or unknown | The data has not been subjected to quality control tests, or there is no information available about its quality. |
| `3` | Questionable / Suspect | The data is considered suspect or of high interest to providers and users. This flag is applied to draw the attention of operators and analysts for additional evaluation. |
| `4` | Fail / Bad | The data failed one or more critical real-time quality control tests. If made available, it should be evident that it does not have acceptable quality for regular use. |
| `9` | Missing data | Used as a marker when the data is missing. |

The scale is monotonic: `max_flag=N` returns observations with `aggregate_flag ≤ N` (e.g., `max_flag=1` only PASS; `max_flag=3` includes PASS, not-evaluated, and suspect). Accepted by `/moored/timeseries`, `/moored/adcp`, `/glider/observations`, and `/sailbuoy/observations`. **`/moored/observations` does not accept `max_flag`**: filter on the `aggregate_flag` field of each row, or use `/moored/timeseries` if you need the filter applied on the server.

#### Advanced (optional): per-test detail (`qc_tests`)

The `qc_tests` field packs the result of each individual test into nibbles (4 bits) read from least to most significant:

```python
gross_range    =  qc_tests        & 0xF
spike          = (qc_tests >> 4)  & 0xF
flat_line      = (qc_tests >> 8)  & 0xF
rate_of_change = (qc_tests >> 12) & 0xF
missing        = (qc_tests >> 16) & 0xF
```

Each nibble follows the same scale as `aggregate_flag`. Nibbles for tests that did not run for that variable are `0` (not to be confused with NOT_EVALUATED).

> The five tests above are the single-series QARTOD tests and occupy bits 0-19. The field is a 64-bit integer and **new tests are added in higher nibbles** as they go into production (multivariate and neighbor tests already appear on some buoys, with values such as `0x20200011143`). A decoder that reads only the 5 documented nibbles remains correct for those tests, but silently ignores the others; if you are going to depend on this, iterate over all the nibbles instead of hardcoding five.

## How to use it in requests

Example with `curl`:

```bash
curl -X GET "$BASE/v2/buoys" -H "Authorization: Bearer $TOKEN"
```

Example with JavaScript:

```javascript
const response = await fetch(
  "https://api-boias.remobs.com.br/v2/moored/latest?variable=sea_surface_temperature",
  {
    headers: {
      Authorization: "Bearer <your_jwt_token>",
    },
  }
);

const data = await response.json();
console.log(data);
```

Example with Python (complete script: login, buoy list, CSV download, and reading with pandas):

```python
import requests
import pandas as pd

AUTH = "https://api-controle-usuarios.remobs.com.br/auth/login"
BASE = "https://api-boias.remobs.com.br"

# 1) Login: exchange username/password for a token (valid for ~1 h; if you get a 401, log in again)
login = requests.post(AUTH, json={"username": "YOUR_USERNAME", "password": "YOUR_PASSWORD"}, timeout=30)
login.raise_for_status()
headers = {"Authorization": f"Bearer {login.json()['access_token']}"}

# 2) Buoys your user can access (the identifier is the "id" field)
buoys = requests.get(f"{BASE}/v2/buoys", headers=headers, timeout=60)
buoys.raise_for_status()
for b in buoys.json():
    print(b["id"], b["name"], b["status"])

# 3) Data for one buoy over a window, as wide CSV
r = requests.get(
    f"{BASE}/v2/moored/data",
    params={"buoy_id": 43, "start_date": "2026-08-01", "end_date": "2026-08-10",
            "response_type": "csv_wide"},
    headers=headers,
    timeout=300,
)
r.raise_for_status()
print("Resolution:", r.headers.get("X-Data-Resolution"))  # integral or synoptic
print("Periods:", r.headers.get("X-Data-Periods"))  # public or all
with open("buoy43.csv", "wb") as f:  # binary: preserves the original line endings
    f.write(r.content)

# 4) Reading: the file starts with a metadata block commented out with '#'
df = pd.read_csv("buoy43.csv", comment="#", parse_dates=["date_time"])
print(df.head())
```

> Save the CSV in **binary** mode (`"wb"` + `r.content`), not in text mode with `r.text`: the data lines end in `\r\n` and, on Windows, text mode converts them into `\r\r\n`, which makes Excel show a blank line between each record.

## Routes

### Variables

The variable catalog is shared across all platforms.

#### List variables

**Route:** `GET /v2/variables`

**What it does:** returns the catalog of physical variables (CF names, units, scope).

**Query parameters:**

- `scope`: filters by scope, one of `moored`, `glider`, `sailbuoy`, `shared`, or `platform`. Omit for all.

> **Note: `scope` is an exact filter.** `?scope=moored` returns **only** the variables with
> `scope='moored'`; it does not include the `shared` or the `platform` ones. For "everything usable on this
> platform", use the per-platform catalogs: `/v2/moored/variables`, `/v2/glider/variables`,
> or `/v2/sailbuoy/variables`. Each one already returns its own scope **+ `shared` + `platform`**.
>
> The **`platform`** scope gathers the housekeeping telemetry common to all platforms,
> including **`sensor_latitude` / `sensor_longitude`**, the platform's own GPS fix at each
> transmission (see *[Per-instant position](#per-instant-position-sensor_latitude--sensor_longitude)*),
> as well as `battery_voltage`, `panel_voltage`, `supply_voltage`, `battery_power`,
> `datalogger_temperature`, `platform_internal_humidity`, `gps_speed`, `gps_heading`, `gps_height`,
> `gps_fix_status`, `watch_circle_status`, `water_intrusion_voltage`, `instrument_node_current`,
> `iridium_terminal_cnr`, `message_id`. These are 17 variables, served normally by `/data`,
> `/timeseries`, `/observations`, and `/latest`.

**Example:**

```bash
curl -X GET "$BASE/v2/variables?scope=moored" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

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

**When to use:**

- to discover the `short_name` values accepted by the `/timeseries`, `/observations`, `/latest` endpoints
- to map legacy columns (`legacy_names`) to the new `short_name`
- to check `units` and `cf_standard_name` before plotting

### Mapping old columns → `short_name`

For those coming from the old API, this table maps the columns of the wide tables (`bmobr_general`, `axys_general`, etc.) to the new `short_name`. The **complete** list of old names for each variable is always in the `legacy_names` field of `GET /v2/variables` (a comma-separated string; split on `,`, don't iterate character by character).

| `short_name` (new) | Old columns (examples from `legacy_names`) | Unit |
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
| `sea_water_speed` | `cspd1 … cspd25` (ADCP profile) | `m/s` |
| `direction_of_sea_water_velocity` | `cdir1 … cdir25` (ADCP profile) | `°` |
| `solar_radiation` | `srad, srad1, srad_licor` | `W/m²` |

> The ADCP currents (old `cspd1…cspd25` / `cdir1…cdir25` columns) are no longer indexed columns and become observations with `depth_m` per cell (see `GET /v2/moored/adcp`).

### Moored (moored buoys)

The following routes cover the buoy catalog and the data from moored buoys.

#### Available variables (moored)

**Route:** `GET /v2/moored/variables`. It is the same catalog as `GET /v2/variables` (see "Variables"),
already pre-filtered to `scope IN ('moored', 'shared', 'platform')`, with `legacy_names`. It does not require the
`scope` parameter.

Prefer this route over `GET /v2/variables?scope=moored`: that one is an **exact** filter on the
`scope` column and returns only the `moored` variables, leaving out the `shared` ones (wind, air
temperature, waves…) and the `platform` ones (GPS position, batteries…).

#### Per-instant position (`sensor_latitude` / `sensor_longitude`)

The `station` block of the `/moored/*` responses (and `latitude`/`longitude` in `/v2/buoys`) carries the
**reference position of the station**, set by one rule: at mooring it is the **planned point**; once the buoy has
**3 days of data** at the site it moves, once, to the **measured centre of its orbit** (the mooring weight, the
same point that `measured_positions` reports with `source: "gps_orbit"`, see the metadata route); after that it
stays **fixed until the mooring ends**. It does **not** vary with the queried window: it serves to identify the
station and place it on the map.

The **position at each instant** (the buoy's own GPS fix at each transmission, with the
micro-variations of the *watch circle*) is available as two ordinary catalog variables:

| `short_name` | `legacy_names` (old API columns) | Unit |
|---|---|---|
| `sensor_latitude` | `latitude1, latitude, latitude_gps, m_lat, dl_lat, ap_lat` | ° |
| `sensor_longitude` | `longitude1, longitude, longitude_gps, m_lon, dl_long, ap_long` | ° |

```bash
# position time series
curl -X GET "$BASE/v2/moored/timeseries?buoy_id=43&variable=sensor_latitude&start_date=2026-08-05&end_date=2026-08-06" -H "Authorization: Bearer $TOKEN"

# last known position of the whole active fleet
curl -X GET "$BASE/v2/moored/latest?variable=sensor_latitude" -H "Authorization: Bearer $TOKEN"
```

```json
[
  {"date_time": "2026-08-05 00:00:00", "value": -22.2404, "variable_units": "°", "aggregate_flag": 1},
  {"date_time": "2026-08-05 01:00:00", "value": -22.2418, "variable_units": "°", "aggregate_flag": 1},
  {"date_time": "2026-08-05 02:00:00", "value": -22.2428, "variable_units": "°", "aggregate_flag": 1}
]
```

They also appear in `/v2/moored/data` (like any other variable, with the series of the datalogger that
produced the fix) and in `/v2/moored/observations`.

> The difference between the registered station position and the instantaneous GPS is the **actual mooring
> excursion**, and it should stay within the `watch_circle_distance` published in `/v2/buoys` (geofence
> radius, in meters). E.g., buoy 37: station registered at −22.2407 / −39.5835; mean GPS over the
> last 30 days at −22.2448 / −39.5837; `watch_circle_distance` = 2000 m.

#### List buoys

**Route:** `GET /v2/buoys`

**What it does:** returns the registry of moored buoys (id, name, type, position, status, program).

**Query parameters:**

- `status`: `true` returns only active buoys; omit for all
- `buoy_type`: filters by type, one of `BMOBR`, `AXYS`, `AXYS_260`, `TRIAXYS`, `SPOTTER`, `CRIOSFERA`

**Example:**

```bash
curl -X GET "$BASE/v2/buoys?status=true" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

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

**When to use:**

- to discover the buoy identifiers before querying data
- to build the marker layer of the dashboard
- to find out which buoys already have a registered WMO number (ready for `response_type=bufr` / GTS)

> The `/buoys` catalog names the identifier as **`id`**; that same value is what you pass as the **`buoy_id`** parameter in the `/moored/*` routes.
>
> `wmo_number` is the buoy's WMO identifier (BUFR descriptor `0 01 087`), present **only** when registered; buoys without this number do not generate BUFR (`422`). Combine it with `?status=true` to see, at any time, which active buoys are ready for the GTS.
>
> `project` is the station's program, `PNBOIA` or `REMOBS` (since 2.31.0). Series of `PNBOIA` stations are integral for any caller; `REMOBS` ones only with the `buoys:integral:read` permission (see "Data resolution: integral × synoptic"). The field is absent when the station has no registered program.
>
> `watch_circle_distance` is the radius of the buoy's *watch circle* (geofence, the drift alarm), in meters, around the station's reference position; the dashboard uses it to draw the mooring circle.
>
> In the public view (`X-Data-Periods: public`), `last_date_time` is the time of the last data **from a public period**: for a station that is now in another mode (e.g. `MANUTENCAO`), it is the end of its last `FUNDEADA`/`DERIVA` period, or empty if it never had one. See "Public and internal periods".

#### Data window (all variables)

**Route:** `GET /v2/moored/data`

**What it does:** returns all variables of a buoy within a window, indexed by `short_name` (CF `timeSeries` format). It automatically merges consecutive records of the same physical sensor into continuous series.

**Query parameters:**

- `buoy_id` (required): buoy ID
- `start_date`: start date, UTC (accepted forms in "Important notes"; default: `now − 10 days`, counted from now even when `end_date` is in the past: send both dates)
- `end_date`: end date in ISO 8601 (default: `now`)
- `variables`: comma-separated list of `short_name` (filters a subset; default: all)
- `register_id` (optional): restricts to a specific deployment; by default the response covers **all** deployments within the window and merges consecutive deployments of the same physical sensor into a continuous series. In the public view, a `register_id` of a period outside it returns `404`, the same as one that does not exist (see "Public and internal periods")
- `response_type`: `json` (default), `csv_wide`, `netcdf`, `html`, or **`bufr`** (WMO BUFR FM-94 message for insertion into the GTS/WIS; see the note below)
- `synoptic` (optional): if `true`, subsamples the series to the WMO **main synoptic hours** (00/06/12/18 UTC, one record every 6 hours; up to 2.31.0 it was every 3 hours), selecting the observation closest to each hour (±30 min), stamped with the nominal hour
- `max_days` (optional): sets the **window cap**, from `1` to **7305 days** (~20 years); default `365`. It is a ceiling on the window span: it can both widen it (e.g., `max_days=4000` to download the entire history) and reduce it, **not** only widen it.

> **`response_type=bufr` (GTS/WIS2).** Generates a **WMO BUFR FM-94 message, template `3 15 008`** (moored buoy) with a single instant of the buoy: the most recent one with data that passed QARTOD (flag 1/PASS) or was flagged suspect (flag 3/SUSPECT); values that failed (flag 4/FAIL) or were not evaluated (flag 2) are encoded as missing, because the template has no field for the flag (SUSPECT values go out since 2.37.1; before, PASS only). The position is the mooring's reference position, so the message only uses FUNDEADA periods (since 2.37.2; a buoy adrift produces no BUFR), and the station name, limited to 20 characters, loses the hull code and the platform type when it does not fit (`METOCEAN MINUANO - AX39` goes out as `METOCEAN MINUANO`). On **PNBOIA** stations the message is **hourly** (the reading closest to each hour, ±30 min, stamped on the hour); on the others it is **synoptic** (00/06/12/18 UTC), as before. The `X-Data-Resolution` header says `hourly` or `synoptic`. Since 2.37.0 each group of quantities comes from **one reference sensor**: the Gill (Maximet, Metpak, WS60) for wind, pressure, temperature and humidity, never the RM Young when a Gill exists, and the Triaxys G3 before the SBG for waves. The message carries the sensor heights above the water, the SST depth, the 10-minute wind mean (the gust is the highest 3-s mean in those 10 minutes), the maximum wave height, the spread and the duration of the wave record, and the type of buoy (`0 02 149`); the Spotter's wind, estimated from the wave spectrum, goes out without a height or period. Blocks the buoy does not measure go out absent. The buoy is identified by descriptor `0 01 087` (the WMO number, also exposed in `/v2/buoys`); a buoy without a WMO number returns `422`. Example: `GET /v2/moored/data?buoy_id=45&response_type=bufr`.

> The default window is **10 days** (without dates) and the default limit per request is **365 days** (adjustable via `max_days`). When the window exceeds the limit, it is clipped **keeping the most recent edge** (`start_date` becomes `end_date − limit`), that is, it returns the **most recent** data, not an empty interval. To download the full history in one go, use **`max_days`** (up to 7305 days); the response is *streamed* in the `csv_wide` and `json` formats (`netcdf` and `html` are **not**: they build the whole file in memory before responding, so avoid very long windows in those two formats), so even the heaviest buoys (~1.5 million observations) are downloaded without blowing up the server's memory.

> **QC flags in NetCDF (v2.28.0).** On all three platforms (`/moored/data`, `/glider/data` and `/sailbuoy/data`), each data variable in the `netcdf` file comes with an ancillary variable `<variable>_qc` (8-bit integer, same dimensions), referenced by the `ancillary_variables` attribute. It carries the same QARTOD aggregate flag that `csv_wide` puts in the `flag_<column>` column, with the CF attributes `flag_values = 1, 2, 3, 4, 9` and `flag_meanings = pass not_evaluated suspect fail missing`. An instant with no observation gets `9`; an observation not yet QC'd gets `2`. Before this version the NetCDF carried values only. Browsers can now also read the `Content-Disposition` header (the file name) on cross-origin requests, such as the dashboard's.

> **Canonical variable and `value`.** In default mode, `/data` (and `/timeseries`) **remaps** the source variable to the concept variable (e.g., `corrected_wind_speed` → `wind_speed`); `/timeseries` reports `canonical: true/false` per row. Because of this, `/data` applies **shadow-exclusion**: when the canonical mapping already covers a concept via one installation, the source variable from another install for the same concept is discarded. It "disappears" from `/data`, but remains accessible in `/observations`. Passing `sensor_installation_id` bypasses the remapping. (Glider and sailbuoy do **not** have a canonical layer.) The **`value` field is always `COALESCE(adjusted_value, value)`**: `/moored/data` and `/sailbuoy/data` expose **only `value`** (already coalesced); to obtain the `raw_value`/`adjusted_value` separately, use `/observations` (always returns all three) or `/timeseries` with `include_adjusted=true`.

**Example:**

```bash
curl -X GET "$BASE/v2/moored/data?buoy_id=43&start_date=2026-08-01&end_date=2026-08-10" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response (json):**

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

> The series `metadata` may also include `depth_m` and `serial_number` (when applicable); each `values` item may include `depth_m`, `latitude`, `longitude`, and `data_source` in addition to the fields above.

**When to use:**

- to download everything a buoy measured in a window with a single request
- to generate `.nc` files (CF-compliant) or wide `.csv` spreadsheets
- as input for a dashboard that renders several series side by side

#### Time series of a single variable

**Route:** `GET /v2/moored/timeseries`

**What it does:** returns a time series of a single variable for a buoy, in a flat list format (one row per observation).

**Query parameters:**

- `buoy_id` (required): buoy ID
- `variable` (required): `short_name` of the variable
- `start_date`: UTC, accepted forms in "Important notes" (default: `now − 10 days`, counted from now even when `end_date` is in the past)
- `end_date`: ISO 8601 (default: `now`)
- `depth`: filters for a specific depth (m), useful for ADCP bins
- `limit`: maximum number of rows (`1`-`10000`; no default, so it returns the whole window). A value **above 10000 is rejected with `422`** (it is not silently clamped).
- `order`: `asc` (default) or `desc`
- `include_adjusted`: `true` to receive `raw_value` and `adjusted_value` along with `value`
- `max_flag`: discards rows with `aggregate_flag` above the value
- `sensor_installation_id`: restricts to a specific installation
- `by_sensor` (since 2.36.0): `true` returns one series per sensor, across every mooring of the station in the window, instead of the station series (one reference sensor per mooring). Each row carries `sensor_id`, `sensor_name` and `sensor_index` (1 for the first unit of that model on the mooring, 2 for a second one, by depth then height); split the series by `sensor_id` and `sensor_index`. Each installation reads the variable the canonical mapping names for that quantity (the one corrected by the sensor itself, such as `mean_corrected_wind_speed` on the Gill Maximet), or the requested variable when there is no mapping. Ignored when `sensor_installation_id` is given.
- `synoptic`: `true` subsamples at the synoptic hours (see "Data resolution: integral × synoptic"); with `by_sensor=true`, one record per synoptic hour for each sensor
- `max_days` (optional): window cap `1`-`7305` days (default `365`), see `/moored/data`
- `response_type`: `json` (default), `csv`, or `html`

**Example:**

```bash
curl -X GET "$BASE/v2/moored/timeseries?buoy_id=43&variable=sea_surface_temperature&start_date=2026-08-01&end_date=2026-08-10" -H "Authorization: Bearer $TOKEN"
```

Station 37's whole wave-direction record, synoptic, one sensor per series:

```bash
curl -X GET "$BASE/v2/moored/timeseries?buoy_id=37&variable=wave_from_direction&start_date=2023-01-01&end_date=2026-11-23&max_days=1500&by_sensor=true&synoptic=true" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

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

#### Raw observations (paginated)

**Route:** `GET /v2/moored/observations`

**What it does:** returns raw observations of **one, several, or all** variables, with full provenance per row (`sensor_installation_id`, `raw_value`, `adjusted_value`, `value`, `depth`, `variable_id`).

**Query parameters:**

- `buoy_id` (required)
- `variable` (**optional**): one `short_name`, or several separated by commas. **Omit it to receive all variables.** Unknown names return `404` listing **all** the invalid ones at once
- `start_date`: default `now − 10 days`
- `end_date`: default `now`
- `sensor_installation_id`, `depth`: optional filters
- `limit`: default `1000`, maximum `10000`
- `offset`: default `0`
- `order`: `asc` (default) or `desc`
- `max_days` (optional): window cap `1`-`7305` days (default `365`), see `/moored/data`
- `response_type`: `json` (default), `csv`, or `html`

**Example:**

```bash
curl -X GET "$BASE/v2/moored/observations?buoy_id=43&variable=wind_speed&limit=100" -H "Authorization: Bearer $TOKEN"

# several variables in one call
curl -X GET "$BASE/v2/moored/observations?buoy_id=43&variable=wind_speed,air_temperature,sig_wave_height" -H "Authorization: Bearer $TOKEN"

# ALL of the buoy's variables in the window (omitting the parameter)
curl -X GET "$BASE/v2/moored/observations?buoy_id=43&start_date=2026-08-01&end_date=2026-08-02" -H "Authorization: Bearer $TOKEN"
```

> The ordering is **total and deterministic** (`date_time`, then variable, sensor installation, and depth), so that `limit`/`offset` walk through the pages without repeating or skipping rows. This matters for buoys with an ADCP, where dozens of cells share the same instant.

**Abbreviated response:**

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

**When to use:**

- when you need the `raw_value` (before the height correction or true-north correction)
- to reproduce your own ETL pipeline
- to audit a specific row via `sensor_installation_id`

#### Latest value per buoy

**Route:** `GET /v2/moored/latest`

**What it does:** returns the latest value of a variable for each active buoy. Useful for real-time maps and dashboards.

**Query parameters:**

- `variable` (required): `short_name`
- `max_age_hours`: maximum age of the most recent observation (default `48`, range `1`-`720`)

**Example:**

```bash
curl -X GET "$BASE/v2/moored/latest?variable=sea_surface_temperature" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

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

> The `depth` field appears populated when the variable has an associated depth (e.g., ADCP bins); for surface variables it comes as `null`.

**When to use:**

- to feed map markers colored by the most recent value
- as a heartbeat of the active buoys

> This endpoint is per **fleet**: it takes `variable` (+ `max_age_hours`) and returns the latest observation of **all** allowed buoys; it does not take `buoy_id`. For the latest value of **one** specific buoy, use `/moored/timeseries?buoy_id=...&variable=...&order=desc&limit=1`.

#### ADCP profile (depth × time matrix)

**Route:** `GET /v2/moored/adcp`

**What it does:** returns ADCP observations pivoted into a `(depth × time)` matrix, ready for a `Heatmap` or Hovmöller diagram.

**Query parameters:**

- `buoy_id` (required)
- `variable`: `short_name` of the ADCP variable (default: `sea_water_speed`)
- `start_date`: default `now − 10 days`
- `end_date`: default `now`
- `max_flag`: optional filter
- `max_days` (optional): window cap `1`-`7305` days (default `365`), see `/moored/data`

**Example:** (the example uses `buoy_id=43`, a buoy that carries an ADCP; not every buoy has the sensor, so confirm in `/moored/metadata` first)

```bash
curl -X GET "$BASE/v2/moored/adcp?buoy_id=43&variable=sea_water_speed" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

```json
{
  "times":  ["2026-05-20T00:00:00", "2026-05-20T01:00:00"],
  "depths": [4.5, 8.0, 11.5],
  "z":      [[0.31, 0.29], [0.28, 0.27], [0.25, 0.24]]
}
```

`z[i][j]` is the value at `depths[i]`, `times[j]`. Cells without an observation appear as `null`. The matrix is always rectangular.

#### Rich buoy metadata

**Route:** `GET /v2/moored/metadata`

**What it does:** returns complete metadata of a buoy in a single document: station identity, hull (hull number/manufacturer/model/diameter/weight), parameters actually measured (flat list and grouped per sensor), operating history by period with the sensor configuration in each period, and the QARTOD flag legend.

This route is **not** restricted to the public periods: `operating_history` always lists **every** period of the station (including `LANCAMENTO`, `MANUTENCAO`, `GAP`, etc.), as its deployment history. Only the data routes apply the public view (see "Public and internal periods").

**Query parameters:**

- `buoy_id` (required)
- `register_id` (optional): id of a mooring period (exposed in `operating_history[].register_id`). When given, the document describes **that period**: `station` (the period's mode, position, depth, dates), `hull` (that period's hull, since hulls rotate between stations), the `name` (the period register's name, e.g. "METOCEAN FOZ DO AMAZONAS - BM01") and the parameters (flat and per sensor) are scoped to that period. Without `register_id`, the response is the current snapshot + historical union (original behavior).
- `response_type`: `json` (default, structured) or `txt` (download `.txt`)

`hull.hull_number` (since 2.39.0) is the hull's number ("AX26", "BM03", "SPOT-30404R"). Since 07/12/2026 station names no longer end in the hull code (station 37 is METOCEAN BC2); each period's hull stays in the period name (`operating_history[].name`).

**Example:**

```bash
curl -X GET "$BASE/v2/moored/metadata?buoy_id=43" -H "Authorization: Bearer $TOKEN"
# document for one specific (previous) mooring period:
curl -X GET "$BASE/v2/moored/metadata?buoy_id=43&register_id=424" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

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

> **Position of each period (v2.27.0; `gps_orbit` since 2026-11-08).** Each `operating_history` item carries
> `latitude`/`longitude` (the period's registered position: planned, or the station's measured centre once the rule
> in "Per-instant position" applied) and `measured_positions`, the **measured** position of the mooring per stable
> stretch (a mooring that jumped has more than one stretch). `source` says how each point was obtained:
>
> | `source` | Meaning |
> |---|---|
> | `gps_orbit` | **Measured.** The mooring weight: the centre of the circle the buoy describes around it, from a robust circle fit of the stretch's GPS fixes. The usual case (101 of the 136 stretches with GPS on 2026-11-08). |
> | `gps` | **Measured.** Robust median of the stretch's GPS fixes, used when the circle fit is not reliable (irregular orbit or few fixes). The median leans to the side the current pushes the buoy. |
> | `planned_verified` | Not measured (no GPS in the stretch): planned position, checked. |
> | `planned_launch_fix` | Not measured: position recorded at the launch. |
> | `planned_unverified` | Not measured: planned position, not checked. |
>
> **Treat `gps_orbit` and `gps` alike as measured positions** (until 2026-11-08 every measured stretch was `gps`;
> code that filters `source == "gps"` must also accept `gps_orbit`) and read any value you do not know as not
> measured. With a GPS source, `n_fixes` is how many fixes went in and `r50_m`/`r95_m` are the radii around the
> point holding 50% and 95% of them; with `gps_orbit` the fixes lie on the circle, so those radii give the size of
> the orbit (how far the buoy swings from the weight, about 1.2 km at station 43), not the error of the centre.
> `uncertainty_m` repeats `r95_m` for the GPS sources and, for `planned_launch_fix`/`planned_verified`, is the
> estimated error when known. The list is empty for periods other than `FUNDEADA` and for a recent mooring until the
> next computation. Use it to compare a station's moorings, e.g. to judge whether they can be treated as a single
> site. The `.txt` rendering is unchanged.

> **Start and end with the time (v2.34.0).** Each `operating_history` item also carries `start_datetime` and
> `end_datetime` (UTC, `YYYY-MM-DD HH:MM:SS`): `start_date` and `end_date` hold the day only, and a launch at 21:00 or
> a mooring at 12:30 does not start at midnight. `end_datetime` is `null` for the ongoing period.

> **Antenna of each period (v2.33.0).** Each `operating_history` item carries `antenna_id`, the satellite antenna
> that transmitted during that period. The antenna goes with the hull, so an earlier mooring may have a different one;
> the `antenna_id` of `GET /v2/buoys` is always the current configuration's. It is `null` for periods whose antenna
> was not recorded (most older periods).

> **Parameters grouped per sensor (v2.11.x).** `parameters_by_sensor` lists,
> for each sensor, the variables it produces in the **current configuration** (the
> record with `current_configuration=true`); same-named sensors from previous moorings/
> hulls are never mixed into the grouping. A variable measured by
> more than one sensor (e.g., `air_pressure` from the Maximet and from the standalone
> Vaisala barometer) appears under **each** of them; the flat list `parameters`
> remains the historical union of the station, without duplicates. In the
> `.txt` rendering the Parâmetros section uses this grouping, and the per-period sensor
> configuration is printed only for `FUNDEADA` periods.

> **Profile sensors (ADCP).** In the database, each ADCP cell is a separate
> installation (same sensor and `cell_size_m`, distinct depth). The endpoint
> **groups the cells into a single entry** per sensor: `n_cells` becomes the
> number of cells and the geometry is summarized by `cell_depth_min_m` /
> `cell_depth_max_m` (range) plus the complete, ordered list in `cell_depths_m`.
> For a summarized ADCP, `depth_m` is absent (use the range). Point sensors
> (anemometer, barometer, etc.) remain as one entry each, with `height_m`
> or `depth_m`.

> **Same sensor at several positions (since 2.38.0).** When a period has the
> same sensor (model and serial number) installed at more than one height or
> depth, such as the three temperature sensors on a Spotter's mooring line, it
> becomes **a single entry**, with the positions in `depths_m` / `heights_m`
> (and `depth_m` / `height_m` absent). These lists hold only the positions that
> **sent data in the period**; those installed but silent go to
> `depths_without_data_m` / `heights_without_data_m`. `has_data` tells whether
> the sensor sent at least one usable value (flag 1 to 3) in the period; on a
> single-position sensor, `has_data: false` marks a silent sensor. A position
> that never sent data in any period of the station is not listed. In a period
> with no data at all, the list comes out as registered, without these marks.
> Example (station 41, Spotter Pecém, period 2025-04-06 to 2025-06-10):
> `{"sensor": "SOFAR Temperature Sensor", "depths_m": [1.0, 10.0], "depths_without_data_m": [20.0], "has_data": true}`.

**When to use:**

- to generate the buoy's technical sheet (report, dashboard popup, offline download)
- to audit the sensor configuration across deployments

### Glider

The following routes cover glider data.

#### List registries (deployments)

**Route:** `GET /v2/glider/registries`

**What it does:** lists the glider registries (deployments), one per `(glider_id, deployment)`.

**Query parameters:**

- `glider_id`: filters by glider identifier
- `active_only`: `true` to return only `is_active = TRUE`

Each registry brings, in addition to the deployment fields, the **physical identity of the unit** from `glider.equipment`: `glider_serial` (e.g., `unit_1094`) and `model` (e.g., `TELEDYNE - SLOCUM G3`). Both are optional (omitted when null). Available from `2.4.0`.

**Example:**

```bash
curl -X GET "$BASE/v2/glider/registries" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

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

**When to use:**

- to discover the `registry_id` before querying `/glider/data` or `/glider/observations`

#### Available variables (glider)

**Route:** `GET /v2/glider/variables`. It is the same catalog as `GET /v2/variables` (see "Variables"), already pre-filtered to `scope IN ('glider', 'shared', 'platform')`. Deltas: it does not require the `scope` parameter and does not include `legacy_names` (no legacy-column equivalence for glider).

#### Data window (all variables)

**Route:** `GET /v2/glider/data`

**What it does:** returns all variables of a glider deployment within a window, indexed by `short_name` (CF `trajectoryProfile` format). Each value carries `latitude`, `longitude`, and `depth` because the glider moves both horizontally and vertically.

**Query parameters:**

- `registry_id` (required)
- `start_date`: default `end_date − 1 day` (note: glider uses **1 day**, not 10)
- `end_date`: default `now`
- `variables`: comma-separated list of `short_name` (default: all)
- `max_days` (optional): window cap `1`-`7305` days (default `365`), see `/moored/data`
- `response_type`: `json` (default), `csv_wide`, `netcdf`, or `html`

> **Whole mission (v2.29.0).** `csv_wide` and `json` are *streamed* and `netcdf` is built from arrays, as in `/moored/data`, so requesting a whole mission (with `max_days` above 365 if needed) does not weigh on the server. The files' content did not change.

**Example:**

```bash
curl -X GET "$BASE/v2/glider/data?registry_id=4&start_date=2026-06-25&end_date=2026-06-26" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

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

> As in moored/sailbuoy, the response includes a top-level `period` block (`start`/`end`) with the window actually queried, and the complete `registry` (`current_mission`, `current_deployment_region`, `start_date`, `end_date`).

**When to use:**

- to reconstruct vertical profiles and the glider's full trajectory
- to generate CF-compliant `.nc` files

#### Raw observations (paginated)

**Route:** `GET /v2/glider/observations`

**What it does:** returns raw observations of a variable for a deployment, paginated.

**Query parameters:**

- `registry_id` (required)
- `variable` (**optional**): one `short_name`, or several separated by commas. **Omit it to receive all variables.** Unknown names return `404` listing **all** the invalid ones at once
- `start_date`, `end_date`: optional, with **no default window and no `max_days`**; if you omit the dates, it returns from the start of the deployment, controlled only by `limit`/`offset`
- `min_depth`, `max_depth`: vertical filters
- `max_flag`: quality filter
- `data_source`: origin label; for the glider the actual values are `sbd_realtime` and `derived`
- `limit`: default `1000`, maximum `10000`
- `offset`: default `0`
- `order`: `asc` (default) or `desc`
- `response_type`: `json` (default), `csv`, or `html`

**Example:**

```bash
curl -X GET "$BASE/v2/glider/observations?registry_id=4&variable=sea_water_temperature&max_depth=100" -H "Authorization: Bearer $TOKEN"

# several variables in one call
curl -X GET "$BASE/v2/glider/observations?registry_id=4&variable=sea_water_temperature,sea_water_practical_salinity" -H "Authorization: Bearer $TOKEN"

# ALL variables (omitting the parameter)
curl -X GET "$BASE/v2/glider/observations?registry_id=4&limit=5000" -H "Authorization: Bearer $TOKEN"
```

> **Glider position.** Unlike the sailbuoy, the glider has **no** position divergence between sensors: the ETL interpolates **a single trajectory** (`m_lat`/`m_lon` from the engineering series, nearest neighbor with a 5-min cap) and applies it to **all** observations at the same instant. For the **real** GPS fixes (acquired at the surface, without *dead reckoning*), use `/v2/glider/surfacings`, which is the glider's counterpart of `/v2/sailbuoy/track`.

> Each row (`GliderObservationRow`) carries `date_time`, `value`, `depth`, `latitude`, `longitude`, `data_source`, **`variable_id`**, `variable_short_name`, `variable_units`, `aggregate_flag`, and `qc_tests`.
>
> **`variable_id` (since 2.20.0).** The variable's `id` in the catalog (`/v2/variables`), the same identifier already exposed by `/v2/moored/observations`. Use it as the stable key when joining observations against the catalog: `variable_short_name` is a display name and can be renamed, the `id` cannot. All three platforms now expose the field at the same position in the row.

#### Rich deployment metadata

**Route:** `GET /v2/glider/metadata`

**What it does:** returns complete metadata of a glider deployment: unit identity (glider_id, serial, model, mission, region, dates, status), measured scientific parameters, sensor configuration in the period (with `serial_number` and `calibration_date`), and the QARTOD flag legend. In `station`, `last_date_time` is the time of the last observation of **this** deployment (UTC, `YYYY-MM-DD HH:MM:SS`).

**Query parameters:**

- `registry_id` (required)
- `response_type`: `json` (default) or `txt`

**Example:**

```bash
curl -X GET "$BASE/v2/glider/metadata?registry_id=4" -H "Authorization: Bearer $TOKEN"
```

**When to use:**

- to generate the deployment's technical sheet
- to check the serial numbers and calibration dates of the sensors

### Sailbuoy

Sailbuoy is a surface platform, so there are no depth filters; each value carries only `latitude`/`longitude`.

#### List registries (deployments)

**Route:** `GET /v2/sailbuoy/registries`

**What it does:** lists the sailbuoy registries (deployments).

**Query parameters:**

- `sailbuoy_unit`: filters by unit (e.g., `SB2432`)
- `active_only`: `true` returns only registries with `end_date IS NULL`

**Example:**

```bash
curl -X GET "$BASE/v2/sailbuoy/registries?active_only=true" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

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

> Note the asymmetry: the glider returns the identifier as `registry_id`, but the sailbuoy returns it as **`id`**. In both cases, that value is what you pass as the `registry_id` parameter in the `/data` and `/observations` routes.

#### Available variables (sailbuoy)

**Route:** `GET /v2/sailbuoy/variables`. It is the same catalog as `GET /v2/variables` (see "Variables"), already pre-filtered to `scope IN ('sailbuoy', 'shared', 'platform')`. Deltas: it does not require the `scope` parameter and does not include `legacy_names`.

#### Data window (all variables)

**Route:** `GET /v2/sailbuoy/data`

**What it does:** returns all variables of a sailbuoy deployment (CF `trajectory` format). Each value carries `latitude` and `longitude`.

> **The Sailbuoy's two GPS receivers: why the position can differ at the same `date_time`.**
> The Sailbuoy carries two independent computers, each with **its own GPS receiver** and
> its own Iridium modem:
>
> | Component | Associated sensors | Cadence |
> |---|---|---|
> | `Sailbuoy Autopilot Computer` | autopilot navigation/sail telemetry | **variable**: adjusted from shore for piloting (30/15/10/5 min observed) |
> | `Sailbuoy Datalogger Computer` | **all scientific sensors** (CT, anemometer, fluorometer, ADCP, wave sensor) | stable, 15 min |
>
> Each observation carries the fix from that computer. Both stamp the nominal minute from their own
> RTC, but the **actual instant of the fix** differs by the signal acquisition time, published as the
> variable `time_to_gps_fix`. While one receiver is searching for satellites, the vehicle keeps sailing. Therefore:
>
> ```
> distance between the two positions  ≈  platform_speed × Δ(time_to_gps_fix)
> ```
>
> This is not an inconsistency: they are two honest position measurements at slightly
> different instants, bounded by the vehicle's speed (~0.65 m/s). Over the entire registry 15 mission
> the divergence has a median of **3 m** and a maximum of **52 m**.
>
> **Which one to use:** the one attached to the observation you are consuming, since it is the correct
> position *of that measurement*. If you need **a single** trajectory for the vessel, use the
> **Datalogger** one: it is the stream of all the scientific sensors and the one with a stable cadence. In
> the `csv_wide` and `netcdf` formats, where the row has a single `latitude`/`longitude`, the API already
> picks the Datalogger for you.

> **Wind corrected to 10 m (from 2.0.1):** `wind_speed` and `wind_speed_of_gust` return by default the value normalized to 10 m (`value = COALESCE(adjusted_value, value)`; power law, exponent 0.11). The FT742 anemometer sits at 0.6 m above the waterline, so these values rise ~36% relative to the raw reading. The wind **direction** does not change (it already comes in True North from the datalogger). For the raw reading, use `/sailbuoy/observations` (`raw_value` field).

**Query parameters:**

- `registry_id` (required)
- `start_date`: default `end_date − 10 days` (anchored at `end_date`, **not** at "now", which is relevant if `end_date` is in the past)
- `end_date`: default `now`
- `variables`: comma-separated list of `short_name` (default: all)
- `max_days` (optional): window cap `1`-`7305` days (default `365`), see `/moored/data`
- `response_type`: `json` (default), `csv_wide`, `netcdf`, or `html`

> **Whole mission (v2.29.0).** `csv_wide` and `json` are *streamed* and `netcdf` is built from arrays, as in `/moored/data`, so requesting a whole mission (with `max_days` above 365 if needed) does not weigh on the server. The files' content did not change.

**Example:**

```bash
curl -X GET "$BASE/v2/sailbuoy/data?registry_id=15" -H "Authorization: Bearer $TOKEN"
```

#### Raw observations (paginated)

**Route:** `GET /v2/sailbuoy/observations`

**What it does:** returns raw observations of **one, several, or all** variables of a deployment, in a flat format (one row per observation), paginated.

**Query parameters:**

- `registry_id` (required)
- `variable` (**optional**): one `short_name`, or several separated by commas. **Omit it to receive all variables.** Unknown names return `404` listing **all** the invalid ones at once
- `start_date`, `end_date`: optional, with **no default window and no `max_days`**; if you omit the dates, it returns from the start of the deployment, controlled only by `limit`/`offset`
- `sensor` (optional): restricts to **one physical sensor**, by name (exact, case-insensitive). E.g., `Sailbuoy Datalogger Computer`. A name not installed on that registry returns `404` (to distinguish a typo from a sensor that reported nothing in the window). The names come from `/v2/sailbuoy/metadata`.
- `max_flag`: quality filter
- `limit`: default `1000`, maximum `10000`
- `offset`: default `0`
- `order`: `asc` (default) or `desc`
- `response_type`: `json` (default), `csv`, or `html`

**Example:**

```bash
curl -X GET "$BASE/v2/sailbuoy/observations?registry_id=15&variable=sea_water_temperature" -H "Authorization: Bearer $TOKEN"

# several variables in one call
curl -X GET "$BASE/v2/sailbuoy/observations?registry_id=15&variable=wind_speed,sea_water_temperature,turbidity" -H "Authorization: Bearer $TOKEN"

# ALL variables (omitting the parameter)
curl -X GET "$BASE/v2/sailbuoy/observations?registry_id=15&start_date=2026-08-04&end_date=2026-08-05" -H "Authorization: Bearer $TOKEN"

# only the datalogger stream
curl -X GET "$BASE/v2/sailbuoy/observations?registry_id=15&variable=battery_current&sensor=Sailbuoy%20Datalogger%20Computer" -H "Authorization: Bearer $TOKEN"
```

> **Multiple variables and pagination.** Each row is self-describing (it carries `variable_short_name` and `variable_units`), so mixing variables in the same response does not change the format; it only increases the number of rows. Plan for the volume: registry 15 accumulated ~60 variables and ~373 thousand observations in just over two months of mission; requesting **one** variable over that window yields a few thousand rows (one or two pages), while requesting **all** of them exceeds 370 thousand (~38 pages at the maximum `limit` of 10000), and that number keeps growing while the mission is at sea. If the goal is *the entire history of all variables*, `/v2/sailbuoy/data?response_type=csv_wide` is usually more efficient: it is streamed and not paginated.
>
> The ordering is **total and deterministic** (`date_time`, then variable, then sensor), precisely so that `limit`/`offset` walk through the pages without repeating or skipping rows when many observations share the same instant.

> Each row (`SailbuoyObservationRow`) carries `date_time`, **`sensor`**, `raw_value`, `adjusted_value`, `value` (= `COALESCE(adjusted_value, value)`), `latitude`, `longitude`, `data_source`, **`variable_id`**, `variable_short_name`, `variable_units`, `aggregate_flag`, and `qc_tests`. It is the route to obtain the **raw** wind (`raw_value`), before the correction to 10 m.

> **Why the `sensor` field exists.** The Sailbuoy carries **two independent computers** (the *Autopilot* and the *Datalogger*), and **8 housekeeping variables are reported by both**: `battery_current`, `battery_voltage`, `commands_received`, `message_sequence_number`, `platform_internal_temperature`, `platform_on_time`, `time_to_gps_fix`, and `transmission_attempts`. In these cases **two rows arrive with the same `date_time`**, with different values and positions; they are measurements from distinct subsystems, not duplicates. Use `sensor` to tell them apart. **No scientific variable is ambiguous**: each scientific sensor belongs to a single stream.
>
> We use the sensor **name**, and not the `sensor_installation_id`, as the client key: the name is unique within the registry and stable across deployments, whereas the `sensor_installation_id` is an internal identifier that changes when a sensor is replaced or repositioned, so do not persist it as a foreign key. To find out which sensors were installed in each period (with `serial_number` and `calibration_date`), use `/v2/sailbuoy/metadata`.

#### Vessel GPS track

**Route:** `GET /v2/sailbuoy/track`

**What it does:** returns the position **of the vessel**: one row per GPS fix, with no associated scientific variable.

Everywhere else in the API the position comes **together with an observation** (`/data` and `/observations` carry `latitude`/`longitude` in each value), which answers *"where was this measurement taken"*. This route answers a different question: *"where was the boat at 08:00"*.

**Query parameters:**

- `registry_id` (required)
- `source`: which GPS receiver to report, one of `datalogger` (default), `autopilot`, or `all` for **both computers** (only those two: the scientific sensors have no GPS of their own, they just repeat the datalogger's fix, and are omitted)
- `start_date`, `end_date`: optional
- `limit`: default `10000`, maximum `10000`
- `offset`: default `0`
- `order`: `asc` (default) or `desc`
- `response_type`: `json` (default), `csv`, or `html`

**Example:**

```bash
curl -X GET "$BASE/v2/sailbuoy/track?registry_id=15&start_date=2026-08-04&end_date=2026-08-05" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

```json
[
  {"date_time": "2026-08-04 08:00:00", "sensor": "Sailbuoy Datalogger Computer",
   "latitude": -25.40769, "longitude": -42.50073, "time_to_gps_fix": 11},
  {"date_time": "2026-08-04 08:15:00", "sensor": "Sailbuoy Datalogger Computer",
   "latitude": -25.41258, "longitude": -42.50529, "time_to_gps_fix": 11}
]
```

> **The Sailbuoy's two GPS receivers.** The hull carries **two independent computers**, each with its own GPS receiver and Iridium modem: the **Datalogger** (all the scientific sensors are attached to it; stable 15-min cadence) and the **Autopilot** (navigation; its cadence is changed from shore for piloting, with 30/15/10/5 min already observed on registry 15).
>
> Each one stamps its report at the nominal minute of **its own** RTC, but the fix behind it was acquired after that receiver's *time-to-first-fix*. Therefore, at the same `date_time`, the two positions differ by approximately **speed × Δ`time_to_gps_fix`**: a median of 3 m and a maximum of ~52 m on registry 15. This is not an error: they are two distinct acquisition instants.
>
> `source=datalogger` (the default) is therefore the **canonical trajectory of the vessel**, and it is the same stream that feeds the position column of `csv_wide` and the NetCDF coordinates.
>
> **`time_to_gps_fix` comes in every row on purpose.** The receiver wakes up at the nominal time and takes this long to acquire a signal, so the position is where the boat was at around **`date_time` + `time_to_gps_fix`**, and not at `date_time`. To match the position with a physical variable from the same cycle, this is the offset to take into account.
>
> Verified on registry 15 (n=287 coincident instants with |Δttff| > 15 s): the computer with the **larger** `ttff` is the one **further ahead** along the trajectory, 276 times versus 11, and the along-track displacement per second of Δttff comes out at 0.641 m/s versus a measured mean speed of 0.651 m/s. Below ~15 s of Δttff the signal is lost in the GPS noise (a few meters).

#### Rich deployment metadata

**Route:** `GET /v2/sailbuoy/metadata`

**What it does:** returns complete metadata of a sailbuoy deployment: unit identity, measured parameters, sensor configuration in the period (with `serial_number` and `calibration_date`), and the QARTOD flag legend. In `station`, `last_date_time` is the time of the last observation of **this** deployment (UTC, `YYYY-MM-DD HH:MM:SS`).

**Query parameters:**

- `registry_id` (required)
- `response_type`: `json` (default) or `txt`

**Example:**

```bash
curl -X GET "$BASE/v2/sailbuoy/metadata?registry_id=15" -H "Authorization: Bearer $TOKEN"
```

### Argo

The `/v2/argo/*` routes expose the Brazilian Navy's ARGO float fleet (NKE ARVOR). Since version 2.20.1 they require the `argos:read` permission; a valid token without it receives `403`. The permission covers the entire fleet: there is no per-float scope.

> **QC and data modes in ARGO.** ARGO does **not** use QARTOD: `max_flag`, `aggregate_flag`, and `qc_tests` do **not** apply to these routes. Instead, each field carries its own flag on the Argo QC scale (0-9): `position_qc` and `date_qc` on the trajectory; `pressure_qc`, `temperature_qc`, and `salinity_qc` on the profile levels. Each profile/level also carries `data_mode`: **`R`** (real-time), **`A`** (real-time adjusted), or **`D`** (delayed-mode, with delayed-mode QC). Use it to know the maturity of the data.

#### List floats

**Route:** `GET /v2/argo/floats`

**What it does:** returns the fleet with the last position and the activity status (suitable for map markers).

**Query parameters:**

- `active_only`: `true` returns only floats with a profile in the last 30 days

**Example:**

```bash
curl -X GET "$BASE/v2/argo/floats?active_only=true" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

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

**When to use:**

- to feed the ARGO fleet markers in the dashboard
- to discover the `wmo` before requesting a trajectory or profiles

#### Float trajectory

**Route:** `GET /v2/argo/floats/{wmo}/trajectory`

**What it does:** returns one position per profile (both directions), in chronological order: the float's drift trajectory.

**Path parameters:**

- `wmo`: WMO identifier of the float

**Example:**

```bash
curl -X GET "$BASE/v2/argo/floats/5907207/trajectory" -H "Authorization: Bearer $TOKEN"
```

**Abbreviated response:**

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

Each point includes `position_qc` and `date_qc` (ARGO QC scale 0-9). The descending profiles (`direction = "D"`) appear before the ascending ones (`direction = "A"`) within the same cycle.

**When to use:**

- to draw the drift line on the map
- to number the points per cycle (suffix `- D` on the descending ones)

#### List float profiles (cycles)

**Route:** `GET /v2/argo/floats/{wmo}/profiles`

**What it does:** returns the list of profiles (cycles) with metadata, without the vertical levels.

**Path parameters:**

- `wmo`: WMO identifier of the float

**Example:**

```bash
curl -X GET "$BASE/v2/argo/floats/5907207/profiles" -H "Authorization: Bearer $TOKEN"
```

**When to use:**

- to populate a "cycle" selector before requesting the detail of a profile

#### Detail of a profile

**Route:** `GET /v2/argo/floats/{wmo}/profiles/{cycle}`

**What it does:** returns a depth-resolved CTD profile (`PRES`, `TEMP`, `PSAL`, plus the ARGO QC flags of each level).

**Path parameters:**

- `wmo`: WMO identifier of the float
- `cycle`: cycle number

**Query parameters:**

- `direction`: `A` (ascending, default) or `D` (descending). Pattern `^[AD]$`; any other value is rejected with `422`.

**Example:**

```bash
curl -X GET "$BASE/v2/argo/floats/5907207/profiles/2?direction=A" -H "Authorization: Bearer $TOKEN"
```

**When to use:**

- to plot T/S profiles vs depth
- for T/S diagrams of the set of cycles

### Drifters

The `/v2/drifter/*` routes expose the fleet of surface drifters tracked through OceanTrack (Iridium): **40 MetOcean SVP drifters**, launched in pairs: **20 with a drogue** (sea anchor) centred at **15 m** (`BD01` to `BD20`) and **20 without a drogue** (`BX01` to `BX20`). `kind` is always `SVP`; what tells them apart is `drogue` (`true`/`false`) and `drogue_depth_m` (`15` on the drogued drifters, absent on the others). A drogued drifter follows the current at about 15 m; one without a drogue follows the surface layer and feels the wind more, so do not mix the two when estimating currents. Since version 2.21.0 these routes require the `derivadores:read` permission; a valid token without it receives `403`. The permission covers the entire fleet: there is no per-drifter scope.

> **No QARTOD.** Drifter observations do **not** go through QARTOD quality control: there is no `aggregate_flag`, `qc_tests`, or `max_flag` on these routes. Treat the values as raw telemetry data.

#### List drifters

**Route:** `GET /v2/drifter/registries`

**What it does:** returns one item per drifter, with identification, deployment data, last position, and status.

**Query parameters:**

- `kind` (optional): `SVP`, the only value (it returns the whole fleet); to separate drogued from undrogued drifters, use the `drogue` field of each item
- `status` (optional): `ativa` (transmitted within `active_hours`), `silenciada` (has transmitted before, but not within `active_hours`), or `sem_dados` (has never transmitted)
- `active_only` (optional): if `true`, only those that transmitted within `active_hours` (default `false`)
- `active_hours` (optional): threshold, in hours, for considering the drifter active (default `72`, from `1` to `8760`)

**Fields of each item:** `device_id`, `name`, `imei`, `wmo`, `wigos_id`, `kind`, `drogue`, `drogue_depth_m`, `deploy_date`, `deploy_vessel`, `deploy_datetime_utc`, `deploy_latitude`, `deploy_longitude`, `last_date_time`, `last_latitude`, `last_longitude`, `status`, and `is_active`. Fields without a value are omitted from the JSON (e.g. `drogue_depth_m` on the drifters without a drogue).

**Example:**

```bash
curl -X GET "$BASE/v2/drifter/registries?kind=SVP&status=ativa" -H "Authorization: Bearer $TOKEN"
```

**When to use:**

- to discover the `device_id` before requesting the trajectory
- for a fleet status panel (active, silenced, no data)

#### Drifter trajectory

**Route:** `GET /v2/drifter/observations`

**What it does:** returns the observations of a drifter, one row per fix, in chronological order.

**Query parameters:**

- `device_id` (required): drifter identifier (obtained from `/v2/drifter/registries`)
- `start_date` / `end_date` (optional): window in UTC, `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS`. **There is no default window**: without dates, the route returns from the start of the series, controlled only by `limit`/`offset`
- `limit` (optional): maximum number of rows (default and ceiling `10000`)
- `offset` (optional): offset for pagination (default `0`)
- `order` (optional): `asc` (default) or `desc`
- `response_type` (optional): `json` (default), `csv` (download), or `html`

**Fields of each row:** `date_time`, `latitude`, `longitude`, `sst` (sea surface temperature, °C), `subm` (submergence sensor, an indicator of whether the drogue is present), `vbat` (battery voltage, V), `sn_ratio` (Iridium signal-to-noise ratio), `sbdtime`, and `data_source`.

**Example:**

```bash
# the 100 most recent fixes of drifter 1800
curl -X GET "$BASE/v2/drifter/observations?device_id=1800&order=desc&limit=100" -H "Authorization: Bearer $TOKEN"

# a specific window, as CSV
curl -X GET "$BASE/v2/drifter/observations?device_id=1800&start_date=2026-09-01&end_date=2026-09-30&response_type=csv" -H "Authorization: Bearer $TOKEN"
```

A nonexistent `device_id` returns `404`.

**When to use:**

- to draw the drift trajectory on the map
- for SST series along the trajectory

### Drifting Spotters (SOFAR partnership)

The `/v2/drifting_spotter/*` routes serve the Spotter wave buoys that PNBOIA launched for **SOFAR Ocean**: the units belong to SOFAR, which shares their data with PNBOIA. They drift freely (most of them in the South Atlantic and the Southern Ocean) and report waves, wind, sea surface temperature and position. Access requires a login on the user-control service (JWT) with the **`dados-integrais`** profile; any other token receives `403`, including legacy API tokens. Since version 2.40.0. The old `/v1/drift/*` routes were closed in the same version.

> **Where the data comes from.** The data is read from the SOFAR API every 10 minutes. SOFAR serves only the **last 30 days** of a shared Spotter, so the history before that exists only here. SOFAR publishes waves, wind, SST and position on their own timestamps: a row may carry only some of the fields. The wind is **estimated by SOFAR from the wave spectrum** (the Spotter has no anemometer). No QARTOD.

#### List the drifting Spotters

**Route:** `GET /v2/drifting_spotter/registries`

**Query parameters:**

- `status` (optional): `ativa`, `silenciada`, or `sem_dados`
- `active_only` (optional): only the Spotters with a position within `active_hours`
- `active_hours` (optional): threshold, in hours (default `72`, from `1` to `8760`)

**Fields of each item:** `buoy_id`, `spotter_id` (SOFAR id, `SPOT-...`), `model`, `partnership` (always `SOFAR`), `deploy_date`, `deploy_latitude`, `deploy_longitude` (absent for the units launched in 2021 and 2022 whose launch was never recorded), `first_date_time`, `last_date_time` (last record with a position), `last_latitude`, `last_longitude`, `status`, and `is_active`. A Spotter that stopped before October 2022 has no record here (`sem_dados`).

```bash
curl -X GET "$BASE/v2/drifting_spotter/registries?status=ativa" -H "Authorization: Bearer $TOKEN"
```

#### Records of one drifting Spotter

**Route:** `GET /v2/drifting_spotter/observations`

**Query parameters:**

- `buoy_id` (required): from `/v2/drifting_spotter/registries`
- `start_date` / `end_date` (optional): window in UTC. **Without either date: the 30 days ending at the unit's last record** (for a Spotter that stopped, its last 30 days of data)
- `limit` (optional, default and ceiling `10000`), `offset` (default `0`), `order` (`asc` default, or `desc`)
- `response_type` (optional): `json` (default), `csv` (download), or `html`

**Fields of each row:** `date_time`, `latitude`, `longitude`, `sig_wave_height` (m), `peak_wave_period` and `mean_wave_period` (s), `peak_wave_direction` and `wave_from_direction` (degrees, direction the waves come from), `peak_wave_directional_spread` and `wave_directional_spread` (degrees), `wind_speed` (m/s), `wind_from_direction` (degrees), and `sea_surface_temperature` (°C). Names follow the moored variables (`/v2/variables`). `sea_surface_temperature` outside -2.5 to 40 °C comes as `null`: those are the sensor's no-data codes (-19.98, 61.88) and readings of a hull frozen in ice or out of the water.

```bash
# the last 30 days of buoy 144
curl -X GET "$BASE/v2/drifting_spotter/observations?buoy_id=144" -H "Authorization: Bearer $TOKEN"

# a specific window, as CSV
curl -X GET "$BASE/v2/drifting_spotter/observations?buoy_id=144&start_date=2025-06-01&end_date=2025-06-30&response_type=csv" -H "Authorization: Bearer $TOKEN"
```

#### Track of one drifting Spotter

**Route:** `GET /v2/drifting_spotter/track`

**What it does:** one position per `step_hours` (the first of each step), from the first record to the last by default; enough to draw the whole drift on a map (about 4 points a day over 4 years is under 6,000 points).

**Query parameters:** `buoy_id` (required), `start_date` / `end_date` (optional), `step_hours` (optional, default `6`, from `1` to `168`), `response_type` (`json` default, or `csv`). Fields: `date_time`, `latitude`, `longitude`. Some Spotters cross the 180° meridian (longitude jumps from 180 to -180): split the line there when drawing it.

A nonexistent `buoy_id` returns `404` on both routes.

### Public route (no token)

#### Moored stations for public maps

**Route:** `GET /public/moored/stations`

**What it does:** returns one row per PNBOIA moored station, with nominal position, state, program, and the time of the last data received. It is the **only API route that does not require a token**: it was created for maps embedded in public pages (such as the PNBOIA map on the Navy's website), which cannot carry a token without exposing it to every visitor.

**PNBOIA stations only (since 2.40.1).** REMObs stations are not in this list: they appear in `/v2/buoys`, with a token, for users authorized to access them.

**It never returns measurements.** For data, use the `/v2/moored/*` routes with a token. The list also follows the same visibility rules as `/v2/buoys` for a regular user: restricted stations (`open_data = false`) do not appear.

**Fields of each item:** `id` (the same `buoy_id` used by the other routes), `name`, `local`, `latitude`, `longitude`, `mode` (the station's current mode, in the same words as the periods in "Public and internal periods": `FUNDEADA`, `DERIVA`, `LANCAMENTO`, `RECOLHIMENTO`, `MANUTENCAO`, `TESTES`, `GAP`, `INOPERANTE`, `TRANSPORTE`), `buoy_type`, `project` (always `PNBOIA` in this route), `deploy_date` (`YYYY-MM-DD`), `water_depth` (m), and `last_date_time` (ISO 8601 in UTC, **with** the `Z` suffix).

**Example:**

```bash
curl -X GET "$BASE/public/moored/stations"
```

**Abbreviated response:**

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

> The response is cached for 60 seconds (`Cache-Control: public, max-age=60`): repeated calls within that interval return the same content.
>
> This route is always the public view (`X-Data-Periods: public` once the rule is active on the server): `last_date_time` follows the same rule as `/v2/buoys` and reflects only data from `FUNDEADA`/`DERIVA` periods.

**When to use:**

- for public maps and pages that show where the stations are and whether they are operating
- **not** for downloading data: for that, use `/v2/moored/data` with a token

## Relationships

The main data model of the API is as follows:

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

### What each relationship means

#### Buoy -> RegisterBuoy

A buoy has zero, one, or several operating records (periods of mooring, drift, recovery).

In practice: `/moored/metadata` brings the `operating_history` (each `register_id` and its interval); `/moored/data` automatically merges consecutive deployments of the same physical sensor.

#### SensorInstallation -> Observation

Each observation carries the `sensor_installation_id` that identifies which physical sensor produced the value in that period.

In practice:

- in `/moored/observations`, each row exposes `sensor_installation_id` per value
- in `/moored/data`, the field appears both in the series `metadata` (representative sensor) and in each `value` (provenance per observation)

#### Variable -> Observation

Each observation points to a variable in the catalog (`moored.variables`).

In practice:

- `/v2/variables` is the canonical catalog of `short_name`, `cf_standard_name`, `units`, and `scope`
- the old names of each variable are in `variable.legacy_names` (a comma-separated string; see the "Mapping old columns → `short_name`" table)

#### Glider -> Registry -> Observation

Each glider can have several deployments; each deployment produces observations. `/glider/data` and `/glider/observations` take `registry_id` (obtained from `/glider/registries`).

#### SailBuoy -> Registry -> Observation

Same as the glider, but for the surface platform (without `depth_m`).

#### ArgoFloat -> ArgoProfile -> ArgoLevel

Each ARGO float performs cycles (vertical profiles); each profile has multiple levels (`PRES`, `TEMP`, `PSAL`), accessible via `/argo/floats` → `/profiles` → `/profiles/{cycle}`.

## Recommended consumption flow

A common integration flow is:

1. Obtain the JWT via `POST /auth/login` (the same login as the dashboard; see "Authentication with JWT").
2. Query `GET /v2/buoys` to discover the `buoy_id` the token can access.
3. Query `GET /v2/variables` (or `/glider/variables`, `/sailbuoy/variables`) to discover the accepted `short_name` values.
4. For moored buoys:
   - use `GET /v2/moored/data?buoy_id=...` to download a window with several variables
   - or `GET /v2/moored/timeseries?buoy_id=...&variable=...` for a single series
   - or `GET /v2/moored/latest?variable=...` for real-time maps
5. For gliders and sailbuoys:
   - query `/v2/{glider,sailbuoy}/registries` to discover the `registry_id`
   - call `/data` or `/observations` with `registry_id`
6. For ARGO floats:
   - query `/v2/argo/floats` to discover the `wmo`
   - call `/trajectory`, `/profiles`, or `/profiles/{cycle}`
7. For drifters:
   - query `/v2/drifter/registries` to discover the `device_id`
   - call `/v2/drifter/observations` with `device_id`
8. For the drifting Spotters (`dados-integrais` only):
   - query `/v2/drifting_spotter/registries` to discover the `buoy_id`
   - call `/v2/drifting_spotter/observations` or `/track` with `buoy_id`
9. If needed, query `GET /v2/{moored,glider,sailbuoy}/metadata` to obtain the technical sheet.

## Important notes

- **Dates in the query** (`start_date`, `end_date`) are UTC. Accepted: `YYYY-MM-DD` (midnight) and `YYYY-MM-DDTHH:MM:SS`. **From 2.30.1** also: fractional seconds (`2026-11-05T12:00:00.250`), a trailing `Z` (`2026-11-05T12:00:00Z`, what JavaScript's `toISOString()` produces), a `+HH:MM`/`-HH:MM` offset, converted to UTC (`2026-11-05T09:00:00-03:00` is 12:00 UTC; write the `+` as `%2B` in a URL), and a space instead of the `T` (`2026-11-05 12:00:00`, the form of `date_time` in the responses). Up to 2.30.0 those forms return `422` (`Invalid date format`); any other form returns `422` in every version. A window whose start is after its end is not an error: it returns `200` with no data. On the moored routes the default start is `now − 10 days` even when `end_date` is in the past, so send both dates. All response timestamps are UTC, without a timezone suffix (except `last_date_time` in `/public/moored/stations`, which carries `Z`). In the responses, the observations' `date_time` uses a **space** as the separator (`YYYY-MM-DD HH:MM:SS`), whereas the `period.start` and `period.end` fields use **`T`** (`2026-08-10T00:00:00`). A date parser must accept both forms.
- **A missing field and `null` mean the same thing; accept both.** Most routes drop null keys (in a surface observation the `depth` key usually **does not exist** instead of appearing as `"depth": null`; the same for `adjusted_value` when there is no correction), but some send `null` (e.g. `water_depth` in `/public/moored/stations`, and some of the examples in this tutorial). In Python, use `row.get("depth")` and not `row["depth"]`, which raises `KeyError`. In the `csv`/`csv_wide` formats the column exists and is empty.
- The `period.start` and `period.end` fields in the `/data` responses reflect the **window actually queried** after applying defaults and the window cap. The default cap is **365 days** and can be **adjusted** (widened or reduced) via **`max_days`** (`1`-**7305** days / ~20 years) on the window endpoints: `moored/data`, `moored/timeseries`, `moored/observations`, `moored/adcp`, `glider/data`, and `sailbuoy/data`. Without a specified interval, the default window is 10 days (glider/data uses 1 day). **`glider/observations` and `sailbuoy/observations` have no default window and no `max_days`**: they are open-ended, controlled only by `limit`/`offset`.
- Windows that exceed the cap are clipped **keeping the most recent edge** (`start_date` becomes `end_date − cap`), so that an overly long window returns the **most recent** data instead of an empty interval. For the complete history in a single call, use `max_days`.
- **`response_type`** is not accepted by every route: the window endpoints (`/data`) accept `json`/`csv_wide`/`netcdf`/`html`; `/timeseries` and `/observations` accept `json`/`csv`/`html`; `/metadata` accepts `json`/`txt`. On the other hand, `/latest`, `/adcp`, the `registries`, the `variables`, **all** the `/argo/*` routes, and `/public/moored/stations` are **JSON-only** (a `response_type` sent to them is ignored). `/drifter/observations` and `/drifting_spotter/observations` accept `json`/`csv`/`html`; `/drifting_spotter/track` accepts `json`/`csv`.
- **`csv_wide` format:** self-describing header + one column per (variable, sensor), named `<variable>__<sensor_slug>` (with a `_<depth>m` suffix for data in fixed bins such as ADCP), and a sibling column `flag_<column>` carrying the `aggregate_flag`. The columns are determined dynamically from the data in the window. The self-describing header (station, column legend, flags) comes in lines starting with `#`, and so do any footer warnings: read it with `pandas.read_csv(file, comment="#")`. Without `comment="#"`, pandas tries to interpret the header as data and fails.
- **`NaN`/±`Inf` never reach the JSON as `NaN`.** Non-finite values in `value`/`adjusted_value`/`raw_value` come as `null` (moored buoys) or as an absent field (glider and sailbuoy JSON, since 2.29.0); an ETL with strict float parsing must handle both.
- The `units` field is a free-text string, generally in a simple format (`m/s`, `hPa`, `°C`, `dbar`, `°`, `W/m²`), so do **not** assume the CF format with a space (`m s-1`). For the canonical/CF quantity, use the `cf_standard_name`; when there is no applicable CF name, the field is `null`.
- **A `variable` the platform does not have: the routes do not all answer the same way.** `/v2/{moored,glider,sailbuoy}/observations` check `variable` against the **platform's** catalog (its own variables plus the `shared` and `platform` ones): a name outside it returns `404` naming the unknown names, even if it exists on another platform. `/v2/moored/timeseries` and `/v2/moored/latest` check against the **global** catalog: a name from another platform returns `200` with an empty list, and only a name that exists on no platform returns `404`. The `/data` routes do **not** check `variables`: unknown names are ignored (`200`; they just do not appear in the response). When building an ETL, check the names against **your** platform's catalog (`/v2/{moored,glider,sailbuoy}/variables`) and treat "200 with zero rows" as a possible typo, not necessarily as an absence of data.

### Public and internal periods

A station's history is a sequence of **periods** (deployment records), each with a mode: `FUNDEADA` (moored), `DERIVA` (adrift), `LANCAMENTO` (on the ship during the deployment), `RECOLHIMENTO` (recovery), `MANUTENCAO`, `TESTES`, `GAP`, `INOPERANTE`, and `TRANSPORTE`. The moored-buoy data of the **public view** comes only from the **`FUNDEADA` and `DERIVA` periods**: readings taken on the ship's deck, during tests, or during maintenance are not part of it. Positions from `DERIVA` periods are kept, and the QC location test already flags them (check `aggregate_flag`).

The API **reports which view was delivered in the `X-Data-Periods` response header**:

- `public`: only `FUNDEADA` and `DERIVA` periods;
- `all`: every period.

What changes in the public view:

- `/moored/data`, `/moored/timeseries`, `/moored/observations`, `/moored/adcp`, and `/moored/latest` return only observations from public periods, in every format (`json`, `csv`, `csv_wide`, `netcdf`, `html`, `bufr`) and also with `synoptic=true`. `/moored/latest` returns, for each buoy, the most recent reading from a public period within `max_age_hours`, even if the buoy is now in another mode.
- `/moored/data` with a `register_id` of a period outside the public view returns `404`, the same answer as a `register_id` that does not exist.
- In `/buoys` and `/public/moored/stations`, identity, mode, and coordinates do not change; `last_date_time` is the time of the last data **from a public period** (for a station that is now in another mode, the end of its last `FUNDEADA`/`DERIVA` period, or empty if it never had one).
- `/moored/metadata` is **not** filtered: its `operating_history` lists **every** period, as the station's deployment history.

REMObs team users whose permission covers all periods receive `X-Data-Periods: all` and see every period, as in the internal dashboard. Users without that permission always receive the public view, with no error, just without the other periods. The rule is being introduced gradually: while it is not active on the server, every response carries `X-Data-Periods: all`.

### Data resolution: integral × synoptic

The API serves the series at two resolutions, and **reports which one was delivered in the `X-Data-Resolution` response header** (`integral` or `synoptic`):

- **integral**: the equipment's native cadence (hourly on the buoys, 10-15 min on the sailbuoy);
- **synoptic**: subsampling at the WMO main synoptic hours (00/06/12/18 UTC), with the observation closest to each hour (±30 min), stamped with the nominal hour: one record every 6 hours since 2.32.0 (every 3 hours before). An hour with no reading within ±30 min is left out. On the glider, the synoptic version is different: one daily 4-hour window at integral resolution.

You can explicitly request the synoptic version with `synoptic=true`, accepted by `/moored/data`, `/moored/timeseries`, `/moored/observations`, `/moored/adcp`, `/glider/data`, `/glider/observations`, `/sailbuoy/data`, and `/sailbuoy/observations`.

> **Important:** the reverse is not guaranteed. A token without the platform's integral-resolution permission (`buoys:integral:read`, `glider:integral:read`, `sailbuoy:integral:read`) **always** receives the synoptic subsampling, even when passing `synoptic=false`, with no error, just fewer points. The buoys of the PNBOIA program are the exception: they are integral for any caller.
>
> Therefore, **check the `X-Data-Resolution` header on your first call**. If it says `synoptic` and you expected the full series, contact the REMObs team to have your user's permissions adjusted.
- Most common errors:
  - `401 Unauthorized`: JWT missing, invalid, or expired.
  - `403 Forbidden`: the token does not have the platform permission (`buoys`/`glider`/`sailbuoy`/`argos`/`derivadores`, or the `dados-integrais` profile for the drifting Spotters), is outside the token's resource scope, or the buoy is restricted (`open_data=false`). See "Authorization by platform and by resource".
  - `404 Not Found`: unknown `buoy_id`, `registry_id`, `wmo`, `device_id`, or `short_name` (a restricted buoy returns `403`, not `404`); in the public view, also a `register_id` outside the public periods.
  - `422 Unprocessable Entity`: a parameter failed validation (pattern, range, type; e.g., `limit > 10000`, `direction` outside `^[AD]$`). For pattern, range and type violations `detail` is a list with one object per violation; errors the route raises itself (e.g. `Invalid date format: ...`) come as a single string.

## Related documents

- **OpenAPI specification (source of truth for the contract):** `https://api-boias.remobs.com.br/openapi.json`, also browsable interactively at `/docs` (Swagger UI).
