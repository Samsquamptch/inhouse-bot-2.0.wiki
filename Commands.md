Currently, there are only three commands available for the bot. Their use is restricted and each requires the slash (/) prefix to work (i.e. "/setup" for setup).

### Setup

For use by the Bot Owner (the user account which has the bot on its developer portal). Use this once the bot has been added to your server to set the appropriate channel ids and admin role id. More details on this command can be found in the [quick setup guide](https://github.com/Samsquamptch/inhouse-bot-2.0/wiki/Quick-Setup-Guide). Can be used in any text channel on the server.

Command: /setup

### Refresh

Clears all embeds, recreates them, and posts them again. Using this will clear the inhouse queue, so only use it if one of the embeds becomes unresponsive. This only refreshes the embeds on the server it's used on, which avoids resetting all queues for other servers like restarting the bot would. Can only be used on the assigned chat channel.

Command: /refresh

### Stop_Lobby

Closes any open lobbies for the server inside Dota 2. Once this command has been entered, it may take up to half a minute for the lobby to be closed. Can only be used in the assigned chat channel and is only useful if [Automated Lobbies have been configured](https://github.com/Samsquamptch/inhouse-bot-2.0/wiki/Automated-Lobbies).

Command: /stop_lobby