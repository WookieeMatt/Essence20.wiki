# Parties and Squads

Foundry core has no concept of a party. Essence20 adds one, because several things in these games
belong to the **team** rather than to any one character: the Story Point pool, Requisition, and
the team's mission-critical kit.

## The Party actor

A **Party** is an actor type like any other. What it is called follows the world's Game Line:

| Game Line | Called |
| --- | --- |
| G.I. Joe | Strike Team |
| Power Rangers | Ranger Team |
| Transformers | Cell |
| My Little Pony | Friend Group |
| Welcome to Night Vale | Community |
| *(none set)* | Generic |

### Tabs

| Tab | |
| --- | --- |
| **Roster** | Drop Player Character actors here to build the team |
| **Requisition** | G.I. Joe only — see below |
| **Mission Critical** | The team's shared equipment package |
| **Effects** | Active Effects on the party as a whole |
| **Notes** | |

## In the Actors sidebar

Party actors render as **expandable folders** at the top of the Actors tab, with their members
nested inside.

- **Click** the folder to expand or collapse it.
- **Drop a PC** onto the folder to add them to the squad.
- **Drag a member out**, right-click → *Remove from squad*, or use the eject button to remove.
- **Pin as the primary squad** floats one squad to the top with an accent.

## The primary Party

One Party is the **primary**, and it holds the table's shared **Story Points**. That is why the
pool lives on an actor rather than in a world setting: an actor is something a player can be given
*ownership* of, so an owner can spend directly instead of asking the GM to do it.

The system keeps a primary Party in existence:

- a world with no Party gets one the first time a GM connects, made at least visible to players;
- **the last Party cannot be deleted** — create another first;
- **only a GM can delete the primary**;
- a GM deleting the primary hands both the pin and the points to the next Party.

See [Story Points](Story-Points).

## Requisition

In a G.I. Joe game, gear is issued rather than bought, and that is squad business. The
**Requisition** tab appears on the Party sheet when the world's Game Line is G.I. Joe.

**How it works**

- Drop a weapon or armour onto a member's row to requisition it for them.
- If the member is **Qualified** in the item, they simply take it — no Test, no attempt spent.
- If they are **Trained**, a **Requisition Test** is rolled against the item's Availability.
- If they are neither, the item cannot be requisitioned at all and the sheet says so.
- Only weapons and armour can be requisitioned; other items carry no Availability to roll against.

**Attempts** are a squad resource. You can set the reset target by hand, or switch on
**Auto (3 × roster)** to make it three attempts per Player Character on the Roster.

**Which skill** the Test uses:

| Item | Skill |
| --- | --- |
| Weapon | Targeting |
| Armour granting Toughness | Athletics |
| Armour granting only Evasion | Acrobatics |

The rules also allow Might and Finesse respectively — adjust in the roll dialog, or roll that
skill by hand instead.
