**Server Commands:**
***


_/enable/disable pvp protect_

By default base protection is disabled where pvp rules apply. You can change that by enabling it.

_/enable/disable bot restart_

Using a launcher script or some other monitoring process you can have the bot automatically restart itself every time it terminates.
Periodically restarting the bot helps to keep it running at its best.
This feature is disabled by default.  A restart script can be downloaded from http://botman.nz/shellscripts.zip
You will need to inspect and modify some paths in the scripts to match your setup.

_/set master password {secret password up to 50 characters}_

Protect important commands such as /reset bot with a password.
This will prevent you or another server owner from accidentally doing something stupid (hopefully).
To remove it use _/clear master password_.

_/run command {a console command}_

Sometimes you need to make the bot run a specific console command.
This can be used to force the bot re-parse a list.

_/restore backup_

The bot saves its Lua tables daily at midnight (server time) and each time the server is shut down.
If the bot gets messed up, you can try to fix it with this command. Other timestamped backups are made before the bot is reset but you will first need to strip the date part off them to restore with this command.

_/set irc server {IP or URL and optional port}_

Use this command if you want players to know your IRC server's address.

_/set irc nick {bot name}_

Change the bot's IRC nickname. Sometimes it can have a nick collision with itself and it gets an underscore appended to it.

_/set irc main (or alerts, watch or tracker) {channel name without a # sign}_

Change the bot's IRC channels. Note that the bot can only reside in the main channel which is currently hard-coded in Mudlet.  If the bot is not in the channel you set here, you will have to /msg the bot or issue all commands in private chat with the bot.

_/disable watch alerts_
_/enable watch alerts_

Enable or disable ingame private messages about watched player inventory and base raiding. Alerts will still go to IRC.

_/reboot_
or _/reboot {n} minute (or hour) (optional: forced)_
or _/reboot now_

Schedule a timed or immediate server reboot.  The actual restart must be handled externally by something else.
Just before the reboot happens, the bot issues a save command. If you add forced, only a level 0 admin can stop it.
Shutting down the bot will also cancel a reboot but any automatic (timed) reboots will reschedule if the server wasn't also restarted.

_/set prison size {number}_

Depreciated. Use _/location prison size {number}_

_/set map size {number}_

Set the maximum distance from 0,0 that players are allowed to travel. Any players already outside this limit will be teleported to 0,0 and may get stuck under the map.  They can relog.
Size is in metres (blocks) and be careful not to set it too small.  The default map size is 10000 but the bot's default is 20000.
Whatever size you set, donors will be able to travel 5km futher out so the true boundary is +5000.

_/set base cooldown {number in seconds}_ (default is 2400 or 40 minutes)

The /base or /home command can have a time delay between uses.  Donors wait half as long.  If you set it to 0 there is no wait time.

_/motd_
_/motd (or /set motd) {your message here}_
_/motd clear_

Display the current message of the day.  If an admin types anything after /motd the typed text becomes the new MOTD.
To remove it type _/motd clear_

_/set rules {new rules}_

Set the server rules.  You can use supported bbcode tags, but only when setting the rules from IRC.  All tags must be closed with [-].
To display the rules type _/rules_

_/cancel reboot_

Cancel a scheduled reboot.
You may not be able to stop a forced or automatically scheduled reboot but you can pause it instead.

_/pause reboot_

Pause a scheduled reboot.
It will stay paused until you unpause it or restart the bot.

_/unpause (or resume) reboot_

Resume a reboot.

_/enable (or disable) reboot_

By default the bot does not manage server reboots.
See also /set max uptime (default 12 hours)

_/name bot {some cool name}_

The default name is Bot.  Help give your bot a personality by giving it a name.

_/set chat colour {bbcolour code}_

Set the colour of server messages.  Player chat will be the default colour.

_/set warn colour {bbcolour code}_

Set the colour of server warning messages.

_/set alert colour {bbcolour code}_

Set the colour of server alert messages.

_/set website {your website or steam group}_

Tell the bot the URL of your website or steam group so your players can ask for it.

_/set server ip {IP of your 7 Days to Die server}_

The bot is unable to read the IP from its own profile for the server so enter it here.  It will display in the /info command and be used if a few other places.

_/set (or clear) max ping {number}_

To kick high ping players set a max ping.  It will only be applied to new players. You can also whitelist a new player to make them exempt.
The bot doesn't immediately kick for high ping, it samples ping over 30 seconds and will only kick for a sustained high ping.

_/set (or clear) welcome message {your message here}_

You can set a custom welcome message that will override the default greeting message when a player joins.

_/set server pve (or pvp, creative or contest)_

Set the entire server to be PVE, PVP, Creative or Contest.
Contest mode is not implemented yet and all setting it creative does is stop the bot pestering players about their inventory.

_/set pvp cooldown {seconds}_

Set how long after a pvp kill before the player can use teleport commands again.

_/disallow bad names_

Auto-kick players with numeric names or names that contain no letters such as ascii art crap.
They will see a kick message asking them to change their name.

_/allow bad names_

Allow numeric names or names that contain no letters such as ascii art.

_/set max zombies {number}_

Change the server's max spawned zombies.

_/set max players {number}_

Change the server's max players. Admins can always join using the automated reserved slots feature.

_/set max animals {number}_

Change the server's max spawned animals.

_/max uptime_
_/set max uptime {number}_

Set how long (in hours) that the server can be running before the bot schedules a reboot.  The bot will always add 15 minutes as the reboot is only scheduled at that time.

_/new player timer_
_/set new player timer {number}_ (in minutes)

By default a new player is treated differently from regulars and has some restrictions placed on them mainly concerning inventory.
Set it to 0 to disable this feature.

_/set server group {group name}_ (as one word)

This is used by the bots database which could be a cloud database.  It is used to identify this bot as belonging to a group if you have more than one server.  You do not need to set this.

_/allow overstack_

By default the bot reads overstack warnings coming from the server to learn what the stack limits are and it will pester players with excessive stack sizes and can send them to timeout for non-compliance.
Use this command to disable this feature

_/disallow overstack_

The bot will warn players that are overstacking and will eventually send them to timeout if they continue overstacking.

_/blacklist action ban (or exile)_

Set what happens to blacklisted players.  The default is to ban them 10 years but if you create a location called exile, the bot can bannish them to there instead.  It acts like a prison.

_/show (or hide) teleports_

If bot commands are hidden from chat, you can have the bot announce whenever a player teleports to a location (except _/home_).

_/setup map_

The bot can fix your server map's permissions with some nice settings.  If you use this command, the following permissions are set:
web.map 2000
webapi.getlandclaims 1000
webapi.viewallplayers 2
webapi.viewallclaims 2
webapi.getplayerinventory 2
webapi.getplayerslocation 2
webapi.getplayersOnline 2000
webapi.getstats 2000

_/northeast pve (or pvp)_

Make northeast of 0,0 PVE or PVP.

_/northwest pve (or pvp)_

Make northwest of 0,0 PVE or PVP.

_/southeast pve (or pvp)_

Make southeast of 0,0 PVE or PVP.

_/southwest pve (or pvp)_

Make southwest of 0,0 PVE or PVP.

_/north pve (or pvp)_

Make north of 0,0 PVE or PVP.

_/south pve (or pvp)_

Make south of 0,0 PVE or PVP.

_/east pve (or pvp)_

Make east of 0,0 PVE or PVP.

_/west pve (or pvp)_

Make west of 0,0 PVE or PVP.

_/allow flying_

This disables the bot's hacker teleport detection.  You would want to do this if you allow creative mode or at least allow players to fly.

_/disallow flying_

This enables the bot's hacker teleport detection.

_/override access {number from 99 to 4}_

All players have an access level which governs what they can do.  You can override it for everyone to temporarily raise their access.
eg. /overide access 10 would make all players donors until you restore it.  To do that type _/override access 99_.  This is faster than giving individual players donor access if you just want to do a free donor weekend.

_/disable base protection_

Base protection can be turned off server wide.  It does not make sense to use base protection on a PVP server.  Also it is not available anywhere that is set as a PVP zone on any server.

_/enable base protection_

Base protection is available by default but a player needs to set theirs up to use it.

_/set pack cost {number}_

By default players can type _/pack_ when they respawn after a death to return to close to their pack.  You can set a delay and/or a cost before the command is available after a death.

_/set pack cooldown {number in seconds}_

By default players can type _/pack_ when they respawn after a death to return to close to their pack.  You can set a delay and/or a cost before the command is available after a death.

_/set base cost {number}_

By default players can type _/base_ to return to their base.  You can set a delay and/or a cost before the command is available.

_/enable bank_

Enable Zennies and the bank.  Zombie kills will earn Zennies and the shop and gambling will be available if also enabled.

_/disable bank_

You can disable Zennies and the bank.  Zombie kills won't earn anything and the shop and gambling won't be available.

_/set overstack {number}_ (default 1000)

Sets the maximum stack size before the bot will warn a player about overstacking.  Usually the bot learns this directly from the server as stack sizes are exceeded.

_/enable region pm_

Enable a PM for admins that tells them the region name when they move to a new region.

_/disable region pm_

Disable a PM for admins that tells them the region name when they move to a new region.

_/open lottery_

Enable the daily lottery if it is currently disabled.

_/close lottery_

You can disable the lottery while keeping the shop and Zennies in the game.

_/set lottery multiplier {number}_

Every zombie killed adds 1 x the lottery multiplier to the lottery total.  The higher the number, the faster the lottery rises.  The default is 2.

_/set lottery prize {number}_

You can set or reset the lottery prize to any number.  Useful if it gets too large.

_/set playtime reward {Zennies}_

Set how many Zennies a player earns for each minutes played. (excludes new players)

_/set zombie reward {Zennies}_

Set how many Zennies a player earns for each zombie killed.

_/clear whitelist_

Remove everyone from the bot's whitelist.

_/whitelist all_

You can add everyone except blacklisted players to the bot's whitelist.

_/disable teleporting_

Set this if you do not want your players using teleport commands. Admins can still teleport.

_/enable teleporting_

Set this if you want your players using teleport commands.  This is the default.

_/enable p2p_
_/disable p2p_

Allow or block players teleporting to other players via shared waypoints or teleporting to friends.

_/disable hardcore mode_

Allow players to use bot commands.  This is the default.

_/enable hardcore mode_

Don't let players use any bot commands.  Does not affect admins.

_/fix shop_

Attempt to automatically fix the shop.  It reloads the shop categories, checks for any missing categories in shop items and assigns them to misc then reindexes the shop.
This fix is experimental and might not actually fix whatever is wrong with your shop.

_/allow rapid relog_

New players who want to cheat often relog rapidly in order to spawn lots of items into the server using cheats or bugs.
This command makes the bot ignore these and do nothing to stop them.

_/disallow rapid relog_

New players who want to cheat often relog rapidly in order to spawn lots of items into the server using cheats or bugs.
This command makes the bot temp ban new players found to be relogging many times less than a minute apart.

_/idle kick on_ (off is default)

When the server is full, if idle kick is on players will get kick warnings for 15 minutes of no movement then they get kicked.

_/irc private_ (or _/irc public_)

If IRC is private, the bot won't share the url or info with players and players can't invite anyone to irc using the invite command.
When public, players can find the IRC info with /help irc and they can create irc invites for themselves and others.

_/set money name {singular} {plural}_

The default money name is the Zenny and the plural is Zennies. Both names must be one word each.
eg _/set money name Cap Caps_.

_/set default base size {number in metres or blocks}_

The default base protection size is 32 blocks (64 diameter).  This default only applies to new players joining the server for the first time.
Existing base sizes are not changed with this command.

_/set reserved slots {number of slots}_

You can have a number of server slots reserved for admins and selected players.
Anyone can join but if the server becomes full, players who aren't staff or allowed to reserve a slot will be randomly selected and kicked if an admin or authorised player joins.
To disable, set reserved slots to 0.

_/set bail {number}_

Set how many Zennies it costs to bail out of prison.
To disable bail set it to zero (the default)

_/set prison timer {number}_ (in minutes)

Set how long someone stays in prison for when jailed automatically.
To not have a time limit, set this to 0 which is the default.

_/enable returns_ (the default)
_/disable returns_

After being teleported somewhere, players can type /return to be sent back to where they came from.
This is enabled by default but you can disable them.  Admins are not affected by this setting.

_/enable noclip scan_ (the default)
_/disable noclip scan_

Using Coppi's mod version 2.5+ you can detect players that are noclipping under the map.
It can false flag but it is still a useful early warning of a possible hacker. Currently this feature only alerts to IRC. It does not punish.

_/enable error scan_
_/disable error scan_ (the default)

The bot can automatically scan for and fix some errors using console commands.
The scan happens automatically every 2 minutes.  You can disable them if you suspect they are creating lag.

_/enable entity scan_
_/disable entity scan_ (the default)

Scan for entities server wide every 30 seconds.
The resulting list is copied to the entities Lua table where it can be further processed for other bot features.

_/set reboot hour {0 to 23}_

Reboot the server when the server time matches the hour (24 hour time)
To disable clock based reboots set this to -1 or don't enter a number.

_/set reboot minute {0 to 59}_

Reboot the server when the server time matches the hour and minute (24 hour time)
To disable clock based reboots use /set reboot hour (without a number)

_/set cbsm friendly_
_/set cbsm unfriendly_

If set to friendly, the bot will automatically switch from / commands to using the ! since CBSM uses the /
Set to anything else and the bot will use / commands whether CBSM is present or not.

_/update code_

Make the bot check for script updates.  They will be installed if you have set /enable updates

_/enable/disable updates_

Allow the bot to automatically update itself by downloading scripts. It will check daily, but you can also command it to check immediately with _/update bot_

_/set update branch {branch name}_

Bot updates are released in two branches, stable and testing.  The stable branch will not update as often and should have less issues than testing.
New and trial features will release to testing before stable. Important fixes will be ported to stable from testing whenever possible.
You can switch between branches as often as you want.  Any changes in testing that are not in stable will never break stable should you switch back to it.

_/set rolling delay {minutes}_

Set the delay in minutes between rolling announcements.

**Server In-Game Only:**
***


_/reset server_

Tell the bot to forget everything it knows about the server.  You will be asked to confirm this, answer with yes.  Say anything else to abort.
Usually you only need to use _/reset bot_.  This reset goes further.

_/reset bot_
_/reset bot keep money_

Tell the bot to forget only some things, some player info, locations, bases etc.  You will be asked to confirm this, answer with yes.  Say anything else to abort.
Use this command after wiping the server.  The bot will detect the day change and will ask if you want to reset the bot too.

_/quick reset bot_

Tell the bot to forget only some things, some player info, locations, bases etc.  You will be asked to confirm this, answer with yes.  Say anything else to abort.
Use this command after wiping the server.  The bot will detect the day change and will ask if you want to reset the bot too.

_/no reset_

If the bot detects that the server days have rolled back, it will ask you if you want to reset the bot.  Type _/no reset_ if you don't want the bot to reset itself. 