Para o desenvolvimento deste projeto, utilizei o método tradicional de modelagem por Regressão Logística, um approach amplamente aceito no mercado por sua boa interpretabilidade, estabilidade e caráter mais conservador.


Etapas do Projeto:

1 - Verificação da Estabilidade Temporal (volumetria e taxa de evento(Bad Rate) )

2 - Validação Cruzada - out-of-time

3 - Data Prep

      - Tratamento de Nulos

4 - Seleção de Variáveis com XGboost

5 - Categorização de variáveis contínuas

      - Avaliação das numéricas com cardinalidade inferior a 20.

      - Processo de Binning com árvore de decisão para as numéricas com cardinalidade acima de 20.

6 - Verificação da estabilidade da taxa de evento por categoria e por safra

7 - Verificação de ordenação das variáveis tratadas

8 - Treinamento do Modelo

9 - Score Card

10 - Ordenação das faixas do Score

11 - Análise da estabilidade do KS e do Gini.



Neste projeto foi gerado artefatos de implantação, com a biblioteca ''pickle'', visando a implantação do modelo machine learning em um ambiente de teste ou produção.
