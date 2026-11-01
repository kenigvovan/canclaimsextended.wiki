# Ranks

Ranks let the mayor delegate work. A rank is a named set of command rights. Every citizen holding the rank gets those rights.

## How rights add up

A player's command rights are made of three parts:
1. **Everyone's rights:** see a city, buy, sell and give back plots.
2. **The mayor's rights**, if the player is the mayor. The mayor can do everything in the city.
3. **The rights of every rank** the player holds.

Rank changes apply at once.

## Managing ranks

| Command | What it does |
|---|---|
| `/city rank` or `/city rank list` | Ranks of your city and your own ranks. |
| `/city rank info <rank>` | Rights of a rank. |
| `/city rank create <rank>` | Create a rank (name up to 24 characters). |
| `/city rank delete <rank>` | Delete a rank. |
| `/city rank addperm <rank> <right>` | Add a right to a rank. |
| `/city rank removeperm <rank> <right>` | Remove a right from a rank. |
| `/city rank grant <rank> <player>` | Give a rank to a citizen. |
| `/city rank revoke <rank> <player>` | Take a rank away. |

**Delegation is safe.** A rank editor who is not the mayor can only add rights they hold themselves, and can only give ranks whose rights they hold. Nobody can grant more power than they have.

Example: a guard who manages the prison.

```
/city rank create Guard
/city rank addperm Guard CITY_ADD_CRIMINAL
/city rank addperm Guard CITY_REMOVE_CRIMINAL
/city rank addperm Guard CITY_PRISON_LIST
/city rank grant Guard Steve
```

## Rights reference

The server decides which rights ranks may carry. These are the defaults.

**Land and plots**

| Right | Allows |
|---|---|
| `CITY_CLAIM_CHUNK` | Claim land (`/city claim`). |
| `CITY_UNCLAIM_CHUNK` | Give up land. |
| `CITY_BUY_EXTRA_CHUNK` | Buy extra chunks. |
| `CITY_BUY_OUTPOST` | Buy outposts. |
| `CITY_CREATE_PLOT` | Create plots. |
| `CITY_DELETE_PLOT` | Delete plots. |
| `PLOT_SET_ALL_CITY_PLOTS` | Manage every city plot: type, rights, flags. |
| `PLOT_SET_FEE` | Set plot fees. |

**Citizens**

| Right | Allows |
|---|---|
| `CITY_INVITE` | Invite players. |
| `CITY_UNINVITE` | Take invitations back. |
| `CITY_KICK` | Remove citizens. |
| `SHOW_INVITES_SENT` | See sent invitations. |
| `CITY_SET_OTHERS_PREFIX` | Give titles. |

**City settings**

| Right | Allows |
|---|---|
| `CITY_SET_ALL` | Change every city setting (replaces all the rights below). |
| `CITY_SET_PLOT_ACCESS_PERMISSIONS` | Change who may do what (`set perm`). |
| `CITY_SET_PVP` / `CITY_SET_FIRE` / `CITY_SET_BLAST` / `CITY_SET_MOBSPAWN` | Switch the city flags. |
| `CITY_SET_OPEN_STATE` | Open or close the city. |
| `CITY_SET_INV_MSG` | Change the invitation text. |
| `CITY_SET_GLOBAL_FEE` | Set the citizen fee. |
| `CITY_SET_NAME` | Rename the city. |
| `CITY_SET_PLOTS_COLOR` | Change the city color. |
| `CITY_SET_DAILY_MSG` | Set the message of the day. |
| `CITY_SET_EMBLEM` | Change the coat of arms. |

**Ranks**

| Right | Allows |
|---|---|
| `CITY_SEE_CITY_RANKS` | See ranks. |
| `CITY_CREATE_CITY_RANK` / `CITY_DELETE_CITY_RANK` | Create / delete ranks. |
| `CITY_ADD_PERMISSION_TO_RANK` / `CITY_REMOVE_PERMISSION_FROM_RANK` | Edit rank rights. |
| `CITY_SET_RANK` / `CITY_REMOVE_RANK` | Give / take ranks. |

**Prison**

| Right | Allows |
|---|---|
| `CITY_CRIMINAL_ALL` | Manage criminals (all criminal rights). |
| `CITY_ADD_CRIMINAL` / `CITY_REMOVE_CRIMINAL` | Add / remove criminals. |
| `CITY_PRISON_ALL` | Manage the prison (all cell rights). |
| `CITY_PRISON_ADD_CELL` / `CITY_PRISON_REMOVE_CELL` | Add / remove cells. |
| `CITY_PRISON_LIST` | See the prison. |

**Plot groups**

| Right | Allows |
|---|---|
| `CITY_PLOTSGROUP_CREATE` / `CITY_PLOTSGROUP_REMOVE` | Create / delete groups. |
| `CITY_PLOTSGROUP_ADD_PLOT` / `CITY_PLOTSGROUP_REMOVE_PLOT` | Add / remove plots and chunks. |
| `CITY_PLOTSGROUP_ADD_PLAYER` / `CITY_PLOTSGROUP_KICK_PLAYER` | Invite / remove members. |
| `CITY_PLOTSGROUP_SET` | Change group rights. |
| `CITY_PLOTSGROUP_SET_FEE` | Set group fees. |
| `CITY_PLOTSGROUP_SET_PVP` / `_FIRE` / `_BLAST` / `_MOBSPAWN` | Switch group flags. |

**Other**

| Right | Allows |
|---|---|
| `CITY_WITHDRAW_MONEY` | Take money from the treasury. |
| `CITY_SET_SUMMON` | Set summon points. |
| `CITY_SEE_LOG` | Read the city log. |

## See also
- [[Access and Flags|Access-and-Flags]] - access rights, a different system
- [[City]]
