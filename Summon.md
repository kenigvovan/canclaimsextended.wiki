# Summon

Summon points are fixed teleport targets in your city. Citizens can teleport to them from anywhere for a fee.

## Setting up points

1. Your city needs a level that allows summon points. By default the first one comes at 4 citizens. See [[City]].
2. Make a plot of type `summon` (`/plot set type summon`).
3. Stand inside it and type `/city summon set [name]`. Without a name, the points are called `point1`, `point2`, …

Requirements for a point:
- it is inside a summon plot;
- there is room for your feet and head;
- the name is not already taken.

## Teleporting

| Command | What it does |
|---|---|
| `/city summon` or `/city summon list` | List the points. |
| `/city summon tp <name or number>` | Teleport to a point. |
| `/city summon cancel` | Cancel a teleport you are waiting for. |

How it works (server defaults):
1. You pay **5**.
2. You wait **10 seconds**. Stand still: moving cancels the teleport and refunds the money.
3. You are teleported.
4. Before the next summon there is a **10 second** cooldown.

Some servers also require a number of players near the point before anyone can be summoned there. Prisoners cannot use summon.

## See also
- [[Plot Types|Plot-Types]]
- [[Prison]]
