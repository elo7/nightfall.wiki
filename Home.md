![Nightfall](http://awoiaf.westeros.org/images/thumb/7/76/Nightfall.jpg/350px-Nightfall.jpg)

1. [What is Nightfall?](https://github.com/elo7/nightfall/wiki#what-is-nightfall)
2. [What is Nightfall for?](https://github.com/elo7/nightfall/wiki#what-is-nightfall-for)
3. [What problem does Nightfall solve?](https://github.com/elo7/nightfall/wiki#what-problem-does-nightfall-solve)
3. [Supported versions?](https://github.com/elo7/nightfall/wiki#supported-versions)

# What is Nightfall?

Welcome to the Nightfall documentation, this project aims to help the development of applications for Spark facilitating the creation of `Streams` and `Batches` jobs, also providing simple configuration for them.

# What is Nightfall for?

Nightfall is for:
- [Dependency injection on Spark jobs;](https://github.com/elo7/nightfall/wiki/how-to-use#dependency-injection-on-spark-jobs)
- [Persistent utilities for RDD consuming;](https://github.com/elo7/nightfall/wiki/how-to-use#persistent-utilities-for-rdd-consuming)
- [Kafka consumers for Simple and High Level API;](https://github.com/elo7/nightfall/wiki/kafka)
- [Processing files for batch;](https://github.com/elo7/nightfall/wiki/how-to-use#processing-files-for-batch)

# What problem does Nightfall solve?

Nightfall has to leave less verbose and laborious development of Java applications for Spark.
With the use of dependency injection its easy to create multiples tasks for a job. Note that dependency injection only occurs on the driver side. Using DI on the worker is not easy due to serialization of code when executing tasks.

Learn more about [How It Works](https://github.com/elo7/nightfall/wiki/How-it-Works) and [How To Use](https://github.com/elo7/nightfall/wiki/How-to-use).

# Supported versions

Nightfall only supports Spark ``1.6.x``. Soon we will add support for ``2.x``.
