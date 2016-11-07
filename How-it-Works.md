1. [Dependency Injection](How-it-Works#dependency-injection)
2. [Bootstrap](How-it-Works#bootstrap)
3. [Configurations](How-it-Works#configurations)

## Dependency Injection

Internally Nightfall uses [Netflix Governator](https://github.com/Netflix/governator/wiki) and [Google Guava](https://github.com/google/guava/wiki) to provide the injection, which can only happen at the driver side of a Spar application. Due to serialization of functions is no possible at the time to use injection on a worker.

Nightfall enables the development stage of Guava, so all beans are eagerly created. We do this to avoid problems with lazy initialization with the injected beans.

Also to use a Nightfall all jobs required that ``spark.driver.userClassPathFirst`` is set to true, otherwise expect Nightfall dependency injection won't work.

To use Nightfall you just need to annotate your main class with one provider:
```java
import com.elo7.nightfall.di.NightfallApplication;
import com.elo7.nightfall.di.providers.kafka.KafkaSimple;

@KafkaSimple
public class ExampleStreamApplication {

    public static void main(String[] args) {
        NightfallApplication.run(ExampleStreamApplication.class, args);
    }
}
```

Nightfall flow:

- Bootstrap the application
- Look for all classes annotated with ``@Task``
- Run them passing the RDD read from the source provider.

So if you use ``@KafkaSimple``, the kafka provider will create the DStream with kafka as source, Nightfall will look for classes that are annotated with ``@Task`` and that implements ``StreamTaskProcessor``, them, all these classes are executed.

## Bootstrap

When an Nightfall application starts the run method creates the ``com.google.inject.Injector`` using as a the ``com.elo7.nightfall.di.NightfallBootStrapModule`` as the bootstrap module.

The NightfallBootStrapModule with perform the following tasks:
* Load properties from sources indicated at the runtime
* Bind the data provider based on the annotation in the application main class

By default Nightfall will scan all classes in the Nightfall package and in the main class package. Classes annotated with ``com.elo7.nightfall.di.Component`` and ``com.elo7.nightfall.di.Task`` are candidates for binding implementations.

## Configurations

Nightfall supports three sources of configuration:

- Class path, which will look in the class path for the ``nightfall.properties`` file
- Local file through the runtime flag ``-e file://file/path.properties``
- From Zookeeper through the runtime flag ``-e zookeeper://host:port,host2:port/file/path.properties``

The file is loaded from the source and all it's properties can be injected using [Governator configuration mapping](https://github.com/Netflix/governator/wiki/Configuration-Mapping#configuration).

Example:

```shell
java -jar MyApplication.jar -e file://file/path.properties
```
