# Economy and Prices

How the economy integration works, how prices are calculated and how to tune them in game.

## Economy modes

Claims Extended chooses its mode at startup:

| Mode | When | Effect |
|---|---|---|
| **No economy** | caneconomy not installed or disabled | Everything is free. No `/agree`, no deposit/withdraw, no ransom, no refunds. `/city balance` says the economy is not configured, and the Prices tab is hidden. |
| **Virtual** | caneconomy with virtual money | Player and city accounts. `/city deposit` and `/city withdraw` work. Paid actions wait for `/agree`. |
| **Real coins** | caneconomy with real money | Accounts are chests with a sign: `[city]Name` for a city, `[player]Name` for a player. `deposit`/`withdraw` are not available. |

City accounts are named `CITY_ACCOUNT_STRING_PREFIX` + city id (`#cxcity_…`), so they never collide with accounts of other mods.

## Price formulas

**One unit** = `BLOCKS_PER_COST_UNIT` blocks of plot volume, rounded up.

| What | Formula | Paid by |
|---|---|---|
| Found a city | `NEW_CITY_COST` | founder |
| Claim a chunk | `CHUNK_CLAIM_PRICE` | treasury |
| Outpost chunk | `CHUNK_CLAIM_PRICE + OUTPOST_CHUNK_COST` | treasury |
| Extra chunk | `CHUNK_CLAIM_PRICE + EXTRA_CHUNK_COST` | treasury |
| Create a plot | `units × PLOT_CLAIM_PRICE_PER_UNIT` | treasury |
| Extend or grow a plot | the same, for the added volume | treasury |
| Set a plot type | `PLOT_TYPE_SET_COSTS[type]` | treasury |
| Rename a city | `CITY_NAME_CHANGE_COST` | treasury |
| Summon | `SUMMON_PAYMENT` | player |
| Ransom | `RANSOM_FOR_*` | prisoner → jailing city |

**Refunds.** When a plot is deleted or shrunk, `PLOT_UNCLAIM_REFUND_PERCENT` of its price returns to the treasury, but only if the land is older than `PLOT_UNCLAIM_REFUND_MIN_AGE_SECONDS`. Technical cities and `/cadmin as` actions never get refunds.

**Daily upkeep** of a city:

```
CITY_BASE_CARE
+ chunks × CHUNK_DAILY_UPKEEP
+ Σ plots: units × PLOT_TYPE_UNIT_COSTS[type]
+ plots with PvP off × PLOT_NO_PVP_FLAG_COST
+ plots with nomobspawn on × PLOT_NO_MOBSPAWN_FLAG_COST
```

### Worked example (defaults)

A city with 6 chunks, a 16×16×8 house (2048 blocks = 2 units, `default`) and a 32×32×4 farm (4096 blocks = 4 units, `farm`):

| Item | Cost |
|---|---|
| Founding | 25 (founder) |
| 5 more chunks | 5 × 10 = 50 |
| House plot | 2 × 1.25 = 2.5 |
| Farm plot | 4 × 1.25 = 5, + type 6 |
| **Daily upkeep** | 2 + 6 × 0.5 + 2 × 0.25 + 4 × 0.4 = **7.1** |

## Daily cycle

Every `MOD_DAY_DURATION_IN_SECONDS`, shifted by `HOUR_NEW_DAY_START`, the server:
1. charges the citizen fee from every citizen but the mayor. Non-payers are kicked if `DELETE_CITIZEN_FROM_CITY_IF_DOESN_PAY_FEE` is on, otherwise warned;
2. charges plot group fees (non-payers leave the group) and applies fee raises that are due;
3. charges plot fees (non-payers lose the plot to the city);
4. takes the upkeep from each treasury. What the treasury can't pay becomes debt;
5. demolishes every city whose debt exceeds `CITY_MAX_DEBT`.

Technical cities are skipped. After downtime, at most `DAY_MAX_MISSED_CYCLES_TO_PROCESS` missed days are processed. `/cadmin day` runs a cycle immediately.

## Changing prices in game

```
/cadmin getcfg                         ← all keys with values and ranges
/cadmin setcfg chunk_claim_price 12.5
```

The value is saved to `canclaimsextended.json` at once and applies immediately. A comma works as the decimal mark too.

| Group | Keys |
|---|---|
| land | `blocks_per_unit` (integer), `claim_price_per_unit`, `new_city_cost`, `chunk_claim_price`, `outpost_chunk_cost`, `extra_chunk_cost`, `refund_percent` (0–100), `refund_min_age_seconds` (integer) |
| upkeep | `city_base_care`, `chunk_upkeep`, `no_pvp_flag_cost`, `no_mobspawn_flag_cost`, `max_debt` |
| other | `city_name_change_cost`, `summon_payment`, `max_city_fee`, `max_plot_fee`, `max_plotsgroup_fee` |
| types | `type_set_cost_<type>`, `type_upkeep_<type>`, e.g. `type_upkeep_farm` |

Prices range from 0 to 1 000 000. The **Price settings (admin)** tab does the same with a form.

## See also
- [[Config Reference|Config-Reference]]
- [[Money and Taxes|Money-and-Taxes]] - the player's view
