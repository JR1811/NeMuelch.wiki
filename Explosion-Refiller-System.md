With this system, explosion holes, which come from entities, are restored automatically.

# Commands

- `/nemuelch explosionRefiller backlog size` prints the size of queued explosion entries and their collected amount of blocks
- `/nemuelch explosionRefiller backlog startAllNow` replaces the current queue with a new queue, where all entries have a time stored, which would start every entry at the current time. This process uses the `explosionRefillerStartDelay` gamerule value and the current world time.
- `/nemuelch explosionRefiller backlog clear` clears all stored active explosion refilling entries

# GameRules

- `explosionRefillerEnabled` when disabled, system doesn't schedule new entries, but still keeps working on old ones which have been scheduled already
- `explosionRefillerTickSpeed` controls the speed of how fast blocks are placed, one after another. A value of `0` prevents any active block restoration.
- `explosionRefillerStartDelay` controls the delay after an entry has been scheduled, after which it will start restoring itself
- `explosionRefillerBlockPerAction` the amount of blocks which are attempted to be placed in one step
- `explosionRefillerBacklogEntriesSize` the safety size of the backlog. If the backlog exceeds this, it will start dropping old entries
- `explosionRefillerNearbyPlayerDistance` controls the distance, in which a player would pause the restoration of blocks. (Paused entries dont block the full queue, they will just be re-scheduled for when they are free again)

# Tags

- `nemuelch:explosions_refill` (EntityType Tag) defines entities, which are allowed to create explosion refilling queue entries