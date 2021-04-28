You need a Token in order for the bot to log in. 
1. Go to [Discord Developer Portal](https://discord.com/developers/applications) 
2. Add new application to Discord account.
[(image)](https://raw.githubusercontent.com/borisliao/mbox/master/images/install1.png)
3. Enter Bot's name. *Recommended name: Music Box*
4. Click on Bot tab.
5. Scroll down to Privileged Gateway Intents and turn on both PRESENCE INTENT and SERVER MEMBERS INTENT.
[(image)](https://raw.githubusercontent.com/borisliao/mbox/master/images/install4.png)
6. Scroll back up to Build-A-Bot and copy token.
[(image)](https://raw.githubusercontent.com/borisliao/mbox/master/images/install2.png)
7. Navigate to sample_config.ini and change variable TOKEN to the copied value.
8. Rename sample_config.ini to config.ini

Note: Writing your token to the config.ini file is the easiest way to get set up but is not recommended! You can set your token to environment variable 'DiscordToken_mbox' to be safer.

Want to understand what's happening under the hood? Check out the [discord python library tutorial](https://discordpy.readthedocs.io/en/stable/discord.html#creating-a-bot-account) on the same topic!