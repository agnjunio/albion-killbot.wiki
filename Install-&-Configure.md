## Invite it to your server

[![Invite](https://dabuttonfactory.com/button.png?t=INVITE+ALBION+KILLBOT&f=Roboto-Bold&ts=14&tc=fff&w=250&h=50&c=4&bgt=unicolored&bgc=7289da)](https://discordapp.com/oauth2/authorize?client_id=677603531028693042&scope=bot)

Make sure the bot have the following permissions:

- Read Texts
- Send Messages
- Attach Files
- Embed Links

I usually do that creating a role for Bots with these permissions.

## Set up your channel(s)

> IMPORTANT: In order to be able to send commands, you need at least the Admin permission on your discord server. Otherwise, the bot will ignore your commands.

The bot needs to know which channel or channels to send it's notifications.
You need at least the general category set up:
```
!channel #killboard general
```
For more details on how to set one channel for each category, check the [Commands](https://github.com/agnjunio/albion-killbot/wiki/Command-List#channel-channel) reference.

## Track your entities

Finally, you need to set which players or guilds you'll be tracking.
In my example, I will track the player _Anjek_ and the guild _Black River_.

```
!track player Anjek
!track guild Black River
```

This way, any kills related to the guild Black River OR to the player called _Anjek_ will be notified. Naturally, if _Anjek_ has joined the guild _Black River_, you don't need to track him manually.

> The bot can show a the monthly ranking for guilds, only if you are tracking said guild. 

## Tweak configurations

The bot has a lot of commands to have fun, and new options come on every update. Check the [Command List](https://github.com/agnjunio/albion-killbot/wiki/Command-List) to get the updated list of commands.

## Troubleshooting

**Bot says it's tracking but nothing shows up**
Could be a lot of reasons:
- Channel isn't configured (Test with `!test` command)
- Bot does not have permission to send text or attachments
- Albion server has a delay to send kill notification, so it takes a while (Something about 5 to 15 minutes)
- Kills that are worth 0 Fame are ignored
- Something is really broke. In this case call me on Discord and we'll see how to fix it

