`/act` commands are used to show a message about a player doing something instead of using the normal chat.
Texts are displayed on top of a target player's hotbar and also in chat. In addition, it is kept to a max range in the world, where players outside of that won't get the message.

# Config Entries

- `actCommandMaxRange` defines the max range in which an `/act` will be shown

# Commands

- `/act "example message"` displays a message in the range defined by the default from the config entry to all surrounding players
- `/act "example message" @e[type=player,distance=..6]` displays a message to all players but the range is decreased to only 6. Other entity selectors can be used as well to define a group of targets
- `/act incognito "example message"` usable by players with permission level 2 or higher (admins, mods, ...). Behaves like the normal `/act` command, but removes the name of the sender
- `/act-debug` usable by players with permission level 2 or higher (admins, mods, ...) to moderate `/act` messages. The user will be included as a target for sent `/act` messages

# Gamerules

- `actMaxSymbolLength` controls the maximum amount of characters used as text content for the act commands