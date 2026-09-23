# Skills and Rolling

## Essences and skills

Every character has four **Essences** — Strength, Speed, Smarts and Social — and each skill
belongs to one of them. Two skills (**Spellcasting** and **Weird**) can draw on more than one
Essence, and the system supports splitting their cost across several.

A skill's rating is a **shift** on the die ladder rather than a flat bonus. Shifting a skill up
makes its die bigger; shifting it down makes it smaller.

## The Skill Picker

The **Skill Picker** is the one place to set every skill's shift. Open it from the gear icon
beside an Essence heading on the **Skills** tab of a sheet — its tooltip reads *Set skill shifts
and track Essence points spent*.

It gives you:

- every skill in a single grid, grouped by Essence;
- a **live per-Essence spend tally**, so you can see at a glance whether you have overspent;
- **Specializations** — add or remove them inline, choosing a listed one or typing a custom name;
- split spending for the two "any-Essence" skills, Spellcasting and Weird;
- an **attribution** readout showing where each rank actually came from — your Origin, your Role,
  a Perk, an Active Effect or your own spend.

It works for NPCs as well as player characters.

## Rolling

Click a skill name — on the Skills tab, in the sidebar's short list, or on a weapon's roll button
— to open the **Roll Options** dialog.

### What the dialog offers

| Control | What it does |
| --- | --- |
| **Shift Up / Shift Down** | Temporary shifts for this roll only |
| **Edge / Snag** | Roll an extra d20 and keep the better (Edge) or worse (Snag) result |
| **Specialization** | Apply a Specialization you have in this skill |
| **Crit on a d2** | Where an ability allows it |

### Automatic modifiers

Under **Automatic Modifiers**, the dialog lists every modifier the system has worked out for you
— from Perks, Active Effects, conditions, gear and circumstances — **each with its own labelled
source**, so you can see *why* a bonus is there.

- Shift-up and shift-down sources are listed individually and can each be **switched off** if
  they do not apply to this particular roll.
- Edge and Snag sources annotate the Edge/Snag control itself rather than adding a separate row.

A second section, **Available Effects (currently inactive)**, shows things that *could* apply but
are not switched on — a reminder rather than an automatic bonus.

> If a modifier you expect is missing, the usual cause is that the Perk granting it has not been
> dragged onto the sheet, or its Active Effect is disabled on the **Effects** tab.

### Rerolls

Many Perks grant a reroll — Luck, Cheer, In My Sights, Power Infusion, Driving Strike and others.
These are all driven by one engine, so they behave consistently: after a roll resolves, a button
appears on the chat card offering the reroll, the system tracks the grant's usage against its
own reset window (once per scene, per encounter, per day) and spends any resource the Perk
requires.

See [Combat and the Action Economy](Combat-and-the-Action-Economy#the-scene-clock) for how
"once per scene" and "once per encounter" are tracked.

## Reading the result

The chat card shows the dice, the total, and — for an attack — the outcome against each target's
Defence. An area attack rolls **once** and compares that single result against every target in
the area, as the rules require; see
[Powers, Spells and Morphing](Powers-Spells-and-Morphing#areas-of-effect).

## Skill Tests in text

Journal entries and item descriptions can carry clickable Skill Test links:

```
@Check[skill=technology dif=15]
@Check[skill=athletics defense=toughness]
@Check[skill=alertness spec=investigation]{Spot the tail}
```

The DIF is hidden from players and shown only to the GM. See
[Enrichers and Macros](Enrichers-and-Macros).
