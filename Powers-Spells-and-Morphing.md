# Powers, Spells and Morphing

## Powers

Powers are bought out of a **pool** that sits in the sheet's sidebar. The **Powers** tab lists
what the character can spend on; using a Power opens a **cost selector** where the Power's cost is
variable, and the pool is decremented for you.

Different lines use different pools — Personal Power for Rangers, Grid Power for some Roles,
Energon for Cybertronians — and a character can have more than one.

### Energon

Transformers characters track **Energon** in the sidebar, in several strains:

| Strain | |
| --- | --- |
| Energon | the ordinary kind, with a maximum |
| Dark Energon | |
| Red Energon | |
| Primal Energon | |
| Synth-En | |

**Recharge** (the sidebar button) restores what the rules allow.

## Spells

The **Spells** tab holds known spells; spellcasting rolls use the **Spellcasting** skill, which is
one of the two skills that can draw on more than one Essence — see
[Skills and Rolling](Skills-and-Rolling).

## Areas of Effect

Weapon effects, spells and Powers can declare an **area** and a **shape**. Rolling one:

1. places the shape on the canvas — a live preview follows the cursor, the mouse wheel rotates it,
   left click confirms, right click skips placing and dismiss cancels;
2. targets every token fully or partially inside it;
3. rolls **once** and compares that single result against each target's Defence, which is what the
   combat rules require for Area of Effect and Blast attacks.

Where the effect's duration is longer than *Instant*, the area **stays on the map** and expires on
its own when the duration runs out.

> **"Multiple Targets (X, …)"** is a different mechanic — the shape only decides who is
> *eligible*, you pick up to X of them, and each is rolled for separately. That is not automated;
> target the tokens you want and roll normally.

## Morphing and transforming

Morphing (Power Rangers) and transforming (Transformers) are both toggled from the sheet sidebar,
and both are configured per-actor under **Sheet Options** in the sheet's title bar.

When a character morphs or transforms, four things happen:

1. **A status effect** is applied — `morphed` or `altMode`. That puts an icon on the token, a row
   in the Combat Tracker, and an entry on the Effects tab. Macros can test it with
   `actor.statuses.has("morphed")`.
2. **A badge appears in the sheet header.** The Alt Mode badge uses the Alt Mode item's own name,
   so "Ground Vehicle Mode" and "Aerial Mode" read differently.
3. **A line is posted to chat** — *"Jason morphs!"*, *"Bumblebee transforms into Ground Vehicle
   Mode!"*
4. **The token image changes**, if one has been set.

### Token images

- **Morphing** — set **Morphed Token Image** in the actor's Sheet Options. The input only appears
  once morphing is enabled for that actor; you may need to close and reopen the dialog to see it.
- **Transforming** — each **Alt Mode** item carries its own token image, so a character with
  several modes gets a different token for each.

If no image has been set, the system tells you rather than silently doing nothing.

Want an animated transition? There is a Sequencer/JB2A macro in the
[FAQ](Essence20-on-Foundry-VTT-FAQ#how-can-i-make-a-token-change-its-image-on-the-fly-for-morphingtransforming).

### Ranger armour

A Ranger's armour applies **on morphing**, not by equipping an Armour item. The exact steps are in
the [FAQ](Essence20-on-Foundry-VTT-FAQ#how-does-armor-work-for-power-rangers).

## Growing

The **Grow!** Perk gives a character the Towering trait and a size increase while their Monster
Form is active. For Threats, the GM-side equivalent — swapping a token between Normal and Grown
forms — is covered in
[Threats, NPCs and Vehicles](Threats-NPCs-and-Vehicles#make-my-monster-grow).
