# How to use
First of all you need to [add Nightfall to your project](add-nightfall-to-your-project).

To use dependency inject you need to create a main class to boot the container. This class need to be annotated with `@Nightfall`, which requires an ``ExecutionMode``.
- ``ExecutionMode.BATCH`` for batch jobs.
- ``ExecutionMode.STREAM`` for stream jobs.

This is required because Spark has different apis for reading and/or wrinting to streams and batches.

The tasks to be performed mandatorily need to be annotated with `Task`, otherwise they will not be injected.

1. ["Hello World!"](#hello-world)
2. [Dependency injection on Spark jobs](#dependency-injection-on-spark-jobs)
4. [Streaming Listener](#streaminglistener)

## Hello World

The following is a `Stream` example using ``nightfall-kafka-0_10``:
First of all the main application to start the container:
```java
@Nightfall(ExecutionMode.STREAM)
public class KafkaApplicationExample {

    public static void main(String[] args) {
        NightfallApplication.run(KafkaApplicationExample.class, args);
    }
}
```

Task example what you want to run:
```java
@Task
@Singleton
class KafkaExampleTask implements TaskProcessor {

    private static final long serialVersionUID = 1L;
    private final Dataset<Row> events;

    @Inject
    KafkaExampleTask(@Kafka Dataset<Row> events) {
        this.events = events;
    }

    @Override
    public void process() {
        events
                .selectExpr("CAST(value AS STRING)")
                .as(Encoders.STRING())
                .writeStream()
                .format("console")
                .start();
    }
}
```
[View source code for Stream](https://github.com/elo7/nightfall/blob/master/examples/src/main/java/com/elo7/nightfall/examples/stream/kafka)

[View source code for Batch](https://github.com/elo7/nightfall/tree/master/examples/src/main/java/com/elo7/nightfall/examples/batch/simple)

## Dependency injection on Spark jobs
To inject dependencies on `Tasks` you just need to annotate the constructor with `@Inject`, just like that:
```java
@Task
@Singleton
public class MyBeanExampleTask implements TaskProcessor {

    private static final long serialVersionUID = 1L;

    private final SparkSession session;
    private final MyBean myBean;

    @Inject
    public MyBeanExampleTask(MyBean myBean, SparkSession session) {
        this.myBean = myBean;
        this.session = session;
    }

    @Override
    public void process() {
        session.createDataset(Arrays.asList("input 1", "input 2", "invalid input"), Encoders.STRING())
                .foreach(myBean::log);
    }
}
```
*Note*: injection not only works for `Tasks`, `MyBean` **can inject other object**, like this:
```java
public class MyBean implements Serializable {

    private static final long serialVersionUID = 1L;
    private static final Logger LOGGER = LoggerFactory.getLogger(MyBean.class);

    private final MyReporter reporter;

    @Inject
    public MyBean(MyReporter reporter) {
        this.reporter = reporter;
    }

    public void log(Row row) {
        reporter.sendMetric();
        LOGGER.info("######################## \n Processed: {} \n ######################## ", row);
    }
}
```

[View source code for Batch](https://github.com/elo7/nightfall/tree/master/examples/src/main/java/com/elo7/nightfall/examples/batch/injection)

## StreamingListener

Any [StreamingListener](https://spark.apache.org/docs/latest/api/java/org/apache/spark/streaming/scheduler/StreamingListener.html) can be automatically added to Spark streaming listener by:
  * Annotating the class with ``@Component``
  * Enable it in your properties: ``com.elo7.nightfall.di.providers.reporter.ConsoleReporter=true``

[View source code for ConsoleReporter](https://github.com/elo7/nightfall/tree/master/di/src/main/java/com/elo7/nightfall/di/providers/reporter/ConsoleReporter.java)
