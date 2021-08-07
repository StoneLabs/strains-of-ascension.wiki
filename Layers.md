## 🛑 **PLEASE NOTE: SPOILER WARNING**

| This article contains spoilers. Looking at the wiki is not needed to play the mod. All mechanics are explained in lore books that can be found throughout the world. |
| --- |
***

### Layers overview

| Layer | Starting Height<sup>1</sup> | Δ | Mining Fatique | Weakness | Hunger | Slowness | Blindness<sup>6</sup> | Poison<sup>5</sup> | Wither | Insanity |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | *   |
| 1 | 40  |    | 1 |
| 2 | 24  | 16 | 1 | 1 |
| 3 | 8   | 16 | 1 | 1 | 1 |
| 4 | -8  | 16 | 1 | 1 | 2 | 1 |
| 5 | -24 | 16 | 1 | 2 | 3 | 1 | 1<sup>2</sup> |
| 6 | -32 | 8  | 1 | 2 | 4 | 2 | 1<sup>2</sup> |               |               | ✔️ |
| 7 | -48 | 16 | 2 | 2 | 5 | 3 | 1             | 1<sup>4</sup> |               | ✔️ |
| 8 | -59 | 11 | 2 | 2 | 6 | 3 | 1             | 2<sup>4</sup> | 1<sup>4</sup> | ✔️ |
| 9 | NETHER | | 2 | 2 | 7 | 3 | 1<sup>3</sup> | 3<sup>4</sup> | 2<sup>4</sup> | ✔️ |

<sup>1: Starting height is affected by multiple factors. See effective height formula below.</sup><br />
<sup>2: Can be cancelled by night vision potions.</sup><br />
<sup>3: Same as 2 but can be disabled by gamerules.</sup><br />
<sup>4: Effect is given by chance. See poison & wither talisman section in the artifacts page.</sup><br />
<sup>5: Poison effect also contains nausea unless disabled by gamerules. See gamerules page.</sup><br />
<sup>6: Blindness can be disabled by gamerules. See gamerules page.</sup><br />

### Effective height

The effective player height is based on the real player height with the following offsets:<br />
`effective player height = real height - local difficulty offset - lunar offset - artifact offset`

#### Effect of Local Difficulty:
Given local difficulty `d`, the effetive height will be affected as follows: `ΔH = localDifficultyEffectMultiplier * (d / 6.75)`

Since `d` is between `[0.0, 6.75]`, `localDifficultyEffectMultiplier` will effectively give the maximum increase in blocks of the boundary. See the gamerule page for the corresponding gamerule.

#### Effect of Lunar Cycle:
Given lunar time `t`, the effective height will be affected as follows: `ΔH = lunarDifficultyEffectMultiplier * (Abs((Abs(( t - (24000*4.75)) / 24000.0) % 8L) / 2 - 2) - 1)`. Effectively this means you'll want to go mining while the full moon is in zenith. See the gamerule page for the corresponding gamerule.

#### Artifact offset:
See artifacts page.