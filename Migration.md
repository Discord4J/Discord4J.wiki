# DISCLAIMER

### This will just be some of the basic stuff you'll need to understand. This is by no means a full indepth tutorial on how to transfer every single piece of code. You have been warned.


## Events

This section covers the concept of events in the context of Discord and how to make use of them in your bot with Discord4J.

Events are the way in which you can detect "things that happen" on Discord. It's how you know when your bot is added to a guild, when a message is sent, or when someone changes their nickname. See the [section below](#list-of-events) for a full list of the actions you can listen for.

The main way in which you interact with events in Discord4J is through the `EventDispatcher`. You can use its `on()` method to filter the type of event you want and obtain a `Flux` for it, representing a stream of events as they occur. Because the method returns a `Flux`, you can manipulate this stream in the same powerful ways you could any other flux. 

As an example, let's see how we could send a message when a specific person adds a reaction to a specific message
```java
client.getEventDispatcher().on(ReactionAddEvent.class)
        .filter(event -> event.getMessageId().asLong() == 467538223690678285L)
        .filter(event -> event.getUserId().asLong() == 84766711735136256L)
        .flatMap(ReactionAddEvent::getChannel)
        .flatMap(channel -> channel.createMessage("You reacted!"))
        .subscribe();
```
First, we obtain the `Flux` of `ReactionAddEvent`s. Then, using only flux methods, we can filter out messages and users we don't care about and transform to sending a message in the channel.

## ReadyEvent changes

v3 of Discord4J sends events as discord sends them. Meaning `ReadyEvent` is Discord's ReadyEvent, which is sent before any `GuildCreateEvent`s, and only has the bot's user. This is different from v2 where we defined our own `ReadyEvent` to mean that the bot was ready and all guilds have been received.

## X isn't working?

In reactor you need to call .`subscribe()` to do the action you defined. This method tells reactor to execute the action and return the result to you asynchronously. In v2 you could say channel.sendMessage("hello world"); but in v3 you only told Reactor HOW to do it, not TO do it. This is how it looks in v3: channel.createMessage("hello world").subscribe();. Another benefit of this is that all calls automatically handle Discord's rate limit for you. 
 