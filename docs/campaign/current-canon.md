> Source: ChatGPT chat "Campaign Rules and Continuity" (2026-03-24), final handoff message. This is the latest canon and matches the engine's GameFlags.

Absolutely. Here’s the **clean migration handoff** for turning this current campaign into a **text-based LLM game with coded rules and structured state**.

---

# Vaelrune game handoff

## 1. What this game is

A **dark political horror fantasy text RPG** set in **Vaelrune**, built around:

- chapter-based POV play
- hard continuity
- visible D20 mechanics
- lethal combat
- inventory and relic logic
- faction memory and consequence
- two main story rails that slowly converge: **Damon** and **Elira**

The canon tone is explicitly **ancient, wet, haunted, political, bloodline-heavy, and layered with buried law and occult history**. The game must preserve the **Rule of Ash**: no rewinds, no retcons, no undoing consequences.

---

## 2. The core fantasy / pitch

You are playing in a world where:

- succession law is buried in ruins
- bloodlines still trigger ancient systems
- political factions hide truth through rituals, smuggling, and private custody networks
- old magic is dangerous and costly
- the story is not “save the world” first, it is “survive the truth long enough to decide what to do with it”

This is not generic DnD tavern-core. It is **BG3 / Darkest Dungeon / political occult fantasy**, but text-first. The rules doc explicitly says the campaign should feel like a **serious fantasy novel crossed with a tactical roleplay session**.

---

## 3. The story structure

The game is built around **chapter-based POV**.

Usually:
- one chapter = one POV
- Damon and Elira mostly move separately
- their actions ripple into each other indirectly
- POV switches happen only at strong chapter beats like injury, revelation, betrayal, or cliffhanger

So in code, this should not feel like open-world roaming first. It should feel like:

- active chapter
- scene
- choice/action
- rule resolution
- narration
- state update
- hard chapter end / switch trigger

---

## 4. The campaign so far, in clean story order

## Chapter I — Damon: House of Quiet Lanterns
Damon answered a secret summons, met allied watchers, learned his exile was shaped by a hidden faction called the **Veiled Throne**, fought a Hollow-bound sea entity, and gained the **Anchor Shard**, which became his first major occult relic and his first hard link to Black Tide.

## Chapter II — Elira: The Gilded Vice
Elira, a runaway wood-elf aristocrat turned gambler-thief, won heavily at **The Gilded Vice**, drew the attention of **Lord Saervan**, gained a **Black Tide Courtesy Token**, and stole Saervan’s **dark-stone ring**. This chapter matters a lot because those “vice” items now appear tied to the western custody system.

## Chapter III — Damon: Tide Chapel / Sanctum / Watchhouse
Damon opened a blood-keyed sanctum, encountered the corrupted **Lady Merrow Vale**, escaped with a **Sealed Bronze Casket**, and later opened it to receive:
- a **Letter of the High Empress**
- a **Hidden Imperial Succession Signet**
- a **Sealed Silver-Black Vial**

This is the chapter where Damon learns he may be the rightful continuation of the **First Tide Crown**, and that **Archon Malrec** is central to the conspiracy.

## Chapter IV — Elira and Damon on the western cliffs
Elira followed the stolen ring west, crossed paths with Damon and Kest, and escaped after social tension, bluffing, and misdirection. Damon let her go, marking her as a future problem rather than an immediate target.

## Chapter IV / V — Damon: Saint Vaelor arc
The campaign handoff establishes Saint Vaelor as the next major canon branch: Damon and Kest attacked the storm-stairs intruders, entered deeper, encountered **Brother Carrow**, learned Malrec was buried rather than safely dead, and used the Anchor Shard against lesser bound systems while pursuing the renewal chamber. The shard can interfere with lesser bound things and hidden prayer-lines, but should not be used directly on Malrec’s prison.

---

## 5. Live continuation after the handoff, which is now the true current state

This part is **current active canon from our continuation**, and this is the part you most need to migrate.

At Saint Vaelor, Damon:

