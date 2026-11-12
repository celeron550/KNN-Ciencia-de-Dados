# Diagnóstico de Doenças Cardiovasculares com KNN (K-Nearest Neighbors)

Este projeto foi desenvolvido como uma mini-aula prática para a disciplina de **Ciência de Dados (DCA3501)** no Departamento de Engenharia de Computação e Automação da **Universidade Federal do Rio Grande do Norte (UFRN)**.

O objetivo é aplicar o algoritmo de Aprendizado de Máquina Supervisionado **KNN** para diagnosticar se um paciente possui ou não problemas cardíacos, utilizando dados clínicos e comportamentais.

## Autores
- **Félix Luiz Garção Filho**
- **Alan César Rebouças de Araújo Carvalho**

## Visão Geral da Técnica (KNN)
O **KNN (K-Nearest Neighbors)** é um algoritmo clássico de aprendizado supervisionado simples e intuitivo. Ele classifica novos elementos com base na proximidade de suas características em relação aos dados já rotulados do conjunto de treinamento. 

Para este projeto, foi utilizada a **distância euclidiana** para medir a proximidade entre os pontos:

$$d(p,q) = \sqrt{\sum_{i=1}^{n}(p_i-q_i)^2}$$

## O Dataset
Os dados foram obtidos do Kaggle ([Cardiovascular Disease Dataset](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset)) e possuem **70.000 registros** com 12 atributos principais após tratamento preliminar:

*   **Atributos Clínicos**: Idade (convertida de dias), Altura, Peso, Pressão Arterial Sistólica (`ap_hi`), Pressão Arterial Diastólica (`ap_lo`), Nível de Colesterol e Nível de Glicose.
*   **Atributos Comportamentais**: Gênero, Fumante (`smoke`), Consumo de Álcool (`alco`) e Atividade Física (`active`).
*   **Variável Alvo**: `cardio` (0 = Saudável, 1 = Com problema cardiovascular). O dataset é balanceado (aproximadamente 50% para cada classe).

## Pré-processamento dos Dados
Como o KNN é sensível à escala das variáveis, os dados passaram pelas seguintes etapas:
1.  **Remoção de identificadores inúteis** (coluna `id`).
2.  **Padronização das variáveis numéricas** com `StandardScaler` (colocando idade, altura, peso e pressão na mesma escala).
3.  **Codificação de variáveis categóricas** utilizando a técnica de *One-Hot Encoding* (`OneHotEncoder`).
4.  Divisão do dataset em **70% para treino** e **30% para teste**, mantendo a proporção de classes (*stratify*).

## Implementação e Otimização do Modelo
O hiperparâmetro **K** (número de vizinhos) foi otimizado buscando maximizar a métrica de **Recall** (Sensibilidade) no intervalo de K=[1, 20]. 
*   **K Ótimo encontrado**: 19 vizinhos.
*   **Métrica de Distância**: Euclidiana.
*   **Pesos**: Baseados na distância (`weights='distance'`).

## Resultados obtidos
O modelo final alcançou uma **acurácia geral de 66%**.

* **Discussão**: O KNN obteve um desempenho inicial aceitável. Como o modelo é altamente sensível a ruídos e *outliers* em dados médicos de alta variabilidade, abordagens futuras podem focar na filtragem de valores discrepantes nas pressões sanguíneas e aplicação de técnicas de redução de dimensionalidade (como PCA).

## Tecnologias Utilizadas
*   Python 3
*   Pandas & NumPy (Manipulação de dados)
*   Scikit-Learn (Modelagem e Pré-processamento)
*   Matplotlib & Seaborn (Visualização de dados)
