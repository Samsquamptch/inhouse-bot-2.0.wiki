## Setup

This guide is primarily focused on creating a new instance of the bot for a single server, however step 4 and onward are 
also required for any additional Discord Servers added to the bot.

### Preparation

Before beginning setup, please enable Developer Mode (this can be found in Discord Settings > Advanced) and follow the steps 
outlined in the "Creating a Bot Account" section [of this guide](https://discordpy.readthedocs.io/en/stable/discord.html). 
The instructions below assume you will be using a cloud-based virtualization running some version of Linux for setup (such 
as Ubuntu or Oracle Linux), although it's entirely possible for you to run this bot on your personal computer if you wanted 
to. Oracle Cloud offer a free tier which is capable of running this bot without issue and a guide on how to use Oracle Cloud 
[can be found here](https://docs.oracle.com/en/learn/oci-basics-tutorial/#introduction). 

### Step One

Change to the directory you wish to save the Inhouse Bot repository and clone it with the following command:
```
git clone https://github.com/Samsquamptch/inhouse-bot-2.0.git
```
Install dependencies for the project
```
pip install -r requirements.txt
```
Move to the /credentials directory. Create an .env file simply called ".env". This will store your bot token and steam login 
credentials later on.

### Step Two

Move to the /src/data directory and run the ```data_manager.py``` file. This will detect you have no database and create 
a new one. Choose the "Update Bot Token" option when prompted and paste the Bot Token you created previously here. Once you 
have pressed enter and updated the Token, close this application by choosing the "exit" option.

### Step Three

Create an invitation link via the Developer Portal as outlined in [this guide](https://discordpy.readthedocs.io/en/stable/discord.html#inviting-your-bot). 
You can just give admin permissions to the bot, however for improved security you only need to provide the following bot permissions:
- View Channels
- Send Messages
- Manage Messages
- Embed Links
- Use Slash commands

Use the invite link to add the bot to the server you wish to run the inhouse from. Create the following three channels on 
the server in question:
- Admin Channel
- Queue Channel
- Chat Channel

These can be named whatever you wish (for example: ```admin-settings```, ```inhouse-queue```, and ```inhouse-chat```). You will  also want to create some voice channels to go with these, such as ``Dire``, ```Radiant```,  and ```Waiting Room```. You are now ready to run the bot and get started!

### Step Four

Copy the channel IDs of the four previously made channels and paste them somewhere for later use (such as a notepad file). 
Run the discord bot by moving to the /src/discord directory and running ```discord_client.py```. The bot should now be online 
on the server and is ready to be interacted with.

### Step Five

Run the ```/setup``` command in any channel of you choosing and follow the instructions. Input the required information 
and then press the confirm button to complete setup. The bot will now create the admin panel and inhouse queue, however 
it will be using default settings which may not be to your liking.

### Step Six

Open the Admin Channel and choose the ```Server Settings``` option from the select menu. Make any changes you wish and 
then close the window. You now have the base version of the inhouse bot set up and are ready to enable automated lobbies 
if you want.

### Step Seven (Automated Lobbies)

To enable automated lobbies, there are three requirements:
- The first is a Steam account with access to a league ticket. This will be used as the client for the Dota section of the bot. Please ensure MFA is disabled for this account, as otherwise any time a lobby is created you will need to provide an MFA key. Instructions on league tickets [can be found here](https://help.steampowered.com/en/faqs/view/072E-47E8-B513-6E4E)
- The second is that the ID of the league is added to the bot database via the "Dota Options" select menu. If this is not set, the bot will not attempt to create a lobby when a queue reaches 10 players and all lobbies will need to be created manually.
- 