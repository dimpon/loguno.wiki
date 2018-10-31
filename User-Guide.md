## Add dependency
The first thing you have to do add dependency to your project.
Maven.
```xml
<dependency>
  <groupId>org.loguno</groupId>
  <artifactId>loguno-processor</artifactId>
  <version>0.0.2</version>
  <scope>provided</scope>
</dependency>
```
Gradle
```xml
dependencies {
    compileOnly 'org.loguno:loguno-processor:0.0.2'
}
```
Then, add dependency for logging framework, cause Loguno only injects logging commands, but you must provide logger yourself. Now it is [[Slf4j|https://www.slf4j.org/manual.html]].

## Create logger
Just put the annotation `@Loguno.Logger` on the class.
The annotation has 3 parameters - logging framework (value), name (name of logger variable) and lazy. For example the annotation:
```java
@Loguno.Logger(value = SLF4J, lazy = true, name = "LOGGER")
public class HelloKitty {
```
creates:
```java
public class HelloKitty {
    private static final Logger LOGGER = LazyLoggerFactorySlf4j.getLogger(HelloKitty.class);
```