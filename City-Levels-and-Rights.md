# City Levels and Rights

Two files control what cities and players may do: the **levels** file (limits by city size) and the **permissions** file (command rights of everyone and of mayors).

## City levels

`canclaimsextended_city_levels.json` maps a citizen count to the limits a city of that size gets. A city uses the highest level its citizen count reaches.

```json
{
  "1": { "AmountOfPlots": 4, "MaxVolume": 32768, "SummonPoints": 0, "MaxChunks": 2, "MaxExtraChunks": 0 },
  "4": { "AmountOfPlots": 16, "MaxVolume": 196608, "SummonPoints": 1, "MaxChunks": 9, "MaxExtraChunks": 2 }
}
```

The mod writes the defaults on first start. If the file is broken, defaults are used and the file is left untouched.

| Field (`/cadmin level set` name) | Meaning |
|---|---|
| `plots` | Number of plots. |
| `volume` | Total volume of all plots, in blocks. |
| `summon` | Summon points (summon plots). |
| `chunks` | Territory chunks, outposts included. |
| `extra` | Chunks that may be bought above `chunks`. |
| `citizens` | The threshold itself; setting it moves the level. |

Defaults:

| Citizens | Plots | Volume | Summon | Chunks | Extra |
|---|---|---|---|---|---|
| 1 | 4 | 32 768 | 0 | 2 | 0 |
| 2 | 8 | 65 536 | 0 | 4 | 1 |
| 3 | 12 | 131 072 | 0 | 6 | 1 |
| 4 | 16 | 196 608 | 1 | 9 | 2 |
| 8 | 24 | 393 216 | 1 | 16 | 4 |
| 16 | 32 | 786 432 | 1 | 30 | 6 |
| 30 | 48 | 1 572 864 | 2 | 50 | 10 |

### Editing in game

```
/cadmin level list
/cadmin level add 50                ← new level at 50 citizens, copied from the current one
/cadmin level set 50 chunks 80
/cadmin level remove 50
```

Changes are saved to the file immediately. The **City levels (admin)** tab does the same.

### Per-city bonuses

`/cadmin city bonuschunks <city> <n>` and `/cadmin city bonusplots <city> <n>` add chunks or plots to one city on top of its level. **Technical** cities have no limits at all.

## Command rights: the permissions file

`canclaimsextended_permissions.json` has two groups:

| Group | Who gets it | Default contents |
|---|---|---|
| `DEFAULT` | every player | `CITY_HERE`, `CITY_INFO`, `PLOT_CLAIM`, `PLOT_UNCLAIM`, `PLOT_SET_FS`, `PLOT_SET_NFS` |
| `MAYOR` | each city's mayor | all city rights |

A player's rights = `DEFAULT` + `MAYOR` (if mayor) + the rights of their [[Ranks]].

Notes:
- **Edit and reload.** After editing, run `/cadmin reload`. Online players get the new rights at once.
- **Missing groups** are filled in from the defaults. Groups you edited stay as you wrote them.
- **Old right names** are translated automatically. The original file is kept as `.bak`, and unknown names are dropped with a log warning.

Example: let every player see other cities' ranks.

```json
"DEFAULT": [ "CITY_HERE", "CITY_INFO", "PLOT_CLAIM", "PLOT_UNCLAIM", "PLOT_SET_FS", "PLOT_SET_NFS", "CITY_SEE_CITY_RANKS" ]
```

## Rights ranks may carry

`AVAILABLE_CITY_PERMISSIONS` in the main config lists the rights a mayor may put into a rank. Remove a right from it to keep it mayor-only:
- existing ranks with that right stop granting it;
- `/city rank addperm` refuses it.

The full list with descriptions is on [[Ranks]].

## See also
- [[Ranks]]
- [[Config Reference|Config-Reference]]
