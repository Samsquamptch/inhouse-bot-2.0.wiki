# Admin Menu

This menu can be found below the main admin panel.

## Edit Discord Settings

Allows inhouse admins to edit the following properties:
- Minimum MMR. Players below this number will not be able to join the queue. Set to 0 by default.
- Maximum MMR. Players above this number will not be able to join the queue. Set to 6000 by default.
- Inhouse Ping Role. Allows admins to assign a ping role to notify when the queue is almost full. Not set by default.
- Afk time. How long until an "inactive" player is asked to respond before kicking them. Set to 10 minutes by default.
- Champion Role. Users with this role who join the inhouse queue cause a special message and embed colour to show. Not set by default.

## Edit Dota Settings

Allows inhouse admins to edit the following properties:
- Lobby name. The name of the lobby as it appears in the Dota 2 lobby search. Set to 'slug lobby' by default.
- Lobby region. Takes a numerical value which corresponds to a particular region. See below for specific details. Set to 3 by default.
- League ID. The ID of the league ticket used by the Dota client. If not set, automated lobbies will not run. Set to 0 by default.
- Viewer delay. How much time delay in minutes between the active lobby and those watching via DotaTV. Set to 2 by default.
- Lobby password. The password used to join a lobby if not invited. Set to 'slug' by default.

### Lobby Regions

The full list of IDs to regions [can be found here](https://dota2.readthedocs.io/en/stable/dota2.enums.html#dota2.common_enums.EServerRegion), however the most useful ones to know are:
- 1 - US West
- 2 - US East
- 3 - Luxembourg (EU West)
- 7 - Australia
- 8 - Stockholm (Russia)
- 9 - Austria (EU East)
- 10 - Brazil
- 16 - India

## Change Tryhard Mode

Choosing this option will either enable or disable "Tryhard Mode", depending on what the current setting is. Tryhard Mode determines whether users are able to see other players wins and losses on their detail embeds, along with the ability to view the inhouse ladder (a simplistic ranking system). This is disabled by default, as it is likely to encourage "sweaty" behaviour. If you wish for a less casual and more competitive environment, then enable it.

## Dotabuff Search

Allows an admin to search for players via their Dotabuff URL. Useful if a player with multiple Discord or Dota accounts is on the server and isn't sure what is associated with what. Also allows admins to search up and edit user details for those who have left the server.

# User Search

This search uses the same type of select menu as the one for user search. Selecting a server member who is not registered with the bot will not do anything. Selecting a user who is registered will provide an embed of their details, along with options below it. From here, an inhouse admin can update the user's MMR or Dotabuff link, edit verification status, edit banned status, or even delete the account itself.