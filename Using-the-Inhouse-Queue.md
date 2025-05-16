# The Inhouse Queue

Once registered and verified, it is possible to join the inhouse queue and play games. The queue requires 10 participants for it to "pop" and a match to be created.

## Joining and Leaving the Queue

Press the "join queue" button to join the queue and the "leave queue" button to leave it. Being able to join the queue requires you to meet the following conditions:
- You are registered and verified
- You have not been banned from the inhouse
- You are within the approved MMR range set by inhouse admins

 You may not leave a full queue if you are one of the the participants in the match. Additional people in the queue (i.e. anyone who joins the queue after the first 10 players) may leave whenever they wish. When the queue "pops", teams and roles will be automatically assigned and participants will be pinged.

If a champion role has been set by inhouse admins and a player with the role joins the queue, a special message will show on the queue embed. Players in the queue will have their MMR and dotabuff link displayed, along with an estimation on whether their role preferences are core, support, or "balanced". The average MMR of all current queued members is also shown.

## Afk Checker

After joining the queue and not showing activity on the inhouse chat (posting a message) for a period of time, The bot will determine you as being absent. You will then be asked to interact with a button to confirm you are not "afk". If the button is pressed, nothing happens. If you fail to press the button within five minutes, you will be kicked from the queue. The amount of time it takes for a user to be determined as absent is set by inhouse admins.

## Inhouse Ping

If a notification role is set by inhouse admins, then the role will be pinged when six players join the queue. This ping will repeat every 10 minutes until either the queue fills or less than six people are in it. This 10 minute check also prevents a player from repeatedly leaving and rejoining the queue to spam the ping notification.

## Votekick and Clearing Queue

If a player in a full queue is unable to play and must leave, then it is possible to votekick them with the select menu below the inhouse queue embed. This menu is only available when a queue is filled. Once three users have chosen a user to votekick, they will be removed from the queue. If any additional people have joined the queue, the first of these will be taken and the teams recreated.

An inhouse admin may also kick any player in a full queue without having to accrue three votes. Additionally, there is a "clear queue" option which is restricted to inhouse admins. This allows them to manually clear a queue in case automated lobbies are not configured. If there are more than 10 people in the queue, this simply removes the first 10 people. If there are 10 or less people, then the entire queue is cleared. Automated lobbies follow this process when a lobby match is completed.

## Automated Lobbies

If lobbies are automated, then a player will be invited to the lobby once they load up Dota 2. To start the lobby, each of the 10 participants needs to be in a player slot and the command "start" needs to be entered into the lobby chat. If not all slots are filled, the match will not start. If a player who is not participating is in one of the slots, the start command will kick them from the lobby. Once the match has started, it will proceed as a regular lobby match.