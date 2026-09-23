# Release Process

## How a release happens

Publishing a **GitHub Release** triggers the `Release` workflow
(`.github/workflows/github-actions-release.yml`). It:

1. takes the version from the tag (`v6.0.1` → `6.0.1`);
2. substitutes the versioned `version`, `url`, `manifest` and `download` values into
   `system.json` — the manifest in the repo carries placeholders, so **do not hand-edit those
   fields**;
3. runs `npm ci` and `gulp compile` to build the compendium databases from JSON source;
4. zips `system.json`, `template.json`, `assets/`, `lang/`, `module/`, `packs/`, `css/` and
   `templates/` into `Essence20.zip`;
5. attaches `system.json` and `Essence20.zip` to the release.

The published manifest URL that users install from is always:

```
https://github.com/WookieeMatt/Essence20/releases/latest/download/system.json
```

## Before you tag

- [ ] `beta` is merged into `main` — see
      [Compendium Workflow → Moving between branches](Compendium-Workflow#moving-between-branches)
- [ ] `npm run lint && npm test` pass
- [ ] `node scripts/check-effect-keys.mjs` is clean
- [ ] `node scripts/check-pack-content.mjs` and `check-pack-cross-references.mjs` are clean
- [ ] `node scripts/check-manifest-sync.mjs` is clean
- [ ] `compatibility.minimum` and `compatibility.verified` in `system.json` name the right
      Foundry versions
- [ ] `needsMigrationVersion` is bumped if this release migrates world data
- [ ] `npm run build` has been run and `css/essence20.css` is current
- [ ] The manual regression checklist in `docs/RELEASE_CHECKLIST.md` has been worked through
- [ ] The wiki pages listed under
      [Contributing → Keeping this wiki honest](Contributing#keeping-this-wiki-honest) match
      what shipped

## Migrations

If the release changes stored data, add the migration to `module/migration.mjs` and bump
`needsMigrationVersion` in `system.json`. Worlds below that version run the migration on load.

`docs/RELEASE_CHECKLIST.md` §12 is a data migration spot check — run it against a world created
on the previous version, not a fresh one.

## Foundry version support

`system.json`'s `compatibility` block declares the supported range. When raising the minimum,
say so in the release notes: Foundry will refuse to load the system on older clients, and users
on them need to be pointed at the last release that worked.

The last v12-compatible release was **v4.6.9**, and it is linked from the README and
[Modules and Compatibility](Modules-and-Compatibility) for anyone still on that version.

## Release notes

The workflow uses the release body as-is. Worth including:

- what changed, in user terms;
- anything that needs a world migration;
- a Foundry version change, if there is one;
- new or changed settings, cross-linked to
  [World Setup and Settings](World-Setup-and-Settings).
