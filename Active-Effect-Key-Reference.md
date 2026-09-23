# Active Effect Key Reference

Every actor field an Active Effect can usefully target, in the system's own vocabulary.

> **You usually do not need this page.** The [Effect Wizard](Active-Effects#the-effect-wizard)
> builds these for you from dropdowns and a search box, and writes exactly the same changes.

**How to read it.** Keys with `{target}` take one value from the list above their table — so
`system.skills.{target}.shiftUp` with the target `infiltration` becomes
`system.skills.infiltration.shiftUp`. Where a row lists two keys, the first is the "plus"
direction and the second the "minus" one.

**A typo is silent.** Foundry resolves an unknown key to nothing and moves on, so a mistyped key
looks perfectly normal on the sheet and never applies. Contributors can check a whole pack with
`node scripts/check-effect-keys.mjs`.

**Read-only rows** are fields derived data recomputes every render. Writing to them is legal and
almost never does what you want — target the matching `bonus` field instead.

<!-- GENERATED: this table is produced from module/helpers/effect-catalog.mjs. See the
     Maintenance note at the bottom of this page before editing it by hand. -->

---

### Skills

Replace `{target}` with one of: `athletics`, `brawn`, `intimidation`, `might`, `acrobatics`, `driving`, `finesse`, `infiltration`, `initiative`, `targeting`, `alertness`, `culture`, `science`, `survival`, `technology`, `animalHandling`, `deception`, `performance`, `persuasion`, `spellcasting`, `streetwise`, `weird`, `wealth`

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Shift | `system.skills.{target}.shiftUp`<br>`system.skills.{target}.shiftDown` | Add | whole number, `+` or `-` |
| Edge or Snag | `system.skills.{target}.edge`<br>`system.skills.{target}.snag` | Override | `Edge` or `Snag` |
| Flat Modifier | `system.skills.{target}.modifier` | Add | whole number |
| Specialized | `system.skills.{target}.isSpecialized` | Override | `true` / `false` |
| Can Crit on a d2 | `system.skills.{target}.canCritD2` | Override | `true` / `false` |
| Can Be Used for Initiative | `system.skills.{target}.canBeInitiative` | Override | `true` / `false` |
| Set Skill Die | `system.skills.{target}.shift` | Override | one of a fixed list |
| Can Also Be Rolled With | `system.skills.{target}.essences.{target2}` | Override | `true` / `false` |

### All Skills of an Essence

Replace `{target}` with one of: `any`, `strength`, `speed`, `smarts`, `social`

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Shift | `system.essenceShifts.{target}.shiftUp`<br>`system.essenceShifts.{target}.shiftDown` | Add | whole number, `+` or `-` |
| Edge or Snag | `system.essenceShifts.{target}.edge`<br>`system.essenceShifts.{target}.snag` | Override | `Edge` or `Snag` |
| Untrained Bonus | `system.essenceShifts.{target}.untrainedBonus` | Override | `true` / `false` |
| Shift While Morphed | `system.essenceShifts.{target}.morphed` | Add | whole number |

### Essence Scores

Replace `{target}` with one of: `strength`, `speed`, `smarts`, `social`

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Value | `system.essences.{target}.value` | Add | whole number |
| Maximum | `system.essences.{target}.max` | Add | whole number |

### Defenses

Replace `{target}` with one of: `cleverness`, `evasion`, `toughness`, `willpower`

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Bonus | `system.defenses.{target}.bonus` | Add | whole number |
| Bonus While Morphed | `system.defenses.{target}.morphed` | Add | whole number |
| Armor | `system.defenses.{target}.armor` | Add | whole number |
| Shield | `system.defenses.{target}.shield` | Add | whole number |
| Total _(read-only: derived data overwrites this)_ | `system.defenses.{target}.total` | Add | whole number |
| Base | `system.defenses.{target}.base` | Override | whole number |

### Health

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Bonus | `system.health.bonus` | Add | whole number |
| Maximum _(read-only: derived data overwrites this)_ | `system.health.max` | Add | whole number |
| Origin Health | `system.health.origin` | Add | whole number |

### Movement

Replace `{target}` with one of: `aerial`, `burrow`, `climb`, `ground`, `swim`

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Bonus | `system.movement.{target}.bonus` | Add | whole number |
| Base | `system.movement.{target}.base` | Override | whole number |
| Bonus While Morphed | `system.movement.{target}.morphed` | Add | whole number |
| Alt-Mode | `system.movement.{target}.altMode` | Add | whole number |
| Total _(read-only: derived data overwrites this)_ | `system.movement.{target}.total` | Add | whole number |

### Training

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Weapon Type | `system.trained.weapons.{target}` | Override | `true` / `false` |
| Armor Type | `system.trained.armors.{target}` | Override | `true` / `false` |
| Poison Type | `system.trained.poisons.{target}` | Override | `true` / `false` |
| Toxin Type | `system.trained.toxins.{target}` | Override | `true` / `false` |
| Armor Upgrade Availability | `system.trained.upgrades.armors.{target}` | Override | `true` / `false` |

### Qualification

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Weapon Type | `system.qualified.weapons.{target}` | Override | `true` / `false` |
| Armor Type | `system.qualified.armors.{target}` | Override | `true` / `false` |
| Poison Type | `system.qualified.poisons.{target}` | Override | `true` / `false` |

### Damage Types

Replace `{target}` with one of: `acid`, `blindingBlast`, `blunt`, `cold`, `cover`, `electric`, `element`, `emp`, `fire`, `frightened`, `grapple`, `impaired`, `intimidate`, `knocProne`, `laser`, `maneuver`, `mesmerized`, `modelock`, `poison`, `psychic`, `restrained`, `sharp`, `sonic`, `special`, `spot`, `stun`, `unconscious`, `void`

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Resistant To | `system.resistances.{target}` | Override | `true` / `false` |
| Immune To | `system.immunities.{target}` | Override | `true` / `false` |

### Powers

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Maximum Personal Power | `system.powers.personal.max` | Add | whole number |
| Maximum Sorcerous Power | `system.powers.sorcerous.max` | Add | whole number |
| Regeneration | `system.powers.personal.regeneration` | Add | whole number |

### Specializations

Replace `{target}` with one of: `athletics`, `brawn`, `intimidation`, `might`, `acrobatics`, `driving`, `finesse`, `infiltration`, `initiative`, `targeting`, `alertness`, `culture`, `science`, `survival`, `technology`, `animalHandling`, `deception`, `performance`, `persuasion`, `spellcasting`, `streetwise`, `weird`, `wealth`

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Shift | `system.skills.{target}.specializations.{target2}.shiftUp`<br>`system.skills.{target}.specializations.{target2}.shiftDown` | Add | whole number, `+` or `-` |
| Edge or Snag | `system.skills.{target}.specializations.{target2}.edge`<br>`system.skills.{target}.specializations.{target2}.snag` | Override | `Edge` or `Snag` |
| Specialized | `system.skills.{target}.specializations.{target2}.isSpecialized` | Override | `true` / `false` |
| Set Skill Die | `system.skills.{target}.specializations.{target2}.shift` | Override | one of a fixed list |
| Grant this Specialization | `system.skills.{target}.specializations.{target2}.name` | Override | text |

### Energon

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Maximum | `system.energon.normal.max` | Add | whole number |

### Vehicle Traits

Replace `{target}` with one of: `aerospace`, `ai`, `air`, `allTerrain`, `amphibious`, `armoredCabin`, `attackMode`, `autopilot`, `autopilotAdvanced`, `battlePlatforms`, `battleShield`, `battleStation`, `beastOfBurden`, `bomber`, `computerized`, `convertible`, `deployable`, `driveBy`, `elusive`, `evasiveManeuvers`, `exoskeleton`, `flyBy`, `flyingPodium`, `fragile`, `heavyWinch`, `heavyWheels`, `hissColumn`, `hover`, `land`, `largeObstacle`, `linked`, `multifrequencyCameras`, `multiPurpose`, `prowlMode`, `pythonPaint`, `ram`, `ramshackle`, `rapidDeploymentRamps`, `responsive`, `rollCage`, `sea`, `sensors`, `sidecar`, `SixWheelDrive`, `takeOff`, `tank`, `targetingSystem`, `thermalImaging`, `tigerStripes`, `towable`, `treads`, `vehicle`, `vtol`, `wearable`, `zeroG`

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Has This Trait | `system.traits.{target}` | Override | `true` / `false` |

### Crew

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Drivers | `system.crew.numDrivers` | Add | whole number |
| Passengers | `system.crew.numPassengers` | Add | whole number |

### Other

| What it changes | Key | Change mode | Value |
| --- | --- | --- | --- |
| Size | `system.size` | Override | one of a fixed list |
| Poison Training | `system.poisonTraining` | Override | whole number |


---

## Maintenance

This page is generated from `module/helpers/effect-catalog.mjs`, which is the single source of
truth for the Effect Wizard, the plain-English effect summaries and the pack key validator. When
the catalog changes, regenerate this page rather than editing it by hand — otherwise the wiki and
the system drift apart, which is how the previous version of this page went stale.

See [Contributing](Contributing#regenerating-the-effect-key-reference) for the script.
