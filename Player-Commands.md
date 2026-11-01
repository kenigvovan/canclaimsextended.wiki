# Command Cheat Sheet

Every player command on one page. `<x>` is required, `[x]` is optional.

> If your server also runs CAN_claims, the commands may be `/xcity`, `/xplot` and so on.

**Argument values:**
- directions: `up` `down` `north` `south` `east` `west`;
- groups: `stranger` `citizen` `friend`;
- actions: `use` `build` `attack`;
- flags: `pvp` `fire` `blast` `nomobspawn`.

## /city - city

| Command | What it does |
|---|---|
| `/city create <name>` | Found a city here. |
| `/city delete <name>` | Delete your city; type its name to confirm. |
| `/city here` | City you stand in. |
| `/city info [city]` | City details. |
| `/city list` | All cities. |
| `/city claim` / `unclaim` | Claim or give up this chunk. |
| `/city outpost` | Claim this chunk as an outpost. |
| `/city extraclaim` | Claim this chunk above the limit. |
| `/city borders [on\|off]` | Show territory borders. |
| `/city wand` | Get the claim wand. |
| `/city log [page]` | City log. |
| `/city balance` | Treasury, upkeep, debt. |
| `/city prices` | Land and upkeep prices. |
| `/city deposit [amount]` / `withdraw <amount>` | Treasury in/out (virtual money). |

## /city - citizens

| Command | What it does |
|---|---|
| `/city invite <player>` / `uninvite <player>` | Send or withdraw an invitation. |
| `/city invites` | Sent or received invitations. |
| `/city join <city>` / `deny <city>` | Accept or refuse; join an open city. |
| `/city leave` | Leave your city. |
| `/city kick <player>` | Remove a citizen. |

## /city set - settings

| Command | What it does |
|---|---|
| `/city set info` | Rights and flags. |
| `/city set perm <group> <action> <on\|off>` | Access rights. |
| `/city set pvp\|fire\|blast\|nomobspawn <on\|off>` | Flags. |
| `/city set open <on\|off>` | Open city. |
| `/city set invmsg [text]` | Invitation message. |
| `/city set fee <amount>` | Daily citizen fee. |
| `/city set name <name>` | Rename. |
| `/city set color <name\|#rrggbb>` | Map color. |
| `/city set dailymsg [text]` | Message of the day. |
| `/city set prefix\|aftername <player> [title]` | Chat titles. |
| `/city set emblem [layers]` | Coat of arms. |

## /city sel - selection

| Command | What it does |
|---|---|
| `/city sel` | Show the selection. |
| `/city sel pos1` / `pos2` | Set a corner. |
| `/city sel grow\|shrink <dir> <n>` | Move a face. |
| `/city sel show` / `hide` / `clear` | Visibility, reset. |

## /city rank - ranks

| Command | What it does |
|---|---|
| `/city rank [list]` | Ranks. |
| `/city rank info <rank>` | Rights of a rank. |
| `/city rank create\|delete <rank>` | Create or delete. |
| `/city rank addperm\|removeperm <rank> <right>` | Edit rights. |
| `/city rank grant\|revoke <rank> <player>` | Give or take. |

## /city pg - plot groups

| Command | What it does |
|---|---|
| `/city pg create\|delete <group>` | Create or delete. |
| `/city pg list` / `info <group>` | List, details. |
| `/city pg addplot <group>` / `removeplot` | Plot you stand in. |
| `/city pg addchunk <group>` / `removechunk` | Chunk you stand in. |
| `/city pg invite\|uninvite <group> <player>` | Invitations. |
| `/city pg join\|deny <group>` | Answer an invitation. |
| `/city pg kick <group> <player>` / `leave <group>` | Membership. |
| `/city pg acceptfee <group>` | Accept a fee raise. |
| `/city pg set perm <group> <action> <on\|off>` | Group rights. |
| `/city pg set flag <group> <flag> <on\|off>` | Group flags. |
| `/city pg set fee <group> <amount>` | Group fee. |

## /city - summon, prison

| Command | What it does |
|---|---|
| `/city summon [list]` | Summon points. |
| `/city summon set [name]` | Add a point here. |
| `/city summon tp <point>` / `cancel` | Teleport or cancel. |
| `/city criminal add\|remove <player>` / `list` | Criminal list. |
| `/city prison addcell` / `removecell` / `list` | Cells. |
| `/city boatshare <id> <personal\|city>` | Boat sharing (sent by Ctrl + B). |

## /plot - plots

| Command | What it does |
|---|---|
| `/plot here` | Plot you stand in. |
| `/plot create [name]` / `delete` | Create from selection, delete. |
| `/plot extend [#n]` | Add the selection as a new box. |
| `/plot grow\|shrink <dir> <n>` | Move a face of the box you stand in. |
| `/plot boxes` / `cut [#n] [part]` | List boxes, remove one. |
| `/plot types` | Types and prices. |
| `/plot fs <price>` / `nfs` | Put up for sale, take off sale. |
| `/plot claim [price]` / `unclaim` | Buy, give back. |
| `/plot set type <type>` | Plot type. |
| `/plot set perm <group> <action> <on\|off>` | Access rights. |
| `/plot set pvp\|fire\|blast\|nomobspawn <on\|off>` | Flags. |
| `/plot set name [name]` | Name. |
| `/plot set fee <amount>` | Daily owner fee. |

## /citizen - you

| Command | What it does |
|---|---|
| `/citizen info [player]` | Player info. |
| `/citizen friend list` / `add <player>` / `remove <player>` | Friends. |
| `/citizen prison` / `prison payout` | Sentence, ransom. |

## Chat and other

| Command | What it does |
|---|---|
| `/agree` | Confirm a paid action. |
| `/cc [text]` | City chat: one message, or switch mode. |
| `/gc` | Back to general chat. |
| `.cxmarkers` | Plot markers without the wand. |
| `.cxbanner` | Entry banner on/off. |
| **L** | Main window. |
| **Ctrl + B** | Boat sharing. |