- reached the renewal chamber
- declared authority by **blood and signet**
- proved he is a **real concealed claimant**
- learned Malrec had **deliberately severed the witness chain**
- opened the **silver-black vial**, which contained a bound witness-memory
- witnessed proof that the **High Empress formally recorded Damon** as the concealed continuation under the First Tide inheritance
- learned **Malrec originally witnessed that truth**, then later betrayed it
- completed the **claimant imprint**, causing Saint Vaelor to recognize Damon as lawful claimant
- unlocked the **Lower Witness Vault**
- destroyed a hostile registry remnant tied to Malrec’s sabotage
- recovered **Malrec’s bronze tablet**
- used the tablet, his claimant mark, and the Veiled Throne packet to identify the **Western Node**

That Western Node is now confirmed to be in:

- **Sablewake**
- under the host house / front location **The Gilded Vice**
- inside a **private courtesy-custody system**
- requiring a **courtesy mark** or a loud risky **claimant override**

This is the current story spine:
**Saint Vaelor proved Damon. Sablewake is where he may repair the broken succession.**

---

## 6. The actual plot, simplified

Malrec did not simply hide Damon’s claim.

He **split the proof**.

- Saint Vaelor = proof chamber / claimant verification
- the west = repair chamber / displaced witness / non-royal custody path

The bronze tablet explicitly states Damon must never be allowed to reach the **Western Node**, because reaching it could repair the broken succession **without central registry compliance**. That means the western route bypasses the normal court-controlled path.

So the main plot is now:

- Damon is a buried rightful heir
- Malrec sabotaged the old system to delay and control that truth
- the remaining repair path lies in a private western harbor network
- Elira’s earlier story may connect because she already touched courtesy markers and Saervan’s ring at The Gilded Vice

That last point is a strong story pattern, but should still be treated carefully in implementation until formally crossed in-game.

---

## 7. The two protagonist rails

## Damon rail
Cold, strategic, exiled heir. His arc is about:
- succession
- bloodline authority
- old law
- faction betrayal
- occult legitimacy
- the First Tide Crown

His speech is controlled and sharp. He can become darker, but not sloppy. This is hard-coded in the campaign rules.

## Elira rail
Elegant, sly, impulsive runaway rogue. Her arc is about:
- social danger
- freedom vs capture
- charm, theft, glamour, instinct
- Black Tide adjacency
- gambling / private houses / seductive political underworld

Her scenes should feel looser, more improvisational, and more socially volatile than Damon’s.

These two rails should stay separate for a while in code. Do **not** merge them too early just because the plot smells related.

---

## 8. Current playable state at migration point

## Damon
Current live state for migration:
- HP: **6/12**
- AC: **12**
- severe but functional
- claimant verified
- Saint Vaelor keyed to him
- Western Node located
- currently moving away from Saint Vaelor with Kest and Carrow

Important statuses currently active in live canon:
- Brine Scald stabilized
- Minor Hollow Echo
- Blood Read
- Tide-Marked (Clear)
- Witness-Seared
- Unlawful Substitution Recorded
- Claimant Imprint Complete
- Claim Contested
- Registry-Scored (contained)

For MVP code, some of these can be simplified into:
- wound tags
- occult tags
- claimant tags
- contamination / legal-mark tags

## Kest
- active companion
- archer / scout
- suspicious, blunt, competent
- often provides tactical common sense and dry commentary
- unhurt in the current live state

## Brother Carrow
- custodian / liturgical guide
- knows enough ritual law to matter
- injured and trust-damaged
- useful, but not safe

## Elira
From the campaign bible:
- HP: **9/10**
- AC: **13**
- DEX/CHA rogue-social build
- has:
  - Black Tide Courtesy Token
  - Dark-Stone Ring stolen from Saervan
  - gambling winnings and light travel kit

---

## 9. Key items and what they do in the game

These matter a lot. They should be coded as structured objects with explicit logic.

## Damon items
From canon:
- Longsword
- dark noble coat/cloak
- travel gear
- Veiled Throne packet
- Anchor Shard
- Sealed Bronze Casket
- Letter of the High Empress
- Hidden Imperial Succession Signet
- Sealed Silver-Black Vial

Live continuation updates:
- the **Silver-Black Vial has been consumed**
- the **Anchor Shard still exists**, but its stored cistern echo has been spent
- Damon now also has **Malrec’s bronze tablet**

