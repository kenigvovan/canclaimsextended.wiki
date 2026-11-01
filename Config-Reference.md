# Config Reference

Every key of `canclaimsextended.json`, grouped as in the file.

> ⚠️ **Lists and dictionaries replace the defaults completely.** If you write `"PROTECTED_MOB_TYPES": ["pig-*"]`, sheep and chickens are no longer protected. Keep the default items you still want.

> ⚠️ Values that would break the mod (negative sizes, wrong color arrays…) are corrected on load, with a log message.

After editing, run `/cadmin reload` unless the key says **restart**.

## Files

| Key | Default | Description |
|---|---|---|
| `CONFIG_VERSION` | `2` | Format version, updated automatically. **Don't edit.** |
| `PATH_TO_DB_AND_JSON_FILES` | `""` | Folder for the database and JSON files. Empty means the `ModConfig` folder. **Restart.** |
| `DB_NAME` | `canclaimsextended.db` | Database file name. **Restart.** |
| `PERMS_FILE_NAME` | `canclaimsextended_permissions.json` | Permissions file name. |

## Commands

| Key | Default | Description |
|---|---|---|
| `COMMAND_CITY` | `city` | Root name of `/city`. |
| `COMMAND_PLOT` | `plot` | Root name of `/plot`. |
| `COMMAND_CITIZEN` | `citizen` | Root name of `/citizen`. |
| `COMMAND_AGREE` | `agree` | Root name of `/agree`. |
| `COMMAND_CADMIN` | `cadmin` | Root name of `/cadmin`. |
| `COMMAND_CITY_CHAT` | `cc` | City chat command. |
| `COMMAND_GENERAL_CHAT` | `gc` | General chat command. |

All command names need a **restart**. A name taken by another mod gets an `x` prefix. See [[Admin Access|Admin-Access]].

## Access

| Key | Default | Description |
|---|---|---|
| `ROLE_CODES_WITH_ADMIN_RIGHTS` | `["admin"]` | Player roles allowed to use `/cadmin`. |

## City territory

| Key | Default | Description |
|---|---|---|
| `CLAIM_CHUNK_SIZE` | `16` | Side of a territory chunk: `16` or `32`. ⚠️ **Change only on an empty database.** Changing it on a live world breaks every city. **Restart.** |
| `MIN_CHUNK_DISTANCE_FROM_OTHER_CITY` | `3` | Free chunks that must stay between two cities. |

## Plot geometry (blocks)

| Key | Default | Description |
|---|---|---|
| `PLOT_MIN_DIM` | `4` | Smallest side of a box. |
| `PLOT_MAX_VOLUME` | `262144` | Largest plot volume (64³). |
| `PLOT_MAX_HEIGHT` | `128` | Tallest plot. |
| `PLOT_MAX_BOXES` | `8` | Most boxes per plot. |
| `PLOT_PARTS_MUST_TOUCH` | `false` | A box added with `/plot extend` must share a face with the plot. |

## Selection and highlight

| Key | Default | Description |
|---|---|---|
| `SELECTION_MAX_DIM` | `256` | Longest side `/city sel grow` may reach. |
| `SELECTION_VIEW_RADIUS` | `64` | How far around a wand holder other plots are shown. |
| `SELECTION_COLOR_OK` | `[80,40,220,40]` | Valid selection (alpha, red, green, blue). |
| `SELECTION_COLOR_BAD` | `[80,230,40,40]` | Invalid selection. |
| `SELECTION_COLOR_CORNER` | `[80,255,220,0]` | Selection corners. |
| `PLOT_COLOR_OWN_CITY` | `[50,40,120,255]` | Own city's plots. Only the alpha is used; the color is the city's. |
| `PLOT_COLOR_OTHER_CITY` | `[50,200,60,200]` | Other cities' plots. Only the alpha is used; the full color applies to a plot without a city. |
| `PLOT_COLOR_CURRENT` | `[110,90,220,255]` | The plot the player stands in. |

## Protection patches (restart)

| Key | Default | Description |
|---|---|---|
| `FIRE_PROTECTION_PATCH` | `true` | Fire respects plots: lighting and spreading. |
| `BLAST_PROTECTION_PATCH` | `true` | Explosions respect plots. |
| `WATER_FLOW_CITY_PLOTS_PATCH` | `true` | Liquids from outside do not flow into cities. |
| `FALLING_BLOCKS_PROTECTION_PATCH` | `true` | Sand and gravel falling into a city from outside drop as items. |
| `PROTECTED_MOB_TYPES` | `["pig-*","sheep-*","chicken-*"]` | Animals only players with `attack` may hurt on a plot. `pig-*` matches the path, `game:pig-*` the full code. |

## Economy

See [[Economy and Prices|Economy-and-Prices]] for how these combine.

