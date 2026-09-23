# Testing and QA

Five layers, cheapest first. The full rationale is in `docs/QA_PLAN.md`.

---

## 1. Static analysis

```bash
npm run lint          # ESLint over module/
npm run lint-fix      # …with --fix
```

Lint runs on every push. A lint failure fails CI.

## 2. Unit tests (Jest)

```bash
npm test
```

Tests live beside the code they cover: `module/helpers/foo.mjs` → `module/helpers/foo.test.js`.
Foundry is mocked in `module/jest.setup.js`, so everything runs under plain Node.

**Write pure functions where you can.** The convention throughout `module/helpers/` is to keep the
decision-making separate from the `actor.update()` orchestration around it — the pure part is what
gets tested.

### The coverage floor

`jest.config.js` collects coverage from:

```
module/documents/**  module/helpers/**  module/data/**  module/sheet-handlers/**
module/dice.mjs      module/chat.mjs
```

with floors of 30% statements / 25% branches / 30% functions / 30% lines.

The floors are set below current coverage deliberately — they exist to catch a regression in what
*is* tested, not to demand blanket coverage. But they have a sharp edge:

> **Adding an uncovered file under those globs drags the aggregate down and can fail CI on
> coverage while every test passes.** Ship a test file with every new helper.

Check before you push:

```bash
npm test -- --coverage
```

### If `npm test` won't run

On some Windows setups the Foundry-bundled npm is broken (`minipass` crashes any `npm install`).
The repository carries wrappers that run Jest through a self-contained portable Node in
`.dev-node/`:

```bash
./scripts/test.sh            # bash
```
```powershell
.\scripts\test.ps1           # PowerShell
```

Both take any Jest arguments. The one-time `.dev-node/` setup is documented in
`scripts/test.ps1`'s header comment. Failing that, invoke Jest directly:

```bash
node --experimental-vm-modules ./node_modules/jest/bin/jest.js
```

## 3. Content checks

Run these whenever you touch `packs/`:

| Script | Catches |
| --- | --- |
| `node scripts/check-effect-keys.mjs` | Active Effect keys that are typo'd, empty, or target read-only derived fields. **This is the big one** — a bad key resolves to nothing and fails silently, which this system has shipped repeatedly. Add `--verbose` for the full key census. |
| `node scripts/check-pack-content.mjs` | Content sanity |
| `node scripts/check-pack-cross-references.mjs` | Links between packs that no longer resolve |
| `node scripts/check-manifest-sync.mjs` | `system.json` and `packs/` disagreeing |

## 4. In-client smoke tests

Two macros in `macros/`, run inside a world:

| Macro | |
| --- | --- |
| `smoke-test.js` | Opens every sheet type and reports errors |
| `layout-regression-test.js` | Checks sheet layouts |

Also useful, from the console:

```js
game.essence20.auditEffectCatalog();   // catalog vs. data models, both directions
game.essence20.probeClobberedKeys();   // keys derived data silently overwrites
```

`probeClobberedKeys()` creates and deletes an Actor — use a scratch world.

## 5. Manual regression checklist

`docs/RELEASE_CHECKLIST.md`. Run it before tagging a release. It exists because most of the UI —
ApplicationV2 sheets, drag-and-drop, dialogs — and the async orchestration in
`module/sheet-handlers/` is not covered by the unit suite, by design.

Thirteen sections: the two smoke-test macros, Role assignment, Focus, Origin and background,
Alterations, Perks and Role Points, combat and rolls, Transform/Morph, Vehicles, the attachment
and upgrade system, a migration spot check, and the guided tours.

If something breaks, **note the actor/item/version combination that triggered it before fixing
it** — that combination is the test case.

---

## Before opening a PR

```bash
npm run lint && npm test
```

Plus the content checks if you touched `packs/`, and a note in the PR's **Testing** section saying
what you did in Foundry and what you saw.

## What is deliberately not unit-tested

`module/sheet-handlers/` is ~3,700 lines of mostly `actor.update()` orchestration. Mocking it
usefully costs more than it catches; that layer belongs to Quench and the manual checklist. See
`docs/QA_PLAN.md`.
