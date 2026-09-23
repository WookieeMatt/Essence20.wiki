# World Setup and Settings

Everything under `Configure Settings → Essence20`, grouped the way the settings page groups it.

---

## Game Line

**Game Line** — G.I. Joe · My Little Pony · Power Rangers · Transformers · Welcome to Night Vale,
or *All*.

This is the first thing to set in a new world. It:

- names the Party sheet (a "Squad" in G.I. Joe);
- decides whether the Party sheet offers **Requisition**;
- switches off the other lines' sourcebooks, so the Compendium Browser only shows content for
  the game you are running;
- names the shared points pool (Story or Friendship).

Individual books can be turned back on under **Configure Sourcebooks** — a Transformers/G.I. Joe
crossover is a supported thing to want.

## Compendium Browser

**Configure Sourcebooks** — tick exactly which of the 30-plus books this world draws on. This
filters the [Compendium Browser](Compendiums-and-Sourcebooks) and nothing else; the packs
themselves are always installed.

## Book Descriptions

**Import Descriptions** — fill in compendium item descriptions from a rulebook PDF you own. See
[Importing Content](Importing-Content#book-description-importer).

## Adventures

**Import Adventure** — turn an adventure PDF you own into Journal Entries, Scenes, Threats and
Roll Tables. See [Importing Content](Importing-Content#adventure-importer).

## Story Point Tracker

| Setting | Scope | |
| --- | --- | --- |
| **Who can access the SPT?** | World | Everyone · GM only |
| **Display GM Points to Players** | World | Default on |
| **Dialog display behavior** | Client | Always show · Never show · Allow toggling |
| **Display chat messages** | World | Whether spends post to chat |
| **Name for points** | World | Story · Friendship |

See [Story Points](Story-Points).

## Combat

| Setting | Scope | |
| --- | --- | --- |
| **Action Economy** | World | Off · **Track** (default) · Warn · Strict |
| **Charge Token Movement** | World | Spend the Move action when a token is dragged on its own turn. Off by default; advisory, not authoritative. |
| **Combat End Starts a New Encounter** | World | On by default. Refreshes once-per-encounter abilities when a combat ends; once-per-scene abilities are unaffected. |

See [Combat and the Action Economy](Combat-and-the-Action-Economy).

## Sheets

### Appearance

**Default sheet theme** *(per client)* — the frame and colour treatment used by every sheet, app
and dialog in the system.

| Theme | |
| --- | --- |
| **Sci-fi** | The default |
| **Pony** | For My Little Pony games |

The theme combines with Foundry's own light/dark colour scheme, so there are four looks.

### Adding an Active Effect

**Adding an Active Effect** *(per client)* — what the **Add** button on an Effects tab does:

| Option | |
| --- | --- |
| **Ask** | Choose each time |
| **Wizard** | Go straight to the [Effect Wizard](Active-Effects#the-effect-wizard) |
| **Blank Effect** | Go straight to Foundry's own effect sheet |

## Threats

**Grown form Health carry-over** — how a Threat's Health carries across when a token is swapped
between its Normal and Grown forms. See
[Threats, NPCs and Vehicles](Threats-NPCs-and-Vehicles#make-my-monster-grow).

---

## Recommended companion settings

| Setting | Where | Why |
| --- | --- | --- |
| **Token Drag Preview** | Foundry core | Needed for the action-economy movement ruler colours |

## Permissions

Nothing in this system needs a non-default Foundry permission. Placing a persistent **area of
effect** uses Foundry's Region creation permission, which already defaults to the Player role in
v14; targeting-only areas write nothing to the scene and need no permission at all.
