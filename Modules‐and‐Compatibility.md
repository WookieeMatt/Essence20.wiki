# Modules and Compatibility

## Foundry versions

Install from the manifest URL for your Foundry version:

| Foundry | Manifest |
| --- | --- |
| Current | `https://github.com/WookieeMatt/Essence20/releases/latest/download/system.json` |
| v12 | `https://github.com/WookieeMatt/Essence20/releases/download/v4.6.9/system.json` |

Foundry v12 support stopped at system **v4.6.9** and receives no further updates.

## Supported modules

### Token Action HUD

[Token Action HUD](https://github.com/Larkinabout/fvtt-token-action-hud-core) works with Essence20
through a dedicated module:
[token-action-hud-essence20](https://github.com/phildominguez/token-action-hud-essence20).

Developing on it? See [Token Action HUD Development](Token-Action-HUD-Development).

### Drag Ruler

[Drag Ruler](https://foundryvtt.com/packages/drag-ruler) is supported out of the box. Only Ground
movement is supported.

> If you are using the system's own [action economy](Combat-and-the-Action-Economy) movement
> charging, that has its own ruler with Essence20 movement allowances built in, and needs
> Foundry's **Token Drag Preview** (`core.tokenDragPreview`) switched on.

### Sequencer + JB2A

Not required, but if you want an animated transition when a token morphs or transforms, install
[Sequencer](https://foundryvtt.com/packages/sequencer) and
[JB2A](https://foundryvtt.com/packages/JB2A_DnD5e) and use the macro in the
[FAQ](Essence20-on-Foundry-VTT-FAQ#using-a-macro-to-animate-token-transformations).

## Things the system replaces

Essence20 provides its own versions of several core pieces. A module that also replaces one of
these may conflict:

| Replaced | Why |
| --- | --- |
| **Actors sidebar** | Party/Squad actors render as expandable folders — see [Parties and Squads](Parties-and-Squads) |
| **Combat Tracker** | Shows conditions and remaining actions |
| **Combat / Combatant documents** | Initiative and the action-economy ledger |
| **Token document and ruler** | Movement allowances and morph/Alt Mode token images |
| **Status effects** | Replaced wholesale with the Essence20 conditions list |

## Areas of effect and Regions

Area targeting is built on Foundry's own Region placement. Foundry deprecated MeasuredTemplate in
v14 in favour of Regions, so a module that only understands MeasuredTemplates will not see this
system's areas.

## Reporting a conflict

Open an [issue](https://github.com/WookieeMatt/Essence20/issues) with the module name and version,
your Foundry and system versions, and reproduction steps — or ask in `#support` on the
[Discord](https://discord.gg/74QYVA355W).
