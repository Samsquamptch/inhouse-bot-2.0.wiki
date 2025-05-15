# Setting up Automated Lobbies

By using automated lobbies, it is possible to run the bot indefinitely without having to involve oneself with creating lobbies manually for users, nor with having to clear the queue once a match is finished.

## The Requirements

To enable automated lobbies, there are three requirements:
- A steam account with a league ticket
- Dota Settings in the bot have been updated
- A steam account has been added to the Data Manager

## Step One

The first step is to create a Steam account with access to a league ticket. This will be used as the client for the Dota section of the bot. You will want to disable MFA on the account, as otherwise any time a lobby is created a new token must be provided. You will then need to add the bot as a league administrator. Instructions on league tickets [can be found here](https://help.steampowered.com/en/faqs/view/072E-47E8-B513-6E4E)

## Step Two

Add the ID of the league to the bot database via the "Dota Options" select menu. If this is not set, the bot will not attempt to create a lobby when a queue reaches 10 players. Update any other settings you wish to, such as the lobby name and password. The password will be set to "slug" by default if this is not changed.

## Step Three

Return to the Data Manager and choose the option "View Steam Credentials". Add a title, the Server ID of the associated Server, along with the Steam Account's username and password. You can now close the Data Manager. Run the ```discord_client.py``` file in src/dota (You will need to use tmux to run this concurrently with the discord bot). You now have automated lobbies for your inhouse bot.