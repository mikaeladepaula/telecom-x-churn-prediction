# 🤖 Telecom X: Inteligência Preditiva e Prevenção de Churn

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mikaeladepaula/telecom-x-predictive-model/blob/main/TelecomX_Predictive_Model.ipynb)

## 📝 Descrição do Projeto

Dando continuidade à análise estratégica da Telecom X, este segundo módulo foca na construção e validação de **modelos de Machine Learning**. O objetivo central foi deixar de apenas descrever o passado e passar a **prever o futuro**, identificando clientes com alta probabilidade de evasão (Churn) antes que o cancelamento ocorra.

Nesta etapa, apliquei técnicas de engenharia de atributos, balanceamento de dados e avaliação de modelos para entregar uma ferramenta proativa de retenção.

## ⚖️ Comparativo de Modelos

Para encontrar a melhor solução, treinei e comparei dois algoritmos distintos. Minha escolha prioritária foi o **Recall (Sensibilidade)**, garantindo que o modelo seja capaz de "pescar" o maior número possível de clientes em risco.

| Métrica (Classe: Churn) | Regressão Logística (Vencedora) | Random Forest |
| :--- | :---: | :---: |
| **Acurácia Geral** | **80%** | 78% |
| **Recall (Sensibilidade)** | **0.55** | 0.48 |
| **Precisão** | **0.64** | 0.61 |
| **F1-Score** | **0.59** | 0.54 |

### 1. Validação e Comparação dos Modelos
Abaixo, apresento as Matrizes de Confusão para ambos os modelos. Note que a **Regressão Logística** consegue identificar um volume maior de casos reais de Churn (306 vs 269), o que justifica sua escolha para o negócio.

<p align="center">
  <img src="regressao_logistica.png" width="45%" />
  <img src="random_forest.png" width="45%" />
</p>

> *À esquerda: Matriz da Regressão Logística (Vencedora). À direita: Matriz do Random Forest.*

## 📊 Fatores de Influência (Insights de IA)

Através da análise de coeficientes do modelo, identifiquei quais variáveis realmente "movem o ponteiro" da evasão e quais atuam como âncoras de retenção.

![Importância das Variáveis](importancia_variaveis_modelo.png)

* **Risco Crítico (Fibra Óptica):** Identifiquei que o serviço de fibra óptica é o principal gatilho de saída, sugerindo necessidade de auditoria técnica ou revisão de preços.
* **Fator de Proteção (Tenure):** Confirmei matematicamente que o tempo de casa é a maior barreira contra o Churn; cada mês de permanência reduz drasticamente o risco.
* **Perfil High Value:** Clientes com faturamento total elevado estão saindo, o que exige uma régua de relacionamento VIP para proteger as contas mais rentáveis.

---

## 🎯 Conclusões e Estratégias Propostas

Com o modelo preditivo operacional, minhas recomendações estratégicas para a Telecom X são:

* **Intervenção Proativa:** Utilizar a lista de predição para contatar clientes de "Contrato Mensal" que completam 6 meses de base, oferecendo benefícios para migração para planos anuais.
* **Ajuste de Produto:** Investigar a instabilidade técnica da Fibra Óptica, dado que o modelo a apontou como o fator de maior risco.
* **Foco no Onboarding:** Como o tempo de contrato protege o cliente, os primeiros 12 meses devem ter o suporte técnico facilitado e bonificações de fidelidade.

## ✅ Funcionalidades Técnicas

* **Data Preparation**: Encoding de variáveis categóricas e normalização de dados com `StandardScaler`.
* **Data Split**: Divisão estratificada entre treino (70%) e teste (30%) para manter a proporção da classe minoritária.
* **Modelagem**: Implementação e tunagem de `LogisticRegression` e `RandomForestClassifier`.
* **Avaliação**: Geração de `classification_report` e `confusion_matrix` para análise profunda de erros (Falsos Negativos vs. Falsos Positivos).

## 🛠️ Tecnologias Utilizadas

* **Python**: Linguagem principal.
* **Scikit-Learn**: Biblioteca base para todo o ciclo de Machine Learning.
* **Pandas & Numpy**: Manipulação de matrizes e DataFrames.
* **Matplotlib & Seaborn**: Visualização de métricas e importância de variáveis.

## 🚀 Como Utilizar

1. Acesse o repositório e abra o arquivo `TelecomX_Analise_Churn.ipynb`.
2. Você pode visualizar os relatórios e matrizes diretamente pelo GitHub.
3. Para rodar o experimento completo, clique no botão **"Open in Colab"** no topo deste README.

---
## 👩‍💻 Autora

**Mikaela de Paula**

[![GitHub](https://img.shields.io/badge/my_portfolio-000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mikaeladepaula)
