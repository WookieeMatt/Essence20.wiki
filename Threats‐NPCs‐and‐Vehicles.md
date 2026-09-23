# Threats, NPCs and Vehicles

Six actor types besides the Player Character.

| Actor | For |
| --- | --- |
| **NPC** | Threats and named NPCs |
| **Companion** | Animal companions, sidekicks, and anything that fights alongside a PC |
| **Vehicle** | Anything crewed |
| **Zord** | Power Rangers Zords |
| **Megaform** | Megazords and Combiners |
| **Party** | The team itself — see [Parties and Squads](Parties-and-Squads) |

---

## NPCs and Threats

Tabs: **Threat** · **Actions** · **Contact** · **Alt Mode** · **Effects** · **Notes**.

The NPC sheet is deliberately compact — Essence scores and a skill list rather than the full
Skills grid — but it takes the same items a PC does, and it uses the same
[Skill Picker](Skills-and-Rolling#the-skill-picker) for setting shifts.

**Threat Powers** are their own item type, with chips for Action Type, Cost and Limited use.

The fastest way to build one is to paste the stat block: see
[Importing Content](Importing-Content#stat-block-importer).

### Make My Monster Grow

The Sorcerous Power *Monster… Grow!* turns an allied Threat from its Normal to its Grown version
as a combined Standard and Move action. The system handles this two ways:

1. **If the Threat has a linked Grown form** — a separate Actor with its own stat block, built by
   the **Grow** dialog and cross-linked to the Normal one — the targeted **token is swapped** to
   it. This is what the books actually describe: a Grown form is its own stat block.
2. **Otherwise**, the Threat's own Size flips to Gigantic — the classic kaiju-scale reading, the
   size Zords and Megazords are built to fight. The original Size is saved, so toggling back
   restores it exactly.

How Health carries across the swap is a setting: `Configure Settings → Essence20 → Threats →
Grown form Health carry-over`.

---

## Companions

Tabs: **Main** · **Actions** · **Effects** · **Notes**. A Companion is a simplified actor that
still rolls, takes damage and carries items.

---

## Vehicles

Tabs: **Main** · **Actions** · **Passengers** · **Effects** · **Notes**.

Drag actors onto the **Passengers** tab and assign each a role:

| Role | |
| --- | --- |
| **Driver** | Rolls the vehicle's Driving Tests |
| **Gunner** | Operates hardpoint weapons |
| **Passenger** | Along for the ride |

The sheet enforces each position's capacity, and tells you if a change would leave more crew
aboard than the new configuration allows. Driver and passenger counts can be raised by an Active
Effect — see [Active Effect Key Reference](Active-Effect-Key-Reference).

Vehicle weapons use the same **Hardpoint** rules as personal gear; see
[Gear and Equipment](Gear-and-Equipment#hardpoints-and-load-out).

---

## Zords

Tabs: **Main** · **Actions** · **Passengers** · **Effects** · **Notes**.

A Zord is a Vehicle with **Zord Features** and a link back to the Rangers who pilot it — a PC's
**Zords** tab lists the ones they are tied to. Zords can be repaired, and many Grid Powers and
Role abilities reach into them.

---

## Megaforms

Tabs: **Main** · **Actions** · **Combiners** · **Effects** · **Notes**.

A Megaform is the combined form. It comes in two flavours:

- a **Megazord**, made of Zords, and
- a **Combiner**, made of other actors.

Link its participants on the **Combiners** tab. The Megaform then derives its stats from them,
and the system handles the pieces that depend on knowing who is currently part of it —
**damage distribution** across participants and **Stun healing** redirected to the right actor.

**Megaform Traits** are their own item type.
