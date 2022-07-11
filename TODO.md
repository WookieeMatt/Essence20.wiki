### Miscellaneous TODOs
- Rolling - Add specialized checkbox to dialog box
  - https://github.com/WookieeMatt/Essence20/pull/63
- Button to roll initiative next to dropdown
  - https://github.com/WookieeMatt/Essence20/pull/65
- Weapons
  - Trait/element dropdown
  - Button to add additional alternate effects
    - This is possible but could be tricky
    - DnD5e has an example of this in their actor Feature dialogs for adding multiple damage formulas
    - See templates\items\parts\item-action.html line 38 and module\item\sheet.js line 294
    - Also see template.json line 464 for data structure
  - Damage sometimes displays `[object Object]` instead of a number
- Spectrum Features (below)
- Zords - Hide Science and Social on sheet
- Set manifest to raw in system.json so we can update in-app
   - https://raw.githubusercontent.com/WookieeMatt/Essence20/main/system.json
   - https://github.com/WookieeMatt/Essence20/pull/63
- Add more buttons for displaying skills/features/etc into chat
- Stop using deprecated foo.data and use foo.system instead
- Ranger Perks need to be a separate tab
  - https://github.com/WookieeMatt/Essence20/pull/64
- Powers tab should contain abilities that consume Personal Power
  - All seem to cost 1
  - Button to use and decrement Personal Power

### UI Organization
- Skills/specializations
- Essences are currently grouped with movement and conditioning
- Full redesign on Threat sheet to make it more Stat block-esque

### Questions/Things to Investigate
- NPCs - Should they just be removed? - YES
   - Merge NPC/Threat as one sheet
- Figure out Zord Combiners
- Getting all item types to work as drag and drop
- Where to add each Spectrum Feature on sheet?

### Spectrum Features
- Black - Quips and Speeches
  - Page 32
  - Consumable resource (max 11)
  - Add int field to sheet
    - Button to decrement and send message to chat
- Blue - Idea Points
  - Page 37
  - Consumable resource (max 8)
  - Add int field to sheet
    - Button to decrement and send message to chat
- Green - Solo strike
  - Page 44
  - Add upshift dropdown to sheet (max 4)
- Pink - Volley Shots
  - Page 47
  - Consumes Personal Power
  - Add int field to sheet for # of shots (max 6)
- Red - Power Strike
  - Page 52
  - Consumes Personal Power
  - Add amount of damage to sheet (max 4)
- Yellow - Follow-up Die
  - Page 55
  - Consumes Personal Power
  - Add upshift dropdown to sheet (1d2/4/6/8/10)
- White - Grid Relic Skill Die
  - Page 60
  - Skill dice can be set in the weapon as normal; shouldn't need to do anything here