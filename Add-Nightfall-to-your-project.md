# Add Nightfall to your project
You can add the Nightfall sub-modules like this:
###### Nightfall Dependency Injection
```xml
<dependency>
    <groupId>com.elo7.nightfall</groupId>
    <artifactId>nightfall-di</artifactId>
    <version>${nightfall.version}</version>
</dependency>

```
###### Nightfall Relational Persistency
```xml
<dependency>
    <groupId>com.elo7.nightfall</groupId>
    <artifactId>nightfall-cassandra</artifactId>
    <version>${nightfall.version}</version>
</dependency>
```

###### Nightfall No Relational Cassandra
```xml
<dependency>
    <groupId>com.elo7.nightfall</groupId>
    <artifactId>nightfall-relational</artifactId>
    <version>${nightfall.version}</version>
</dependency>
```

## Nightfall dependencies
```xml
<dependency>
    <groupId>org.apache.spark</groupId>
    <artifactId>spark-core_2.10</artifactId>
    <version>1.6.1</version>
</dependency>
<dependency>
    <groupId>org.apache.spark</groupId>
    <artifactId>spark-streaming_2.10</artifactId>
    <version>1.6.1</version>
</dependency>
<dependency>
    <groupId>org.apache.spark</groupId>
    <artifactId>spark-streaming-kafka_2.10</artifactId>
    <version>1.6.1</version>
</dependency>
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>18.0</version>
</dependency>
<dependency>
    <groupId>org.apache.hadoop</groupId>
    <artifactId>hadoop-aws</artifactId>
    <version>2.7.1</version>
</dependency>
<dependency>
    <groupId>com.amazonaws</groupId>
    <artifactId>aws-java-sdk</artifactId>
    <version>1.7.4</version>
</dependency>
<dependency>
    <groupId>com.netflix.governator</groupId>
    <artifactId>governator</artifactId>
    <version>1.12.11</version>
</dependency>
<dependency>
    <groupId>com.datastax.cassandra</groupId>
    <artifactId>cassandra-driver-core</artifactId>
    <version>2.1.10</version>
</dependency>
```
