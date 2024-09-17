**_Spark Job_** se refere a um conjunto de tarefas ou computações que são executados em um ambiente de computação distribuída sob o framework Apache Spark.

# 1 - O que é?

Um **_Spark Job_** pode ser qualquer tarefa que precisa ser executado em um grande conjunto de dados que é muito grande para ser processado em uma única máquina.

No Apache Spark, um **_Spark Job_** é dividido em **_Spark Stages_**, onde cada estágio representa um conjunto de tarefas que podem ser executados em paralelo.

Um estágio consiste em um conjunto de tarefas que são executados em um conjunto de partições do dado.

O dado é dividido em pedaços menores, chamados de partições, e processados em paralelo entre múltiplos nós em um _cluster_.

Isto permite um processamento mais rápido e de forma escalável.

Um **_Spark Job_** tipicamente envolve os estágios abaixo:
* Carga de dados a partir de uma fonte de dados;
* Transformação ou manipulação de dados usando as API's Spark como **_Map_**, **_Reduce_**, **_Join_**, etc;
* Armazenar os dados processados de volta em um serviço de armazenamento de dados.

**_Spark Jobs_** podem ser escritos em algumas linguagens de programação, como Scala, Java, Python e R, e podem ser executados nas mais variadas plataformas incluindo Hadoop, Kubernetes, e serviços _cloud-based_ como **Amazon EMR**, **Google Dataproc** e **Microsoft Azure HDInsight**.

# 2 - Quando um Job é criado no Spark?

Em Apache Spark, um job é criado quando um **_Spark Action_** é chamado em um RDD (**_Resilient Distributed Dataset_**) ou em um Dataframe.

Uma ação é uma operação que dispara o processamento do dado e a computação de um resultado que é retornado ao **_Driver Program_** ou salvo em um sistema de armazenamento externo.

* O modelo **_Spark's Lazy Evaluation_**, em tradução literal _avaliação preguiçosa_, adia a computação até que seja necessário executá-lo, então, transformações como _map_, _filter_ e _groupBy_ não fazem disparar imediamente a execução do código. Em vez disso, estas transformações montam um plano de execução lógica chamado DAG (**_Directed Acyclic Graph_**) que descreve a computação que serão performados nos dados.

* Quando uma ação é chamada, Spark examina o DAG e agenda as transformações e computações necessários que precisam ser executados nos dados distribuídos. Estes processos criam um Job, que é uma coleção de tarefas são enviados para os nós **_Workers_** em um _cluster_ para execução.

* Cada tarefa processa um sub-conjunto do dado e produz resultados intermediários que são combinados para produzir o resultado final da ação. O número de tarefas criadas depende do tamanho do dado e o número de partições em que o dado está dividido.

Portanto, um **_Spark Job_** é criado quando um ação é chamada em um RDD ou Dataframe, que dispara a execução das operações de transformação no dado.

# 3 - Ações em Spark que podem disparar a criação de um job

Abaixo alguns exemplos de ações que podem disparar a criação de um **_Spark Job_**:

1. **count()**: Esta ação retorna o número de elementos em um RDD ou Dataframe. Quando chamado, aciona a computação de todas as transformações que levam à contagem final e cria um job para executar o cálculo.
2. **collect()**: Esta ação retorna todos os elementos de um RDD ou Dataframe como um _array_ para o **_Driver Program_**. Quando o **collect()** é executado, aciona a computação de todas as transformações que levam à coleção final dos dados e cria um job para executar o todas as transformações.
3. **saveAsTextFile()**: Esta ação salva o conteúdo do RDD como um arquivo texto em um local específico. Quando chamado, aciona a computação de todas as transformações que levam à geração do arquivo final e cria um job para executar este processo e salvar o arquivo no local especificado.
4. **reduce()**: Esta ação aplica um operador binário aos elementos do RDD e retorna o resultado. Quando chamado, aciona a computação de todas as transformações que levam até a operação **_reduce_** e cria um job para execução deste processo.
5. **foreach()**: Esta ação aplica uma função para cada elemento do RDD ou DataFrame, como escrever dados em um banco de dados ou enviar os dados para outro ponto da rede. Quando chamado, aciona a computação de todas as transformações até a operação **_foreach_** e cria um job para executar este processo.

Em geral, qualquer ação que exija a transformação aplicada em um RDD ou Dataframe irá disparar a criação de um **_Spark Job_**

# Notas
* Este artigo foi inicialmente traduzido, total ou parcialmente, do artigo publicado em inglês cujo o título é "What is Spark Job", especificamente [desta versão](https://sparkbyexamples.com/spark/what-is-spark-job/).


# Referências
1. Introdução ao Apache Spark. Fonte: [Site Sparkbyexamples](https://sparkbyexamples.com/)
