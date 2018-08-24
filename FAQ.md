## X isn't working?

In reactor you need to call .`subscribe()` to do the action you defined. This method tells reactor to execute the action and return the result to you asynchronously. In v2 you could say `channel.sendMessage("hello world");` but in v3 you only told Reactor HOW to do it, not TO do it. This is how it looks in v3: `channel.createMessage("hello world").subscribe();`. Another benefit of this is that all calls automatically handle Discord's rate limit for you. 

Another reason might be that you're nesting your objects. Remember that if something returns a Mono/Flux you need to flatMap. For instance if you do `channel.createMessage("hello world").map(m -> m.edit("Hello, World!"));` you'll have a `Mono<Mono<Message>>`. Calling `.subscribe()` on that will cause it to send the message, but not edit. If you do `.flatMap(m -> m.edit("Hello, World!"));` instead, it'll do both actions. This can also be done instead of doing `.subscribe(m -> m.edit("Hello, world!").subscribe());`, you should avoid using so many subscribes.


## How can I get an easy to work with object?

You could call Mono#block() if you really wanted to, but that would slow down your code. It's much preferred to use the reactor methods. You'll mostly be using `map`, `flatMap`, `filter`, and `filterWith`. You can look at our quick [reactor tutorial](https://github.com/Discord4J/Discord4J/wiki/Learning-Reactor-in-Y-Minutes) to learn how to use these effectively. 