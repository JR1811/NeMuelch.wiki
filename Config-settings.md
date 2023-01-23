# Generating and working with NeMuelch's Config JSON file

the config is located at `config/nemuelch.json` after it has been generated.

1. run your Minecraft with the NeMuelch mod once to automaticaly generate the config JSON file
2. restart your Minecraft client if you have made any changes to the config to apply the changes to your game
3. if you want to reset the config file just delete the config from your folder and repeat the steps above


# Custom bed repsawn location functionality

This option enables custom respawn location coordinates when you have set your respawn location with a bed. Instead of respawning you next to your bed it will respawn you to the coordinates which are defined in the config.
This feature changes basic Minecraft functionality. For safety reasons you will have to activate it in the NeMuelch config JSON file.

* `useCustomBedRespawnLocation`: enable the custom bed respawn location *[true / false]*
* `respawnLocationX`: the custom bed respawn location coordinates X *[value]*
* `respawnLocationY`: the custom bed respawn location coordinates Y *[value]*
* `respawnLocationZ`: the custom bed respawn location coordinates Z *[value]*

# Vanilla behavior changes (aka. Mixins)

Those features change basic Minecraft functionality. For safety reasons you will have to activate them in the NeMuelch config JSON file.

* `beamIgnoresSolidBlocks`: beacon beams won't get obstructed by solid blocks *[true/false]*
* `blockJockeySpawnOnInitialize`: block spawning of Chicken Jockey entity *[true/false]*
* `fertilizableNetherWarts`: bonemeal can be used to let netherwarts grow faster *[true/false]*
* `ignitableSticks`: sticks can interact with igniting blocks to get torches *[true/false]*

# Balancing features

You may want to tweak some NeMuelch content values. Use these config entries for quick balancing.

#### Entity values
* onionEntityEnvironmentalDamage
* onionEntityMaxHealth
* onionEntityMovSpeed
* onionEntityFollowRange
* onionEntityExplosionRadius
* onionEntityEffectRadius
* onionWandDurability
* onionEntitySummonableAmountMin
* onionEntitySummonableAmountMax

#### Block values
* bellVolume
* bellPitch

#### Item values
* gladiusBladeAttackDamage
* gladiusBladeAttackSpeed
* trainingGloveAttackSpeed
* trainingGloveMaxHits
* ominousHeartVolume
* ominousHeartPitch