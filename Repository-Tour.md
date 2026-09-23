# Repository Tour

What lives where, and which file to open first.

```
essence20/
├── system.json          manifest: packs, document types, compatibility
├── template.json        legacy data template
├── gulpfile.mjs         pack compile / extract
├── module/              all the JavaScript
├── templates/           Handlebars
├── sass/                styles (source)
├── css/essence20.css    styles (build artifact — never edit)
├── lang/en.json         every string in the system
├── packs/               compendium content
├── tours/               guided tour definitions
├── scripts/             content and manifest checkers
├── macros/              smoke-test macros
└── docs/                design plans and QA checklists
```

## `module/`

| Path | |
| --- | --- |
| `essence20.mjs` | The entry point. Registers everything: document classes, sheets, data models, `CONFIG.E20`, the `@Check` enricher, hooks, `game.essence20`. Start here. |
| `settings.js` | Every world and client setting, plus the settings-page grouping |
| `dice.mjs` | The roll pipeline. Large. Where automatic modifiers are computed and `addSource()` records them. |
| `chat.mjs` | Chat card rendering and the buttons on it (rerolls, damage application) |
| `migration.mjs` | World migrations |

### `module/documents/`

Subclasses of Foundry's documents: `actor.mjs`, `actors.mjs` (the collection, including
`game.actors.party`), `item.mjs`, `combat.mjs`, `combatant.mjs`, `token.mjs`.

`actor.mjs` is where derived data is prepared — defences, health, movement, action budgets — and
where `_onUpdate` fires the morph/transform signals.

### `module/data/`

DataModels. `data/actor/` one per actor type, `data/item/` one per item type, plus shared schema
pieces (`aoe-schema.mjs`, `duration-schema.mjs`, `reroll-schema.mjs`, `attack-schema.mjs`).

Adding a type? See [Adding an Actor Type](Adding-an-Actor-Type) /
[Adding an Item Type](Adding-an-Item-Type).

### `module/sheets/`

One sheet class per actor type, plus `base-actor-sheet.mjs` (shared behaviour and actions) and
`item-sheet.mjs`. Tabs are declared as `static TABS`.

### `module/sheet-handlers/`

The drag-and-drop and orchestration layer — what happens when you drop a Role on a sheet, change a
Level, attach an upgrade to a weapon. Fifteen files, mostly `actor.update()` sequencing.

This layer is intentionally light on unit tests; see `docs/QA_PLAN.md` for why, and
[Testing and QA](Testing-and-QA).

### `module/apps/`

ApplicationV2 windows: the Skill Picker, Compendium Browser, Effect Wizard, Roll Options dialog,
Story Points tracker, the three importers, the various selectors, and
`essence20-actor-directory.mjs` (the Party-aware Actors sidebar).

### `module/helpers/`

The largest folder, and it holds two different kinds of thing:

1. **Infrastructure** — `config.mjs` (`CONFIG.E20`: every enum in the system), `effect-catalog.mjs`
   (the Active Effect vocabulary), `action-economy.mjs`, `scene-clock.mjs`, `story-points.mjs`,
   `party.mjs`, `reroll.mjs`, `aoe-targeting.mjs`, `enrichers.mjs`, `utils.mjs`.
2. **One file per automated ability** — several hundred of them, each named after the Perk, Power
   or Role feature it implements, each with a `.test.js` beside it. See
   [Automating a Perk](Automating-a-Perk).

### `module/tours/` and `module/canvas/`

Tour registration and the token ruler.

## `templates/`

| Path | |
| --- | --- |
| `actor/headers/` | Per-actor-type sheet headers |
| `actor/sidebars/` | Per-actor-type sidebars |
| `actor/tabs/` | Shared tabs (actions, effects, notes) |
| `actor/parts/main/` | The body of each tab |
| `actor/parts/items/<type>/` | `container.hbs` and `details.hbs` per item type — see [Item Containers and Chips](Item-Containers-and-Chips) |
| `actor/parts/misc/` | Shared fragments: defences, health, movement, initiative, action economy |
| `item/` | Item sheets |
| `app/`, `dialog/`, `chat/`, `hud/`, `sidebar/` | Everything else |

Partials are registered in `module/helpers/templates.mjs`. A new `.hbs` that is not listed there
will not load.

## `scripts/`

| Script | |
| --- | --- |
| `check-effect-keys.mjs` | Validates every Active Effect key in `packs/` against the effect catalog |
| `check-pack-content.mjs` | Content sanity checks |
| `check-pack-cross-references.mjs` | Catches links between packs that no longer resolve |
| `check-manifest-sync.mjs` | Keeps `system.json` and the packs folder in step |

See [Testing and QA](Testing-and-QA).

## `docs/`

Design plans, written before the feature and kept afterwards: the Active Effect wizard, tours,
the stat block importer, spell/power AoE, the QA plan and the manual release checklist. Read the
relevant one before changing a feature it covers.
