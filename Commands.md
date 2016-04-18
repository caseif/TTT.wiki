# Command Documentation (TTT v0.10)

Below is a list of commands built into TTT as well as their descriptions.

[Square brackets] represent required arguments, and {curly braces} represent optional arguments.

All commands are executed by running `/ttt [command] {arguments}`.

---

### Arena-Related
| Command | Description | Arguments |
| --- | --- | --- | --- |
| join | Adds player to a specified TTT round. | **[arena]** &mdash; The name of the arena to join. |
| leave | Removes player from their current round. | None. |
| createarena | Initiates the arena creation wizard. | None. |
| import | Imports a TTT map from a specified folder in the server's root directory. | **[world]** &mdash; The folder containing the world to be imported. |
| removearena | Removes the given arena from TTT's registry. | **[arena]** &mdash; The name of the arena to remove. |
| listarenas | Lists available arenas. | None. |
| addspawn | Adds the sender's or a specified location as a spawn to a specified arena. | **[arena]** &mdash; The arena to add a spawn point to.<br>**{[x] [y] [z]}** &mdash; The location of the new spawn point (coordinates only, world is inferred from the arena data). If this is omitted, the player's current location will be used instead. |
| removespawn | Removes the sender's or a specified location or an index as a spawn from the specified arena. | **[arena]** &mdash; The arena to remove a spawn point from.<br>**{index}** &mdash; The internal index of the point to remove. If this is omitted, the plugin will attempt to remove the spawn point at the player's current location if it exists. |
| listspawns | Lists the spawn points of a given arena. | **[arena]** &mdash; The name of the arena to list the spawn points of. |

### Round-Related
| Command | Description | Arguments |
| --- | --- | --- |
| prepare | Forces a round to enter its preparation stage. | **[arena]** &mdash; The name of the arena to set the stage of. |
| start | Forces a round to enter its playing stage. | **[arena]** &mdash; The name of the arena to set the stage of. |
| end | Ends a round. | **[arena]** &mdash; The arena to end the round of. |
| forceend | Forces a round to end immediately, skipping its round-end period. | **[arena]** &mdash; The arena to end the round in. |
| roles | Lists the roles of all players in a given arena. | **[arena]** &mdash; The arena to list the roles of. |

### Player-Related
| Command | Description | Arguments |
| --- | --- | --- |
| role | Displays the role of a player. | **[player]** &mdash; The name of the player to display the role of. |
| kick | Kicks a player from their current round. |  **[player]** &mdash; The name of the player to kick. |
| ban | Bans a player from joining TTT rounds. |  **[player]** &mdash; The name of the player to ban. |
| pardon | Unbans a player from joining TTT rounds. |  **[player]** &mdash; The name of the player to unban. |
| slay | Slays a player within their round. |  **[player]** &mdash; The name of the player to slay. |
| respawn | Respawns a player within their round. |  **[player]** &mdash; The name of the player to respawn. |

### Miscellaneous
| Command | Description | Arguments |
| --- | --- | --- |
| help | Displays description and usage for a given command, or all commands if no arguments are provided. | **{command}** &mdash; The command to display the description and usage of. |
