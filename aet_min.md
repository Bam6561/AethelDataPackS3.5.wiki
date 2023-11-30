<a name="top"></a>

<p align="center"><a href="https://github.com/Bam6561/Aethel_S3.5_DataPack/wiki/"> Home </a></p>

<!-- TABLE OF CONTENTS -->
<details open>
  <summary><b> Table of Contents </b></summary>
  <ol>
    <li><a href="#abstract"> Abstract </a></li>
    - <a href="#minigame"> Minigame </a>
    <li><a href="#minigames"> Minigames </a></li>
    <li><a href="#contributing"> Contributing </a></li>
    - <a href="#minigame-1"> Minigame </a>
  </ol>
</details>

<!-- ABSTRACT -->
## Abstract
`aet_min` contains all relevant data regarding minigame gameplay. The namespace is only used in Aethel S3.5's events world.

### Minigame 

* Function Structure: `aet_min/minigame/map/category/function`

* Predicate Structure: `aet_min/minigame/map/category/predicate`

For more details regarding an event, view the [documentation](https://github.com/Bam6561/Aethel_S3.5_DataPack/blob/main/data/%23documentation/minigames.yaml).

<p align="right"><a href="#top"> Back to Top </a></p>

<!-- Minigames -->
## Minigames
| ID | Type | Description | Maps |
|:---|:-----|:------------|:-----|
| boat_race | Boat Race | Achieve the fastest time possible on the course using a boat. | Yoshi Drift |
| cap_flag | Capture the Flag | Deliver the opposing team’s banner to your team’s banner spawn to score points. | Vulture Valley |
| cre_ball | Creeperball | Kick the creeper into the opposing team’s net to score points. | Stadium |
| dea_mat | Deathmatch | Last one standing in the arena wins. | Nylium Hills |
| hide_seek | Hide and Seek | Evade the Seekers. Find the Hiders. | Headwater, PekoVille, Wyrmtooth |
| king_hill | King of the Hill | Control beacons as a team to score points. | Frostbite |
| parkour | Parkour | Achieve the fastest time possible on the course. | Elements |

<p align="right"><a href="#top"> Back to Top </a></p>

<!-- CONTRIBUTING -->
## Contributing

### Minigame
1. [Generate](https://www.gamergeeks.net/apps/minecraft/give-command-generator) `/give` commands for kits.
> * Enchant all kits with Curse of Vanishing.
> * Convert `/give` to `/item replace` commands.

2. Create [functions](https://minecraft.fandom.com/wiki/Commands#List_and_summary_of_commands) and [predicates](https://misode.github.io/predicate/) for functionality.
> General:
> * Make sure all file paths are self-explanatory.

> Functions:
> * Use folders to classify different function types.
>   * `but` Physical controls
>   * `game` Gameplay features
> * Generic functions should be under the main folder and can include:
>   * `enter` Entrance procedures
>   * `presence` Game usage state

> Inside Functions:
> * Arrange related commands into groups.
> * Explain the logic with comments.

> Scoreboards:
> * Unless the game requires multiple scores tied to individual players, then use a single scoreboard for all its maps.
> * Use a map’s name to create ids for each scoreboard value related to it (the first letter of each of its syllables).

3. Add the [functions](https://github.com/Bam6561/Aethel_S3.5_DataPack/tree/main/data/aet_min/functions) and [predicates](https://github.com/Bam6561/Aethel_S3.5_DataPack/tree/main/data/aet_min/predicates).

4. [Document](https://github.com/Bam6561/Aethel_S3.5_DataPack/blob/main/data/%23documentation/minigames.yaml) the details.
> * Refer to the template as a guide.
> * Exclude Curse of Vanishing and Curse of Binding from documentation.
> * Add the new entry to this wiki page.

<p align="right"><a href="#top"> Back to Top </a></p>

<p align="center"><a href="https://github.com/Bam6561/Aethel_S3.5_DataPack/wiki/"> Home </a></p>