| Key | Default | Description |
|---|---|---|
| `BLOCKS_PER_COST_UNIT` | `1024` | Blocks in one price unit (rounded up). |
| `PLOT_CLAIM_PRICE_PER_UNIT` | `1.25` | Price of creating a plot, per unit. |
| `NEW_CITY_COST` | `25` | Founding a city. Paid by the founder. |
| `CHUNK_CLAIM_PRICE` | `10` | Claiming one chunk. |
| `CHUNK_DAILY_UPKEEP` | `0.5` | Daily upkeep per chunk. |
| `CITY_BASE_CARE` | `2` | Daily base upkeep of every city. |
| `CITY_MAX_DEBT` | `1000` | Debt past which a city is demolished. |
| `DEFAULT_PLOT_COST` | `0.25` | Daily upkeep per unit for a type missing from `PLOT_TYPE_UNIT_COSTS`. |
| `PLOT_NO_PVP_FLAG_COST` | `0` | Extra daily charge per plot with PvP off. |
| `PLOT_NO_MOBSPAWN_FLAG_COST` | `0` | Extra daily charge per plot with `nomobspawn` on. |
| `CITY_ACCOUNT_STRING_PREFIX` | `#cxcity_` | Prefix of city accounts in the economy. Don't change on a live server. |

## New players

| Key | Default | Description |
|---|---|---|
| `NEW_PLAYERS_DEFAULT_CITY` | `""` | City every player joins on first login. Empty means none. Easiest to set with `/cadmin city setdefault`. |

## Day

| Key | Default | Description |
|---|---|---|
| `HOUR_NEW_DAY_START` | `43200` | Shift of the day start, in seconds from midnight UTC (43200 = 12:00 UTC). |
| `MOD_DAY_DURATION_IN_SECONDS` | `86400` | Length of the mod's day in **real** seconds. Fees and upkeep run once per day. |
| `DAY_MAX_MISSED_CYCLES_TO_PROCESS` | `1` | After downtime, at most this many missed days are processed. |

## Confirmations

| Key | Default | Description |
|---|---|---|
| `AGREEMENT_TIMEOUT_SECONDS` | `120` | Time to type `/agree`. |

## Citizens

| Key | Default | Description |
|---|---|---|
| `INVITATION_TIMEOUT_HOURS` | `2` | Invitation lifetime, in real hours (min 1). |
| `MAX_SENT_INVITATIONS_CITY` | `20` | Pending invitations per city. |
| `MAX_RECEIVED_INVITATIONS_PLAYER` | `10` | Pending invitations per player. |
| `MAX_LENGTH_CITY_NAME` | `40` | Longest city name. |
| `BLOCKED_NAMES` | `[]` | Forbidden city names. |

## Always-accessible blocks

| Key | Default | Description |
|---|---|---|
| `ALWAYS_ACCESS_BLOCKS` | canmailbox, canmarket and vinconomy classes | Block classes (`modid:ClassName`) anyone may **use** on a plot. Breaking still needs `build`. |

## City identity

| Key | Default | Description |
|---|---|---|
| `CITY_NAME_CHANGE_COST` | `20` | Renaming a city. |
| `CITY_LOG_MAX_ENTRIES` | `100` | Entries kept in a city's log. |
| `MAX_CITIZEN_TITLE_LENGTH` | `16` | Longest chat title. |
| `PREFIX_COLOR_PLAYER` | `#00FFFF` | Color of the title before the name. |
| `POSTFIX_COLOR_PLAYER` | `#1F920E` | Color of the title after the name. |

## Personal plots

| Key | Default | Description |
|---|---|---|
| `MAX_PLOT_FEE` | `50` | Highest daily plot fee. |
| `PLOT_UNCLAIM_REFUND_PERCENT` | `0` | Share of the price (0–100) returned when a plot is deleted or shrunk. |
| `PLOT_UNCLAIM_REFUND_MIN_AGE_SECONDS` | `300` | Land younger than this gets no refund. |

## Outposts and extra chunks

| Key | Default | Description |
|---|---|---|
| `OUTPOST_CHUNK_COST` | `150` | Added to `CHUNK_CLAIM_PRICE` for an outpost. |
| `MIN_OUTPOST_DISTANCE_CHUNKS` | `4` | Closest an outpost may be to the city. |
| `MAX_OUTPOST_DISTANCE_CHUNKS` | `125` | Farthest. |
| `EXTRA_CHUNK_COST` | `30` | Added to `CHUNK_CLAIM_PRICE` for a chunk above the limit. |

## Plot groups

| Key | Default | Description |
|---|---|---|
| `MAX_PLOTSGROUP_FEE` | `50` | Highest group fee. |
| `PLOTSGROUP_FEE_RAISE_DELAY_HOURS` | `24` | How long a raised fee waits for members to accept. |
| `MAX_PLOTS_GROUP_PER_CITY` | `5` | Groups per city. |

## Emblem

| Key | Default | Description |
|---|---|---|
| `EMBLEM_AVAILABLE_PATTERNS` | `[]` | Allowed patterns. Empty means the built-in set; a list replaces it. |
| `EMBLEM_AVAILABLE_COLORS` | `[]` | Allowed colors, same rule. |
| `EMBLEM_MAX_LAYERS` | `6` | Layers per emblem. |

## Boats