## Item logic that should be coded
### Anchor Shard
A command-fragment from a Hollow-binding. Canon says it can:
- trace corruption
- expose false prayer-lines
- interfere with lesser bound things / corrupted command structures
- store limited occult echoes
- should not casually dominate major entities like Malrec

This should be coded with:
- charges or stored echo slots
- stress / backlash cost
- entity-size restrictions
- environmental interactions

### Succession Signet
Blood-keyed to Damon. It:
- proves blood authority
- opens claimant structures
- activates old witness protocols
- pairs with claimant systems

This should be a key item with:
- access gating
- ritual trigger interactions
- faction recognition flags

### Veiled Throne packet
Not just lore text. It contains:
- coded letters
- payment routes
- shipping exemptions
- Black Tide references
- custody clues
- route markers

This should function as:
- clue bundle
- unlockable cross-reference source
- investigation substrate

### Malrec bronze tablet
Live continuation item. It:
- reveals the Western Node
- confirms secondary witness displacement
- ties western custody to non-royal courtesy systems
- is one of the central bridge items into the next act

### Elira items
- Black Tide Courtesy Token
- Dark-Stone Ring
These are perfect examples of small items with huge plot leverage. They should be coded as items that can later unlock access, recognition, or route logic.

---

## 10. Factions / power groups you need in the build

At minimum, build these as game entities:

- **Iverian Empire**
- **House Reaveborne**
- **Veiled Throne**
- **Black Tide**
- **Saint Vaelor / old tide-law systems**
- **Sylvan Courts of Elesthar**
- **private western courtesy-custody network**
- optionally later: mage schools and regional powers

Each faction should have:
- attitude toward Damon
- attitude toward Elira
- knowledge flags
- active interests
- hidden agendas
- triggered reactions based on player discoveries

---

## 11. NPCs you need in the initial database

Minimum important NPCs:

- **Damon Reaveborne**
- **Elira Thorne**
- **Kest**
- **Brother Carrow**
- **Sister Ilyne Varrow**
- **Lady Merrow Vale**
- **Archon Malrec**
- **Lord Saervan**
- **Princess Seralyth Reaveborne**
- **Mara Veys**
- **Brannock Hale**

Each NPC record should include:
- role
- allegiance
- trust / hostility value
- alive / dead / sealed / uncertain state
- what they know
- what they think they know
- what they want
- tags like `ritual_authority`, `black_tide_adjacent`, `witness`, `noble`, `rogue`, etc.

---

## 12. How the game is built mechanically

This is the most important design principle:

## Do not let the LLM be the rules engine

The campaign rules explicitly require:
- visible D20 rolls
- HP
- AC
- saving throws
- statuses
- wounds
- inventory
- progression
- fair DCs
- consequences that persist

So the right architecture is:

## Code handles
- state
- dice
- checks
- combat turns
- damage
- healing
- inventory changes
- item logic
- NPC flags
- chapter transitions
- faction reactions
- save/load

## LLM handles
- narration
- dialogue
- flavor
- scene description
- interpreting flexible player intent into structured action candidates
- suggesting options

That split is the whole project. Otherwise the model will become a goth improv goblin with a fake memory palace.

---

## 13. Recommended data model

You want at least these top-level objects:

```json
{
  "game": {},
  "world": {},
  "player_party": {},
  "characters": {},
  "npcs": {},
  "factions": {},
  "locations": {},
  "items": {},
  "quests": {},
  "chapters": {},
  "scene": {},
  "combat": {},
  "flags": {},
  "logs": {}
}
```

### Important entity examples

## Character
```json
{
  "id": "damon",
  "name": "Damon Reaveborne",
  "hp": 6,
  "max_hp": 12,
  "ac": 12,
  "stats": {
    "str": 0,
    "dex": 0,
    "con": 0,
    "int": 0,
    "wis": 0,
    "cha": 0
  },
  "statuses": [
    "tide_marked_clear",
    "witness_seared",
    "claimant_imprint_complete"
  ],
  "inventory": [
    "anchor_shard",
    "succession_signet",
    "veiled_throne_packet",
    "malrec_tablet"
  ],
  "relationship_ids": ["kest", "carrow"],
  "flags": {
    "is_claimant_verified": true,
    "saint_vaelor_keyed": true
  }
}
```

