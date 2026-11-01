# Plots

How to select land, create and reshape plots, and sell them to citizens.

## Selecting a box

A plot is created from a **selection**, a box between two corners. There are two ways to select.

**With the claim wand:**
- **Left-click** a block to set corner 1.
- **Right-click** a block to set corner 2.
- **Shift + left-click** clears the selection.
- The wand never breaks blocks.

**With commands:**

| Command | What it does |
|---|---|
| `/city sel` | Show the current selection. |
| `/city sel pos1` / `pos2` | Set a corner at the block you look at, or under your feet. |
| `/city sel grow <dir> <n>` | Push one face of the selection outward by `n` blocks. |
| `/city sel shrink <dir> <n>` | Pull one face inward. |
| `/city sel show` / `hide` | Show the selection without the wand, or only with it. |
| `/city sel clear` | Clear the selection. |

Directions are `up`, `down`, `north`, `south`, `east` and `west`.

**Colors:**
- **green** - the box fits inside your territory and overlaps nothing, so it can be claimed;
- **red** - it overlaps another plot or leaves your territory;
- the chat shows the size and the price after every change.

## Creating a plot

Select a box and type `/plot create [name]`, then `/agree` if asked. Requirements (server defaults):
- every side is at least **4** blocks;
- the height is at most **128** blocks and the volume at most **262 144** blocks (64³);
- the box is entirely inside your territory and does not overlap another plot;
- your city has not reached its plot count or total volume limit (see [[City]]);
- the name is at most 32 characters.

The **city treasury** pays for the plot. The price depends on the volume. See [[Money and Taxes|Money-and-Taxes]].

Plots can sit directly on top of each other. A box from y 50 to 60 and another from y 60 to 70 do not overlap.

## Changing the shape

A plot can have up to **8** boxes (server default).

| Command | What it does |
|---|---|
| `/plot extend [#n]` | Add the selected box to the plot you stand in, or to plot number `n` of your city. You pay only for the added volume. |
| `/plot grow <dir> <n>` | Push one face of the **box you stand in** outward (paid). |
| `/plot shrink <dir> <n>` | Pull it inward (may give a refund). |
| `/plot boxes` | List the boxes of the plot with their numbers. |
| `/plot cut [#n] [part]` | Remove one box: part `part` of plot `n`, or the box you stand in. The last box cannot be cut. |
| `/plot delete` | Turn the plot back into city land. A plot that has an owner must be taken back first. |

## Info

- `/plot here` - the plot you stand in: owner, type, price, rights and flags.
- The **Plot you stand in** tab shows the same and updates as you walk.

## Selling and buying plots

The mayor (or a citizen with the right) can sell city plots to citizens.

| Command | Who | What it does |
|---|---|---|
| `/plot fs <price>` | mayor / owner | Put the plot you stand in up for sale. |
| `/plot nfs` | mayor / owner | Take it off sale. |
| `/plot claim [price]` | citizen | Buy the plot. Without a price it shows the price. With the price it confirms the purchase. |
| `/plot unclaim` | owner / mayor | The owner gives the plot back to the city, or the mayor takes it back. |

Who gets the money:
- when a citizen buys from the **city**, the money goes to the treasury;
- when an owner resells their plot, the money goes to the owner.

Only citizens can buy. A mayor cannot buy land of their own city.

When a plot returns to the city (given back, taken back, owner left the city or did not pay the fee), it loses the owner's settings and takes the city's rights and flags again.

## What an owner can change

On their own plot, an owner can change:
- access rights - `/plot set perm <group> <use|build|attack> <on|off>`;
- flags - `/plot set pvp|fire|blast|nomobspawn <on|off>`;
- the name - `/plot set name [name]`.

Only the mayor or a citizen with the right can change:
- the type - `/plot set type <type>`, see [[Plot Types|Plot-Types]];
- the daily fee - `/plot set fee <amount>`. The owner pays it to the city every day. If they cannot pay, the plot returns to the city.

## See also
- [[Plot Types|Plot-Types]]
- [[Access and Flags|Access-and-Flags]]
- [[Plot Groups|Plot-Groups]]
