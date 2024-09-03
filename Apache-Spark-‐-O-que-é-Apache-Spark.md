# Uma breve introdução

Apache Spark é um poderoso motor de processamento analítico open-source, focado em processamento de dados distribuídos em larga escala e aplicações de Machine Learning.

O [Apache Spark 3.5](https://spark.apache.org/docs/latest/) é um framework que suporta linguagens Scala, Python, R e Java. Os projetos para estas diferentes implementações são:

* Spark - Implementação padrão para Scala e Java
* PySpark - Implementação Python para Spark
* SparkR - Implementação R para Spark


## Features do Spark

* Processamento dos dados em memória
* Processamento distribuído usando paralelismo
* Pode ser usado com diferentes gerenciados de Cluster (Spark, Yarn, Mesos, etc...)
* Tolerante a falhas
* Imutável
* Avaliação "preguiçosa" (**_Lazy Evaluation_**)
* **_Cache_** e Persistência
* Otimizado quando utilizando **_Dataframe_**
* Suporte a ANSI SQL


## Vantagens do Apache Spark

É um framework para processamento de dados de forma distribuída, em memória e tolerante a falhas.

Aplicações que executam em Apache Spark são 100x mais rápidos que sistemas tradicionais.

É uma excelente alternativa para **_pipelines_** de ingestão de dados.

Usando Apache Spark é possível acessar dados de **_file systems_** como **Hadoop HDFS**, **AWS S3**, **Databricks DBFS**, **Azure Blob Storage**, entre outros.

Apache Spark também é usado para processamento em tempo real usando **_Streaming_** e **Kafka**.

Usando **Spark Streaming** é possível fazer **stream** de arquivo localizado em algum **file system** ou de uma conexão **socket**.

O Apache Spark nativo possui bibliotecas para **_Machine Learning_** e **_Graphs_**.

Fornece conectores para armazenar dados em banco de dados **NoSQL** como **MongoDB**.


## Arquitetura do Apache Spark

Apache Spark funciona em uma arquitetura **_master-slave_**, onde o **_master_** é chamado de **_Driver_** e os **_slaves_** são chamados de **_Workers_**.

Quando uma aplicação Spark é executada, o **_Spark Driver_** cria um contexto que funciona como ponto de partida para a aplicação, e todas as operações (transformações e ações) são processadas nos **_Worker Nodes_**, e seus recursos gerenciados pelo **_Cluster Manager_**.

![Imagem arquitetura Apache Spark](https://github.com/user-attachments/assets/bf5813b1-fb57-4ad0-86e0-1208c18ba40d)

### Tipos de Cluster Manager

Apache Spark permite a configuração dos seguintes tipos de **_Cluster Manager_**:
* Standalone - um simples **_cluster manager_** incluso no Spark para configuração simples de um cluster. Não é indicado o uso produtivo deste tipo de **_cluster manager_**.
* Apache Mesos - **_cluster manager_** capaz de executar aplicações Hadoop MapReduce e Spark.
* Hadoop YARN - é o **_resource manager_** no Hadoop 2. Este é o tipo de **_cluster manager_** mais utilizado.
* Kubernetes - é um sistema **_open-source_** para automação de implementação, escalabilidade e gerenciamento de aplicações em containers.


# Notas
* Este artigo foi inicialmente traduzido, total ou parcialmente, do artigo publicado em inglês cujo o título é "Apache Spark 3.5 Tutorial With Examples", especificamente [desta versão](https://sparkbyexamples.com/).


# Referências
1. Introdução ao Apache Spark. Fonte: [Site Sparkbyexamples](https://sparkbyexamples.com/#introduction)
2. Imagem sobre Arquitetura Apache Spark. Fonte: [Apache Spark](https://spark.apache.org/)



 
