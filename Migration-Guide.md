## Introduction
Discord4J v3 is a completely different programming paradigm compared to v2. Rather than it being focused around synchronous, blocking invocations; everything is handled in an asynchronous, reactive context. The API has also been completely refactored, allowing D4J to provide a much cleaner, richer, consistent, and flexible approach to bot development.

## Blocking
The core of Discord4J's design is centered around [reactive programming](https://github.com/Discord4J/Discord4J/wiki/Reactive-(Reactor)-Tutorial), using Reactor as its implementation. This is primarily focused around 2 classes, `Mono` and `Flux`. While `Mono` and `Flux` are designed for asynchronous computations, they do offer synchronous conversions for more traditional imperative programming that will be familiar to v2 developers.

###### ⚠️ Warning ⚠️
> Blocking completely eliminates any and all benefits of reactive programming. We ***highly*** recommend that you learn more about reactive programming and eventually convert your code to be more reactive after the initial migration for better performance and scalability.

Any method that returns a `Mono` or `Flux` must be "subscribed" to in order for an action to be performed. This is vastly different compared to v2, where simply invoking the method *instantly* caused the method to execute. To mimic that behavior, we can simply call `Mono#block`:

```java
TextChannel channel = (TextChannel) discordClient.getChannelById(Snowflake.of(1234567890L)).block();
channel.createMessage("Hello World").block();
```

`Flux` can be converted to a `Mono` using `Flux#collectList`.

```java
List<Role> roles = guild.getRoles().collectList().block();
```

### JDA Developers
`Mono` is a significantly more powerful version of `RestAction`. It provides both an analog to `queue` and `complete` (`subscribe` and `block`) while additionally providing *many* more operations for easier and more generic handling of data and actions both synchronously and asynchronously.

### Javacord Developers
`Mono` is a significantly more powerful version of `CompletableFuture`. It provides a more concise, standard, and easier manipulation of data and actions asynchronously compared to `CompletableFuture`'s copious amounts of `apply` and `handle` methods and still provides an analog to `get` (or `await`) via `Mono#block`.  In fact, a `Mono` can be converted [to](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/Mono.html#toFuture--) and [from](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/Mono.html#fromFuture-java.util.concurrent.CompletableFuture-) a `CompletableFuture` natively.

## EventDispatcher and IListener
`EventDispatcher` has been reworked and `IListener` (and consequently `@EventSubscriber`) has been completely removed in v3. To "listen" for an event, simply call `EventDispatcher#on` and *subscribe* for its contents:

```java
eventDispatcher.on(MessageCreateEvent.class).subscribe(event -> /* do stuff */);
```

To replicate `IListener`'s functionality you may use the following example:

```java
interface EventListener<T extends Event> {
    Class<T> getEventType();
    void execute(T event);
}

...

EventListener<MessageCreateEvent> listener = ...
eventDispatcher.on(listener.getEventType()).subscribe(listener::execute);
```

## Specs
In v2, it was not possible to create or edit entities with multiple properties without sending multiple requests to Discord. In v3, this inefficiency has been completely removed entirely thanks to "Specs", short for "Specification". As the name implies, a `Spec` applies a specification which defines how an entity should be created or edited. `Specs` are generally found in methods prefixed with `create` or `edit`, using a `Consumer` parameter. Utilizing a `Spec` is both natural and simple:

```java
message.edit(messageSpec -> {
    messageSpec.setContent("New Content");
    messageSpec.setEmbed(embedSpec -> {
        embedSpec.setTitle("New Title");
        embedSpec.setDescription("New Description");
    });
}).block();
```

If you do not require multiple properties to be utilized at once, a `Spec` can be simplified down to an expression lambda:

```java
message.edit(spec -> spec.setContent("New Content")).block();
```

### Templates
It is not uncommon to provide a "template" to reduce duplication of code, especially for actions such as creating a message with an embed. To provide a "template" for a `Spec`, simply define a `Consumer`:
```java
Consumer<EmbedCreateSpec> template = spec -> {
    spec.setAuthor("MyBot#42");
    spec.setColor(Color.RED);
};

...

channel.createMessage(messageSpec -> messageSpec.setEmbed(spec -> {
    spec.setDescription("Unique description");
    template.accept(spec);
})).block();
```

## ReadyEvent
`ReadyEvent` in v3 now represents Discord's [ReadyEvent](https://discordapp.com/developers/docs/topics/gateway#ready), which is sent before any `GuildCreateEvent`. This is different from v2 where `ReadyEvent` was defined when the bot was "ready", meaning all guilds have been received. In exchange, however, v3 does not require the bot to be "ready" to execute any actions (such as sending a message). This, consequently, also means v3 does not require the bot to be *logged in* to perform actions to Discord.

To mimic v2's `ReadyEvent`, i.e. know when all guilds have been received, you may use the following example:

```java
discordClient.getEventDispatcher().on(ReadyEvent.class) // Listen for ReadyEvent(s)
    .map(event -> event.getGuilds().size()) // Get how many guilds the bot is in
    .flatMap(size -> client.getEventDispatcher()
        .on(GuildCreateEvent.class) // Listen for GuildCreateEvent(s)
        .take(size) // Take only the first `size` GuildCreateEvent(s) to be received
        .collectList()) // Take all received GuildCreateEvents and make it a List
    .subscribe(events -> /* All guilds have been received, client is fully connected */);
```

## Miscellaneous
There are many small, but noticeable changes in v3 compared to v2. All of these changes have been made to make the API more cleaner, richer, consistent, and flexible compared to the dated practices and design decisions in v2. This section will cover some of the larger design changes that will certainly impact migration capabilities:

* `IUser` in v2 has been split into two separate entities, `User` and `Member`. The former represents a generic "user" in Discord, while the latter represents the former, but in context of belonging to a `Guild`. This allows a definitive separation of methods when dealing with users in Discord under varying circumstances. For example, when handling private messages, bots will be interacting with an `User` compared to `Member` if they were handling messages from a `Guild`.

* The channel hierarchy has been completely overhauled to allow far more definitive separation of methods when dealing with channels in Discord under varying circumstances. Below is a diagram of the new channel hierarchy:
![](https://i.imgur.com/SXSpbby.png)

* Voice in v3 has been significantly upgraded to be more modular and allow native implementations of the UDP protocol which can help reduce stutters and increase overall efficiency. For a simple implementation of [LavaPlayer](https://github.com/sedmelluq/lavaplayer) using v3, refer to [ExampleVoicebot](https://github.com/Discord4J/Discord4J/blob/v3/core/src/test/java/discord4j/core/ExampleVoiceBot.java).

* `RequestBuffer` and `RequestBuilder` have been completely removed in v3. All requests to Discord will automatically handle rate limits, buffered (queued), and executed in order by default.