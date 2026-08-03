Block Finder is an admin tool that helps make hidden blocks visible. The user chooses a criterion for the block(s) they want to visualise.
Additionally, the user can toggle the visualizer without removing the stored criterion and adjust the search radius as needed. The data for visualisation is requested by the client to the server, while the server manages the request and handles the information that the player is allowed to have.

# Commands

- `/nemuelch blockFinder criteria` sets up a criteria
  - `custom` Block Tags and Blockstates
  - `hasInventory` any BlockEntity which makes use of the `Inventory` interface
  - `hasNonEmptyInventory` any BlockEntity which makes use of the `Inventory` interface and contains at least one ItemStack
  - `hasItemInInventory` any BlockEntity which makes use of the `Inventory` interface **and** has at least one specified ItemStack in it
- `/nemuelch blockFinder print` shows all players with an active BlockFinder instance
- `/nemuelch blockFinder radius` adjusts the range of the BlockFinder for that player
- `/nemuelch blockFinder toggle` disables and enables the BlockFinder feature for the specified player

# GameRules

- `blockFinderInterval` to limit performance drawbacks, BlockFinder instances update their search results only in those specific tick interval durations. If a search result changed, a "pling" sound will be played. If many players search in big areas at the same time, consider increasing the interval value