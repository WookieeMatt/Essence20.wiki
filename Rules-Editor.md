# The Rules Editor

Every item in this system — a Perk, a Power, a weapon, an Origin, a piece of gear — can carry **rules**: small pieces of
data that tell the system what the item does. *"Edge on Targeting tests."* *"+2 Toughness while Transformed."* *"A Use
button: spend a Story Point for an extra Move action, once per turn."* The book items are built this way, and so can
yours be — no code, no module, just the item's **Rules** tab.

> **Rules or Active Effects?** An always-on stat change ("+1 Toughness", "upshift Infiltration") is an
> [Active Effect](Active-Effects). Anything with a **condition**, a **button**, a **choice** or a **trigger** is a rule.
> The Rules tab shows both, and its **Add** button picks the right one for you.

- [Where to find it](#where-to-find-it)
- [The Rules tab](#the-rules-tab)
- [Adding and editing a rule](#adding-and-editing-a-rule)
- [Compendium copies and "Acts as"](#compendium-copies-and-acts-as)
- [Conditions: "Only when…"](#conditions-only-when)
- [Numbers and formulas](#numbers-and-formulas)
- [Rule types](#rule-types)
- [Buttons and triggers: Use, Trigger, Reaction](#buttons-and-triggers-use-trigger-reaction)
- [Steps](#steps)
- [Player choices](#player-choices)
- [Prerequisites](#prerequisites)
- [The actor's Rules tab](#the-actors-rules-tab)
- [Editing rules as JSON](#editing-rules-as-json)
- [Worked examples](#worked-examples)
- [Troubleshooting](#troubleshooting)

---

## Where to find it

Open any item and choose its **Rules** tab. The tab lists everything the item does:

1. its **Active Effects**, each tagged **Always on**, **Off** or **Temporary**;
2. then its **rules**, each tagged **Rule** with a plain-English summary of what it does.

**Who can edit.** The item's owner or a GM, on an item that isn't in a locked compendium. Everyone else sees the same
list read-only. (To edit a book item, edit your *copy* of it — see
[Compendium copies](#compendium-copies-and-acts-as).)

**Live state.** On a character's own copy, some rules show their current state under them: an **On** tick box
(a Toggle), **− / +** buttons and `value / max` (a Pool of uses or points), or the player's pick with a **Change**
link (a Choice).

## The Rules tab

From top to bottom:

| Part | What it is |
| --- | --- |
| **Intro** | A one-line reminder of rules vs. effects. |
| **Inherited** notice | Shown on a copy that is still running its compendium original's rules. |
| **Acts as** | Homebrew items only: make this item work like a book item. |
| **Requires** | The item's [prerequisites](#prerequisites), with ✓ / ✗ on a character's copy. |
| The list | Effects, then rules. Each rule has a **pencil** (edit) and a **trash can** (delete). |
| **Add** | Adds an effect or a rule. |
| **Edit as JSON (advanced)** | The whole rule list as text, for power users. |

A rule with a problem is highlighted and lists its errors underneath — an unknown setting, a formula that can't be read,
a condition the system doesn't recognise. A rule that is switched off is greyed out.

## Adding and editing a rule

**Add** asks *"What should it do?"*:

- **Change a stat (Active Effect)** — opens the [Effect Wizard](Active-Effects#the-effect-wizard).
- **A rule** — 35 kinds, described in game words: *Change a roll*, *Add a button*, *When something happens…*,
  *Answer a roll…*, *Player choice*, *Give an item*, and so on.

Picking a rule kind opens the **Rule editor** with a sensible starting point. Nothing is saved until you press
**Save rule**, so closing the window leaves the item untouched.

The Rule editor:

- **Preview** — the top line shows the rule's plain-English summary, updated as you type. If the summary reads the way
  the book reads, the rule is right.
- **Kind of rule** — changing it starts the new kind fresh, but keeps the name and conditions.
- **The kind's own settings** — e.g. a roll change's *Edge*, *Snag*, *shift up* and *shift down*.
- **Name shown** — the label players see, in the Roll Options dialog and on chat cards. Keep it short and in your own
  words — *"Sea Legs"*, *"Related to language (Universal Translator: ↑3)"*.
- **Only when…** — the [conditions](#conditions-only-when).
- **Applies to** — who the rule works on, when the kind allows more than one (see [Scopes](#scopes)).
- **Copies stack** — whether two copies of the item both count (by default, only Perks you can take more than once).
- **Order** — when several rules touch the same thing, lower runs first.
- **Switched off** — keeps the rule but stops it working.
- **Show advanced settings** — reveals the less common options.
- **Steps** — for buttons and triggers, an ordered list with **Add a step** and up / down / delete controls.
- **Drop an item** onto the editor to fill an item field (e.g. the item a *Give an item* rule grants).

**Save rule** checks the rule first; if anything is wrong the problems are listed and nothing is saved.

> **Only the 35 core kinds have full forms.** Many specialised kinds (Zord timing, kits, Requisition, Megaform
> traits…) appear in the *Kind of rule* list but show only the common fields; set their own options in
> [JSON](#editing-rules-as-json). Each is documented in the comment at the top of its file in
> `module/rules/plugins/`.

## Compendium copies and "Acts as"

**A copy follows its original.** When you drag a book item onto a character, the copy runs the compendium item's rules
*live*: a fix to the book item reaches every character that already has it. The Rules tab says so:

> *These rules come from the compendium item this was made from. Saving rules here gives this copy its own.*

- **Making a copy its own:** edit, add or delete any rule (or save the JSON). The copy now keeps its own full list and
  stops following the original.
- **Going back:** delete all of the copy's own rules. An empty list means "follow the original" again.
  (So to make a copy do *nothing*, switch its rules off rather than deleting them.)
- A character's toggles, pools and choices are stored separately, so they survive either way.

**Acts as** — for a homebrew item with no book original. Drop a compendium item on the **Acts as** box and your item
works like it: it runs that item's rules, and anything the system does specially for that book item applies to yours.
The **✕** clears it. Useful for a renamed or reflavoured book item.

## Conditions: "Only when…"

A rule's conditions say *when* it applies. All of them must be true; an **any of** group needs just one. Tick **not** to
reverse a condition. In the editor each condition is a row: a family, then its detail (with suggestions as you type).

The summary turns them into English — `["skill:might", "self:morphed"]` reads *"on Might tests, while you are Morphed"*.

**The main families**

| Family | Examples | Reads as |
| --- | --- | --- |
| The roll | `skill:targeting`, `essence:strength`, `attack:melee`, `roll:initiative`, `roll:specialized`, `damage:stun` | on Targeting tests, on melee attacks… |
| The item used | `item:trait:blast`, `item:type:weapon`, `item:equipped`, `item:own` | with a Blast weapon, with this item… |
| You | `self:morphed`, `self:transformed`, `self:status:prone`, `self:skill:targeting>=d4`, `self:level>=5`, `self:toggle:on`, `self:hp<half` | while you are Morphed, while you're Prone… |
| The target | `target:tag:putty`, `target:status:stunned`, `target:size>=large` | against Putties, against a Stunned target… |
| The situation | `combat`, `ownTurn`, `vehicle:driving`, `ally:within:30`, `terrain:<terrain>`, `environment:<environment>` | in combat, on your turn, while driving… |
| A choice | `skill:{choice.skill}` | on tests with the skill you chose |
| A comparison | `calc:@level >= 5` | when your level is 5 or more |
| The player | `ask:you are hidden` | when the player says you're hidden |

`self:` reads the character the rule is on; `target:` reads the target (or, for a rule that applies to rolls *against*
you, the roller).

**When the system can't know.** Some conditions are about the story — *"while you can see your foe"*. Write these as
`ask:` conditions (shown as *"the player says…"*). A rule whose condition the system can't check is never guessed: it
becomes a **switch in the Roll Options dialog**, off by default, for the player to tick when it applies.

## Numbers and formulas

Any number in a rule can be a formula. Formulas allow `+ - * /`, brackets, `min`, `max`, `floor`, `ceil`, `abs` and
dice (`1d2`), and these references:

| Reference | Value |
| --- | --- |
| `@level` | the character's level |
| `@essence.strength` | an Essence score (`.current` for its current value) |
| `@skill.targeting.rank` | a skill's rank (d20 = 0 … 3d6 = 8) |
| `@pool.<key>` / `@choice.<key>` | a pool's value / a player's pick |
| `@actor.<path>` / `@item.<path>` / `@target.<path>` | any value on the character, this item, the target |
| `@count.allies.<ft>` / `@count.enemies.<ft>` | how many allies / enemies are that close |
| `@count.items.<type>` / `@count.equipped.<type>` | how many items of a type the character has / has equipped |
| `@var.<key>` | a value an earlier step set |

Example: Personal Power Supply raises Personal Power by `1 + floor(@level / 5)`. Anything a formula can't read counts as
0, and the Rules tab flags the formula.

## Rule types

These are the core kinds, grouped by what they do. The label in brackets is the name in the editor.

**Rolls**

| Type | What it does |
| --- | --- |
| RollModifier [Change a roll] | Edge, Snag, shift up / down, Specialize, or immunity to Snags / downshifts. Shows by name in the Roll Options dialog. |
| DialogSwitch [Roll option] | A tick box in the Roll Options dialog that adds shifts, Edge or damage when ticked. |
| Reroll | Reroll dice — which ones, how often, at what cost. |
| SkillSubstitution [Use a different skill] | Roll one skill in place of another, or the better of two. |
| DieSubstitution [Roll another die] | Use a different die, the better die, or a minimum. |
| RollDice [Change the dice] | A third d20, a d20 floor, a maximum die, a step up. |
| CritOnD2 | Critical success on a d2. |
| AimBonus [Better Aim] | Improve the Aim action. |
| Assist [Lend Assistance] | Change what helping (or being helped) does. |

**Defenses and damage**

| Type | What it does |
| --- | --- |
| Defense [Change a Defense] | Add to a Defense, use the best, halve, and more. |
| DamageModifier [Change damage] | More or less damage taken or dealt, by type; immunity. |
| DamageType | Change the type of damage dealt. |
| Cover | Ignore, reduce or grant cover. |
| ConditionImmunity | Immune to the listed Conditions. |
| CriticalOption [Critical Effect] | What a Critical Success does. |

**Numbers, movement, items**

| Type | What it does |
| --- | --- |
| DerivedStat [Change a number] | Add to, set, multiply or cap any number on the character. |
| Movement [Movement speed] | Change a movement type's speed. |
| MovementAction | Ignore rough terrain; pushing. |
| Sense [See in the dark] | Darkvision and other senses. |
| ItemModifier [Change another item] | Change the character's other items (e.g. every pistol). |
| WeaponTrait | Give weapons traits. |
| AttackCount | Extra attacks. |
| AlternateEffect | An alternate mode for a weapon. |
| Hardpoints | Transformers Hardpoints. |
| Qualification [Training and Qualification] | Training or qualification with items. |
| ActionCost [Make an action cheaper] | Make an action cost less (e.g. Aim as a Free action). |
| SurpriseExemption | Act in a surprise round. |

**Buttons, events and state**

| Type | What it does |
| --- | --- |
| Use [Button] | A **Use** button on the character sheet. |
| Trigger [When something happens] | Runs by itself when an event happens. |
| Reaction [Answer a roll] | A button on someone else's roll card. |
| Toggle [On/off state] | An on / off switch other rules can check (`self:toggle:<key>`). |
| Pool [Uses or points] | A counter with a maximum that resets per scene, mission or rest. |
| ChoiceSet [Player choice] | Asks the player to choose, once. |
| Grant [Give an item] | Gives the character another item. |
| Code [Code helper] | Runs a helper a module registered (`game.essence20.registerRuleHelper`). |

Beyond these there are well over a hundred specialised kinds — Zords and Megaforms, kits, Requisition, Energon,
sorcery, size, stances, multiple targets and more. They're listed in the editor's *Kind of rule* menu and set in JSON.

### Scopes

**Applies to** decides whose rolls and numbers a rule changes:

| Scope | Works on |
| --- | --- |
| self | the character with the item (the default) |
| incoming | rolls made **against** the character |
| aura | everyone within **Within (feet)** — allies, enemies or all (**Reaches**) |
| party / team | the party, or the team |
| crew / pilot / vehicle / driven | a vehicle's crew, its pilot, the vehicle |
| companion / owner | a companion, or its owner |
| host | the item an Upgrade is attached to |

More scopes come with specialised kinds — a Megaform, your own Zord, a bonded partner, a marked target.

## Buttons and triggers: Use, Trigger, Reaction

**Use** puts a **Use** button on the item. Pressing it:

1. checks the conditions;
2. checks the **limit** (per turn, round, scene, encounter, mission, session or rest);
3. pays the **cost** — an action (Free, Move, Standard) through the [action economy](Combat-and-the-Action-Economy),
   and/or a resource: *A pool on this item*, *A number on the character* (e.g. Personal Power), or *Story Points*;
4. runs its [steps](#steps) and reports to chat.

An item with several Use rules asks which one. Limits per scene, encounter and mission follow the
[Scene Clock](Combat-and-the-Action-Economy#the-scene-clock), so they work outside combat too.

**Trigger** runs by itself when its **event** happens:

| Group | Events |
| --- | --- |
| Time | turnStart, turnEnd, roundStart, combatStart, combatEnd, sceneStart, missionStart, sessionStart, rest |
| Rolls | afterRoll, hit, miss, initiativeRolled, targeted |
| Damage | takesDamage, wouldBeDefeated, defeated, dealtDamage, defeatedEnemy, droppedToZero |
| Forms | morph, unmorph, transform, untransform |
| Items | added, removed, itemAdded, equipped, unequipped |
| Other | conditionGained, lendAssistance, assisted, storyPointSpent, resourceSpent, essenceChanged, movedOnTurn |

Plus many more from the specialised kinds (powerUsed, applyingDamage, criticallyHit, megaformCombined…).

Useful Trigger settings:

- `outcome` — for roll events, only on a success, failure, Critical or Fumble.
- `watch` (with `within`) — fire when the event happens to an ally, enemy or anyone within a distance, not just to you.
- `prompt: true` — asks *"Use {name} now?"* before running.
- `removeOnStop: true` (for **added** only) — if the player cancels the steps (e.g. a pick), the item is taken off
  again. This is how "pick one of these when you take the Perk" items work.

**Reaction** puts a button on another character's roll card — answer an attack, lower a total, reroll. It has its own
range, outcome, cost and limit, and some card-only steps (negate the hit, lower the total, apply a late Snag).

## Steps

Buttons, triggers and reactions do things in **steps**, run in order. A step that can't go ahead stops the run and says
why in chat. Each step can have its own conditions, and most take **To** — who it acts on: self, target, targets,
party, team, and more.

| Step | Does |
| --- | --- |
| chat | Posts a line. Text can use `{name}`, `{target}`, `{choice.x}`, `{var.x}`. |
| spend / gainResource | Spend or regain a resource (Personal Power, Energon, a pool…). |
| heal / loseHealth / damage | Health and damage. |
| applyCondition / removeCondition / extendCondition | Conditions, optionally for a number of rounds. |
| roll | A Skill test against a DIF or Defense, with steps for success, failure and Critical. |
| grant / pickGrant / createItem / deleteItem / updateItem | Give, pick, make, remove or change items. |
| bank | Save a bonus for a coming roll. |
| grantActions / bonusAttack / spendAction | Extra actions and attacks. |
| setToggle | Flip a Toggle. |
| choose | Offer options, each with its own steps. |
| pick / pickPerk | Ask for a skill, Essence, damage type, ally, enemy… and remember it. |
| target / setTargets / pickAlly | Choose who the next steps act on. |
| askNumber / setVar | Ask for or work out a value for later steps. |
| mark / unmark | Mark a character (other rules can check `markedBy:`). |
| updateActor | Set or add to a value on the character. |
| require | Stop with a message unless a condition holds. |
| button | Post a chat button that runs more steps. |
| negateDamage / leaveAt | Inside a takesDamage / wouldBeDefeated trigger: cancel damage, or leave Health at a value. |

Specialised kinds add more — moving a token (`pickPoint` then `moveTo`), picking a sub-Perk, making an attack,
repeating steps, firing an event.

## Player choices

**ChoiceSet** asks the player once, when the item joins the character — a skill, an Essence, a damage type, a sense, a
movement type, a list you write, or free text. Its **key** names the answer, and other rules use it:

- in conditions: `skill:{choice.skill}`
- in text: `"About {choice.subject}"`
- in formulas: `@choice.key`

`rename: true` adds the pick to the item's name ("Expertise (Athletics)"). On the character's copy the Rules
tab shows the answer under the rule, with a **Change** link to ask again.

A **pick** step inside a button or trigger stores its answer the same way.

## Prerequisites

The **Requires** line edits an item's prerequisites — the same condition language, in a version of the editor with
**The character needs** and **+ Add a level requirement**. On a character's copy each prerequisite shows ✓ (met),
✗ (not met) or ? (the player says).

How strictly they're applied is the world setting **Prerequisites**: off, warn (the default) or strict. An `ask:`
prerequisite never blocks. See [Perks and Roles](Perks-and-Roles).

## The actor's Rules tab

Every character, NPC, companion, Zord, Megaform, vehicle and Party sheet has a **Rules** tab — everything currently
working on that actor:

- **Active Effects**, grouped as Conditions, Area Effects, Temporary, Always On and Inactive, each with its source
  item, its time left, and on / off and edit controls. An effect that comes from an item is switched off here, or
  deleted on the item.
- **Rules from items** — one card per item, each rule with its summary and live state (on / off, `value / max`, the
  pick). Rules that only apply sometimes are in *italics*; rules that reach beyond the character (an aura, a crew
  bonus) are tagged.

Each rule has **Open the item** and **Send to chat** buttons. Nothing is edited here — open the item to change it.

## Editing rules as JSON

**Edit as JSON (advanced)** shows the item's whole rule list as text, with **Save rules**. It's the quickest way to
copy rules between items, reorder them, or set options the forms don't show. A JSON mistake is reported and nothing is
saved; rule problems show on the list after saving.

A rule is an object with a `type` and that type's settings:

```json
[
  { "type": "RollModifier", "label": "Sea Legs", "when": ["skill:athletics"], "edge": true }
]
```

## Worked examples

**Edge on a skill** — *Sea Legs*:

```json
[{ "type": "RollModifier", "label": "Sea Legs", "when": ["skill:athletics"], "edge": true }]
```

**Either of two skills** — *Recruiter*:

```json
[{ "type": "RollModifier", "label": "Recruiter", "when": [{ "any": ["skill:deception", "skill:persuasion"] }], "edge": true }]
```

**A Defense bonus that depends on your form** — *Plated Carapace*:

```json
[{ "type": "Defense", "defense": "toughness", "amount": 2, "when": ["self:transformed"] }]
```

**A number that grows with level** — *Personal Power Supply*:

```json
[{ "type": "DerivedStat", "label": "Personal Power Supply", "path": "system.powers.personal.max", "op": "add", "value": "1 + floor(@level / 5)" }]
```

**A button with a cost and a limit** — *Aggressive*:

```json
[{
  "type": "Use", "label": "Extra move for a Story Point", "when": ["combat"],
  "cost": { "resource": { "storyPoints": true }, "amount": 1 },
  "limit": { "per": "turn" },
  "steps": [
    { "do": "grantActions", "move": 1 },
    { "do": "chat", "text": "{name} gains an extra Move action this turn." }
  ]
}]
```

**A choice another rule reads** — *Student*:

```json
[
  { "type": "ChoiceSet", "key": "subject", "label": "Subject of study", "from": "text" },
  { "type": "DialogSwitch", "label": "About {choice.subject} (Student: Edge)", "when": ["not:attack"], "edge": true }
]
```

**"Pick one of these when you take it"** — *Signature Weapon* (its list of weapons is the menu):

```json
[{ "type": "Trigger", "event": "added", "label": "Pick one from the list", "removeOnStop": true,
   "steps": [{ "do": "pickSubPerk", "key": "perks", "required": true }] }]
```

**A switch, a button and an aura together** — *Jammer*: a Toggle `on`, a Use rule that flips it, and a RollModifier
with `"scope": "aura"`, `"radius": 30`, `"affects": "all"` and `"snag": true` that applies while `self:toggle:on`.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| The rule is red with an error | An unknown setting, an unreadable formula or a condition the system doesn't know. The error says which. |
| It never applies | Read the summary line — does it say what you meant? Check **Switched off**, and that equipment is equipped (rules on gear only count while equipped, unless set to apply always). |
| It shows as a switch in the roll dialog instead of applying | One of its conditions can't be checked automatically — by design. Tick it when it applies, or use a condition the system can read. |
| My copy ignores changes to the book item | The copy has its own rules now. Delete them to follow the book item again. |
| My copy still follows the book item after I deleted its rules | Expected — an empty list follows the original. Switch rules off instead. |
| Two copies of a Perk double up (or don't) | Set **Copies stack**. |
| A specialised kind shows no settings | Its settings are set in [JSON](#editing-rules-as-json). |

> Building items for a module or a pull request? See [Automating a Perk](Automating-a-Perk) for the contributor side —
> checks, tests and adding new rule kinds.
