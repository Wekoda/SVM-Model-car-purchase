# Análise de Propensão à Compra de Carros com Support Vector Machine (SVM)

## 🎯 Objetivo do Projeto

Este projeto, parte do **MÓDULO 39 - Exercicio - Aplicando SVM**, tem como objetivo aplicar o algoritmo de classificação Support Vector Machine (SVM) para prever a propensão de clientes comprarem um carro. O trabalho inclui:

1.  Pré-processamento e limpeza de dados.
2.  Treinamento de dois modelos SVM com diferentes *kernels* (Linear e Polinomial).
3.  Avaliação e comparação do desempenho de cada modelo, incluindo uma comparação com o modelo XGBoost da atividade anterior.

## 📂 Base de Dados

O dataset utilizado é a **Base de Propensão à Compra de Carros** (`CARRO_CLIENTES.csv`), contendo informações de clientes, como ID, Gênero, Idade, Salário Anual e se o cliente comprou um carro (`Purchased`).

**Colunas Chave:**

| Coluna | Descrição |
| :--- | :--- |
| `User ID` | Identificador do cliente (removido no pré-processamento) |
| `Gender` | Gênero do cliente |
| `Age` | Idade do cliente |
| `AnnualSalary` | Salário anual do cliente |
| `Purchased` | Variável alvo (0: Não Comprou, 1: Comprou) |

## 🛠️ Metodologia

O fluxo de trabalho seguiu as seguintes etapas principais:

1.  **Carregamento e Limpeza de Dados:** A base de dados foi carregada, verificada quanto a tipos de dados e ausência de valores nulos (nenhum encontrado). A coluna `User ID` foi removida.
2.  **Pré-processamento:**
    * A coluna categórica `Gender` foi codificada para valores numéricos (0 e 1) utilizando `LabelEncoder`.
    * Os dados foram divididos em conjuntos de treino e teste (75% e 25%, respectivamente).
    * As variáveis numéricas (`Age`, `AnnualSalary`) foram escalonadas utilizando `StandardScaler` para garantir o bom funcionamento do modelo SVM.
3.  **Treinamento do Modelo SVM:**
    * **Modelo 1:** SVM com **Kernel Linear** (`kernel='linear'`).
    * **Modelo 2:** SVM com **Kernel Polinomial** (`kernel='poly'`).

## 📊 Resultados e Avaliação

Ambos os modelos SVM foram avaliados quanto à Acurácia, Relatório de Classificação (Precision, Recall, F1-Score) e Matriz de Confusão no conjunto de teste.

### SVM com Kernel Linear

| Métrica | Valor |
| :--- | :--- |
| **Acurácia** | **83.2%** |

| Classe | Precision | Recall | F1-Score |
| :--- | :--- | :--- | :--- |
| Não Comprou (0) | 0.82 | 0.93 | 0.87 |
| **Comprou (1)** | 0.86 | **0.69** | 0.77 |

### SVM com Kernel Polinomial (Poly)

| Métrica | Valor |
| :--- | :--- |
| **Acurácia** | **85.2%** |

| Classe | Precision | Recall | F1-Score |
| :--- | :--- | :--- | :--- |
| Não Comprou (0) | 0.82 | 0.97 | 0.89 |
| **Comprou (1)** | 0.93 | **0.68** | 0.79 |

## 📝 Conclusão

A comparação entre os modelos revela nuances importantes no desempenho:

* **SVM Linear vs. SVM Polinomial:** O modelo com **Kernel Linear** alcançou um *Recall* ligeiramente superior para a classe de interesse (**Comprou = 1**: 69%), mas teve uma Acurácia geral inferior (85.2%). O modelo **Polinomial** obteve uma Acurácia maior (85.2%) e um *Recall* pior com (68%) para a classe "Comprou".

* **Comparação com XGBoost (Atividade Anterior):** O modelo XGBoost apresentou resultados superiores, alcançando um *Recall* de 90% para os clientes que realizaram a compra e uma linha de linearidade superior em comparação com o SVM.
