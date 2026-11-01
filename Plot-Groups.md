# Plot Groups

A plot group is a part of the city with its own members, rights, flags and fee. Example: a "Smiths' Quarter" where only member smiths may build, or a shared farm whose members pay for its upkeep.

A city can have up to 5 groups (server default). All commands start with `/city plotsgroup`, or the short form `/city pg`.

## Creating and filling a group

| Command | What it does |
|---|---|
| `/city pg create <group>` | Create a group. |
| `/city pg delete <group>` | Delete it. Plots and chunks return to the city's rules. |
| `/city pg list` | All groups of the city. |
| `/city pg info <group>` | Plots, chunks, members, rights and fee of a group. |
| `/city pg addplot <group>` | Add the plot you stand in. |
| `/city pg removeplot` | Remove the plot you stand in from its group. |
| `/city pg addchunk <group>` | Add the chunk you stand in. This covers its city land, the part outside plots. |
| `/city pg removechunk` | Remove the chunk you stand in from its group. |

## Members

| Command | What it does |
|---|---|
| `/city pg invite <group> <player>` | Invite a citizen. |
| `/city pg uninvite <group> <player>` | Withdraw the invitation. |
| `/city pg join <group>` / `deny <group>` | Accept or refuse an invitation. |
| `/city pg kick <group> <player>` | Remove a member. |
| `/city pg leave <group>` | Leave a group. |

## Rights and flags

```
/city pg set perm <group> <use|build|attack> <on|off>
/city pg set flag <group> <pvp|fire|blast|nomobspawn> <on|off>
```

- **Rights** apply to group members on the group's plots and chunks. They replace the normal `citizen` rights there.
- **Flags** override the flags of every plot in the group.

## Group fee

`/city pg set fee <group> <amount>` sets a daily fee for every member. A member who cannot pay is removed from the group.

**Raising the fee needs consent.** A higher fee waits 24 hours (server default). Each member must accept it with `/city pg acceptfee <group>` before it takes effect, or they are removed from the group when it does. A lower fee applies immediately.

## See also
- [[Access and Flags|Access-and-Flags]]
- [[Money and Taxes|Money-and-Taxes]]
