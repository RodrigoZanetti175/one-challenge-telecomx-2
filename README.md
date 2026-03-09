# 📡 TelecomX — Análise e Predição de Churn

Projeto de análise de dados e modelagem preditiva desenvolvido como parte do challenge da [Alura](https://www.alura.com.br/), com foco na identificação dos fatores que levam clientes a cancelar seus serviços (*churn*) em uma empresa de telecomunicações fictícia.

---

## 📋 Sobre o Projeto

A evasão de clientes é um dos principais desafios do setor de telecomunicações. Este projeto tem como objetivo:

- Analisar o perfil dos clientes que evadem vs. os que permanecem ativos.
- Identificar as variáveis com maior correlação com o churn.
- Construir e avaliar modelos preditivos de classificação.
- Propor estratégias de retenção baseadas nos resultados obtidos.

O dataset utilizado contém informações de aproximadamente **7.000 clientes**, incluindo dados contratuais, demográficos, de serviços contratados e de faturamento.

---

## 🗂️ Estrutura do Repositório

```
challenge-telecom-x2/
│
├── TelecomX-2.ipynb                  # Notebook principal com toda a análise
├── dados_telecomX_normalizados.csv   # Dataset pré-processado
└── README.md
```

---

## 🔧 Tecnologias e Bibliotecas

| Biblioteca | Uso |
|---|---|
| `pandas` | Manipulação e análise dos dados |
| `matplotlib` | Visualizações e gráficos |
| `scikit-learn` | Encoding, modelagem e avaliação |
| `numpy` | Operações numéricas auxiliares |

### Módulos do scikit-learn utilizados

- `OneHotEncoder` — codificação de variáveis categóricas
- `MinMaxScaler` — normalização para o KNN
- `train_test_split` — divisão treino/teste estratificada
- `KNeighborsClassifier` — modelo KNN
- `DecisionTreeClassifier` — modelo Árvore de Decisão
- `RandomForestClassifier` — modelo Random Forest
- `permutation_importance` — importância de variáveis para o KNN
- `accuracy_score`, `precision_score`, `recall_score`, `f1_score`, `confusion_matrix` — métricas de avaliação

---

## 📊 Etapas da Análise

1. **Preparação dos dados** — leitura do CSV, remoção de colunas irrelevantes, tratamento de nulos e encoding de variáveis binárias (Yes/No → 1/0).
2. **Análise de desequilíbrio de classes** — verificação da proporção de churn vs. ativos e diagnóstico de impacto nos modelos.
3. **Análise de correlação** — one-hot encoding com sklearn e cálculo de correlação de Pearson de todas as variáveis com o churn.
4. **Remoção de variáveis de baixa correlação** — filtragem com threshold configurável para reduzir ruído.
5. **Análise direcionada** — gráficos específicos para as variáveis de maior impacto (barras, boxplots, taxas de churn por categoria).
6. **Modelagem preditiva** — treinamento de KNN, Árvore de Decisão e Random Forest com divisão 80/20.
7. **Avaliação dos modelos** — comparação por Acurácia, Precisão, Recall, F1-score e Matrizes de Confusão; diagnóstico de overfitting/underfitting.
8. **Análise de importância de variáveis** — Permutation Importance (KNN), Gini Importance (Árvore e Random Forest).
9. **Relatório final** — síntese dos fatores de churn e estratégias de retenção.

---

## 🔑 Principais Fatores de Churn Identificados

- **Tipo de contrato mês a mês** — maior taxa de evasão em relação a contratos anuais/bianuais.
- **Baixo tempo de permanência (tenure)** — risco crítico nos primeiros meses.
- **Pagamento via cheque eletrônico** — associado a maior churn vs. débito automático.
- **Mensalidade elevada** — combinada com tenure baixo, sinal forte de evasão.
- **Fibra óptica** — clientes com esse serviço evadem mais, possivelmente por expectativas mais altas.
- **Ausência de serviços adicionais** — clientes sem `OnlineSecurity`, `TechSupport` e `OnlineBackup` são mais propensos a cancelar.

---

## 🤖 Resultados dos Modelos

Três modelos foram treinados e comparados:

| Modelo | Normalização | Destaque |
|---|---|---|
| KNN (k=5) | MinMaxScaler | Importância via Permutation Importance |
| Árvore de Decisão | — | Alta interpretabilidade |
| Random Forest | — | Melhor equilíbrio F1-score / generalização |

O **Random Forest** foi o modelo com melhor desempenho geral, recomendado para uso em produção.

---

## ▶️ Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/challenge-telecom-x2.git
   cd challenge-telecom-x2
   ```

2. Instale as dependências:
   ```bash
   pip install pandas matplotlib scikit-learn numpy
   ```

3. Abra o notebook:
   ```bash
   jupyter notebook TelecomX-2.ipynb
   ```

4. Execute as células em ordem sequencial.

---

## 📝 Licença

Este projeto foi desenvolvido para fins educacionais como parte do programa de challenges da Alura.
