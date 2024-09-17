**_Spark Executor_** é um processo que executa no **_worker node_** em um **_Spark Cluster_** e é responsável por executar **_Spark Tasks_** que foram designados pelo programa **_Spark Driver_**.

# 1 - O que é?

O **_Spark Executor_** é onde todo o trabalho bruto de processamento do dado acontece em uma aplicação Spark.

Quando o programa **_Spark Driver_** submete uma tarefa para o _cluster_, essas pequenas unidades de trabalho chamado de "tarefa" é organizado, agendado, para processar no **_Spark Executor_** disponível no _cluster_. **_Spark Executor_** é responsável por executar estas tarefas em paralelo e retorna o resultado devolta para o programa **_Spark Driver_**.

Each Executor is allocated a certain amount of memory and CPU resources when it is started, and it uses this memory to store data in memory for faster access during computations. Executors also manage the data stored in the cache and disk, and they handle shuffle operations (when data needs to be exchanged between nodes).

By default, Spark creates one Executor per node in the cluster, but you can configure the number of Executors based on your application’s needs. The number of Executors can affect the performance of your Spark application, so it’s important to choose the right number based on the available resources and the nature of the data processing tasks.

# 2 - Tipos de Spark Executor

In Apache Spark, there are different types of Executors that can be used based on the requirements of the application. These are:


1. **_Default Executor_**: This is the default type of Executor in Spark, and it is used for general-purpose data processing tasks. Each node in the cluster runs one Default Executor by default.

2. **_Coarse-Grained Executor_**: Coarse-Grained Executors are used for tasks that require more memory, and they can be configured to have larger amounts of memory than the Default Executors. They are also used when the application has large datasets that need to be processed.

3. **_Fine-Grained Executor_**: Fine-Grained Executors are used for tasks that require less memory and are used when the application has many small tasks to perform. They are also useful in cases where the data is not evenly distributed across the nodes in the cluster.

4. **_External Executors_**: External Executors are used when the application needs to use external resources for processing. For example, if the application needs to use a GPU for processing, an External Executor can be used to offload the processing to the GPU.

Each type of Executor has its own advantages and disadvantages, and the choice of Executor depends on the requirements of the application. For example, if the application has a large dataset to process, a Coarse-Grained Executor might be more suitable, while if the application has many small tasks, a Fine-Grained Executor might be more appropriate.

# 3 - Configurações do Spark Executor

# 4 - Performance do Spark Executor

# 5 - Usos do Spark Executor


# Notas
* Este artigo foi inicialmente traduzido, total ou parcialmente, do artigo publicado em inglês cujo o título é "What is Spark Executor", especificamente [desta versão](hhttps://sparkbyexamples.com/spark/what-is-spark-executor/).


# Referências
1. Introdução ao Apache Spark. Fonte: [Site Sparkbyexamples](https://sparkbyexamples.com/)
