## Subscribe when all guilds have been received
```java
# client is a DiscordClient (single shard)
client.getEventDispatcher().on(ReadyEvent.class)
      .map(event -> event.getGuilds().size())
      .flatMap(size -> client.getEventDispatcher() 
             .on(GuildCreateEvent.class)
             .take(size)
             .last())
      .subscribe(event -> {
      // All guilds have been received, client is fully connected
      });
```