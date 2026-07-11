# 🌿 Previsão de Emissão de CO₂ em Veículos

Projeto de ciência de dados para análise exploratória e previsão de emissão de CO₂ (g/km)
em veículos, com base em dados públicos de veículos canadenses disponíveis no Kaggle.

O projeto inclui uma aplicação interativa desenvolvida com **Streamlit**, permitindo
explorar os dados visualmente e realizar previsões com o modelo treinado.

Desenvolvido por [Enrik Gomes](https://github.com/enrikgomes).

---

## 📊 Sobre o dataset

- **Fonte:** [Kaggle — CO2 Emission by Vehicles](https://www.kaggle.com/datasets/debajyotipodder/co2-emission-by-vehicles)
- **Origem dos dados:** Government of Canada — Open Data
- **Período:** anos de modelo de 2005 a 2024
- **Target:** `co2_emissions_g_km` — emissão de CO₂ em gramas por quilômetro

---

## 🤖 Modelos utilizados

O projeto avalia e compara os seguintes modelos de regressão:

- `DummyRegressor` (baseline)
- `LinearRegression`
- `Lasso` e `Ridge`
- `DecisionTreeRegressor`
- `LGBMRegressor`
- `XGBRegressor`
- `LinearSVR`
- `KNeighborsRegressor`

A otimização de hiperparâmetros foi realizada com `GridSearchCV`, utilizando `KFold`
com 5 splits e `RMSE` como métrica de seleção do melhor modelo.

---

## 🗂️ Organização do projeto

```
├── .gitignore              <- Arquivos e diretórios ignorados pelo Git
├── ambiente.yml            <- Dependências para reprodução do ambiente (conda)
├── LICENSE                 <- Licença do projeto
├── README.md               <- Documentação principal do projeto
|
├── dados                   <- Arquivos de dados do projeto (CSVs de origem)
|
├── modelos                 <- Modelo treinado e serializado (.joblib)
|
├── notebooks               <- Notebooks Jupyter do projeto
│   ├── 01-eg-bases.ipynb    <- Coleta, limpeza e consolidação dos dados
│   ├── 02-eg-eda.ipynb      <- Análise exploratória de dados (EDA)
│   └── 03-eg-modelos.ipynb  <- Treinamento, avaliação e exportação do modelo
│
│   └── src                 <- Código-fonte de suporte
│       ├── __init__.py     <- Torna a pasta um módulo Python
│       ├── auxiliares.py   <- Funções auxiliares (ex.: tabela de coeficientes)
│       ├── config.py       <- Caminhos e configurações do projeto
│       ├── graficos.py     <- Funções para visualizações
│       └── models.py       <- Funções utilitárias para treino e validação dos modelos
|
├── referencias             <- Dicionário de dados e materiais de referência
|
└── home.py                 <- Aplicação Streamlit (EDA interativo + previsão)
```

> Os arquivos gerados pelo pipeline (`dados/*.parquet` e a pasta `relatorios/`)
> não são versionados — são recriados ao executar os notebooks.

---

## ⚙️ Configuração do ambiente

1. Clone o repositório:

    ```bash
    git clone https://github.com/enrikgomes/NOME_DO_REPOSITORIO
    cd NOME_DO_REPOSITORIO
    ```

2. Crie e ative o ambiente conda:

    ```bash
    conda env create -f ambiente.yml
    conda activate emissao-co2
    ```

3. Execute os notebooks na ordem numérica para reproduzir o pipeline completo:
   - `01-eg-bases.ipynb` → processamento dos dados
   - `02-eg-eda.ipynb` → análise exploratória
   - `03-eg-modelos.ipynb` → treinamento e exportação do modelo

4. Para rodar a aplicação Streamlit localmente:

    ```bash
    streamlit run home.py
    ```

---

## 🛠️ Tecnologias utilizadas

- **Python 3.x**
- **Pandas** e **NumPy** — manipulação de dados
- **Scikit-learn** — pré-processamento e modelos de ML
- **LightGBM** e **XGBoost** — gradient boosting
- **Plotly** — visualizações interativas
- **Streamlit** — aplicação web interativa
- **Joblib** — serialização do modelo

---

## 👤 Autor

**Enrik Gomes**
- GitHub: [github.com/enrikgomes](https://github.com/enrikgomes)
