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

# 4 - Performance do Spark Executor

# 5 - Usos do Spark Executor


# Notas
* Este artigo foi inicialmente traduzido, total ou parcialmente, do artigo publicado em inglês cujo o título é "What is Spark Executor", especificamente [desta versão](hhttps://sparkbyexamples.com/spark/what-is-spark-executor/).


# Referências
1. Introdução ao Apache Spark. Fonte: [Site Sparkbyexamples](https://sparkbyexamples.com/)
