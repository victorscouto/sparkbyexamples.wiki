**_Spark Executor_** é um processo que executa no **_worker node_** em um **_Spark Cluster_** e é responsável por executar **_Spark Tasks_** que foram designados pelo programa **_Spark Driver_**.

# 1 - O que é?

O **_Spark Executor_** é onde todo o trabalho bruto de processamento do dado acontece em uma aplicação Spark.

Quando o programa **_Spark Driver_** submete uma tarefa para o _cluster_, essas pequenas unidades de trabalho chamado de "tarefa" é organizado, agendado, para processar no **_Spark Executor_** disponível no _cluster_. **_Spark Executor_** é responsável por executar estas tarefas em paralelo e retorna o resultado devolta para o programa **_Spark Driver_**.

Cada executor recebe uma certa quantidade de memória e recursos de CPU quando iniciado, que utiliza esta memória para armazenar o dado para um acesso rápido durante a execução dos processamentos. **_Apache Executors_** também gerenciam os dados armazenados em _cache_ e disco, e aplicam neles as operações que exigem dados compartilhados entre nós.

Por padrão, Spark cria um executor por nó em um _cluster_, mas pode ser configurado o número de executores baseado nas necessidades da sua aplicação. O número de executores pode afetar a performance da aplicação Spark, então é importante escolher o número correto baseado nos recursos disponíveis e na natureza das tarefas de processamento de dados.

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
