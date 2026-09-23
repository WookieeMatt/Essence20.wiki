# Essence20 on Foundry VTT — FAQ

**Contents**

- [Why are all the item descriptions empty?](#why-are-all-the-item-descriptions-empty)
- [A number on my sheet is wrong. How do I find out why?](#a-number-on-my-sheet-is-wrong-how-do-i-find-out-why)
- [A Perk isn't adding its bonus to my roll](#a-perk-isnt-adding-its-bonus-to-my-roll)
- [The Compendium Browser is full of books I'm not using](#the-compendium-browser-is-full-of-books-im-not-using)
- [Can players spend Story Points themselves?](#can-players-spend-story-points-themselves)
- [The system is counting my actions and I don't want it to](#the-system-is-counting-my-actions-and-i-dont-want-it-to)
- [How does armor work for Power Rangers?](#how-does-armor-work-for-power-rangers)
- [How can I make a token change its image on the fly for morphing/transforming?](#how-can-i-make-a-token-change-its-image-on-the-fly-for-morphingtransforming)

---

# Why are all the item descriptions empty?

On purpose. Copyright prevents this project from redistributing Renegade Game Studios' text, so
the compendiums carry each item's **source book name and page number** instead. Everything
mechanical — numbers, Active Effects, automation — is filled in; only the prose is missing.

If your GM owns the PDF, the **Book Description Importer** will read their own copy and fill the
descriptions in for their own world. Nothing is uploaded and nothing is written into the system's
packs. See [Importing Content](Importing-Content#book-description-importer).

# A number on my sheet is wrong. How do I find out why?

Three places, in order:

1. **Hover the value.** Defences, Health and movement all show a breakdown of every contribution
   to the total.
2. **The Skill Picker's attribution readout** shows where each skill rank came from — Origin,
   Role, Perk, Active Effect or your own spend.
3. **The Effects tab.** An effect may be disabled, or two may be stacking. See
   [Active Effects](Active-Effects).

# A Perk isn't adding its bonus to my roll

Open the **Roll Options** dialog and look at **Automatic Modifiers** — every modifier the system
applied is listed there under its own source's name. If the Perk isn't in the list:

- Check the Perk is actually **on the sheet** (dragged from the compendium, not just written in
  your notes).
- Check its Active Effect is **enabled** on the Effects tab.
- Check whether it appears under **Available Effects (currently inactive)** — some Perks must be
  switched on before they apply.
- Some Perks need an explicit **Use** button on the Actions tab, because they cost a resource or
  are limited per scene or encounter.

See [Skills and Rolling](Skills-and-Rolling#automatic-modifiers).

# The Compendium Browser is full of books I'm not using

Set the world's **Game Line** (`Configure Settings → Essence20 → Game Line`). That switches off
the other lines' sourcebooks automatically.

For finer control — a crossover game, say — use **Configure Sourcebooks** to tick exactly which
books this world draws on. It is a display filter only; the packs stay installed and anything
already on a sheet keeps working. See
[Compendiums and Sourcebooks](Compendiums-and-Sourcebooks#limiting-it-to-the-books-you-use).

# Can players spend Story Points themselves?

Yes, if they have **ownership** of the primary Party actor. The shared pool lives on that actor
rather than in a world setting precisely so it can be permissioned. Players without ownership send
their spend to the GM, who applies it.

`Configure Settings → Essence20 → Who can access the SPT?` controls whether the tracker is open to
everyone or GM-only. See [Story Points](Story-Points).

# The system is counting my actions and I don't want it to

`Configure Settings → Essence20 → Combat → Action Economy` has four modes: **Off**, **Track**
(count and display, never block), **Warn** and **Strict**. Track is the default, and the
recommended one, because most compendium items do not yet declare an action cost.

Separately, **Charge Token Movement** (off by default) spends the Move action when you drag a
token on your own turn. See
[Combat and the Action Economy](Combat-and-the-Action-Economy#how-strict-do-you-want-it).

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

> The system swaps the token image, posts a chat line, applies a `morphed` / `altMode` status
> effect and shows a badge in the sheet header on its own — see
> [Powers, Spells and Morphing](Powers-Spells-and-Morphing#morphing-and-transforming). The macro
> below is only needed if you want an *animated* transition.

We now support transforming tokens for both morphing and transforming!

For morphing, go into the actor's sheet options (top right of the sheet) and supply an image for the "Morphed Token Image" input. This input only appears if morphing is enabled for the actor. Note: you may have to close and reopen the options dialog after checking the box to allow morphing in order to see the image input.

For transforming, a token image input can be found on the Alt-Mode items the actor has. This way, an actor can use different images depending on which mode they're currently in.

## Using a macro to animate token transformations
A macro can be used if you want to take advantage of transition animations. These instructions assume you're already acquainted with macros, but if not, read up on them [here](https://foundryvtt.com/article/macros/).

1. Install the [Sequencer](https://foundryvtt.com/packages/sequencer) module.
1. Install the [JB2A](https://foundryvtt.com/packages/JB2A_DnD5e) module.
1. Create a Morph/Transform macro using the script below.
1. Selecting a morphable/transformable token and triggering the macro should play an animation and change its image. If not, checking for errors in the developer's console (hit `f12`) will probably have helpful error messages. Feel free to stop by our [support](https://discord.com/channels/1072604934312296560/1072604934811426818) channel if you have any questions or issues.
1. Feel free to change the Sequence operations to customize the animation (see comments).

```js
main()

async function main() {
  const actor = token.actor;
  
  let newImage = null;
  if (actor.system.isMorphed) {
    newImage = actor.system.image.unmorphed;
  } else {
    await actor.update ({
      "system.image.unmorphed": actor.prototypeToken.texture.src,
    });
    newImage = actor.system.image.morphed;
  }

  changeTokenImage(actor, newImage);

  await actor.update({
    "system.isMorphed": !actor.system.isMorphed,
  });
}

/**
 * Changes the image for all tokens tied to the actor
 * @param {Actor} actor The actor who is changing
 * @param {String} newImage The location of the image file
 */
function changeTokenImage(actor, newImage){
  const tokens = actor?.getActiveTokens();
  for (const token of tokens) {
    new Sequence()
        .effect()
        .file("modules/JB2A_DnD5e/Library/Generic/Marker/EnergyStrands_01_Regular_Blue_600x600.webm") // Use any animation file here
        .atLocation(token)
        .scaleToObject(1.5) // Animation size
        .randomRotation()   // Remove for consistent animation orientation 
        .wait(1500)         // Delay between starting the animation and changing the token
        .thenDo(() => {
          token.document.update({
            "texture.src": newImage,
          });
        })
        .play()
  }
}
```