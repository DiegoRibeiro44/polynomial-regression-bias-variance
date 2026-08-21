# Polynomial Regression — Bias e Variância

Experimento visual para demonstrar **underfitting** e **overfitting** com regressão polinomial sobre uma função senoidal com ruído.

## Problema resolvido

Mostrar como o grau do polinômio afeta o erro dentro e fora da amostra (compromisso viés–variância).

## Abordagem

- geração de dados sintéticos (função senoidal com ruído);
- separação entre treino e teste;
- ajuste de regressões polinomiais de graus variados;
- comparação visual das previsões e do erro RMSE.

## Stack

- Python 3.10+
- numpy, matplotlib, scikit-learn

## Estrutura

```text
polynomial-regression-bias-variance/
├── README.md
├── requirements.txt
├── .gitignore
├── outputs/
└── src/
    └── polynomial_regression_bias_variance.py
```

## Dados

Nenhum arquivo externo — os dados são **gerados sinteticamente** em tempo de execução.

## Como executar

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux/macOS
pip install -r requirements.txt
python src/polynomial_regression_bias_variance.py
```

## Resultado esperado

O script exibe (via `plt.show()`) os gráficos de treino e teste com a curva estimada e imprime as métricas de erro.
