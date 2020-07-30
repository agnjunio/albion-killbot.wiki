### !help

Show bot's list of commands.

### !channel <#channel>

Define the bot channel.

Examples: 
```
!channel #killboard
```

### !track [player/guild/alliance] <name>

Tracks a given player, guild or alliance. When events happen to these, the bot will announce the kill. 

If you track a guild. It will also show the Monthly Rankings for that guild.

> Tracking of alliances is disabled in official bot, because we cannot handle the spam in our free tier servers.

Examples: 
```
!track player Anjek
!track player MyPlayer
!track guild Black River
!track guild Blue Army
```

### !untrack [player/guild/alliance] <name>

Stops tracking a given player/guild/alliance. Follows the same syntax of `!track` command.

Examples: 
```
!untrack player Anjek
!untrack player MyPlayer
!untrack guild Black River
!untrack guild Blue Army
```

### !list

List the players/guilds/alliances that the bot is currently tracking.

### !mode [text/image]

> Default: text

Changes the output of kills in the killboard.
To change to image, type: `!mode image`

### !dailyranking [on/off/daily]

> Default: off.

Changes the frequency of Daily PvP Fame Ranking.
The options are:
* on: Show daily ranking every X minutes (currently 30 minutes)
* daily: Show daily ranking only once per day
* off: Disable daily ranking

Examples
```
!dailyranking on
!dailyranking off
!dailyranking daily
```