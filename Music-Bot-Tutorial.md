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
* JDK 8 or above should already be downloaded or installed on your system.
* This tutorial assumes you are familiar with Java 8 or above concepts with a special emphasis in lambdas. If you are unfamiliar with lambdas, please visit our [Lambda Tutorial](https://github.com/Discord4J/Discord4J/wiki/Lambda-Tutorial).
* This tutorial uses [IntelliJ](https://www.jetbrains.com/idea/) to setup the programming environment and it is assumed to already be installed on your system. Eclipse, Netbeans, and other IDEs have similar, but slightly different, setup processes. Please consult the documentation for your specific IDE as it is necessary.

### Setting Up IntelliJ
Before coding, we need to create and setup a project with Discord4J installed. This section will cover what [Maven](https://maven.apache.org/) is, how to create a Maven project using IntelliJ, and how to use Maven to install Discord4J.

### Creating a Bot
Now that IntelliJ is configured for Maven with Discord4J installed we can finally start coding! This section will cover how to make your bot appear online once you start the program.

### Adding Commands
Now that the bot appears online we should allow it to respond to certain input from users. This section will cover one of the many ways to implement commands, or specifically structured user input, to allow responses from our bot.

### Adding Music
Now that we know how to implement commands, let's add a few more with the added ability to playback music. This section will cover how to make our bot join a voice channel and how to playback audio from a YouTube link.