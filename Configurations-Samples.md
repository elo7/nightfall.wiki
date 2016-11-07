# Configurations samples

### Stream Relational
To use a stream with relational database you will use this configurations:
```yml
# Kafka Consumer
kafka.brokers=192.168.99.100:9092
kafka.topics=sample_events

# If you want to control Kafka Offset in Cassandra
kafka.offset.persistent=false
kafka.cassandra.hosts=cassandra
kafka.cassandra.keyspace=kafka
kafka.cassandra.auto.migration=false
kafka.cassandra.user=
kafka.cassandra.password=
kafka.cassandra.datacenter=

# Stream Configurations
stream.batch.interval.ms=15000
stream.provider.converter=com.elo7.nightfall.di.providers.spark.stream.DataPointStreamContextConverter
stream.checkpoint.directory=/Users/developer/dev/tmp/examples/HelloWorldJob

# Monitoring config
reporter.statsd.host=localhost
reporter.statsd.port=8125
reporter.statsd.prefix=dev.spark
 If you want to disable metrics change to `false`
reporter.enabled=true
# If you want to expose metrics with JMX
#reporter.class=com.elo7.nightfall.di.providers.reporter.jmx.JMXReporterFactory
# If you want to send metrics to StatsD
reporter.class=com.elo7.nightfall.di.providers.reporter.statsd.StatsDReporterFactory
# If you want to log metrics in console #reporter.class=com.elo7.nightfall.di.providers.reporter.console.ConsoleReporterFactory

# Relational Configuration
# Data Source
database.url=jdbc:postgresql://localhost:5432/example
database.user=developer
database.pass=
database.driver.class=org.postgresql.Driver
```

### Stream Cassandra
To use stream with Cassandra you can change the `Relational Configuration` by those settings:
```yml
# Cassandra Configuration
cassandra.hosts=192.168.99.100
cassandra.port=9042
cassandra.keyspace=example
cassandra.user=
cassandra.password=
cassandra.datacenter=
```

### Batch example
```yml
# Monitoring config
reporter.statsd.host=localhost
reporter.statsd.port=8125
reporter.statsd.prefix=dev.spark
reporter.enabled=false
reporter.class=com.elo7.nightfall.di.providers.reporter.statsd.StatsDReporterFactory

# Cassandra Configuration
# Cassandra
cassandra.hosts=192.168.99.100
cassandra.port=9042
cassandra.keyspace=example
cassandra.user=
cassandra.password=
cassandra.datacenter=

# Batch Configuration
# File Configuration
# If you want only one source of data
file.s3.access.key=
file.s3.secret.key=
file.source=/tmp/example
# If you want a data source that has a range of dates
#file.source=/tmp/example/${DATE}.gz
#file.filter.class=com.elo7.nightfall.di.providers.file.filter.FileNameDateFilter
#file.filter.name.window.size.days=5
#file.filter.name.window.slide.days=0
#file.filter.name.window.date.end=2016-10-25

# Batch
# If you want to store the settings of a job ran in Cassandra
batch.history.class=com.elo7.nightfall.di.executors.batch.CassandraJobRepository

# Cassandra - Job History
batch.cassandra.hosts=cassandra.integration.vpc.elo7aws.com.br
batch.cassandra.port=9042
batch.cassandra.user=
batch.cassandra.password=
batch.cassandra.keyspace=kafka
batch.cassandra.datacenter=
batch.cassandra.history.ttl.days=7
```
