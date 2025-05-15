# Setting up Automated Lobbies

By using automated lobbies, it is possible to run the bot indefinitely without having to involve oneself with creating lobbies manually for users, nor with having to clear the queue once a match is finished.

## The Requirements

To enable automated lobbies, there are three requirements:
- A steam account with a league ticket
- Dota Settings in the bot have been updated
- A steam account has been added to the Data Manager

## Step One

The first step is to create a Steam account with access to a league ticket. This will be used as the client for the Dota section of the bot. You will want to disable MFA on the account, as otherwise any time a lobby is created a new token must be provided.
Instructions on league tickets [can be found here](https://help.steampowered.com/en/faqs/view/072E-47E8-B513-6E4E)


- The second is that the ID of the league is added to the bot database via the "Dota Options" select menu. If this is not set, the bot will not attempt to create a lobby when a queue reaches 10 players and all lobbies will need to be created manually.
- 