If not stated otherwise, Enchantments are mostly for utility and not available in normal survival gameplay.

# Curse Of The Bare

ID: `nemuelch:curse_of_the_bare`

An enchantment for armor slot Items, which prevents players from equipping them in their armor slots. The only way of equipping them is by forcing the ItemStack onto the armor slot by using Dispenser Behaviour.

# Curse Of Veiling

ID: `nemuelch:curse_of_veiling`

An enchantment which hides all enchantment entries of the ItemStack in the tooltips. This does not apply if a player is looking at the ItemStack in creative mode or spectator mode. Any ItemStack, which is damageable, can use this enchantment (tools, weapons, armor, etc.). This does not change the ItemStack's enchantment glint. If necessary, use the new [Item Glint Sub Command](https://github.com/JR1811/NeMuelch/wiki/Miscellaneous-Item-Commands).

If you want to hide only specific Enchantments on the ItemStack, use the new `HiddenEnchantments` String NBT List. A utility command has been created for that as well with `/item hiddenEnchantments`, see the [Miscellaneous Item Commands](https://github.com/JR1811/NeMuelch/wiki/Miscellaneous-Item-Commands) page.

# Engage

ID: `nemuelch:engage`

Flattens and increases the length of the Buckler Shield Item's dash trajectory. The whole dash mechanic can be disabled with the `allowBucklerShieldDash` gamerule.

# Pivot

ID: `nemuelch:pivot`

Allows the user, after a small delay, to automatically turn around by 180° if they keep sneaking after a Buckler Shield Item dash and gives a small push into the new direction. For the tick delay duration, check out the `bucklerShieldPivotDelay` gamerule.

