# Automating a Perk

Over two thousand Perks, Powers, Focus features, Role abilities and pieces of gear in this system are mechanically
automated. Almost all of them are automated **as data**: rules stored on the compendium item itself, run by the rules
engine in `module/rules/`. Hand-written code is kept for real subsystems — and the code itself is reached through rules
wherever it can be.

This page is the contributor's view. For what each rule kind does and how the editor works, see
**[The Rules Editor](Rules-Editor)**.

## Pick the lightest tool

| The ability… | Build it as |
| --- | --- |
| is a flat, always-on stat change ("+1 Toughness", "upshift Infiltration") | an **Active Effect** on the item — [Active Effects](Active-Effects) |
| changes rolls, Defenses, damage or numbers under a condition | **rules** on the item — e.g. `RollModifier`, `Defense`, `DerivedStat` |
| is a button the player presses, or happens on an event | a `Use`, `Trigger` or `Reaction` rule with [steps](Rules-Editor#steps) |
| asks the player to choose once | a `ChoiceSet` (or a `pickSubPerk` step in an `added` Trigger) |
| needs a condition, step, event or rule kind the engine doesn't have | a **rules plug-in** — [below](#when-the-engine-cant-say-it-yet) |
| is a whole subsystem (summoning, Requisition, a bespoke dialog) | **code** in `module/items/<mechanic>/` or `module/mechanics/` — [below](#when-it-really-is-code) |

**Never key behaviour to a compendium id** when a rule can say it. A rule on the book item works for every copy of it,
for a reflavoured homebrew copy (via **Acts as**), and for anyone's homebrew item built the same way. Code keyed to one
id works for that id only.

## Rules on a compendium item

Compendium items live as JSON in `packs/<pack>/_source/<Item>.json`; the packs are compiled from there with
`npm run build:db` (see [Compendium Workflow](Compendium-Workflow)).

Rules go in a `"rules": [ ... ]` array, as the **first key of `"system"`**, one rule object per line:

```json
"system": {
  "rules": [
    {"type":"RollModifier","label":"Sea Legs","when":["skill:athletics"],"edge":true}
  ],
  "automation": { ... },
```

The quickest way to get the JSON right is to build the rule in Foundry on a world copy of the item — the
[Rules tab](Rules-Editor) shows the summary and every error as you go — then copy it out of **Edit as JSON (advanced)**.

**House rules for pack edits**

- **Insert text; never parse and re-serialise** a pack file (or `lang/en.json`). A JSON round-trip reorders keys and
  reformats the whole file, and the diff becomes unreviewable.
- **Keep each file's line endings.** Don't run `eslint --fix` over files you didn't mean to reformat.
- **No rulebook text** — not in labels, descriptions, notes or comments. Labels are short names in your own words:
  *"Sea Legs"*, *"Related to language (Universal Translator: ↑3)"*. Keep them under ~70 characters.
- **The book is the source of truth.** Check the rule in the PDF before encoding it. When the code, the notes and the
  book disagree, the book wins.
- Leave the compiled databases (everything in `packs/` outside `_source/`) alone in pull requests; they're rebuilt.

**Copies follow their original.** A character's copy of a book item runs the compendium item's rules *live* until it is
given rules of its own (`module/rules/inherit.mjs`). So fixing a rule in the pack fixes every character that already has
the item — no migration needed. There is no fallback to old code: once an item has rules, any id-keyed code for it
should be deleted in the same change.

**The automation badge.** Every item has `system.automation`: a `status` (`full`, `partial`, `manual`) and `notes`
describing, in plain words, what the system does for it and what is left to the table. Update them with the rules.
They show on the item's Description tab and as a badge in its header.

**Stacking.** A rule's own `stacks` wins. Otherwise a Perk that can be taken more than once (`selectionLimit` above 1)
stacks across copies, and anything else counts once. A `stack: "<group>"` on Defense-style rules applies only the
highest in the group.

## When the engine can't say it yet

The engine grows by **plug-ins**: one file per feature in `module/rules/plugins/<area>/`, each registering new pieces
through the engine's `register*` functions. They all load from `module/rules/plugins/index.mjs` (which `essence20.mjs`,
`scripts/check-rules.mjs` and the tests import).

| To add | Call | In |
| --- | --- | --- |
| a rule kind | `registerRuleType` | `rules/types.mjs` |
| a Trigger event | `registerEvent` (and fire it where it happens) | `rules/types.mjs`, `rules/triggers.mjs` |
| a step | `registerStep` | `rules/steps.mjs` |
| a guided form for a step | `registerStepForm` | `rules/editor-spec.mjs` |
| a condition | `registerTag` (with a `phrase`) | `rules/predicate.mjs` |
| a named check | `registerCheck` (and add it to `CHECK_NAMES`) | `rules/predicate.mjs` |
| a formula reference | `registerRef` | `rules/formula.mjs` |
| a step recipient / pick source / item selector / text reference | `registerRecipient`, `registerPickSource`, `registerItemSelector`, `registerTextRef` | `rules/steps.mjs` |

Rules for plug-ins:

- **A header comment documents the parameters** — it's the only reference for a plug-in kind's settings, since only the
  core kinds have guided forms. Look at any file in `module/rules/plugins/` for the shape.
- **Every new condition needs a phrase**, so the Rules tab can say it in English — `registerTag(name, fn, { phrase })`.
  `describe-when.test.js` fails if any pack rule's summary shows a raw tag.
- **New path-keyed settings** (settings whose keys are data paths, like `set` or `add`) go in `PATH_KEYED` in
  `rules/rule-paths.mjs`. Foundry expands dotted keys when it stores a rule; that file flattens them back.
- An unknown condition is never guessed: it becomes a Roll Options dialog switch, off by default. If you need a
  condition the engine can't check, an `ask:` condition is the honest version.

The full history of engine pieces, with examples, is in the repository at `docs/RULES_CONVERSION_GUIDE.md`. The rule
catalogue itself — every kind and its settings — is `module/rules/types.mjs` (with `validateRule`); the original design
is `docs/RULES_ENGINE_PLAN.md`, but where they differ the code is right.

## When it really is code

Some things stay code: creating companions and summons, Requisition, Zord summoning, bespoke dialogs, anything that is
a subsystem rather than a rule. That code lives by mechanic in `module/items/<mechanic>/` (attacks, defenses, forms,
magic, vehicles, zords…) and `module/mechanics/`, and is imported once from `module/items/index.mjs`.

**Plug into the extension points**, not into the core files. `module/mechanics/item-hooks.mjs` offers
`registerPreRoll`, `registerRollSources`, `registerDefenseAdjust`, `registerPostRoll`, `registerHitRider`,
`registerDamageModifier`, `registerAfterDamage`, `registerTurnStart` / `registerTurnEnd` / `registerRoundStart`,
`registerRest` and more — each called from exactly one place in the system, each wrapped so one broken extension can't
stop a roll.

**Prefer a rule kind that code reads** over code that checks an id. Many plug-in kinds exist only to be read by a
subsystem (e.g. `SummonTime` for Zord timing, `KitOption` for kits): the item says *what* in data; the subsystem does
it.

**Start with the header comment.** It states the ability's name, book and page; how it's built and which pattern it
follows; and what was deliberately **not** built, and why. An ability that silently does the wrong thing is worse than
one that does nothing, so say where the table takes over.

**Finding the item on an actor:** by its compendium source, never its name. `sourceOf(item)`
(`module/items/shared/item-lookups.mjs`) reads it correctly — an item records its origin in `flags.core.sourceId` *or*
`_stats.compendiumSource` depending on how it was made, and `flags.essence20.rulesSource` for an item that *acts as*
another. `findPerk` / `actorHasPerk` in `module/mechanics/characters/perks.mjs` build on it.

**Roll modifiers show their source.** Anything that changes a roll must appear by name in the Roll Options dialog's
Automatic Modifiers list. Rules do this for you. Code feeding `dice.mjs` records it with `addSource(...)`; a modifier
without one is a bug — it folds silently into an opaque total.

**Once per scene / encounter / mission** uses the Scene Clock (a rule's `limit: { per: ... }`, or
`hasUsedThisEncounter` in code), never `game.combat` — so it works the same in and out of combat. See
[Combat and the Action Economy](Combat-and-the-Action-Economy#the-scene-clock).

**From a module.** A module can add its own behaviour without touching the system:
`game.essence20.registerRuleHelper(name, hooks)` registers a helper (hooks: `rollSources`, `derived`,
`defenseAdjust`, `damageTaken`, `hitRider`), and a `Code` rule on an item names it.

## Tests

Pack rules are tested from the pack itself: the conversion tests in `module/rules/` (e.g. `conv15-uses.test.js`) load
an item from `packs/<pack>/_source/`, give it to a stand-in actor, and assert what it does — the same behaviour the
book describes. Add yours beside the batch it belongs with.

Plug-ins and code get their own `.test.js` beside the file. Tests run under Node with Foundry mocked
(`module/jest.setup.js`); keep the decision-making pure and separate from the `actor.update()` around it. New files under
the covered folders (`module/rules`, `module/mechanics`, `module/items`, `module/documents`…) **need** tests — CI has a
coverage floor. See [Testing and QA](Testing-and-QA).

## Before you open the PR

```bash
node node_modules/eslint/bin/eslint.js module/ --ext .js,.mjs --rule "linebreak-style: off"
node scripts/check-rules.mjs            # every pack rule and prerequisite against the catalogue
node scripts/check-effect-keys.mjs      # if you touched pack effects
npm test
```

ESLint here has no `no-undef`: a missing import passes lint, so make sure the tests exercise what you touched, and
remove imports that become unused. `check-rules.mjs` runs in CI and fails on an unknown setting, a bad formula, an
unknown condition or a missing required setting; a rule kind this version doesn't know is a warning, and is kept.
