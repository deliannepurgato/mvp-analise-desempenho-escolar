# MVP — Análise de desempenho escolar

Projeto desenvolvido para a disciplina **Análise de Dados e Boas Práticas**, da pós-graduação em Ciência de Dados da PUC-Rio.

**Autora:** Delianne Fernandes Purgato

## Objetivo

Realizar uma análise exploratória de fatores associados ao desempenho escolar, verificando a qualidade dos dados e documentando as decisões de pré-processamento.

O trabalho é descritivo e exploratório, sem treinamento de modelos de aprendizado de máquina.

## Perguntas da análise

- **H1:** Qual é a relação entre horas de estudo e nota da prova?
- **H2:** Qual é a relação entre frequência escolar e nota da prova?
- **H3:** Como as notas variam entre os níveis de acesso a recursos educacionais?
- **H4:** Como as notas se distribuem entre escolas públicas e privadas?

## Dados utilizados

A base **Student Performance Factors** contém **6.607 registros e 20 variáveis**, sendo sete numéricas e treze categóricas.

- **Fonte:** [Student Performance Factors — Kaggle](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors)
- **Arquivo:** 'StudentPerformanceFactors.csv'
- **Data de obtenção:** 15/11/2026
- **Recorte:** arquivo completo, sem amostragem.

O período e o local de referência dos registros não foram confirmados na documentação consultada. Uma referência complementar descreve a base como sintética. Os resultados são utilizados para fins didáticos e não devem ser generalizados para estudantes ou escolas reais.

## Etapas realizadas

1. Definição do problema e das perguntas.
2. Documentação da fonte e do dicionário de variáveis.
3. Carregamento e preservação dos dados originais.
4. Verificação de tipos, ausências, duplicidades e valores extremos.
5. Cálculo de estatísticas descritivas e frequências.
6. Construção e interpretação de histogramas, gráficos de dispersão e boxplots.
7. Comparação de alternativas e preparação dos dados.
8. Validação da base preparada e apresentação das conclusões.

## Decisões de pré-processamento

- **D1 — Nota 101:** comparação dos resultados com e sem o registro. A nota foi mantida diante da incerteza sobre a escala da prova.
- **D2 — Ausências:** preenchimento de 235 campos vazios nas variáveis `Teacher_Quality`, `Parental_Education_Level` e `Distance_from_Home` com o marcador “Não informado”.
- **D3 — Valores extremos:** identificação pelo intervalo interquartil (IQR) e manutenção dos valores, pois a sinalização estatística não comprova erro.

Os dados originais foram preservados. A base preparada manteve **6.607 registros e 20 colunas**, sem alterações nas cinco variáveis centrais das perguntas.

Não foram aplicadas normalização ou padronização, pois a análise utiliza as unidades originais das variáveis. Não houve divisão em treino e teste, já que não foi realizada avaliação preditiva.

## Principais resultados

| Pergunta | Resultado descritivo |
|---|---|
| H1 | Associação linear positiva entre horas de estudo e nota: Pearson de 0,445. |
| H2 | Associação linear positiva entre frequência e nota: Pearson de 0,581. |
| H3 | Médias de 66,20, 67,13 e 68,09 pontos nos níveis baixo, médio e alto de acesso a recursos. |
| H4 | Médias próximas entre escolas públicas e privadas: 67,21 e 67,29 pontos, respectivamente. |

As associações observadas não comprovam causalidade. As comparações entre grupos não demonstram significância ou equivalência estatística.

## Como executar

1. Acesse o [Abrir notebook no Google Colab](https://colab.research.google.com/github/deliannepurgato/mvp-analise-desempenho-escolar/blob/main/An%C3%A1lise_de_Dados_e_Boas_Pr%C3%A1ticas.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/deliannepurgato/mvp-analise-desempenho-escolar/blob/main/An%C3%A1lise_de_Dados_e_Boas_Pr%C3%A1ticas.ipynb)
2. Para executar, faça login em uma conta Google e, se necessário, salve uma cópia do notebook no seu Drive.
3. Conecte-se a um ambiente de execução.
4. Execute todas as células na ordem, desde o início.

O CSV é carregado diretamente deste repositório, sem necessidade de upload manual, tokens ou credenciais de acesso aos dados. É necessária conexão com a internet.

A base preparada é gerada pelo próprio código do notebook. Não é necessário um segundo arquivo CSV.

## Bibliotecas utilizadas

- pandas
- matplotlib
- seaborn

As versões do Python e das bibliotecas são registradas na seção 3 do notebook.

## Referências

- [Student Performance Factors — Kaggle](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors).
- [Exploring Predictive Insights on Student Success Using Explainable Machine Learning: A Synthetic Data Study](https://www.mdpi.com/2078-2489/16/9/763). Information, 2025.
- Materiais das aulas e template da disciplina Análise de Dados e Boas Práticas — PUC-Rio.
