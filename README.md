# Padrões espaciais de fogo em rodovias federais

Trabalho final da disciplina **CAP-423 – Ciência de Dados Geoespaciais** (INPE).

**Pergunta.** Quantos focos de calor ocorrem a até 5 km de cada trecho das rodovias federais brasileiras, e o quanto um modelo de aprendizado de máquina consegue prever isso em **locais novos**, que ele nunca viu?

O foco do trabalho é a **validação**. Com dados espaciais, uma validação cruzada aleatória é otimista, porque vizinhos parecidos caem no treino e na validação. Por isso os modelos são comparados em quatro esquemas de validação e com o I de Moran dos resíduos.

## Dados

| Pasta | Conteúdo | Fonte |
|---|---|---|
| `input/GEOFT_TRECHO_RODOVIARIO_FEDERAL/` | Malha rodoviária federal, shapefile | DNIT / SNV |
| `input/rodovias_trechos_criticos.gpkg` | Trechos críticos | Programa Queimadas - INPE |
| `dados/focos_br_todos-sats_<ano>.zip` | Focos de calor 2019–2025 do satélite NOAA-20 | Programa Queimadas - INPE |
| rasters da disciplina (`bio1`–`bio19`, `elevation`, `slope`, `HAND`, `TPI_11x11`, `NTSI`, `Mean_curvature`) | Clima e relevo, ~1 km | pasta compartilhada da disciplina |

### A pasta `dados/` não está no repositório

Os arquivos de focos de calor somam cerca de **517 MB** (o de 2024 sozinho tem 112 MB), mais do que o GitHub aceita num único arquivo (100 MB). Por isso **você precisa baixá-la antes de rodar o notebook 01**.

1. Crie a pasta `dados/` na raiz do projeto.
2. Baixe do Programa Queimadas (INPE) os focos anuais de **todos os satélites** para o Brasil, de 2019 a 2025, em formato CSV compactado: https://dataserver-coids.inpe.br/queimadas/queimadas/focos/csv/anual/Brasil_todos_sats/
3. Salve os arquivos **sem descompactar e sem renomear**, com o padrão `focos_br_todos-sats_<ano>.zip`:

```
dados/
├── focos_br_todos-sats_2019.zip
├── ...
└── focos_br_todos-sats_2025.zip
```

## Como o problema é montado

- **Unidade de análise:** segmento de ~10 km de rodovia × ano (2019–2025).
- **Alvo:** `log(1 + focos)` a até 5 km do segmento no ano.
- **Escopo principal:** os trechos críticos. A malha federal existente é uma análise complementar (`ESCOPO=malha`).

### Variáveis

| Grupo | Variáveis | Onde é criado |
|---|---|---|
| Trecho (originais) | tipo, superfície, situação, comprimento (km) e bioma | 01 |
| Coordenadas | x, y do centro do segmento | 03a |
| Buffers | km de outras BRs e nº de BRs em 10, 25 e 50 km | 03b |
| Interpolação kNN | média ponderada do alvo dos 8 vizinhos mais próximos e distância média a eles | 03b |
| Distâncias | até outra BR, até o entroncamento e até o limite do bioma | 03c |
| Ambiente | clima (`bio1`–`bio19`), elevação, declividade, HAND, TPI, NTSI, curvatura e amplitude de elevação | 03c |

### Modelos

Média, regressão linear, spatial lag (ML e GMM), Random Forest (com e sem coordenadas), Random Forest com variáveis espaciais (3b e 3c) e RF-GLS (pacote `RandomForestsGLS`, em R).

### Validações

| Esquema | O que deixa fora do treino |
|---|---|
| Aleatória | linhas segmento-ano sorteadas (referência otimista) |
| Blocos 3° | blocos de 3° de lat/lon inteiros (maiores que o alcance do semivariograma) |
| BR inteira fora | a rodovia inteira |
| Teste independente | ~30% dos segmentos, em blocos sorteados, que nunca entram no ajuste nem na escolha dos hiperparâmetros |

