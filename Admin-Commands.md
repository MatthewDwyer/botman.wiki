**Admin Commands**
***

_Note: Text inside {} represents a player name or a value or some other text._

_/read claims_

Make the bot run llp so it knows where all the claims are and who owns them.

_/reload admins_

Make the bot run admin list to reload the admins from the server's list.

_/reload bot_

Make the bot read several things from the server including admin list, ban list, gg, lkp and others.  If you have Coppi's Mod installed it will also detect that.

_/rejoin irc_

Sometimes the bot can fall off IRC and fail to reconnect.  This command forces it to reconnect.

_/timeout {player}_

Send a player to timeout.  You can use their steam or game id and part or all of their name.  If you send the wrong player to timeout _/return {player}_ to fix that.
While in timeout, the player will not be able to use any bot commands but they can chat.

_/return {player}_
_/return {player} to {location or other player}_

Return a player from timeout.  You can use their steam or game id and part or all of their name.
You can return them to any player even offline ones or to any location. If you just return them, they will return to wherever they were when they were sent to timeout.
Your regular players can also return new players from timeout but only if a player sent them there.

_/release {player}_
_/just release {player}_

Release a player from prison.  They are teleported back to where they were arrested.
Alternatively just release them so they do not teleport and have to walk back or use bot commands.
See also _/release here_

_/set return cooldown {seconds}_ (default 0)

You can add a delay to the return command.  Does not affect staff.

_/test as player_

Remove your admin status for 5 minutes.  It will be automatically restored.

_/feral reboot delay {minutes}_

Set how many minutes after day 7 that the bot will wait before rebooting if a reboot is scheduled for day 7.
To disable this feature, set it to 0.  The bot will wait a full game day instead.

_/leave claims {player}_

Stop the bot automatically removing a player's claims.  They will still be removed if they are in a location that doesn't allow player claims.

_/remove claims {player}_

The bot will automatically remove the player's claims whenever possible. The chunk has to be loaded and the bot takes several minutes to remove them but it will remove them.

_/claims {range}_ (range is optional and defaults to 50)

List all of the claims within range with who owns them

_/exile {player}_

Bannish a player to a special location called _/exile_ which must exist first.
While exiled, the player will not be able to command the bot.

_/free {player}_

Release the player from exile, however it does not return them.  They can type _/return_ or you can return them.

_/player {player} is not new_

Upgrade a new player to a regular without making them wait for the bot to upgrade them. They will no longer be as restricted as a new player.

_/add donor {player} level {0 to 7} expires {number} week or month or year_

Give a player donor status.  This doesn't have to involve money.  Donors get a few perks above other players but no items or Zennies.
Level and expiry are optional.  The default is level 1 and expiry 10 years.
You can also temporarily raise everyone to donor level with _/override access_.

_/remove donor {player}_

Remove a player's donor status.

_/give {item} {quantity}_

Give everyone that is playing quantity of an item. The default is to give 1 of the item.

_/disallow teleport {player}_

Prevent a player from using any teleports.  They won't be able to teleport themselves, but they can still be teleported.  Also physical teleports won't work for them.

_/allow teleport {player}_

The player will be able to use teleport commands and physical teleports again.

_/enable waypoints_

Donors will be able to create, use and share waypoints.

_/disable waypoints_

Waypoints will not be available.

_/close shop_

The shop will not be available.

_/open shop_

The shop will be available.

_/reset shop_

Restock the shop to the max quantity of each item.

_/set shop open { 0 - 23 }_

Enter a number from 0 to 23 which will be the game hour that the shop opens.

_/set shop close { 0 - 23 }_

Enter a number from 0 to 23 which will be the game hour that the shop closes.

_/set shop location {location name}_

Tie the shop to a location.  Buying from the shop will only be possible while in that location (excluding admins).

_/clear shop location_

The shop will be accessible from anywhere.

_/whitelist add {player}_

Add a player to the bot's whitelist. This is not the server's whitelist and it works differently.
It exempts the player from ping kicks and country blocks.

_/whitelist remove {player}_

Remove a player from the whitelist.

_/ignore player {player}_

Allow the player to have uncraftable inventory and ignore hacker like activity such as teleporting and flying.

_/include player {player}_

Treat the player the same as other players. They will not be allowed uncraftable inventory and hacker like activity will be treated as such.

_/block player {player}_
_/unblock player {player}_

Prevent a player from using IRC.  Other stuff may be blocked in the future.

_/prisoner {player} arrested {reason for arrest}_
_/prisoner {player}_ (read the reason if one is recorded)

You can record or view the reason for a player being arrested.  If they are released, this record is destroyed.

_/arrest {player}_

Send a player to prison.  If the location prison does not exist they are put into timeout instead.

_/resettimers {player}_

Normally a player needs to wait a set time after /base before they can use it again. This zeroes that timer and also resets their gimmies.

_/exclude admins_

The normal rules that apply to players will not apply to admins.  They can go anywhere they want.

_/include admins_

Admins are treated the same as normal players and the bot will punish or block them as it would the players.  This is mainly used to test the bot while still being an admin.

_/freeze {player}_

Bind a player to their current position.  They get teleported back if they move.

_/unfreeze {player}_

Allow the player to move again.

_/move {player} to {location}_

Teleport a player to a location. To teleport them to another player use the send command.
If the player is offline, they will be moved to the location when they next join.

_/sendhome {player} or /sendhome2 {player}_

Teleport a player to their first or second base.

