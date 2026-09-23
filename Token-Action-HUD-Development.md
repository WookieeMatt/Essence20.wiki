# Token Action HUD Development

[Token Action HUD](https://github.com/Larkinabout/fvtt-token-action-hud-core) support lives in a
separate module, not in the system.

- Released module: [token-action-hud-essence20](https://github.com/phildominguez/token-action-hud-essence20)
- Development fork: [essence20-fvtt-tokenactionhud](https://github.com/phildominguez/essence20-fvtt-tokenactionhud)

The fork exists because we cannot commit directly to the upstream repository; changes go back as
a PR against their master branch.

## Setup

1. Clone the fork into your Foundry `Data/modules/` directory:

   ```bash
   git clone https://github.com/phildominguez/essence20-fvtt-tokenactionhud.git
   ```

2. Rename the directory to `token-action-hud`, so it matches the `id` in `module.json`.

3. Build the bundle Foundry runs from:

   ```bash
   npm run build
   ```

   Token Action HUD should now appear in the **Add-on Modules** menu.

4. Rebuild on change while working:

   ```bash
   npm run dev
   ```

## Keeping it in step with the system

The HUD reads the system's actors and items directly, so it breaks when the system's shape
changes. Check it when you:

- add or rename an **actor type** — see [Adding an Actor Type](Adding-an-Actor-Type);
- add or rename an **item type** — see [Adding an Item Type](Adding-an-Item-Type);
- change how an item is rolled, or add a new roll entry point;
- change the [action economy](Combat-and-the-Action-Economy) costs it displays.

Document actor and item types in `system.json`'s `documentTypes`, which is what the HUD module
reads to enumerate them.
