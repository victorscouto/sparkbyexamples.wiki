**_Spark Executor_** é um processo que executa no **_worker node_** em um **_Spark Cluster_** e é responsável por executar **_Spark Tasks_** que foram designados pelo programa **_Spark Driver_**.

# 1 - O que é?

O **_Spark Executor_** é onde todo o trabalho bruto de processamento do dado acontece em uma aplicação Spark.

Quando o programa **_Spark Driver_** submete uma tarefa para o _cluster_, essas pequenas unidades de trabalho chamado de "tarefa" é organizado, agendado, para processar no **_Spark Executor_** disponível no _cluster_. **_Spark Executor_** é responsável por executar estas tarefas em paralelo e retorna o resultado devolta para o programa **_Spark Driver_**.

Cada executor recebe uma certa quantidade de memória e recursos de CPU quando iniciado, que utiliza esta memória para armazenar o dado para um acesso rápido durante a execução dos processamentos. **_Apache Executors_** também gerenciam os dados armazenados em _cache_ e disco, e aplicam neles as operações que exigem dados compartilhados entre nós.

Por padrão, Spark cria um executor por nó em um _cluster_, mas pode ser configurado o número de executores baseado nas necessidades da sua aplicação. O número de executores pode afetar a performance da aplicação Spark, então é importante escolher o número correto baseado nos recursos disponíveis e na natureza das tarefas de processamento de dados.


# 2 - Tipos de Spark Executor

No Apache Spark, há diferentes tipos de **_Spark Executors_** que podem ser usados com base nas necessidades da aplicação Spark. São eles:

1. **_Default Executor_**: Este é o tipo padrão de **_Spark Executor_** e é usado para uso geral de tarefas de processamento de dados. Cada nó em um _cluster_ executa um **_Default Executor_** por padrão.

2. **_Coarse-Grained Executor_**: **_Coarse-Grained Executors_** são usados para tarefas que exigem muita memória, e eles podem ser configurados para ter muito mais memória comparado a um **_Default Executor_**. Eles são usados também quando uma aplicação Spark que necessitam processar arquivos muito grandes.

3. **_Fine-Grained Executor_**: **_Fine-Grained Executors_** são usados para tarefas que requerem menos memória e são usados quando uma aplicação Spark tem muitas tarefas pequenas para serem processadas. Eles também são úteis em casos onde os dados não são distribuídos uniformemente entre os nós do cluster.

4. **_External Executors_**: **_External Executors_** são usados quando a aplicação Spark precisa usar recursos externos para realizar o processamento. Por exemplo, se a aplicação precisa usar uma GPU para processar, um **_External Executor_** pode ser usado para descarregar o processamento para a GPU.

Cada tipo de executor tem suas vantagens e desvantagens, e a escolha do **_Spark Executor_** ideal depende dos requisitos para sua aplicação Spark. Por exemplo, se a aplicação Spark tem grandes arquivos para processar, um **_Coarse-Grained Executor_** deve ser mais adequado, enquanto se a aplicação tem muitas tarefas pequenas para executar, um **_Fine-Grained Executor_** deve ser mais apropriado.

# 3 - Configurações do Spark Executor

O Apache Spark possui algumas opções de configuração para o **_Spark Executor_** que possibilitam aperfeiçoar seu processamento e o uso de recursos. Abaixo, alguns itens que podem ser configurados:


1. **_Executor Memory_**: Este item especifica a quantidade de memória alocada para cada executor. Por padrão, este parâmetro é configurado com 1g (1 gigabyte), mas pode ser ajustado para maior ou menor uso de memória, baseado nas necessidades da aplicação Spark. Esta opção de configuração pode ser alterada usando o parâmetro **--executor-memory** quando a aplicação Spark é lançada.

2. **_Executor Cores_**: Este item especifica a quantidade de CPUs que são alocados para cada executor. Por padrão, este parâmetro é configurado com 1 _core_, mas pode ser ajustado para maior ou menor quantidade de _cores_ baseado nas necessidades da aplicação Spark. Esta opção de configuração pode ser alterada usando o parâmetro **--executor-cores** quando a aplicação Spark é lançada.

3. **_Number of Executors_**: Este item especifica o número de executores que serão lançados em cada nó **_Spark cluster_**. Por padrão, este parâmetro é configurado com 2 executores, mas pode ser ajustado para maior ou menor quantidade de executores de acordo com as necessidades da aplicação Spark. Esta configuração pode ser ajustada pelo parâmetro **--num-executors** quando a aplicação Spark é lançada.

4. **_Executor Garbage Collection (GC)_**: Spark disponibiliza dois tipos de algoritmos para _garbage collection_ para **_Spark Executor_**: o padrão é o _Concurrent Mark and Sweep (CMS)_, mas há a alternativa _Garbage First (G1) collector_. Dependendo do tamanho da carga de trabalho e dos dados em processamento, diferentes algoritmos de _garbage collector_ pode mostrar performance melhor ou pior, portanto, é interessante experimentar configurações diferentes.

