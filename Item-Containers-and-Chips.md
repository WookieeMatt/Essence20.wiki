# Item Containers and Chips

Items in the lists on an actor sheet are **collapsible containers**. Collapsed, a row shows the
item's name and icon; expanded, it shows its **text** (description and any type-specific fields)
and a row of **chips** — the quick facts you want without reading the description.

This page records what each item type displays. It is a design reference for contributors: if you
add a field, decide deliberately whether it is text or a chip, and record it here.

**Where the templates live:** `templates/actor/parts/items/<type>/container.hbs` (the collapsed
row) and `details.hbs` (the expanded body). Both must be registered in
`module/helpers/templates.mjs`. See [Adding an Item Type](Adding-an-Item-Type).

Two chips are shared rather than per-type: **Armor** and **Shield** show a **source book** chip,
and **Armor**, **Gear**, **Shield** and **Weapon** show an **equipment-package origin** chip when
the item arrived as part of a package.

---

### Alt Mode
- **Text:** Description · Ground / Aerial / Aquatic movement · Size · Crew · Firepoints
- **Chips:** none

### Alteration
- **Text:** Description
- **Chips:** none

### Armor
- **Text:** Description
- **Chips:** Availability · Total Availability (when upgrades change it) · Classification ·
  Bonus Evasion · Bonus Toughness · Traits · Source book

### Bond
- **Text:** Description
- **Chips:** none

### Feature
- **Text:** Description
- **Chips:** none

### Gear
- **Text:** Description
- **Chips:** Quantity · Toughness · Effect Area · Bright light range · Dim light range ·
  Vision grant

### Hang-Up
- **Text:** Description
- **Chips:** none

### Influence
- **Text:** Description
- **Chips:** none

### Magic Bauble
- **Text:** Description
- **Chips:** Quantity · Spellcasting shift · Duration · Range

### Megaform Trait
- **Text:** Description · Toughness · Evasion
- **Chips:** Type · Essence · Core defences · Movement

### Origin
- **Text:** Description · Essence score increase options · Starting Health · Bonus skill levels ·
  Base ground movement · Languages
- **Chips:** none

### Perk
- **Text:** Description · Prerequisite · Type — plus an **activation button** for Perks that must
  be used explicitly
- **Chips:** Prerequisite · Type

### Power
- **Text:** Description
- **Chips:** Power type · Action type · Power cost

### Role Points
- **Text:** Description
- **Chips:** none

### Shield
- **Text:** Description
- **Chips:** Availability · Classification · Traits · Source book

### Spell
- **Text:** Description
- **Chips:** Cost · Duration · Range

### Trait
- **Text:** Description
- **Chips:** none

### Upgrade
- **Text:** Description · Prerequisite · Benefit
- **Chips:** Type · Availability · Armour bonus · Aim shift bonus · Traits

### Weapon
- **Text:** Description · Hands · Requirements
- **Chips:** Size · Hands · Availability · Total Availability · Brawn requirement ·
  Hardpoint (type, Reinforced, Alt Mode visibility) · Derived mode · Uses per scene · Poison ·
  Traits

Weapons also carry **sub-containers**: their Weapon Effects and Upgrades nest inside the weapon's
own row, each with an add button on the weapon's controls.

### Weapon Effect
- **Text:** Description · Hands · Targets · Damage · Damage type · Shift down · Reach · Range
- **Chips:** Classification · Hands · Targets · Damage · Damage type · Shift down · Total reach ·
  Range

---

## Types without an expandable container

`Faction`, `Focus` and `Role` render through their own single-file partials
(`templates/actor/parts/items/<type>.hbs`) rather than the container/details pair, because they
appear once on a sheet rather than in a list.

## Adding a chip

In `details.hbs`, inside the `chip-section`:

```hbs
<span class="chip" name="chip.<type>.<field>">{{localize 'E20.MyLabel'}}: {{item.system.myField}}</span>
```

The `name` attribute follows `chip.<itemType>.<field>` so chips can be targeted by CSS and by
tests. Wrap optional chips in an `{{#if}}` — an empty chip is worse than a missing one.
