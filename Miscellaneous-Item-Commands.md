NeMuelch adds new commands to anything item-related. New sub-commands have been added to the already existing `/item` command. ItemStack changes are only made to the user's Main hand ItemStack and usually change their NBT values.

- `rename` changes the custom name of the ItemStack
- `relore` changes the "lore" flavour text of the ItemStack
- `reauthor` changes the author of the ItemStack (important for e.g. Book ItemStacks)
- `redamage` sets the damage of the ItemStack, if damageable. An ItemStack with 100 max durability applied with 5 damage has 95 durability left
- `redurability` sets the durability of the ItemStack, if damageable. An ItemStack with 100 max durability applied with 5 durability has 5 durability left
- `glint` adds or removes glint rendering from an ItemStack
- `unbreakable` defines if an ItemStack can be broken by usage with durability
- `dropall` specified entities drop their full inventory
- `killaura` adds a radius around the user with a duration, where Item Entities get automatically destroyed. Additionally, an ItemStack filter can be applied to destroy only specific items. This is especially useful when working with WorldEdit
- `cooldown` applies a cooldown on the Item, similar to when shields are disabled with axe items. This cooldown is not ItemStack-based but Item-based. Any ItemStack with the same Item shares the same cooldown. This behaviour is the same as with vanilla cooldowns
- `veiledEnchantments` manages a newly created String NBT list, which contains possible Enchantment Identifiers. If matching enchantments are on the ItemStack, they will be hidden on the ItemStack's tooltip. The list can contain enchantments, which are not present on the ItemStack, without any problems. Only players in creative mode or spectator mode can see veiled enchantments on ItemStacks.