## 🛑 **PLEASE NOTE: SPOILER WARNING**

| This article contains spoilers. Looking at the wiki is not needed to play the mod. All mechanics are explained in lore books that can be found throughout the world. |
| --- |
***

# /artifacts

The artifacts command can be used for debugging and to cheat artifacts. The subcommands are the following:

| Command | Possible Targets | Description |
| --- | --- | --- |
| `/artifacts get <targets>` | Player Entities | The command will print the current artifacts for all targets. The result will be broadcast to all players. The artifact levels are color-coded. Orange is the highest possible artifact level. |
| `/artifacts give <targets>` | Player Entities | The command will spawn barrels with all artifacts on the player's position. These barrels will stack upwards to fit all artifacts.<br />**Please be advised that blocks on the player's position will be overwritten by the barrels!** |
| `/artifacts spawn <entity>` | `vexboss` | The command will summon the specified mod entity on the position of the execution source. |
| `/artifacts profiler [state]` | `on` or `off` | The command toggle / set the profiler output. The profiler output includes average tick times over a hard-coded interval of time. The tick time only includes Artifact and strain calculations. Mixin times and the impact of mod entities are not included. |

Permission level 2 is required for the artifacts command.