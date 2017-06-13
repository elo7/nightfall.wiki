# Customizing

## Task Executor

The flow of task execution is performed by [TaskExecutor](https://github.com/elo7/nightfall/blob/master/di/src/main/java/com/elo7/nightfall/di/executor/TaskExecutor.java), which has a default implementation. To use your own executor you need to create a provider of ``TaskExecutor``, see [Guice Docs](https://github.com/google/guice/wiki/LinkedBindings) for additional information.

## Modules

If you need any adicional [Module](https://github.com/google/guice/blob/master/core/src/com/google/inject/Module.java), just create a class that extends ``AbstractModule`` and annotate it with ``@ModuleProvider``, so Nightfall will add them to the Guice modules, see [SparkModule](https://github.com/elo7/nightfall/blob/master/di/src/main/java/com/elo7/nightfall/di/providers/SparkModule.java) as an example.

## SparkSession

The SparkSession is provided by [SparkSessionProvider](https://github.com/elo7/nightfall/blob/master/di/src/main/java/com/elo7/nightfall/di/providers/SparkSessionProvider.java), unfortunatelly at the moment is not possible to customize it.
