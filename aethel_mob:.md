## Abstract 
`aethel_mob` contains all relevant data regarding spawning and grouping classifications of mobs.

**Function Structure:** `aethel_mob:entity/lineage/type/level`

**Entity Type Structure:** `aethel_mob:tags/entity_type/type`

For more details regarding a mob or entity types, view the [documentation](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_mob/documentation.json).

## Entities

### Skeleton
Lineages
* Bon 
> head, dead, kers, guard, king
* Rattle 
> marksman, sharpshooter, sniper, deadshot

| Tier | Type |
|:-----|:-----|
| T1 | Bonhead |
| T2 | Bondead, Rattle Marksman |
| T3 | Bonkers, Rattle Sharpshooter |
| T4 | Bonguard, Rattle Sniper |
| T5 | Bonking, Rattle Deadshot |

### Zombie
Lineages
* Standard 
> mule, bearer, captain, major
* Rot 
> ghoul, fiend, haunt, hound, raven

| Tier | Type |
|:-----|:-----|
| T1 | Standard Mule, Rotghoul |
| T2 | Standard Bearer, Rotfiend |
| T3 | Standard Captain, Rothaunt |
| T4 | Standard Major, Rothound |
| T5 | Rotraven |

## Contributions

### Mob

1. [Document](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_mob/documentation.json) the details.
> * Refer to the `entity` template as a guide.
> * Exclude unused descriptors.
> * Exclude Curse of Vanishing from documentation.

2. [Generate](https://www.gamergeeks.net/apps/minecraft/mob-generator) the `/summon` command.
> Attributes and properties for all mobs:
> * Follow Range: 32
> * IsBaby: 0
> * CanPickUpLoot: 0
> * Tags:["`lineage`","`type`"]

> Values for all mobs without equipment in corresponding slots:
> * HandItems: [{}]
> * ArmorItems: [{}]
> * HandDropChances: []
> * ArmorDropChances: []

> Finishing touches:
> * Give the mob a unique item or block in their hand, off-hand, or helmet slot.
> * Enchant all the mob's equipment with Curse of Vanishing.

3. [Add](https://github.com/Bam6561/AethelDataPack/tree/main/data/aethel_mob/functions) the `/summon` command.

### Entity Types

1. [Document](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_mob/documentation.json) the details.
> * Refer to the `entity_types` template as a guide.

2. [Generate](https://misode.github.io/tags/entity-type/) a list of included entities.
> * Exclude boss entities (elder guardians, wardens, withers, ender dragons).

2. [Add](https://github.com/Bam6561/AethelDataPack/tree/main/data/aethel_mob/tags/entity_types) the list.