5. **_Overhead Memory_**: Este item especifica a quantidade de memória reservada para os processos de sistema como **_JVM overhead_** e **_off-heap buffers_**. Por padrão, este parâmetro é configurado para usar 10% da memória 
do executor, mas este parâmetro pode ser ajustado para utilizar mais ou menos memória configurando **--executor-memory-overhead**, baseado nas necessidades da aplicação Spark.

6. **_Shuffle Memory_**: Este item espcifica a quantidade de memoria alocada para o Spark realizar as operações de **_shuffle_**, que são usados para compartilhar dados entre executores. Por padrão, este item vem configurado com 384MB, mas pode ser ajustado para maior ou menor valor baseado nas becessidades de sua aplicação Spark. Esta configuração pode ser ajustada com o parâmetro **--spark.shuffle.memoryFraction** quando a aplicação Spark é lançada.

Estas são algumas das opções possíveis de se configurar em um **_Spark Executor_**. O ajuste destes parâmetros de acordo com as necessidades da sua aplicação Spark pode melhorar a performance e o uso dos recursos pela aplicação Spark.

# 4 - Performance do Spark Executor

A performance do **_Spark Executors_** pode gerar impacto significante na performance geral de uma aplicação Spark. Aqui estão alguns fatores que podem influenciar na performance do **_Spark Executors_**:

1. **Memory**: Cada executor recebe uma quantidade de memória e esta quantidade pode afetar a performance do executor. Se um executor atinge seu limite de memória, é necessário que o executor use o disco, o que torna o acesso ao dado mais demorado.

2. **CPU**: Executores usam CPU para processar as transformações de dados e o numero se CPU _core_ alocado para o executor pode afetar a performance de processamento. Se um executor estiver com menos CPU _core_ disponívelem comparação com o que é necessário, isso irase tor ar um gargalo e deixar o processamento mais lento.

3. **Network**: Executores pre isam se comunicar com demais executores para compartilhar dados entre si, e a banda-larga disponível para os executores pode afetar a performance dessa comunicação. Conexões de rede lentas podem causar atrasos em transferência de dados, que pode tornar o processamento da aplicação mais lento.

4. **Data Distribution**: A forma como os dados estão distribuídos no _cluster_ pode afetar a performance do executor. Se os dados estiverem desbalanceados, significa que alguns nós estão com mais dados para processar que outros, o que pode causar gargalos de processamento e tornar o o processamento da aplicação no geral mais lenta.

5. **Task Granularity**: The granularity of the tasks assigned to Executors can affect their performance. If tasks are too small, there may be too much overhead associated with task scheduling and data transfer, which can slow down processing. Conversely, if tasks are too large, they may take longer to complete, which can also slow down processing.

In order to optimize the performance of Spark Executors, it’s important to balance the resources allocated to each Executor, tune the application to minimize data skew and optimize the task granularity, and choose the appropriate type of Executor based on the specific requirements of the application.


# 5 - Usos do Spark Executor

Spark Executors are the building blocks of Apache Spark, and they play a critical role in processing data in a distributed manner. Here are some common use cases where Spark Executors are used:

1. **Data Processing**: Executors are responsible for processing data in parallel on a Spark cluster. They perform tasks such as filtering, aggregating, joining, and transforming data.

2. **Machine Learning**: Spark’s Machine Learning library, MLlib, uses Executors to perform machine learning tasks such as training models, making predictions, and evaluating models.

3. **Streaming Data**: Spark Streaming uses Executors to process streaming data in real-time. Executors are responsible for processing data in batches and updating the state of the streaming job.

4. **Graph Processing**: Spark’s GraphX library uses Executors to perform graph processing tasks such as graph traversal, vertex and edge mapping, and graph algorithms.

5. **Interactive Analytics**: Spark SQL, which provides a high-level API for querying structured and semi-structured data, uses Executors to execute SQL queries on large datasets.

6. **Batch Processing**: Spark can be used for batch processing tasks such as ETL (Extract, Transform, Load), data warehousing, and report generation. Executors are responsible for processing these tasks in parallel on a Spark cluster.

Overall, Spark Executors are a fundamental component of Apache Spark, and they are used in a wide range of data processing and analysis tasks, from simple data transformations to complex machine learning and graph processing tasks.

# Notas
* Este artigo foi inicialmente traduzido, total ou parcialmente, do artigo publicado em inglês cujo o título é "What is Spark Executor", especificamente [desta versão](https://sparkbyexamples.com/spark/what-is-spark-executor/).


# Referências
1. Introdução ao Apache Spark. Fonte: [Site Sparkbyexamples](https://sparkbyexamples.com/)
