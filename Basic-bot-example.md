### Basic bot

---

This section covers the concepts surrounding the "core" of your bot, namely the `IDiscordClient` interface which represents your way to interact with your bot.

Most `Event` objects such as the `MessageReceivedEvent` for example will expose a way to access the `IDiscordClient` instance it's dispatched using, it's advised to access it this way rather than using a singleton. The client can be accessed by calling `Event#getClient()`

The code below demonstrates a basic bot implementation registering one listener for `MessageReceivedEvent`. This is written assuming that the D4J version mentioned on the main page is included on the classpath via Maven, Gradle or other. Refer to the readme document on the main page of the github for more details about that.

```java
yeet

```