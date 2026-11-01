# City

How to found, grow, configure and delete a city.

## Founding

`/city create <name>` founds a city on the chunk you stand in. Requirements:
- You are not in a city yet.
- The name uses expected letters and digits, is not too long (40 characters by default) and is not taken or blocked by the server.
- The chunk is free and far enough from other cities (3 free chunks by default).

With an economy installed, founding costs money from **your** account and needs `/agree`.

## Territory

| Command | What it does |
|---|---|
| `/city claim` | Claim the chunk you stand in. It must touch your territory by a side. |
| `/city unclaim` | Give up the chunk you stand in. |
| `/city outpost` | Claim a detached chunk away from the city (an outpost). |
| `/city extraclaim` | Claim a chunk above your chunk limit. |
| `/city borders [on\|off]` | Show territory borders without the wand. |

**Unclaim rules.** You cannot give up:
- the last chunk;
- a chunk that still has plots;
- a chunk whose removal would split the city into two parts.

**Outposts** must lie between 4 and 125 chunks (server defaults) from the nearest chunk of your city and must not touch it. They count toward your chunk limit. You can then claim chunks next to an outpost as usual.

**Extra chunks** let you go above the limit of your level. They cost more, and the number of them is limited by level too.

## City levels

Limits grow with the number of citizens. Default levels:

| Citizens | Plots | Total plot volume | Summon points | Chunks | Extra chunks |
|---|---|---|---|---|---|
| 1 | 4 | 32 768 | 0 | 2 | 0 |
| 2 | 8 | 65 536 | 0 | 4 | 1 |
| 3 | 12 | 131 072 | 0 | 6 | 1 |
| 4 | 16 | 196 608 | 1 | 9 | 2 |
| 8 | 24 | 393 216 | 1 | 16 | 4 |
| 16 | 32 | 786 432 | 1 | 30 | 6 |
| 30 | 48 | 1 572 864 | 2 | 50 | 10 |

Your server may use different numbers. `/city info` shows the current limits of your city.

## Settings

All settings live under `/city set`. Each one needs the matching right: the mayor has them all, others get them through [[Ranks]].

| Command | What it does |
|---|---|
| `/city set info` | Show the city's rights and flags. |
| `/city set perm <stranger\|citizen\|friend> <use\|build\|attack> <on\|off>` | City access rights. See [[Access and Flags\|Access-and-Flags]]. |
| `/city set pvp\|fire\|blast\|nomobspawn <on\|off>` | City flags. |
| `/city set open <on\|off>` | Open city: anyone may join without an invitation. |
| `/city set invmsg [text]` | Message shown in invitations (max 100 characters). Empty removes it. |
| `/city set fee <amount>` | Daily fee from every citizen except the mayor. 0 cancels it. |
| `/city set name <new name>` | Rename the city. Paid from the treasury. |
| `/city set color <name\|#rrggbb>` | City color on the map and in chat. |
| `/city set dailymsg [text]` | Message citizens see when they log in. |
| `/city set prefix <player> [title]` | Title before a citizen's name in chat. |
| `/city set aftername <player> [title]` | Title after a citizen's name in chat. |
| `/city set emblem [layers]` | Coat of arms (see below). |

City rights and flags are **copied to every plot without an owner** and to plot group land. Plots that have an owner keep their own settings.

## Coat of arms

An emblem is a stack of up to 6 layers, written bottom to top and separated by `;`:

```
/city set emblem color_red;cross_white
```

- The first layer must be a background, `color_<color>`.
- The following layers are patterns with a color, `<pattern>_<color>`.
- `/city set emblem` with no layers removes the emblem.

The **Coat of arms** tab of the window is easier to use. It builds the same command for you.

## Information and log

| Command | What it does |
|---|---|
| `/city here` | Which city you stand in. |
| `/city info [city]` | City details, your own by default. |
| `/city list` | All cities. |
| `/city log [page]` | City events, newest first, 10 per page. Needs the log right. |

The log records:
- foundation, joins, leaves and kicks, mayor changes;
- land claimed and given up, plots sold, reshaped and retyped;
- ranks granted and revoked;
- renames, fee changes and unpaid fees.

## Deleting the city

`/city delete <city name>`. Type the name to confirm. Everything is removed: plots, chunks, groups, criminals and invitations. The money left in the treasury goes to the mayor.

A city whose debt is too large is demolished automatically. See [[Money and Taxes|Money-and-Taxes]].

## See also
- [[Citizens and Chat|Citizens-and-Chat]]
- [[Plots]]
- [[Ranks]]
