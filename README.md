# API REMObs/PNBOIA: documentação e mudanças

Este repositório é o endereço único para quem usa a API de dados do REMObs e do PNBOIA (boias fundeadas, gliders,
sailbuoys, flutuadores Argo e derivadores). Aqui ficam a documentação, o registro do que muda em cada versão da API e
o registro do que muda **nos dados** que a API devolve. É a referência oficial da API: o que está aqui vale sobre
qualquer outro documento, e-mail ou cópia dos tutoriais. Toda mudança é registrada aqui no dia em que entra em produção.

O código da API não está neste repositório; aqui está o que um usuário precisa para consumi-la e acompanhá-la.

## A API

| | |
|---|---|
| Servidor de dados | `https://api-boias.remobs.com.br` |
| Superfície recomendada | `/v2` (o prefixo `/v1/reform` é um alias idêntico, mantido para clientes existentes) |
| Documentação interativa | `https://api-boias.remobs.com.br/docs` (Swagger) |
| Especificação OpenAPI | `https://api-boias.remobs.com.br/openapi.json` (cópia da versão 2.38.0 em [docs/openapi-2.38.0.json](docs/openapi-2.38.0.json)) |
| Login (token) | `POST https://api-controle-usuarios.remobs.com.br/auth/login` |
| Rota sem token | `GET /public/moored/stations` (posição e estado das estações, sem medições) |
| Painel | `https://www.dashboard.remobs.com.br` |

O `/v1` antigo (tabelas largas como `bmobr_general`, autenticação por `?token=`) continua respondendo, mas está em
descontinuação: não use em integrações novas. A desativação será registrada aqui.

### Acesso

O login é o mesmo do painel. O usuário e a senha são fornecidos pela equipe do REMObs; para pedir acesso, abra uma
issue neste repositório. O login devolve um token (JWT) que vale cerca de 1 hora e vai no cabeçalho
`Authorization: Bearer <token>` de cada chamada. Não grave o token no código: um coletor automático faz o login no
início de cada execução, ou de novo ao receber `401`.

O que cada usuário vê depende das permissões do seu perfil: plataformas (boias, glider, sailbuoy, Argo, derivadores),
resolução (integral ou sinótica, informada no cabeçalho `X-Data-Resolution`) e períodos (informados no cabeçalho
`X-Data-Periods`). Os detalhes estão no tutorial.

### Início rápido

```bash
# 1) login: devolve {"access_token": "<jwt>", "token_type": "bearer"}
curl -X POST "https://api-controle-usuarios.remobs.com.br/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "<usuario>", "password": "<senha>"}'

# 2) primeira chamada: as estações que o seu usuário pode ver
curl "https://api-boias.remobs.com.br/v2/buoys" -H "Authorization: Bearer <access_token>"
```

## Documentação

- [Tutorial em português](docs/API_REMObs_Tutorial_PT-BR.md) (versão 1.34, também em
  [PDF](docs/API_REMObs_Tutorial_PT-BR.pdf)): todas as rotas, parâmetros, formatos de resposta (`json`, `csv`,
  `csv_wide`, `netcdf`, `html`), controle de qualidade QARTOD e exemplos com `curl` e Python.
- [Tutorial em inglês](docs/API_REMObs_Tutorial_EN.md) (versão 1.31, também em [PDF](docs/API_REMObs_Tutorial_EN.pdf)).
- [Especificação OpenAPI da versão 2.38.0](docs/openapi-2.38.0.json): o contrato formal, para gerar clientes.

## Como acompanhar as mudanças

- [CHANGELOG.md](CHANGELOG.md): mudanças **da API** por versão (rotas, campos, parâmetros, formatos, permissões).
- [MUDANCAS_NOS_DADOS.md](MUDANCAS_NOS_DADOS.md): mudanças **nos dados** que a API devolve, mesmo sem versão nova da
  API: estações divididas ou renomeadas, períodos que mudam de estação, correções em massa, requalificações. Cada
  entrada diz a data, o que mudou e quais `buoy_id` são afetados.
- **Releases:** cada versão da API em produção vira uma Release deste repositório (tag `vX.Y.Z`), com as notas da
  versão e os tutoriais em PDF. Para ser avisado por e-mail: botão **Watch**, opção **Custom**, marque **Releases**.
- [COMPATIBILIDADE.md](COMPATIBILIDADE.md): como as versões são numeradas e o que esperamos de quem integra.

Recomendações para quem integra: use o `buoy_id` como chave (os nomes das estações podem mudar), leia o JSON
tolerando campos novos e leia CSV pelo nome da coluna, não pela posição.

## Problemas e dúvidas

Abra uma [issue](../../issues/new/choose) dizendo a rota, os parâmetros, o horário (UTC) e o que esperava receber.
Não cole o seu token nem a sua senha na issue.

## Licença

A documentação deste repositório está sob a licença [CC BY 4.0](LICENSE). O acesso aos dados segue as permissões de
cada perfil (seção "Acesso" acima).

---

## English

This repository is the single place for users of the REMObs/PNBOIA data API (moored buoys, gliders, sailbuoys, Argo
floats and drifters): documentation, the API changelog and the log of changes to the **data** the API returns. It is
the official reference for the API: what is here prevails over any other document, e-mail or copy of the tutorials.

- Data server: `https://api-boias.remobs.com.br`, surface `/v2` (`/v1/reform` is an identical alias). Interactive
  docs at `/docs`, OpenAPI at `/openapi.json` (snapshot of 2.38.0 in [docs/](docs/openapi-2.38.0.json)).
- Login: `POST https://api-controle-usuarios.remobs.com.br/auth/login` with the same credentials as the dashboard
  (`https://www.dashboard.remobs.com.br`); send the returned JWT as `Authorization: Bearer <token>`. To request
  access, open an issue.
- Tutorial in English: [docs/API_REMObs_Tutorial_EN.md](docs/API_REMObs_Tutorial_EN.md) (also as PDF).
- Changes: [CHANGELOG.md](CHANGELOG.md) (API), [MUDANCAS_NOS_DADOS.md](MUDANCAS_NOS_DADOS.md) (data, in Portuguese),
  one GitHub Release per production version (Watch > Custom > Releases to be notified), versioning and what we expect
  from integrators in [COMPATIBILIDADE.md](COMPATIBILIDADE.md). Use `buoy_id` as the key, not the station name.
