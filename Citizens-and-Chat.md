# Citizens and Chat

Inviting people, joining and leaving cities, friends and the city chat.

## Invitations

1. A mayor, or a citizen with the invite right, types `/city invite <player>`.
2. The player sees the invitation with `/city invites` or on the **City** tab.
3. The player accepts with `/city join <city>` or refuses with `/city deny <city>`.

Notes:
- Invitations expire after 2 hours (server default) and survive restarts.
- A city can have a limited number of pending invitations, and so can a player.
- A player who is already in a city cannot be invited.
- `/city uninvite <player>` withdraws an invitation.
- `/city invites` shows the invitations your city **sent** if you are the mayor or have the right, and the invitations you **received** otherwise.

**Open city.** If the city is open (`/city set open on`), anyone may type `/city join <city>` without an invitation.

## Leaving and kicking

- `/city leave` - leave your city. The mayor cannot leave and must delete the city or have an admin appoint a new mayor.
- `/city kick <player>` - remove a citizen. You cannot kick yourself or the mayor.

When a citizen leaves or is kicked:
- their plots return to the city;
- they leave every plot group;
- their ranks and titles are removed.

If someone on your city's criminal list joins your city, they are taken off the list. A prison sentence they are already serving still runs.

## Friends

Friends get the `friend` access rights on **your** plots. See [[Access and Flags|Access-and-Flags]].

| Command | What it does |
|---|---|
| `/citizen friend list` | Your friends. |
| `/citizen friend add <player>` | Add a friend. |
| `/citizen friend remove <player>` | Remove a friend. |

## Player info

`/citizen info [player]` shows information about a player. Without a name it shows you.

## City chat

| Command | What it does |
|---|---|
| `/cc <text>` | Send one message to your city. |
| `/cc` | Switch your chat to city mode: everything you type goes to the city. |
| `/gc` | Switch back to general chat. |

In general chat, your name may show your city tag and the titles the mayor gave you, e.g. `[MyTown] Sir Name the Wise`.

## See also
- [[City]]
- [[Ranks]]
