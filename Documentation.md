<h2> Mob Creation </h2>

1. [Document](https://github.com/Bam6561/AethelDatapack/blob/main/aethelMobs.json) details on the mob.
> * Use the `entity` template in the .json file as a reference. 
> * Unused descriptors should be excluded. 
> * Curse of Vanishing does not need to be documented regarding mob equipment.
> * Note that Hard difficulty affects mobs' base damage attribute by x1.5.
2. [Generate](https://www.gamergeeks.net/apps/minecraft/mob-generator) a summon command for the mob.
> Set the following attributes for all mobs:
> * Follow Range: 32

> Set the following properties for all mobs:
> * IsBaby: 0 (if the mob has a baby variant and should never spawn as a baby)
> * CanPickUpLoot: 0
> * Tags:["`group`", "`entity`","`type`"] (`group` examples: human, undead, elemental)

> Set the following for all mobs without equipment in their respective slots:
> * HandItems: [{}]
> * ArmorItems: [{}]
> * HandDropChances: []
> * ArmorDropChances: []

> Complete the finishing touches:
> * Give all mobs a unique item or block in their hand, off-hand, or helmet slot to allow players to differentiate them from normal mobs.
> * Enchant all mobs' equipment with curse of vanishing to prevent extra items from dropping outside of their predefined loot tables.
3. [Add](https://github.com/Bam6561/AethelDatapack/tree/main/data/aethel_summon/functions) the command to the `aethel_summons` namespace.