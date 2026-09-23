# Adding an Item Type

Reference PR: [#353](https://github.com/WookieeMatt/Essence20/pull/353)

## Checklist

**Declare the type**

- `system.json` — add the type under `documentTypes.Item`, listing any `htmlFields` (usually
  `description`).
- `template.json` — add the name to `Item.types` and the data under `Item.<name>`.
- `lang/en.json` — add `ITEM.TypeMyitem` in the `ITEM` section. **Mind the capitalisation**: this
  is what makes the type appear in the *Create Item* dropdown.

**Data model**

- `module/data/item/<name>.mjs` — the DataModel.
- `module/data/item/index.mjs` — register it.

**Item sheet**

- `templates/item/item-<name>-sheet.hbs`.
- Add it to the Item sheet's tab handling in `module/sheets/item-sheet.mjs` if it needs anything
  beyond Description / Details / Effects.

**On actor sheets**

If the item appears in a list on an actor sheet:

- `module/sheets/base-actor-sheet.mjs` — in `_prepareItems()`, add the item list, the switch case, and
  store it on `context`.
- `templates/actor/parts/items/<name>/container.hbs` — how the collapsed row looks, including its
  chips.
- `templates/actor/parts/items/<name>/details.hbs` — what the expanded row shows.
- `module/helpers/templates.mjs` — register both partials.
- Add the container partial to the actor sheets that should show it.
- Document what you chose in [Item Containers and Chips](Item-Containers-and-Chips).

**Grouping**

- `module/helpers/config.mjs` — if the type should appear in the *Create Item* dialog's option
  groups, add it to `equipmentTypes`, `backgroundTypes`, `characterTypes` or `otherTypes`.
- `module/apps/compendium-browser.mjs` — decide whether the type gets its own Compendium Browser
  tab, joins the merged **Equipment** tab, or needs its own sub-filters.

**Attachment**

- If the item attaches to another item (like an upgrade to a weapon), wire it in
  `module/sheet-handlers/attachment-handler.mjs`.

**Tests**

- `module/data/item/<name>.test.js`. New files under the covered globs need tests or the coverage
  floor will fail CI — see [Testing and QA](Testing-and-QA).

**Docs**

- Add the type to [Gear and Equipment](Gear-and-Equipment) or
  [Perks and Roles](Perks-and-Roles), whichever fits.

## Existing types

`alteration` · `altMode` · `armor` · `bond` · `equipmentPackage` · `faction` · `feature` ·
`focus` · `gear` · `hangUp` · `influence` · `magicBauble` · `megaformTrait` · `origin` · `perk` ·
`power` · `role` · `rolePoints` · `shield` · `specialization` · `spell` · `trait` · `upgrade` ·
`weapon` · `weaponEffect`
