## A protected spawn town

Build spawn as a **technical city**: it pays no upkeep, has no limits and no mayor is needed.

1. Stand at spawn: `/cadmin city create Spawn`.
2. `/cadmin city technical Spawn on`.
3. Claim the area. Stand in each chunk and type `/cadmin city claim Spawn`, or use `/cadmin as Spawn city claim`.
4. Set the rules:
   ```
   /cadmin as Spawn city set perm stranger build off
   /cadmin as Spawn city set perm stranger use on
   /cadmin as Spawn city set pvp off
   ```
5. Make plots for shops, temples and so on with `/cadmin plot create Spawn` and `/cadmin plot type …`.

## A default city for newcomers

```
/cadmin city setdefault Spawn
```

Every player joins Spawn on first login. Players who were already there can be moved with `/cadmin player joindefault <player>`. `/cadmin city setdefault` with no argument turns it off. The setting follows the city if it is renamed.

## Blocks only on certain plot types

Example: anvils only on shop plots, vinconomy registers only on shop plots.

```
/cadmin blockrule hand                         ← hold the block, see its keys
/cadmin blockrule add game:anvil-* shop
/cadmin blockrule add be:Vinconomy.Register shop
/cadmin blockrule list
```

A key is either a block code with `*` wildcards (`domain:path`) or `be:<block entity behavior>`, which covers every block with that behavior. Rules are saved to `PLOT_TYPE_ONLY_BLOCKS` and survive restarts. Creative mode is not limited.

## Farms and orchards only on their plots

```json
"CROPS_ONLY_ON_FARM_PLOTS": true,
"FRUIT_ONLY_ON_ORCHARD_PLOTS": true
```

Both need a **restart**. Crops then grow only on `farm` plots. Fruit trees outside `orchard` plots blossom but bear no fruit. Set `ORCHARD_WARN_OUTSIDE_CITY` to `false` to stop the warning in the wilderness.

## Night-time PvP

```json
"PVP_DURING_PART_OF_THE_DAY": true,
"PVP_TIME_START": 19,
"PVP_TIME_END": 6
```

From 19:00 to 06:00 game time, PvP works everywhere regardless of flags. Outside the window, PvP is off **even on plots with `pvp on`**. For PvP everywhere all the time, use `/cadmin world set pvpew on` instead.

## A peaceful server

```
/cadmin world set pvpfb on
/cadmin world set blastfb on
```

## Cheaper or pricier land

```
/cadmin setcfg chunk_claim_price 5
/cadmin setcfg claim_price_per_unit 0.5
/cadmin setcfg type_upkeep_farm 0.2
/cadmin setcfg max_debt 200
```

See [[Economy and Prices|Economy-and-Prices]].

## Bigger or smaller cities

Tune the levels (see [[City Levels and Rights|Levels-and-Rights]]):

```
/cadmin level set 1 chunks 4
/cadmin level set 1 summon 1
```

Or reward one city: `/cadmin city bonuschunks Capital 10`.

## Keeping a right mayor-only

Remove it from `AVAILABLE_CITY_PERMISSIONS` (for example `CITY_WITHDRAW_MONEY`) and `/cadmin reload`. No rank can carry it any more.

## Fixing a city whose mayor left the server

```
/cadmin city setmayor <city> <citizen>
```

The new mayor must already be a citizen. Use `/cadmin as <city> …` meanwhile.

## Testing quickly

For a test server, shorten the timers in the config:

```json
"MOD_DAY_DURATION_IN_SECONDS": 120,
"AGREEMENT_TIMEOUT_SECONDS": 20,
"SECONDS_SUMMON_TIME": 5
```

`/cadmin day` runs a day at once, and `/cadmin player jail <p> <city> 2` jails someone for 2 minutes. Test access rights in **survival**, because creative bypasses them.

## See also
- [[/cadmin Commands|Cadmin-Commands]]
- [[Config Reference|Config-Reference]]
