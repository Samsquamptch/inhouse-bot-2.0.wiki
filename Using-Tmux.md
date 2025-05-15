# Tmux

Tmux is a terminal multiplexer which allows users to run multiple terminals from one location. The advantage of this is that it is possible to run multiple Python scripts at the same time. In the case of the bot, we want to run both discord_client.py and client_manager.py so that both sections can be run independently.

## Creating, Using, and Detaching a session

Once tmux is installed, enter ```tmux new -s sessionname``` to create a new session. The name can be whatever you want, however it's best to keep it relevant to its use (such as dotaclient for the Dota bot). Path to the relevant file location and run it. To detach from the session and leave it running in the background, press Ctrl + B, then D. To reattach to a session, enter ```tmux attach -t sessionname```. If you forget the name of a session, ```tmux ls``` will list all current sessions.

## Extra Information

https://github.com/tmux/tmux/wiki