## 🛑 **PLEASE NOTE: SPOILER WARNING**

| This article contains spoilers. Looking at the wiki is not needed to play the mod. All mechanics are explained in lore books that can be found throughout the world. |
| --- |
***

It is recommended to leave most gamerules as is. The exception being `doStrainsOnAscension`, which somewhat comes down to personal preference.


| Gamerule | Description | Default |
| --- | --- | --- |
| `doStrainsOnAscension` | The mode the strains operate in.<br />False meaning that the strains will affect the player purely based on his height.<br />True meaning that the player must move upwards to get affected by the strains. | `false` |
| `doCreativeStrains` | Whether creative players are affected. |  `false` |
| `doSpectatorStrains` | Whether spectator players are affected. |  `false` |
| `doBlindnessStrain` | Whether the blindness effect will be given in the effecting layers. | `true` |
| `allowNVCancelNether` | Whether blindness effect is cancelable in the nether using NV potion. | `true` |
| `doPoisonStrain` | Whether poison strain is activated. | `true` |
| `doNauseaWithPoisonStrain` | Whether poison should include nausea. |  `true` |
| `doWitherStrain` | Whether wither strain is activated |  `true` |
| `doNetherStrains` | Whether Strains should be enabled in the nether. |  `true` |
| `showStrainIcons` | Whether the effect icon should be shown on screen (in inventory will be shown no matter what) |  `false` |
| `localDifficultyLayerImpact` | Multiplier used on the local difficulty for layer boundary height calculation. The maximum number of blocks the boundary will be moved up for given local difficulty. Zero will disable the usage of local difficulty. e.g. value of `5.0` would mean a 5 block increase in layer boundary for maximum local difficulty. | `3.0` |
| `lunarDifficultyLayerImpact` | Multiplier used on the effect of the lunar cycle on boundary layer height calculation. The maximum number of blocks in the boundary will be moved up/down for a given local lunar cycle. Zero will disable the usage of the lunar cycle. e.g. value of `5.0` would mean plus-minus 5 block variation in boundary height for a full lunar cycle. | `3.0` |
| `doDebugStrainHeight` | Whether to send regular debug information to all player's action bars. This information shows the calculation of the players current effective height in the following format:<br />`player name: real height - localDifficultyImpact - MoonPhaseImpact - ArtifactHeightImpact = Effective Height`<br />This gamerule is mostly used for debugging. | `false` |