# Active Effects

An **Active Effect** is how anything in this system changes a character's numbers — a Perk that
upshifts a skill, armour that adds Toughness, a condition that takes away a Move action. They are
a Foundry feature; this page covers what the Essence20 system adds on top.

> Looking for the list of attribute keys? **[Active Effect Key Reference](Active-Effect-Key-Reference)**.

## Where they live

- **On an Item** — the usual case. Drag the item onto a sheet and its effects come with it. Edit
  them on the item's **Effects** tab.
- **On an Actor** — effects applied directly, including conditions.
- **In a compendium** — the **Conditions** pack and the **Power Ranger Core Rulebook – Applied
  Effects** pack are effects you can drag straight onto a sheet.

An actor's **Effects** tab lists everything currently affecting them. Each effect can be
**enabled** or **disabled** there, which is the first place to look when a number is wrong.

> **Watch for stacking.** Two effects doing the same job both apply. A Ranger proficient in
> several armour types should have exactly **one** of those armour effects enabled at a time — see
> the [FAQ](Essence20-on-Foundry-VTT-FAQ#how-does-armor-work-for-power-rangers).

## Seeing what an effect does

Every effect row carries a **plain-English summary** of its changes — *"Infiltration shifts up
1"*, *"Drivers increase by 1"* — rather than a raw list of schema paths. You do not need to read
`system.skills.infiltration.shiftUp` to know what an effect does.

To see how an effect lands on a particular character, **hover the value it changes**: defences,
Health and movement all show a breakdown of every contribution to the total.

## The Effect Wizard

The wizard builds effects out of game vocabulary instead of schema paths — *"Skills · Infiltration
· Shift · +1"* rather than `system.skills.infiltration.shiftUp / add / 1`.

**Opening it**

- The **Add** button on an Effects tab, or
- an effect sheet's own header menu.

What the Add button does is a per-client setting —
`Configure Settings → Essence20 → Sheets → Adding an Active Effect`:

| Option | |
| --- | --- |
| **Ask** | Choose each time |
| **Wizard** | Straight to the wizard |
| **Blank Effect** | Straight to Foundry's own effect sheet |

**Using it**

Search is the primary path. Type what you want — *"upshift"*, *"toughness"*, *"extra move"* — and
the wizard offers the matching entries; the three dropdowns (group, target, property) are there
for browsing. Each entry shows a summary of what it will write before you commit.

The wizard is **not** a replacement for Foundry's effect sheet. It writes ordinary changes with
core change types, indistinguishable from hand-authored ones, so anyone who already knows the keys
keeps the editor they have.

## Writing keys by hand

Use the [Active Effect Key Reference](Active-Effect-Key-Reference). Two things to know:

- **A typo is silent.** Foundry resolves an unknown key to nothing and moves on, so an effect with
  a mistyped key looks completely normal on the sheet and simply never applies. This is the single
  most common Active Effect bug in this system.
- **Some fields are derived and get overwritten.** Writing to a computed total is legal but
  almost never what you meant — target the `bonus` field instead of the total. The reference marks
  these as read-only.

Contributors: `node scripts/check-effect-keys.mjs` validates every key in `packs/` against the
catalog and reports typos, empty keys and writes to read-only fields. See
[Testing and QA](Testing-and-QA).

## Roll-scoped changes

Many skill-related keys are **roll-scoped**: they apply to the roll being made rather than
permanently to the sheet. These are what feed the
[Roll Options dialog's Automatic Modifiers list](Skills-and-Rolling#automatic-modifiers), where
each one shows up under its own source's name and — for shifts — can be switched off for a roll
it should not apply to.
