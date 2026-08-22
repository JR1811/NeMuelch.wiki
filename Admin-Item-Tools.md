New Items have been created to help out with admin work. All of those Items implement the `ThirdPersonInvisible` interface, which means that any third-person view of that ItemStack in any hand won't be displayed at all.

In addition, all Items which are listed in the `nemuelch:block_third_person_rendering` behave in the same way.

# Dungeon Staff of Refilling

ID: `nemuelch:refiller_tool`

Copies content of chest and barrel block Inventories to its own ItemStack NBT data. When used on chests and barrels which are empty, and if the Refiller Tool has content stored, it fills the target block with the stored information. This can be used for multiple target blocks since the stored data doesn't get removed after application.

# Dungeon Staff of entity transportation

ID: `nemuelch:entity_transport_tool`

If used on an entity, it copies all its information to its own ItemStack NBT. If used on a block and with stored information, this spawns an exact copy of that entity. This can be used for multiple target entities since the stored data doesn't get removed after application.

# Sound Tool

ID: `nemuelch:sound_tool`

A specific sound event can be applied to the ItemStack NBT data. When used, this Sound Event will be played at the location of the user.

Use the `/nemuelch sound tool create` command to generate such an ItemStack with Sound Event data.

# Camera Displacement Tool

ID: `nemuelch:displacement_tool`

Stores Camera displacement sequences on the ItemStack, which can be used when interacting with that ItemStack. Use the `/nemuelch shake item ...` command to generate such an ItemStack with Camera Shake data. For more information, check out the [Camera Displacement Sequences](https://github.com/JR1811/NeMuelch/wiki/Camera-Displacement-Sequences) page.

# Rope Modification Tool

ID: `nemuelch:rope_tool`

Creates and manages rope entries. For more information, check out the [Ropes](https://github.com/JR1811/NeMuelch/wiki/Ropes) page.