# Triagem-TEA-
# Triagem de Autismo

## Descrição do Projeto

Este projeto tem como objetivo desenvolver um modelo de Machine Learning capaz de prever a presença de Transtorno do Espectro Autista (TEA) com base em um conjunto de características coletadas. O foco principal é a aplicação de técnicas de pré-processamento de dados, análise exploratória e modelagem preditiva utilizando árvores de decisão.

## Conjunto de Dados

O conjunto de dados utilizado, `Autism_Data.arff`, contém informações relevantes para a triagem de autismo. Ele inclui 10 perguntas de pontuação (A1_Score a A10_Score) que avaliam diferentes aspectos relacionados ao TEA, além de características demográficas como idade, gênero, etnia, histórico de icterícia e autismo na família. A variável alvo é `Class/ASD`, indicando a presença (YES) ou ausência (NO) de autismo.

## Metodologia

O projeto segue as seguintes etapas:

### 1. Limpeza e Pré-processamento de Dados

*   **Carregamento e Inspeção**: O dataset foi carregado utilizando a biblioteca `pandas`, com tratamento inicial de valores ausentes representados por '?'.
*   **Tratamento de Valores Nulos**: Colunas como `age`, `ethnicity` e `relation` apresentavam valores nulos. Para `age`, outliers foram substituídos por `NaN` e, em seguida, todos os `NaN` foram preenchidos com a mediana da coluna. Para `ethnicity` e `relation`, os valores nulos foram preenchidos com a moda.
*   **Renomeação e Padronização de Colunas**: Colunas com erros de digitação (`jundice`, `contry_of_res`) foram corrigidas para `jaundice` e `country_of_res`, respectivamente. Todas as colunas foram padronizadas para letras minúsculas.
*   **Remoção de Colunas Irrelevantes**: As colunas `age_desc`, `used_app_before`, `country_of_res` e `relation` foram removidas por serem consideradas irrelevantes para a modelagem ou por apresentarem alta cardinalidade e muitos valores nulos que poderiam introduzir ruído.
*   **Codificação de Variáveis Categóricas**: Variáveis binárias (`gender`, `jaundice`, `austim`, `class_asd`) foram convertidas para representação numérica (0 e 1) usando Label Encoding. A coluna `ethnicity` foi tratada com One-Hot Encoding para evitar a introdução de uma ordem artificial entre as categorias.

### 2. Análise Exploratória de Dados (EDA)

*   **Distribuição da Variável Alvo**: Foi realizada uma análise da distribuição da variável `class_asd`, revelando um desbalanceamento significativo, com mais casos de 

não-autismo (0) do que de autismo (1). Isso indica a necessidade de técnicas de balanceamento de classes durante a modelagem.
*   **Matriz de Correlação**: Uma matriz de correlação foi gerada para visualizar as relações entre as diferentes características do dataset, ajudando a identificar variáveis com alta correlação positiva ou negativa.

### 3. Modelagem Preditiva

*   **Divisão dos Dados**: O dataset foi dividido em conjuntos de treino (70%) e teste (30%) usando `train_test_split`, com estratificação para garantir que a proporção das classes da variável alvo fosse mantida em ambos os conjuntos.
*   **Modelo de Árvore de Decisão**: Um modelo `DecisionTreeClassifier` foi instanciado e treinado com os seguintes parâmetros:
    *   `max_depth=5`: Profundidade máxima da árvore para evitar overfitting.
    *   `min_samples_leaf=10`: Número mínimo de amostras que uma folha deve ter.
    *   `min_samples_split=20`: Número mínimo de amostras necessárias para dividir um nó interno.
    *   `criterion='entropy'`: Critério de divisão baseado na entropia para medir a qualidade da divisão.
    *   `class_weight='balanced'`: Para lidar com o desbalanceamento das classes, atribuindo pesos maiores à classe minoritária.
    *   `random_state=42`: Para reprodutibilidade dos resultados.

### 4. Avaliação do Modelo

O desempenho do modelo foi avaliado utilizando as seguintes métricas:

*   **Matriz de Confusão**: Fornece uma visão detalhada dos verdadeiros positivos, verdadeiros negativos, falsos positivos e falsos negativos.
*   **Acurácia**: Proporção de previsões corretas sobre o total de previsões.
*   **Precisão**: Proporção de verdadeiros positivos sobre o total de positivos previstos.
*   **Recall**: Proporção de verdadeiros positivos sobre o total de positivos reais.
*   **F1-score**: Média harmônica da precisão e do recall, útil para datasets desbalanceados.

## Resultados

O modelo de Árvore de Decisão treinado apresentou as seguintes métricas de avaliação no conjunto de teste:

*   **Matriz de Confusão**:
    ```
    [[155   0]
     [  0  57]]
    ```
*   **Acurácia**: 1.0
*   **Precisão**: 1.0
*   **Recall**: 1.0
*   **F1-score**: 1.0

Estes resultados indicam que o modelo alcançou um desempenho perfeito no conjunto de teste, o que pode sugerir um possível overfitting ou que o dataset é linearmente separável e o modelo conseguiu aprender as regras de forma ideal. Uma validação cruzada ou testes com dados novos seriam recomendados para confirmar a generalização do modelo.

## Como Executar o Projeto

1.  **Pré-requisitos**: Certifique-se de ter Python 3.x instalado, juntamente com as bibliotecas `pandas`, `numpy`, `matplotlib`, `seaborn` e `scikit-learn`.
2.  **Extrair o arquivo**: Descompacte o arquivo `triagem_austismo.rar`.
3.  **Navegar até o diretório**: Abra um terminal e navegue até o diretório `triagem_austismo/Notebooks`.
4.  **Abrir o Notebook Jupyter**: Execute o comando `jupyter notebook` e abra o arquivo `autism_screening.ipynb`.
5.  **Executar as células**: Siga as células do notebook para executar o pré-processamento, análise e modelagem do projeto.

## Autor

**Manus AI**

## Licença

Este projeto está licenciado sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes. (Nota: O arquivo LICENSE não foi fornecido no anexo, esta é uma sugestão de licença comum para projetos de código aberto.)
