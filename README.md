![Echoes of the First Dawn](images/EFD.png)

# Echoes of the First Dawn (public beta)

**EFD 0.7.0 — Tools and Trade Update** (2026-12-19). What changed between versions is in the [changelog](CHANGELOG.md).

Echoes of the First Dawn (EFD) is a narrative RPG suite for NovelAI, set on Iskara, the grimdark continent of *The Black Inheritance*. You travel Iskara on a tile map, with a real clock, day and night, seasons and weather. When you camp, explore, visit a place, enter a dungeon or meet someone on the road, the suite hands the scene to the NovelAI story with everything the AI needs to know: where you are, what time it is, what the weather does and what just happened.

The suite adds mechanics only where the AI tends to fail: travel time, weather, rations, wounds, belongings, relationships, skill checks. Everything else (trade, conversation, consequences) stays in the story, and combat gets only light bookkeeping (damage, armour, foes' toughness). There are no hit points; the **Wounded** status stands in for health.

This is a **beta**. Expect rough edges, and keep backups of stories you care about.

> **What the beta leaves out:** the premade story arcs, events and quests are not included. The Journal works fully, and its Arcs, Events and Quests categories and templates are in the Lorebook, so you can write your own (see [Writing your own arcs, events and quests](#writing-your-own-arcs-events-and-quests)).

---

## Contents

- [Files](#files)
- [Installation](#installation)
- [Updating an existing story](#updating-an-existing-story)
- [Getting started](#getting-started)
- [Choosing where to start](#choosing-where-to-start): an introduction to each nation
- [The toolbar](#the-toolbar)
- [The EFD sidebar](#the-efd-sidebar)
- [Decisions](#decisions)
- [Settings (Core)](#settings-core)
- [Map (Base)](#map-base)
  - [Travelling stances](#travelling-stances)
- [Character](#character)
  - [Skill checks](#skill-checks) and [Combat](#combat)
- [Inventory](#inventory)
- [Journal](#journal)
- [Relationships](#relationships)
- [Encounters](#encounters)
- [Dungeons](#dungeons)
  - [Turns, stealth and running](#turns-stealth-and-running)
  - [Camping in a dungeon](#camping-in-a-dungeon)
- [Promotion](#promotion)
- [Right-click menu](#right-click-menu)
- [What the AI reads](#what-the-ai-reads)
- [Undo, retry and saving](#undo-retry-and-saving)
- [Cheats](#cheats)
- [Known limits](#known-limits)

---

## Files

```
EFD.scenario          everything in one file: story setup, Lorebook and all scripts (start here)
EFD-ALT.zip           alternate scenario, password required
Iskara-Map.html       a map of Iskara to look at outside NovelAI (not needed to play)
Iskara.png            the same map as a picture
README.md             this guide
CHANGELOG.md          what changed in each EFD version
images/               the pictures in this guide
lorebook/EFD.lorebook the Iskara Lorebook on its own
scripts/              every script on its own (*.naiscript)
```

| Script (`scripts/`) | What it is |
| --- | --- |
| `EFD-Core` | Required. Shared toolbar, Settings, AI requests and safe writes to the Author's Note, Lorebook and story. |
| `EFD-Base` | The map: travel, clock, day and night, weather, camping, foraging, scene hand-off to the story. |
| `EFD-Theme` | Map graphics for Base. |
| `EFD-Map` | Map data for Base: the tiles of Iskara, climate zones, travel and weather rules. |
| `EFD-Character` | Your protagonist: sheet, attributes, skills, status effects, skill checks. |
| `EFD-Inventory` | Coins, rations, clothing, containers and belongings. |
| `EFD-Journal` | Tasks and quests, news, known locations. |
| `EFD-Encounter` + `EFD-Encounter-Data` | Random encounters while you travel, camp or play in the story. |
| `EFD-Relationships` | Bonds with people, standing with factions, companions. |
| `EFD-Promotion` | Turns people and places from the story into Lorebook sheets. |
| `EFD-Dungeons` + `EFD-Dungeons-Data` + `EFD-Dungeons-Theme` | Explorable caves, crypts, ruins, vaults and more, walked cell by cell. |

The Lorebook holds nations, regions, cities, locations, characters, factions, faiths, races, creatures, encounters, lore and the EFD Suite templates.

## Installation

**Recommended: the scenario.** In NovelAI, import `EFD.scenario` and start a new story from it. It brings the Lorebook, the story settings and every script, in the right order. Nothing else is needed, but two things matter:

- **Enable all scripts when you load the scenario.** NovelAI shows the scenario's scripts when you import it; keep every one of them switched on. The suite only works with all of them running.
- **Grant every permission the scripts ask for.** The first time a script needs something (for example to make AI requests or to edit the story), NovelAI asks you to allow it. Allow all of them, or parts of the suite stay silent. When a story loads, EFD-Core asks once for all the edit permissions it is still missing (to edit the story, the document and the lorebook), so the request appears before you open the character sheet or the map and not hidden behind a dialog later.

**By hand** (for an existing story): import `lorebook/EFD.lorebook` into the story's Lorebook, then add the files in `scripts/` as story scripts. Core, Base, Theme and Map are the foundation; the others are modules you can leave out, although they work best together. A good order is: Core, Base, Theme, Map, Character, Inventory, Encounter, Encounter-Data, Journal, Promotion, Relationships, Dungeons, Dungeons-Data, Dungeons-Theme. Enable the scripts you add, and grant their permissions when asked, as above.

Everything the suite keeps is saved **per story**. Two stories never share a character, an inventory or a position on the map.

The suite's AI requests use the model chosen in Core settings (GLM-4.6 by default). NovelAI gives each script a limited AI allowance that refills over a few minutes; if you click many AI actions quickly, a toast may ask you to wait.

## Updating an existing story

`EFD.scenario` always starts a **new** story. To bring a story you are already playing up to a new release without losing your progress, update its scripts (and, if the release changed it, its Lorebook) by hand.

**What is safe where.** Everything the suite keeps about your game (character, inventory, journal, relationships, position, clock, weather, dungeons, settings) is saved in the story's own script storage, not in the scripts and not in the world sheets of the Lorebook. The always-on entries in **EFD Suite (do not edit)** (Protagonist, Inventory, Tasks, News, Relationships, Bond: ...) are written by the scripts from that storage. What you could lose are only edits you made to the world sheets yourself, and sheets you wrote yourself in the shipped categories.

**Before you start**, export the story from NovelAI (story options, *Export*, as a `.story` file) so you have a backup.

### Scripts

1. Open the story and its script settings, where the EFD scripts are listed.
2. Import each new `.naiscript` from `scripts/` **over** the old one. Every EFD script keeps the same script ID from release to release, so NovelAI treats the new file as a new version of the script that is already there. Import **Core first**, then the others in the order from [Installation](#installation).
3. **Don't delete the old scripts first.** Script storage belongs to the story, but removing a story script and adding it again is not the same as updating it, and we have not confirmed that NovelAI keeps a removed script's data.
4. Add any script that is new in this release, enable every script, and grant any new permission it asks for.
5. Reload the story (open another story and come back) so that all scripts start fresh together.
6. If `EFD-Map` changed, open **Settings > Base** and press **Sync Map**.

### Lorebook

Only re-import the Lorebook when the release changed it (new or corrected world sheets, new templates). Importing `EFD.lorebook` into a story that already has it **adds** its categories again instead of replacing them, so remove the old copies first:

1. In the story's Lorebook, delete the shipped world categories together with their entries: **Lore**, **Races**, **Nations**, **Regions**, **Cities**, **Faiths**, **Factions**, **Locations**, **Creatures**, **Encounters** and **Characters**. Delete **Arcs**, **Events** and **Quests** only if you wrote nothing there yourself.
2. **Keep** these: **EFD Suite (do not edit)**, **Promoted Characters**, **Promoted Locations** and any category of your own. In EFD Suite, delete only the entries whose names end in **Template** (Race Template, Nation Template and so on); keep Protagonist, Inventory, Tasks, News, Relationships and every Bond: entry.
3. Import `lorebook/EFD.lorebook`.
4. The import brings a second **EFD Suite** category with the new templates. Core folds it into your existing one the next time it touches the Lorebook (it says so in the script log), so you end up with one EFD Suite again. If you still see two after a reload, move the templates over by hand and delete the empty one.

If you edited world sheets yourself, copy those edits out before step 1 and put them back afterwards.

Your known locations, news, tasks and standing do not live in the Lorebook, so re-importing it never resets them.

### System prompt

When the CHANGELOG says the system prompt changed, copy it into the story's settings by hand (the scenario only sets it for new stories): open `EFD.scenario` in a new story, copy its system prompt, and paste it into your story. Since EFD 0.3.0 it tells the AI that the bracketed scene header lines are set by the game.

## Getting started

1. **Create your character.** A new story opens a *Character Generation* dialog. Press **Character Generator**, choose a race (it sets your starting attributes and skills), fill in your name, sex, age and the rest, and spend your free points: 5 attribute points and 12 skill points.
2. **Choose a starting region** on the **Confirm Character** page (see [Choosing where to start](#choosing-where-to-start) for an introduction to each nation), and press **Generate Starting Equipment** if you want the AI to dress and equip you (clothing, a bag with belongings, a weapon, 10 silver, 10 copper and two days of food and water; coins and rations stop at your purse and ration limits).
3. **Confirm Character.** You are placed next to a random settlement of your starting region, the character sheet closes and the map opens.
4. On the map, travel, or press **Visit...** or **Explore** to step into the story. From there you play in the story as usual, and the suite keeps the clock, weather and your situation up to date in the Author's Note.

For skill checks, play in **Text Adventure** mode (see [Skill checks](#skill-checks)).

## Choosing where to start

Iskara has twelve nations, and where you start sets the tone of your first chapters: the landscape and weather you travel through, the people you meet, the laws that can catch you and the troubles that come looking for you. On the **Confirm Character** page, **Select Region** lists every region as *Nation, Region*. You start next to a random settlement of the region you pick.

Every nation is grim in its own way. If you are unsure, the Weirlands, Old Veyrmark and the Lantern League make the gentlest start: temperate country, mostly Human towns and dangers that are easy to read. The full sheets are in the Lorebook under **Nations**, with more on each region under **Regions**.

| Nation | Where | Climate | Feels like |
| --- | --- | --- | --- |
| [Old Veyrmark](#old-veyrmark) | inland west | four seasons, snowy winters | a decaying kingdom where everything is for sale |
| [Weirlands](#weirlands) | central | warm summers, cold winters, spring floods | a river commonwealth living by its levees |
| [Lantern League](#lantern-league) | western coast and isles | cool, rainy, windy | trading ports, pirates and slave markets |
| [Iron Dominion](#iron-dominion) | southwest | warm, dry winters, stormy summers | a theocracy of inquisitors and templars |
| [Havenreach](#havenreach) | southwest | hot, wet and dry seasons | a lawless refuge for fugitives |
| [Court of the Unburied](#court-of-the-unburied) | south-central | hot and humid | a rainforest realm ruled by the lucid dead |
| [Wellmark Compact](#wellmark-compact) | southern desert | scorching days, cold nights | guild oases and caravan roads |
| [Swordmark](#swordmark) | east-central uplands | hot summers, cold winters | a frontier of forts and garrisons |
| [Longroad Confederacy](#longroad-confederacy) | eastern steppe | hot, dry summers, cold winters | horse clans, raiders and toll fords |
| [Serathine Empire](#serathine-empire) | east | hot, humid summers, mild winters | an old, decadent empire of tribute and intrigue |
| [Elder Holds](#elder-holds) | far north | long, severe winters | Dwarf holds, pine forests and tundra |
| [Deep Accord](#deep-accord) | underground | set by depth and hot springs | caverns of Deep Dwarfs, Drow and Night Goblins |

### Old Veyrmark

*A crown for sale.* An elective monarchy in the forested basin of the River Veyr, with heath moors and peat bogs to the north and dry quarry hills to the south. Once the great Human realm of the west, it has lost a third of its land to the Weirlands and its south to the Iron Dominion, and its queen now borrows to pay her garrisons. Lords pocket the watch pay, so villages hang the names of the missing on shrine doors, and gatekeepers charge strangers an unofficial toll.

- **Capital:** Dunmere. **Regions:** Crown Basin, Sallow Moors, Ashbarrow Hills.
- **People:** Temperate Humans, Stout Halflings and Bugbears; Hill Dwarfs and Lightfoot Halflings in the south.
- **Good for:** a classic low-fantasy start with four seasons, corrupt nobles, bought pardons and monsters where the watch should be.

### Weirlands

*Ruled by the flood.* A river commonwealth of town assemblies on the Venn and its tributaries, across the floodplains, prairie and mixed forest of central Iskara. Every spring the snowmelt tests the levees, and the towns that keep the largest levees can flood the poorer Reedwash to save their fields. Monsters shelter in drowned ruins and come out as the water falls. Royalists want reunion with Old Veyrmark, and Longroad riders raid the eastern frontier.

- **Capital:** Sluicehall. **Regions:** Venn Basin, Reedwash, Eastreach Prairie, Alderbelt.
- **People:** Temperate Humans in the river towns, Centaurs on the prairie, Bugbears in the forests, Lightfoot Halflings in the Reedwash.
- **Good for:** an easy first story: farmland, ferries, village politics and fair grain measures, with trouble on the rivers and the prairie edge.

### Lantern League

*Lanterns in every window.* A loose league of chartered port cities on the western coast and the Breakwater Isles, with rocky headlands, windswept heath and bog roads inland. Families light lanterns for overdue crews; storms close the harbours, sea monsters follow the fishing fleets and pirates raid the coast. The League's contracts are trusted abroad, but its docks run on enslaved labour, and a captive condemned in one port may be sold in the next.

- **Capital:** Wickhaven. **Regions:** Lantern Coast, Breakwater Isles, Blackreed Heath.
- **People:** Temperate Humans in the ports; Stout Halflings, Bugbears and Goblins inland.
- **Good for:** sailors, merchants, smugglers and pirate hunters, in a damp, stormy land.

### Iron Dominion

*Faith with an iron hand.* A clerical theocracy in the Redwater and Venn valleys of the southwest, with dry uplands and wooded foothills. It broke from Old Veyrmark in a bloody revolt two centuries ago and banned magic. Inquisitors hunt heresy and forbidden magic, templars with warrants can enter any home, and temple courts flog, hang or burn. **Only Humans may settle here;** other visitors need permits, and Tieflings are often denied even that. Drought drives monsters to the wells, and summer storms flood the villages.

- **Capital:** Caldris. **Regions:** Redwater Vale, Cinder Hills, Crownward March, Lower Redwater.
- **People:** Temperate Humans.
- **Good for:** Human characters who want a tense, paranoid start: hiding magic, a secret faith, or serving the Sanctuary. Non-Humans and spellcasters start in real danger.

### Havenreach

*Open gates, no protection.* A loose republic of river settlements in the hot southwest, where seasonal forests and savanna surround the lower Venn and the river meets the sea in the Drowned Verge. Refugees founded it, and its gates still open to fugitives. Guests are safe while their hosts can defend them, but the law reaches little further than Farbank's river gates: strongmen seize boats and stores, stolen goods are sold openly, cults recruit in lonely camps, and feral dead come over the eastern border.

- **Capital:** Farbank. **Regions:** Confluence Reach, Drowned Verge, Embergrass.
- **People:** Tropical Humans and Goblins in the river towns; Light Centaurs and Steppe Orcs on the savanna.
- **Good for:** outlaws, refugees and anyone running from their past; a hard, lawless start where your sword is your only right.

### Court of the Unburied

*The dead still hold office.* An ancestral oligarchy in the flooded rainforests of south-central Iskara, where braided rivers run through swamps to the southern coast. Lucid dead ancestors testify, own estates and sit in court, and the living recount the news to them at meals. Floods spoil stores and drown roads, and feral undead fill abandoned villages. Its neighbours fear it and keep a cold war on both borders.

- **Capital:** Veyrun. **Regions:** Blackwater Basin, Mossvault, Siltmouth.
- **People:** Wood Elves, Goblins and Water Lizardfolk, living and lucid undead alike.
- **Good for:** an eerie, unusual start among ancient ruins, inheritance feuds and ghosts with long memories.

### Wellmark Compact

*Water is wealth.* A guild commonwealth of walled oases on the caravan roads of the southern desert, fed by buried channels from the foothills. Guild seals grant votes, water and work, and water skips the plots of those in debt. Caravanserais greet travellers with water and honest scales, but debts follow you from well to well. Off the guarded roads, bandits and monsters wait, and the Scar Rim holds the ruins of an ancient city around the site of a failed ritual.

- **Capital:** Brasswell. **Regions:** Chain of Wells, Thorn Barrens, Scar Rim.
- **People:** Desert Humans in the oasis towns, Land Lizardfolk in the barrens.
- **Good for:** caravan guards, traders and ruin explorers; a survival start where water and rations matter.

### Swordmark

*Held by the sword.* A military protectorate in the rocky uplands of east-central Iskara, between the northern steppe and the southern desert, with irrigated valleys of palm groves. Serathine crusaders took these lands from the Orcs eight centuries ago, and their garrisons still hold them. Military service earns farmland, deserters are staked, and villages struck from the defence rolls lose their escorts. Drought drains the wells, and Longroad clans still claim the land.

- **Capital:** Cairnwatch. **Regions:** Redstone Pass, Serewater Vale, Flint Heights, Dryward.
- **People:** Desert Humans in valleys and well towns; Mountain Orcs and Stone Giantkin in the uplands.
- **Good for:** soldiers, mercenaries and caravan escorts; a frontier start full of raids, bandits and divided loyalties.

### Longroad Confederacy

*The routes are older than writing.* A confederacy of clans on the dry steppe and river fords of eastern Iskara, held together by passage oaths and a seasonal council. Herds crowd around guarded wells in drought, and monsters follow the migrations. Some Orc chiefs collect tribute from Goblin ferry towns through Hobgoblin captains, and some shelter slave hunters. Caravaners pay the riders to cross the same country safely that border farmers say they raid.

- **Capital:** Khar Ford (the council's seasonal seat). **Regions:** Redgrass Steppe, Reedbank Reach, Westgrass.
- **People:** Steppe Orcs, Light and Heavy Centaurs, Goblins and Hobgoblins.
- **Good for:** Orc, Centaur and Goblin characters, riders and nomads; a wide, open start with raids and clan politics.

### Serathine Empire

*Gold leaf and kneeling survivors.* One of Iskara's oldest Human realms, in the east: broad rivers, wooded hills, coastal marshes and a rainforest frontier, with snow on the high Lacquer Hills. A hereditary empress rules through provincial elites, holds their heirs as wards and sells pardons. Its roads are well guarded, but tribute is owed even after a failed harvest, and debtors can be enslaved. Storm surges flood the coast each late summer.

- **Capital:** Selukar. **Regions:** Pearl Delta, Lacquer Hills, Reed Coast, Rainward March.
- **People:** Subtropical Humans, Stout Halflings, High Elves, Goblins and Water Lizardfolk.
- **Good for:** courtly intrigue, merchants and High Elf characters; a rich, many-peopled start with cruel politics.

### Elder Holds

*The gates close with the first snow.* A federation of mountain holds in the far north, from glacial valleys and high ridges down to boreal forest, peat and coastal tundra. Winters are long and severe, avalanches bury the supply roads, and monster tribes occupy fallen holds. The holds swore an oath to shelter refugees, but only up to their quotas. Its runework and steel tools are prized across Iskara.

- **Capital:** Highgate. **Regions:** Hearthrange, Splitpine Valleys, Blackfir Basin, Rime Verge.
- **People:** Mountain Dwarfs, Mountain Orcs, Cold-Region Humans and Frost Giantkin.
- **Good for:** Dwarf, Orc and Giantkin characters and anyone who wants a harsh winter survival start.

### Deep Accord

*A world without sky.* A confederacy of cavern settlements entirely underground, linked by dry galleries, hot springs, fungus beds and underground rivers. You start on the **underground map**. Deep Dwarfs control the air shafts and cut off clans who do not pay their air debts; Drow nobles hold cruel feasts and stage betrayals for sport; Night Goblin guides post false refuge signs. Collapses choke the shafts, and sealing a monster breach can strand a whole settlement.

- **Capital:** Three Locks. **Regions:** Ventward, Gloamvault, Spore Warrens, Drowned Ways.
- **People:** Deep Dwarfs, Drow, Night Goblins and Water Lizardfolk; a few Tieflings in Vesperhold.
- **Good for:** Drow, Deep Dwarf and Night Goblin characters and experienced players who want the strangest, most dangerous start.

## The toolbar

EFD adds one row of buttons to the NovelAI script panel:

| Button | Opens |
| --- | --- |
| Settings (gear icon) | Settings for every EFD script. |
| **Map** | The map of Iskara (or the dungeon you are in). |
| **Character** | Your character sheet. |
| **Inventory** | Your belongings. |
| **Journal** | Tasks, quests, news and known locations. |
| **Relationships** | Bonds, factions and companions. |

The **Button Style** setting in Core switches these between full buttons and icons only. When a question is waiting for you, a **Decisions** button with an alert icon joins the row (see [Decisions](#decisions)).

Most EFD dialogs share one layout: a row of sheet buttons at the top, and the selected sheet below it. The sheet buttons stay in place; a long sheet scrolls on its own underneath them. Changes save as you make them; there is no Save or Apply button unless a form says so.

## The EFD sidebar

EFD also puts an **EFD** panel into NovelAI's right sidebar. Open the sidebar and choose the **…** tab: the panel sits there, as the scripts cannot open the sidebar for you. It stays visible while you write, and every section can be folded away.

<img src="images/sidebar.png" alt="The EFD panel in NovelAI's right sidebar, with the Tile Info, Skills and Status sections (Initiative appears between Tile Info and Skills during a fight)" width="320">

- **Tile Info**: the date and time, your tile (terrain, ground, vegetation, coordinates), nation and region, places on the tile, rivers, and the weather. It updates with every move and as story time passes. With Base Cheats on, it also shows the Current Scene line of the Author's Note.
- **Initiative** (only during a fight, between Tile Info and Skills): who holds the initiative (**Initiative: Protagonist** or **Initiative: Opposition**), what to write next (an action when it is yours, a reaction when it is theirs, each with a selected skill), and everyone in the fight, your side and the opposition, with a state word: Unhurt, Wounded, Badly wounded, Mortally wounded, then Incapacitated for your side and Defeated for foes. It shows no numbers. Foes keep their labels (A, B, C), a foe left off balance by your defence says so, and companions who hold back say so too. The section appears when a hostile encounter begins or your first combat check is made, and goes away when the fight or the encounter ends (see [Combat](#combat)).
- **Skills**: the skill selected for your next skill check, **Select** to choose another, and your five most recently used skills with their rank. The play button in front of a skill arms it for the next check (see [Skill checks](#skill-checks)).
- **Status**: your current status effects with their level and modifier, and the total modifier on skill checks. Click a name for what causes and removes it. Wounded, Poisoned and Sick have a Treat button with a cross icon: it opens the same list of medical supplies as on the Status page (see [Treating with medical supplies](#treating-with-medical-supplies)). When the button is greyed out, the effect's description says why.

## Decisions

Some questions come up while you play in the story and can wait: whether an encounter is over, whether you had meals tonight, whether the clock should follow the story. They open in a small window that you can move aside.

- Press one of its buttons to decide.
- **Postpone Decision** (or **Not over yet**), or closing the window with its X, keeps the question for later. A **Decisions** button with an alert icon appears in the EFD toolbar row and flashes briefly. Click it to bring the question back; with several waiting, it lists them.
- Waiting questions are kept with the story, also after a reload.
- Map actions (moving, camping, foraging, Explore, Visit..., Enter) and a new encounter clear every waiting question, each in its sensible way: an encounter question ends the encounter, a meals question deducts rations, an armour question keeps the wound, a draw or weapons question changes nothing.

The questions are **Encounter resolved** (see [Encounters](#encounters)), **Meals** (see [Status effects](#status-effects)), **Block damage with armour?**, **Draw weapons?** and **Weapons** (see [Combat](#combat)).

## Settings (Core)

The Settings dialog lists every installed EFD script in the row at the top. Each module's own settings are described in its section below. Core's own pages:

![The Settings dialog on the Core page](images/settings-core.png)

**Core**
- **Button Style**: full toolbar buttons or icons only.
- **Display Style**: Desktop (default) or Mobile. Mobile is meant for phones: the row of sheet buttons at the top of each dialog gets the same compact look as the buttons on the sheets (like **Maximize**), at least two of them fit side by side (a long name ends in "…"), a setting's controls sit on their own line under its name and use the whole width, and in lists (attributes, skills, items, status effects, bonds and so on, also the Skills section of the sidebar) the value, counters and row buttons move to a second line under the name.
- **Date Format**, **Time Format** and **Temperature Unit** (°C or °F): how dates, times and temperatures are shown, and how the AI is told to write them.
- **Difficulty**: Forgiving, Balanced (default) or Unforgiving. Every skill check is one grade easier (Forgiving) or harder (Unforgiving). Encounters lean more helpful or more hostile to match. The dice are never changed.
- **AI model for Requests**: GLM-4.6 (default) or Xialong. **Run Check** tests whether Xialong is available to you.

**Ban**
- **Banned Strings**: one word or phrase per line. Before every story generation the AI is told never to write them. Use it for words you are tired of seeing.

## Map (Base)

The **Map** button opens the map dialog: an 11 × 11 tile view of Iskara in the middle, with information and actions in the columns beside it.

![The map dialog: the tile view, the current location and the Camp, Forage and Tile actions](images/map.png)

### The map

- Your tile has a yellow border and an **@**. Tiles you can move to have a **green border**. Click one to travel there.
- Hover a tile to see what it is: terrain, ground, vegetation, crops, roads, rivers, settlements and places.
- The map shows the season (snow, autumn colours, dry season), the light of the time of day, and the weather when **Weather effects** is on.
- A move closes the story's current chapter: if the story doesn't already end with `***`, one is written.
- Each move takes real travel time, based on terrain, elevation, vegetation and roads (roads are faster). The clock, weather and daylight follow every move.
- **At night you cannot travel** on the surface. The map says "It is too dark to travel, you need to camp." A journey started by day that runs into the night camps on its own and goes on at sunrise.
- Weather, deep water and some rivers can block a step. Bridges, fords and ferries are crossed by walking.
- Under the map, **Current location** describes your tile: nation, region, terrain, settlement, nearby places, weather. The same information, with date and time, is always in the **Tile Info** section of the **EFD** panel, found in NovelAI's right sidebar under the **…** tab, also while the map is closed.

### The side columns

- **Date and time**, sunrise, sunset and daylight.
- **Water** and **Food**: how many days of rations you carry (from Inventory).
- **Journey**: **Continue journey** appears when an encounter interrupted a journey. Until you press it, you cannot move on (only toward the tile you were travelling to, if you had not reached it yet).
- **Stance**: how you travel on the map. See [Travelling stances](#travelling-stances).
- **Camp**: **Enter**, **Wait** and **Sleep** (not inside settlements).
  - **Enter** steps into the story at a campsite on your tile.
  - **Wait** and **Sleep** pass time. Type minutes or a target time, or use the presets (next sunrise, noon, sunset, midnight). Sleep is what cures Exhaustion; 6 hours in one stretch are needed. With companions, the night is split into watches.
- **Forage**: **Forage Water** and **Forage Food** spend 30 to 120 minutes and roll a Survival check. The dialog shows how hard it is here and why (terrain, season, weather, night). A success adds days of rations.
- **Tile**: actions for your tile.
  - **Explore** steps into the story on your tile, looking around. On a named place (a cave, a ruin, a landmark) the AI knows its name and outside, but nothing hidden. Clicking your own tile does the same.
  - **Visit...** (in settlements) lists the gates and every place in the settlement. Choose one and press **Go** to walk up to it in the story.
  - **Enter** (on an explorable place) starts a dungeon visit. See [Dungeons](#dungeons).
  - **Travel to...** (at surface and underground gates) changes between the surface and the Deep Accord tunnels.
- **Fast Travel** (at caravanserais, trade posts, river landings and harbors): **Caravan**, **River boat** and **Ship**. Each lists the next stops with region, travel time, direction and fare. **Travel** pays the fare from your purse and takes you there; time passes, weather rolls, and only hostile encounters can stop the trip. An interrupted passage can be continued for free.
- **Cheat**: only with Cheats on (see [Cheats](#cheats)).

### Travelling stances

Choose a stance in the **Stance** row of the map. It stays until you change it and applies to moves on the map only, never to Fast Travel.

| Stance | Travel time | Check | Encounters on the move |
| --- | --- | --- | --- |
| **Avoid notice** | × 1.2 | **Stealth** | Success: half as likely. Failure: as usual, but still slower. |
| **Normal** | as usual | none | as usual |
| **At the double** | Success: × 0.8. Failure: as usual. | **Athletics** | 75 % more likely either way. |

- The check is rolled on the first move in the stance (a Routine check, one grade easier or harder with the Difficulty setting) and counts **until the next camp or the end of the travel**: the night camp of a journey, camping, foraging, Explore and the other tile actions, stepping into the story, an encounter, or changing the stance. The next move after that rolls again. The line next to the buttons shows the last result.
- Night camp hours keep their usual encounter chance; only the hours on the move change.
- The tile tooltip shows the travel time with the stance: *At the double* shows the faster time until a failed check says otherwise.
- **Travel Speed** (Settings > Base) multiplies on top: *fast* and *At the double* together take 0.5 × 0.8 = 0.4 of the time.
- An encounter on the way tells the story how you travelled: sneaking, you usually notice them first; at the double, they hear you coming. The **Current Scene** line in the Author's Note says it too, for example *Travelling at the double, pressing on at a hard pace*.
- The encounter numbers are the **Avoid notice** and **At the double** settings of EFD-Encounter.

### Stepping into the story

Visit..., Explore, Camp Enter and encounters from the map (while travelling, camping, foraging, on Fast Travel or in a dungeon) always begin a **new chapter**: the suite writes a `***` line, the AI writes one or two opening paragraphs in second person, and the map closes. Then you play on in the story. The `***` line comes together with those paragraphs, and never twice in a row.

While you play, the suite keeps track for you:
- **Time**: after every story response, it asks the AI how much time the response itself narrated and moves the clock by that. What you typed counts as your intent, not as something that happened: "we wait for nightfall" passes time only once the response tells of the wait. Undo and retry take that time back.
- **Sleep in the story** counts as sleep, also a night that spans several turns (falling asleep, sleeping on, waking at dawn). It cures Exhaustion like sleeping in camp.
- **Scene header**: every new chapter starts with one line the suite writes, for example `[ Saturday, 18 April 1208 | 07:45 | Early Morning | 23 °C, clear sky, calm | Redstone Pass, Swordmark ]`: date, time, part of the day (from the sun at your tile), weather and place. The AI gets the same line for the opening, shows that light and weather, and keeps to it while you play. After every 4 hours of story time a new header follows the response, so the AI stays in step with the clock and the weather. Only the suite writes headers: when the AI copies one into its own response, the suite removes that line right after the response (its log says so), and keeps any prose that followed it. Headers the suite wrote, or that you typed yourself, are never touched. The suite never asks the AI to guess the time of day from the story; the clock is the truth. To set it by hand, use **Current Date** and **Current Time** in Settings > Base.
- **Weather** changes as time passes and is written into the Author's Note.
- **Leaving a settlement** in the story ends the scene, so the next Visit starts fresh.
- **Encounters** can happen during story time too (see [Encounters](#encounters)).

Walking on from one place to another inside the same settlement continues the scene instead of starting a new chapter.

### Map settings (Settings > Base)

- **Current Date** and **Current Time**: set the clock by hand.
- **Travel animation**: instant or normal.
- **Weather effects**: draw the weather on the map, or not.
- **Core sleep**: 6 to 9 hours, the deep-sleep part of every night in camp.
- **Travel Speed**: *fast* halves the time of every move on the map (after weather and roads) and of every Fast Travel trip; fares stay the same.
- **Cheats**: see [Cheats](#cheats).
- **Sync Map**: reload the map data from EFD-Map (after updating it).

## Character

The **Character** button opens your sheet.

- **Overview**: identity (name, race, sex, age, role, origin), persona (character, capabilities, agenda, secrets) and body. The race is chosen from the 26 races of Iskara.
- **Attributes**: Strength, Dexterity, Constitution, Intelligence, Wisdom, Charisma, from 1 (Weak) to 5 (Exceptional). Click a name to see what it does.
- **Skills**: 25 skills, from 0 (Untrained) to 5 (Master), each tied to one attribute. Click a name for its description. The **Skills** section of the **EFD** panel (NovelAI's right sidebar, **…** tab) lets you pick skills while you write, with your five most recently used skills.
- **Status**: your current status effects (below), with **Drink**, **Eat**, **Treat Wounds**, **Treat Poison** and **Treat Sickness**.
- **Confirm Character**: the checks your character must pass, **Select Region**, **Generate Starting Equipment** and **Confirm Character**. After confirmation you can no longer set attributes, skills and race by hand; from then on they improve through use (see [Getting better](#getting-better)).
- **Import / Export**: copy your character out as text, or paste one in.

![The Attributes page of the character sheet](images/character-attributes.png)

![The Skills page of the character sheet](images/character-skills.png)

### Skill checks

Skill checks work in **Text Adventure** mode.

1. Press the play button next to a skill (on the Skills page or in the Skills section of the EFD sidebar).
2. Write your action or dialogue and submit it.
3. The AI judges how hard the task is, from Easy to Extraordinary. When you act against a creature or a person with a sheet, its sheet decides the grade.
4. The dice roll: 3d6 + attribute + skill against the grade (Easy 10, Routine 12, Challenging 14, Hard 16, Very hard 18, Extreme 20, Extraordinary 22). Every roll also has a 5% chance of a critical success and a 5% chance of a critical failure.
5. The result (critical failure, failure, draw, success, critical success) goes to the AI for that one response, and a toast shows the roll.

Without a selected skill, nothing is rolled. Your standing with a faction makes social checks with its members easier or harder.

A skill check covers **one turn**: once the response is complete, the skill is deselected. Select a skill again for the next action that should be rolled.

If a skill is selected but you submit **no Do or Say action** (an empty submit, which only continues the story, or text in Story mode), the response is stopped and a **Skill check needs an action** window opens. Write what you do or say that uses the skill, or press **Deselect skill** to go on without a check. Retrying a checked response is not affected.

Some actions need no roll: the AI may judge a task **automatic** (clearly trivial, narrated as a success) or **impossible** (narrated as a failure), and the toast says so.

### Combat

You have no hit points, and there are no attack rolls or rounds. A fight is played out in the story, one turn at a time, and **every turn of the fight is a skill check**:

1. Select the skill that fits what you do this turn: **Melee**, **Marksmanship** or **Throwing** to attack, **Athletics** or **Acrobatics** to grapple, dodge or break away, **Spellcasting** for a spell, **Intimidation** to make a foe back down, and so on.
2. Write a single, concrete action ("I swing at the raider's shield arm before he can raise it") and submit it.
3. The AI judges the exchange. Against a creature or a person with a Lorebook sheet (the active encounter, or anyone named in the scene), the sheet's **Challenge** grade sets the difficulty, one step easier or harder for clear circumstances such as darkness, surprise or wounds. Before the roll it also states what success and failure would mean (the **stakes**).
4. The dice decide the outcome, and the story narrates it.

**Initiative** decides who acts next after this turn's outcome. For every possible outcome the AI decides beforehand who can press the next concrete action first: you or the opposition. The check toast shows it (⚔️ Initiative).
- **Protagonist**: the response resolves your action and stops with an opening for you. Nothing is decided for you.
- **Opposition**: the response resolves your action, and then a capable opponent actually acts (a strike, a charge, a spell, not just a threat). It ends where you can react, so your next turn is usually a defence: select **Acrobatics** to dodge, **Melee** to parry, **Athletics** to hold your ground.

A good hit can win you the initiative; a miss, or a foe who was already attacking, usually hands it to the opposition. Several opponents count together: hitting, staggering or dropping one does not stop the others, and the other foes keep moving while you act. The check toast's reason names what decided the timing. Initiative never simply alternates: it follows the position after each outcome.

During a fight the **Initiative** section of the EFD sidebar keeps track: it shows who holds the initiative and what to do (**Protagonist**: write an action and select a skill; **Opposition**: write a reaction and select a skill), and lists everyone in the fight with a state word instead of numbers. A hostile encounter starts with the side that strikes first (the opposition when they attack first, otherwise you); after that, each combat check sets it.

**Attack or defence.** The AI also tells whether your turn is an **attack** or a **defence**, and which foe it is aimed at. When the encounter began, the suite counted how many foes came (a band of raiders is 3 to 6) and labels them A, B, C… for the AI.

**Damage to foes.** Every foe has a **Toughness**: how many points of damage it takes before it is defeated (an ordinary bandit 2, a veteran 3, an ogre 4 or 5, a dragon 6 to 8; armour adds to it). Creature and encounter sheets list it in their **Combat** line. A successful attack deals:
- **1** with any weapon, from a dagger to a bow, or unarmed;
- **+1** with a **two-handed** melee weapon (greatsword, halberd, maul);
- **+1** with a **masterwork** weapon, **+1** with a **magic** weapon (both stack);
- **+1** on a critical success.

A spell that hits a single foe deals **2**, a spell that hits several deals **1 to each** (no friendly fire), and a critical success doubles it. A failed spell leaves you **Exhausted** +1; a critical failure backfires for a wound. The AI is told how much damage landed and whether the foe is defeated (dead, fled, surrendered or broken, as fits the story).

**Getting hit.** There are still no hit points for you: every point of damage that gets through is one level of **Wounded** (see [Status effects](#status-effects)). Before each combat turn, the suite rolls where a blow would land (head, torso, an arm or a leg) and what your armour does there. The AI uses it only if you are actually hit; after the response, the suite applies it. The check toast shows it (📍 Potential hit). A blow that is still on its way when the response ends (a harpy diving at you, a blade swinging down) has not hit you yet: your next turn decides it, so that is the moment to dodge, parry or strike first.

**Armour** (worn pieces in the Inventory) protects the body zones it covers. You can wear **one armour piece per body zone**; light and heavy pieces can mix on different zones.
- Its **strength** is how much damage one block stops: **light** armour (anything not made of metal: leather, padding, hide) 1, **heavy** armour (anything made of metal: mail, plate, a steel helm) 2, **+1** for masterwork and **+1** for magic.
- How many blocks it lasts doesn't change with strength: light armour blocks once and is then **damaged**; heavy armour blocks once, becomes **worn**, blocks once more and is then **damaged**.
- Damage beyond the strength goes through as wounds. A big foe's blow (2) against plain leather (1) still wounds you once; masterwork leather (2) stops it.
- **Damaged** armour protects nothing until it is repaired (Repair, or mending in a Fetch transaction).
- A **critical failure** doubles the blow: 2 from an ordinary foe, 4 from a big one. Armour still helps, so masterwork magic plate (4) can take even that.
- Armour hampers magic: every **Spellcasting** and **Summoning** check is −1 per light piece and −2 per heavy piece you wear.
- Heavy armour slows you down: **Athletics**, **Acrobatics** and **Stealth** are −1 per two heavy pieces (1-2 pieces −1, 3-4 −2, 5-6 −3). Light armour costs nothing there.

**Weapons in hand.** What you hold matters:
- In the Inventory, carried weapons have **Wield** and **Sheathe**. One-handed weapons go in the main or the off hand, a two-handed weapon (greatswords, polearms, bows) takes both hands, and shields and parrying daggers go in the off hand.
- An action that uses a weapon you don't hold ("I draw my sword and strike") draws it at once.
- When the story makes you drop or put away a held weapon, a **Weapons** decision asks whether to update the Inventory.
- When a hostile encounter begins and your hands are empty, **Draw weapons?** offers what you can draw (for example sword and shield, or the greatsword), **Fight unarmed** or **Postpone Decision**.
- A new chapter (a move, camp, Explore, Enter, a new map encounter) puts all weapons away.

**Off hand.** On **Melee** checks:
- a **shield** or **parrying weapon** in the off hand gives +1 on defences (blocking, parrying);
- a second **one-handed weapon** in the off hand gives +1 on attacks;
- masterwork and magic each add +1 more (a masterwork shield +2).
- With **both hands full** (a two-handed weapon, or something in each hand), Athletics, Acrobatics, Spellcasting and Summoning are −1.

**Wounds without a check.** When the story wounds you outside a skill check, the suite asks where you were hit and, in a tracked fight, which foe struck (a big foe hits for 2). If working armour covers that spot, a **Block damage with armour?** decision opens. **Block with armour** wears the armour down and stops as much as its strength allows, and a short passage tells how it caught the blow. **Take the wound** keeps the wound as written.

**Outnumbered.** When foes outnumber your side, every **defence** check is −1 per extra foe (at most −4). The AI is told to show foes circling and flanking you, but only one foe per member of your side attacks at a time. A critical success on a defence leaves that foe open: your next attack on it is one grade easier.

**Companions fight beside you** (see [Relationships](#relationships)). Each companion has a **Toughness** and a **Combat** rating (0 to 6). On every combat turn of yours, each companion who is willing (not Hostile or Wary) rolls 3d6 + Combat against the same target and may hurt their foe. Companions hurt in the story take damage, and at their Toughness they are **incapacitated** (never killed); they heal one point each midnight. A creature you **summon** fights the same way, and vanishes when struck down or when the fight ends.

**Incapacitated:** one wound more than you can take leaves you unable to act: no skill checks until a wound heals.

When the fight is over (the foe is dead, fled or gives up), the **Encounter resolved** decision asks where to continue (see [Encounters](#encounters)). In a dungeon, choose **Defeated** or **Avoided** on the Local Map.

### Getting better

There are no experience points or levels. Skills improve by using them, and attributes improve with their skills.

- A skill check earns one **practice mark** when it succeeds at a task that tests you: Easy for an Untrained skill, Routine for Novice, Challenging for Competent, Hard for Proficient, Very hard for Expert. Failures and successes at easier tasks earn nothing.
- Each skill earns **at most one mark a day**, so a long fight counts as much as a single library visit.
- 3, 5, 8, 12 and 18 marks raise a skill one level (0 to 1 up to 4 to 5). The Skills page shows each skill's bar, for example `Stealth · Dexterity · 1/18`, and its description names the task grade that still teaches it.
- An **attribute** rises after its skills have gained 3, 4, 5 and 6 levels. **Constitution** has no skills; it grows each time Wounded, Sick, Poisoned or Exhausted heals completely (6, 8, 10 and 12 times).
- Training, study and reading are played in the story: select the skill, describe the training, and a good check earns its mark like any other.
- Checks from foraging, treating wounds, repairs and dungeon traps count too; hidden checks such as passive Perception do not. With Character cheats on, nothing is earned.
- The check toast says whether you earned a mark, and a rise gets its own toast.

### Status effects

Every level of a negative effect is −1 on all skill checks.

| Effect | Comes from | Goes away |
| --- | --- | --- |
| Thirsty, Hungry (1–3) | A midnight without water or food. | Drinking or eating. |
| Wounded (up to 1 + Constitution) | A blow your armour doesn't stop, a significant wound in the story (the AI is asked after each response; bruises, grabs and being held don't count), traps, a backfiring spell. One wound too many makes you **Incapacitated**. | Treat Wounds (once a day for each wound, uses medical supplies), a nightly recovery roll for each wound, **Assess Healing**. |
| Winded (1–3) | Blunt force in the story that knocks the wind out of you without really injuring you: slammed or pinned against a wall, thrown to the ground, a punch or kick to the gut, a hard fall. A blow that also cuts or breaks something is a wound instead. | It passes on its own: one level every 30 minutes, or all of it after 30 minutes of **Wait** or **Sleep**. No treatment needed. |
| Exhausted (1–3) | 24 hours awake without 6 hours of sleep. | 6 hours of sleep in one stretch, restoring magic (**Assess Healing**). Waking for up to an hour (an encounter in the night camp, an alarm) doesn't break the stretch when you sleep on: Continue journey after a night encounter still makes a full night. |
| Sick (1–3) | Untreated wounds that fester. | Treat Sickness (once a day for each sickness, uses medical supplies), the nightly recovery roll, **Assess Healing**. |
| Poisoned (1–3) | Poison in the story, traps. | Treat Poison (once a day for each poisoning, uses medical supplies), the nightly recovery roll, **Assess Healing**. |
| Well Rested (+1) | A full night's sleep in a settlement. | The next midnight. |
| Incapacitated | Too many wounds. No skill checks, no travel. | Any wound healing. |

### Treating with medical supplies

**Treat Wounds**, **Treat Poison** and **Treat Sickness** are Medicine checks. Every hit is its own wound with the body zone it struck, and every poisoning and festering wound is its own entry, so you can try each treatment **once a day for each wound, poisoning or sickness**. With more than one untreated entry, the dialog first asks which one to treat (for example "Torso 2 (Bandit A)" or "Left leg 1 (Wolf)"); a success lowers that wound by 1, a critical success by 2. The Status row lists your wounds and which were treated today, and at midnight each one rolls its own recovery: an untreated wound that fails badly festers into its own sickness. Each one needs medical supplies that fit. You must carry them, on your body or in a bag you wear. Items that are stored, dropped or on Unassigned don't count. A greyed-out button says why in its status row, and it names supplies you own but don't carry and where they are.

- Every **Medical** item in the Inventory says what it **treats**: wounds (bandages, salves, splints), poison (antidotes) or sickness (fever remedies, tonics). A bandage never treats poison.
- A Treat button is greyed out while you carry nothing that fits, or when EFD-Inventory is not installed.
- You can also treat from the **Status** section of the EFD sidebar: the button with the cross icon does the same as the Treat button on the Status page.
- Clicking it opens a list of your fitting supplies. Choose one and press the **Treat** button, or press **Cancel** or close the dialog to keep everything.
- One of the chosen item is used up, whether the check succeeds or not. A success removes 1 level, and a critical success removes 2.

Healing in the story counts when you select it and choose **Assess Healing** in the right-click menu (see [Right-click menu](#right-click-menu)). Healed wounds, poison or sickness count as that day's treatment, so wounds do not fester.

At each midnight you eat and drink one day of rations, unless you already did. Waiting, sleeping and travelling **on the map** inside a settlement cost no rations. When the midnight passes **in the story** (also in town), a **Meals** decision asks first: **Had food and drink** (you ate at an inn or a friend's table; no rations used) or **Deduct rations**. **Postpone Decision** keeps it for later (see [Decisions](#decisions)); moving on the map or another map action deducts them.

### Character settings

- **Cheats**: change attributes and skills freely at any time, delete status effects, and generate starting equipment again.

## Inventory

The **Inventory** button opens your belongings. Each sheet in the list shows how many items it holds.

- **Add Item** (only with Inventory Cheats on): name, type, layer (for clothing and armor), whether it is a container, count, description, and where it goes. Without Cheats, new items come from the story: Fetch transaction, loot and starting equipment.
- **Unassigned**: items you don't have right now but want to keep (lost, given away, or just received). The AI does not see them.
- **Coin Purse**: gold, silver and copper (1 gold = 10 silver = 100 copper). Coins are never converted on their own, but a payment makes change: when you lack the coin asked for, a larger coin is paid and the change comes back. They change through the story (Fetch transaction, fares, repairs, found treasure); editing them by hand needs Inventory Cheats.
- **Rations**: food and water in days. How much you can carry depends on your Strength. Meals, foraging and Fetch transaction change them; adding or removing days by hand needs Inventory Cheats.
  Below the two counters the sheet lists every **Food** and every **Drink** item you own, wherever it is (worn, in a bag, dropped, stored or unassigned; the row says where). **Refill** on a row uses up one of that item and adds one day: a Food item to food, a Drink item to water. Refill is greyed out while that ration is at its limit. A stack (bread ×3) refills one day per click.
- **Worn**: what you wear, from under to outer layer, plus accessories and worn bags.
- **Dropped (close-by)**: things you put down nearby.
- **Stored (out of reach)**: things kept elsewhere, such as at an inn.
- **One sheet per container**: everything marked as a container (a backpack, a belt with pouches, a chest) gets its own sheet.
- **Import / Export**: copy the inventory out as text, or paste one in.

A small legend line above each item list explains the icons used in it.

Every item row has:
- **Move** (arrows icon): put it somewhere else (another container, worn, stored...).
- **Drop / Pick up**: for things you carry.
- **Edit** (pencil icon, only with Inventory Cheats on) and **Delete**.
- **Repair** (wrench icon): try to mend it yourself with a Crafting check. A fitting tool makes it easier. Once per item per full sleep. A critical failure makes it worse.
- **Sell mark** (lock or dollar icon): a lock means you keep the item, a dollar sign means it is marked to sell. Click to switch. Items start as kept. In a **Fetch transaction**, the list under *Add a missed item* then shows only the items marked to sell; **Show all items** lists everything again. **Sell goods** in the right-click menu offers the marked items to a trader.

Item types: Clothing, Armor, Accessory, Bag, Weapon, Survival, Light, Entry tool, Tool, Food, Drink, Consumable, Medical, Material, Valuable, Document, Other. A carried **Light** item (torch, lantern) lets you light your way in dungeons. An **Entry tool** (lockpicks, crowbar) has a **use**, finesse or force, can be masterwork and/or magic, and is either normal or damaged; dungeons use it to pick locks, disarm traps and force doors (see [Entry tools](#entry-tools)). Lockpicks you owned before this update stay Tool: with Inventory Cheats on, **Edit** them to Entry tool. A **Medical** item (bandages, salves, antidotes, remedies) shows what it **treats** (wounds, poison and/or sickness) and is used by the Treat buttons on the Status page (see [Treating with medical supplies](#treating-with-medical-supplies)). **Food** (bread, cheese, dried meat, fruit) and **Drink** (a filled waterskin, wine, ale) are what you eat and drink; they refill your rations on the Rations sheet. Potions are never Food or Drink: a healing potion is Medical, any other potion Consumable. Items you already had become Medical by their name when you update. The AI picks the type by what an item is for (a lantern is Light whatever its condition, an aid kit Medical); the same type list with short definitions is used for Fetch transaction, starting equipment and dungeon loot. With Inventory Cheats on, **Edit** lets you change the type and what an item treats.

**Armor** has a weight, the body zones it covers, a strength and a condition. **Light** armor is anything not made of metal, **heavy** armor anything made of metal. A piece can cover several zones (a long-sleeved hauberk covers torso and arms), but only one armor piece can be worn per zone. Its condition goes from normal to damaged (light) or normal to worn to damaged (heavy); **Repair** sets it back to normal. A **Weapon** has a **grip**: one-handed, two-handed, shield, parrying (off-hand) or ammunition. Shields are weapons and can be worn. Weapons and armor can be **masterwork** (uncommon, about 5× the price) and/or **magic** (rare, about 20×; both about 50×); each adds 1 damage to a weapon, 1 strength to armor and 1 to a shield's defence. **Wield** and **Sheathe** on a weapon row set what you hold. The AI fills these in when an item arrives; with Inventory Cheats on, **Edit** lets you change them. See [Combat](#combat).

New items from trades, loot or the AI always arrive in **Unassigned**, so you decide where they go.

![The Worn page of the Inventory, with one sheet per container](images/inventory-worn.png)

### Inventory settings

- **Cheats**: show the Add Item sheet, and allow another starting kit (needs Character cheats too).

## Journal

The **Journal** button opens these sheets:

### Tasks

Your tasks and quests. Each task has a title, details and stages.

- Click a row to open its details; click again to close them.
- **Track / Untrack**: up to three tracked tasks are what the AI sees. New tasks are tracked while a slot is free.
- **Add Task** creates a task with its first stage. **Add Stage** adds the next one. **Advance Stage** completes the current stage and starts the next.
- **Complete Task**, **Fail Task**, **Abandon Task**, **Reopen Task**, **Remove Task**.
- **Show Filter** lets you show Active, Completed, Failed, Abandoned or All tasks.
- **Reset Journal** (at the bottom) empties the journal after a confirmation; a backup is kept.

Offered quests show **Accept Quest** and **Decline Quest**.

You can also have the AI fill tasks in from the story: select text, right-click, and choose **Fetch Task** or **Fetch Stage** (see [Right-click menu](#right-click-menu)). You always review the result before it is saved.

### News

Things that happened in the world and have reached you, newest first, with search and a nation filter. News travels: you hear of things in your city at once, in your region after a day, in your nation after three days, and from farther away after a week. The latest few news items are given to the AI as background hearsay.

### Locations

Every place you know: settlements, named landmarks and features, and every location you have discovered by walking near it. Search by name, and filter by nation, region and type with **Show Filter**.

![The Locations page of the Journal](images/journal-locations.png)

### Story content (cheat)

With the Journal cheat on (Settings > Journal), this sheet lists every arc, event and quest in the Lorebook, with **Trigger**, **Offer**, **Start** and **Reset**. It also shows any entry it could not read.

### Writing your own arcs, events and quests

The beta ships no premade arcs, events or quests, but the system is there:

- The Lorebook has the categories **Arcs**, **Events** and **Quests**, and EFD Suite holds an **Arc Template**, an **Event Template** and a **Quest Template**. Copy a template into the right category and fill it in. Keep the field names as they are; the Journal reads them. Keep the space after the opening bracket too (`[ Quest: Name`, see [What the AI reads](#what-the-ai-reads)).
- Make your entries **disabled** (and hidden if you like), so they never reach the AI on their own. The Journal feeds the AI what it needs at the right moment.
- **Arcs** are stories that unfold in the world over time, beat by beat on set days. They run on their own as the days pass and produce news.
- **Events** are single scenes. **Quests** are multi-stage tasks with a giver, contacts, hand-overs and endings. In this beta you start them from the **Story content** sheet (turn on the Journal cheat). A quest ending can raise or lower your standing with a faction.
- After editing, open the Story content sheet: it lists anything it could not read.

## Relationships

The **Relationships** button opens these sheets:

- **Add Bond**: name, type (Platonic or Intimate) and a short description of someone who matters. **Create Bond** adds it.
- **People**: your bonds. The description is what the AI reads about your relationship. A bond links to the person's Lorebook sheet if there is one; otherwise **Promote** can create one.
- **Companions**: people travelling with you, with status (With you, Waiting at a place, Parted, Dead), role, terms, loyalty and condition. Companions share your rations, keep watch at night, and are present in scenes. **Wait Here** and **Part** ask where you leave them (the settlement or place is suggested, any name from the story works); the row then shows "Waiting at ..." with "(here)" when you stand on that tile, and the AI knows where they wait. **Rejoin** brings them back. Each companion also has **Toughness**, **Combat** and **Armour** for fights, guessed from their role (a civilian 2 and 1, a fighter 3 and 3, a veteran 4 and 4) and changeable with **Edit** (see [Combat](#combat)).
- **Factions**: your standing with each faction of Iskara: Hostile, Wary, Neutral, Friendly or Devoted, with an optional membership and rank. Standing changes one step at a time.
- **Review**: changes the AI noticed. After each story response, the AI flags passages where a relationship clearly changed. **Review Flagged** or **Review Recent Story** asks the AI for proposals (a new bond, a changed description, standing up or down, joining or leaving the party, loyalty, condition). Each has **Accept** and **Reject**. Nothing changes until you accept.
- **History**: every change, with date, place and reason.
- **Import / Export**.

You can also select a name or passage in the story, right-click and choose **Review Relationships**. A name without a bond creates the bond directly. A first name alone works too: if the story uses one Lorebook person's full name (for example "Nara Pike" when you select "Nara"), the bond takes that name and links their sheet. Your own character's name never creates a bond.

The AI writes bond descriptions only from what the story shows, so a new bond's description can be short. Add anything it left out with **Edit**.

![The Add Bond page of the Relationships dialog](images/relationships-add-bond.png)

### Relationships settings

- **Flag changes**: let the AI flag changed relationships after each response (on by default).
- **Party limit**: how many companions can travel with you (default 3, 0 turns companions off).
- **Cheats**: set standing and loyalty directly.

## Encounters

Encounters happen on their own; there is no Encounter button.

- **On the map**: every hour of travel, waiting, sleep and foraging can bring an encounter. The chance depends on how dangerous the area is (far from settlements, near lairs and ruins, on the move at night, in bad weather; a camp is a sheltered spot, so night adds nothing there), the region and how long it has been since the last one. Creatures, people, named characters, hazards and strangers in towns all fit their place, time, season and weather.
- **In the story**: story time rolls for encounters too.
- When one happens on the map, the action stops, a new chapter starts, and the AI writes two to four sentences that bring the encounter in. During story time, the encounter simply joins the scene you are in. From there you play it out in the story. Nothing is decided for you.
- **Companions**: the AI is told which companions are with you (from Relationships), on the map and during story time, and they can react to the encounter on their own. Without companions, the AI is told you have none and must not invent any. Crews and fellow passengers on Fast Travel are strangers, not companions.
- Encounters can be hostile, wary, neutral or helpful. The Difficulty setting tips the balance.
- **When it is over**: after each story response the suite asks the AI whether the encounter has ended (killed, driven off, fled, parted ways, passed). If so, an **Encounter resolved** decision offers **Back to Map**, **Continue Narration** and **Not over yet**. The first two end the encounter: the Author's Note stops naming it, it is no longer a skill check target, and Back to Map opens the map. **Not over yet** keeps it going and puts the question behind the **Decisions** button (see [Decisions](#decisions)); closing the window with its X does the same. Moving on the map, camping, foraging, Explore, Visit... or Enter clears a waiting question and ends the encounter it was about.
- If an encounter interrupts a journey, **Continue journey** on the map picks it up again. Moves stay locked until you do, like an interrupted Fast Travel passage; Camp, Forage and Explore stay available.

### Encounter settings

- **Suite cooldown / chance / chance growth**: encounters on the map. Chance 0 turns them off.
- **Narrative cooldown / chance / chance growth**: encounters during story time.
- **Cooldown spread**: how much the cooldown varies.
- **Travelling**, **Awake in camp**, **Asleep**: how likely encounters are in each situation.
- **Avoid notice** (default 50 %) and **At the double** (default 175 %): the share of the Travelling chance in these [travelling stances](#travelling-stances). Avoid notice counts only after a successful Stealth check.
- **End encounter**: ends the active encounter by hand, if the dialog did not come.
- **Cheat: Trigger Encounter for next timed action**.

## Dungeons

Caves, crypts, barrows, vaults, temples, mines, strongholds, ruins, cemeteries, wrecks and towers can be explored.

1. Stand on a tile with an explorable place. The map's Tile row shows **Enter**.
2. The map switches to the **Local Map** of the place. Click a green-bordered neighbour to step there, as on the world map.
3. **Go down** / **Go up** on stairs. **Leave** at the way out. Anywhere else, **Flee** runs you back out (you are never stuck; the place forgets your map and beaten foes return, but loot stays taken). Once the place is **cleared**, **Leave** works from anywhere: you walk back out along the shortest way (its steps pass on the clock) and the place remembers everything.
4. The **View** switch shows the Global Map while you are inside, to look only.
5. **Explore** steps into the story right where you stand: a new chapter describes the spot, its light and what you can see from there (foes, lootables, doors, stairs), and nothing the map doesn't show. Play on in the story, then open the map again to walk on; the Local Map is where you left it. Not while an encounter waits.
6. **Camp** works inside too: see [Camping in a dungeon](#camping-in-a-dungeon).

**What you see**: black is unseen, dim is seen before, full colour is in sight now. Blue is stairs, green the way out. Sight is always limited: light sources on the level, your own light (tick **Light** when you carry a torch or lantern), or darkvision for Deep Dwarfs, Drow and Night Goblins.

**What you find**:
- **Foes** (red) and a **boss** (crimson) on the last level. Some lie in ambush. Stepping onto one opens the scene in the story; afterwards choose **Defeated**, **Avoided** (or **Parted ways** for the rare friendly or neutral ones).
- **Lootables** (gold): chests, sarcophagi, crates, altars and more. **Loot** asks the AI what is inside; **Take all** puts it in your Inventory, **Leave** leaves it there for later.
- **Doors**: **Open door**, **Use key**, **Pick lock** (Thievery, needs lockpicks), **Force** (Athletics, loud: foes nearby hear it). The boss carries the key to its treasure chest. Locked chests work the same way.
- **Traps** and hidden doors: you may spot them as you pass (passive Perception), or use **Search**. **Disarm trap** with Thievery.
- **Entry tools** decide how hard locks and traps are (see [Entry tools](#entry-tools)).
- **Hazards** (spore clouds, bad air, cave-ins and the like) are always hidden until you spot them the same way. Stepping onto one opens the scene in the story. If you spotted it before, the scene starts with you stopping short of it, and you decide how to get past. If you didn't, you may walk right into it. Deal with it in the story, then choose **Avoided** (or **Defeated**) on the Local Map.
- A place is **cleared** once its boss is beaten. Places restock after a while.

Every step and action takes a little time (8 seconds a step by default), and the clock moves on with every full minute you spend inside.

### Entry tools

Lockpicks, crowbars and the like are **Entry tool** items in the Inventory. Each one is either **finesse** (lockpicks, picklock sets, skeleton keys, trap probes) or **force** (crowbars, pry bars, wedges, rams). It only counts when you carry it on your body, in a bag or container you wear. A dropped, stored or damaged tool doesn't count. When you carry several, the best one is used.

| Action | Without a fitting tool | With one |
| --- | --- | --- |
| **Pick lock** (Thievery) | Not possible: the button shows *Pick lock (needs lockpicks)* greyed out. | The level's usual grade. |
| **Disarm trap** (Thievery) | One grade harder. | The level's usual grade. |
| **Force** (Athletics) | One grade harder: shoulder and boot alone. | The level's usual grade. |

This follows the same rule as everywhere else: circumstances such as a missing tool shift the grade, and your own gear adds to the roll. A **masterwork** tool adds +1 to the roll and a **magic** one +1 more, shown in the check toast. A **critical failure** damages the tool you used. It stops counting until you mend it with **Repair** or a **Fetch mending offer**. Entry tools are never used up.

### Turns, stealth and running

The Local Map runs in **turns**. A turn is one step (two while running), the stairs, or a door, trap, chest or **Search** action. After each of your turns the foes act:

- **Foes move.** Foes you can see wander a little around their spot (the boss too). Friendly and neutral ones wander but never come after you. Hidden ambushers stay where they are.
- **Foes notice you.** Every foe watches the area around it, 5 walking steps by default (the **control radius**, not through closed doors). When you come within it, it notices you, unless you are sneaking well enough.
- **Noticed, they hunt you.** A foe that noticed you comes one tile closer each turn, and when it reaches you, the encounter starts in the story. It sometimes takes a wrong turn, so you can get away. Foes cannot open closed doors. A hidden ambusher that noticed you strikes once you are on the next tile.
- **Shaking them off**: get more than its radius + 2 steps away (run), beat it in a fight, or check **Stealth** and sneak away (see below).

Two checkboxes under the Local Map change how you move. Only one can be on at a time, and after you tick one, neither can change until your next turn. Both end when an encounter starts or you leave.

- **Stealth** rolls a hidden Stealth check. You never see the result (the skill check shows only **?**), and it counts for as long as Stealth is on. A foe whose Physical challenge your roll beats doesn't notice you. A failed roll means you only think you are sneaking. A critical failure is so loud that every foe notices you from 2 steps farther. Ticked while foes hunt you, Stealth is your escape roll: the foes it beats lose you, and if any keep hunting, Stealth switches itself off after one turn.
- **Run** rolls a hidden Athletics check and lets you move **two tiles** a turn (click any green tile two steps away). A failed roll still runs, but loudly: foes notice you from 2 steps farther. A critical failure trips you up: the run ends at once, and foes notice you from 4 steps farther for one turn. A hunting foe that your roll beats keeps to one tile a turn; one that it doesn't beat runs two tiles too.

Hidden checks earn practice like any other check, without a practice line on the skill check.

### Camping in a dungeon

The Local Map has its own **Camp** row with **Enter**, **Wait** and **Sleep**, which work like on the world map: **Enter** opens a new chapter with you resting at your spot, and **Wait** and **Sleep** pass the time you choose, with the same sleep window and night watches as an outdoor camp.

- **Only the dungeon's own foes can find you**, never the region's encounters. A foe that comes is one of the foes still roaming this level: not the boss (it keeps to its lair), not hidden ambushers (they stay put), and none behind a closed door. Foes close by are more likely to come than far ones. Once every roaming foe on the level is beaten, nobody comes, so a cleared level is a safe place to rest.
- **The chance**: each roaming foe finds your camp by the **Camp encounter chance** per hour (10 % by default), and less when it is far away. The foe then stands next to you and the encounter starts in the story, saying whether you were asleep, on watch or awake. Afterwards choose **Defeated** or **Avoided** as usual.
- Not while an encounter waits or a foe is hunting you: shake it off first.

### Dungeon settings

- **Step time**, **Sight range**, **Light radius**, **Darkvision range**, **Restock (days)**.
- **Control radius** (5 steps): how close you can come before a foe notices you. **Wander chance** (33 %): how often a foe that isn't hunting you moves.
- **Camp encounter chance** (10 %): the chance per hour of Wait or Sleep that a roaming foe close by finds your camp (see [Camping in a dungeon](#camping-in-a-dungeon)).
- **World seed**: every story gets its own dungeon layouts. Change it for new ones.
- **Cheat: Leave from anywhere**, **Cheat: Show the whole level**, **Cheat: Reset button**.

## Promotion

Turns someone or something from the story into a Lorebook sheet, so the AI remembers it.

Select a name or passage, right-click and choose **Promote Character** or **Promote Location**. The AI drafts a sheet from the story using the matching template. A window shows the name, the keys and the sheet: correct anything, then **Create**. New sheets go into the categories **Promoted Characters** and **Promoted Locations**.

**Settings > Promotion** lists the available promotions. You can add your own (any template in EFD Suite whose name ends in "Template", with a target category) or **Restore Defaults**.

## Right-click menu

Select text in the story and right-click:

| Item | Does |
| --- | --- |
| **Fetch transaction** | Reads a trade, sale, payment or gift from the selection, both ways: coins, rations and items you get, and coins, rations and items you hand over. You review and correct everything before **Confirm**, and can add items from your inventory that the AI missed (only the items marked to sell, unless you press **Show all items**). Items you hand over leave the inventory. |
| **Sell goods** | Select the passage with a trader. A window lists the items marked to sell, all ticked; **Offer** asks which of them the trader buys and for how much. The offer lists each bought item with its price (all ticked) and the **Total**; untick an item to keep it and its price comes off the total. **Sell** removes the ticked items, adds the total to the coin purse and writes the sale into the story. **Cancel** changes nothing. |
| **Fetch mending offer** | Select the passage with a craftsman. Tick the items you want mended; the AI says which they can fix, the price and how long it takes. **Accept** pays and moves time on. |
| **Assess Healing** | Select the passage where you are healed: your own first aid, a spell, medicine, a companion or a healer. The AI says which levels of Wounded, Sick, Poisoned and Exhausted it removes. If the story mentions paying the healer, a window shows the price: **Confirm** pays and heals, **Cancel** changes nothing. Without a payment the healing applies at once. Each passage heals only once. |
| **Fetch Task** / **Fetch Stage** | Drafts a task, or the next stage of a task, from the selection. You review it before saving. |
| **Review Relationships** | Reviews the selection for relationship changes, or creates a bond for a selected name. |
| **Promote Character** / **Promote Location** | Creates a Lorebook sheet from the selection. |

## What the AI reads

The suite keeps the AI informed through the Author's Note and a few always-on Lorebook entries in **EFD Suite (do not edit)**:

- **Author's Note**: date, time, weather, temperature, your location and the current scene.
- **Protagonist**, **Attributes**, **Skills**: your character sheet.
- **Inventory**: what you carry, wear and store.
- **Tasks**: your tracked tasks.
- **News**: recent hearsay.
- **Relationships** and **Bond: ...** entries: your party, faction standing and bonds.

These entries are rewritten by the scripts. **Edit them through the EFD dialogs, not in the Lorebook**: hand edits are replaced at the next change. The world sheets (nations, cities, characters and so on) are yours to read and edit.

Every EFD sheet opens with a bracket followed by a space or a line break, never directly by text: `[ Character: Name`, not `[Character: Name`. Keep it that way when you edit a sheet or write your own. Promotion adds the space by itself when the AI leaves it out.

## Undo, retry and saving

- Everything is saved with the story.
- Undo and retry in the story take back story time, weather and the current scene.
- Undo and redo also take back and restore your **status effects** (wounds, poison, exhaustion and the rest), the state of a fight (foes' damage, initiative, companions' injuries) and your skill practice marks, as they were at that point of the story.
- **The map is not undoable**: travel, camping and foraging stay done. So do your inventory (armour damage included), journal, relationships and the character sheet itself.
- Encounter rolls are fresh every time, so a retry can go differently.

## Cheats

Each module has its own cheat setting, off by default:

- **Base: Cheats**: every move takes one minute, night does not stop you, no rations are used, **Teleport to...** moves you anywhere, and the Tile Info section of the EFD sidebar shows the Current Scene line of the Author's Note.
  - **Teleport by click**: click a tile outside your move options and a small dialog asks **Teleport to: X,Y** with **Teleport** and **Cancel**. On the world map this works on any tile you could walk on (not water or other impassable tiles); hovering shows *Teleport to:* and a crosshair. In a dungeon, on the Local Map, it works on any floor tile you have already seen (or the whole level with the Dungeons cheat *Show the whole level*), but not onto a foe or an armed trap. A teleport passes no time and rolls no encounter. On the world map the weather is rolled for your new surroundings and the scene of the old tile ends. In a dungeon, foes do not move and anything hunting you loses you. Not possible while an encounter waits in a dungeon, while an interrupted journey or passage waits for **Continue**, or on the world map during a dungeon visit.
- **Character, Relationships: Cheats**: edit values freely. Character cheats also stop practice marks.
- **Inventory: Cheats**: add and edit items by hand (Add Item sheet, Edit button), change the coin purse and rations by hand, and generate another starting kit.
- **Journal: Cheat**: the Story content sheet.
- **Encounter: Trigger Encounter for next timed action**.
- **Dungeons**: leave from anywhere, see the whole level, reset a place.

## Known limits

- This is a beta. Some features are prototypes, and NovelAI behaves differently on different devices.
- The map loads its data once per session; the first open takes a moment.
- AI-backed actions use NovelAI's per-script AI allowance. If you click many in a row, you may have to wait for it to refill.
- Skill checks need Text Adventure mode.
- Combat bookkeeping (foe damage, armour, companions) happens only on turns with a skill check, plus what the AI reports after each response (who was hit, who left the fight). Fights narrated entirely without checks deal no tracked damage to foes.
- Events and quests start only from the Journal cheat sheet for now.
- NovelAI does not let scripts open the right sidebar; open it yourself and look under the **…** tab for the EFD panel.
