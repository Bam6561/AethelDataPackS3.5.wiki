<a name="top"></a>

<p align="center"><a href="https://github.com/Bam6561/AethelDataPack/wiki/"> Home </a></p>

<!-- TABLE OF CONTENTS -->
<details open>
  <summary><b> Table of Contents </b></summary>
  <ol>
    <li><a href="#abstract"> Abstract </a></li>
    <li><a href="#events"> Events </a></li>
    <li><a href="#contributing"> Contributing </a></li>
  </ol>
</details>

<!-- ABSTRACT -->
## Abstract
`aethel_event` contains all relevant data regarding event gameplay and loadouts. The namespace is only used in Aethel's events world.

**Function Structure:** `aethel_event:event/map/function_category/function`

**Predicate Structure:** `aethel_event:event/map/predicate_category/predicate`

For more details regarding an event, view the [documentation](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_event/documentation.json).

<p align="right"><a href="#top"> Back to Top </a></p>

<!-- EVENTS -->
## Events
| Name | Type | Description | Maps |
|:-----|:-----|:------------|:-----|
| Capture The Queen | Minigame | Players must deliver their opponent's banner to their team's spawn to score a point. | Vulture Valley |
| Creeperball | Minigame | Opposing teams must send a no-gravity creeper into their opponent's net to score a point. | Stadium |
| Deathmatch | Minigame | Players use kits to fight each other. Last one standing wins. | Nylium Hills |
| Hide and Seek | Minigame | Hiders evade Seekers for as long as possible. | Headwater, PekoVille, Wyrmtooth |
| King of The Hill | Minigame | Opposing teams must capture points on the map. | Frostbite |
| Parkour | Minigame | Players jump block to block to achieve the fastest times on the course. | Elements |

<p align="right"><a href="#top"> Back to Top </a></p>

<!-- CONTRIBUTING -->
## Contributing

### Event
1. [Document](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_event/documentation.json) the details.
> * Refer to the `event` template as a guide.
> * Exclude Curse of Vanishing from documentation.
> * Add the new entry to this wiki page.

2. [Generate](https://www.gamergeeks.net/apps/minecraft/give-command-generator) `/give` commands for loadouts.
> * Enchant all loadouts with Curse of Vanishing.
> * If necessary, convert `/give` to `/item replace` commands.

3. Create [functions](https://minecraft.fandom.com/wiki/Commands#List_and_summary_of_commands) and [predicates](https://misode.github.io/predicate/) for functionality.
> General:
> * Make sure all file paths are self-explanatory.

> Functions:
> * Use folders to classify different function types.
>   * `buttons` Physical controls
>   * `game` Gameplay features
>   * `operator` Event-related operator commands
> * Generic functions should be under the main folder and can include:
>   * `enter` Entrance procedures
>   * `event_zone_effects` Participant effects
>   * `play` Unified gameplay features

> Inside Functions:
> * Arrange related commands into groups.
> * Explain the logic with comments.

4. Add the [functions](https://github.com/Bam6561/AethelDataPack/tree/main/data/aethel_event/functions) and [predicates](https://github.com/Bam6561/AethelDataPack/tree/main/data/aethel_event/predicates).

<p align="right"><a href="#top"> Back to Top </a></p>

<p align="center"><a href="https://github.com/Bam6561/AethelDataPack/wiki/"> Home </a></p>