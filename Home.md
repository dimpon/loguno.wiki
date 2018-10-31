The 0.0.3 release scope
* cascade config files
* remove reflection lib
* change visitor 
* support lombok onMethod


Here I write ideas and new features.
* ~~Lazy initialization of Loggers~~
* Passwords and sensitive information obfuscating
* Calculate methods exec time. Think about @Loguno.Wrap for classes and methods.
* Think about @Loguno.Watch, @Loguno.Catch
* custom configuration files can be placed in the packages. Once a class is processed scan the packages upward and collect loguno.properties files.  
* log a context, e.g. variables state in method, something from ThreadLocal. Context logging must be adjustable, e.g by different Strategies.
* SpEL support
* Deign extention for developers. Allow them easy to create own logger.

Need to think how to provide dependencies to logging library automatically.
Evolution of logo. The first logo is naive, then, better and better. 5 variants. 

Allow user to build own annotation, annotate with @Loguno and gets all benefits. A kind of inheritance )))

https://gist.github.com/PurpleBooth/109311bb0361f32d87a2
