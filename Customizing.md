# Customizing

## Provider

Custom providers can be created by annotating your provider annotation with ``@ExecutorProvider`` and ``@BindingAnnotation``:

```java
@BindingAnnotation
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@ExecutorProvider(
		provider = MyStreamingContextProvider.class,
		module = MyModuleProvider.class,
		additionalModules = {MyAdditionalModule.class})
public @interface MyCustomProvider {
}
```

The ``@ExecutorProvider`` configurations are described below:

* **provider**: a class that implements ``com.google.inject.Provider<T>``, this class must create a ``JavaStreamingContext`` for streams (see [KafkaHighLevelStreamingContextProvider](https://github.com/elo7/nightfall/blob/nightfall-os/di/src/main/java/com/elo7/nightfall/di/providers/kafka/highlevel/KafkaHighLevelStreamingContextProvider.java) as example) or an RDD for batches.
* **module**: the module class is used to create the binding for tasks. So with it you can create your own task processor. It is recommended to use [StreamingModuleProvider](https://github.com/elo7/nightfall/blob/nightfall-os/di/src/main/java/com/elo7/nightfall/di/providers/spark/stream/StreamingModuleProvider.java) as module for streams, for batches you should use [BatchTaskProvider](https://github.com/elo7/nightfall/blob/nightfall-os/di/src/main/java/com/elo7/nightfall/di/providers/spark/batch/BatchTaskProvider.java).
* **additionalModules**: additional modules to bind custom beans.

See [How to use](https://github.com/elo7/nightfall/wiki/how-to-use) for more examples.

## Nightfall Module

The module class has the responsibility to bind the executor with the data source. We can take the [FileRDD](https://github.com/elo7/nightfall/blob/nightfall-os/di/docs/FileRDD-provider.md) as an example, which has a [FileRDDProvider](https://github.com/elo7/nightfall/blob/nightfall-os/di/src/main/java/com/elo7/nightfall/di/providers/file/FileRDDProvider.java) as provider and a [DataPointBatchTaskProvider](https://github.com/elo7/nightfall/blob/nightfall-os/di/src/main/java/com/elo7/nightfall/di/providers/spark/batch/DataPointBatchTaskProvider.java) as module.

The [DataPointBatchTaskProvider](https://github.com/elo7/nightfall/blob/nightfall-os/di/src/main/java/com/elo7/nightfall/di/providers/spark/batch/DataPointBatchTaskProvider.java) will bind the execution of tasks with [DataPointBatchTaskExecutor](https://github.com/elo7/nightfall/blob/nightfall-os/di/src/main/java/com/elo7/nightfall/di/executors/DataPointBatchTaskExecutor.java), thus, only the tasks annotated with ``@Task`` that implements the interface [BatchTaskProcessor](https://github.com/elo7/nightfall/blob/nightfall-os/di/src/main/java/com/elo7/nightfall/di/tasks/BatchTaskProcessor.java) of the ``DataPoint<String>`` type, which is passed to the super class [AbstractNightfallModule](https://github.com/elo7/nightfall/blob/nightfall-os/di/src/main/java/com/elo7/nightfall/di/AbstractNightfallModule.java).

Also the ``contextProvider`` is injected using a ``Named`` due to problems with generics binding. This is done by [NightfallBootStrapModule](https://github.com/elo7/nightfall/blob/nightfall-os/di/src/main/java/com/elo7/nightfall/di/NightfallBootStrapModule.java):

```java
	// Workaround to bind provider within ModuleProvider
	binder
		.bind(String.class)
		.annotatedWith(Names.named("contextProvider"))
		.toInstance(provider.getName());
```

