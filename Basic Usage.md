# Basic Usage

This page covers many of the core concepts that will help you build your Discord bot. This page assumes knowledge of [Reactive Programming](./Reactive%20Programming.md) and basic familiarity with [Reactor](http://projectreactor.io/docs/core/release/reference/).

Recall the example from the readme:
```java
final DiscordClient client = new DiscordClientBuilder("token").build();

client.getEventDispatcher().on(ReadyEvent.class)
        .subscribe(ready -> System.out.println("Logged in as " + ready.getSelf().getUsername()));

client.getEventDispatcher().on(MessageCreateEvent.class)
        .map(MessageCreateEvent::getMessage)
        .filter(msg -> msg.getContent().map(content -> content.equals("!ping")).orElse(false))
        .flatMap(Message::getChannel)
        .flatMap(channel -> channel.createMessage(spec -> spec.setContent("Pong!")))
        .subscribe();

client.login().block();
```
In this snippet, we create and launch a bot which responds to `"!ping"` with `"Pong!"`. Let's go through and understand each part of it.

## DiscordClient
The `DiscordClient` is one of the most important components of Discord4J. With [its many useful methods](JAVADOCS LINK), it is the top level facillitator of communication between you and Discord. In general, if you're looking for how to do something, `DiscordClient` is a good place to start your search.

For more advanced users: When logged in, a `DiscordClient` represents a single [Shard](https://discordapp.com/developers/docs/topics/gateway#sharding) connection to Discord.

### DiscordClientBuilder
To obtain a `DiscordClient` instance, we use a `DiscordClientBuilder` which allows the customization of many properties of the client. In this example, the defaults work well so we just pass in our bot authorization token. We could also customize the bot's initial presence, what shard the client should log in, and a few more [options](JAVADOCS LINK).

## EventDispatcher
From the `DiscordClient`, we obtain an `EventDispatcher` which allows us to react to many things that happen in Discord. You can read more about events on the [Events](./Events.md) page. `EventDispatcher#on()` is used to filter the type of event we want. In this example we react to two different events: `ReadyEvent` and `MessageCreateEvent`. Let's look at these specifically how we handle each.

### ReadyEvent
[This event](JAVADOC LINK) is fired upon initial connection to Discord. To better show what is happening, let's expand the example with some types:
```java
Flux<ReadyEvent> readyEvents = client.getEventDispatcher().on(ReadyEvent.class);
readyEvents.subscribe((ReadyEvent ready) -> System.out.println("Logged in as " + ready.getSelf().getUsername()));
```
`EventDispatcher` allows us to obtain a `Flux` of any Event received from Discord. For those familiar with Reactor, the power in this should be apparent. Don't worry if it's not, we'll dive in with it in the next example. In this example, we don't need to do anything special, so we just `subscribe` to the flux and log when the event is received.

Note: For users familiar with Discord4J v2.x, this event is *not* the same. See [Migration from 2.x](./Migration%20from%202.x.md) for more information.

### MessageCreateEvent
[This event](JAVADOC LINK) is fired when a message is sent in any channel the bot has permissions to read. This is how we handle the `"!ping"` messages. This example is much more involved than the handling of `ReadyEvent`, so let's walk through each step:

First, we obtain a `Flux<MessageCreateEvent>` from the `EventDispatcher` just like we did for the `ReadyEvent`. Then, we extract the `Message` from the event using `map()` and `filter()` it based on the message's content. Once we know that the message we received is one with the content `"!ping"`, we use `flatMap()` to obtain the `TextChannel` in which the message was sent (If you're wondering why we use `flatMap()` here instead of `map()`, see the [FAQ](./FAQ.md)). Next, we use `TextChannel#createMessage()` to send a message in the same channel with the content `"Pong!"`. Once our pipeline is finished, we `subscribe()` to finish it off.

For the sake of completeness and to aide in understanding, here's the whole thing expanded out and with types:
```java
Flux<MessageCreateEvent> messageCreateEvents = client.getEventDispatcher().on(MessageCreateEvent.class);
Flux<Message> messages = messageCreateEvents.map(MessageCreateEvent::getMessage);
Flux<Message> pingMessages = messages.filter(msg -> msg.getContent().map(content -> content.equals("!ping")).orElse(false));
Flux<TextChannel> textChannels = pingMessages.flatMap(Message::getChannel);\
Flux<Message> sentMessages = textChannels.flatMap(channel -> channel.createMessage(spec -> spec.setContent("Pong!")));
sentMessages.subscribe();
```

## Login
Once we've set up our event handlers, all that's left is to make a connection to Discord. `DiscordClient#login()` gives you a `Mono<Void>` which you must subscribe to in order to begin the connection process. The completion of this `Mono` signals the end of the connection. Since our program is only a Discord bot, and we want to connect indefinitely, it's enough to simply `block()` on this.