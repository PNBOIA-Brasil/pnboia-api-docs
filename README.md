# API REMObs/PNBOIA: documentação e mudanças

Este repositório é o endereço único para quem usa a API de dados do REMObs e do PNBOIA (boias fundeadas, gliders, sailbuoys, flutuadores Argo e derivadores). Aqui ficam a documentação, o registro do que muda em cada versão da API e o registro do que muda nos dados que a API devolve. É a referência oficial da API.

## A API

| | |
|---|---|
| Servidor de dados | `https://api-boias.remobs.com.br` |
| Superfície recomendada | `/v2` (o prefixo `/v1/reform` é um alias idêntico, mantido para clientes existentes) |
| Documentação interativa | `https://api-boias.remobs.com.br/docs` (Swagger) |
| Especificação OpenAPI | `https://api-boias.remobs.com.br/openapi.json` (a de cada versão vai anexada à [Release](../../releases) da versão) |
| Login (token) | `POST https://api-controle-usuarios.remobs.com.br/auth/login` |
| Rota sem token | `GET /public/moored/stations` (posição e estado das estações do PNBOIA, sem medições) |
| Dashboard | `https://www.dashboard.remobs.com.br` |

O `/v1` antigo (tabelas largas como `bmobr_general`, autenticação por `?token=`) continua respondendo, mas está em descontinuação: não use em integrações novas. A desativação será registrada aqui.

### Acesso

O login é o mesmo do dashboard. O usuário e a senha são fornecidos pela equipe do REMObs, e o auto-cadastro será implementado em breve. O login devolve um token (JWT) que vale cerca de 1 hora e vai no cabeçalho `Authorization: Bearer <token>` de cada chamada. Não grave o token no código: um coletor automático faz o login no início de cada execução, ou de novo ao receber `401`.

A rota sem token lista só as estações do PNBOIA. As estações do REMObs não entram nela: aparecem em `/v2/buoys`, com token, para os usuários com acesso autorizado a elas.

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

- [Tutorial em português](docs/API_REMObs_Tutorial_PT-BR.md) (versão 1.38, também em
  [PDF](docs/API_REMObs_Tutorial_PT-BR.pdf)): todas as rotas, parâmetros, formatos de resposta (`json`, `csv`,
  `csv_wide`, `netcdf`, `html`), controle de qualidade QARTOD e exemplos com `curl` e Python.
- [Tutorial em inglês](docs/API_REMObs_Tutorial_EN.md) (versão 1.35, também em [PDF](docs/API_REMObs_Tutorial_EN.pdf)).
- Especificação OpenAPI (`https://api-boias.remobs.com.br/openapi.json`): a descrição completa das rotas e dos campos,
  em JSON, que ferramentas como Swagger, Postman e geradores de código leem direto.

## Como acompanhar as mudanças

- [CHANGELOG.md](CHANGELOG.md): mudanças **da API** por versão (rotas, campos, parâmetros, formatos, permissões).
- [MUDANCAS_NOS_DADOS.md](MUDANCAS_NOS_DADOS.md): mudanças **nos dados** que a API devolve, mesmo sem versão nova da
  API: estações divididas ou renomeadas, períodos que mudam de estação, correções em massa, requalificações. Cada
  entrada diz a data, o que mudou e quais `buoy_id` são afetados.
- **Releases:** cada versão da API em produção vira uma Release deste repositório (tag `vX.Y.Z`), com as notas da
  versão, os tutoriais em PDF e a especificação OpenAPI. Para ser avisado por e-mail: botão **Watch**, opção **Custom**, marque **Releases**.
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
  docs at `/docs`, OpenAPI at `/openapi.json` (each version's copy is attached to its Release).
- Login: `POST https://api-controle-usuarios.remobs.com.br/auth/login` with the same credentials as the dashboard
  (`https://www.dashboard.remobs.com.br`); send the returned JWT as `Authorization: Bearer <token>`. To request
  access, open an issue.
- Route without a token: `GET /public/moored/stations` lists the PNBOIA stations only (position and state, no
  measurements). REMObs stations are not in it: they appear in `/v2/buoys`, with a token, for users authorized to
  access them.
- Tutorial in English: [docs/API_REMObs_Tutorial_EN.md](docs/API_REMObs_Tutorial_EN.md) (also as PDF).
- Changes: [CHANGELOG.md](CHANGELOG.md) (API), [MUDANCAS_NOS_DADOS.md](MUDANCAS_NOS_DADOS.md) (data, in Portuguese),
  one GitHub Release per production version (Watch > Custom > Releases to be notified), versioning and what we expect
  from integrators in [COMPATIBILIDADE.md](COMPATIBILIDADE.md). Use `buoy_id` as the key, not the station name.
