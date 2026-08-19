# StatusEffects

NeMuelch adds a variety of Status Effects

## Shielding Skin

ID: `nemuelch:shielding_skin`

Prevents damage instances for the user

### Related

- `nemuelch:blocked_by_shielding_skin_effect` Damage Type Tag specifies all damage types which are blocked by the status effect

## Plaything Of The Unseen Deity

ID: `nemuelch:plaything_of_the_unseen_deity`

Violently punches the target around without a noticeable cause. The amplifier defines how much they will be moved. This also applies damage (does not scale with amplifier) but never kills the target. The target could only die because of fall damage or other natural causes after this effect concluded.

### Related

- `Call Of Agony` Item applies this effect to targets around them with a chance of ~ 25%

## Levitating Absolution

ID: `nemuelch:levitating_absolution`

Let's user slowly drift upwards, while applying the `nemuelch:shielding_skin` StatusEffect on themselves. After the conclusion, the upwards draft will stop, and the user will get `minecraft:slow_falling` applied for a safe landing

### Related

- `Call Of Agony` Item applies this effect to user in addition to `minecraft:wither`

## Stuck

ID: `nemuelch:stuck`

Prevents players from walking and moving their heads. This also displays an information text on top of the target's hotbar to avoid confusion.

This also serves as a base for the `nemuelch:slimed` Status Effect, without an overlay on the HUD.

## Slimed

ID: `nemuelch:slimed`

Prevents players from walking and moving their heads. This also displays an information text on top of the target's hotbar to avoid confusion. This Status Effect is the same as `nemuelch:stuck` but adds a "slimy" overlay to the target's HUD

### Related

- `minecraft:slime_ball` Item now throws a new `nemuelch:slime_item` entity, which applies this effect on a player hit. If it hit another entity instead, it will only apply `minecraft:slowness`
- `nemuelch:soap` items can apply soap coating to armor pieces. Instead of players getting slimed, it will first decrease the "soap charges" before it can apply the Status Effect
- `nemuelch:sliming` and `nemuelch:long_sliming` potion variants (potion, splash potion, lingering potion) have been created, made with `minecraft:slime_ball`s in brewing recipes

## Well Rested

ID: `nemuelch:well_rested`

Resets the sleep counter (Stats.TIME_SINCE_REST) of the user, which prevents sleep-based effects like phantom spawning or other mods' sleep debuff effects

## Deferred Health

ID: `nemuelch:deferred_health`

Builds on top of the `minecraft:instant_health` Status Effect, but only applies it after the duration of the Status Effect is over. The Amplifier is carried over.

## Deferred Damage

ID: `nemuelch:deferred_damage`

Builds on top of the `minecraft:instant_damage` Status Effect, but only applies it after the duration of the Status Effect is over. The Amplifier is carried over.

## Execution

ID: `nemuelch:execution`

Applies a killing blow if the target is below a certain threshold of health, based on the amplifier.

The threshold is calculated by `(amplifier + 1) * 0.01`, which ranges between `0 - 1` (0 being 0% and 1 being 100%). Keep in mind that the lowest amplifier a Status Effect could have is `0`. An Amplifier of `69` translates to a killing blow if the target is below 70% of its max health.

### Related

- Execution is listed as an unremovable StatusEffect (see below)

## Rebound

ID: `nemuelch:rebound`

While the Status Effect is active, all damage instances on that target are being recorded and will be reapplied after the effect finishes

## Regain

ID: `nemuelch:regain`

While active, the newest incoming damage instance on the user is being stored. The user heals by this amount when dealing damage themselves afterwards. 

The amount of healing is calculated by `(amplifier + 1) * 0.01`, which can be seen as a percentage. An effect amplifier of 49 would heal the user by 50% of the stored damage instance. In addition the healed amount is capped by the amount the user was able to deal themselves to prevent healing the full percentage amount easily with only hitting with e.g. bare hands.

## Acid Burn

ID: `nemuelch:acid_burn`

A Status Effect, similar to `minecraft:poison` and ``minecraft:wither``, which continuously applies damage to the target. For every damage instance tick, all Status Effects, which are categorised as "Beneficial", will be cleared. If a target gets too close to other entities, this Status Effect will also spread over with half of the active duration.

It applies 2 HP damage every damage instance (compared to poison's and wither's 1HP) and speeds up the damage instance intervals with increasing amplifier.

### Related

- `nemuelch:acid_burn` is a new Damage Type for this Status Effect, making magic protection and other things not a viable counter option
- `nemuelch:shielding_skin` Status Effect prevents damage from the `nemuelch:acid_burn` damage type
- `acidClearsBeneficialStatusEffects` GameRule toggles the other Status Effect removal
- `acidStatusEffectSpreadDistance` GameRule defines the max distance in which this Status Effect can spread. Setting it to `0` disables the spreading.
- This Status Effect is also applied by jumping into fluids which are in the `nemuelch:acid` Fluid tag. This includes water, if it is located in an acidic atmosphere (Acidic Biomes, see `nemuelch:acidic` Biome tag)
- This Status Effect is also applied if entities are in atmospheric acid zones for too long (Acidic Biomes, see `nemuelch:acidic` Biome tag)
- This Status Effect is instantly removed if entities are in clean water (water in non-acidic biomes)
- This Status Effect is instantly removed if entities consume items like a default water potion or items which are in the `nemuelch:clears_acid_on_consumption` item tag
- `nemuelch:acid_burning`, `nemuelch:strong_acid_burning` and `nemuelch:long_acid_burning` potions with their variants (potion, splash potion, lingering potion) have been created. Using a glass bottle on water which is located in an atmospheric biome results in a `nemuelch:acid_burning` potion instead of the default `minecraft:water` potion.
- entities which are in the `nemuelch:acid_immune` Entity Type Tag ignore this Status Effect

---

# Unremovable Status Effects

Using the new `nemuelch/tags/mob_effect/unremovable_effects.json` tag, StatusEffects can be defined, which can only be cleared by using vanilla's StatusEffect removing / clearing commands. Milk and any other way of removing those effects will not work (this may include other mod's ways of clearing specifically those).
