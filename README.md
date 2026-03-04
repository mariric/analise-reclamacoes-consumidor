# 📊 Projeto de Machine Learning - Reclamações Consumidor.gov

## 🎯 Objetivo

Desenvolver um modelo de Machine Learning para prever se uma reclamação
registrada na base do Consumidor.gov será **atendida ou não atendida**,
utilizando técnicas de:

-   Processamento de Linguagem Natural (NLP)
-   Classificação supervisionada
-   Análise exploratória de dados
-   Avaliação de métricas (Accuracy, Precision, Recall, F1-score)

------------------------------------------------------------------------

## 🗂️ Base de Dados

Base pública do **Consumidor.gov**, contendo informações como:

-   Empresa reclamada
-   Texto da reclamação
-   Área
-   Assunto
-   Situação da reclamação (Atendida / Não atendida)

------------------------------------------------------------------------

## 🔎 Etapas do Projeto

### 1️⃣ Análise Exploratória (EDA)

-   Distribuição das classes
-   Empresas com maior volume de reclamações
-   Balanceamento da variável alvo

### 2️⃣ Pré-processamento

-   Limpeza de texto
-   Vetorização com TF-IDF
-   Separação em treino e teste

### 3️⃣ Modelagem

Modelo 1: - Algoritmo de classificação - Treinamento com dados
vetorizados

### 4️⃣ Avaliação

Resultados obtidos:

-   Accuracy ≈ 62%
-   Melhor desempenho na classe "Não atendida"

Métricas analisadas: - Precision - Recall - F1-score - Matriz de
confusão

------------------------------------------------------------------------

## 📈 Resultados

O modelo apresentou cerca de **62% de acurácia**, com melhor capacidade
de identificar reclamações não atendidas.

Isso indica potencial para melhorias futuras com: - Balanceamento de
classes - Teste de novos algoritmos - Engenharia de atributos - Ajuste
de hiperparâmetros

------------------------------------------------------------------------

## 🚀 Próximos Passos

-   Testar modelos como Random Forest e XGBoost
-   Aplicar técnicas de balanceamento (SMOTE)
-   Criar pipeline estruturado
-   Deploy do modelo
-   Versionamento no GitHub

------------------------------------------------------------------------

## 🛠️ Tecnologias Utilizadas

-   Python
-   Pandas
-   Scikit-learn
-   NLP (TF-IDF)
-   Matplotlib / Seaborn

------------------------------------------------------------------------

## 👩🏾‍💻 Autora

Projeto desenvolvido como prática de Machine Learning aplicada a dados
reais do consumidor brasileiro.
