`/act` commands are used to show a message about a player doing something instead of using the normal chat.
Texts are displayed on top of a target player's hotbar and also in chat. In addition, it is kept to a max range in the world, where players outside of that won't get the message.

# Config Entries

- ~~`actCommandMaxRange` defines the max range in which an `/act` will be shown~~ -> moved to gamerules to allow modification at runtime

# Commands

- `/act "example message"` displays a message to all surrounding players within the maximum range
- `/act "example message" @e[type=player,distance=..6]` displays a message to all players, but the range is decreased to only 6. Other entity selectors can also be used to define a group of targets. The maximum range still caps this if you choose to increase the value here
- `/act incognito "example message"` usable by players with permission level 2 or higher (admins, mods, ...). Behaves like the normal `/act` command, but removes the name of the sender
- `/act-debug` usable by players with permission level 2 or higher (admins, mods, ...) to moderate `/act` messages. The user will be included as a target for sent `/act` messages

If a command block needs to print an act message, it is required to use `/act incognito ...` since it can't provide a name as a source. After specifying target entities, e.g. with `@e[...]` or `@a`, you can also add a source position at which the act will be broadcasted from, making it possible for command blocks to be offset from the center of the broadcast.

# Gamerules

- `actMaxSymbolLength` controls the maximum number of characters used as text content for the act commands
- `actMaxDistance` controls the maximum distance at which other players will be able to read the messages
