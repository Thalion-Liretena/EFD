# Changelog

Echoes of the First Dawn is released as one package with one **EFD version**. Each EFD version lists the script versions it ships and what changed for players. The scripts keep their own version numbers, which NovelAI shows when you import them.

- A new **minor** EFD version (0.2.0) brings new features; a **patch** version (0.1.1) only fixes things.
- **Lorebook changed** tells you whether you need to re-import `lorebook/EFD.lorebook` when you update an existing story (see *Updating an existing story* in the [README](README.md#updating-an-existing-story)). Scripts are always updated by importing them over the old ones.

---

## EFD 0.7.0 — Tools and Trade Update (2026-12-19)

An update for thieves and traders: lockpicks and crowbars become entry tools that open locks, ease forcing doors and disarming traps, a new Sell goods action sells everything you marked in one offer, and paying with coins now makes change. Blunt blows that don't injure you leave you Winded instead of Wounded.

**Lorebook changed:** yes (Economy prices for lockpicks, crowbars and masterwork or magic entry tools).

| Script | Version |
| --- | --- |
| EFD-Core | 0.46.0 |
| EFD-Base | 0.165.0 |
| EFD-Theme | 0.32.0 |
| EFD-Map | 0.3.2 |
| EFD-Character | 0.37.0 |
| EFD-Inventory | 0.29.0 |
| EFD-Journal | 0.12.2 |
| EFD-Encounter | 0.22.0 |
| EFD-Encounter-Data | 0.8.0 |
| EFD-Relationships | 0.6.1 |
| EFD-Promotion | 0.1.1 |
| EFD-Dungeons | 0.21.0 |
| EFD-Dungeons-Data | 0.13.0 |
| EFD-Dungeons-Theme | 0.6.0 |

### Added

- **Winded** (Character 0.37.0): a new status effect for getting the wind knocked out of you. Being slammed against a wall, thrown to the ground or punched in the gut used to count as a wound; when the blow doesn't really injure you, it now makes you **Winded** 1–3 instead (−1 per level on skill checks, like every effect). Winded passes on its own: one level every 30 minutes, or all of it after 30 minutes of **Wait** or **Sleep**. The AI is now told the difference between a real wound, being winded and being tired (Exhausted still comes only from going without sleep or a failed spell), and the narrator reads that Winded means short of breath, not injured. Bruises count for nothing: a bruising grip, a grab, being held or pinned or handled roughly no longer gives Wounded (or Winded). See [Status effects](README.md#status-effects).
- **Entry tools** (Inventory 0.29.0, Dungeons 0.21.0, Character 0.36.0, Base 0.165.0): a new item type for lockpicks, crowbars and the like. Each entry tool is either **finesse** (lockpicks, picklock sets, skeleton keys, trap probes) or **force** (crowbars, pry bars, wedges, rams), and can be masterwork (+1) and/or magic (+1). Only tools carried on the body count (in a worn bag or container, not dropped), and the best one is used automatically. On the Local Map:
  - **Pick lock** needs a finesse tool; without one the button is greyed out (*Pick lock (needs lockpicks)*).
  - **Disarm trap** works without tools but is one grade harder; a finesse tool removes the penalty.
  - **Force** works without tools but is one grade harder; a force tool removes the penalty.
  - The tool's quality adds to the roll and shows in the check toast.
  - A **critical failure** damages the tool used: it stops counting until you mend it with **Repair** or a **Fetch mending offer**. Entry tools are never used up.
  - Dungeon loot can hold entry tools, and the Economy prices them (lockpicks about 1 gold, a crowbar about 4 silver; masterwork ×5, magic ×20, both ×50).
  - Items you already own stay **Tool**; turn on Inventory Cheats and use **Edit** to make your lockpicks an entry tool.
- **Sell goods** (Inventory 0.28.0): a new right-click action for selling the items you marked to sell. Select the passage with the trader, right-click and choose **Sell goods**. A window lists every item marked to sell (all ticked; untick what you want to keep back). **Offer** asks the AI which of them this trader buys and what they pay for each. The offer lists the items they buy with their price, all ticked, says what they turned down and why, and shows the **Total** of the ticked items; unticking an item takes its price off the total. **Sell** removes the ticked items from the inventory, puts the total in the coin purse and writes one or two paragraphs of the sale into the story. **Cancel** changes nothing. See [Right-click menu](README.md#right-click-menu).

### Fixed

- **Change when paying with coins** (Inventory 0.27.2): when a Fetch transaction asks for a coin you don't have enough of, you now pay with a larger coin and get the change back (a silver for copper, a gold for silver), instead of paying only what you had of that coin. Paying 5 copper with 4 copper and some silver in the purse takes a silver and gives 5 copper back. The Transaction window says when change will be made, and the toast names the coins paid and the change. Only when the whole purse is worth less than the price does Confirm still pay just what it holds of each coin.

---

## EFD 0.6.0 — Mobile Optimization (2026-12-15)

A layout update for playing on phones and small screens: the sheet lists of Settings and the script dialogs move to a row of buttons at the top, and a new Display Style setting switches to a compact Mobile layout. New stories also get an author, title and genre header in their Memory, and every Lorebook sheet now opens with a space after its bracket.

**Lorebook changed:** yes (every sheet and template; see below).

| Script | Version |
| --- | --- |
| EFD-Core | 0.46.0 |
| EFD-Base | 0.164.0 |
| EFD-Theme | 0.32.0 |
| EFD-Map | 0.3.2 |
| EFD-Character | 0.35.1 |
| EFD-Inventory | 0.27.1 |
| EFD-Journal | 0.12.2 |
| EFD-Encounter | 0.22.0 |
| EFD-Encounter-Data | 0.8.0 |
| EFD-Relationships | 0.6.1 |
| EFD-Promotion | 0.1.1 |
| EFD-Dungeons | 0.20.0 |
| EFD-Dungeons-Data | 0.13.0 |
| EFD-Dungeons-Theme | 0.6.0 |

### Added

- **Display Style setting** (Core 0.46.0): Settings > Core has a new **Display Style** choice, Desktop (default) or Mobile. Mobile is meant for phones: the sheet buttons at the top of Settings and the script dialogs get the compact look of the buttons on the sheets and are at most half a line wide, so at least two fit side by side (long names end in "…"), a setting's controls sit under its name at full width, and list rows (attributes, skills, items, status effects, bonds, also the sidebar Skills) put their value, counters and buttons on a second line under the name.

### Changed

- **Sheet buttons on top** (Core 0.46.0): Settings and the Character, Inventory, Journal and Relationships dialogs no longer show the sheet list in a column on the left. The sheets are a row of buttons at the top that stays in place, and the selected sheet fills the space below and scrolls on its own. Buttons in these dialogs have no extra space above and below any more, so the rows sit closer together. The map dialog is unchanged. See [The toolbar](README.md#the-toolbar).
- **New story Memory header**: the scenario's Memory now opens with one bracketed block naming author, title, tags, genre and narration. Only new stories get it; to use it in an existing story, copy it from the Memory of a new story made from `EFD.scenario`.

### Fixed

- **A space after the opening bracket** (Lorebook, Character 0.35.1, Inventory 0.27.1, Journal 0.12.2, Relationships 0.6.1, Promotion 0.1.1): every Lorebook sheet and template now opens with a bracket followed by a space or a line break (`[ Location: Name` instead of `[Location: Name`), and so do the entries the scripts write (Protagonist, Attributes, Skills, Inventory, Tasks, News, Relationships, Bond). Sheets the AI drafts through Promotion get the space added. The scripts still read sheets written the old way. Re-import the Lorebook to get the new sheets (see [Updating an existing story](README.md#updating-an-existing-story)); the script entries update themselves the next time they change. See [What the AI reads](README.md#what-the-ai-reads).

---

## EFD 0.5.0 — Wound Care Update (2026-12-15)

A small update about getting hurt and getting better: every wound, poisoning and sickness is now its own entry with the place it struck, Treat works on each one and tells you why it can't, relationship reviews stay true to the story, and the README introduces every nation to help you pick a start.

**Lorebook changed:** no.

| Script | Version |
| --- | --- |
| EFD-Core | 0.45.1 |
| EFD-Base | 0.164.0 |
| EFD-Theme | 0.32.0 |
| EFD-Map | 0.3.2 |
| EFD-Character | 0.35.0 |
| EFD-Inventory | 0.27.0 |
| EFD-Journal | 0.12.1 |
| EFD-Encounter | 0.22.0 |
| EFD-Encounter-Data | 0.8.0 |
| EFD-Relationships | 0.6.0 |
| EFD-Promotion | 0.1.0 |
| EFD-Dungeons | 0.20.0 |
| EFD-Dungeons-Data | 0.13.0 |
| EFD-Dungeons-Theme | 0.6.0 |

### New

- **Wounds you can tell apart** (Character 0.35.0): every hit is now its own wound, with the body zone it struck and who dealt it, and every poisoning and festering wound is its own entry too. Treat Wounds lets you pick which wound to treat ("Torso 2 (Bandit A)" or "Left leg 1 (Wolf)"), and each wound can be treated once a day. At midnight each wound rolls its own recovery, and an untreated wound that festers names itself ("festering left leg wound"). The Status page, the sidebar and the story's character entry list where you are hurt ("Wounded 3 of 4 (left leg 1, torso 2)"). Wounds from before the update show as "unknown place". See [Treating with medical supplies](README.md#treating-with-medical-supplies).

### Fixed

- **Relationship reviews stick to the story** (Relationships 0.6.0): reviews and new bond descriptions no longer invent shared history or get names wrong as often. The AI now knows your character's name and never proposes a bond with your own character. It writes only what the story shows and leaves out the rest, instead of filling in debts or promises that never happened. From a person's Lorebook sheet it learns only who they are (race, role, character), not their agenda, secrets or ties to others. Names match on their words, so the story's "Nara Pike" updates your bond "Nara" instead of proposing a second bond, and selecting "Nara" links the Nara Pike sheet when the story uses that full name. See [Relationships](README.md#relationships).
- **New wounds can be treated the same day** (Character 0.34.0): Treat Wounds and Treat Poison stayed greyed out for the rest of the day after any treatment, even for a fresh wound or poisoning. Now each wound or poisoning can be treated on its own once a day (see above), so a new one can be treated even after an earlier attempt. See [Treating with medical supplies](README.md#treating-with-medical-supplies).
- **Why a Treat button is greyed out** (Character 0.34.0, Inventory 0.27.0): the Status page now shows the reason in the effect's description, as the sidebar does. When you own fitting supplies but don't carry them, the reason names the item and where it is, for example "Small Salve Pot is on Unassigned (in Leather satchel), not carried. Move Leather satchel to Worn to use it."

### Documentation

- **Choosing where to start**: the README now introduces each of Iskara's twelve nations (landscape, climate, peoples, regions, what kind of start it makes), with an overview table, to help you pick a starting region. See [Choosing where to start](README.md#choosing-where-to-start).

---

## EFD 0.4.0 — Sidebar Extension Update (2026-12-13)

The EFD sidebar grows: your status effects with a one-click Treat button, and during fights an Initiative section that shows who acts next and how everyone in the fight is faring, in words, never numbers. Dungeon hazards you spotted no longer catch you off guard, permissions are asked once on story load, and undo now takes back wounds, poison and fight progress.

**Lorebook changed:** no.

| Script | Version |
| --- | --- |
| EFD-Core | 0.45.1 |
| EFD-Base | 0.164.0 |
| EFD-Theme | 0.32.0 |
| EFD-Map | 0.3.2 |
| EFD-Character | 0.33.0 |
| EFD-Inventory | 0.26.1 |
| EFD-Journal | 0.12.1 |
| EFD-Encounter | 0.22.0 |
| EFD-Encounter-Data | 0.8.0 |
| EFD-Relationships | 0.5.0 |
| EFD-Promotion | 0.1.0 |
| EFD-Dungeons | 0.20.0 |
| EFD-Dungeons-Data | 0.13.0 |
| EFD-Dungeons-Theme | 0.6.0 |

### New

- **Status in the EFD sidebar** (Character 0.30.0): a new **Status** section in the EFD panel lists your current status effects with their level, their modifier and the total. Wounded, Poisoned and Sick have an icon-only Treat button (a cross) that opens the medical supplies list, as on the Status page. A greyed-out button's reason is in the effect's description. See [The EFD sidebar](README.md#the-efd-sidebar).
- **Initiative in the EFD sidebar** (Character 0.31.0, Core 0.45.0): during a fight, a new **Initiative** section between Tile Info and Skills shows who holds the initiative, what to write next (an action or a reaction, with a selected skill) and everyone in the fight with a state word (Unhurt, Wounded, Badly wounded, Mortally wounded, Incapacitated, Defeated), never numbers. It appears when a hostile encounter begins or the first combat check is made and goes away when the fight ends. See [Combat](README.md#combat).

### Changed

- **Known and unknown hazards in dungeons** (Dungeons 0.20.0, Base 0.164.0, Encounter 0.22.0): when you step onto a hazard such as a spore cloud, the story now knows whether you spotted it before. If you did (passive Perception or Search), the scene starts with you stopping short of it, unharmed, and you decide how to deal with it. If you didn't, you may walk right into it, as before. See [Dungeons](README.md#dungeons).

### Fixed

- **Permission dialog hidden behind the map** (Core 0.45.1): on a freshly imported scenario, EFD-Core asked for *Modify Document Content* only on the first map move, and NovelAI's permission dialog opened behind the map, so the move could not finish. Core now asks for all its missing edit permissions once when the story loads, before you open the character sheet or the map. See [Installation](README.md#installation).
- **Starting equipment failed with full rations or a full purse** (Inventory 0.26.1): generating starting equipment stopped with *Not enough coin purse or ration capacity for the starting grant* when the 10 silver, 10 copper or two days of food and water did not fit, for example after rations were filled by hand or with food and drink items, or when a low Strength keeps the ration maximum small. The grant is now capped at the limit, the rest is discarded and the generated equipment is kept. See [Getting started](README.md#getting-started).
- **The AI wrote its own scene header lines** (Base 0.163.0): the AI sometimes copied the `[ date | time | part of day | weather | place ]` line into its response. Such a line is now removed right after the response, and prose that followed it on the same paragraph stays. The suite's own headers are untouched, and narrative time ignores the copied line. See [Stepping into the story](README.md#stepping-into-the-story).
- **Initiative stayed with you for a whole fight** (Character 0.33.0): in a fight against several foes the AI kept giving you the initiative turn after turn, even while foes were attacking. The skill check now uses the fuller initiative rules of SES Skills again: hitting or dropping one foe does not give you time against the others, an attack already underway goes first when timing is unclear, other foes keep acting during your action, and the check's reason names the deciding timing. When the opposition has the initiative, the response may no longer settle the foe's move and hand you a fresh opening. See [Combat](README.md#combat).
- **Undo and redo kept status effects** (Character 0.32.0): undoing a response that wounded or poisoned you left the wound or poison in place, and redo could not bring it back. Status effects, the fight (foe damage, initiative, companion injuries) and practice marks are now saved with each story response and restored on undo, redo and history jumps. Armour damage (Inventory) is not undone yet. See [Undo, retry and saving](README.md#undo-retry-and-saving).

---

## EFD 0.3.0 — Combat and Provisions Update (2026-12-13)

Fights get real consequences without hit points for you: armour protects the body zone that is hit, weapons and spells deal damage that foes can count against their Toughness, weapons are held in hand, companions fight beside you, and being outnumbered hurts your defence. The AI still tells the fight; the suite keeps the score, inside the AI requests it already makes. Food and drink items now refill your rations, items can be marked to sell, every chapter opens with a scene header, and night camps bring fewer encounters.

**Lorebook changed:** yes (a **Combat** line on every creature and encounter sheet, arms and armour prices, template guidelines).

| Script | Version |
| --- | --- |
| EFD-Core | 0.44.0 |
| EFD-Base | 0.162.0 |
| EFD-Theme | 0.32.0 |
| EFD-Map | 0.3.2 |
| EFD-Character | 0.29.0 |
| EFD-Inventory | 0.26.0 |
| EFD-Journal | 0.12.1 |
| EFD-Encounter | 0.21.0 |
| EFD-Encounter-Data | 0.8.0 |
| EFD-Relationships | 0.5.0 |
| EFD-Promotion | 0.1.0 |
| EFD-Dungeons | 0.19.0 |
| EFD-Dungeons-Data | 0.13.0 |
| EFD-Dungeons-Theme | 0.6.0 |

### New

- **Armour that protects** (Inventory 0.22.0, Character 0.26.0): armor items have a weight (**light** = not metal, **heavy** = metal), the body zones they cover (head, torso, arms, legs) and a condition. Light armour blocks once and is then damaged; heavy armour blocks, becomes worn, blocks once more and is then damaged. Damaged armour protects nothing until it is repaired. Before every combat check the suite rolls where a blow would land and tells the AI what the armour there does; after the response it applies the hit if one landed. Items you already have get weight and zones from their name. See [Combat](README.md#combat).

- **Armour hampers magic** (Character 0.26.0): every Spellcasting and Summoning check is −1 per light piece and −2 per heavy piece you wear.

- **Block damage with armour?** (Character 0.26.0): when the story wounds you outside a skill check and working armour covers the spot that was hit, a decision lets the armour take the blow instead. A short passage then tells how it caught it. See [Decisions](README.md#decisions).

- **Foes have Toughness, weapons deal damage** (Character 0.26.0, Encounter 0.19.0, lorebook): every creature and encounter sheet has a **Combat** line with its **Toughness** (points of damage before it is defeated; armour adds to it) and the **Damage** it deals (2 for large creatures). An encounter now rolls how many foes come and who strikes first. A successful attack deals 1 (any weapon or unarmed), +1 for a masterwork weapon, +1 for a magic weapon, +1 on a critical success. A single-target spell deals 2, an area spell 1 to each target, doubled on a critical success; a failed spell exhausts you, a critically failed one wounds you. The AI is told when a foe is defeated.

- **Masterwork and magic weapons** (Inventory 0.22.0, Dungeons 0.16.0, lorebook): weapons can be masterwork (uncommon) and/or magic (rare). Prices in the world lore: about ×5 for masterwork, ×20 for magic, ×50 for both. Dungeon loot gives masterwork items from the fine tier up and magic from the rare tier up.

- **Defence and being outnumbered** (Character 0.26.0): the AI tells whether a turn is an attack or a defence. Defence checks are −1 per foe beyond your side (at most −4), and only one foe per member of your side attacks at a time. A critical defence leaves the foe open: your next attack on it is one grade easier.

- **Companions fight** (Relationships 0.5.0, Character 0.26.0): companions have **Toughness**, **Combat** (0 to 6) and **Armour**, guessed from their role and editable. Willing companions roll on each of your combat turns and can hurt their foe. Hurt companions heal one point a night; at their Toughness they are incapacitated, never killed. Summoned creatures fight as temporary companions and vanish when struck down or when the fight ends. See [Relationships](README.md#relationships).

- **Armour strength and one piece per zone** (Inventory 0.23.0, Character 0.27.0): armour now has a strength, how much one block stops: light 1, heavy 2, +1 masterwork, +1 magic (armour can be masterwork and magic too). Light armour still blocks once, heavy armour twice. Damage beyond the strength wounds. Only one armour piece can be worn per body zone. A critical failure now doubles the blow instead of ignoring the armour.

- **Heavy armour weighs you down** (Character 0.27.0): Athletics, Acrobatics and Stealth are −1 per two heavy pieces.

- **Weapons in hand, off hand and shields** (Inventory 0.23.0, Character 0.27.0, Encounter 0.20.0, Core 0.43.0): weapons have a grip (one-handed, two-handed, shield, parrying, ammunition), and shields are weapons now. **Wield** and **Sheathe** set what you hold; an action that uses a weapon draws it; a new chapter puts weapons away. A shield or parrying weapon gives +1 on Melee defence, a second weapon +1 on Melee attacks, +1 more each for masterwork and magic. A two-handed melee weapon deals +1 damage. Both hands full is −1 on Athletics, Acrobatics, Spellcasting and Summoning. New decisions: **Draw weapons?** when a hostile encounter begins with empty hands, and **Weapons** when the story drops or puts away what you hold. See [Combat](README.md#combat).

- **Big foes wound harder in the story** (Character 0.27.0): a wound written into the story during a tracked fight counts the striking foe's damage (2 for a big one), and armour stops what its strength allows.

- **Scene header** (Base 0.161.0, Encounter 0.21.0): every new chapter (Visit..., Explore, Camp Enter, dungeons, encounters from the map) starts with one line set by the game: `[ date | time | part of day | weather | place ]`. The AI gets it for the opening and has to show that light and weather. After every 4 hours of story time a new header follows the response. The **system prompt changed** (also in the alternate scenario) to say these lines are fact and never to be written by the AI: update it in existing stories (see [System prompt](README.md#system-prompt)). See [Stepping into the story](README.md#stepping-into-the-story).

- **Food and Drink refill your rations** (Inventory 0.25.0, Dungeons 0.19.0): two new item types, **Food** (bread, cheese, dried meat, fruit) and **Drink** (a filled waterskin, wine, ale), for everything you eat or drink that is not a potion or medicine. **Consumable** now means the rest that gets used up (non-healing potions, lamp oil, soap). The AI uses the new types for Fetch transaction, starting equipment and dungeon loot. The **Rations** sheet lists all your Food and all your Drink items in two lists, wherever they are kept, and **Refill** on a row uses up one of the item for one day of food or water, as long as the ration is below its limit. Items you already have keep their type; change them with Edit (Inventory Cheats). See [Inventory](README.md#inventory).

- **Mark items to sell** (Inventory 0.26.0): every item row has a sell mark, a lock (keep, the default) or a dollar sign (marked to sell); click it to switch. In a Fetch transaction the *Add a missed item* list then shows only the items marked to sell, and **Show all items** lists everything. See [Inventory](README.md#inventory).

### Changed

- **Slimmer item rows** (Inventory 0.26.0, Core 0.44.0): **Move**, **Edit** and **Repair** on inventory rows are icon buttons now (arrows, pencil, wrench), so a row with many actions fits better. A small legend above each list explains the icons it uses.

- **Fewer night-camp encounters** (Base 0.162.0): night no longer raises the danger of hours in camp (a journey's night camp, Camp Sleep or Wait, a night aboard). Travelling on at night still does. Before, an awake hour in the night camp was riskier than an hour on the road, so most encounters of a journey came at night.

- **No more Story time decision** (Base 0.161.0): after a response the AI is only asked how many minutes passed (and about sleep), no longer what time of day the story suggests. Its guesses from prose offered false jumps, for example 8 hours forward for a landslide scene in the morning that showed no time at all. The clock is the truth, and the scene header tells the story what it is. A Story time question still waiting from an older version does nothing when chosen.

### Fixed

- **Wrong item types from the AI** (Inventory 0.24.0, Dungeons 0.18.0): dungeon loot used an old type list without Light and Medical, so a looted lantern could never be a Light item and lit nothing. Now every AI request that makes items (Fetch transaction, starting equipment, loot) uses the same type list, with a short definition and examples for each type, and the use of an item decides its type, not its condition or wording: a worn aid kit is Medical, a cracked lantern is Light. Loot can now carry what a Medical item treats. Items you already have keep their type; fix them with Edit (Inventory Cheats).

- **A night broken by an encounter never counted as sleep** (Character 0.29.0): sleep only counts in stretches of 6 hours. An encounter in the night camp after 5 hours of sleep ended the stretch, and Continue journey slept the rest of the night as a new, short one, so neither counted: the time awake kept the whole day before (the Forage dialog warned of 18 hours awake) and Exhaustion could follow the next day. Now a waking of up to an hour doesn't end the stretch when you sleep on, so the sleep before and after adds up. The time you were awake in between still counts as awake.

- **Wounded by a blow that never landed** (Character 0.28.1): when a response ended with a foe's attack still on its way ("its claws slash toward your exposed right arm"), the suite already counted it as a hit and wounded you. Now only a blow the story says connects counts; an incoming attack is decided on your next turn.

- **Encounter scenes an hour early** (Encounter 0.21.0): an encounter on a journey, in camp or while foraging was introduced at the start of the hour it happened in, while the clock stopped at the end of that hour, so the story started up to an hour before the clock. The introduction now gives the clock's time.

Update Core, Base, Character, Inventory, Encounter, Relationships and Dungeons together, re-import the Lorebook, and update the system prompt in existing stories.

---

## EFD 0.2.0 — Dungeon Exploration Update (2026-12-11)

Dungeons become a place to explore turn by turn: foes wander and hunt you, you can sneak, run, camp and look around inside, and a cleared dungeon lets you walk straight out. Travelling stances, medical supplies and several clock and encounter fixes come along.

**Lorebook changed:** no.

| Script | Version |
| --- | --- |
| EFD-Core | 0.42.0 |
| EFD-Base | 0.160.0 |
| EFD-Theme | 0.32.0 |
| EFD-Map | 0.3.2 |
| EFD-Character | 0.25.0 |
| EFD-Inventory | 0.21.0 |
| EFD-Journal | 0.12.1 |
| EFD-Encounter | 0.18.0 |
| EFD-Encounter-Data | 0.8.0 |
| EFD-Relationships | 0.4.0 |
| EFD-Promotion | 0.1.0 |
| EFD-Dungeons | 0.15.0 |
| EFD-Dungeons-Data | 0.13.0 |
| EFD-Dungeons-Theme | 0.6.0 |

### New

- **Medical supplies for treatments** (Character 0.25.0, Inventory 0.21.0): the Inventory has a new item type, **Medical**. Each Medical item says what it **treats**: wounds, poison and/or sickness. The AI sets this for new items, and items you already have get it from their name. **Treat Wounds** and **Treat Poison** now need a fitting medical item that you carry. The button opens a list of your fitting supplies, you choose one and press **Treat**, and one of that item is used up. There is a new **Treat Sickness** for Sick, which works the same way. Update Character and Inventory together. See [Treating with medical supplies](README.md#treating-with-medical-supplies).

- **Travelling stances** (Base 0.155.0, Encounter 0.15.0): a **Stance** row on the map with **Avoid notice**, **Normal** and **At the double**, for map moves only (not Fast Travel). Avoid notice takes × 1.2 the time and rolls Stealth: a success halves the encounter chance on the move. At the double rolls Athletics: a success takes × 0.8 the time, and the encounter chance rises by 75 % either way. A check counts until the next camp or the end of the travel. Encounter introductions and the Current Scene line say how you travelled. New Encounter settings **Avoid notice** (50 %) and **At the double** (175 %). See [Travelling stances](README.md#travelling-stances).

- **Stealth, running and moving foes in dungeons** (Dungeons 0.12.0, Dungeons-Data 0.13.0, Base 0.157.0, Character 0.24.0, Encounter 0.17.0): the Local Map now runs in turns. Foes you can see wander around their spot. Every foe notices you within its **control radius** (5 walking steps), then hunts you one tile a turn until it reaches you and the encounter starts. You shake it off by getting far enough away, by sneaking, or by beating it. Hidden ambushers wait and strike from the next tile. New **Stealth** and **Run** checkboxes roll hidden checks against Routine; you see only a **?**. Stealth is compared with each foe's Physical challenge. Run moves two tiles a turn, and failures are loud. Forcing a door or chest is loud too, instead of pulling a random foe straight into an encounter. Encounter introductions say when a foe hunted you down and whether you were sneaking or running. New Dungeons settings **Control radius** and **Wander chance**. The dungeon roster now carries each encounter's Physical, Magical and Social grades. Update Dungeons, Dungeons-Data, Base, Character and Encounter together. See [Turns, stealth and running](README.md#turns-stealth-and-running).

- **Camping in dungeons** (Base 0.159.0, Dungeons 0.14.0, Encounter 0.18.0): the Local Map has a **Camp** row with **Enter**, **Wait** and **Sleep**, like the world map. Only the dungeon's own foes can find your camp, never the region's encounters: a foe still roaming the current level (not the boss, not hidden ambushers, none behind a closed door), more likely when it is close. A cleared level is safe. The encounter introduction says whether you were asleep, on watch or awake. New Dungeons setting **Camp encounter chance** (10 % per hour). Not while an encounter waits or a foe hunts you. Update Base, Dungeons and Encounter together. See [Camping in a dungeon](README.md#camping-in-a-dungeon).

- **Leave a cleared dungeon from anywhere** (Dungeons 0.14.0, Base 0.159.0): once the boss is beaten, **Leave** replaces **Flee** everywhere in the place. You walk back out along the shortest way (its steps pass on the clock), and unlike Flee the place keeps your map and beaten foes. No more backtracking through every level. See [Dungeons](README.md#dungeons).

- **Teleport by click** (Base 0.160.0, Dungeons 0.15.0): with Base **Cheats** on, clicking a tile outside your move options asks **Teleport to: X,Y** (**Teleport** / **Cancel**). Works on the world map (any walkable tile) and on the Local Map in dungeons (any floor tile you have seen, not onto a foe or an armed trap). No time passes and no encounter is rolled; in a dungeon, foes stay put and hunters lose you. Not while an encounter waits in a dungeon or an interrupted journey or passage waits for Continue. Update Base and Dungeons together. See [Cheats](README.md#cheats).

- **Explore inside dungeons** (Base 0.158.0, Dungeons 0.13.0): an **Explore** button on the Local Map opens a new chapter in the story at your spot inside the dungeon. It describes the place, the light and only what you can see from there, with distances. Open the map again to walk on. See [Dungeons](README.md#dungeons).

### Fixed

- **Postponed Story time question threw the clock back** (Base 0.158.2): a Story time question you postponed kept the gap from the turn that asked it. Choosing **Sync** later, after more story turns had moved the clock, shifted the clock by that old gap. The clock could end up hours behind the story, and the next turn's time estimate then went wrong (for example, a 4-minute scene at night was counted as a jump to the next morning). Now Sync and Keep change nothing once the clock has moved since the question, and a later turn whose time fits the clock removes the old question. The time question also tells the AI not to add time just to bring the clock in line with the story.

- **Clock stood still inside dungeons** (Base 0.158.1, Dungeons 0.13.1): the time spent walking a Local Map only reached the clock when you left, so the clock didn't move while you were inside, and an **Explore** scene got the time you entered. Now every full minute inside passes on the clock right away. Leaving adds only the rest. See [Dungeons](README.md#dungeons).

- **Companions in story-time encounters** (Base 0.155.1, Encounter 0.15.1): an encounter during story time now tells the AI which companions are with you, as map encounters already did. Every encounter introduction now says that without companions you have none and that the AI must not invent any. See [Encounters](README.md#encounters).

- **Encounter resolved question missing after a map encounter** (Encounter 0.15.2): an encounter that stopped a long journey early counted as already over, because its age was measured from the planned end of the whole journey. It now counts from the hour it happened, so the end question is asked and the **Encounter resolved** decision opens when the story ends it.

- **Moves open while a journey waits** (Base 0.155.2): when an encounter interrupted a map journey past half the way, all four moves stayed open next to **Continue journey**, and moving on silently dropped the rest of the way. Now no move is possible until you press **Continue journey**, as with an interrupted Fast Travel passage. Before half the way, only the tile you were travelling to can be chosen, as before. Camp, Forage and Explore stay available. See [Encounters](README.md#encounters).

- **Missing `***` before an encounter** (Core 0.42.0, Base 0.156.0, Encounter 0.16.0): an encounter after foraging, camping, a journey or a Fast Travel passage could start without the chapter separator, because the AI was still writing its introduction and the separator couldn't be written in time. EFD-Core now writes every chapter separator, together with the paragraphs that open the chapter, and never twice in a row. Update Core, Base and Encounter together. See [Stepping into the story](README.md#stepping-into-the-story).

---

## EFD 0.1.0 (2026-12-11)

The first versioned public beta. Everything below is new in this sense; later versions list only what changed.

**Lorebook changed:** first release.

| Script | Version |
| --- | --- |
| EFD-Core | 0.41.2 |
| EFD-Base | 0.154.0 |
| EFD-Theme | 0.32.0 |
| EFD-Map | 0.3.2 |
| EFD-Character | 0.23.0 |
| EFD-Inventory | 0.20.2 |
| EFD-Journal | 0.12.1 |
| EFD-Encounter | 0.14.2 |
| EFD-Encounter-Data | 0.8.0 |
| EFD-Relationships | 0.4.0 |
| EFD-Promotion | 0.1.0 |
| EFD-Dungeons | 0.11.4 |
| EFD-Dungeons-Data | 0.12.0 |
| EFD-Dungeons-Theme | 0.6.0 |

### What is in it

- **Map of Iskara**: tile travel with real travel time, day and night, seasons and weather on the map, camping, waiting and sleeping with night watches, foraging, Visit..., Explore and Enter, Fast Travel by caravan, river boat and ship, and a **Travel Speed** setting (fast halves the time of map moves and Fast Travel trips).
- **Narrative hand-off**: map actions open a new chapter in the story; story time, sleep and weather follow the story after every response. Your input counts as intent, only the response as fact. A **Story time** decision offers to sync the clock when the story clearly suggests another time of day.
- **EFD sidebar**: Tile Info and Skills in NovelAI's right sidebar (**…** tab), replacing the old pop-out windows.
- **Decisions**: questions that can wait (Encounter resolved, Meals, Story time) open in a small window and can be postponed to a **Decisions** button.
- **Character**: generation with 26 races, attributes and 25 skills, Text Adventure skill checks with difficulty from creature and encounter sheets, combat stakes and initiative, skill advancement through use (practice marks), status effects (Thirsty, Hungry, Wounded, Exhausted, Sick, Poisoned, Well Rested, Incapacitated), **Assess Healing**, import/export.
- **Skill check safeguard**: a turn submitted with a skill selected but without a Do or Say action is stopped, and a window asks for an action that uses the skill (or lets you deselect it).
- **Inventory**: worn layers, containers, coin purse and rations, Move/Drop/Repair, **Fetch transaction** for buying, selling and giving away, **Fetch mending offer**; hand edits need Inventory Cheats.
- **Journal**: tasks and quests, news, known locations; your own arcs, events and quests from the templates (no premade ones in the beta).
- **Relationships**: bonds, companions (with the place where they wait), faction standing, AI-flagged changes to review.
- **Encounters**: on the map and in the story, fitting place, time, season and weather; the AI notices when an encounter is over.
- **Dungeons**: caves, crypts, ruins, vaults and more on a local map, with foes, a boss, loot, doors, keys and traps.
- **Promotion**: turn people and places from the story into Lorebook sheets.

### Known limits

- The **Story time check** threshold is fixed at one hour for now; the setting for it does not show in Settings > Base yet.
