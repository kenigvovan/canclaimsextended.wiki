# Access and Flags

Who may open, build and attack on your land, and how to turn PvP, fire, explosions and hostile mobs on or off.

## Access rights

An access right combines a **group** (who) and an **action** (what):

| Group | Who |
|---|---|
| `stranger` | Everyone who is not a citizen of this city. |
| `citizen` | Citizens of this city. |
| `friend` | Friends of the plot owner (`/citizen friend add`). |

| Action | Covers |
|---|---|
| `use` | Opening chests, doors, gates, barrels, using machines, ovens, pits. |
| `build` | Placing and breaking blocks, lighting fires. |
| `attack` | Hurting protected animals (pigs, sheep and chickens by default). |

Commands:

```
/city set perm citizen build on     ← city land and plots without an owner
/plot set perm stranger use off     ← the plot you stand in
```

## Who decides what

| Where | Rules come from |
|---|---|
| City land (outside plots) | the city (`/city set perm`) |
| A plot without an owner | the city. City settings are copied to it. |
| A plot with an owner | the owner (`/plot set perm`) |
| A plot or chunk in a plot group | the group's rights for its members, see [[Plot Groups\|Plot-Groups]] |
| Outside cities (wilderness) | no protection from this mod |

Some people may do everything:
- the mayor everywhere in their city;
- an owner on their own plot.

A friend gets whichever is wider: the `friend` rights or their normal rights.

Changes apply at once. Nobody needs to reconnect.

## Always-accessible blocks

The server can make some blocks from other mods (mailboxes, market stalls, shop containers) usable by anyone. Without `build` you still cannot break them.

## Flags

| Flag | `on` means |
|---|---|
| `pvp` | Players may hurt each other here. |
| `fire` | Fire may be lit and may spread here. |
| `blast` | Explosions may destroy blocks here. |
| `nomobspawn` | Hostile mobs do **not** spawn here. Peaceful animals still do. |

Commands:

```
/city set pvp off
/plot set fire on
```

Notes:
- **PvP** works if it is on for the plot **or** for the city. In the wilderness PvP is always possible.
- **Explosions** are off by default for new cities, plots and groups.
- Some servers allow PvP everywhere during part of the day (for example at night), whatever the flags say.
- Admins can force any flag on or off for the whole world.

## Built-in protection

Even without any setting, the mod protects cities in these ways (admins can turn each one off):
- fire from the wilderness does not spread onto plots that forbid it;
- explosions cannot break plots that forbid them;
- water and other liquids from outside do not flow into a city;
- sand and gravel falling into a city from outside drop as items;
- strangers without `use` cannot seal barrels.

## See also
- [[Plots]]
- [[Ranks]]
- [[Plot Groups|Plot-Groups]]
