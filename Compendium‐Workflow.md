# Compendium Workflow

Compendium content lives in `packs/<pack>/_source/*.json` — one JSON file per document — and is
**compiled** into Foundry's LevelDB format. Source files are what you edit and what gets reviewed;
the databases are build output.

> **Close Foundry before packing or unpacking.** The LevelDB files are locked while a world is
> open, and a half-written pack is hard to recover.

## The loop

```bash
# 1. Compile the JSON source into packs Foundry can load
npm run build:db

# 2. Open Foundry and edit the items in the compendium UI

# 3. Close Foundry, then extract your edits back to JSON
npm run build:json

# 4. Review the diff and commit the _source JSON only
git status packs/
```

Both scripts run through `gulpfile.mjs` and handle every pack in `system.json` at once.

### Editing JSON directly

For a small, surgical change — fixing a page reference, adding an Active Effect — editing
`packs/<pack>/_source/<file>.json` by hand and running `npm run build:db` is faster and gives a
much cleaner diff than a round trip through the UI.

### One pack at a time

If you have the Foundry CLI configured (see
[Development Environment](Development-Environment#compendium-tooling)):

```bash
fvtt package pack   -n "gi_joe_crb"
fvtt package unpack -n "gi_joe_crb"
```

## The packs

| Line | Packs |
| --- | --- |
| **G.I. Joe** | `gi_joe_crb` · `cobra_codex` · `ferocious_fighters` · `general_hawk_s_personel_files` · `intercontinental_adventures` · `operation_cold_iron` · `operation_snakebit` · `quartermasters_guide_to_gear` · `sgt_slaughter_sourcebook` |
| **Power Rangers** | `pr_crb` · `pr_crb_effects` · `across_the_stars` · `beneath_the_helmet` · `jump_through_time` · `finster_s_monster_matic_cookbook` · `through_the_shattered_grid` · `power_rangers_adventures` |
| **Transformers** | `tf_crb` · `decepticon_directive` · `enigma_of_combination` · `technorganic_secrets` · `transformers_one_sourcebook` · `transformers_adventures` · `transformers_extras` |
| **My Little Pony** | `mlp_crb` · `dark_skies_over_equestria` · `in_a_jam` · `knights_of_canterlot` · `story_of_the_seasons` |
| **Welcome to Night Vale** | `wtnv_citizens_guide` |
| **Cross-line** | `field_guide_action_adventure` · `conditions` |

`system.json` is the source of truth for this list, including the folder grouping under
`packFolders`.

## Adding a new sourcebook pack

1. Add the pack to `packs` in `system.json`, and to the right group in `packFolders`.
2. Add it to the appropriate list in `lang/en.json` if it needs a label.
3. Create `packs/<name>/_source/` and add your JSON documents.
4. `npm run build:db`.
5. `node scripts/check-manifest-sync.mjs` to confirm the manifest and the folder agree.

## Content rules

- **Never paste rulebook text into a description field.** The compendiums ship with descriptions
  empty on purpose — this project does not redistribute Renegade's prose. Record the **source book
  name and page number** instead. GMs who own the book can fill descriptions in for their own
  world with the [Book Description Importer](Importing-Content#book-description-importer).
- **Cite the rule in the code, not the content.** When you automate an ability, quote the rule and
  its page in the helper's header comment — see [Automating a Perk](Automating-a-Perk).
- **Check your Active Effect keys.** A typo resolves to nothing and fails silently:
  ```bash
  node scripts/check-effect-keys.mjs --verbose
  ```
- **Check cross-references** after moving or renaming anything:
  ```bash
  node scripts/check-pack-cross-references.mjs
  node scripts/check-pack-content.mjs
  ```

## Moving between branches

`main` carries the compiled databases; the working branches carry JSON source. That means a merge
between them is not a plain merge.

### `beta` → `main`

1. `npm run build:db` to pack the databases.
2. Delete the `_source` folder under each pack.
3. Compare histories, normally keeping the database changes from the beta side.

### `main` → `beta`

1. `npm run build:db`.
2. Delete the `_source` folder under each pack.
3. Compare histories, normally keeping the database changes from the beta side.
4. `npm run build:json` to unpack the databases back into source files.
5. Delete the database files.

If this goes wrong, the recoverable state is always "the JSON source is correct" — recompile from
it rather than trying to repair a database by hand.
