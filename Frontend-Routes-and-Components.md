## Frontend Routes

#### Logged Out: 

`/`
* Splash

`/signup`
* `SignupForm`

`/login`
* `LoginForm`

#### Logged In:

ServersList and UserInfo are always shown regardless of whether you are in a direct message conversation or in a server channel conversation.

`/channels/@me` // Homepage route for when logged in
* `ServersList` - shows list of servers on the lefthand side of window
* `UserInfo` - shows logged in users information at bottom left of window
* `FriendNav` - shows pending and all friends options
* `FriendsList` - shows the list of friends of the logged in user
* `DirectMessage` - shows a list of direct messages with other users on left side of window

`/channels/@me/:directmessageId` // Route for if a direct message conversation is selected
* `DirectMessage` - shown if a specific conversation between a friend is selected

`/channels/:serverId/:channelId` // Route for if a server is selected from ServersList
* `ChannelsList` - shown on the left and replaces the FriendsList when a server is selected
* `Channel` - shown in center, it is the main component like the DirectMessage component
* `MembersList` - shown on right hand side of webpage and displays list of all members of server



