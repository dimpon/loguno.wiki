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

## [[User Guide|User Guide]]



### The 0.0.3 release scope
* cascade config files
* remove reflection lib
* change visitor 
* support lombok onMethod
