# MVP Sprint 1 - Análise de Fraude em Cartões

Projeto de análise de dados voltado à identificação de padrões em transações fraudulentas, por meio de Análise Exploratória de Dados (EDA) e pré-processamento, com o objetivo de compreender as características das fraudes e gerar insights relevantes.

Desenvolvido como MVP da disciplina de Análise de Dados e Boas Práticas.

**Autor:** Heitor Reyes Sanches

## Dataset

[Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

- 284.807 transações, coletadas ao longo de 48 horas
- Apenas 0,17% são fraudes (492 casos) dataset fortemente desbalanceado

### Variáveis

- `Time`: tempo da transação
- `V1 - V28`: componentes PCA (anonimizadas)
- `Amount`: valor da transação
- `Class`: 0 (normal), 1 (fraude)

## Hipóteses investigadas

- As fraudes ocorrem com maior frequência em determinados horários do dia?
- Existe correlação significativa entre as componentes PCA (V1-V28) e a ocorrência de fraude?
- As fraudes apresentam valores de transação (`Amount`) mais dispersos/extremos do que as legítimas?

## Estratégias de análise e pré-processamento

- Estatísticas descritivas, histogramas, boxplots e matriz de correlação para caracterizar as variáveis
- Transformação `log1p` no `Amount` para corrigir a assimetria causada por outliers
- Comparação entre `MinMaxScaler` e `StandardScaler` na normalização/padronização das features
- `train_test_split` (80/20) com `stratify=y`, necessário pelo desbalanceamento das classes
- Fit dos scalers feito apenas no conjunto de treino, evitando vazamento de dados para o teste
- Extração da feature `hour` a partir de `Time`, transformando segundos corridos em hora do dia

## Principais Resultados

- `Time` bruto tem pouco poder discriminatório entre fraude e transação legítima; já a `hour` extraída revela picos de fraude às 2h e às 11h
- `MinMaxScaler` se mostrou inadequado para `Amount`, pois os poucos valores extremos esmagam a maioria dos dados perto de zero; `log1p` + `StandardScaler` resolveu o problema
- Fraudes concentram mais valores baixos e dispersos em `Amount`, enquanto os maiores outliers de valor aparecem nas transações legítimas
- Nenhuma componente PCA isolada tem correlação forte com `Class` (máxima ~0,33), mas V17, V14 e V12 se destacam entre as mais relevantes a detecção de fraude depende da combinação de múltiplas features
- As três hipóteses levantadas foram confirmadas pela análise
