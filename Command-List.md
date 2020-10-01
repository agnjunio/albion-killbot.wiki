### !help

Show bot's list of commands.

### !channel <#channel>

Define the bot channel.

Examples: 
```
!channel #killboard
```

If you want to send your notifications to different channels, simply set their categories manually.

Categories are:

* **general**: Any message not related to other categories. Default category.
* **events**: Kills and Deaths of tracked entities.
* **battles**: Battles between guilds and alliances.
* **rankings**: Monthly guild rankings and Daily PvP rankings.

```
!channel #killboard events
!channel #rankings rankings
!channel #battles battles
!channel #announcements general
```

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

### !list

List the players/guilds/alliances that the bot is currently tracking.

### !mode [text/image]

> Default: text

Changes the output of kills in the killboard.
To change to image, type: `!mode image`

### !dailyranking [on/off/daily/show]

> Default: off.

Changes the frequency of Daily PvP Fame Ranking.
The options are:
* on: Show daily ranking every X minutes (currently 30 minutes)
* daily: Show daily ranking only once per day
* off: Disable daily ranking
* show: Shows the current ranking once for test purposes.

Examples
```
!dailyranking on
!dailyranking off
!dailyranking daily
```