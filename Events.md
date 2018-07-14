# Events

This page covers the concept of events in the context of Discord and how to make use of them in your bot with Discord4J.

Events are the way in which you can detect "things that happen" on Discord. It's how you know when your bot is added to a guild, when a message is sent, or when someone changes their nickname. See the [section below](#list-of-events) for a full list of the actions you can listen for.

## Event Dispatcher
The main way in which you interact with events in Discord4J is through the `EventDispatcher`. You can use its `on()` method to filter the type of event you want and obtain a `Flux` for it, representing a stream of events as they occur. Because the method returns a `Flux`, you can manipulate this stream in the same powerful ways you could any other flux. 

## List of Events
All events in Discord4J are located in the `discord4j.core.event.domain` package. You can view the [javadocs](JAVADOCS LINK) for a list of events in this package. 