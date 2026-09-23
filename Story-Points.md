# Story Points

The Story Point Tracker is a floating panel that holds the table's shared points. Depending on the
Game Line it is called **Story Points** or **Friendship Points**.

## Where the points live

The shared pool lives **on a Party ("Squad") actor** — specifically the one pinned as **primary**
— not in a world setting. That is deliberate: an Actor is something you can give a player
*permission* on, and a world setting is not.

What that buys you:

- **Owners write directly.** Any player with ownership of the primary Party can spend from the
  pool themselves, with no round trip.
- **Everyone else relays to the GM**, who applies the change.
- A world always has a primary Party. The **last Party cannot be deleted**, only a GM can delete
  the primary, and deleting it hands both the pin and the points to the next one.

See [Parties and Squads](Parties-and-Squads).

## The two pools

| Pool | |
| --- | --- |
| **Story / Friendship Points** | The players' shared pool |
| **GM Points** | The GM's own pool. The GM gains one when a player Critically Succeeds. |

Whether players can see the GM's pool is a setting (**Display GM Points to Players**, on by
default).

## Spending

The tracker offers the standard spends as buttons, each posting a chat line so the table can
follow along:

- **Get a clue** — the GM gives you a clue when you are stumped
- **Borrow equipment** — temporary access to a minor piece of equipment useful in the scene
- **Roll as if Specialized**
- **+1 Defence against this attack** — offered *after* the roll, so a hit can become a miss
- **Act while Defeated** — take your turn this round as though you were not

Line-specific spends appear where they apply:

- **Grid Power bloom** (Power Rangers) — one Story Point per team member; every member gains 1d2
  Personal Power up to their maximum.
- **Friendship Circle** (My Little Pony) — spend a Friendship Point as a Standard action to form a
  Circle; every pony may spend one to move within 30 feet and join, each adding one to the
  Circle's shared pools for upshifts, healing and Lending Assistance. The Circle lasts until the
  end of the former's next turn.

## The Scene Clock

The tracker is also where the GM advances the **Scene** and **Encounter** counters that
once-per-scene and once-per-encounter abilities are measured against, and where the current scene
label is set. See
[Combat and the Action Economy](Combat-and-the-Action-Economy#the-scene-clock).

## Settings

`Configure Settings → Essence20`, Story Point Tracker group:

| Setting | |
| --- | --- |
| **Who can access the SPT?** | Everyone, or GM only |
| **Display GM Points to Players** | |
| **Dialog display behavior** | Always show · Never show · Allow toggling |
| **Display chat messages** | Whether spends post to chat |
| **Name for points** | Story or Friendship |

`Dialog display behavior` is per-client; the rest are world settings.