## Item
```json
{
  "id": "anchor_shard",
  "type": "relic",
  "owner": "damon",
  "tags": ["hollow", "command_fragment", "dangerous"],
  "properties": {
    "stored_echo_slots": 1,
    "stored_echo_current": 0,
    "can_trace_corruption": true,
    "can_expose_false_prayer_lines": true
  },
  "costs": {
    "backlash_risk": "high"
  }
}
```

## Scene
```json
{
  "id": "ridge_below_saint_vaelor",
  "chapter_id": "damon_chapter_5",
  "pov": "damon",
  "location": "saint_vaelor_outer_ridge",
  "goal": "locate_western_node",
  "resolved": true,
  "unlocked_next": ["travel_to_sablewake"]
}
```

---

## 14. Best game loop

Use a tight loop like this:

1. Load current scene + world state  
2. Player enters action or chooses option  
3. Parser converts input into `intent`
4. Code determines:
   - possible check
   - DC
   - combat/state implications
   - item/faction triggers
5. Roll in code
6. Update state in code
7. Send structured result + state summary to LLM
8. LLM returns:
   - narration
   - NPC lines
   - 2–5 suggested actions
9. Save updated state

That is the cleanest version.

---

## 15. Recommended MVP scope

For a first build, do **not** try to build the entire campaign at once.

Build:

## MVP slice
- single-player
- text-only
- Damon-only first
- one intro branch
- one dungeon/ruin branch
- one travel/investigation branch
- one living-city infiltration branch

A great MVP would be:

### Act 1
- Quiet Lanterns
- sea entity fight
- obtain Anchor Shard

### Act 2
- Tide Chapel / casket / claimant reveal

### Act 3
- Saint Vaelor lite version
- claimant proof
- discover Western Node

### Act 4
- Sablewake / Gilded Vice infiltration

That is enough to prove the whole system.

Then add Elira as a second campaign rail after the engine works.

---

## 16. What the LLM prompt should know

Your system prompt for narration should preserve:

- dark political horror fantasy
- no retcons
- chapter-based POV
- visible D20 stakes
- NPCs remember
- item logic matters
- Damon and Elira have distinct voices
- world is elegant, dangerous, ancient, wet, haunted, legalistic, coastal

These are directly rooted in the rules doc and campaign bible.

---

## 17. What to transfer into the new project immediately

You should migrate these as your starter assets:

## Canon docs
- campaign bible
- DnD rules doc

## Structured data to create
- `characters.json`
- `npcs.json`
- `items.json`
- `factions.json`
- `locations.json`
- `chapter_log.json`
- `quest_flags.json`
- `current_save.json`

## Initial quest flags
At minimum:

```json
{
  "damon_exiled": true,
  "anchor_shard_obtained": true,
  "high_empress_letter_read": true,
  "claimant_verified_at_saint_vaelor": true,
  "malrec_betrayal_confirmed": true,
  "western_node_located": true,
  "western_node_location": "sablewake_gilded_vice",
  "western_node_requires_courtesy_mark": true
}
```

---

## 18. The single cleanest current objective

This is the next act objective:

**Reach Sablewake, acquire or fake a courtesy mark, enter the lower access beneath The Gilded Vice, and reach the Western Node before hostile factions lock it down.**

That is the game’s next main quest.

---

## 19. My blunt recommendation for the build

Build this in phases:

### Phase 1
- terminal or very simple web UI
- JSON saves
- hard-coded rule engine
- one POV
- one chapter flow

### Phase 2
- richer item logic
- faction memory
- city infiltration
- second POV rail

### Phase 3
- chapter switching system
- longer campaign persistence
- dynamic clue cross-referencing
- more procedural scene generation

---

## 20. One-line migration summary

**Vaelrune is a chapter-based, consequence-heavy, text RPG where coded systems handle state and dice, while the LLM handles tone, narration, and dialogue; the current main arc is Damon’s verified claimant path from Saint Vaelor to the Western Node beneath The Gilded Vice in Sablewake.**
