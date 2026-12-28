# SZF Bots

A basic bot support plugin for the [Super Zombie Fortress](https://github.com/redsunservers/SuperZombieFortress) gamemode using [KittyRifty's navmesh plugin](https://github.com/KitRifty/sourcepawn-navmesh/tree/master) to pathfind.

Convars
-------
 - `zbot_valid_paths_only <1/0>` Take fully connected paths only
 - `zbot_max_hardstuck_time <#>` Time in seconds till teleporting to nearest zombie player when totally stuck
 - `zbot_recalc_on_node <1/0>` Recalculate path immediately when enemy enters a new nav area

Installation
-------
Download KityRifty's precompiled navmesh.smx and compile zbot.sp, then move both files into your server's `addons/sourcemod/plugins` folder. The navmesh.inc file must be placed in your compiler's includes to compile the plugins. The map must have an associated navmesh for the bots to function.
