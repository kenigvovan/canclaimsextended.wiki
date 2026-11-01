# Money and Taxes

What things cost, where the money comes from and what happens to a city in debt.

## Three economy modes

What you can do with money depends on how the server is set up:

| Mode | How it works |
|---|---|
| **No economy** (caneconomy not installed) | Everything is free. No `/agree` and no treasury commands. |
| **Virtual money** | Each player has an account and each city a treasury. `/city deposit` and `/city withdraw` work. Paid actions need `/agree`. |
| **Real coins** | Money is kept as coins in chests. A city's chest has a sign `[city]CityName`, a player's has `[player]PlayerName`. There is no deposit/withdraw: put coins into the chest or take them out. |

## Confirming payments - /agree

Before anything that costs money, the chat shows the price. Type `/agree` within 2 minutes (server default) to pay. Nothing is charged if you don't. If the situation changed in the meantime, for example someone took the chunk, the action is rejected.

## The treasury

| Command | What it does |
|---|---|
| `/city balance` | Treasury, daily upkeep and debt. |
| `/city prices` | What land and upkeep cost on this server. |
| `/city deposit [amount]` | Put money in: the amount from your account, or the coins in your hand. Virtual mode only. |
| `/city withdraw <amount>` | Take money out (needs the right). Virtual mode only. |

The **Prices** tab of the window explains all prices.

## What costs money (server defaults)

**Paid by you:**

| Action | Price |
|---|---|
| Founding a city | 25 |
| Buying a plot | the seller's price |
| Summon teleport | 5 |
| Prison ransom | 2 / 10 / 20 |

**Paid by the treasury:**

| Action | Price |
|---|---|
| Claiming a chunk | 10 |
| Outpost chunk | 10 + 150 |
| Extra chunk | 10 + 30 |
| Creating a plot | 1.25 per unit (1 unit = 1024 blocks, rounded up) |
| Growing or extending a plot | the price of the added volume |
| Plot type change | 0–7 depending on type, see [[Plot Types\|Plot-Types]] |
| Renaming the city | 20 |

Example: a 16×16×16 plot is 4096 blocks, which is 4 units. Creating it costs 4 × 1.25 = **5**.

The server may return part of the price when a plot is deleted or shrunk. By default it returns nothing.

## The daily cycle

Once a day (every 24 real hours by default) the server settles all accounts:
1. **Citizen fee.** Each citizen except the mayor pays the city fee. Who can't pay is removed from the city (on most servers) or gets a warning.
2. **Plot group fees.** Members who can't pay leave the group.
3. **Plot fees.** Owners who can't pay lose the plot to the city.
4. **City upkeep** is taken from the treasury:

```
upkeep = base care (2)
       + chunks × 0.5
       + for each plot: its units × its type's price per unit
       + extra charges for PvP-off / no-mobs plots (0 by default)
```

5. If the treasury cannot pay, the city goes into **debt**. When the debt grows past the limit (1000 by default), **the city is demolished**.

Example: 4 chunks and two default plots of 4 units each cost 2 + 4 × 0.5 + 8 × 0.25 = **6** a day.

## Fees you can set

| Fee | Command | Max* |
|---|---|---|
| Citizen fee (daily, per citizen) | `/city set fee <amount>` | 50 |
| Plot fee (daily, per owner) | `/plot set fee <amount>` | 50 |
| Group fee (daily, per member) | `/city pg set fee <group> <amount>` | 50 |

\* Server defaults.

## See also
- [[City]]
- [[Plot Types|Plot-Types]]
- [[Plot Groups|Plot-Groups]]
