# Contributing

Thanks for wanting to help. This page is the map; the pages under it are the detail.

| I want to… | Start at |
| --- | --- |
| Set up a working copy | [Development Environment](Development-Environment) |
| Find my way around the code | [Repository Tour](Repository-Tour) |
| Add or fix compendium content | [Compendium Workflow](Compendium-Workflow) |
| Add a new actor or item type | [Adding an Actor Type](Adding-an-Actor-Type) · [Adding an Item Type](Adding-an-Item-Type) |
| Automate a Perk, Power or Role ability | [Automating a Perk](Automating-a-Perk) |
| Run the tests | [Testing and QA](Testing-and-QA) |
| Cut a release | [Release Process](Release-Process) |

Questions are welcome on the [Discord](https://discord.gg/74QYVA355W) — `#general` is fine for
"how does this work", and it is usually faster than an issue.

---

## Branches

| Branch | |
| --- | --- |
| `main` | Released. Holds the compiled compendium databases. |
| `beta` | Integration branch for the next release |
| `Beta-v6.0` | The v6.0 line |
| feature branches | Branch from the integration branch you are targeting |

Ask before targeting a release-line branch directly.

Because `main` carries the compiled pack databases and the other branches carry JSON source,
moving changes between them needs care — see
[Compendium Workflow](Compendium-Workflow#moving-between-branches).

## Pull requests

The repository has a PR template. Fill in all three sections:

```
Closes [issue URL]

##### In this PR
-

##### Testing
-
```

**Testing** is the one people skip and the one reviewers actually need. Say what you did in
Foundry, on which actor type, and what you saw.

## CI

Three workflows, all in `.github/workflows/`:

| Workflow | Runs on | Does |
| --- | --- | --- |
| **Lint** | every push | `npm run lint` |
| **Unit Tests** | every push | `npm run lint` then `npm test` |
| **Release** | a tag | Substitutes the versioned manifest and download links, builds, and publishes the release |

Run both locally before pushing:

```bash
npm run lint && npm test
```

### Two traps worth knowing

- **The Jest coverage floor.** New files under the covered globs (`module/documents/`,
  `module/helpers/`, `module/data/`, `module/sheet-handlers/`, `module/dice.mjs`,
  `module/chat.mjs`) drag the aggregate down. Adding an uncovered helper can fail CI on coverage
  even though every test passes. Ship a test file with the helper.
- **Line endings.** A single stray `CR` in an otherwise-LF file makes git treat it as binary, so
  `text=auto` normalisation is skipped and CRLF reaches CI. Check with:
  ```bash
  git ls-files --eol | grep 'i/-text'
  ```

See [Testing and QA](Testing-and-QA).

## Code style

- ESLint is authoritative: `npm run lint`, `npm run lint-fix`.
- **Write the "why" down.** This codebase leans hard on file-header doc comments that explain the
  rule being implemented, the book and page it comes from, what was deliberately *not* built, and
  why. Read a few in `module/helpers/` before writing your first one — matching that is the single
  most useful thing a new contributor can do.
- Name the rule. A Perk helper's header should quote the ability it automates and cite its source.

## Regenerating the effect key reference

The wiki's [Active Effect Key Reference](Active-Effect-Key-Reference) is generated from
`module/helpers/effect-catalog.mjs`. After changing the catalog, regenerate it rather than editing
the wiki page by hand.

Save this as `scripts/gen-effect-key-wiki.mjs` (or run it from anywhere with the import path
adjusted) and paste the output under the page's `<!-- GENERATED -->` marker:

```js
import { EFFECT_GROUPS } from "../module/helpers/effect-catalog.mjs";
import { readFileSync } from "node:fs";

const lang = JSON.parse(readFileSync("./lang/en.json", "utf8"));
const flat = {};
(function walk(o, p) {
  for (const k of Object.keys(o)) {
    const v = o[k], np = p ? `${p}.${k}` : k;
    if (v && typeof v === "object") walk(v, np); else flat[np] = v;
  }
})(lang, "");
const L = k => flat[k] ?? k;

const WIDGET = {
  signedInt: "whole number, `+` or `-`",
  int: "whole number",
  bool: "`true` / `false`",
  choice: "one of a fixed list",
  edgeSnag: "`Edge` or `Snag`",
};
const MODE = { add: "Add", override: "Override", multiply: "Multiply", upgrade: "Upgrade", downgrade: "Downgrade" };

for (const g of EFFECT_GROUPS) {
  console.log(`### ${L(g.label)}\n`);
  const targets = typeof g.targets === "function" ? g.targets() : g.targets;
  if (targets) {
    console.log(`Replace \`{target}\` with one of: ${Object.keys(targets).map(k => `\`${k}\``).join(", ")}\n`);
  }
  console.log("| What it changes | Key | Change mode | Value |");
  console.log("| --- | --- | --- | --- |");
  for (const p of g.properties) {
    const keys = [p.path, p.plus, p.minus].filter(Boolean).map(k => `\`${k}\``).join("<br>");
    const ro = p.readOnly ? " _(read-only: derived data overwrites this)_" : "";
    console.log(`| ${L(p.label)}${ro} | ${keys} | ${MODE[p.type] ?? p.type} | ${WIDGET[p.widget] ?? p.widget} |`);
  }
  console.log("");
}
```

## Keeping this wiki honest

If you change something this wiki documents, update the page in the same PR cycle. The pages most
likely to drift:

| Page | Drifts when you change |
| --- | --- |
| [Active Effect Key Reference](Active-Effect-Key-Reference) | `module/helpers/effect-catalog.mjs` |
| [World Setup and Settings](World-Setup-and-Settings) | `module/settings.js` |
| [Compendiums and Sourcebooks](Compendiums-and-Sourcebooks) | `system.json` packs |
| [Guided Tours](Guided-Tours) | `tours/` |
| [Item Containers and Chips](Item-Containers-and-Chips) | `templates/actor/parts/items/` |
| [The Character Sheet](The-Character-Sheet) | a sheet's `static TABS` |
