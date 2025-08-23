# How does armor work for Power Rangers?
The way armor is handled for Power Rangers is slightly different from the other flavors of Essence20. Instead of equipping an Armor item onto a Ranger to increase their defenses, it is instead applied when they Morph. Here's what you need to do:
1. Drop the `It's Morphin Time!` Perk from the compendium onto the Ranger sheet
1. Go to the Effects tab of the Ranger sheet. Enable the effect of the armor type (by clicking the checkmark) that the Ranger is proficient in. An effect can be deactivated by clicking the X button. Even if the Ranger is proficient in multiple armor types, only one of these should be enabled at a time. Having more than one enabled will cause the armor effect to stack.
1. Clicking the `Morph` button on the Skills tab should now apply the appropriate defensive bonuses. You can confirm this by hovering over any defense's value to see a breakdown of how its total is being calculated.

## Example

Lan is a Level 1 Blue Ranger, which gives him Light and Medium armor proficiency. Lan's player has chosen to use Medium armor, so only that effect is enabled here:

![image](https://github.com/user-attachments/assets/2b8b330a-596a-484e-9d41-52dcec3753d9)

Here are Lan's defenses while in non-Morphed form:

![image](https://github.com/user-attachments/assets/e69604a2-f904-4ad4-b7e9-5d6fa7bf3a90)

Once the `Morph` button is clicked, Lan's +2 Toughness armor takes effect:

![image](https://github.com/user-attachments/assets/bf3c7851-02d3-4dbe-a7a7-b9dcf0ffc3fb)


# How can I make a token change its image on the fly for morphing/transforming?
We now support transforming tokens for both morphing and transforming!

For morphing, go into the actor's sheet options (top right of the sheet) and supply an image for the "Morphed Token Image" input. This input only appears if morphing is enabled for the actor. Note: you may have to close and reopen the options dialog after checking the box to allow morphing in order to see the image input.

For transforming, a token image input can be found on the Alt-Mode items the actor has. This way, an actor can use different images depending on which mode they're currently in.

## Using macros
Alternatively, a macro can be used if you want to take advantage of transition animations. These instructions assume you're already acquainted with macros, but if not, read up on them [here](https://foundryvtt.com/article/macros/).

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