_/watch {player}_
_/watch new players_

Flag a player or all current new players for extra attention and logging.  New players are watched by default.

_/stop watching {player}_
_/stop watching everyone_

Stop watching a player or stop watching everyone.  Activity will still be recorded but admins won't see private messages about it.

_/send {player1} to {player2}_

Teleport a player to another player even if the other player is offline.

_/burn {player}_

Set a player on fire.  It usually kills them.

_/shit {player}_

Give a player the shits for shits and giggles.

_/mend {player}_

Remove the brokenLeg buff from a player or yourself if no name given.

_/cure {player}_

Cure a player or yourself if no name given.

_/warm {player}_

Warm a player or yourself if no name given.

_/cool {player}_

Cool a player or yourself if no name given.

_/heal {player}_

Apply big firstaid buff to a player or yourself if no name given.

_/shutdown bot_

While not essential as it seems to work just fine, you can tell the bot to save all pending player data, before you quit Mudlet.

_/reset stack_

If you have changed stack sizes and the bot is mistakenly abusing players for overstacking, you can make the bot forget the stack sizes.
It will re-learn them from the server as players overstack beyond the new stack limits.

_/unban {player}_

Remove a player from the server's ban list

__/ban {player}_ (ban for 10 years with the reason 'banned')_
_/ban {player} reason {reason for ban}_ (ban for 10 years with the reason you provided)
_/ban {player} time {number} hour or day or month or year reason {reason for ban}_
_/gblban {player} reason {reason for ban}_

Global bans are vetted before they become active.  If the player is later caught hacking by a bot and they have pending global bans, a new active global ban is added automatically.
Ban a player from the server.  You can optionally give a reason and a duration. The default is a 10 year ban with the reason 'banned'.

_/list owners_

Lists the server owners and shows who if any are playing.

_/list admins_

Lists the server admins and shows who if any are playing.

_/list mods_

Lists the server mods and shows who if any are playing.

_/list staff_

Lists the server staff and shows who if any are playing.

_/add bad item {item}_

Add an item to the list of bad items.  The default action is to timeout the player.
See also /ignore player {name} and /include player {name}

_/remove bad item {item}_

Remove an item to the list of bad items.

_/bad items_

List the items that are not allowed in player inventories and what action is taken.

_/add restricted item {item name} qty {count} action {action} access {level}_

Add an item to the list of restricted items.
Valid actions are timeout, ban, exile  and watch
eg. _/add restricted item tnt qty 5 action timeout access 90_
Players with access } 90 will be sent to timeout for more than 5 tnt.

_/remove restricted item {item name}_

Remove an item from the list of restricted items.

_/restricted items_

List the items that new players are not allowed to have in inventory and what action is taken.

_/reserve slot {player}_

Give a player the right to take a reserved slot when the server is full.

_/unreserve slot {player}_

Remove a player's right to take a reserved slot when the server is full.

_/max tracking days {days}_

Set how many days to keep tracking data before deleting it.  The default it 28.

_/block {name}_
_/unblock {name}_

Block/Unblock a player from using any bot commands or command the bot from IRC.

_/enable stuck_
_/disable stuck_

Enable or disable the _/stuck_ command.

_/disable hacker tp detection_
_/enable hacker tp detection_

Some mods or managers don't report legit teleports to telnet which breaks the bot's hacker teleport detection.
If the bot doesn't automatically disable/enable hacker tp detection, you can manually change it.

**Admin In-Game Only:**
***


_/who visited {player} days {days} hours {hrs} range {dist} height {ht}_

See who visited a player location or base.
Example with defaults: /who visited player smeg days 1 hours 0 range 10 height 5

_/who visited bed smeg_

Add base to just see base visitors. Setting hours will reset days to zero.
Use this command to discover who's been at the player's location.

_/bases (or homes)_
_/bases range {number}_
_/bases near {player} range {number}_

See what player bases are nearby.  You can use it on yourself or on a player.
Range and player are optional.  The default range is 200 metres.

_/admin add {player or steam or game ID} level {0-2}_

Give a player admin status and a level.
Server owners are level 0, admins are level 1 and moderators level 2.

_/admin remove {player or steam or game ID}_

Remove an admin so they become a regular player.
This does not stop them using god mode etc if they are ingame and already have dm enabled.  They must leave the server or disable dm themselves.

_/goto {player or steam or game ID}_

Teleport to the current position of a player.
This works with offline players too.

_/offline players nearby_
_/offline players nearby range {number}_

List all offline players near your position. The default range is 200 metres.

_/crimescene {prisoner}_

Teleport to the coords where a player was when they got arrested.

_/near {player} {optional number}_

Teleport below and a short distance away from a player.  You must be flying for this or you will just fall all the time.
You arrive 20 metres below the player and 30 metres to the south.  If you give a number after the player name you will be that number metres south of them.
The bot will keep you near the player, teleporting you close to them if they get away from you.
To stop following them type _/stop_.

_/prisoners_

List all the players who are prisoners.

_/equip admin_

Spawn various items on you.  The bot checks your inventory and will top you up instead of doubling up if you repeat this command later.

_/supplies_

Spawn various items on you like equip admin does but no armour or guns.  The bot checks your inventory and will top you up instead of doubling up if you repeat this command later.

_/release here {prisoner}_

Release a player from prison and move them to your location.

_/playerbase {player}_
_/playerhome {player}_
_/playerbase2 {player}_
_/playerhome2 {player}_

Teleport yourself to the first or second base of a player.
