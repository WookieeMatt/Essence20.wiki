# Compendiums and Sourcebooks

## What ships with the system

Over thirty Item compendiums, one per sourcebook, grouped by game line in the Compendiums
sidebar — plus a **Conditions** pack of status effects and a **Power Ranger Core Rulebook –
Applied Effects** pack.

### G.I. Joe
G.I. Joe Core Rulebook · Cobra Codex · Ferocious Fighters: Factions in Action Vol 1 ·
General Hawk's Personnel Files · Intercontinental Adventures: Factions in Action Vol 2 ·
Operation Cold Iron · Operation Snakebit · Quartermaster's Guide to Gear ·
Sgt Slaughter Sourcebook

### Power Rangers
Power Ranger Core Rulebook · Power Ranger Core Rulebook – Applied Effects · Across the Stars ·
Beneath the Helmet · A Jump Through Time · Finster's Monster-Matic Cookbook ·
Through the Shattered Grid · Power Rangers Adventures

### Transformers
Transformers Core Rulebook · Decepticon Directive · The Enigma of Combination ·
Technorganic Secrets · Transformers One Sourcebook · Transformers Adventures ·
Transformers Extras

### My Little Pony
My Little Pony Core Rulebook · Dark Skies Over Equestria · In a Jam · Knights of Canterlot ·
Story of the Seasons

### Welcome to Night Vale
Citizens' Guide

### Cross-line
Field Guide to Action and Adventure · Conditions

---

## Why the descriptions are empty

Almost every item ships with **no description text, on purpose**. Copyright prevents this project
from redistributing Renegade Game Studios' words. What each item does carry is its **source book
name and page number**, so you can look it up.

Everything *mechanical* is filled in — an item's numbers, its Active Effects, its automation. It is
only the prose that is missing.

If you own the PDF of a book, the **Book Description Importer** will read your own copy and fill
the descriptions in for your own world. Nothing is uploaded and nothing is written back into the
system's packs. See [Importing Content](Importing-Content#book-description-importer).

## The Compendium Browser

Searching thirty packs one at a time is miserable. The **Compendium Browser** searches all of them
at once.

**Opening it:** the button at the bottom of the **Compendiums** sidebar, or the bottom of the
**Items** sidebar. From a macro or the console: `new game.essence20.CompendiumBrowser().render(true)`.

**Using it:**

- One **tab per item type** — Perks, Roles, Origins, Influences, Powers, Spells and so on — with
  all the equipment types (armour, gear, shields, upgrades, weapons, weapon effects, magic
  baubles, equipment packages) merged into a single **Equipment** tab that has its own Type filter.
- A **sidebar of filters** that changes with the tab: a Perk tab filters on prerequisites and
  source, a weapon on availability and skill, and so on.
- A **source filter**, so you can narrow to one book.
- **Drag results straight onto a sheet.**

### Limiting it to the books you use

`Configure Settings → Essence20 → Configure Sourcebooks` ticks exactly which books this world
draws on. Setting the world's **Game Line** switches the other lines off for you; turn individual
books back on from here if you are running a crossover.

This is a display filter. The packs stay installed, and anything already on a sheet keeps working.

## Building your own content

Compendium content is editable like any other. To contribute content back to the project, see
[Compendium Workflow](Compendium-Workflow) — packs are stored as JSON source files and compiled,
so a content PR is a readable diff.
