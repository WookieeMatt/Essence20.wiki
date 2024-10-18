# How can I make a token change its image on the fly for morphing/transforming?
A common way to do this is via a macro. These instructions assume you're already acquainted with macros, but if not, read up on them [here](https://foundryvtt.com/article/macros/).

1. Install the [Sequencer](https://foundryvtt.com/packages/sequencer) module.
1. Install the [JB2A](https://foundryvtt.com/packages/JB2A_DnD5e) module. This is technically optional, as it just allows the macro to use a cool transformation animation, but the remainder of these instructions will assume it's been installed. Not having this installed will cause the macro script below to fail because it won't be able to find the animation file.
1. Set up your token images to be contained in a single directory with filenames similar to `morphed_billy_cranston.webp` and `unmorphed_billy_cranston.webp`. In this example, the associated token's Actor name would be `Billy Cranston`. If you want to use a different image type or filename format you will have to modify the script accordingly.
1. Create a Morph/Transform macro using the script below. It will require some slight modification (see `// Comments` within.)
1. Selecting a token and triggering the macro should transform its image. If not, checking for errors in the developer's console (hit `f12`) will probably have helpful error messages. Feel free to stop by our [support](https://discord.com/channels/1072604934312296560/1072604934811426818) channel if you have any questions or issues.

```js
main()

async function main() {
    // The basePath string below will need to be modified to match the URL/path for the directory your token images
    // reside in.
    // This example is hosting on The Forge, but if you're hosting locally it will just be the path within your
    // Data directory where the images reside, such as 'worlds/my_world/token_images'.
    let basePath = 'https://assets.forge-vtt.com/v40vOTA3KBkJL4eUhyxhZAcH/PowerRangers/Token';

    let morphedString = 'morphed';
    let unMorphedString = 'unmorphed';

    if (!token) {
        ui.notifications.error("Please select a Token first!");
        return;
    }
    let myTokenActorName = (actor.name).toLowerCase().replace(/ /g, "_");

    let morphed = basePath.concat('/', morphedString, '_', myTokenActorName, ".webp");
    let unMorphed = basePath.concat('/', unMorphedString, '_', myTokenActorName, ".webp");

    let img = token.document.texture.src === unMorphed ? morphed : unMorphed;

    new Sequence()
        .effect()
        // The file path string below can be replaced with any animation you'd like from here:
        // https://library.jb2a.com/
        .file("modules/JB2A_DnD5e/Library/Generic/Lightning/StaticElectricity_02_Regular_Blue_400x400.webm")
        .atLocation(token)
        .scaleToObject(1.5)
        .randomRotation()
        .wait(1500)
        .thenDo(() => {
            token.document.update({ "texture.src": img });
        })
        .play()
}
```