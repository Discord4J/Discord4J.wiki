### Coming from v2? Take a look at [Migration-Guide](https://github.com/Discord4J/Discord4J/wiki/Migration-Guide)

This is your Getting Started guide for Discord4J version 3! If you're not sure what that is, make sure to check out the "About Discord4J"!

If you want a step by step guide on making a bot, that guides you to making a simple functional bot, check out the [Making A Bot.](https://github.com/Discord4J/Discord4J/wiki/Basic-Bot-Tutorial)

## Your first steps

Making a bot with Discord4J is very easy. To get started you need a `DiscordClient`:

```java
public class Main {
  public static void main(String[] args) {
   DiscordClient client = new DiscordClientBuilder(args[0]).build(); // args[0] being the token.
   // This makes the client to actually login
  }
}
```

Next let's listen for messages and print them out!
```java
public class Main {
  public static void main(String[] args) {
   DiscordClient client = new DiscordClientBuilder(args[0]).build();
   client.getEventDispatcher().on(MessageCreateEvent.class) // This listens for all events that are of MessageCreateEvent
              .subscribe(event -> event.getMessage().getContent().ifPresent(c -> System.out.println(c))); // "subscribe" is the method you need to call to actually make sure that it's doing something.
  }
}
```

And finally, we login!
```java
public class Main {
  public static void main(String[] args) {
   DiscordClient client = new DiscordClientBuilder(args[0]).build();
   client.getEventDispatcher().on(MessageCreateEvent.class) // This listens for all events that are of MessageCreateEvent
              .subscribe(event -> event.getMessage().getContent().ifPresent(c -> System.out.println(c))); // "subscribe" is the method you need to call to actually make sure that it's doing something.

   client.login().block(); // You could call subscribe here, but if you did, the JVM would have no non-daemon threads running and would shut down. Use block unless you know what you're doing!
  }
}
```

### (This is currently just a list of what we may want to put here of common questions/problems we answer in the D4J server)

1. Never use the `new` keyword with Discord4J classes unless it has the word `Builder` or `Spec` in it. 
2. Avoid calling `.block` whenever possible.
