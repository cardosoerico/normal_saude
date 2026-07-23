# Painel Saúde x Votação — Ceará

Cruzamento de dados públicos de repasses de saúde com dados eleitorais, por
município, no estado do Ceará. O objetivo é pegar dado que já é público por
lei — mas que vive espalhado em portais e planilhas difíceis de navegar — e
transformar em algo visual, auditável e fácil de explorar.

Este repositório contém o SQL de modelagem dos dados. A camada de
visualização é construída em Power BI.

## Fontes dos dados

- **Repasses de saúde**: Dados Fictícios
- **Dados eleitorais**: Tribunal Superior Eleitoral (TSE) — perfil do
  eleitorado e resultados de votação por município

Todos os dados usados são públicos e de acesso livre.

## Estrutura do banco

### `saude_dados_normais`
Tabela normalizada com os repasses de saúde por município, ano e tipo de
objeto (custeio, equipamento, obra etc.).

| Coluna | Tipo | Descrição |
|---|---|---|
| `municipio_entidade` | text | Nome do município ou entidade beneficiada |
| `ano` | numeric | Ano de referência do repasse |
| `objeto` | text | Finalidade do recurso (ex: CUSTEIO MAC, AQUISIÇÃO DE EQUIPAMENTO) |
| `valor_indicato` | varchar(50) | Valor do repasse |
| `total_uf` | varchar(50) | Total repassado ao município no ano |
| `soma_calculada` | numeric | Soma consolidada de referência |
| `situacao` | text | Status do pagamento (PAGO, NÃO PAGO, AGUARDANDO PAGAMENTO) |
| `observacao` | varchar(150) | Observações adicionais, quando houver |

> **Nota**: alguns registros de `municipio_entidade` (ex: `ESTADO CEARA`,
> `ICC`, `INSTITUTO CAVIVER`) representam entidades e instituições, não
> municípios — importante considerar isso em qualquer análise geográfica
> ou visualização em mapa.

### `votacao_candidado_zona`
Tabela com os dados de votação por zona eleitoral, obtida do TSE.

### `vw_panorama_sade_votos`
View que consolida o total repassado por município e o total de votos de um
candidato específico, permitindo comparar as duas dimensões lado a lado.

```sql
SELECT * FROM vw_panorama_sade_votos;
```

## Licença

MIT — sinta-se livre para reusar, adaptar e apontar problemas via issues.
