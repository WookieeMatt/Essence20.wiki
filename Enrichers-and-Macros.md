# Enrichers and Macros

## `@Check[…]` — Skill Test links in text

Anywhere Foundry renders rich text — journal entries, item descriptions, chat — you can write a
clickable Skill Test.

```
@Check[skill=technology dif=15]
@Check[skill=athletics defense=toughness]
@Check[skill=alertness spec=investigation]
@Check[skill=infiltration dif=17]{Slip past the guard}
```

| Parameter | |
| --- | --- |
| `skill=` | A skill key, lower camelCase — `technology`, `animalHandling`, `streetwise` |
| `dif=` | A flat difficulty |
| `defense=` | Roll against a target's Defence instead of a flat DIF — `toughness`, `evasion`, `willpower`, `cleverness` |
| `spec=` | Apply a Specialization; use the slug form, e.g. `underTheRadar` |
| `{…}` | A custom label in place of the generated one |

**The DIF is hidden from players.** A GM sees *"Technology Skill Test (DIF 15)"*; a player sees
*"Technology Skill Test"*. Clicking it rolls with the character they have selected.

Each link also carries a **send to chat** control for the GM, which posts the link itself rather
than pre-rendered HTML — so every player's client renders it with their own permissions, and the
DIF stays hidden.

## Item macros

Drag any rollable item from a sheet onto the hotbar to get a macro for it. The generated macro is:

```js
game.essence20.rollItemMacro("<itemId>", "<itemName>");
```

## The `game.essence20` API

| | |
| --- | --- |
| `Essence20Actor` · `Essence20Item` · `Essence20Combat` · `Essence20Combatant` | The system's document classes |
| `CompendiumBrowser` | `new game.essence20.CompendiumBrowser().render(true)` |
| `rollItemMacro(itemId, itemName)` | What hotbar item macros call |
| `toggleEffectMacro(...)` | Toggle an Active Effect from a macro |
| `auditEffectCatalog()` | **Developer tool.** Cross-checks the Effect Wizard's catalog against the actor data models, in both directions |
| `probeClobberedKeys()` | **Developer tool.** Applies each numeric key to a throwaway actor to catch fields that derived data silently overwrites. Creates and deletes an Actor. |

`CONFIG.E20` holds the system's constants — skill lists, shift ladders, item type groupings,
status effects.

## Useful macro snippets

**Is this actor morphed or transformed?**

```js
actor.statuses.has("morphed")
actor.statuses.has("altMode")
```

Both are real status effects, so they also show on the token, in the Combat Tracker and on the
Effects tab. See
[Powers, Spells and Morphing](Powers-Spells-and-Morphing#morphing-and-transforming).

**Animate a token image change on morph/transform** — there is a Sequencer + JB2A macro in the
[FAQ](Essence20-on-Foundry-VTT-FAQ#using-a-macro-to-animate-token-transformations).

**Audit the effect catalog after editing it**

```js
game.essence20.auditEffectCatalog();
```

Or set `CONFIG.debug.essence20Catalog = true` before a world loads to have it run automatically.
It is off by default because the output is noise for anyone who is not editing the catalog.
