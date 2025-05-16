# Main Panel

The admin panel has two main functions. The first is to approve or reject users who have registered or want their MMR updated. The second is view settings for the inhouse queue and lobbies, along with a list of banned users.

## Approving or Rejecting Users

When a user registers or requests for their MMR to be updated, any user with the inhouse admin role (determined during setup) will be notified. They will then be able to review the request via the admin panel. If the panel is empty (showing a picture of the slug mascot), then this can be updated using the "refresh button". The panel will then show details who the user who has made the request. In the case of an MMR update, it will show the requested value instead of their current MMR.

When a user is shown on the admin panel, the "approve" and "reject" buttons are enabled. Approving a user will either verify them (allowing them to join the inhouse queue) or update their MMR to the requested value. Rejecting them will either set them to unverified or not update their requested MMR change. If a user's request is rejected incorrectly, it is possible to manually amend this via the select menu below the admin panel.

## Server Settings

Pressing the "View Server Settings" button will change the admin panel to show general details about the server. These settings are in three categories:
- User stats, showing the number of registered, approved, and banned users.
- Discord settings, showing the afk timer and approved MMR range for those joining the queue
- Lobby settings, showing the name and region ID of the lobby, along with the associated league ID.
- Extra settings, showing whether "Tryhard Mode" is enabled and Global Queue settings (Global Queue is not implemented and should be ignored).

In addition to this, it is possible to view users banned from the inhouse via the "View Ban List" button. Pressing the "Manage Users" button will return to the Approval and Rejection embed.