# Java-examples Project

Random java examples. It's like Junit but for the purpose of quickly checking how a piece of code works or a library without making a large main class to
activate something.

## Set-up

Before starting the application use `mvn clean verify -DskipTests` to set everything up.

To download only the dependencies use `mvn dependency:resolve`.

## Running the application

### IntelliJ

There is a JavaExamples run configuration that be selected.

### Terminal

Via shade plugin:

```shell
mvn clean verify -DskipTests
java -jar target/java-examples-1.0.0.jar
```

Via exec plugin:

```shell
mvn clean compile exec:java 
```

## How to create examples

Create package and a class inside it. In this class create a method with the `@Example` annotation to make automatically be picked up when running the
application.

Example:

```java
package nl.rdb.java_examples.random_package_name;

import lombok.extern.slf4j.Slf4j;
import nl.rdb.java_examples.scanner.Example;

@Slf4j
public class RandomExample {

    @Example(name = "API sorting")
    void testStreams() {
        // Some java streams logic
    }
}
```