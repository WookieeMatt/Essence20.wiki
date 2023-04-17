1. Clone the fvtt-tokenactionhud repo into your Foundry's `Data/modules/` directory
    * https://github.com/Drental/fvtt-tokenactionhud.git
2. Rename the directory to `token-action-hud`, this way it matches the `id` in the `module.json`. Token Action HUD should now show up in your Add-on Modules menu.
3. `npm run build` - This creates the bundle file that Foundry will run the module from
4. `npm run dev` - This will rebuild the bundle if changes are made to any relevant files