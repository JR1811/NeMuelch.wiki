NeMuelch adds a variety of Status Effects

# Shielding Skin

ID: `nemuelch:shielding_skin`

Prevents damage instances for the user

## Related Tags

- `nemuelch:blocked_by_shielding_skin_effect` Damage Type Tag specifies all damage types which are blocked by the status effect

# Plaything Of The Unseen Deity

ID: `nemuelch:plaything_of_the_unseen_deity`

Violently punches the target around without a noticeable cause. The amplifier defines how much they will be moved. This also applies damage (does not scale with amplifier) but never kills the target. The target could only die because of fall damage or other natural causes after this effect concluded.

## Related Items

- `Call Of Agony` applies this effect to targets around them with a chance of ~ 25%

# Levitating Absolution

ID: `nemuelch:levitating_absolution`

Let's user slowly drift upwards, while applying the `nemuelch:shielding_skin` StatusEffect on themselves. After the conclusion, the upwards draft will stop, and the user will get `minecraft:slow_falling` applied for a safe landing

## Related Items

- `Call Of Agony` applies this effect to user in addition to `minecraft:wither`

# Stuck

ID: `nemuelch:stuck`

Prevents players from walking and moving their heads. This also displays an information text on top of the target's hotbar to avoid confusion.

This also serves as a base for the `nemuelch:slimed` Status Effect, without an overlay on the HUD.

# Slimed

ID: `nemuelch:slimed`

Prevents players from walking and moving their heads. This also displays an information text on top of the target's hotbar to avoid confusion. This Status Effect is the same as `nemuelch:stuck` but adds a "slimy" overlay to the target's HUD

# Related Items / Entities

- `minecraft:slime_ball` now throws a new `nemuelch:slime_item` entity, which applies this effect on a player hit. If it hit another entity instead, it will only apply `minecraft:slowness`
- `nemuelch:soap` items can apply soap coating to armor pieces. Instead of players getting slimed, it will first decrease the "soap charges" before it can apply the Status Effect