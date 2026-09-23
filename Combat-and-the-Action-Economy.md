# Combat and the Action Economy

## Initiative

Roll initiative from the sidebar, from the Combat Tracker, or by adding tokens to an encounter.
Some abilities let a different skill stand in for the usual initiative skill; where that applies,
the system offers it.

## The Combat Tracker

The tracker is extended for Essence20. Alongside the usual turn order it shows each combatant's
**conditions** and their remaining **actions** for the turn.

## Actions

Essence20 characters spend **Standard**, **Move** and **Free** actions, plus **Full Actions** that
consume more than one. The system tracks this for you.

- **Budgets** live on the actor, which means an Active Effect can grant "an extra Move action" as
  a one-line change. See [Active Effect Key Reference](Active-Effect-Key-Reference).
- **Spend** is tracked per combatant, per turn, and resets at the start of your turn.
- The **Actions** tab on a sheet shows everything the character can do with its cost, and the
  **Actions** panel shows what has been spent this turn. Each spent action has a *give this action
  back* control for when something is taken back.
- **Trade your Standard action for two Free actions** where the rules allow it.
- At **Speed 1**, a character gets one Move *or* one Standard action, not both — the panel says so.

### How strict do you want it?

`Configure Settings → Essence20 → Action Economy`:

| Mode | Behaviour |
| --- | --- |
| **Off** | No tracking |
| **Track** *(default)* | Count and display, never block |
| **Warn** | Ask before overspending |
| **Strict** | Block actions the actor cannot afford |

Most compendium items do not yet declare an action cost, so **Track** is the recommended setting.

### Charging movement

**Charge Token Movement** (off by default) spends the Move action when a token is dragged on its
own turn and measures the distance against its Movement rating. The ruler tells you what a drag
will cost — including when Pushing would be needed, and when the distance is simply out of reach.

Only the client doing the dragging can enforce this, so treat it as a prompt rather than a hard
limit.

> The ruler colours need Foundry's **Token Drag Preview** (`core.tokenDragPreview`) switched on.

### Contingency

Essence20 has no reactions. Where an ability would be one, it is set up in advance as a
**Contingency** — you declare the trigger ("when an enemy enters your reach") and the system holds
it until it fires.

## Conditions

The system ships a full set of Essence20 conditions as status effects, including:

`Acting Smaller` · `Asleep` · `Blinded` · `Can't Take Free Actions` · `Can't Take Move Actions` ·
`Cover` · `Deafened` · `Defeated` · `Defending` · `Frightened` · `Grappled` · `Immobilized` ·
`Impaired` · `Invisible` · `Mesmerized` · `Mode Lock` · `Prone` · `Restrained` · `Stunned` ·
`Total Cover` · `Unconscious`

Plus the two state markers, `Morphed` and `Alt Mode`.

Apply them from the token HUD as usual. Conditions that remove actions — *Can't Take Move
Actions*, *Stunned* — clamp the action budget automatically. A **Conditions** compendium is
included if you want to drag them somewhere.

## The Scene Clock

A great many abilities are "once per scene" or "once per encounter". The system tracks both
against explicit counters the **GM advances**, which works identically in and out of combat — a
once-per-scene Perk used in a roleplay scene is correctly spent.

| Counter | Advances when |
| --- | --- |
| **Scene** | the GM says a new scene has begun |
| **Encounter** | the scene advances, and (by default) whenever a combat ends |

The GM advances the clock from the **Story Points** tracker, which also carries the current scene
label. Whether combat ending starts a new encounter is a setting —
`Combat End Starts a New Encounter`, on by default.

> This is deliberately not tied to Foundry Scenes. A Foundry Scene is a *map*: a dungeon on one
> map is many narrative scenes, and a chase across three maps is one.

## Vehicles in combat

Vehicles, Zords and Megaforms have their own Actions tabs and crew rules. See
[Threats, NPCs and Vehicles](Threats-NPCs-and-Vehicles).
