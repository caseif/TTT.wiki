<!-- TODO: organize this into a table or something -->
# Command Documentation

Below is a list of commands built into TTT as well as their descriptions.

[Square brackets] represent required arguments, and {curly braces} represent optional arguments.

---

### Arena-Related

#### /ttt join [arena name]

**Description:** Adds player to a specified TTT round.  
**Arguments:** The name of the arena to join.

#### /ttt leave

**Description:** Removes player from their current round.  
**Arguments:** None.

#### /ttt carena

**Description:** Initiates the arena creation wizard.  
**Arguments:** None.

#### /ttt import [world name]

**Description:** Imports a TTT map from a specified folder in the server's root directory.  
**Arguments:** The folder containing the world to be imported.

#### /ttt rarena [arena name]

**Description:** Removes the given arena from TTT's registry.  
**Arguments:** The name of the arena to remove.

#### /ttt listarenas

**Description:** Lists available arenas.  
**Arguments:** None.

#### /ttt addspawn [arena name] {[x] [y] [z]}

**Description:** Adds the sender's or a specified location as a spawn to a specified arena.  
**Arguments:** The arena to add a spawn point to, and optionally, the location (coordinates only, world is inferred from the arena data). If the last three arguments are omitted, the player's current location will be used instead.

#### /ttt removespawn [arena name] {index}

**Description:** Removes the sender's or a specified location or an index as a spawn from the specified arena.  
**Arguments:** The arena to remove a spawn point from, and optionally, the internal index of the point to remove. If the last argument is omitted, the plugin will attempt to remove the spawn point at the player's current location if it exists.

#### /ttt listspawns [arena name]

**Description:** Lists the spawn points of a given arena.  
**Arguments:** The name of the arena to list the spawn points of.

---

### Round-Related

#### /ttt prepare [arena name]

**Description:** Forces a round to enter its preparation stage.  
**Arguments:** The name of the arena to set the stage of.

#### /ttt start [arena name]

**Description:** Forces a round to enter its playing stage.  
**Arguments:** The name of the arena to set the stage of.

#### /ttt end [arena name]

**Description:** Ends a round.  
**Arguments:** The arena to end the round of.

#### /ttt forceend [arena name]

**Description:** Forces a round to end immediately, skipping its round-end period.  
**Arguments:** The arena to end the round of.

#### /ttt roles [arena name]

**Description:** Lists the roles of all players in a given arena.  
**Arguments:** The arena to list the roles of.

### Player-Related

#### /ttt role [player name]

**Description:** Displays the role of a player.  
**Arguments:** The name of the player.

#### /ttt kick [player name]

**Description:** Kicks a player from their current round.  
**Arguments:** The name of the player to kick.

#### /ttt ban [player name]

**Description:** Bans a player from joining TTT rounds.  
**Arguments:** The name of the player to ban.

#### /ttt pardon [player name]

**Description:** Unbans a player from joining TTT rounds.  
**Arguments:** The name of the player to unban.

#### /ttt slay [player name]

**Description:** Slays a player within their round.  
**Arguments:** The name of the player to slay.

#### /ttt respawn [player name]

**Description:** Respawns a player within their round.  
**Arguments:** The name of the player to respawn.

---

### Miscellaneous

#### /ttt help

**Description:** Displays commands available to the sender along with their description and usage.  
**Arguments:** None.

#### /ttt help {command}

**Description:** Displays description and usage for a given command.  
**Arguments:** None.
