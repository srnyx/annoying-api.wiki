# Table of contents

- [Entity Selectors](#entity-selectors-)

# Entity Selectors [↑](#table-of-contents)

"Anything" = player, console, command block, etc.

"Anything with location data" 

The default prefix is `!`, but this may differ by plugin!

| Selector | [Type](#types) | Targets | Usable By |
|:-|:-|:-|:-|
| `!all_players` | `players` | All online AND offline players (anyone that has joined the server) | Anything <sup>[[1]](#def-1)</sup> |
| `!online` | `players` | All online players | Anything <sup>[[1]](#def-1)</sup> |
| `!offline` | `players` | All offline players | Anything <sup>[[1]](#def-1)</sup> |
| `!self` | `player` | Player who ran the command | Player |
| `!nearest_player` <sup>[[2]](#def-2)</sup> | `player` | Closest player (excluding self) | Anything with location data <sup>[[3]](#def-3)</sup> |
| `!random_player` | `player` | A random player on the server | Anything <sup>[[1]](#def-1)</sup> |
| `!entities` | `entities` | All entities (including players) | Anything <sup>[[1]](#def-1)</sup> |
| `!nearest_entity` <sup>[[2]](#def-2)</sup> | `entity` | Closest entity (including players, excluding self) | Anything with location data <sup>[[3]](#def-3)</sup> |
| `!random_entity` <sup>[[4]](#def-4)</sup> | `entity` | A random entity on the server (including players) | Anything <sup>[[1]](#def-1)</sup> |

<a name="def-1"></a> <sub>**[1]** Console/terminal, players, entities, command blocks, etc.</sub>

<a name="def-2"></a> <sub>**[2]** These ignore the player that ran the command, else it would always just run it for themselves.</sub>

<a name="def-3"></a> <sub>**[3]** Players, entities, command blocks, etc.</sub>

<a name="def-4"></a> <sub>**[4]** If ran by console, it will only consider the primary world of the server. This can be changed to consider all worlds [if requested](https://github.com/srnyx/annoying-api/issues/new/choose).</sub>

## Types

| Type| Description |
|:-|:-|
| `players` | The command is given a list of multiple players. The command's action is ran for each player. |
| `player` | The command is given a single player. The command's action is ran for that single player. |
| `entities` | The command is given a list of multiple entities (players + mobs). The command's action is ran for each entity. |
| `entity` | The command is given a single entity (player or mob). The command's action is ran for that single entity. |

A plugin's wiki will tell you which types are accepted by each argument (ex: `<selector: players>`). Or, you can just use context to know what is accepted (e.g. you know that a command that sets a player's prefix is not going to work on entities).