# Temple and Respawn

Citizens can respawn in their city's temple instead of at the world spawn.

## Setting up a temple

1. Make a plot and set its type to temple: `/plot set type temple`.
2. Craft a **temple block** and place it on that plot.

**Recipe:**

```
B Q B      B = 6 bone meal
C C C      Q = clear quartz
           C = any cobblestone
```

This gives **gravestone 1**. Each next look (gravestone 2–5) is crafted from the previous one plus one cobblestone.

In survival a temple block can be placed **only on a temple plot of your own city**. In creative it can go anywhere.

## How respawn works

When a citizen dies:
- if they **chose** a temple, they respawn there;
- otherwise they respawn at the temple **nearest** to where they died;
- if the city has no temples, they respawn at the normal spawn.

**Choosing a temple:** right-click a temple block of your city with an empty hand. Right-click it again to clear your choice. Your choice is reset when you leave the city.

If your chosen temple is destroyed, or its plot changes type, you are told so on death and respawn at the nearest remaining temple. If one temple plot holds several temple blocks, breaking one of them moves the point to another block on the same plot.

The server can turn temples off completely, or turn off only the choosing.

## See also
- [[Plot Types|Plot-Types]]
- [[Prison]] - prisoners respawn in a cell, not in a temple
