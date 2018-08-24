## Implementation
Discord4J extensively utilizes logging throughout their modules that will be forwarded to your implementation of choice, according to Reactor [``Loggers``](https://projectreactor.io/docs/core/release/api/reactor/util/Loggers.html) class which picks up common logging frameworks at startup and configures logging appropriately.

- If you have any [SLF4J](https://www.slf4j.org/) implementation available, it will be picked up first.
- As a fallback, it will log to the console, using `System.err` for the `WARN` and `ERROR` log levels and `System.out` for the rest.
- If you prefer to log to JDK `java.util.logging` you must set the `reactor.logging.fallback` system property to `JDK`, For example, if running from the command line: `-Dreactor.logging.fallback=JDK`

## Logging a Stream
You have the ability to log events in a reactive sequence, like those coming from Discord4J. The `log()` operator is able to do that, peeking at every signal that goes through the operator. You can learn more about this operator on the Reactor reference guide [here](http://projectreactor.io/docs/core/release/reference/#_logging_a_stream).

## Configuration
TODO Logback example

## Available loggers
TODO