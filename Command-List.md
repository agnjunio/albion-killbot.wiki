### !help
Show bot's list of commands.

***

### !category <category> <on/off>
Enable or disable a given category.
Categories are:
* **general**: Any message not related to other categories. Default category.
* **events**: Kills and Deaths of tracked entities.
* **battles**: Battles between guilds and alliances.
* **rankings**: Monthly guild rankings and Daily PvP rankings.
Examples: 
```
!category battles off
!category rankings off
```

***

### !channel <#channel> [category]
Define the bot channel.
Examples: 
```
!channel #killboard
```
If you want to send your notifications to different channels, simply set their categories manually.
```
!channel #killboard events
!channel #rankings rankings
!channel #battles battles
!channel #announcements general
```

***

### !dailyRanking <on/off/daily/show>
Settings for the daily PvP fame rankings. These rankings are calculated using the kills notified by the bot.
Possible settings:
* **on**: Show the rankings every hour.
* **off**: Disable the feature.
* **daily**: Show every 24 hours, like the guild rankings.
* **show**: Show in current channel, for test purposes.

***

### !language [lang]
> Default: en

Sets the bot language for text messages. The list of implemented languages can be found [here](https://github.com/agnjunio/albion-killbot/tree/main/locales).

***

### !list
List the players/guilds/alliances that the bot is currently tracking.

***

### !mode <text/image>
> Default: image

Changes the output of kills in the killboard. To change to text, type: `!mode text`

***

### !prefix [prefix]
> Default: !

Changes the bot prefix. **Be warned** once the prefix is changed, the bot will stop receiving commands from ! prefix unless you restore it!

***

### !ranking

Show the guild ranking for each guild you track. It is based on data collected on Albion Servers, so it can have inconsistencies.

***

### !subscription <activate/deactivate>
* No parameter: Shows the current state of your subscription if you are on Premium Bot. 
* activate: Tries to connect with your Patreon account and check if you have an active pledge.
* deactivate: Remove your subscription so you can configure it on another server.

***

### !test
Test bot permissions in the channels that were specified with `!channel`. It does not test attachment permission for image kills.

***

### !track [player/guild/alliance] <name>
Tracks a given player, guild or alliance. When events happen to these, the bot will announce the kill. 
If you track a guild. It will also show the Monthly Rankings for that guild.
Examples: 
```
!track player Anjek
!track player MyPlayer
!track guild Black River
!track guild Blue Army
```
> Tracking of alliances is disabled in free bot, because we cannot handle the spam in our free tier servers.
For alliances, you need to provide the alliance id instead of name. That is because the search method does not return alliances. You can discover a alliance id in the url of the killboard page for that given alliance. Untrack still works by name.
```
!track alliance Jvdl24r_RTOzadRumRroDw
```

***

### !untrack [player/guild/alliance] <name>
Stops tracking a given player/guild/alliance. Follows the same syntax of `!track` command.
Examples: 
```
!untrack player Anjek
!untrack player MyPlayer
!untrack guild Black River
!untrack guild Blue Army
!untrack alliance ARCH
```