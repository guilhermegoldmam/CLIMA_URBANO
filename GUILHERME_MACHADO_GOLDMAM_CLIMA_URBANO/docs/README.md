# GeoModelagem do Açaí no Pará

![Python](https://img.shields.io/badge/Python-3.x-blue)
![YOLO](https://img.shields.io/badge/YOLO-v11-green)
![ERA5-Land](https://img.shields.io/badge/ERA5-Land-orange)

## Resumo
Projeto científico da disciplina de GeoModelagem do Potencial Energético e do Microclima Urbano (UENF), integrando dados ERA5-Land, geoprocessamento e visão computacional para análise da produção de açaí e detecção do barbeiro.

## Estrutura
```
GeoModelagem_Acai_Para/
├── notebooks
├── figuras
├── tabelas
├── relatorio
└── docs
```

## Tecnologias
Python, Xarray, Pandas, NumPy, GeoPandas, Matplotlib, Cartopy, Shapely, Ultralytics YOLO, Roboflow.

## Notebooks
- Notebook_01_Analise_Climatica_ERA5.ipynb
- Notebook_02_YOLO_Acai_Barbeiro.ipynb

## YOLO
O dataset é baixado automaticamente pelo Roboflow. Caso `best.pt` não esteja presente, basta executar novamente o notebook para regenerar o treinamento.

## Resultados
Mapas sazonais, mosaicos de detecção, gráfico integrado e análise exploratória entre clima e produção.

## Licença
MIT

Autor: Guilherme Machado Goldmam
