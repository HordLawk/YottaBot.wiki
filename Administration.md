`actionlogs defaultchannel (channel)`

Sets the default channel for logging actions

***

`actionlogs set delmsg <(channel)/default>`

Activates server logs for deleted messages in the default logging channel or another specified one

In the future there will be other loggable actions

***

`actionlogs remove delmsg`

Disables logs for deleted messages

***

`actionlogs ignore channel <add/remove> (channel) <delmsg/all>`

Tells the bot not to log any or specific actions coming from a channel

***

`actionlogs ignore channel view (channel)`

Lists all actions that can not be logged from a channel

***

`actionlogs ignore role <add/remove> (role) <delmsg/all>`

The same as `channel` but for roles

***

`actionlogs ignore role view (role)`

The same as `channel` but for roles again

***

`actionlogs view`

Shows you the default logging channel, the actions being logged and where, and channel and roles that can not log all or some actions

***

`configs prefix (new prefix)`

Sets a new customized prefix for all commands

***

`configs language <en/pt>`

`en` changes the language to english and `pt` to brazilian portuguese

***

`configs logattachments <on/off>`

If disabled, the action logs of deleted messages with attachments will contain a hyperlink to the deleted attachments URL, the problem with this state is that some time after a message is deleted, Discord completely removes its attachments from their database, making it inaccessible despite knowing the URL

As an alternative, enabling this option will make the bot attach the deleted message's attachments to the log message, which in turn stops the attachments from becoming inaccessible in the logs, however, since this could potentially cause deleted NSFW attachments to appear directly in the log channel, it is required to set it as an NSFW channel in order to enable this setting

***

`configs mod logs (channel) <warn/mute/kick/ban> [(other types)]`

Sets the channel to log whenever moderation actions are taken through this bot

Note that the `[(other types)]` argument means this command supports assigning a log channel to multiple mod actions at the same time

***

`configs mod clearonban (days)`

Sets the number of days of messages to delete when banning through this bot

***

`configs mod mute role (role)`

Sets the role to be given to muted users

***

`configs mod mute autosetup <on/off>`

If enabled, the bot will automatically create the mute role if no mute role is previously set and will set channel permission overwrites to forbid members with this role from sending messages

***

`disable (channel) <on/off> <(list of commands)/all>`

Disabled all or some commands from being used in a specified channel

***

`disable (channel) view`

Lists the commands disabled for a specified channel

***

`msgxp enable <on/off>`

If enabled, members will receive 1 xp for every message they send, with a 1 minute cooldown

***

`msgxp stack <on/off>`

If disabled, whenever a member achieves a new level role, the previous one will be removed from them

***

`msgxp roles set (role) (xp)`

Sets a role to be given to members when they reach a specified amount of xp

***

`msgxp roles remove <(role)/all>`

Removes one or all roles from being achieved by members with xp

***

`msgxp user <add/remove/set> (xp) (list of users)`

Changes the amount of xp one or more users have

***

`msgxp ignore role <add/remove> (role)`

Select roles that should not be able to gain any xp

***

`msgxp ignore channel <add/remove> (channel)`

The same as `role` but for channels

***

`msgxp notify <default/none/dm/(channel)>`

Changes how the bot should alert users when they achieve a new level role, `default` refers to the same channel the user sent the message that made them level up, `none` disables the alert, `dm` means the bot will send the user that went up a role a notification in their DMs, and you can also choose a specific channel for all role achievements to be notified at

***

`msgxp recommend (role amount) (max xp)`

Recommends you how much xp to set for each levelrole given a desired amount of roles and an approximate xp cap for the highest level

***

`msgxp view`

Shows whether gaining xp is enabled in a server, if the level roles are being stacked, where the role achievements are being notified, all current level roles and their required xp amount, and all ignored roles and channels

***

`msgxp reset`

Sets the xp for all users to 0 in a server

***

`perm <allow/deny/default> <(role mention)/(role ID)/"(role name)"> (list of commands)`

Overwrites the default command permissions for a role, you can use this with many commands at once

Note that just like Discord's permissions overwrite system, if the permission for a role to use a command has been overwritten to `allow`, a member with this role will be able to use this command even if they have other roles with overwritten permissions for the same comman set to `deny`

***

`perm view <(role mention)/(role ID)/"(role name)">`

Lists the commands with overwritten permissions for a role

***

`rolemenu create (channel) <(role mention)/(role ID)/"(role name)"> (emoji) [(alternating roles and emojis)] [toggle]`

Creates a rolemenu message where users can react to be given selfroles

Note that the emojis have to be either default emojis or custom emojis from the current server

The `toggle` argument means users will only be given 1 of the selected roles in a rolemenu, if they react to more than one role, the previous role will be taken away before a new one is given

***

`rolemenu edit (menu ID) <(role mention)/(role ID)/"(role name)"> (emoji) [(alternating roles and emojis)] [toggle]`

Edits a previously created rolemenu without having to delete the message and creating a new one again, but every aspect of the new menu has to be given, even the ones that were already in the old menu, so if you had created a menu using the `toggle` argument and forgot to specify it when editing the menu, it will stop being a togglable menu

The menu ID can be found at the footer of every menu