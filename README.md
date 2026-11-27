# dashride-data

Dados abertos usados pelo app DashRide para busca offline, publicados como
arquivos de *release* (um por estado).

## Endereços (release `addresses`)

- `manifest.json` — estados, tamanho, SHA-256 e data de geração.
- `<UF>.addr` — endereços do estado (rua, número, bairro, CEP, município e
  coordenada), formato `DRA1` do DashRide comprimido em LZFSE.

**Fonte:** IBGE — Cadastro Nacional de Endereços para Fins Estatísticos
(CNEFE), Censo Demográfico 2022.
<https://www.ibge.gov.br/estatisticas/sociais/populacao/38734-cadastro-nacional-de-enderecos-para-finsestatisticos.html>
