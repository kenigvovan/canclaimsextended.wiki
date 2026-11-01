# Concepts

This page explains the terms used everywhere else in the wiki. Read it first.

## City and territory

A **city** is a group of players led by a **mayor**. It has a name, a treasury, a map color, an emblem and its own access rules.

A city's **territory** is made of **chunks**. A chunk is a column of 16×16 blocks (32×32 on some servers) covering the whole world height, from bedrock to sky.

Rules for claiming chunks:
- A new chunk must touch the territory by a side, not by a corner.
- A few free chunks must stay between two cities.
- **Outposts** (detached pieces of land) and **extra chunks** (above the limit) are the exceptions. See [[City]].

**City land** is everything inside the territory that is not part of a plot. The city's general rules apply there.

## Plot

A **plot** is a 3D area inside the territory. It is made of one or more **boxes**. Combining boxes gives complex shapes, such as an L-shaped house or a house with a cellar.

Plots can be **stacked**. A cellar and the house above it can be two separate plots with different rights.

```
Chunk (column, full height)
 ├─ Plot "House"   ← box 1 (ground floor) + box 2 (annex)
 ├─ Plot "Cellar"  ← box 1, below the house
 └─ City land      ← everything else
```

A plot can have:
- an **owner** - a citizen who bought it;
- a **type** - farm, temple, prison… See [[Plot Types|Plot-Types]];
- **access rights** - who may do what;
- **flags** - PvP, fire, explosions, hostile mobs.

## Who is who

| Role | Who | Can |
|---|---|---|
| **Mayor** | the founder or an appointed leader | everything in their city |
| **Citizen** | a member of the city | what the city rules and their ranks allow |
| **Plot owner** | a citizen who bought a plot | everything on that plot except its type and fee |
| **Friend** | a player added by a plot owner (`/citizen friend add`) | the `friend` rights on that owner's plots |
| **Stranger** | anyone who is not a citizen | the `stranger` rights |
| **Group member** | a citizen in a plot group | the rights given to that group |

## Ranks and rights

A **rank** is a named set of rights the mayor hands out, for example "Guard" or "Treasurer". With ranks, the mayor can delegate jobs such as inviting players, claiming chunks or running the prison. See [[Ranks]].

There are two kinds of rights:
- **Command rights** decide who may run `/city claim`, `/city invite` and so on. They come from ranks.
- **Access rights** decide who may open chests, build or hit animals on a plot. They are set with `set perm`. See [[Access and Flags|Access-and-Flags]].

## Plot group

A **plot group** is a set of the city's plots or chunks plus a list of citizens with special rights there. Example: a "Smiths' Quarter" where only members may build. See [[Plot Groups|Plot-Groups]].

## Money

When the server runs an economy mod, every city has a **treasury**. It pays for land and for the daily **upkeep**. Citizens may pay a daily **fee**. A city whose debt grows too large is demolished. See [[Money and Taxes|Money-and-Taxes]].

## See also
- [[Quick Start|Quick-Start]]
- [[Plots]]
