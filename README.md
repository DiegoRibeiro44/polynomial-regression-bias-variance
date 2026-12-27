# Polynomial Regression — Bias e Variância

Experimento visual para demonstrar **underfitting** e **overfitting** com regressão polinomial sobre uma função senoidal com ruído.

## Problema resolvido

Mostrar como o grau do polinômio afeta o erro dentro e fora da amostra (compromisso viés–variância).

## Abordagem

- geração de dados sintéticos (função senoidal com ruído);
- separação entre treino e teste;
- ajuste de regressões polinomiais de graus variados;
- comparação visual das previsões e do erro RMSE para o grau 9;
- tabela de RMSE dentro e fora da amostra para graus de 1 a 8, com regressão simples, Ridge (L2) e Lasso (L1).

## Stack

- Python 3.10+
- numpy, matplotlib, scikit-learn (1.7 ou superior)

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

O script exibe (via `plt.show()`) os gráficos de treino e teste com a curva estimada; feche cada janela para a execução continuar. Em seguida imprime os coeficientes do polinômio de grau 9 e a tabela de RMSE por grau:

| Grau | Simples (treino) | Simples (teste) | Ridge (teste) | Lasso (teste) |
|-----:|-----------------:|----------------:|--------------:|--------------:|
| 1 | 0,2984 | 0,6408 | 0,6406 | 0,6398 |
| 3 | 0,1795 | 0,2845 | 0,4240 | 0,3891 |
| 5 | 0,1508 | 0,8159 | 0,2030 | 0,2085 |
| 8 | 0,1000 | 639,3936 | 0,5635 | 0,5656 |

Na regressão simples, o erro de treino sempre cai com o grau, enquanto o erro de teste tem seu mínimo no grau 3 e depois explode: é o *overfitting*. A regularização contém esse crescimento.

## Limitações

- São apenas 10 amostras de treino e 10 de teste, com uma única divisão; os valores mudam bastante com outra semente.
- Os valores de `alpha` de Ridge e Lasso são fixos no código, sem validação cruzada.

## Licença

Código sob a [licença MIT](LICENSE). Dados, enunciados e outros materiais de terceiros seguem os termos de origem.
