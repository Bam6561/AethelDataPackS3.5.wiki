## Loadout Creation
1. [Document](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_loadout/aethel_loadout.json) details on the package.
> * Use the `event` template in the .json file as a reference.
> * Curse of Vanishing does not need to be documented.
2. [Generate](https://www.gamergeeks.net/apps/minecraft/give-command-generator) a give command for the items in the package.
> * Enchant all items with Curse of Vanishing to prevent unintended drops upon death.
> * Convert the give command into an item replace command to quickly equip players.
3. [Add](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_loadout/functions) the command to the `aethel_loadout` namespace.

## Mob Creation 

1. [Document](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_mob/aethel_mob.json) details on the mob.
> * Use the `entity` template in the .json file as a reference. 
> * Unused descriptors should be excluded. 
> * Curses do not need to be documented.
> * Note that Hard difficulty affects mobs' base damage attribute by x1.5.
2. [Generate](https://www.gamergeeks.net/apps/minecraft/mob-generator) a summon command for the mob.
> Set the following attributes for all mobs:
> * Follow Range: 32

> Set the following properties for all mobs:
> * IsBaby: 0 (if the mob has a baby variant and should never spawn as a baby)
> * CanPickUpLoot: 0
> * Tags:["`lineage`","`type`"]

> Set the following for all mobs without equipment in their respective slots:
> * HandItems: [{}]
> * ArmorItems: [{}]
> * HandDropChances: []
> * ArmorDropChances: []

> Complete the finishing touches:
> * Give all mobs a unique item or block in their hand, off-hand, or helmet slot to allow players to differentiate them from normal mobs.
> * Enchant all mob equipment with Curse of Vanishing to prevent drops outside of assigned loot tables.
3. [Add](https://github.com/Bam6561/AethelDatapack/tree/main/data/aethel_mob/functions) the command to the `aethel_mob` namespace.