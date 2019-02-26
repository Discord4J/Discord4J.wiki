## Introduction
One of the most common, and almost necessary, features for any Discord bot is the ability to playback music. This tutorial will provide an in-depth guide on how to create a music bot from scratch using Discord4J (and [LavaPlayer](https://github.com/sedmelluq/lavaplayer)).

Discord4J facilitates an environment where a Discord bot can be programmed in two different ways, reactively and/or imperatively. Reactive programming, while more efficient, is a paradigm shift from the traditional imperative Java programming model. This tutorial will provide both reactive and imperative approaches to designing a music bot for users who desire to implement either paradigm.

It is expected to complete this tutorial in under 15 minutes.

| Table of Contents                           |
| ------------------------------------------- |
| [Introduction](#introduction)               |
| [Requirements](#requirements)               |
| [Setting Up IntelliJ](#setting-up-intellij) |
| [Creating a Bot](#creating-a-bot)           |
| [Adding Commands](#adding-commands)         |
| [Adding Music](#adding-music)               |

### Requirements:
* You should already have your bot created and its token ready for use. If you do not, go to this [link](https://discordapp.com/developers/applications/), create an application, obtain the bot token, and the Client ID.
* JDK 8 or above should already be downloaded and/or installed on your system.
* This tutorial assumes you are familiar with Java 8 or above concepts with a special emphasis in lambdas. If you are unfamiliar with lambdas, please visit our [Lambda Tutorial](https://github.com/Discord4J/Discord4J/wiki/Lambda-Tutorial).
* This tutorial uses [IntelliJ](https://www.jetbrains.com/idea/) to setup the programming environment and it is assumed to already be installed on your system. Eclipse, Netbeans, and other IDEs have similar, but slightly different, setup processes. Please consult the documentation for your specific IDE as it is necessary.

### Setting Up IntelliJ
Before coding, we need to create and setup a project with Discord4J installed. This section will cover what Maven is, how to create a Maven project using IntelliJ, and how to use Maven to install Discord4J.

***

1. Open IntelliJ and select **Create New Project**.
<img src="https://i.imgur.com/XTdxTej.png">

***

2. Select **Maven**. [Maven](https://maven.apache.org/) is a software project management and comprehension tool. Alongside its main competitor [Gradle](https://gradle.org/), Maven is practically required and essential for all Java development projects both personal and professional. It is what will enable us to install Discord4J and its dependencies along with any other dependencies and dependencies of those dependencies easily and with minimal effort.
<img src="https://i.imgur.com/0tZFxk9.png">

***

⚠️ If *Project SDK* is blank, click **New** and navigate to a directory where a JDK is present and click **OK**.

<img src="https://i.imgur.com/4J46jK8.png">
<img src="https://i.imgur.com/7eoThJM.png">

***

3. Click **Next** and you'll be required to provide a *GroupId*, *ArtifactId*, and *Version*. Refer to this [link](https://maven.apache.org/guides/mini/guide-naming-conventions.html) for a detailed explanation of each of these attributes. After you are done providing your attributes, select **Next**.

   I will be using the reverse domain name of GitHub as my *GroupId* with an addition of my username and the name of the project (DMusic, for Discord Music). The *ArtifactId* will be "dmusic" as I expect an outputted jar to be referred to as "dmusic.jar". Finally, as for the *Version*, since this is an application, not a library, I prefer using a date-based versioning scheme, particularly `YEAR.MONTH.DAY`.
<img src="https://i.imgur.com/mwvUpQS.png">

***

4. This page will ask for a *Project Name*. You may leave it as the default (it automatically takes from the *ArtifactId*), but I personally prefer having proper capitalization when working in IntelliJ. After you have chosen, select **Finish**.
<img src="https://i.imgur.com/KSBpCBD.png">

***

5. Once IntelliJ has created the project, a dialog box will appear in the bottom-right corner. Select **Enable Auto-Import**. This will have IntelliJ automatically install dependencies like Discord4J after we request for them, rather than needing to manually refresh the project.
<img src="https://i.imgur.com/cgMEOoq.png">

***

6. IntelliJ will automatically open the *pom.xml* after it has created the project. Maven uses the *pom.xml* to control the project's structure and it's how we will be telling Maven to install Discord4J. As you can see [here](https://github.com/Discord4J/Discord4J/wiki#maven), Discord4J provides a set of "coordinates" that tells Maven how to find Discord4J. You may have noticed these coordinates contain a *GroupId*, *ArtifactId*, and *Version*; just like the attributes we have provided earlier! The coordinates is how Maven uniquely identifies a project, picks out a specific version, finds it, and eventually installs it for us.

   **Add** the coordinates to the root of the *pom.xml*. If the text is red, that is OK! Give IntelliJ and Maven a few seconds or a minute to download and add Discord4J to our project. The text will eventually turn completely white.
<img src="https://i.imgur.com/MTqxE35.png">

***

7. Under **External Libraries** on the navigation pane, `discord4j-core` should be present. This means Discord4J has been properly imported and we are ready to utilize it in our project!
<img src="https://i.imgur.com/WltBhd1.png">

### Creating a Bot
Now that IntelliJ is configured for Maven with Discord4J installed we can finally start coding! This section will cover how to make your bot appear online once you start the program.

***

7. **Right click** on **src/main/java** in the *Project View* and **select** the **New -> Package** option. This will allow us to create a base package for us to work with and acts as a starting point to help organize our code.
<img src="https://i.imgur.com/MN6yr15.png">

***

8. You should choose a package structure equal to the *GroupId* that you provided back in Step 3.
<img src="https://i.imgur.com/TuyeVDq.png">

***

9. **Right click** on the last folder of your package structure and **select** the **New -> Java Class** option. We will now refer to this specific folder as the *root package*. For example, `dmusic` for my project is considered the *root package*.
<img src="https://i.imgur.com/chCvXjn.png">

***

10. Choose a class name. This class will contain our main method and as a personal preference I like having such classes equal the name of my application.
<img src="https://i.imgur.com/1L39wRQ.png">

***

11. Create a main method and add the code below. Assume `args` refers to the String array that is standard on all main methods, i.e., `String[] args`.
```java
final DiscordClient client = new DiscordClientBuilder(args[0]).build();
client.login().block();
```
What is happening here? Well in order to make our bot appear online it has to *login*. The ability to *login* is only applicable to an instance of `DiscordClient` and the only way to obtain a `DiscordClient` instance is to build it using `DiscordClientBuilder`. We first build `DiscordClientBuilder` using `args[0]` which will take the first argument of our program which we will use to pass our bot token. Since we are not interested in any other options from `DiscordClientBuilder` we can just simply build a `DiscordClient` by calling `build`.

Once we have our `DiscordClient` instance we now call `login`. However, `login` returns a type called a `Mono`, which is an *asynchronous* and *lazy* data type. It doesn't *do* anything until we *request* it to do so and the ability to *request* an action can be accomplished in numerous ways. For now, we will call `block` which essentially means "request this action and wait (*block*ing the current thread) for it to finish". `login` will not "finish" until the bot is completely disconnected, i.e., calling `logout` at some point in the future.

***

12. **Click** on the **green arrow** next to the **main** method and **select** the **Run** option.
<img src="https://i.imgur.com/TvanW7u.png">

***

13. After IntelliJ compiles your program and starts, you'll immediately encounter an `ArrayIndexOutOfBoundsException`. This is because we haven't provided any arguments for our program yet so `args[0]` is invalid! So let's fix that. In the **top right** corner go into the **Edit Configurations...** menu.
<img src="https://i.imgur.com/zxgSGhQ.png">

***

14. **Add** your bot token to *Program arguments* and click **Apply** then **OK**.
<img src="https://i.imgur.com/GQRFTT2.png">

***

15. **Rerun** the program, you should now see a bunch of output to the console. Congratulations, your bot is now online! If you invite your bot using the link below, replacing `CLIENTID` with your application's ID, then you will see your bot green and ready. If you wish to disconnect your bot, **click** on the **Exit** button in the console.

`https://discordapp.com/oauth2/authorize?client_id=CLIENTID&scope=bot`

<img src="https://i.imgur.com/kBu1zoP.png">

***

### Adding Commands
Now that the bot appears online we should allow it to respond to certain input from users. This section will cover one of the many ways to implement commands, or specifically structured user input, to allow responses from our bot.

### Adding Music
Now that we know how to implement commands, let's add a few more with the added ability to playback music. This section will cover how to make our bot join a voice channel and how to playback audio from a YouTube link.