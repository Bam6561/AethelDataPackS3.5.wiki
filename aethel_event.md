<a name="top"></a>

<p align="center"><a href="https://github.com/Bam6561/AethelDataPack/wiki/"> Home </a></p>

<!-- TABLE OF CONTENTS -->
<details open>
  <summary><b> Table of Contents </b></summary>
  <ol>
    <li><a href="#abstract"> Abstract </a></li>
    <details>
      <summary> Details </summary>
        <ul>
          <li><a href="#minigame"> Minigame </a></li>
        </ul>
    </details>
    <li><a href="#events"> Events </a></li>
    <details>
      <summary> Details </summary>
        <ul>
          <li><a href="#minigames"> Minigames </a></li>
        </ul>
    </details>
    <li><a href="#contributing"> Contributing </a></li>
  </ol>
</details>

<!-- ABSTRACT -->
## Abstract
`aethel_event` contains all relevant data regarding event gameplay and loadouts. The namespace is only used in Aethel's events world.

### Minigame 

* Function Structure: `aethel_event:minigame/type/map/function_category/function`

* Predicate Structure: `aethel_event:minigame/type/map/predicate_category/predicate`

For more details regarding an event, view the [documentation](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_event/documentation.yaml).

<p align="right"><a href="#top"> Back to Top </a></p>

<!-- EVENTS -->
## Events

### Minigames
| Type | Description | Maps |
|:-----|:------------|:-----|
| Capture The Queen | Deliver the opposing team’s banner to your team’s banner spawn to score points. | Vulture Valley |
| Creeperball | Kick the creeper into the opposing team’s net to score points. | Stadium |
| Deathmatch | Last one standing in the arena wins. | Nylium Hills |
| Hide and Seek | Evade the Seekers. Find the Hiders. | Headwater, PekoVille, Wyrmtooth |
| King of the Hill | Control beacons as a team to score points. | Frostbite |
| Parkour | Achieve the fastest time possible on the course. | Elements |

<p align="right"><a href="#top"> Back to Top </a></p>

<!-- CONTRIBUTING -->
## Contributing

### Minigame
1. [Document](https://github.com/Bam6561/AethelDataPack/blob/main/data/aethel_event/documentation.yaml) the details.
> * Refer to the `minigame` template as a guide.
> * Exclude Curse of Vanishing and Curse of Binding from documentation.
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