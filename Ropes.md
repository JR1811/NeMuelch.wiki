Two static positions can be defined in a world to create new catenary ropes for visual purposes.
The rendering of the ropes is defined by their properties:

- `pointA` and `pointB`: define the start and end positions of the rope
- `segments`: number of segments between the two positions. Balance this value with the length of the rope entry
- `width`: thickness of the rope
- `slack`: how much the catenary curve is bending. This can also produce curves which bend upwards, if needed
- `isStable`: unstable ropes will be removed if either of their attached Block positions have changed their Block

# Commands

- `/nemuelch ropes ...` creates and manages all details of rope entries
- `/nemuelch ropes create ...` creates new rope entries with suggestions for default values of all the rope properties. Hover over the suggestions with the mouse for small explanations ingame
- `/nemuelch ropes remove ...` removes either a specific rope entry or all entries. Specific entries can be chosen by either specifying a precise point at which one of the rope entry's points is or using the index of the rope entry. Use the `/nemuelch ropes print` command to access the index to each rope entry
- `/nemuelch ropes print` shows all rope entries in chat. Their positions are highlighted in green and can be clicked to teleport to their precise locations. This also shows the index of the rope entry
- `/nemuelch ropes item preset ...` makes use of the `nemuelch:rope_tool` Item to apply a new preset or creates a new one with those preset values applied to it

# Item

The ropes have a custom admin tool which makes rope placement and management easier. Use the `nemuelch:rope_tool` Item on two positions to create a new basic rope entry. If the ItemStack has a preset applied to its NBT data, it will place a rope with those properties instead.

Interact and sneak on a hovered rope entry in the world to open its settings screen. This way, you can update or delete the entry. Using the `ReSegment` button, you can calculate the segment amount for your current rope entry's slack and length for a balanced rendering of the rope entry

If you have started to place a rope entry point but want to cancel it, simply hold your interaction key (usually the right mouse button) to clear the data. If your ItemStack has the first point placed already, you can see it in the ItemStack's tooltips as well.