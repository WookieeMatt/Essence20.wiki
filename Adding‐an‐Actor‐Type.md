# Adding an Actor Type

Reference PR: [#294](https://github.com/WookieeMatt/Essence20/pull/294)

## Checklist

**Declare the type**

- `system.json` — add the type under `documentTypes.Actor`, listing any `htmlFields` (usually
  `notes`).
- `template.json` — add the name to `Actor.types` and the data under `Actor.<name>`.
- `lang/en.json` — add `ACTOR.TypeMyactor` in the `ACTOR` section. **Mind the capitalisation**:
  this is what makes the type appear in the *Create Actor* dropdown.

**Data model**

- `module/data/actor/<name>.mjs` — the DataModel.
- `module/data/actor/index.mjs` — register it.
- Reuse the shared pieces in `module/data/actor/templates/` rather than redeclaring common fields.

**Derived data**

- If the type has special defence calculations or anything else that needs preparing, add
  `_prepare<Name>Data()` in `module/documents/actor.mjs` and call it from the right place in the
  prepare chain.

**Sheet**

- `module/sheets/<name>-sheet.mjs` — extend `base-actor-sheet.mjs`; declare `static TABS`.
- Register the sheet in `module/essence20.mjs`.
- `templates/actor/actor-<name>-sheet.hbs` — the main sheet.
- `templates/actor/headers/<name>.hbs` — the header.
- `templates/actor/sidebars/<name>.hbs` — the sidebar, if it has one.
- `templates/actor/parts/main/<name>.hbs` — the body of its primary tab.
- `module/helpers/templates.mjs` — **register every new partial**. An unregistered `.hbs` will not
  load.

**Odds and ends**

- If the type can have Specializations, add it to the `#inArray` type list in
  `templates/actor/parts/misc/essence-skills.hbs`.
- Check whether the type should appear in the Party roster, the Compendium Browser's actor
  handling, or the Token Action HUD module.

**Tests**

- `module/data/actor/<name>.test.js` and, if you added prepare logic,
  cover it in `module/documents/actor.test.js`. New files under the covered globs need tests or
  the coverage floor will fail CI — see [Testing and QA](Testing-and-QA).

**Docs**

- Add the type to [Threats, NPCs and Vehicles](Threats-NPCs-and-Vehicles) and
  [The Character Sheet](The-Character-Sheet) if it is player-facing.

## Existing types

`playerCharacter` · `npc` · `companion` · `vehicle` · `zord` · `megaform` · `party`

Read the closest existing one end to end before starting. `companion` is the smallest;
`playerCharacter` is the most complete.
