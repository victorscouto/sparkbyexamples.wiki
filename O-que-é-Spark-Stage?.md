**_Spark Stage_** se refere a uma unidade de paralelismo em um **_Spark Job_**. **_Spark Stage_** representa um conjunto de tarefas que podem ser executados juntos como uma parte única de um job.

# 1 - O que é?

Uma **_aplicação Spark_** é dividida em Jobs para toda e cada ação. O **_Spark Job_** é dividido em estágios (Spark Stages) para toda transformação mais ampla dependente de um mesmo pedaço do dado. E todo **_Spark Stage_** é dividido em tarefas (Tasks).

Logo, **_Spark Stage_** composto por uma coleção de tarefas (Tasks) que possuem dependência de um mesmo trecho do dado para concluir uma determinada transformação (wider shuffle transformation dependency).

Quando um **_Spark Job_** é submetido, é então dividido em **_Spark Stages_** baseados na operação definida em código. Cada **_Spark Stage_** é composto por uma ou várias **_Spark Tasks_** que podem ser executados em paralelo através de múltiplos nós em um _cluster_. **_Spark Stages_** são executados de forma sequencial, onde o resultado final de um **_Spark Stage_** será a entrada para o próximo **_Spark Stage_**.

**_Spark Stages_** são importantes porque eles permitem que o Spark processe em paralelo de forma eficiente. Dividindo um **_Spark Job_** em **_Spark Stages_**, o Spark pode provisionar **_Spark Stages_** de uma forma que maximize a paralelização enquanto minimiza a quantidade de amostra de dados que precisa ser compartilhado entre os nós do _cluster_. Isso pode levar a um significante ganho de performance, especialmente para trabalhos de processamento de dados em grande escala.

# 2 - Tipos de Spark Stage




# Notas
* Este artigo foi inicialmente traduzido, total ou parcialmente, do artigo publicado em inglês cujo o título é "What is Spark Stage", especificamente [desta versão](https://sparkbyexamples.com/spark/what-is-spark-stage/).


# Referências
1. Introdução ao Apache Spark. Fonte: [Site Sparkbyexamples](https://sparkbyexamples.com/)
