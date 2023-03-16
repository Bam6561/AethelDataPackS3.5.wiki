## General

When contributing additional files and folders to the project, please adhere to the following practices:
> * Files and folders should all be snake-cased (letters in lowercase, using an underscore as a word separator).
> * Tags and IDs for entities or items should be pascal-cased (first letter of every word capitalized, with no spaces).

## aethel_event:

### Event

1. [Document](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_event/documentation.json) details on the event.
> * Use the `event` template in the .json file as a reference.
> * Curse of Vanishing does not need to be documented.

2. [Generate](https://www.gamergeeks.net/apps/minecraft/give-command-generator) give commands for the items in each loadout for the event.
> * Enchant all items with Curse of Vanishing to prevent unintended drops upon death.
> * If necessary, convert the give commands into item replace commands to quickly equip players.

3. Create functions and [predicates](https://misode.github.io/predicate/) for the event's functionality.
> * Ensure all functions and predicates are as self-commentating as possible through their file path and name.

4. Add the [functions](https://github.com/Bam6561/AethelDataPack/tree/main/data/aethel_event/functions) and [predicates](https://github.com/Bam6561/AethelDataPack/tree/main/data/aethel_event/predicates) to `aethel_event/functions` and `aethel_event/predicates`.

## aethel_mob:

### Mob

1. [Document](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_mob/documentation.json) details on the mob.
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

3. [Add](https://github.com/Bam6561/AethelDataPack/tree/main/data/aethel_mob/functions) the summon command to `aethel_mob/functions`.

### Mob Group

1. [Generate](https://misode.github.io/tags/entity-type/) a list of entities belonging to the group.
> * Exclude boss entities (elder guardians, wardens, withers, ender dragons) from any groups.

2. [Add](https://github.com/Bam6561/AethelDataPack/tree/main/data/aethel_mob/tags/entity_types) the group to `aethel_mob/tags/entity_types`.