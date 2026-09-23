# Automating a Perk

Several hundred Perks, Powers, Focus features and Role abilities in this system are mechanically
automated, and they all follow the same shape. This page is that shape.

## The pattern

**One file per ability**, named after it, in `module/helpers/`, with a `.test.js` beside it.

```
module/helpers/lucky-charm.mjs
module/helpers/lucky-charm.test.js
```

The file exports the functions that implement the ability. Nothing else in the codebase knows how
that ability works.

## Start with the header comment

This is not optional decoration — it is the most important part of the file, and matching the
existing style is the single most useful thing a new contributor can do.

A good header states:

1. **The ability's name, source book and page.**
2. **A quotation of the printed rule.**
3. **How it is built**, and which existing pattern it follows.
4. **What was deliberately *not* built, and why.**

That last point matters more than it looks. An ability that does the wrong thing is worse than one
that does nothing, because the player stops checking. When part of a rule cannot be enforced —
no day-boundary event exists, there is no Group Skill Test mechanic, the fictional trigger is
narrower than anything the code can see — say so in the header and leave that part to the table.

```js
/**
 * Lucky Charm (Finster's Monster-Matic Cookbook, Sorcerous Power, p.276): "DIF 12 Performance
 * (Rituals) Skill Test in a 1-hour ritual to recreate the effects of the Luck General Perk for
 * the rest of the day."
 *
 * The Luck General Perk is already a working `system.reroll` config, so "recreate its effects"
 * writes to this item's own `system.reroll.enabled` rather than inventing a second, parallel
 * reroll mechanism.
 *
 * "For the rest of the day" has no turn-off hook — no day-boundary event exists anywhere in this
 * codebase — so it stays enabled until a GM disables it again.
 */
```

## Finding the Perk on an actor

Perks are identified by their **compendium UUID**, not their name.

```js
import { findPerk, actorHasPerk } from "./perks.mjs";

const LUCKY_CHARM_ID = "Compendium.essence20.finster_s_monster_matic_cookbook.Item.xxxxxxxx";

if (actorHasPerk(actor, LUCKY_CHARM_ID)) { … }
```

`findPerk()` when you need the item's own data (a choice, a level); `actorHasPerk()` when you only
need to know it is there.

> **Gotcha.** A dropped item records its origin as either `flags.core.sourceId` *or*
> `_stats.compendiumSource` depending on when and how it was created. `findPerk()` checks both.
> Never write your own lookup that checks only one.

## Choose where it hooks in

| The ability… | Hook it into |
| --- | --- |
| modifies a roll automatically | `dice.mjs#_getAutomaticCombatModifiers` — and call `addSource()` |
| offers a choice at roll time | a Roll Options dialog control (`templates/dialog/roll-dialog.hbs`) |
| grants a reroll | a `system.reroll` config on the item — the [reroll engine](#rerolls) reads it |
| fires on a successful hit or critical | `dice.mjs`'s post-hit processing |
| needs an explicit button | a sheet action — see [Use buttons](#use-buttons) |
| is a passive numeric change | an **Active Effect** on the compendium item, no code at all |
| is one of the rules' own named combat actions | `module/helpers/named-actions.mjs` |

**Prefer an Active Effect.** If the ability is "+1 Toughness" or "upshift Infiltration", put it in
the compendium item's effects and write no JavaScript. See
[Active Effects](Active-Effects) and the
[key reference](Active-Effect-Key-Reference).

## Automatic roll modifiers

Anything that changes a roll must record **where it came from**:

```js
addSource('informedAccuracy', findPerk(actor, INFORMED_ACCURACY_ID)?.name ?? 'Informed Accuracy',
  { shiftUp: 1 });
```

`addSource()` never changes the totals — it runs alongside them — but it is what puts your Perk's
name in the Roll Options dialog's **Automatic Modifiers** list, where a player can see why their
shift-up number is what it is and, for shift sources, switch it off for a roll it should not apply
to.

**A modifier without an `addSource()` call is a bug.** It will silently fold into an opaque total.

Edge and Snag sources are recorded the same way but are informational — they annotate the existing
Edge/Snag radio rather than adding a second, overlapping toggle.

## Use buttons

For an ability the player must explicitly take, add a sheet action:

1. Register the action in `module/sheets/base-actor-sheet.mjs`'s `actions` map.
2. Export the handler from your helper.
3. Add the control to `templates/actor/parts/items/perk/details.hbs`, guarded so it only shows for
   that Perk.

If the action costs a Standard/Move/Free action, declare the cost so the
[action economy](Combat-and-the-Action-Economy) can spend it. Handlers run **after** the cost has
been paid, so a refused or unaffordable action never reaches yours.

## Rerolls

Do not write reroll bookkeeping. The engine in `module/helpers/reroll.mjs` handles usage tracking,
reset windows, resource costs and preconditions; it reads its config off whichever item carries
it, with the schema in `module/data/reroll-schema.mjs`. Add the config to your compendium item and
the rest is done.

## Once per scene / once per encounter

Use the scene clock, not `game.combat`:

```js
import { hasUsedThisEncounter } from "./perks.mjs";
```

These counters work identically in and out of combat, which is the point — an older pattern
stamped uses with `game.combat.id` and silently treated once-per-scene abilities as unlimited
during roleplay. See
[Combat and the Action Economy](Combat-and-the-Action-Economy#the-scene-clock).

## Banked bonuses

"Bank a bonus now, spend it on a later roll" is an established pattern:
`bankPendingBonus` / `getPendingBonus` / `clearPendingBonus` in `perks.mjs`, with consumption in
`dice.mjs#_getAutomaticCombatModifiers`. See `module/helpers/banked-buffs.mjs`.

## Markers the system does not enforce

Some rules have no mechanism behind them — "the vehicle's Movement is reduced to 0 until the
driver restarts the engines", when nothing anywhere restarts an engine. The idiom here is a
**plain, visible marker flag** that a GM manages by hand, documented as such in the header, rather
than a half-enforcement that surprises people. See `module/helpers/undo-engine.mjs`.

## Tests

Every helper gets a `.test.js`. They run under plain Node with Foundry mocked
(`module/jest.setup.js`), so keep the pure decision-making separate from the `actor.update()`
calls around it — the pure part is what you test.

This is also a CI requirement, not just good practice: `module/helpers/` is inside the Jest
coverage globs, so adding an uncovered helper can fail the build on coverage. See
[Testing and QA](Testing-and-QA).

## Before you open the PR

```bash
npm run lint
npm test
node scripts/check-effect-keys.mjs      # if you touched pack effects
```
