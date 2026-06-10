# Respawning

NeMuelch adds a new feature which allows admins to set up (multiple) static respawn locations, ignoring a player's world spawn and bed spawn.

It is generally set up by registering a new `Location` and applying it to a player(s).

## Commands

Commands for this feature can be found in the `/nemuelch respawn ...` sub-commands.
- `location` create and manage locations. Their `Identifier (namespace:entry)` is used to identify and apply them later on
- `entity` manage and assign locations to players. Players can have multiple locations assigned, which will be randomly chosen upon respawning

## GameRules

- `respawnLocations` generally enables / disables this whole feature
- `respawnLocationsDefaultFromConfig` adds a default respawn point for every player which can be defined in the configs
- `respawnLocationsExcludePrevious` will prevent players from respawn at the same location from the previous respawn

## Config Entries

- `defaultRespawnLocation` defines a default respawn location which will be automatically added to the pool of respawn locations for all players. (can be toggled with GameRule)

# Known Issues

A bug exists where players may be desynced from the world upon respawning (blocks break instantly, no new chunks load, world modifications are not present on the server). No way of reproducing that reliably has been found yet. To fix it, rejoin the server or the world.