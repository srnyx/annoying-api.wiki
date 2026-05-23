# Table of contents

- **[Entity Selectors](#entity-selectors-)**
  - [Types](#types)

# Entity Selectors [↑](#table-of-contents)

The default prefix is `!`, but this may differ by plugin!

| Selector | [Type](#types) | Targets | Usable By |
|:-|:-|:-|:-|
| `!all_players` | `players` | All online AND offline players (anyone that has joined the server) | Anything <sup>[[1]](#def-1)</sup> |
| `!online` | `players` | All online players | Anything <sup>[[1]](#def-1)</sup> |
| `!offline` | `players` | All offline players | Anything <sup>[[1]](#def-1)</sup> |
| `!self` | `player` | Player who ran the command | Player |
| `!nearest_player` | `player` | Closest player (excluding self) | Anything with a location <sup>[[2]](#def-2)</sup> |
| `!random_player` | `player` | A random player on the server | Anything <sup>[[1]](#def-1)</sup> |
| `!entities` | `entities` | All entities (including players) | Anything <sup>[[1]](#def-1)</sup> |
| `!nearest_entity` | `entity` | Closest entity (including players, excluding self) | Anything with a location <sup>[[2]](#def-2)</sup> |
| `!random_entity` | `entity` | A random entity on the server (including players) | Anything <sup>[[1]](#def-1)</sup> <sup>[[3]](#def-3)</sup> |

<a name="def-1"></a> <sub>**[1]** Console/terminal, players, entities, command blocks, etc.</sub>

<a name="def-2"></a> <sub>**[2]** Players, entities, command blocks, etc.</sub>

<a name="def-3"></a> <sub>**[3]** If ran by console, it will only consider the primary world of the server. This can be changed to consider all worlds [if requested](https://github.com/srnyx/annoying-api/issues/new/choose).</sub>

## Types

A plugin's wiki will tell you which types are accepted by each argument (ex: `<selector: players>`). Or, you can just use context to know what is accepted (e.g. you know that a command that sets a player's prefix is not going to work on entities).

| Type| Description |
|:-|:-|
| `players` | The command is given a list of multiple players. The command's action is ran for each player. |
| `player` | The command is given a single player. The command's action is ran for that single player. |
| `entities` | The command is given a list of multiple entities (players + mobs). The command's action is ran for each entity. |
| `entity` | The command is given a single entity (player or mob). The command's action is ran for that single entity. |