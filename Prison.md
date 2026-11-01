# Prison

A city can declare players **criminals**. A criminal killed by a citizen respawns in the city's prison and serves a sentence there.

## Setting up the prison

1. Make a plot of type `prison` (`/plot set type prison`).
2. Stand where a cell should be and type `/city prison addcell`. A prison can have up to 4 cells (server default).

| Command | What it does |
|---|---|
| `/city prison addcell` | Add a cell where you stand, inside a prison plot. |
| `/city prison removecell` | Remove the cell near you (within 3 blocks). |
| `/city prison list` | All cells and prisoners. |

## Criminals

| Command | What it does |
|---|---|
| `/city criminal add <player>` | Put a player on the criminal list. Citizens cannot be added. |
| `/city criminal remove <player>` | Take them off. |
| `/city criminal list` | The list. |

## Being jailed

A criminal goes to prison when **all** of these are true:
- they are on the city's criminal list;
- a **citizen** of that city kills them, in melee or with a projectile;
- the city has a prison with cells.

Deaths from falling, mobs or lava do not count.

In prison:
- the prisoner respawns in a cell;
- leaving the prison plot puts them back in the cell within a couple of seconds;
- some commands are blocked, such as summon;
- the sentence is 3 real hours (server default) and also runs while the prisoner is offline;
- when it ends, the prisoner is released and teleported to the world spawn.

## Ransom

When an economy is installed, a prisoner can pay a ransom to leave early:

| Command | What it does |
|---|---|
| `/citizen prison` | Your sentence and the ransom price. |
| `/citizen prison payout` | Pay and walk free. |

Default ransom by status:

| Status | Ransom |
|---|---|
| no city | 2 |
| citizen of another city | 10 |
| mayor | 20 |

The ransom goes to the treasury of the city that jailed you.

If the prison plot changes type, every prisoner is released.

## See also
- [[Plot Types|Plot-Types]]
- [[Ranks]] - prison rights
