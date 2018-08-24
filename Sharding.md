## What is sharding

Sharding is multiple connections to discord. It's used when you have a lot of guilds. Discord requires you to have a max of 2,500 guilds per shard, but the recommended is 1 shard per thousand guilds. Discord4J's system is that each DiscordClient you have is one shard, the default when creating a client is a total shard count of `1` and the current shard index is `0` (shards are zero based index), if you wanted to make another shard you'd have to make another DiscordClient. For instance:
```java
DiscordClient client = DiscordClientBuilder(token).setShardIndex(1).setShardCount(2).build();
```
Usually you'd like to do different shards as different processes but you can always do the following code if you'd like to do all shards on one process:
```java
  DiscordClientBuilder builder = new DiscordClientBuilder(token).setShardCount(count);
  Mono.when(IntStream.range(0, builder.getShardCount())
    .mapToObj(i -> builder.setShardIndex(i).build())
    .map(DiscordClient::login)
    .collect(Collectors.toList())
  ).block();
```
