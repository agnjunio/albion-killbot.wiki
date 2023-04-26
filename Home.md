Welcome to the albion-killbot wiki!

Please join our Discord server for further questions: https://discord.gg/56AExWh

# How to use the bot

## Free version

You can go to https://albion-killbot.com/ and have up to 5 free player slots to track and receive notifications.

## Premium version

You can go to https://albion-killbot.com/premium to buy a premium subscription to expand a guild slot and 10 player slots.

## Deploy your own version

This project is open-source and can be hosted by anyone who has some knowledge of programming. You can either self-host the bot using the source code directly (which you have to set-up manually), or you can deploy our [docker version](https://github.com/agnjunio/albion-killbot/wiki/Self-hosting-using-Docker).

### Troubleshooting

## **Bot says it's tracking but nothing shows up**
Could be a lot of reasons:
- Channel isn't configured (Go to dashboard -> Settings -> Kills/Deaths -> Channel to configure)
- Bot does not have permission to send text or attachments
- Albion server has a delay to send kill notification, so it takes a while (Something about 5 to 15 minutes)
- Kills that are worth 0 Fame are ignored
- Something is really broke. In this case call me on Discord and we'll see how to fix it