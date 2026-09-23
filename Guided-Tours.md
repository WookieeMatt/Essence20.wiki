# Guided Tours

The system ships fifteen in-app **Foundry Tours**. They are the fastest way to learn the
interface, and between them they cover most of what this wiki describes.

## Finding them

- `Settings → Tour Management`, in the **Essence20** category, or
- the <kbd>?</kbd> control in a character sheet's title bar.

New worlds are offered the **Welcome** tour on first load.

## The tours

| Tour | Covers | Wiki page |
| --- | --- | --- |
| **Welcome to Essence20** | A short orientation: the sidebar, the compendium packs, the Compendium Browser, system settings | [Getting Started](Getting-Started) |
| **The Character Sheet** | A guided walk around the sheet, using a demo character | [The Character Sheet](The-Character-Sheet) |
| **Skills and Essences** | The four Essences, skill shifts and the Skill Picker | [Skills and Rolling](Skills-and-Rolling) |
| **Making a Roll** | Rolling a skill, reading the Roll Options dialog, and what lands in chat | [Skills and Rolling](Skills-and-Rolling) |
| **Gear and Weapons** | Weapons, weapon effects, upgrades, armour and shields | [Gear and Equipment](Gear-and-Equipment) |
| **Perks and Roles** | Where a character's abilities come from, and how Level drives advancement | [Perks and Roles](Perks-and-Roles) |
| **Powers and Morphing** | Power pools, spending on Powers, and morphing | [Powers, Spells and Morphing](Powers-Spells-and-Morphing) |
| **Transformers** | Energon, Alt Modes and transforming | [Powers, Spells and Morphing](Powers-Spells-and-Morphing) |
| **Active Effects** | How Active Effects change a character, and where to find them | [Active Effects](Active-Effects) |
| **Threats and Combat** | NPC sheets, rolling initiative, and the combat tracker | [Combat and the Action Economy](Combat-and-the-Action-Economy) |
| **Vehicles, Zords and Megaforms** | The three machine sheets, their crews, and how a Megaform combines its Zords | [Threats, NPCs and Vehicles](Threats-NPCs-and-Vehicles) |
| **Story Points** | The tracker, the shared pool, every way to spend it, and who is allowed to | [Story Points](Story-Points) |
| **Building Items** | The Item sheet, and how Items attach to each other | [Gear and Equipment](Gear-and-Equipment) |
| **Links and Macros** | Clickable check links in text, and turning Items into hotbar macros | [Enrichers and Macros](Enrichers-and-Macros) |
| **Importing From Your Books** | Turning stat blocks, rulebook text and adventure PDFs into world content | [Importing Content](Importing-Content) |

## They do not touch your data

The sheet tours create a temporary demo character in a folder named **Essence20 Tours** and delete
it again when the tour ends. Your own Actors are never modified.

## Contributing a tour

Tours are JSON files in `tours/`, registered in `module/tours/index.mjs`, with their text in
`lang/en.json` under `E20.Tours`. The design notes are in `docs/TOURS_PLAN.md`. See
[Contributing](Contributing).
