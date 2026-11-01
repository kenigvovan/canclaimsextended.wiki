# /cadmin Commands

All admin commands. They require an admin role (see [[Admin Access|Admin-Access]]). Admin actions on cities and plots are **free and ignore limits**.

## city

| Command | What it does |
|---|---|
| `/cadmin city create <city> [mayor]` | Found a city on the chunk you stand in. Without a mayor the city has none, which is handy for technical cities. The mayor must not be in a city. |
| `/cadmin city delete <city>` | Dissolve a city. |
| `/cadmin city claim <city>` | Give the chunk you stand in to the city, ignoring its rules. |
| `/cadmin city unclaim <city>` | Take the chunk you stand in away from the city. |
| `/cadmin city bonuschunks <city> <n>` | Extra chunks on top of the city level. |
| `/cadmin city bonusplots <city> <n>` | Extra plots on top of the city level. |
| `/cadmin city setmayor <city> <player>` | Make a citizen the mayor. |
| `/cadmin city setdefault [city]` | City new players join on first login. No argument clears it. |
| `/cadmin city technical <city> <on\|off>` | Technical city: no upkeep, land and plots are free, no limits. Use it for spawn, markets, admin buildings. |

## plot

All of these act on **the plot you stand in**, in any city.

| Command | What it does |
|---|---|
| `/cadmin plot info` (or `dump`) | Everything about the plot: id, number, type, price, fee, group, claim time, type data (temple point, cells, summon points), boxes, owner, rights. |
| `/cadmin plot create <city>` | Make the current selection a plot of that city. |
| `/cadmin plot extend` | Add the selection to this plot. |
| `/cadmin plot delete` | Turn the plot back into city land, taking it from its owner first. |
| `/cadmin plot cut [part]` | Remove the box you stand in, or part `n` (see `/plot boxes`). |
| `/cadmin plot grow\|shrink <dir> <n>` | Move a face of the box you stand in. |
| `/cadmin plot type <type>` | Set the type. |
| `/cadmin plot name [name]` | Rename; empty removes the name. |
| `/cadmin plot perm <group> <use\|build\|attack> <on\|off>` | Access rights. |
| `/cadmin plot flag <pvp\|fire\|blast\|nomobspawn> <on\|off>` | Flags. |
| `/cadmin plot fee <n>` | Daily owner fee. |
| `/cadmin plot sell <price>` / `nosell` | Put on sale or take off sale. |
| `/cadmin plot owner <player>` | Give the plot to a citizen of its city for free. |
| `/cadmin plot takeback` | Take the plot from its owner. |

## player

| Command | What it does |
|---|---|
| `/cadmin player info <player>` | Player details. |
| `/cadmin player kick <player>` | Remove a player from their city. |
| `/cadmin player joindefault [player]` | Put a cityless player (you by default) into the default city. |
| `/cadmin player jail <player> <city> [minutes]` | Jail a player in that city's prison. Without minutes the normal sentence applies. Works for offline players too. |
| `/cadmin player release <player>` | Release a prisoner now. |

## world

`/cadmin world info` shows the world flags, and `/cadmin world set <flag> <on|off>` changes one. They override every plot and city:

| Flag | `on` means |
|---|---|
| `pvpew` | PvP everywhere. |
| `fireew` | Fire everywhere. |
| `blastew` | Explosions everywhere. |
| `mobspawnew` | Hostile mobs spawn everywhere; plots' `nomobspawn` is ignored. |
| `pvpfb` | PvP forbidden, even where plots allow it. |
| `firefb` | Fire forbidden. |
| `blastfb` | Explosions forbidden. |
| `mobspawnfb` | Hostile mobs never spawn, claimed or not. |

World flags are stored in the database and survive restarts. They can also be set on the **World (admin)** tab.

## Server

| Command | What it does |
|---|---|
| `/cadmin reload` | Re-read the config, levels and permissions. Lists the keys that need a restart. |
| `/cadmin backup` | Back up the database now. Manual backups are never deleted automatically. |
| `/cadmin day` | Run the daily cycle now: fees, upkeep, debts, demolitions and due group fee raises. The regular day still comes on schedule. |
| `/cadmin getcfg` | Price settings with values and ranges. |
| `/cadmin setcfg <key> <value>` | Change a price setting. See [[Economy and Prices\|Economy-and-Prices]]. |

## Acting as a mayor

```
/cadmin as <city> <command>
/cadmin as Capital city set pvp on
/cadmin as Capital plot create Market
```

Runs one `/city` or `/plot` command as the mayor of that city, free and without limits. Other commands and nested `/cadmin` are refused. Every use is written to the server log.

In the window, choosing an **acting city** on the Admin tools tab makes the City and Plot buttons go through `/cadmin as`.

## Block rules

Allow some blocks only on certain plot types. See [[Common Scenarios|Admin-Scenarios]].

| Command | What it does |
|---|---|
| `/cadmin blockrule list` | All rules. |
| `/cadmin blockrule hand` | The block in your hand and the keys that would match it. |
| `/cadmin blockrule add <key> <plotType>` | Allow the key only on that type; repeat for more types. |
| `/cadmin blockrule remove <key> [plotType]` | Remove one type from a key, or the whole key. |

## City levels

| Command | What it does |
|---|---|
| `/cadmin level list` | All levels. |
| `/cadmin level add <citizens>` | New level, copied from the current one. |
| `/cadmin level remove <citizens>` | Remove a level (not the last one). |
| `/cadmin level set <citizens> <field> <value>` | Fields: `citizens`, `plots`, `volume`, `summon`, `chunks`, `extra`. |

See [[City Levels and Rights|Levels-and-Rights]].

## See also
- [[Common Scenarios|Admin-Scenarios]]
- [[Admin Access|Admin-Access]]
