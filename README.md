# Portfólio de Ciência de Dados e Machine Learning

Coletânea de notebooks de Análise Exploratória de Dados (EDA), pré-processamento, Feature Engineering e modelagem preditiva (classificação, regressão e NLP) desenvolvidos em Python com bases reais e competições do Kaggle.

## Projetos e Competições

| Diretório | Problema | Técnicas e Modelos |
| :--- | :--- | :--- |
| `sao_paulo/` | Previsão de preços de aluguéis em São Paulo | EDA, limpeza de dados, Regressão |
| `house-prices/` | House Prices — Advanced Regression Techniques (Kaggle) | Feature Engineering, Regressão, validação cruzada |
| `titanic/` | Titanic — Machine Learning from Disaster (Kaggle) | Classificação supervisionada, tratamento de nulos, ensembles |
| `aero_titanic/` | Spaceship Titanic (Kaggle) | Feature Engineering, classificação tabular, tuning |
| `cardiac/` | Predição de doenças cardiovasculares | EDA, classificação binária, métricas clínicas |
| `finacas/` | Predição de inadimplência de empréstimos | Árvores de Decisão e Random Forest |
| `e-commerce/` | Análise de comportamento de clientes de e-commerce | Regressão Linear e métricas de regressão |
| `publicidade/` | Predição de cliques em anúncios digitais | Regressão Logística e matriz de confusão |
| `tweets/` | Classificação de tweets de desastres (Kaggle) | NLP, vetorização de texto e classificação |
| `contradictory-my-dear-watson/` | Inferência em linguagem natural multilíngue (Kaggle) | Datasets de referência para NLP |

## Stack

- Python 3
- Pandas, NumPy, SciPy
- Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook

## Como Executar

```bash
git clone https://github.com/uservlrz/ML-aluguel.git
cd ML-aluguel

python -m venv venv
venv\Scripts\activate  # Windows

pip install pandas numpy scipy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```
