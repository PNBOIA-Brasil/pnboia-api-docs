# Política de compatibilidade

Em vigor a partir de 08/11/2026. As entradas anteriores do [CHANGELOG.md](CHANGELOG.md) e de
[MUDANCAS_NOS_DADOS.md](MUDANCAS_NOS_DADOS.md) foram registradas depois do fato, quando este repositório foi criado, e
não seguiram estes prazos.

## Versões

A API segue versionamento semântico (`MAJOR.MINOR.PATCH`):

- **PATCH** (ex.: 2.30.0 para 2.30.1): correção de defeito, sem mudar o formato das respostas.
- **MINOR** (ex.: 2.30.0 para 2.31.0): coisa nova que não quebra quem já usa: rota nova, campo novo, parâmetro novo
  opcional, formato de resposta novo.
- **MAJOR** (ex.: 2.x para 3.0.0): mudança que pode quebrar clientes (abaixo).

Cada versão em produção vira uma Release deste repositório e uma entrada no [CHANGELOG.md](CHANGELOG.md).

## O que quebra clientes

- remover ou renomear uma rota, um campo da resposta, um parâmetro ou um valor de enumeração (por exemplo, o nome de
  um modo de operação como `FUNDEADA`);
- mudar o tipo, a unidade ou o significado de um campo;
- tornar obrigatório um parâmetro que era opcional;
- mudar o endereço do servidor ou a forma de autenticação;
- nos dados: um `buoy_id` passar a designar outra estação, ou períodos de dados passarem de um `buoy_id` para outro.

## Avisos

| Mudança | Aviso |
|---|---|
| Aditiva (rota, campo ou parâmetro opcional novo) | no dia, no CHANGELOG e na Release |
| Que quebra clientes, na API | 30 dias antes, aqui e por e-mail aos usuários cadastrados |
| Retroativa nos dados, planejada (estação dividida, períodos que mudam de `buoy_id`, renomeação) | anunciada em [MUDANCAS_NOS_DADOS.md](MUDANCAS_NOS_DADOS.md) pelo menos 7 dias antes e aplicada só depois da aprovação da equipe |
| Correção de dado errado (hora, unidade, posição, dado de convés ou de terra) | no dia em que for aplicada, com o efeito e os `buoy_id` afetados |
| Desligamento do `/v1` antigo | 90 dias antes |

## O que esperamos de quem integra

- Use o `buoy_id` (e, nos veículos, o `registry_id`) como chave. Os nomes das estações podem mudar.
- Leia o JSON tolerando campos novos, e trate campo ausente e campo `null` da mesma forma: a maioria das rotas omite
  os campos nulos, mas algumas os enviam como `null`.
- Trate sem quebrar um valor de enumeração que você não conhece (por exemplo, `measured_positions[].source` ganhou
  `gps_orbit` em 08/11/2026).
- Leia CSV pelo nome da coluna, não pela posição.
- Confira os cabeçalhos `X-Data-Resolution` e `X-Data-Periods`: dizem que resolução e que períodos foram entregues.
- Siga as Releases deste repositório (Watch > Custom > Releases).
