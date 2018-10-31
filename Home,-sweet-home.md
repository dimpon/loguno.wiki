## At first, when this lib can be useful. 

* Reduce runtime work as much as possible, prepare everything in compile time;
* Have possibility to switch to the next logging framework, or build you code without logging at all, or leave only INFO and ERROR commands without codechanges; (noe Slf4j is supported)
* Have a standard (but in the same time flexible configured) logging messages;
* Have lazy loggers (created only when them really needed);
* Be able to implement own logger and logging commands and inject it in your code in compile time; (coming)
* Log context when it needed, MDC (Mapped Diagnostic Context); (coming)
* Be compatible with others tools, like Lombok, Dagger2 etc; (coming)
* Have configurable strategies for logging collections in human readable way; (coming)
* Use condition for managing the logging logic; (coming)

## [[User guide|User guide]]



### The 0.0.3 release scope
* cascade config files
* remove reflection lib
* change visitor 
* support lombok onMethod


////////////////////////////////////////////////////

Here I write ideas and new features.
* ~~Lazy initialization of Loggers~~
* Passwords and sensitive information obfuscating
* Calculate methods exec time. Think about @Loguno.Wrap for classes and methods.
* Think about @Loguno.Watch, @Loguno.Catch
* ~~custom configuration files can be placed in the packages. Once a class is processed scan the packages upward and collect loguno.properties files.~~  
* log a context, e.g. variables state in method, something from ThreadLocal. Context logging must be adjustable, e.g by different Strategies.
* SpEL support
* Deign extention for developers. Allow them easy to create own logger.

Need to think how to provide dependencies to logging library automatically.
Evolution of logo. The first logo is naive, then, better and better. 5 variants. 

Allow user to build own annotation, annotate with @Loguno and gets all benefits. A kind of inheritance )))

https://gist.github.com/PurpleBooth/109311bb0361f32d87a2
