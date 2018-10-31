The first thing you have to do add dependency to your project:
```
<dependency>
  <groupId>org.loguno</groupId>
  <artifactId>loguno-processor</artifactId>
  <version>0.0.2</version>
  <scope>provided</scope>
</dependency>
```
or
```
dependencies {
    compileOnly 'org.loguno:loguno-processor:0.0.2'
}
```
Then, add dependency to logging framework, cause Loguno only injects logging commands, but you must provide logger yourself.