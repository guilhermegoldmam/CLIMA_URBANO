# INSTRUÇÕES DE EXECUÇÃO

## Projeto

**GeoModelagem do Potencial Energético e do Microclima Urbano**

Autor: **Guilherme Machado Goldmam**\
Universidade Estadual do Norte Fluminense Darcy Ribeiro (UENF)\
Disciplina: GeoModelagem do Potencial Energético e do Microclima Urbano

------------------------------------------------------------------------

# Objetivo

Este documento descreve como reproduzir integralmente os resultados
apresentados no repositório, conforme solicitado na disciplina.

------------------------------------------------------------------------

# Requisitos

-   Python 3.10+
-   Google Colab (recomendado)
-   Conta gratuita no Roboflow
-   Conta no Copernicus Climate Data Store (CDS)

------------------------------------------------------------------------

# Estrutura do repositório

    GeoModelagem_Acai_Para/

    README.md
    INSTRUCOES_DE_EXECUCAO.md
    requirements.txt
    LICENSE

    docs/
    figuras/
    notebooks/
    relatorio/
    tabelas/

------------------------------------------------------------------------

# Instalação das dependências

Clone o repositório e instale:

``` bash
pip install -r requirements.txt
```

------------------------------------------------------------------------

# Parte 1 -- Geomodelagem Climática

Notebook:

    notebooks/Notebook_01_Analise_Climatica_ERA5.ipynb

O notebook:

-   lê dados ERA5-Land do Copernicus;
-   processa temperatura, precipitação, umidade relativa e velocidade do
    vento;
-   gera mapas sazonais para verão, outono, inverno e primavera;
-   exporta as figuras utilizadas no relatório.

------------------------------------------------------------------------

# Parte 2 -- Visão Computacional

Notebook:

    notebooks/Notebook_02_YOLO_Acai_Barbeiro.ipynb

O notebook:

-   instala o Ultralytics YOLO;
-   conecta ao Roboflow;
-   baixa automaticamente o dataset;
-   treina o modelo;
-   realiza detecções em imagens de teste.

## Roboflow

Substitua

``` python
api_key="YOUR_API_KEY"
```

pela sua chave pessoal.

------------------------------------------------------------------------

# Dataset

O dataset é obtido automaticamente via Roboflow durante a execução do
notebook.

------------------------------------------------------------------------

# Modelo treinado

O arquivo `best.pt` não acompanha este repositório. Caso necessário,
basta executar novamente o notebook para reproduzir o treinamento e
gerar um novo modelo.

------------------------------------------------------------------------

# Resultados esperados

Após executar os notebooks serão produzidos:

-   mapas climáticos;
-   gráficos sazonais;
-   imagens do dataset;
-   imagens anotadas;
-   detecções do modelo YOLO;
-   tabela integrada;
-   figuras utilizadas no relatório.

------------------------------------------------------------------------

# Relatório

O relatório final encontra-se na pasta:

    relatorio/

------------------------------------------------------------------------

# Observações

-   Recomenda-se executar os notebooks na ordem numérica.
-   Os caminhos dos arquivos podem precisar ser ajustados conforme o
    ambiente local.
-   Os dados ERA5-Land exigem acesso ao Copernicus Climate Data Store.

------------------------------------------------------------------------

# Contato

**Guilherme Machado Goldmam**

Mestrado em Clima e Energia

Universidade Estadual do Norte Fluminense Darcy Ribeiro (UENF)
