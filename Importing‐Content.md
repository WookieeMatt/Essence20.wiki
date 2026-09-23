# Importing Content

Three GM tools, all of them for getting material out of a book you own and into your world.

> **All three read the PDF in your browser.** The file goes in through a plain file input and is
> never uploaded to your Foundry server, never written to the data directory, and never sent
> anywhere. Nothing is written into the system's own packs.

---

## Book Description Importer

`Configure Settings → Essence20 → Book Descriptions → Import Descriptions`

The compendiums ship with empty descriptions because this project cannot redistribute Renegade's
text. If you own the book, this reads **your** copy and fills the descriptions in for **your**
world.

1. Pick the book from the list and choose your PDF.
2. The importer works out the page layout — body font, text floor, headers and footers,
   folio offset — and matches the text it finds against the compendium items for that book.
3. Review what it found, then apply.

The extracted text is stored in a **world setting** and applied when an item renders. It stays in
your world, never reaches `packs/`, and is not part of anything you export or share.

---

## Stat Block Importer

Paste a Threat or NPC stat block out of a sourcebook PDF and get an Actor.

The window has two panes: your paste on the left, a live preview of what it parsed into on the
right, with diagnostics. The preview re-parses as you edit, so **the textarea is the correction
surface** — if a block parses badly, fix the paste rather than fixing the Actor afterwards.

It will:

- parse several stat blocks at once and create an Actor for each;
- match Perks, weapons and Threat Powers against the compendium, so the created Actor carries
  real linked items and their Active Effects rather than plain text;
- tell you how many matches carried effects, so you can see what it brought in;
- build simple items for the things it could not match.

---

## Adventure Importer

`Configure Settings → Essence20 → Adventures → Import Adventure`

Turns an adventure PDF you own into real documents in your world — Journal Entries you then own
and edit like anything else. There is no render-time injection here and no world setting: once
imported, the text is yours.

It produces:

| | |
| --- | --- |
| **Journal Entries** | One per chapter and section, following the book's own outline |
| **Scenes** | Maps lifted from the page and scaled so a five-foot square lands near Foundry's default grid |
| **Threats** | Stat blocks found in the text, run through the stat block parser and matched against the compendium |
| **Roll Tables** | Tables found in the text |

**The structure is the book's own.** These adventures carry a PDF outline — *Operation: Cold Iron*
has 244 nested entries, down to individual rooms — so nothing has to be guessed about what is a
chapter and what is a section. A book with **no outline cannot be imported** and will say so,
rather than being carved up by a heuristic that would quietly get it wrong.

Maps are written to an `adventure-maps` directory under your world, so an import can be found and
removed as a whole.

Nothing is written until you have seen what was found and said yes.
