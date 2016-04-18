 <!-- TODO: organize this into a table or something -->
# Command Documentation

Below is a list of commands built into TTT as well as their descriptions.

[Square brackets] represent required arguments, and {curly braces} represent optional arguments.

---

### Arena-Related
| Command | Description | Arguments |
| --- | --- | --- |
| join | Adds player to a specified TTT round. | **[arena name]** -- The name of the arena to join. |
| leave | Removes player from their current round. | None. |
| carena | Initiates the arena creation wizard. | None. |
| import | Imports a TTT map from a specified folder in the server's root directory. | **[world name]** -- The folder containing the world to be imported. |
| rarena | Removes the given arena from TTT's registry. | **[arena name]** -- The name of the arena to remove. |
| listarenas | Lists available arenas. | None. |
| addspawn | Adds the sender's or a specified location as a spawn to a specified arena. | **[arena name]** -- The arena to add a spawn point to.<br>**{[x] [y] [z]}** -- The location of the new spawn point (coordinates only, world is inferred from the arena data). If this is omitted, the player's current location will be used instead. |
| removespawn | Removes the sender's or a specified location or an index as a spawn from the specified arena. | **[arena name]** -- The arena to remove a spawn point from.<br>**{index}** -- The internal index of the point to remove. If this is omitted, the plugin will attempt to remove the spawn point at the player's current location if it exists. |
| listspawns | Lists the spawn points of a given arena. | **[arena name]** -- The name of the arena to list the spawn points of. |

### Round-Related
| Command | Description | Arguments |
| --- | --- | --- |
| /ttt prepare [arena name] | Forces a round to enter its preparation stage. | The name of the arena to set the stage of. |
| /ttt start [arena name] | Forces a round to enter its playing stage. | The name of the arena to set the stage of. |
| /ttt end [arena name] | Ends a round. | The arena to end the round of. |
| /ttt forceend [arena name] | Forces a round to end immediately, skipping its round-end period. | The arena to end the round of. |
| /ttt roles [arena name] | Lists the roles of all players in a given arena. | The arena to list the roles of. |

### Player-Related
| Command | Description | Arguments |
| --- | --- | --- |
| /ttt role [player name] | Displays the role of a player. | The name of the player. |
| /ttt kick [player name] | Kicks a player from their current round. | The name of the player to kick. |
| /ttt ban [player name] | Bans a player from joining TTT rounds. | The name of the player to ban. |
| /ttt pardon [player name] | Unbans a player from joining TTT rounds. | The name of the player to unban. |
| /ttt slay [player name] | Slays a player within their round. | The name of the player to slay. |
| /ttt respawn [player name] | Respawns a player within their round. | The name of the player to respawn. |

### Miscellaneous
| Command | Description | Arguments |
| --- | --- | --- |
| /ttt help | Displays commands available to the sender along with their description and usage. | None. |
| /ttt help {command} | Displays description and usage for a given command. | None. |
