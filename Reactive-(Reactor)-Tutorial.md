## Introduction
Discord4J uses [Reactor](https://projectreactor.io/) as the implementation of [reactive-streams](http://www.reactive-streams.org/) which follows [The Reactive Manifesto](https://www.reactivemanifesto.org/).

[Reactive programming](https://en.wikipedia.org/wiki/Reactive_programming) is a programming paradigm where data is expressed in "streams" and changes to these "streams" is propagated downwards (or "downstream"). This is achieved with a [declarative](https://en.wikipedia.org/wiki/Declarative_programming) style of programming, where the programmer builds the structure of the program that dictates logic, rather than handling its control flow directly. A very popular implementation of declarative programming is [SQL](https://en.wikipedia.org/wiki/SQL) and in Java declarative programs can be easily achieved using [lambdas](https://github.com/Discord4J/Discord4J/wiki/Lambda-Tutorial).

### Benefits
Since reactive programming expresses data in streams we can fine tune its implementation details to provide a system where data is handled asynchronously and control *how much* data is handled at any given time.

Consider Discord, which *pushes* data to users in the form of *events* as they occur. In a normal synchronous system, it is expected that once an *event* is received, to process it immediately, then handle the next one. For very small systems, this is adequate and simple, but once more events are received in a smaller time frame, the longer it will take to process them one by one. A solution to this is to process events *asynchronously* by creating new threads and handling multiple events in parallel where each thread handles one event at a time. While this solution is better, it does have its drawbacks:
* Threads are expensive to create and can have significant overhead (especially in a GC language like Java).
* Having a constant number of threads limits your output to exactly the amount of threads you have. This can cause massive latency issues for your application as it begins to grow.
* You are still wasting time and resources having threads occasionally "wait" or "block" for I/O operations (in the case of Discord, this can be as simple as creating a message (input) and waiting for a response (output)).

Reactive programming can address all of these issues by handling all the logic asynchronously and having the data "share" resources like threads. How it accomplishes this is is explained much later, but by addressing these issues you can have a **scalable, responsive, and efficient application no matter how big or small it will grow**.

## Reactor Basics
You can view Reactor as simply an implementation of reactive programming in Java. While Java does provide a mechanism for better delegation of *work* (`ForkJoin`), this is unnecessarily complicated and does not provide nearly as much utility and robustness as Reactor.
### Publisher
A `Publisher` is actually a `reactive-streams` concept, and is even part of the [Flow API](https://docs.oracle.com/javase/9/docs/api/java/util/concurrent/Flow.Publisher.html). In short, a `Publisher` *publishes* data to the stream. In Discord, the "publisher" is Discord itself; they "publish" or "push" data to users and acts as a source of data. All data begins with the `Publisher`.
### Subscriber
A `Subscriber` is also a `reactive-streams` concept, and is also part of the [Flow API](https://docs.oracle.com/javase/9/docs/api/java/util/concurrent/Flow.Subscriber.html). A `Subscriber` "subscribes" or "consumes" data from the stream. In Discord, the "subscriber" is us, the users; we take the data provided to us from Discord and process it in a way to monitor activity or respond in some fashion. All data ends at the `Subscriber`.
### Subscription
Also a `reactive-streams` concept and part of the [Flow API](https://docs.oracle.com/javase/9/docs/api/java/util/concurrent/Flow.Subscription.html), a `Subscription` manages the link between a `Publisher` and a `Subscriber`. The `Subscription` tells the `Publisher` how much the `Subscriber` is willing to process and can cancel the stream at any time. While you as a programmer using Reactor will not see `Subscription` often, it is useful to know how the `Publisher` and `Subscriber` "talk" to each other and how the flow of data is actually controlled.
### Mono
A [Mono](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/Mono.html) represents a stream of data that either has an element, or not. It is the reactive equivalent of an [Optional](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html) where either there is data to process or not, or `[0|1]` in mathematical notation. Consequently, since it is a "provider" or a "source" of data, it is also an implementation of `Publisher`.
### Flux
A [Flux](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/Flux.html) represents a stream of possibly unlimited data. It is the reactive equivalent of a [Stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html) where there can be an infinite amount of data to process, or `[0|N]` in mathematical notation. Consequently, since it is a "provider" or a "source" of data, it is also an implementation of `Publisher`.
### Basic Usage
Let's print a simple "Hello World" reactively.
```java
Mono.just("Hello World").subscribe(System.out::println);
// or
Flux.just('H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '\n').subscribe(System.out::print);
```
The first line works as follows:
1) We create a `Mono` that will have an element, `"Hello World"`.
2) We *subscribe* to this data, creating a *subscription*, which allows the data to flow to our `System.out::println` method reference which consumes the data. It is important to note `subscribe` for both `Mono` and `Flux` has a myriad of overloads, but for this one we are simply [consuming](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/Mono.html#subscribe-java.util.function.Consumer-).

The second line works as follows:
1) We create a `Flow` that will has multiple elements that eventually spell out "Hello World" with a newline character.
2) We *subscribe* to this data, creating a *subscription*, which allows the data to flow to our `System.out::print` method reference which consumes the data.

It is important to note for the `Flux` example it is just as valid to do this:
```java
Flux.just("Hello World").subscribe(System.out::println);
```
Flux can represent a possibly infinite amount of data. This can be as small as no elements, one element, two elements, or a billion elements; it does not matter. Reactor provides `Mono` as a simple way to express "one element" similar to how `Optional` can be seen as a simple way to express "one element" or `Stream`. So even if you know you're only going to have at most one element, you can use `Flux`, it is better to use `Mono` instead.

The main takeway from these examples is the use of `subscribe`. Without any `subscribe`, no `Subscription` is created and thus data will never flow. The use of `subscribe` is critical, and without it our program will simply do nothing.