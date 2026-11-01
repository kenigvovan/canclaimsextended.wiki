# Plot Types

Every plot has a type. Some types unlock features such as respawn, summoning and the prison.

## Types

| Type | Purpose | Set cost* | Daily upkeep per unit* |
|---|---|---|---|
| `default` | Ordinary plot: houses, storage, anything. | 0 | 0.25 |
| `farm` | Fields. On some servers crops grow only here. | 6 | 0.4 |
| `orchard` | Fruit trees. On some servers fruit grows only here. | 6 | 0.4 |
| `temple` | Holds temple blocks, the citizens' respawn points. See [[Temple and Respawn\|Temple-and-Respawn]]. | 5 | 0.5 |
| `summon` | Holds summon points. See [[Summon]]. | 7 | 0.5 |
| `prison` | Holds prison cells. See [[Prison]]. | 3 | 0.5 |
| `shop` | Trading. Servers may allow some blocks (shop counters, registers) only on shop plots. | 6 | 0.4 |

\* Server defaults. `/plot types` shows the real prices on your server. One unit is 1024 blocks of volume, rounded up.

## Changing the type

`/plot set type <type>`, then `/agree`. The city pays the set cost once. After that, the plot's daily upkeep follows its type.

Who may change the type: the mayor, or a citizen with the "manage all city plots" right. The plot owner alone cannot.

Notes:
- The server can disable some types. `temple` disappears when temple respawn is off.
- The number of summon plots depends on the city level.
- When a plot stops being a `temple`, its respawn point is removed.
- When a plot stops being a `prison`, all its prisoners are released and its cells are removed.

## Farms and orchards

The server can turn on two restrictions:
- **Crops only on farms.** Crops planted outside a `farm` plot do not grow, and you get a warning.
- **Fruit only in orchards.** Fruit trees outside an `orchard` plot still blossom but bear no fruit. You get a warning when you plant one.

A farm plot counts if it covers the farmland block or the block above it.

## Blocks limited to plot types

Admins can allow some blocks only on certain plot types, for example a shop register only on `shop` plots. Placing such a block elsewhere gives an error. Creative mode is not limited.

## See also
- [[Plots]]
- [[Money and Taxes|Money-and-Taxes]]
