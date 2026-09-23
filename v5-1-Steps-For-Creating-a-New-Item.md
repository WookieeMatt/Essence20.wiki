> **Essence20 v5.1 documentation.** These pages describe the released v5.1 system and are
> kept for reference. For the current documentation, see the [wiki home](Home).

---

Example PR: https://github.com/WookieeMatt/Essence20/pull/353

- `template.json`
  - Add the item name to the `Item.types` section
  - Add the item data to `Item.<name>`
- Create `templates/item/item-<name>-sheet.hbs`
- `module/sheets/actor-sheet.mjs` - In `_prepareItems()`, add item list, switch case, and store in `context`
- `lang/en.json` - In the `ITEM` section, add `TypeMyitem`. Note the capitalization. This allows the item to show up in the "Create Item" dropdown menu.
- If the item will be needed in containers on actor sheets:
  - Create `templates/actor/parts/items/<name>/container.hbs` to specify how the item's container will display
  - Create `templates/actor/parts/items/<name>/details.hbs` to specify how the item will be displayed when expanded
  - `module/helpers/templates.mjs` - Add the container and details .hbs files to the Items section
  - Add the container partial to actor sheets