# Projeto de IA e Visualização de Dados

Projeto acadêmico desenvolvido em Python para tratamento, análise, visualização e modelagem de dados educacionais.

## Objetivo

Explorar um conjunto de dados de estudantes e aplicar técnicas de análise de dados e Machine Learning para:

- realizar limpeza e preparação dos dados;
- analisar resultados e participação em fóruns;
- visualizar distribuições e relações entre variáveis;
- classificar resultados dos alunos;
- prever a nota total;
- identificar grupos de alunos por meio de clustering.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Técnicas utilizadas

### Tratamento e análise de dados
- tratamento de valores ausentes;
- conversão de tipos;
- codificação de variável categórica;
- estatística descritiva;
- análise de correlação.

### Visualização
- gráficos de barras;
- boxplots;
- gráfico de dispersão.

### Machine Learning

**Classificação**
- Decision Tree
- K-Nearest Neighbors (KNN)

**Regressão**
- Regressão Linear
- Random Forest Regressor

**Redução de dimensionalidade**
- PCA

**Clustering**
- K-Means com 3 grupos

## Estrutura

```text
projeto-ia-visualizacao-dados/
├── analise_ia_visualizacao.py
├── README.md
├── requirements.txt
├── .gitignore
└── data/
    └── dados.csv
```

## Como executar

O projeto foi desenvolvido originalmente no Google Colab.

### 1. Instale as dependências

```bash
pip install -r requirements.txt
```

### 2. Execute o projeto

O código espera o arquivo `dados.csv` dentro da pasta `data/`.

Se executar localmente, ajuste a leitura do arquivo no código para:

```python
df = pd.read_csv("data/dados.csv")
```

No Google Colab, você pode fazer upload do arquivo e manter:

```python
df = pd.read_csv("dados.csv")
```

## Sobre os dados

O conjunto de dados contém informações relacionadas ao desempenho acadêmico e à participação dos estudantes em fóruns.

O projeto utiliza essas informações para realizar análises exploratórias e aplicar diferentes técnicas de Machine Learning.

## Destaques para portfólio

Este projeto demonstra experiência prática com:

- Python;
- manipulação e tratamento de dados;
- análise exploratória;
- visualização de dados;
- classificação;
- regressão;
- aprendizado não supervisionado;
- avaliação de modelos;
- redução de dimensionalidade.

## Contexto

Projeto acadêmico desenvolvido como atividade prática de IA e Visualização de Dados.
