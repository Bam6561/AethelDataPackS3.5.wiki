## General

### Guidelines
* Name all files and folders in snake case (lowercase letters with an underscore serving as a word separator).
* Name all tags and IDs in pascal case (first letter of every word capitalized, with no spaces).

## aethel_event:

### Event

1. [Document](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_event/documentation.json) the details.
> * Refer to the `event` template as a guide.
> * Exclude Curse of Vanishing from documentation.

2. [Generate](https://www.gamergeeks.net/apps/minecraft/give-command-generator) `/give` commands for loadouts.
> * Enchant all loadouts with Curse of Vanishing.
> * If necessary, convert `/give` to `/item replace` commands.

3. Create functions and [predicates](https://misode.github.io/predicate/) for functionality.
> General:
> * Make sure all file paths are self-explanatory.

> Functions:
> * Use folders to classify different function types.
>   * `buttons` Physical controls players can interact with
>   * `game` Gameplay features
>   * `operator` Functions not in command blocks operators can run
> * Generic functions should not be in folders and can include:
>   * `enter`: What happens when someone enters the event
>   * `event_zone_effects`: Effects given to all event participants
>   * `play`: Component unifying all gameplay features

> Inside Functions:
> * Arrange related commands into groups.
> * Explain the logic with comments.

4. Add the [functions](https://github.com/Bam6561/AethelDataPack/tree/main/data/aethel_event/functions) and [predicates](https://github.com/Bam6561/AethelDataPack/tree/main/data/aethel_event/predicates).

## aethel_mob:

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