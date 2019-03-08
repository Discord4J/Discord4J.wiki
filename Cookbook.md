# Reactive Gems
Collection of reactive gems for common use cases

| Recipes |
| ------- |
| [1. Subscribe when all guilds have been received](#1) |
| [2. Subscribe when all guilds in a given number of shards have been received](#2) |

<a name="1"/>

## 1. Subscribe when all guilds have been received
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

<a name="2"/>

## 2. Subscribe when all guilds in a given number of shards have been received
```java
int shardCount = 3;

Flux<DiscordClient> discordClients = new ShardingClientBuilder(System.getenv("token"))
		.setShardCount(shardCount)
		.build()
		.map(DiscordClientBuilder::build)
		.cache();

discordClients.flatMap(client -> client.getEventDispatcher().on(ReadyEvent.class))
		.map(event -> event.getGuilds().size())
		.flatMap(size -> discordClients
				.flatMap(client -> client.getEventDispatcher().on(GuildCreateEvent.class))
				.take(size)
				.last()
				.onErrorResume(t -> Mono.empty()))
		.take(shardCount)
		.last()
		.subscribe(allShardsFullyReady -> {
			System.out.println("All shards fully ready");
		});

discordClients.flatMap(DiscordClient::login).blockLast();
```