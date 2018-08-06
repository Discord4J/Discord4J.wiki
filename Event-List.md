## Quick List

* [ReadyEvent](#readyevent)
* [GuildCreateEvent](#guildcreateevent)
* [PresenceUpdateEvent](#presenceupdateevent)
* [UserUpdateEvent](#userupdateevent)
* [VoiceServerUpdateEvent](#voiceserverupdateevent)
* [VoiceStateUpdateEvent](#voicestateupdateevent)
* [WebhooksUpdateEvent](#webhooksupdateevent)
* [RoleCreateEvent](#rolecreateevent)
* [RoleDeleteEvent](#roledeleteevent)
* [MessageBulkDeleteEvent](#messagebulkdeleteevent)
* [MessageCreateEvent](#messagecreateevent)
* [MessageDeleteEvent](#messagedeleteevent)
* [MessageUpdateEvent](#messageupdateevent)
* [ReactionAddEvent](#reactionaddevent)
* [ReactionRemoveEvent](#reactionremoveevent)
* [ReactionRemoveAllEvent](#reactionremoveallevent)
* [ConnectEvent](#connectevent)
* [DisconnectEvent](#disconnectevent)
* [ReconnectFailEvent](#reconnectfailevent)
* [ReconnectStartEvent](#reconnectstartevent)
* [ResumeEvent](#resumeevent)
* [BanEvent](#banevent)
* [EmojisUpdateEvent](#emojisupdateevent)
* [GuildDeleteEvent](#guilddeleteevent)
* [GuildUpdateEvent](#guildupdateevent)
* [IntegrationsUpdateEvent](#integrationsupdateevent)
* [MemberChunkEvent](#memberchunkevent)
* [MemberJoinEvent](#memberjoinevent)
* [MemberLeaveEvent](#memberleaveevent)
* [MemberUpdateEvent](#memberupdateevent)
* [UnbanEvent](#unbanevent)
* [CategoryDeleteEvent](#categorydeleteevent)
* [CategoryCreateEvent](#categorycreateevent)
* [CategoryUpdateEvent](#categoryupdateevent)
* [PinsUpdateEvent](#pinsupdateevent)
* [PrivateChannelCreateEvent](#privatechannelcreateevent)
* [PrivateChannelDeleteEvent](#privatechanneldeleteevent)
* [TextChannelCreateEvent](#textchannelcreateevent)
* [TextChannelDeleteEvent](#textchanneldeleteevent)
* [TextChannelUpdateEvent](#textchannelupdateevent)
* [TypingStartEvent](#typingstartevent)
* [VoiceChannelCreateEvent](#voicechannelcreateevent)
* [VoiceChannelDeleteEvent](#voicechanneldeleteevent)
* [VoiceChannelUpdateEvent](#voicechannelupdateevent)
## ReadyEvent
ReadyEvent is fired when Discord sends it, it's the very first thing that's sent. It contains the bot's user.

## GuildCreateEvent
GuildCreateEvent is fired when Discord sends it, it contains a list of online members and information about the guild (like channels, name, etc). This is sent after [ReadyEvent](#readyevent) on startup and every single time you join a guild.

## PresenceUpdateEvent
PresenceUpdateEvent is fired when someone updates their game, or goes from online to idle, etc... This isn't fired for your bot (i.e if you change the bot's game, it won't send one of these).

## UserUpdateEvent
UserUpdateEvent is fired whenever a user is updated, like if their name changes or similar.

## VoiceServerUpdateEvent
VoiceServerUpdateEvent is fired when you're first connecting to a voice channel.

## VoiceStateUpdateEvent
VoiceStateUpdateEvent is fired whenever the state of your voice connection changes, like if you change voice channels, or similar.

## WebhooksUpdateEvent
WebhooksUpdateEvent is fired whenever a webhook is updated. It's good to keep in mind that this doesn't tell you what, just that something what changed.

## RoleCreateEvent
RoleCreateEvent is fired whenever a role is created. It contains info on the role.

## RoleDeleteEvent
RoleDeleteEvent is fired whenever a role is deleted.

## MessageBulkDeleteEvent
MessageBulkDeleteEvent is fired whenever you use the bulk delete method on message.

## MessageCreateEvent
MessageCreateEvent is fired when a message is sent, including by the bot.

## MessageDeleteEvent
MessageDeleteEvent is fired whenever a message is deleted. This will only *always* contain the ID as discord doesn't send that info, and it might contain the message if it's stored.

## MessageUpdateEvent
MessageUpdateEvent is fired whenever a message is updated. ***Important:*** this is also sent when a message has an embed in it, this is a problem on discord's side. You can always catch this by adding: `if(!message.getEditedTimestamp().isPresent() return;`

## ReactionAddEvent
ReactionAddEvent is fired whenever a reaction is added to a message.

## ReactionRemoveEvent
ReactionRemoveEvent is fired whenever a reaction is removed.

## ReactionRemoveAllEvent
ReactionRemoveAllEvent is fired when every reaction is removed at once.

## ConnectEvent
ConnectEvent is fired when a gateway connection is made.

## DisconnectEvent
DisconnectEvent is fired when a gateway connection is closed.

## ReconnectFailEvent
ReconnectFailEvent is fired when the bot fails to reconnect to Discord.

## ReconnectStartEvent
ReconnectStartEvent is fired when the bot starts to reconnect to Discord.

## ResumeEvent
ResumeEvent is fired when is fired when the bot sends a [resume payload](https://discordapp.com/developers/docs/topics/gateway#resumed) to discord.

## BanEvent
BanEvent is fired whenever a user is banned from a guild.

## EmojisUpdateEvent
EmojisUpdateEvent is fired when a guild's emojis are added to, deleted from, etc...

## GuildDeleteEvent
GuildDeleteEvent is fired when a guild is "deleted", it is sent when you are kicked or similar from the guild.

## GuildUpdateEvent
GuildUpdateEvent is fired when a guild is updated, i.e if it's name has changed or similar.

## IntegrationsUpdateEvent
IntegrationsUpdateEvent is fired when a guild's integrations is updated.

## MemberChunkEvent
MemberChunkEvent is fired when Discord4J requests more members, relates to [GuildCreateEvent](#guildcreateevent)

## MemberJoinEvent
MemberJoinEvent is fired when a member joins the guild.

## MemberLeaveEvent
MemberLeaveEvent is fired when a member leaves or is kicked from a guild.

## MemberUpdateEvent
MemberUpdateEvent is fired when a member is updated, like their roles.

## UnbanEvent
UnbanEvent is fired when a user is updated from a guild.

## CategoryDeleteEvent
CategoryDeleteEvent is fired when a new category is made.
 
## CategoryCreateEvent
CategoryCreateEvent is fired when a category is deleted.

## CategoryUpdateEvent
CategoryUpdateEvent is fired when a category is updated, like it's name.

## PinsUpdateEvent
PinsUpdateEvent is fired when a message is pinned or unpinned.

## PrivateChannelCreateEvent
PrivateChannelCreateEvent is fired when a private channel is opened with a user.

## PrivateChannelDeleteEvent
PrivateChannelDeleteEvent is fired when a private channel is closed with a user.

## TextChannelCreateEvent
TextChannelCreateEvent is fired when a text channel in a guild is created.

## TextChannelDeleteEvent
TextChannelDeleteEvent is fired when when a text channel in a guild is deleted.

## TextChannelUpdateEvent
TextChannelUpdateEvent is fired when a text channel in a guild is updated, like it's name.

## TypingStartEvent
TypingStartEvent is fired when someone starts typing.

## VoiceChannelCreateEvent
VoiceChannelCreateEvent is fired when a voice channel in a guild is created.

## VoiceChannelDeleteEvent
VoiceChannelDeleteEvent is fired when a voicechannel in a guild is deleted.

## VoiceChannelUpdateEvent
VoiceChannelUpdateEvent is fired when a voice channel in a guild is updated, like it's name.
