# Interface

Everything you can do by command you can also do in the mod window. The window buttons send the same chat commands.

## Main window - L

Press **L** to open or close the window. You can rebind the key in the game's controls settings ("Claims Extended window").

Tabs appear only when they are useful to you. A citizen without ranks sees fewer tabs than the mayor.

| Tab | Shown to | What's inside |
|---|---|---|
| **City** | everyone | Without a city: found one, see invitations. With a city: treasury, fee, emblem, citizens, invites, leave or delete. |
| **City rules** | mayor, or anyone with a `CITY_SET_*` right | Access table, flags, open/closed, invite message. |
| **Plot you stand in** | everyone | Info on the current plot; buy, sell, rename, fee, type, rights and flags. Updates as you walk. |
| **Land: select and claim** | citizens | Claim chunks, outposts, extra chunks; selection tools; create, extend, resize, cut, delete plots. |
| **You** | everyone | Banner and marker toggles, prison and ransom, friends, invitations. |
| **Ranks** | depends on rank rights | Create, delete, grant, revoke ranks; edit their rights. |
| **Groups** | citizens | Plot groups. |
| **Log** | citizens | City log (needs the log right) and the daily message. |
| **Coat of arms** | mayor, or `CITY_SET_EMBLEM` | Emblem editor. |
| **Summon** | citizens, if summoning is enabled | Summon points and teleport. |
| **Prison** | mayor, or prison rights | Criminals and cells. |
| **Prices** | when an economy is installed | What land and upkeep cost. |

When an action costs money, an **Agree** button appears in the window. It does the same as typing `/agree`.

A few things exist only as commands: renaming the city, its color, titles, deposit/withdraw and chat modes.

## Boat window - Ctrl + B

Look at your boat and press **Ctrl + B** to choose who may steer it. See [[Boats]].

## World map layer

The world map has a **Plots** layer:
- city territories are filled with the city color;
- plots are sliced by height around you, so you see the floor you are on;
- hatching means there are plots only above or below you;
- hovering over a spot shows its city and plot.

## Plot markers and highlights

While you hold the **claim wand**, you see:
- nearby plots (your city, other cities, the plot you stand in, each in its own shade);
- markers above plots showing their flags and whether you may use or build there;
- your selection and the territory borders.

Commands:
- `.cxmarkers` - show the markers even without the wand. Type it again to go back.
- `/city borders on|off` - show territory borders without the wand.
- `/city sel show|hide` - show the selection and nearby plots without the wand.

## Entry banner

When you walk into a city, its name shows on screen. Entering a plot shows the plot's name, and leaving a city shows "Wilderness". `.cxbanner` turns the banner on or off.

Client-side settings (banner, markers) are saved in `canclaimsextended_client.json` and survive restarts.

## See also
- [[Quick Start|Quick-Start]]
- [[Command Cheat Sheet|Player-Commands]]