Métricas: RMSE, MAE e R², mais o I de Moran dos resíduos. Há ainda uma validação temporal (treina em 2020–2024 e prevê 2025) na Parte 3a.

## Ordem de execução

Rode os notebooks **nesta ordem**. Cada um lê arquivos gravados pelos anteriores em `output/`.

| # | Notebook | Linguagem | O que faz | Principais saídas em `output/` |
|---|---|---|---|---|
| 1 | `01_preparar_dados.ipynb` | Python | Segmenta a malha em ~10 km, conta os focos a 5 km por segmento e ano, atribui o bioma | `segmentos.parquet`, `tabela_seg_ano.parquet` |
| 2 | `02_ESDA.ipynb` | Python | Análise exploratória espacial: Moran global e local (LISA), semivariograma, críticos × malha | `ano_moran_global*.csv`, `segmentos_*_lisa.csv`, `fig_02_*` |
| 3 | `03a_modelos.ipynb` | Python | Dobras espaciais, modelos de base (média, linear, spatial lag, RF), Moran dos resíduos e validação temporal | `dobras.csv`, `resultados_modelos.csv`, `resultados_temporal.csv`, `fig_03a_*` |
| 4 | `03b_features_espaciais.ipynb` | Python | Buffers e interpolação kNN, sem vazamento espacial | `features_buffer.csv`, `resultados_3b*.csv`, `fig_03b_*` |
| 5 | `03c_features_distancia_ambiente.ipynb` | Python | Distâncias até feições e variáveis ambientais dos rasters (precisa do 3b) | `features_distancia.csv`, `features_ambiente.csv`, `resultados_3c*.csv`, `fig_03c_*` |
| 6 | `04a_RFGLS_preparar.ipynb` | Python | Prepara a entrada do R e os parâmetros de covariância por ano | `rfgls_entrada.csv`, `rfgls_parametros.csv` |
| 7 | `04b_RFGLS_ajuste.ipynb` | **R** | Ajusta o RF-GLS (um modelo por ano e dobra) e grava as previsões | `rfgls_previsoes_*.csv` |
| 8 | `04c_RFGLS_resultados.ipynb` | Python | Avalia o RF-GLS e compara com os demais modelos | `resultados_modelos_com_rfgls.csv`, `fig_04_rfgls.png` |
| 9 | `05_mapas.ipynb` | Python | Mapas de observado, esperado e resíduo; lista de segmentos com mais fogo que o esperado | `segmentos_previsao.csv`, `fig_05_*` |

O **04b é a etapa mais lenta**, de dezenas de minutos a horas, pois ajusta um RF-GLS por ano em cada dobra. Se as previsões `rfgls_previsoes_*.csv` já estiverem em `output/`, ele pode ser pulado.

As pastas `output/cache*` guardam previsões já calculadas (`.npy`) e hiperparâmetros (`.json`), para os notebooks não refazerem ajustes demorados. Se tiver que recalcular tudo, apague a pasta de cache.

## Ambiente

- **Python 3**: `numpy`, `pandas`, `geopandas`, `shapely` (≥ 2), `scipy`, `scikit-learn`, `matplotlib`, `pyproj`, `rasterio`, `pyarrow`, `libpysal`, `esda`, `spreg`, `scikit-gstat`. Cada notebook instala o que falta com `%pip install`.
- **R ≥ 4.x** com o pacote `RandomForestsGLS` (só o notebook 04b).
- Os notebooks foram escritos para o JupyterHub da disciplina. Os caminhos são fixos em `/home/jovyan/trabalho/{input,dados,output}`, e os rasters estão em `/home/jovyan/grupos/pgrad-disciplinas/CAP-423-ciencia-de-dados-geoespaciais/dataset/input`. **Para rodar em outra máquina, ajuste `OUTPUT_DIR`, `INPUT_DIR`, `DADOS_DIR` e `CANDIDATAS` na primeira célula de código de cada notebook.**

## Referências

- Saha, A., Basu, S. e Datta, A. (2023). Random Forests for spatially dependent data. *Journal of the American Statistical Association*.
- Material da disciplina CAP-423 (https://github.com/CAP423/cap423-slides).