| Key | Default | Description |
|---|---|---|
| `BOAT_SHARE_WITH_CITY` | `true` | Allow sharing boats with the owner's city. |

## Plot types

| Key | Default | Description |
|---|---|---|
| `PLOT_TYPE_UNIT_COSTS` | default 0.25, farm 0.4, orchard 0.4, temple 0.5, summon 0.5, prison 0.5, shop 0.4 | Daily upkeep per unit by type. |
| `PLOT_TYPE_SET_COSTS` | default 0, farm 6, orchard 6, temple 5, summon 7, prison 3, shop 6 | One-time price of setting a type, paid by the city. |
| `DISABLED_PLOT_TYPES` | `[]` | Types players may not pick. |
| `PLOT_TYPE_ONLY_BLOCKS` | `{}` | Blocks allowed only on some plot types. See [[Common Scenarios\|Admin-Scenarios]]. |
| `CROPS_ONLY_ON_FARM_PLOTS` | `false` | Crops grow only on farm plots. **Restart.** |
| `FRUIT_ONLY_ON_ORCHARD_PLOTS` | `false` | Fruit trees bear fruit only on orchard plots. **Restart.** |
| `ORCHARD_WARN_OUTSIDE_CITY` | `true` | Warn when planting a fruit tree in the wilderness too. |

A type missing from the price dictionaries gets its default price filled in.

## Respawn

| Key | Default | Description |
|---|---|---|
| `TEMPLE_RESPAWN_ENABLED` | `true` | Temples work. Off also removes the `temple` type. |
| `TEMPLE_RESPAWN_CHOICE_ENABLED` | `true` | Players may choose their temple. |

## Summon

| Key | Default | Description |
|---|---|---|
| `SUMMON_ALLOWED` | `true` | Summon on/off. |
| `SUMMON_PAYMENT` | `5` | Price of a teleport. |
| `SECONDS_SUMMON_TIME` | `10` | Wait before the teleport. |
| `SECONDS_SUMMON_COOLDOWN` | `10` | Cooldown between teleports. |
| `SUMMON_MIN_PLAYERS` | `0` | Players needed near the point; 0 = no condition. |
| `SUMMON_HOR_RANGE` / `SUMMON_VER_RANGE` | `10` / `10` | "Near the point" range. |
| `PLAYER_MOVEMENT_CANCEL_TELEPORTATION` | `true` | Moving during the wait cancels the teleport. |

## Prison

| Key | Default | Description |
|---|---|---|
| `PRISON_SENTENCE_HOURS` | `3` | Sentence in real hours (min 1). |
| `MAX_CELLS_PER_PRISON` | `4` | Cells per prison plot. |
| `BLOCKED_COMMANDS_PRISON` | `["summon"]` | Commands prisoners can't use. A command name or the first word of its arguments: `summon` blocks `/summon` and `/city summon`. |
| `RANSOM_FOR_NO_CITIZEN` | `2` | Ransom for a player without a city. |
| `RANSOM_FOR_CITIZEN` | `10` | Ransom for a citizen. |
| `RANSOM_FOR_MAYOR` | `20` | Ransom for a mayor. |

## PvP by time of day

| Key | Default | Description |
|---|---|---|
| `PVP_DURING_PART_OF_THE_DAY` | `false` | PvP everywhere inside a daily window. |
| `PVP_TIME_START` | `19` | Window start, game hours. |
| `PVP_TIME_END` | `6` | Window end. A start later than the end wraps over midnight. |

## City fee

| Key | Default | Description |
|---|---|---|
| `MAX_CITY_FEE` | `50` | Highest daily citizen fee. |
| `DELETE_CITIZEN_FROM_CITY_IF_DOESN_PAY_FEE` | `true` | Remove citizens who can't pay. Off = only a warning. |

## Chat

| Key | Default | Description |
|---|---|---|
| `SHOW_CITY_NAME_IN_CHAT` | `true` | City tag before names in general chat. |
| `CITY_COLOR_NAME` | `#755985` | Color of the tag. |

## Ranks

| Key | Default | Description |
|---|---|---|
| `AVAILABLE_CITY_PERMISSIONS` | most city rights | Rights a rank may carry. Rights removed here stop working in existing ranks. See [[Ranks]] for the list. |

## Movement

| Key | Default | Description |
|---|---|---|
| `MOVEMENT_MESSAGES` | `false` | Chat line when a player enters or leaves a city (the client banner is the default instead). |
| `MOVEMENT_CHECK_MS` | `500` | How often positions are checked (min 50). |

## Backups

| Key | Default | Description |
|---|---|---|
| `BACKUP_TIMES` | `["06:00","18:00"]` | Server clock times of automatic backups. |
| `BACKUP_ON_START` | `true` | Back up on server start. |
| `BACKUP_KEEP` | `14` | Automatic backups kept. |
| `BACKUP_FOLDER` | `""` | Empty = `canclaimsextended_backups` next to the database. |

## See also
- [[Economy and Prices|Economy-and-Prices]]
- [[City Levels and Rights|Levels-and-Rights]]
