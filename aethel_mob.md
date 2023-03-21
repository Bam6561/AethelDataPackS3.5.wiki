<a name="top"></a>

<p align="center"><a href="https://github.com/Bam6561/AethelDataPack/wiki/"> Home </a></p>

<!-- TABLE OF CONTENTS -->
<details open>
  <summary><b> Table of Contents </b></summary>
  <ol>
    <li><a href="#abstract"> Abstract </a></li>
    <li><a href="#entities"> Entities </a></li>
    <details>
      <summary> Details </summary>
        <ul>
          <li><a href="#skeleton"> Skeleton </a></li>
          <li><a href="#zombie"> Zombie </a></li>
        </ul>
    </details>
    <li><a href="#entity-types"> Entity Types </a></li>
    <li><a href="#contributing"> Contributing </a></li>
    <details>
      <summary> Details </summary>
        <ul>
          <li><a href="#mob"> Mob </a></li>
          <li><a href="#entity-types-1"> Entity Types </a></li>
        </ul>
    </details>
  </ol>
</details>

<!-- ABSTRACT -->
## Abstract 
`aethel_mob` contains all relevant data regarding mobs' spawning, functionality, and grouping.

**Function Structure:** `aethel_mob:entity/lineage/type/level`

**Entity Type Structure:** `aethel_mob:tags/entity_type/type`

For more details regarding a mob or entity type, view the [documentation](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_mob/documentation.json).

<p align="right"><a href="#top"> Back to Top </a></p>

<!-- ENTITIES -->
## Entities
**Glossary**
* `Lineage` Promotion tree
* `Tier` Threat level
* `Level` Tier division

<p align="right"><a href="#top"> Back to Top </a></p>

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

<p align="right"><a href="#top"> Back to Top </a></p>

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

<p align="right"><a href="#top"> Back to Top </a></p>

<!-- ENTITY TYPES -->
## Entity Types
| Entity Type | Entities |
|:------------|:---------|
| Arthropods | Bee, Cave Spider, Endermite, Spider, Silverfish |
| End Hostiles | Enderman, Endermite, Shulker |
| Hostiles | Blaze, Cave Spider, Creeper, Drowned, enderman, Endermite, Evoker, Ghast, Guardian, Hoglin, Husk, Magma Cube, Phantom, Piglin, Piglin Brute, Pillager, Ravager, Shulker, Silverfish, Skeleton, Slime, Spider, Stray, Vex, Vindicator, Witch, Wither Skeleton, Zoglin, Zombie, Zombie VIllager, Zombified Piglin |
| Nether Hostiles | Blaze, Ghast, Hoglin, Magma Cube, Piglin, Piglin Brute, Wither Skeleton, Zoglin, Zombified Piglin |
| Overworld Hostiles | Cave Spider, Creeper, Drowned, Evoker, Guardian, Husk, Phantom, Pillager, Ravager, Silverfish, Skeleton, Slime, Stray, Vex, Vindicator, Witch, Zombie, Zombie Villager |
| Piglins | Piglin, Piglin Brute, Zombified Piglin |
| Undead | Drowned, Husk, Phantom, Skeleton, Skeleton Horse, Stray, Wither, Wither Skeleton, Zoglin, Zombie, Zombie Horse, Zombie Villager, Zombified Piglin |

<p align="right"><a href="#top"> Back to Top </a></p>

<!-- CONTRIBUTING -->
## Contributing

### Mob
1. [Document](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_mob/documentation.json) the details.
> * Refer to the `entity` template as a guide.
> * Exclude unused descriptors.
> * Exclude Curse of Vanishing from documentation.
> * Add the new entry to this wiki page.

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

<p align="right"><a href="#top"> Back to Top </a></p>

### Entity Types

1. [Document](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_mob/documentation.json) the details.
> * Refer to the `entity_types` template as a guide.
> * Add the new entry to this wiki page.

2. [Generate](https://misode.github.io/tags/entity-type/) a list of included entities.
> * Exclude boss entities (elder guardians, wardens, withers, ender dragons).

3. [Add](https://github.com/Bam6561/AethelDataPack/tree/main/data/aethel_mob/tags/entity_types) the list.

<p align="right"><a href="#top"> Back to Top </a></p>

<p align="center"><a href="https://github.com/Bam6561/AethelDataPack/wiki/"> Home </a></p>