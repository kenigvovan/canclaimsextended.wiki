## Requirements

- **Optional:** caneconomy. Without it the mod runs with no economy and everything is free. See [[Economy and Prices|Economy-and-Prices]].

## Files

On first start, these files are created in the game's `ModConfig` folder. You can move them with `PATH_TO_DB_AND_JSON_FILES`.

| File | Contents | Edit by hand? |
|---|---|---|
| `canclaimsextended.json` | Main config. See [[Config Reference\|Config-Reference]]. | Yes |
| `canclaimsextended.db` | SQLite database: cities, plots, players, prisoners… | No, and never while the server runs |
| `canclaimsextended_permissions.json` | Command rights of everyone and of mayors. See [[City Levels and Rights\|Levels-and-Rights]]. | Yes |
| `canclaimsextended_city_levels.json` | City levels. See [[City Levels and Rights\|Levels-and-Rights]]. | Yes, or with `/cadmin level` |
| `canclaimsextended_backups/` | Automatic database backups. See [[Backups]]. | - |

On each client, `canclaimsextended_client.json` stores that player's display preferences: banner, markers, hidden admin tabs.

## Applying changes

- **Most settings:** edit the file and run `/cadmin reload`. It re-reads the config, the levels and the permissions.
- **Command names and `CLAIM_CHUNK_SIZE`** need a server restart.
- **Protection patches** (`FIRE_PROTECTION_PATCH`, `BLAST_PROTECTION_PATCH`, `WATER_FLOW_CITY_PLOTS_PATCH`, `FALLING_BLOCKS_PROTECTION_PATCH`) and `CROPS_ONLY_ON_FARM_PLOTS` / `FRUIT_ONLY_ON_ORCHARD_PLOTS` need a restart too. `/cadmin reload` lists them when they changed.
- **Prices** can be changed live with `/cadmin setcfg`, which also saves them to the file.

**Broken JSON.** If a config file contains invalid JSON, the mod logs `could not be read, defaults are used` and does **not** overwrite your file. Fix the typo and reload.

## Upgrading from CAN_claims

There is no migration. A CAN_claims database, or one with a different format version, stops the server. Start Claims Extended on a fresh database.

## See also
- [[Config Reference|Config-Reference]]
- [[Admin Access|Admin-Access]]
