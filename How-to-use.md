# How to use
First of all you need to [add Nightfall to your project](add-nightfall-to-your-project).

To use dependency inject you need to create a main class to boot the container. This class need to be annotated with a `Executor Provider`.
- FileRDD provides a file provider. It's a `Batch`.
- Kafka provides a Kafka provider. It's a `Stream`.

The tasks to be performed mandatorily need to be annotated with `Task`, otherwise they will not be injected.

1. ["Hello World!"](#hello-world)
2. [Dependency injection on Spark jobs](#dependency-injection-on-spark-jobs)
3. [Persistent utilities for RDD consuming](#persistent-utilities-for-rdd-consuming)
4. [Reporter](#reporter)
5. [JobHistory](#jobhistory)
6. [Processing files for batch](#processing-files-for-batch)

## Hello World

The following is a `Stream` example:
First of all the main application to start the container:
```java
@KafkaSimple
public class KafkaSimpleTest {

    public static void main(String[] args) {
        NightfallApplication.run(KafkaSimpleTest.class, args);
    }
}
```

Task example what you want to inject:
```java
@Task
public class KafkaStreamingTask implements StreamTaskProcessor<DataPoint<String>> {

    private static final long serialVersionUID = 1L;
    private static final Logger LOGGER = LoggerFactory.getLogger(KafkaStreamingTask.class);

    @Override
    public void process(JavaDStream<DataPoint<String>> dataPointsStream) {
        dataPointsStream
                .filter(DataPointValidator::isValid)
                .foreachRDD(rdd -> {
                    if (!rdd.isEmpty()) {
                        rdd.foreachPartition(partition -> partition.forEachRemaining(this::log));
                    }
                });
    }

    private void log(DataPoint<String> dataPoint) {
        LOGGER.info("######################## \n Processed: {} \n ######################## ", dataPoint);
    }
}
```
[View source code for Stream](https://github.com/elo7/nightfall/blob/master/examples/src/main/java/com/elo7/nightfall/examples/stream/helloworld)

[View source code for Batch](https://github.com/elo7/nightfall/tree/master/examples/src/main/java/com/elo7/nightfall/examples/batch/helloworld)

## Dependency injection on Spark jobs
To inject dependencies on `Tasks` you just need to annotate the constructor with `@Inject`, just like that:
```java
@Task
public class MyBeanExampleTask implements StreamTaskProcessor<DataPoint<String>> {

    private static final long serialVersionUID = 1L;

    private final MyBean myBean;

    @Inject
    public MyBeanExampleTask(MyBean myBean) {
        this.myBean = myBean;
    }

    @Override
    public void process(JavaDStream<DataPoint<String>> dataPointsStream) {
        dataPointsStream
                .filter(DataPointValidator::isValid)
                .foreachRDD(rdd -> {
                    if (!rdd.isEmpty()) {
                        rdd.foreachPartition(partition -> partition.forEachRemaining(MyBean::log));
                    }
                });
    }
}
```
*Note*: injection not only works for `Tasks`, `MyBean` **can inject other object**, like this:
```java
public class MyBean implements Serializable {

    private static final long serialVersionUID = 1L;
    private static final Logger LOGGER = LoggerFactory.getLogger(MyBean.class);

    private final Reporter reporter;

    @Inject
    public MyBean(Reporter reporter) {
        this.reporter = reporter;
    }

    public void log(DataPoint<String> dataPoint) {
        reporter.sendMetric();
        LOGGER.info("######################## \n Processed: {} \n ######################## ", dataPoint);
    }
}
```
[View source code for Stream](https://github.com/elo7/nightfall/blob/master/examples/src/main/java/com/elo7/nightfall/examples/stream/injection)

[View source code for Batch](https://github.com/elo7/nightfall/tree/master/examples/src/main/java/com/elo7/nightfall/examples/batch/injection)

## Persistent utilities for RDD consuming
We developed some utilities to persist an RDD, for **Relational** and **No Relational (Cassandra)** databases.

### Relational
To create a **Relational** database connection you only need to inject a [DataBaseConfiguration](https://github.com/elo7/nightfall/blob/master/persistence/relational/src/main/java/com/elo7/nightfall/persistence/relational/DataBaseConfiguration.java) and use [DBIFactory](https://github.com/elo7/nightfall/blob/master/persistence/relational/src/main/java/com/elo7/nightfall/persistence/relational/DBIFactory.java) to create the instance of DBI, like this:
```java
public void doSomething(DataBaseConfiguration configuration) {
  DBI dbi = DBIFactory.create(configuration);
  ...
}
```
To persist an `RDD` you can use [RelationalDataBaseRDDConsumer](https://github.com/elo7/nightfall/blob/master/persistence/relational/src/main/java/com/elo7/nightfall/persistence/relational/RelationalDataBaseRDDPairConsumer.java) or [RelationalDataBaseRDDPairConsumer](https://github.com/elo7/nightfall/blob/master/persistence/relational/src/main/java/com/elo7/nightfall/persistence/relational/RelationalDataBaseRDDPairConsumer.java).
Our implementation for relational databases is [JDBI](http://jdbi.org/).
`RelationalDataBaseRDDConsumer` expected a `JavaRDD` and `RelationalDataBaseRDDPairConsumer` expected a `JavaPairRDD`, like this:
```java
@Task
public class MyBeanRDDTask implements StreamTaskProcessor<DataPoint<String>> {

    private static final long serialVersionUID = 1L;

    private final Converter<DataPoint<String>, MyModel> converter;
    private final RelationalDataBaseRDDConsumer<MyModel> consumer;
    private final MyModelRepository repository;

    @Inject
    public MyBeanRDDTask(MyBeanConverter converter, RelationalDataBaseRDDConsumer<MyModel> consumer, MyModelRepository repository) {
        this.converter = converter;
        this.consumer = consumer;
        this.repository = repository;
    }

    @Override
    public void process(JavaDStream<DataPoint<String>> dataPointsStream) {
        JavaRDD<MyModel> myModelRDD = dataPointsStream
                .filter(DataPointValidator::isValid)
                .map(converter::convert)
                .cache();
        consumer.apply(myModelRDD, this::persistMyRDD);
    }

    private void persistMyRDD(Iterator<MyModel> rdd, Handle handle) {
        repository.persistMyRDD(rdd, handle);
    }
}
```
[View source code for Stream](https://github.com/elo7/nightfall/blob/master/examples/src/main/java/com/elo7/nightfall/examples/stream/rdd/relational)

[View source code for Batch](https://github.com/elo7/nightfall/tree/master/examples/src/main/java/com/elo7/nightfall/examples/batch/rdd/relational)

*Note*: If use an `RDDConsumer` you do not have to worry about creating the connection.
The `RelationalDataBaseRDDPairConsumer` use is the same of `RelationalDataBaseRDDConsumer` the difference is that it expects a key.
```java
@Task
public class MyBeanRDDPairTask implements StreamTaskProcessor<DataPoint<String>> {

    private static final long serialVersionUID = 1L;

    private final Transformer<DataPoint<String>, Tuple2<MyModelKey, MyModel> mapper;
    private final RelationalDataBaseRDDPairConsumer<MyModelKey, MyModel> consumer;
    private final MyModelRepository repository;

    @Inject
    public MyBeanRDDPairTask(MyBeanMapper mapper, RelationalDataBaseRDDPairConsumer<MyModelKey, MyModel> consumer, MyModelRepository repository) {
        this.mapper = mapper;
        this.consumer = consumer;
        this.repository = repository;
    }

    @Override
    public void process(JavaDStream<DataPoint<String>> dataPointsStream) {
        JavaPairRDD<MyModelKey, MyModel> myModelPairRDD = dataPointsStream
                .filter(DataPointValidator::isValid)
                .mapToPair(mapper::apply)
                .cache();
        consumer.apply(myModelPairRDD, this::persistMyPairRDD);
    }

    private void persistMyPairRDD(Iterator<Tuple2<MyModelKey, MyModel>> rdd, Handle handle) {
        repository.persistMyPairRDD(rdd, handle);
    }
}
```
[View source code for Stream](https://github.com/elo7/nightfall/blob/master/examples/src/main/java/com/elo7/nightfall/examples/stream/rddpair/relational)

[View source code for Batch](https://github.com/elo7/nightfall/tree/master/examples/src/main/java/com/elo7/nightfall/examples/batch/rddpair/relational)

#### Configurations

* **database.url**: connection address with the database example: ``jdbc:postgresql://localhost:5432/my_db?currentSchema=schema``.
* **database.driver.class**: driver jdbc, exemple: ``org.postgresql.Driver``.
* **database.user**: user database access.
* **database.pass**: user password, optional.

#### Multiple DataSources

If there is the need for different databases connection, simply create a new class that implements [DataBaseConfiguration](https://github.com/elo7/nightfall/blob/master/persistence/relational/src/main/java/com/elo7/nightfall/persistence/relational/DataBaseConfiguration.java) and use it on [DBIFactory](https://github.com/elo7/nightfall/blob/master/persistence/relational/src/main/java/com/elo7/nightfall/persistence/relational/DBIFactory.java).

The default implementation is [DefaultDataBaseConfiguration](https://github.com/elo7/nightfall/blob/master/persistence/relational/src/main/java/com/elo7/nightfall/persistence/relational/DefaultDataBaseConfiguration.java) which is injected by default.


### No Relational (Cassandra)
Currently we have only a non-relational database implementation that is [Cassandra](http://cassandra.apache.org/)
To create a **Cassandra** connection you only need to inject a [CassandraConfiguration](https://github.com/elo7/nightfall/blob/master/persistence/cassandra/src/main/java/com/elo7/nightfall/persistence/cassandra/CassandraConfiguration.java) and use [CassandraConnectionFactory](https://github.com/elo7/nightfall/blob/master/persistence/cassandra/src/main/java/com/elo7/nightfall/persistence/cassandra/CassandraConnectionFactory.java) to create the instance of Cassandra Connection, like this:
```java
public void persist(CassandraConfiguration configuration) {
  try(CassandraConnection connection = CassandraConnectionFactory.create(configuration)){
    ...
  }
}
```

For Cassandra also we have a `Consumer` and `PairConsumer` and they are as follows:
- `CassandraRDDConsumer`
```java
@Task
public class MyBeanCassandraRDDTask implements StreamTaskProcessor<DataPoint<String>> {

    private static final long serialVersionUID = 1L;

    private final Converter<DataPoint<String>, MyModel> converter;
    private final CassandraRDDConsumer<MyModel> consumer;
    private final MyModelRepository repository;

    @Inject
    public MyBeanCassandraRDDTask(MyBeanConverter converter, CassandraRDDConsumer<MyModel> consumer, MyModelRepository repository) {
        this.converter = converter;
        this.consumer = consumer;
        this.repository = repository;
    }

    @Override
    public void process(JavaDStream<DataPoint<String>> dataPointsStream) {
        JavaRDD<MyModel> myModelRDD = dataPointsStream
                .filter(DataPointValidator::isValid)
                .map(converter::convert);
        consumer.apply(myModelRDD, repository::persistMyRDD);
    }
}
```
[View source code for Stream](https://github.com/elo7/nightfall/blob/master/examples/src/main/java/com/elo7/nightfall/examples/stream/rdd/cassandra)

[View source code for Batch](https://github.com/elo7/nightfall/tree/master/examples/src/main/java/com/elo7/nightfall/examples/batch/rdd/cassandra)

- `CassandraRDDPairConsumer`
```java
@Task
public class MyBeanCassandraRDDPairTask implements StreamTaskProcessor<DataPoint<String>> {

    private static final long serialVersionUID = 1L;

    private final Transformer<DataPoint<String>, Tuple2<MyModelKey, MyModel> mapper;
    private final CassandraRDDPairConsumer<MyModelKey, MyModel> consumer;
    private final MyModelRepository repository;

    @Inject
    public MyBeanCassandraRDDPairTask(MyBeanMapper mapper, CassandraRDDPairConsumer<MyModelKey, MyModel> consumer, MyModelRepository repository) {
        this.mapper = mapper;
        this.consumer = consumer;
        this.repository = repository;
    }

    @Override
    public void process(JavaDStream<DataPoint<String>> dataPointsStream) {
        dataPointsStream
                .filter(DataPointValidator::isValid)
                .mapToPair(mapper::apply)
                .foreachRDD(rdd -> {consumer.apply(rdd, repository::persistMyPairRDD);});
    }
}
```
[View source code for Stream](https://github.com/elo7/nightfall/blob/master/examples/src/main/java/com/elo7/nightfall/examples/stream/rddpair/cassandra)

[View source code for Batch](https://github.com/elo7/nightfall/tree/master/examples/src/main/java/com/elo7/nightfall/examples/batch/rddpair/cassandra)

#### Configurations

Configuration parameters with Cassandra:

* **cassandra.hosts**: list of hosts to connect with Cassandra. Example: ``node-a,node-b,node-c``.
* **cassandra.port**: connection port with the hosts, default: ``9042``.
* **cassandra.user**: connection user, optional.
* **cassandra.password**: user password, optional.
* **cassandra.keyspace**: keyspace is equivalent to the relational database schema. Mandatory.
* **cassandra.datacenter**: data center name It is used to identify a cluster, optional.
* **cassandra.batch.size**: maximum size of items to be sent to the [CassandraConsumer](https://github.com/elo7/nightfall/blob/master/persistence/cassandra/src/main/java/com/elo7/nightfall/persistence/cassandra/CassandraConsumer.java). Default: ``10000`.
* **cassandra.batch.split.enabled**: enables the split of past items to [CassandraConsumer](https://github.com/elo7/nightfall/blob/master/persistence/cassandra/src/main/java/com/elo7/nightfall/persistence/cassandra/CassandraConsumer.java). See **cassandra.batch.size** to define batch size. Default: ``false``.

#### Multiple DataSources

If there is the need for different Cassandra Connection (multiple keyspaces for example), simply create a new class that implements [CassandraConfiguration](https://github.com/elo7/nightfall/blob/master/persistence/cassandra/src/main/java/com/elo7/nightfall/persistence/cassandra/CassandraConfiguration.java).

The default implementation is [DefaultCassandraConfiguration](https://github.com/elo7/nightfall/blob/master/persistence/cassandra/src/main/java/com/elo7/nightfall/persistence/cassandra/DefaultCassandraConfiguration.java) and it is injected by default.

## Reporter
Monitoring is automatically enabled:
  * For batch jobs this case have been completed successfully is sent to metric
  * To stream jobs each iteration (batch interval) the metric is sent

**Reporters**

 * Console Reporter will logging the metric in stdout, message format``{TYPE}.{APPLICATION_NAME}``. Implementation: `com.elo7.nightfall.di.providers.reporter.console.ConsoleReporterFactory`
 * JMX Reporter make available the metrics in mbeans, format: ``type=spark,name={TYPE}.{APPLICATION_NAME}``. Implementation: `com.elo7.nightfall.di.providers.reporter.jmx.JMXReporterFactory`
 * StatsD Reporter send the metrics to statsd, format: ``{PREFIX}.{TYPE}.{APPLICATION_NAME}``. Implementation: `com.elo7.nightfall.di.providers.reporter.statsd.StatsDReporterFactory`

Subtitle:

 * **TYPE**: job type, `Batch` or `Stream`
 * **APPLICATION_NAME**: application name set up on submit to Spark.
 * **PREFIX**: prefix set to metrics StatsD.

**Configurations**:

 * **reporter.statsd.host**: StatsD host to send metrics, default: ``localhost``.
 * **reporter.statsd.port**: StatsD port, default ``8125``.
 * **reporter.statsd.prefix**: metric prefix, default ``spark``.
 * **reporter.enabled**: enables sending metrics, default ``true``.
 * **reporter.class**: implementation of reporter to be used, default ``com.elo7.nightfall.di.providers.reporter.console.ConsoleReporterFactory``.

## JobHistory

For batch jobs is possible to enable the execution history to be persisted in a database. Nightfall supports Cassandra by default. Custom storage can be implemented by setting the repository class implementation configuration ``batch.history.repository``.

The job history will save the batch duration (start and end date time), application name and all the configurations used by the job.

**Configurations**:

 * **batch.history.repository**: repository implementation class. Default: ``com.elo7.nightfall.di.executors.batch.ConsoleJobHistory``.

### Cassandra JobHistory Repository

Implementation to persist job history in Cassandra. To use it set ``batch.history.repository`` to ``com.elo7.nightfall.di.executors.batch.CassandraJobRepository``.

**Configurations**:

* **batch.cassandra.hosts**: list of hosts to connect with Cassandra. Example: ``node-a,node-b,node-c``.
* **batch.cassandra.port**: connection port with the hosts, default: ``9042``.
* **batch.cassandra.user**: connection user, optional.
* **batch.cassandra.password**: user password, optional.
* **batch.cassandra.keyspace**: keyspace is equivalent to the relational database schema. Mandatory.
* **batch.cassandra.datacenter**: data center name It is used to identify a cluster, optional.
* **batch.cassandra.history.ttl.days**: time to live in days of each job history entry. Default: ``7``. 

## Processing files for batch
[FileRDD](https://github.com/elo7/nightfall/blob/master/di/src/main/java/com/elo7/nightfall/di/providers/file/FileRDD.java) provides data points from the reading of S3 files, file system or HDFS. Its the `Batch` **provider**.

## Configurations

* **file.s3.access.key**: Key ID access AWS, optional.
* **file.s3.secret.key**: Key secret access to AWS, optional.
* **file.source**: Path where DataPoints will be read. Examples:
  * S3: ``s3a://nightfall.elo7.com.br/checkpoints/NightfallJob-*.gz``
  * FileSystem: ``/home/user/checkpoints/NightfallJob-*.gz``
  * HDFS: ``hdfs://data/point/source/*.gz``.
* **file.filter**: Class to apply filters to read files.

### Filters

If you do not specify a FileFilter class no filter will be applied.

#### FileNameDateFilter

Filters sources that have a date ( "YYY-MM-dd") in your path.

This filter makes the ``${DATE}`` found the source for dates. Example: a source with ``/tmp/dt=${DATE}/*.gz``
It will be replaced by a date range, resulting in: ``/tmp/dt=2016-05-16/*.gz``.

**Configurations**:

* **file.filter.name.window.size.days**: accepted day window. Default ``1``, min value ``1``.
* **file.filter.name.window.slide.days**: Number of days discharged window end. Default ``1``, min value ``0``.
* **file.filter.name.window.date.end**: End date of the window. Default current date.

Examples:

 * Window with the last three days, ``file.source=/tmp/dt=${DATE}/``:

```
file.filter.name.window.size.days=3
file.filter.name.window.slide.days=0
file.filter.name.window.date.end=2016-05-03
```

Source: ``/tmp/dt=2016-05-13,/tmp/dt=2016-05-14,/tmp/dt=2016-05-15``.

* Window five days ago until two days ago, ``file.source=/tmp/dt=${DATE}/``:

```
file.filter.name.window.size.days=3
file.filter.name.window.slide.days=2
file.filter.name.window.date.end=2016-05-15
```

Source: ``/tmp/dt=2016-05-11,/tmp/dt=2016-05-12,/tmp/dt=2016-05-13``.
