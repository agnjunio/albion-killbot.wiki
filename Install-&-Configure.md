## Link your Patreon account to your Discord account

This step is done inside patreon. Check [this link](https://support.patreon.com/hc/en-us/articles/212052266-Get-my-Discord-role#h_21f22930-84c5-4950-b6b1-3e83312f66dc) for details on how to do that.

## Invite it to your server

Bot invitation is closed for now. PM Anjek#3632 on Discord for premium subscription details, or check the `#premium-support` pinned messages for the invite link.

Make sure the bot have the following permissions:

- Read Texts
- Send Messages
- Attach Files
- Embed Links

I usually do that creating a role for Bots with these permissions.

## Activate your subscription

Once the bot is in your server, you can use the following command: `!subscription activate`. This will promp the bot to check in the patreon list and verify the link to your Discord user.

If your subscription is running, the bot will answer with a confirmation message. Congratulations! You can now use all of Albion Killbot's commands!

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

