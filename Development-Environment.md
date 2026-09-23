# Development Environment

## What you need

| | |
| --- | --- |
| **Foundry VTT** | Install the version the branch targets. Check `compatibility` in `system.json`. |
| **Node.js** | Used for the build, the tests and the compendium tooling |
| **Git** | [GitHub Desktop](https://desktop.github.com/) is fine if you prefer a GUI |
| **An editor** | [VS Code](https://code.visualstudio.com/) is what most of the team uses |

## Clone into your Foundry data directory

Clone the repository **directly into Foundry's systems folder** so Foundry loads your working
copy:

```
<FoundryData>/Data/systems/essence20
```

On Windows that is usually
`C:\Users\<username>\AppData\Local\FoundryVTT\Data\systems\essence20`.

```bash
git clone https://github.com/WookieeMatt/Essence20.git essence20
cd essence20
npm install
```

Then branch from the integration branch you are targeting:

```bash
git switch beta
git switch -c my-feature
```

## Build

| Command | |
| --- | --- |
| `npm run build` | Compile the SCSS in `sass/` to `css/essence20.css` |
| `npm run build:watch` | The same, watching for changes |
| `npm run lint` | ESLint over `module/` |
| `npm run lint-fix` | ESLint with `--fix` |
| `npm test` | The Jest suite |
| `npm run build:db` | Compile `packs/*/_source/*.json` into the LevelDB packs |
| `npm run build:json` | Extract the LevelDB packs back out to JSON source |

**The CSS is a build artifact.** Edit `sass/`, never `css/essence20.css`. Run `npm run build`
(or leave `build:watch` running) before you reload Foundry, or your styles will not appear.

### If `npm run sass` fails

The build shells out to `npx sass`. If your environment's bundled npm is broken, install a
standalone Sass binary and call it directly with the same arguments:

```
sass -s compressed ./sass/essence20.scss ./css/essence20.css
```

## Compendium tooling

Pack editing needs the Foundry CLI. See [Compendium Workflow](Compendium-Workflow) for the full
loop; the one-time setup is:

```bash
npm install -g @foundryvtt/foundryvtt-cli
fvtt configure set installPath 'C:/Program Files/Foundry Virtual Tabletop'
fvtt configure set dataPath 'C:/Users/<username>/AppData/Local/FoundryVTT'
fvtt package workon "essence20" --type "System"
fvtt configure view
```

`npm run build:db` and `npm run build:json` use the same CLI through `gulpfile.mjs` and handle
every pack listed in `system.json` at once, which is usually what you want.

> **Foundry must be closed** when packing or unpacking. The LevelDB files are locked while a world
> is open.

## Working loop

1. Edit code in `module/`, templates in `templates/`, styles in `sass/`.
2. `npm run build` if you touched SCSS.
3. Reload Foundry (<kbd>F5</kbd>). Most changes need no restart; changes to `system.json`,
   `template.json` or `lang/en.json` do.
4. `npm run lint && npm test` before you push.

## Debugging

- <kbd>F12</kbd> opens the developer console. The system logs its own errors there.
- `game.essence20` holds the system's document classes and developer tools — see
  [Enrichers and Macros](Enrichers-and-Macros#the-gameessence20-api).
- `game.essence20.auditEffectCatalog()` cross-checks the effect catalog against the data models.
- `game.essence20.probeClobberedKeys()` finds effect keys that derived data silently overwrites.
  It creates and deletes an Actor, so use a scratch world.
- Two smoke-test macros live in `macros/`.

## Module development

Working on the Token Action HUD integration? See
[Token Action HUD Development](Token-Action-HUD-Development).
