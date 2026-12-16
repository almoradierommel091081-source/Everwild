# Everwild — Game Design Document

**Status:** Draft v0.7
**Platform:** Android and iOS
**Document owner:** Everwild team
**Last updated:** December 15, 2026

> **How to read this document**
> This is an early design draft. It describes the direction of the game, not final rules.
> Items marked **[ASSUMPTION]** are reasonable guesses that still need approval.
> Items marked **[IDEA — NEEDS APPROVAL]** are proposals that the team has not agreed on yet.
> Cindrel (Section 12.1) is the first approved creature design. The other 17 creature profiles in Section 12 are design recommendations that need approval. Story details are **not final**. The team must approve designs before art or writing starts.
> All creature names, species, and abilities outside Cindrel's approved design are recommendations, not approved canon.
> See Section 21 for the version history.

---

## 1. Game Overview

Everwild is an original 3D creature-collecting fantasy RPG for Android and iOS.
The player explores one enormous fantasy continent from a third-person camera.
The continent is **one seamless open world**. The player moves between natural environments in one continuous land, without region-selection screens.
The player discovers creatures, earns their trust, and builds a small team. Everwild uses the **Hybrid Bonding and Recruitment System** for creature collection. See Section 9.
Creatures help the player explore, solve environmental puzzles, fight enemies, and restore damaged parts of the world.

Creatures belong to **six elements**: **Ember, Tide, Bloom, Terra, Zephyr, and Aether**. The first release has 18 original creatures: 15 single-element creatures and 3 dual-element creatures. See Section 11 and Section 12. All 18 first-release creatures now have complete design profiles in Section 12. Cindrel is the first approved design. See Section 12.1.

The full continent is the long-term goal. The first playable version covers one region of it. See Section 18.

A mysterious event called the **Great Withering** has disrupted the natural balance of the continent.
The player becomes a **guardian** who helps the world recover.

**Core pillars**

1. **Explore:** One seamless open continent that rewards curiosity.
2. **Collect:** Creatures that are worth finding. Earn their trust through bonding and special recruitment.
3. **Cooperate:** Creatures help with movement and puzzles, not only with battle.
4. **Restore:** Progress is visible in the world. Fixing a place makes it look and feel better.
5. **Grow:** Simple, clear progression for both the guardian and the creatures.

---

## 2. Target Platforms

| Item | Plan |
|---|---|
| Primary platforms | Android and iOS |
| Device types | Phones first. Tablets supported. **[ASSUMPTION]** |
| Controls | Touch screen. Gamepad support is optional and not planned for the first release. **[IDEA — NEEDS APPROVAL]** |
| Orientation | Landscape. **[ASSUMPTION]** |
| Network | No internet connection needed to play. **[ASSUMPTION]** |
| Technology | Game engine and tools are not chosen yet. **[IDEA — NEEDS APPROVAL]** |

**Platform goals**

- The game must run well on mid-range phones, not only on high-end devices. **[ASSUMPTION]**
- Loading times should be short.
- Travel between natural environments should feel seamless, without separate region-selection screens. It must stay realistic for Android and iOS performance. See Section 8.
- The game should work offline after download.
- The first release has no online account requirement.

---

## 3. Genre

Everwild is a **3D creature-collecting fantasy RPG** with exploration and light puzzle solving.

- **Creature collecting:** Discover, bond with, and recruit creatures. See Section 9.
- **Real-time combat:** The player fights directly in the world with a companion creature. See Section 13.
- **Elemental creatures:** Six elements with situational interactions in combat, exploration, and world restoration, not a rigid weakness chart. See Section 11.
- **Exploration-adventure:** Movement, discovery, and environmental puzzles.
- **RPG progression:** Levels, abilities, and upgrades for the guardian and creatures.

---

## 4. Core Vision

> **Help a wounded world come back to life with the creatures you find.**

Everwild should feel calm, curious, and hopeful.
The world is not a war zone. It is a place that lost its balance, and the player is part of its recovery.

**Design goals**

- **Curiosity over pressure.** Players explore because they want to see what is over the next hill.
- **Creatures are partners.** Every creature should have a reason to exist beyond battle.
- **Visible progress.** Restoring a place should change how it looks and how it plays.
- **Simple to learn, clear to master.** A new player should understand the controls in the first few minutes.
- **Friendly mobile sessions.** A player should be able to make useful progress in a short session. **[ASSUMPTION]**

**Design rules**

- No timers or energy systems that stop play. **[IDEA — NEEDS APPROVAL]**
- No paid items that give a competitive advantage.
- The first release is a complete single-player game, not a live service.

---

## 5. Target Audience

**Primary audience**

- Players aged 10 and above who like creature-collecting games, cozy exploration, and fantasy worlds.
- Players who want a shorter, mobile-friendly RPG.

**Secondary audience**

- RPG fans who enjoy collecting, team building, and world restoration.
- Parents and guardians who look for fantasy games with mild, stylized combat. **[ASSUMPTION]**

**Age rating goal**

- PEGI 7 / ESRB E10+ or lower. **[IDEA — NEEDS APPROVAL]** Final rating depends on the content review.

**Player needs we must meet**

- Clear goals at all times.
- Short, readable text.
- Good touch controls.
- A story that is easy to follow.

---

## 6. Camera and Controls

### 6.1 Camera

- **Third-person camera** behind and slightly above the player character.
- The player can rotate the camera with a drag on the right side of the screen. **[ASSUMPTION]**
- The camera follows the player smoothly.
- The camera must not pass through walls or terrain. It moves closer when blocked. **[ASSUMPTION]**
- The camera can be re-centered with a button. **[ASSUMPTION]**

### 6.2 Controls (Touch Screen)

These are the starting proposals. They need testing and approval. **[IDEA — NEEDS APPROVAL]**

| Action | Control |
|---|---|
| Move | Left virtual stick |
| Look / rotate camera | Drag on the right side of the screen |
| Interact / talk | Button near the player or item of interest |
| Call or switch creature | Creature button |
| Use creature ability | Ability button |
| Attack | Attack button |
| Dodge | Dodge button **[IDEA — NEEDS APPROVAL]** |
| Open menu | Menu button |

**Control rules**

- Buttons should be easy to reach with the thumbs.
- The player can change button size and position in the settings. **[IDEA — NEEDS APPROVAL]**
- Controls must be simple. Avoid too many buttons on screen at once.
- Combat controls must work well on touchscreens. See Section 13.
- A short guided tutorial teaches movement, camera, and the first creature.

---

## 7. Core Gameplay Loop

**Short loop (1–3 minutes)**

1. Explore the area.
2. Find a creature, a puzzle, or an obstacle.
3. Use a creature ability to solve the problem, or interact with the creature.
4. Earn a reward: a new companion, a resource, or experience.
5. Move on.

**Medium loop (20–40 minutes)**

1. Follow a quest or explore a new part of the first playable region.
2. Meet a new creature and learn about its personality and preferences.
3. Improve the team and the guardian.
4. Restore a part of the region.
5. See the world change for the better.

**Long loop (the first release)**

1. Explore the whole first playable region of the continent.
2. Collect the 18 creatures in the first release.
3. Finish the short questline.
4. Restore the region and prepare the path to the next part of the continent.

The first release does not include the whole continent. The rest of the continent is the long-term future of the game. See Section 18 and Section 19.

---

## 8. Exploration

Exploration is the main activity of Everwild.

**World structure — DECIDED: one seamless open world**

Everwild takes place on **one enormous fantasy continent**. The continent is **one seamless open world**. This decision replaces the earlier proposal of several connected zones.

- The continent is one continuous explorable land.
- The player can travel between different natural environments without separate region-selection screens.
- Possible environments include forests, mountains, rivers, valleys, and other fantasy biomes. The final list of biomes is not approved yet. **[IDEA — NEEDS APPROVAL]**
- The first playable version includes only **one region** of the continent. See Section 18. The full continent is the long-term goal, not a first-release promise.
- The size of the full continent and the size of the first playable region are not set yet. **[IDEA — NEEDS APPROVAL]**

**World design**

- **Integrated exploration.** Creatures, quests, discoveries, environmental puzzles, and combat all happen in the world. The player finds them while moving through the open world. They are not only in separate menus or separate levels.
- **Abilities shape discovery.** Creature abilities help the player interact with the world and find new places, paths, and creatures.
- **Creatures are discovered, not only collected.** The player finds creatures in the open world, interacts with them, learns their preferences, and earns their trust. Bonding and Special Recruitment are tied to exploration. See Section 9.
- **Open does not mean lost.** Use landmarks, paths, and light to guide the player. The first playable region must be easy to read.
- **Elements in the world.** All six elements have useful applications in exploration, combat, and world restoration. Elemental creature abilities help the player interact with the world and find new places. See Section 11. Creature exploration abilities use a small set of reusable interaction types. See Section 12 for each creature and Section 12.21 for world restoration roles.
- **Visible recovery.** Restoring a place should change how it looks and how it plays. See Section 14.

**Exploration goals**

- Make the player want to look around the next corner.
- Give the player clear landmarks so they do not get lost.
- Make travel between environments feel like one journey, not a set of separate levels.
- Reward players who return to old places with new creatures or abilities.
- Use creature abilities to unlock new paths. This is "ability gating". A simple example is a creature that can clear a blocked path.
- Encourage meaningful interaction with creatures, not only collection.
- Let every element help the player explore and restore the world.

**Exploration rules**

- The first playable region must be easy to read. Use landmarks, paths, and light to guide the player.
- The player travels between environments in one continuous world. Do not add region-selection screens.
- Players can return to earlier areas. No area is locked forever. **[IDEA — NEEDS APPROVAL]**
- Fast travel points may keep travel short in the large open world. **[IDEA — NEEDS APPROVAL]**
- The map shows discovered areas and points of interest. **[ASSUMPTION]**
- Collection side activities (for example, finding hidden items) are optional. **[IDEA — NEEDS APPROVAL]**

**Technical considerations — under investigation, not final [IDEA — NEEDS APPROVAL]**

Seamless travel on Android and iOS is a technical challenge. The team will investigate these approaches. None of them is a final implementation yet.

- **Background loading:** load parts of the world while the player moves, so travel does not stop for loading screens.
- **World streaming:** load and unload pieces of the world around the player as needed.
- **Level-of-detail systems:** show simpler versions of objects that are far from the camera. This saves performance on phones.
- **Mobile optimization:** keep memory use, file size, battery use, and frame rate within the limits of mid-range phones.

The team must test the chosen approach on real Android and iOS devices before it is approved. The aim is seamless travel that stays realistic for mobile performance. If an approach is too heavy for phones, the design must change. **[ASSUMPTION]**

**Open questions**

- How large is the full continent? The target must be set by the team. **[IDEA — NEEDS APPROVAL]**
- How large is the first playable region? The target must be set by the team. **[IDEA — NEEDS APPROVAL]**
- Which environments (biomes) appear in the first playable region? **[IDEA — NEEDS APPROVAL]**
- Which technical approach will the team use for seamless travel? **[IDEA — NEEDS APPROVAL]**

---

## 9. Creature Collection

The player finds and collects creatures across the continent.
Each creature should be memorable, useful, and linked to a place in the world.

**Acquisition system — DECIDED: Hybrid Bonding and Recruitment System**

Everwild uses two complementary creature-acquisition approaches. This decision replaces the earlier catching proposal (weaken a creature, then use a catching tool). A catching tool is no longer part of the design.

1. **Bonding and Friendship:** Players discover creatures during exploration, interact with them, learn their preferences, help them, and gradually earn their trust until they willingly become companions.
2. **Special Recruitment:** Certain creatures require unique encounters, quests, challenges, or special conditions before they agree to join the player.

**Design principles (approved)**

- Creatures should feel like living beings with individual behaviors and personalities.
- Different creatures may have different recruitment requirements.
- Collection should encourage exploration, meaningful interaction, and discovery.
- Avoid repetitive, identical recruitment tasks for every creature.

**Collection goals**

- 18 original creatures in the first region. See Section 12.
- Every creature has a clear appearance, a personality, a role, and at least one useful ability.
- The player should want to collect a creature because of who it is and what it can do, not only because of its look.
- Bonding and recruitment should be clear, fair, and easy to understand.

**Bonding and Friendship — open details [IDEA — NEEDS APPROVAL]**

The approved flow is: find a creature, interact with it, learn its preferences, help it, and earn its trust. The following details are not approved yet.

- How the player learns a creature's preferences.
- What kinds of interaction and help are possible.
- How the game tracks bonding progress. It could use steps, levels, or another method. No bonding levels are set yet.
- How long bonding takes for each creature.
- How the player sees trust or progress while bonding.
- Whether a creature can refuse or leave during bonding.

**Special Recruitment — open details [IDEA — NEEDS APPROVAL]**

- Which of the 18 creatures use Special Recruitment, and which use Bonding and Friendship. Some creatures may use both. The split is not set yet.
- The unique encounters, quests, challenges, and special conditions for each creature.
- How the player learns what a creature needs.

All 18 creatures now have a documented bonding and recruitment concept in Section 12. Cindrel uses Bonding and Friendship with a short curiosity-based encounter (Section 12.1). Glyphix, Vastrel, Thermira, Miraine, and Cairngrove use Special Recruitment. Most other creatures use Bonding and Friendship. All concepts are recommendations that need approval.

These example ideas are for discussion only. They are **not final**:

- A creature that needs help with a specific environmental puzzle. **[IDEA — NEEDS APPROVAL]**
- A creature tied to restoring a place in the world. **[IDEA — NEEDS APPROVAL]**
- A creature connected to the short questline. **[IDEA — NEEDS APPROVAL]**

**Collection rules**

- Both approaches are used in the first release. Creatures are not all acquired in the same way.
- Creatures live in places that make sense. For example, a creature linked to water lives near water.
- Creature behaviors and personalities must be visible to the player during exploration. How they are shown is open. **[IDEA — NEEDS APPROVAL]**
- One companion creature fights alongside the guardian in combat. See Section 13.
- The player can also keep other creatures. The total team size is not set yet. **[IDEA — NEEDS APPROVAL]**
- Collected creatures are recorded in a creature journal. The journal shows basic facts, what the player has learned about the creature, and where it was found. **[ASSUMPTION]**
- Some creatures need a specific ability to reach. This links collection to exploration.
- Every creature has an element identity. Most creatures have one primary element. A small minority have two elements. See Section 11 and Section 12.

**Creature roster**

The first-release roster is defined in Section 12: 18 original creatures, made of 15 single-element creatures and 3 dual-element creatures.

- **Single-element creatures (15):** Ember 3, Tide 3, Bloom 3, Terra 2, Zephyr 2, and Aether 2.
- **Dual-element creatures (3):** Ember + Zephyr, Tide + Aether, and Bloom + Terra.

Cindrel is the first approved creature design (Section 12.1). The other 17 creatures now have complete design profiles in Section 12 as recommendations that need approval. See Section 12.23 for open roster details.

**Collection rules to avoid in the first release**

- No breeding.
- No trading.
- No multiplayer collection features.

---

## 10. Creature Abilities

Creature abilities are the heart of Everwild.
Every creature should have **meaningful abilities**. Each ability should help the player do at least one of these four things:

| Ability type | What it does | Example of the idea (not final) |
|---|---|---|
| Explore | Changes how the player moves or reaches places | Cross a gap, climb, move faster, see far away |
| Puzzle | Changes the environment | Clear a blockage, light a dark place, move an object |
| Fight | Helps in battle | Attack, defend, weaken, or support |
| Restore | Repairs part of the world | Help a sick plant or a broken place recover |

**Ability rules**

- One creature should not be able to do everything. Each creature has a clear purpose.
- Abilities must be easy to understand from the button and the effect.
- Abilities used in the world should have a short cooldown or a clear limit. **[ASSUMPTION]**
- Restoring the world should use creature abilities, not only quest items. **[IDEA — NEEDS APPROVAL]**
- The team must make sure the player cannot get stuck. There must always be another way to solve a problem. **[ASSUMPTION]**
- In real-time combat, the player activates creature abilities during the fight. See Section 13.
- Every creature must have a distinct combat role and combat abilities. All 18 creatures now have a documented combat role and signature ability in Section 12. Cindrel's are approved; the other 17 are recommendations that need approval. **[IDEA — NEEDS APPROVAL]**
- Every element should have useful applications in combat, exploration, and world restoration. See Section 11.
- Abilities should show the creature's element in how they look and work. How this is shown is open. **[IDEA — NEEDS APPROVAL]**

**First documented creature ability set — Cindrel [APPROVED]**

- **Ember Dash:** Cindrel's signature combat ability. It dashes toward an enemy and leaves a short-lived trail of glowing embers. See Section 12.1 and Section 13.
- **Ignite:** Cindrel's exploration ability. It lights designated compatible objects such as unlit torches, campfires, and Ember-powered mechanisms. See Section 12.1.

All 18 creatures now have a documented ability set in Section 12.

Numerical values for these abilities are not set. They need combat-system and implementation testing. **[IDEA — NEEDS APPROVAL]**

---

## 11. Elemental System

**Six elements — DECIDED**

The first release has six elements: **Ember, Tide, Bloom, Terra, Zephyr, and Aether**.

**Elemental interactions — DECIDED: situational, not a rigid chart**

- Combat uses **situational elemental interactions**, not a rigid elemental weakness chart.
- Elemental effectiveness depends on three things:
  - the individual abilities used,
  - the enemy's behavior,
  - and the environmental circumstances.
- The player should think about the fight in front of them, not memorize a fixed table.
- The exact rules for how abilities, enemy behavior, and environment combine are not set yet. **[IDEA — NEEDS APPROVAL]**
- How the game shows an elemental interaction to the player is not set yet. **[IDEA — NEEDS APPROVAL]**

**All elements in all three areas — DECIDED**

All elements should have useful applications in combat, exploration, and world restoration.

| Area | Requirement |
|---|---|
| Combat | Every element has useful combat abilities. Effectiveness is situational. |
| Exploration | Every element helps the player interact with and discover the world. |
| World restoration | Every element has a role in restoring parts of the world. |

- All six elements now have documented exploration and restoration applications in Section 12 and Section 12.21. The exact rules and object lists are still open. **[IDEA — NEEDS APPROVAL]**
- Ember examples: Cindrel's Ignite (Section 12.1) and Magmarrow's Stoke (Section 12.2).
- Whether enemies also use the six elements is not decided. **[IDEA — NEEDS APPROVAL]**

**Creature Element Identities — DECIDED**

- Most creatures have one primary element.
- Only a small minority have two elements. In the first release, 3 of the 18 creatures are dual-element. See Section 12.
- The three dual-element combinations in the first release are Ember + Zephyr, Tide + Aether, and Bloom + Terra. Each combination now has one designed creature: Thermira (Section 12.16), Miraine (Section 12.17), and Cairngrove (Section 12.18).
- Dual-element creatures have a primary element and a secondary element.
- Dual-element creatures should provide distinctive interactions. They are **not** automatically more powerful than single-element creatures.
- Single-element creatures must remain valuable and viable.

**Open element details [IDEA — NEEDS APPROVAL]**

- How a primary element and a secondary element differ in gameplay.
- How a creature's element is shown on the creature and in the journal.
- The names, icons, and colors used to show each element in the game.

---

## 12. Creature Roster

**First-release roster — DECIDED**

| Item | Decision |
|---|---|
| Target roster | 18 original creatures |
| Single-element creatures | 15 |
| Dual-element creatures | 3 exceptional creatures |
| Elements | Ember, Tide, Bloom, Terra, Zephyr, and Aether |

**Single-element distribution — DECIDED**

| Element | Number |
|---|---:|
| Ember | 3 |
| Tide | 3 |
| Bloom | 3 |
| Terra | 2 |
| Zephyr | 2 |
| Aether | 2 |
| Total | 15 |

**Dual-element combinations — DECIDED**

There are three planned dual-element creatures:

1. Ember + Zephyr
2. Tide + Aether
3. Bloom + Terra

These combinations are approved as the distribution plan. Each one now has a design recommendation: Thermira (Section 12.16), Miraine (Section 12.17), and Cairngrove (Section 12.18). Their names, species, personalities, abilities, and recruitment conditions are recommendations that need approval.

**Master roster — all 18 first-release creatures [design status]**

Cindrel (01) is approved. Creatures 02–18 are design recommendations that need team approval. Every creature occupies exactly one roster slot.

| # | Name | Element | Class | Species concept | Body type | Size | Combat role | Signature ability | Exploration identity | Rarity |
|---|---|---|---|---|---|---|---|---|---|---|
| 01 | Cindrel | Ember | Single | Fox-like fantasy creature | Quadruped | Medium-small | Agile attacker | Ember Dash | Ignite | Common |
| 02 | Magmarrow | Ember | Single | Kiln-shelled tortoise | Heavy quadruped | Large | Defender / area blocker | Hearth Bulwark | Stoke | Uncommon |
| 03 | Brasque | Ember | Single | Ember scarab | Six-legged insect | Small | Support / controller | Lumen Burst | Melt Seal | Common |
| 04 | Rillen | Tide | Single | Fin-frilled river otter | Semi-aquatic quadruped | Small-medium | Healer / support | Cleansing Spring | Channel | Common |
| 05 | Nerith | Tide | Single | Tide jellyfish | Floating aquatic | Medium | Controller | Undertow | Tide Lift | Uncommon |
| 06 | Brinetail | Tide | Single | Finned river gecko | Semi-aquatic quadruped | Medium | Agile ranged attacker | Razor Ripple | Spout | Uncommon |
| 07 | Spriggle | Bloom | Single | Seed sprite | Small bipedal hopper | Small | Healer | Bloomburst | Sprout | Common |
| 08 | Briarback | Bloom | Single | Bramble boar | Medium quadruped | Medium | Controller / trapper | Briar Patch | Grow Bridge | Uncommon |
| 09 | Dandelune | Bloom | Single | Dandelion seed spirit | Floating | Small | Support / controller | Lullaseed | Far Seed | Uncommon |
| 10 | Craggoth | Terra | Single | Granite knuckle-walker | Heavy knuckle-walker | Large | Defender | Stonewall | Shift Stone | Uncommon |
| 11 | Quarrix | Terra | Single | Crystal-backed badger | Medium quadruped | Medium | Heavy attacker | Slate Slam | Fracture | Common |
| 12 | Skirril | Zephyr | Single | Four-winged storm swift | Small flyer | Small | Mobility support | Gale Ring | Spin Gust | Common |
| 13 | Skywhisk | Zephyr | Single | Cloud manta | Floating flyer | Medium | Controller | Cyclone | Updraft | Uncommon |
| 14 | Glyphix | Aether | Single | Rune hare | Small hopping quadruped | Small | Support | Insight Mark | Read Glyph | Uncommon |
| 15 | Vastrel | Aether | Single | Sky whale | Large floating flyer | Large | Support / controller | Gravity Hush | Reveal Path | Rare |
| 16 | Thermira | Ember + Zephyr (primary Ember) | Dual | Sail-winged thermal glider | Gliding quadruped | Medium | Mobility / controller | Thermal Burst | Thermal Updraft | Rare |
| 17 | Miraine | Tide + Aether (primary Tide) | Dual | Mirror-crest river serpent | Serpentine semi-aquatic | Medium | Support / decoy | Mirror Veil | Reflect | Rare |
| 18 | Cairngrove | Terra + Bloom (primary Terra) | Dual | Root-and-stone guardian | Heavy quadruped | Large | Defender / controller | Root Rise | Rootway | Rare |

**Roster count check**

- **Single-element (15):** Ember 01–03 = 3; Tide 04–06 = 3; Bloom 07–09 = 3; Terra 10–11 = 2; Zephyr 12–13 = 2; Aether 14–15 = 2.
- **Dual-element (3):** 16 Ember + Zephyr; 17 Tide + Aether; 18 Bloom + Terra.
- **Total:** 18 creatures. All slots are filled. No additional first-release creatures exist outside these 18 slots.

**Roster design rules — DECIDED**

- Every creature has an element identity. Most creatures have one primary element. Only a small minority have two elements. See Section 11.
- Dual-element creatures are exceptional. They provide distinctive interactions, not automatically greater power.
- Single-element creatures must remain valuable and viable.
- Cindrel is the first approved creature design. See Section 12.1.
- The other 17 creature profiles (Section 12.2–12.18) are complete design recommendations. They are not approved canon until the team approves them.
- Every first-release creature must occupy exactly one of the 18 approved roster slots.
- No creature outside these 18 slots is part of the first release. See Section 19 for future possibilities.

### 12.1 Creature #01 — Cindrel [APPROVED DESIGN]

**Design status**

Cindrel is the first fully documented creature in Everwild. The core concept, appearance, personality traits, signature combat ability (Ember Dash), and exploration ability (Ignite) are approved. The behavior, bonding, recruitment, rarity, and animation details below are design recommendations that need team approval. Numerical balance values are not set and need combat-system testing. **[IDEA — NEEDS APPROVAL]**

| Field | Design |
|---|---|
| Name | Cindrel (approved) |
| Roster slot | Single-element Ember (1 of 3 Ember slots) |
| Element | Ember (single-element) |
| Species concept | Fox-like fantasy creature |
| Body type | Quadruped |
| Size | Medium-small |
| Combat role | Agile attacker |
| Personality | Playful, curious, brave, and loyal |
| Starter status | Not decided |

**Short introduction**

Cindrel is a bright, fox-like Ember creature with a living flame at the tip of its tail. It is curious about everything and loves to play. It bravely stands by its guardian once it has chosen a companion. It is an agile fighter and can light old torches and Ember mechanisms.

**Appearance — APPROVED**

- **Fur:** natural russet-orange fur with a soft, readable texture.
- **Tail:** a distinctive tail with a glowing flame at its tip.
- **Markings:** subtle glowing ember markings on selected areas, mainly the shoulders and legs.
- **Eyes:** warm, expressive eyes.
- **Silhouette:** a recognizable fox-like silhouette with pointed ears, a slim body, and the tail flame.
- **Build:** balanced medium-small proportions and natural, functional quadruped anatomy.
- **Living flame:** the tail flame and the markings must feel like natural parts of the creature, not decorative attachments.
- **Readability:** the markings must stay subtle enough that the fur, face, and silhouette remain clear.
- **Flame state:** the flame becomes brighter during combat and softer while resting.

**Avoid:**

- excessively large heads;
- overly childish proportions;
- fire covering the entire body;
- unnecessary armor, accessories, or decorative objects;
- a generic fox design that could be mistaken for an existing commercial creature.

**Personality and behavior — APPROVED TRAITS**

| Trait | Observable behavior | Production approach |
|---|---|---|
| Playful | Pounces at small embers, chases glowing pebbles, and bows its front body to invite play. | Reuses a small set of idle and play animations. |
| Curious | Investigates unfamiliar objects and places. It tilts its head, sniffs, and circles new things. | Simple interest triggers near objects and sounds. |
| Brave | Does not easily retreat from danger. It holds its ground and steps between the guardian and a threat. | Stance and warning poses. No new combat system. |
| Loyal | Shows more affection as its bond with the guardian grows. It stays close and greets the guardian with excitement. | Greeting and proximity behaviors tied to bonding progress. |

Loyalty is not given automatically at recruitment. At recruitment, Cindrel can be friendly and curious. Deep loyalty and affectionate behavior develop through bonding. See Section 9 and Section 14.

**Signature combat ability — Ember Dash [APPROVED CONCEPT]**

*Description*

Cindrel rapidly dashes toward an enemy and leaves a short-lived trail of glowing embers. Ember Dash is its defining combat move and shows its role as an agile attacker.

*Gameplay purpose*

- Close distance quickly.
- Start a fight, cross a short gap in combat, or reposition around an enemy.
- Reward timing and positioning, not only raw damage.

*Attack behavior*

- Cindrel makes one fast pass along the dash path.
- The dash damages each enemy it passes once per use.
- The dash does not stun-lock an enemy or cause lasting damage over time. **[IDEA — NEEDS APPROVAL]**
- Enemies can block, dodge, or punish a badly timed dash. See "Limitations and counterplay".

*Movement behavior*

- Ember Dash is a short, rapid dash over the ground.
- In combat, the player activates Ember Dash with the ability button. The recommended targeting rule is: dash toward the nearest enemy in front of Cindrel, or in the guardian's facing direction when no enemy is in front. **[IDEA — NEEDS APPROVAL]**
- Cindrel cannot dash through walls, cliffs, or other solid obstacles. It stops at the obstacle.
- Ember Dash is a short combat dash. It does not replace exploration movement or open new paths.
- After the dash, Cindrel returns to normal movement and moves back toward the guardian.

*Visual effects*

- A short trail of glowing embers marks the dash path. The trail fades quickly.
- Cindrel's tail flame flares brighter at the start and during the dash, then returns to its normal brightness.
- A short wind-up cue shows that the dash is about to start.
- Effects stay clear and light so they do not hide the guardian or the enemy on a phone screen.

*Animation requirements*

- Wind-up pose: Cindrel crouches and its flame flares.
- Dash pose: a stretched, fast forward run.
- Recovery pose: a short stop and turn back toward the guardian.
- Hit frame on the dash path.

*With the guardian's real-time combat*

- The guardian keeps direct control at all times. The player activates Ember Dash when it helps the fight.
- Cindrel returns to fighting alongside the guardian after the dash. The dash does not lock the guardian's movement.
- Ember is one factor in the fight. Situational elemental interactions still apply. See Section 11 and Section 13.

*Limitations and counterplay*

- The dash has a short range. It cannot cross the whole battlefield. **[ASSUMPTION]**
- The ability needs a cooldown. The exact cooldown is not set. **[IDEA — NEEDS APPROVAL]**
- Cindrel cannot use Ember Dash while it is recovering, staggered, or unable to act.
- Cindrel does not get full invulnerability during the dash. If the team adds a short evade window, it must stay small and readable. **[IDEA — NEEDS APPROVAL]**
- Enemies can block, shield, or sidestep the dash. A dash that ends next to a strong enemy leaves Cindrel open to a counterattack.
- Obstacles block the dash.
- The ability is a strong gap closer, not a method to win every fight.

*Balance values — not set*

Damage, cooldown, dash distance, dash speed, wind-up time, recovery time, and any evade window are not set. They need testing in the combat system. Do not treat them as final. **[IDEA — NEEDS APPROVAL]**

*Mobile readability*

- The ember trail is bright, short, and focused on one line.
- A clear sound cue starts the dash.
- The camera stays stable and does not shake heavily.
- The wind-up cue is visible enough for the player to read the action.

**Exploration ability — Ignite [APPROVED CONCEPT]**

*Description*

Cindrel uses its Ember energy to ignite designated compatible environmental objects. Examples are unlit torches, campfires, and specially designed Ember-powered mechanisms.

*How the player recognizes a compatible object*

- Compatible objects show a clear visual cue when Cindrel is the active companion and the player is close enough. For example: a soft ember shimmer, small ember motes, and an ignite icon.
- The cue uses a shape and an icon, not only color, so it stays clear for color-blind players. **[ASSUMPTION]**
- Objects that are not compatible show no cue. Ignite does nothing on them.

*How the player commands Cindrel*

- The player moves near a compatible object.
- A short prompt appears on the interact or ability button.
- The player presses the button. Cindrel moves to the object if it is near and has a clear path.
- Ignite works outside combat. Its use in combat is not planned for the first release. **[IDEA — NEEDS APPROVAL]**

*Cindrel animation*

- Cindrel hops or steps toward the object.
- It raises its tail and sends the tail flame or a small ember puff to the object, then hops back.
- The action is short and easy to read.

*Flame effect*

- The object lights with a warm, stylized flame and a small burst of ember particles.
- The effect is local to the object. It does not spread.
- A lit torch or campfire stays lit. A lit Ember mechanism activates.
- Lit objects should stay lit in the save file. **[ASSUMPTION]**

*Success feedback*

- The object lights.
- A clear sound plays.
- Cindrel makes a happy reaction, such as a tail flick and a small hop.
- A short visual confirmation shows that the interaction is complete. A large pop-up is not needed.

*Limitations and rules*

- Ignite works only on designated compatible objects. It is not a free fire system.
- It must not burn forests, towns, characters, enemies, or unrelated scenery.
- It does not use a fire-spread or physics simulation. Each object uses a simple lit or unlit state.
- Ignite cannot damage enemies.
- Objects that are wet, blocked, or damaged can reject Ignite with clear feedback. The exact rules are open. **[IDEA — NEEDS APPROVAL]**
- If an object is required for progress, the team must make sure there is another way to solve the problem or that Cindrel is available. The player must not get stuck. See Section 10.
- Some compatible objects may also support world restoration. For example, relighting an old Ember brazier in a damaged place. This uses the same Ignite interaction and adds no new system. **[IDEA — NEEDS APPROVAL]**

**Memorable visual identity — recommendation [IDEA — NEEDS APPROVAL]**

Cindrel's identity combines a clean fox-like silhouette with a living tail flame and small ember markings. The face and fur stay readable. The flame shows its mood and energy: soft at rest, bright in combat, and excited during play. The design avoids a generic fox look by tying the flame and markings to the creature's body and behavior.

**Idle behavior — recommendation [IDEA — NEEDS APPROVAL]**

- At rest, Cindrel sits with a soft tail flame and flicks its ears toward nearby sounds.
- It sometimes pounces at a small ember or a leaf.
- It tilts its head when it sees an unfamiliar object.
- The idle set uses a small number of short loops so several creatures can share the same production method.

**Movement and locomotion — recommendation [IDEA — NEEDS APPROVAL]**

- Cindrel moves with a light, springy trot and a quick run.
- It turns tightly and changes direction fast, which shows its agile nature.
- Its tail flame trails softly behind it when it runs.
- The tail flame grows brighter when it runs or dashes.

**Combat behavior — recommendation [IDEA — NEEDS APPROVAL]**

- Cindrel circles enemies and looks for a chance to strike.
- It uses Ember Dash to close gaps and to get out of trouble.
- It stays mobile and does not stand still for long.
- It stays near the guardian between attacks.

**Bonding interaction concept — recommendation [IDEA — NEEDS APPROVAL]**

Cindrel bonds through calm, playful interaction. The player can respond to its play signals in a few simple ways:

- **Play:** Cindrel bows to invite play. The player answers with a simple play interaction. Cindrel pounces at a small ember or rolls it back.
- **Curiosity:** Cindrel shows interest in a new object. The player can stay calm and let it investigate. Rushing or acting aggressively does not help.
- **Help:** Cindrel may need small help, such as a clear path or a lit object. Helping it raises its trust.
- **Presence:** Staying near Cindrel and exploring together slowly builds the bond.

Cindrel likes warmth, small glowing objects, and play. Loud or aggressive behavior slows the bond. The exact bonding method, bond levels, and progress display are still open. See Section 9 and Section 14.

**Recruitment encounter concept — recommendation [IDEA — NEEDS APPROVAL]**

Cindrel uses Bonding and Friendship, not Special Recruitment. Its first encounter uses a small, reusable "curiosity" framework that other creatures can also use.

1. **Discovery:** The player finds Cindrel playing with small embers near an unlit Ember brazier or torch in its natural habitat.
2. **First contact:** Cindrel is curious, not hostile. It bounds closer, darts back, and watches the player. It reacts to the player's movement and to nearby objects.
3. **Shared activity:** Cindrel wants to light the old brazier, but a simple obstacle blocks it, for example a fallen branch or loose debris. The player removes the obstacle with a normal interaction.
4. **Earned trust:** Cindrel lights the brazier itself with Ignite and reacts with joy. It then accepts the player and joins as a companion.

The encounter uses only existing interactions: movement, a simple object interaction, and the creature's own ability. It does not need a long quest chain or repeated button presses. After recruitment, loyalty still grows through bonding. It is not granted all at once. The exact steps and location are open. **[IDEA — NEEDS APPROVAL]**

**Rarity recommendation — recommendation [IDEA — NEEDS APPROVAL]**

Recommended rarity: **Common** (low rarity, easy to find in its habitat).

Reasoning: Cindrel is an approachable early Ember creature. Its combat role is simple to learn, its Ignite ability is straightforward, and its bonding loop is light. It works as a friendly first partner or an early team member. It is not a rare or exceptional creature. The recommended rarity framework is in Section 12.19. This recommendation needs approval. See Section 20.

**Animation requirements — recommendation [IDEA — NEEDS APPROVAL]**

A small set of animations covers exploration, combat, and bonding:

- idle loop with soft tail flame;
- curious or alert reaction (head tilt, ear turn);
- playful greeting;
- trot and run;
- Ember Dash: wind-up, dash, and recovery;
- Ignite: reach and light;
- light attack or pounce;
- hit reaction;
- rest or sleep with a soft flame;
- bonding or play reaction.

The exact count, length, rigging method, and mobile animation budget are open. See Section 16 and Section 20. **[IDEA — NEEDS APPROVAL]**

**Cindrel gameplay and world integration**

- **Combat:** an agile Ember attacker that closes distance with Ember Dash.
- **Exploration:** uses Ignite to light compatible objects and solve simple environmental interactions.
- **Bonding:** its playful, curious, and brave behavior, plus its earned loyalty, makes it feel like a living companion.

These three parts support each other. Its curiosity leads it to interesting objects, Ignite makes those objects useful, and Ember Dash gives it a clear role in real-time combat. Its personality is part of what the player sees in all three areas.

**Cindrel details that remain open [IDEA — NEEDS APPROVAL]**

- Approval of the behavior, bonding, recruitment, rarity, and animation recommendations in this section.
- Ember Dash numerical values: damage, cooldown, range, speed, wind-up, and recovery times. These need combat testing.
- Ember Dash targeting method, and whether Cindrel gets a short evade window or can be interrupted during the dash.
- Cindrel's basic attack set and other combat details beyond Ember Dash.
- Ignite implementation details: the list of compatible objects, prompt display, blocked or wet object rules, and how lit objects are saved.
- Bonding preferences, bond progress, and final recruitment conditions.
- Starter status for Cindrel. This is not decided.

### 12.2 Creature #02 — Magmarrow [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 02
- **Name:** Magmarrow
- **Element:** Ember (single-element)
- **Species concept:** Kiln-shelled tortoise
- **Body type:** Heavy quadruped
- **Size:** Large
- **Combat role:** Defender and area blocker
- **Recommended rarity:** Uncommon
- **Personality traits:** Steady, protective, patient, and blunt

**Appearance**

- **Colors:** Charcoal-brown hide with a warm clay-orange shell.
- **Features:** A domed shell like a weathered clay kiln, with glowing vent slits along the rim.
- **Face:** Small amber eyes under a heavy brow; calm and slow to react.
- **Silhouette:** Low, wide, and solid, with pillar-like legs and a heavy dome.
- **Elemental effects:** Faint heat shimmer and small embers from the vents; stronger when it stokes or defends.
- **Materials:** Rough stone and matte clay shell, with heat-worn cracks.
- **From a distance:** A walking kiln with glowing vents.
- **Roster difference:** Mass and a shell, unlike the small, quick Cindrel and the tiny beetle Brasque.

**Personality**

- **Idle:** Settles over warm stones and lets out soft puffs of warm air.
- **With guardian:** Slow blink and a gentle head nudge.
- **In danger:** Plants itself between the guardian and the threat; vents flare.
- **With other creatures:** Lets small creatures rest near its warm shell.
- **As the bond grows:** Walks beside the guardian and lets the guardian rest against its shell.

**Combat**

- **Role:** Defender and area blocker. It holds ground and protects the guardian.
- **Behavior:** Stays in front, body-blocks enemies, and uses heat vents to control space.
- **Signature ability — Hearth Bulwark:** Magmarrow stomps and vents a short arc of heat and embers in front of it. This raises a temporary low ember-and-heat barrier that blocks enemy movement and weak projectiles for a short time.
- **Purpose:** Protect the guardian, create cover, and help the guardian reposition.
- **Attack behavior:** Slow body slam when an enemy is close.
- **Defense and movement:** Very slow; turns slowly and cannot chase fast enemies.
- **Visual effects:** A clear glowing line of vents and embers; the barrier has a readable edge and fades away.
- **Animation needs:** Stomp-and-vent, idle pant, heavy walk, body slam, barrier fade.
- **Limitations and counterplay:** Short duration and cooldown; enemies can go around it or break it with heavy attacks; its back is exposed. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Stoke**

- **Objects:** Large Ember furnaces, old kilns, great braziers, and Ember pressure vents.
- **Recognition:** A strong ember pulse and a stoke icon show when Magmarrow is near.
- **Action:** Magmarrow steps close, settles, and flares its shell vents.
- **Feedback:** The object roars to life with a strong flame and heat sound; Magmarrow gives a low, happy rumble.
- **Limits:** Only designated large Ember objects that need sustained heat. No fire spread. Small torches and campfires are Cindrel's role.

**Bonding**

- **First encounter:** Asleep on warm rocks beside a cold old kiln.
- **Attracts attention:** Warmth, quiet, and steady behavior.
- **Likes:** Warm places, quiet, and being useful.
- **Dislikes:** Cold water, loud noise, and being rushed.
- **Earning trust:** The player warms the kiln area with a normal interaction or an Ember ability and spends calm time nearby.
- **Trust behavior:** Moves beside the guardian and lets the guardian lean on its warm shell.
- **Distinctive interaction:** A warming rest: it sits with the guardian and vents gentle warm air.

**Recruitment**

- **Concept:** Bonding and Friendship. The old kiln is cold, and Magmarrow cannot wake it alone. The player helps warm the kiln using a nearby marked Ember object. Magmarrow wakes, stokes the kiln, and joins because the place is warm again.
- **Why it joins:** The guardian restored its comfortable home.
- **Memorable:** A living kiln wakes and becomes a warm shelter.
- **Hybrid fit:** Exploration and helping lead to trust.
- **Feasible:** Reuses the warm-object interaction and simple sit, wake, and stoke animations.

**Animation needs**

- Idle; heavy walk; combat body slam; Hearth Bulwark stomp and vent; Stoke vent flare; bonding warm rest; wake and happy rumble.

**Production considerations**

- **Model:** Medium-high complexity because of the large shell and vents.
- **Animation:** Low-moderate; heavy shared skeleton recommended.
- **VFX:** Low; heat shimmer and embers.
- **Risk:** The temporary barrier needs clear rules on blocking and breaking.
- **Reuse:** Uses the heavy quadruped animation framework and the shared Ember object system.

---

### 12.3 Creature #03 — Brasque [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 03
- **Name:** Brasque
- **Element:** Ember (single-element)
- **Species concept:** Ember scarab
- **Body type:** Small six-legged insect
- **Size:** Small
- **Combat role:** Support and controller
- **Recommended rarity:** Common
- **Personality traits:** Gentle, timid, and diligent

**Appearance**

- **Colors:** Matte charcoal carapace with copper-orange seams.
- **Features:** A hollow, lantern-like back that holds a living ember; short antennae.
- **Face:** Large dark eyes and a shy expression.
- **Silhouette:** Low, round beetle with a softly glowing back.
- **Elemental effects:** Soft ember glow and small spark puffs; a bright warm flash when it uses its ability.
- **Materials:** Matte chitin with worn copper ridges.
- **From a distance:** A small moving orange lantern.
- **Roster difference:** Small insect body, unlike the fox Cindrel and the heavy tortoise Magmarrow.

**Personality**

- **Idle:** Tucks its legs and gently pulses its ember light.
- **With guardian:** Follows close and taps its feet.
- **In danger:** Hides behind the guardian's leg, then flashes from safety.
- **With other creatures:** Shares warmth and stays near calm creatures.
- **As the bond grows:** Brightens at the guardian's approach and rests on the guardian's shoulder or pack.

**Combat**

- **Role:** Support and controller. It interrupts enemies and creates openings.
- **Behavior:** Stays near the guardian and uses short flashes at the right time.
- **Signature ability — Lumen Burst:** Brasque releases a bright, short ember flash from its back. Enemies in a small radius are briefly staggered, and an enemy attack in progress is interrupted.
- **Purpose:** Stop enemy attacks and help the guardian escape or attack safely.
- **Attack behavior:** A small ember puff when an enemy is very close.
- **Defense and movement:** Scurries quickly for short distances; avoids open fights.
- **Visual effects:** A warm flash and a small spark ring. The flash is capped in brightness for comfort. **[ASSUMPTION]**
- **Animation needs:** Flare-up, scurry, hide, small puff.
- **Limitations and counterplay:** Short radius, short effect, and cooldown. Enemies recover quickly, and repeated flashes do not stack. It deals little damage. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Melt Seal**

- **Objects:** Designated hardened Ember-resin seals that block doors, cracks, or small passages.
- **Recognition:** The resin shows a faint amber glow and a melt icon when Brasque is near.
- **Action:** Brasque climbs close and presses its glowing back against the resin.
- **Feedback:** The resin softens, drains away, and releases a small puff of steam and embers.
- **Limits:** Only marked resin seals. It cannot melt doors, rock, or generic objects.

**Bonding**

- **First encounter:** Hiding among old coals in a quiet ruin.
- **Attracts attention:** Gentle voices and small warm lights.
- **Likes:** Dark cozy corners, warm stones, and being near the guardian.
- **Dislikes:** Sudden movement, loud noise, and rain.
- **Earning trust:** The player moves slowly, keeps a warm light nearby, and helps open a resin seal near its nest with a marked Ember object.
- **Trust behavior:** Comes out of hiding, sleeps near the guardian, and leads with its glow in dark places.
- **Distinctive interaction:** A guide light: its ember pulse shows the way in dim areas.

**Recruitment**

- **Concept:** Bonding and Friendship. Brasque taps at a resin seal near its nest. The player warms a marked Ember vent beside the seal. Brasque finishes the job and trusts the player.
- **Why it joins:** The guardian helped it open its home.
- **Memorable:** A tiny lantern reveals its own small home.
- **Hybrid fit:** Small help and patience earn trust.
- **Feasible:** Uses the Ember object state and simple climb and glow animations.

**Animation needs**

- Idle pulse; scurry; combat Lumen Burst flare; Melt Seal press; bonding peek and rest; sleep in a warm spot.

**Production considerations**

- **Model:** Low; simple round beetle with six legs.
- **Animation:** Low; shared insect rig or simple leg cycles.
- **VFX:** Low; ember glow and flash with a brightness cap.
- **Risk:** Bright flashes can tire the eyes; add a brightness setting. **[ASSUMPTION]**
- **Reuse:** Shared Ember object system and small-creature interaction framework.

---

### 12.4 Creature #04 — Rillen [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 04
- **Name:** Rillen
- **Element:** Tide (single-element)
- **Species concept:** Fin-frilled river otter
- **Body type:** Semi-aquatic quadruped
- **Size:** Small-medium
- **Combat role:** Healer and support
- **Recommended rarity:** Common
- **Personality traits:** Gentle, cautious, and nurturing

**Appearance**

- **Colors:** Soft blue-grey fur with a cream belly.
- **Features:** Fin-like frills on the ears and forearms; a ribbon-like tail.
- **Face:** Small round face, large dark eyes, and a gentle look.
- **Silhouette:** Low and streamlined, with frills and a long tail.
- **Elemental effects:** Clean water droplets and a soft ripple glow.
- **Materials:** Wet-smooth fur and translucent frills.
- **From a distance:** A small blue swimmer with pale frills.
- **Roster difference:** Soft, water-born healer shape, unlike the other Tide creatures.

**Personality**

- **Idle:** Floats on its back in shallow water and plays with droplets.
- **With guardian:** Brings small pebbles and stays close.
- **In danger:** Retreats behind the guardian and tugs the guardian away from danger.
- **With other creatures:** Grooms and calms upset creatures.
- **As the bond grows:** Sleeps curled near the guardian and becomes more confident.

**Combat**

- **Role:** Healer and support. It keeps the guardian and companion in the fight.
- **Behavior:** Stays near the guardian and avoids direct fights.
- **Signature ability — Cleansing Spring:** Rillen releases a small ring of clear water on the ground. The guardian and companion heal over a short time while inside it, and a harmful status effect is removed.
- **Purpose:** Sustain the team and clear dangerous effects.
- **Attack behavior:** A light tail slap or water flick when an enemy gets close.
- **Defense and movement:** Quick slipping dodge; stays at mid-range.
- **Visual effects:** A clear blue water ring with a soft glow and readable edge.
- **Animation needs:** Tip-and-pour, ring appear, dodge, tail slap, happy splash.
- **Limitations and counterplay:** Short duration and cooldown; the player must stand in the pool; pools do not stack; the pool does not revive a fallen creature. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Channel**

- **Objects:** Designated water channels, blocked streams, basins, and water wheels.
- **Recognition:** A water glint and a channel icon show on marked objects.
- **Action:** Rillen pats the water and guides a thin stream with its tail and frills.
- **Feedback:** Water flows, a wheel turns, or a basin fills, with a clear water sound.
- **Limits:** Only marked channels and basins. No flooding and no free water simulation.

**Bonding**

- **First encounter:** Watching from a quiet stream.
- **Attracts attention:** Calm movement and clean water.
- **Likes:** Clean water, smooth pebbles, and soft humming.
- **Dislikes:** Muddy water and fast splashing.
- **Earning trust:** The player clears a small blocked stream with a normal interaction and plays quietly near the water.
- **Trust behavior:** Swims beside the guardian and lets the guardian touch its frills.
- **Distinctive interaction:** A ripple greeting: a quick happy spin in the water.

**Recruitment**

- **Concept:** Bonding and Friendship. Its favorite pool is blocked by a small debris dam. The player clears the marked blockage, the water flows again, and Rillen joins.
- **Why it joins:** The guardian restored its home pool.
- **Memorable:** The quiet pool comes back to life.
- **Hybrid fit:** A small helpful act earns trust.
- **Feasible:** Reuses water-state objects and basic swim animations.

**Animation needs**

- Idle float and splash; walk and swim; combat Cleansing Spring; Channel pat; bonding curl and greeting spin; dodge.

**Production considerations**

- **Model:** Low-moderate; smooth body with simple frills.
- **Animation:** Low; shared quadruped rig with a tail chain.
- **VFX:** Low; ring effect and droplets.
- **Risk:** Wet fur material should not look plastic.
- **Reuse:** Shared Tide water-object system and support-ability framework.

---

### 12.5 Creature #05 — Nerith [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 05
- **Name:** Nerith
- **Element:** Tide (single-element)
- **Species concept:** Tide jellyfish
- **Body type:** Floating aquatic creature
- **Size:** Medium
- **Combat role:** Controller
- **Recommended rarity:** Uncommon
- **Personality traits:** Serene, dreamy, and gentle

**Appearance**

- **Colors:** Translucent pale aqua bell with a soft blue inner core.
- **Features:** Long drifting ribbon tentacles.
- **Face:** Two small calm eyes on the bell.
- **Silhouette:** Soft umbrella shape with trailing ribbons.
- **Elemental effects:** Slow bubbles and a gentle watery glow.
- **Materials:** Wet translucent membrane with pearly highlights.
- **From a distance:** A floating blue bell with ribbons.
- **Roster difference:** Weightless floating shape, unlike the swimming and grounded Tide creatures.

**Personality**

- **Idle:** Drifts slowly, pulses, and catches droplets.
- **With guardian:** Hovers near head height and drifts around the guardian.
- **In danger:** Spreads its ribbons and drifts in front of the guardian.
- **With other creatures:** Lets small creatures rest under its bell.
- **As the bond grows:** Glows warmer and stays closer.

**Combat**

- **Role:** Controller. It gathers and slows enemies.
- **Behavior:** Floats at mid-range and controls space.
- **Signature ability — Undertow:** Nerith spins its bell and creates a small circular current on the ground. Enemies inside are slowly pulled toward the center and slowed for a short time.
- **Purpose:** Group enemies and protect the guardian's space.
- **Attack behavior:** Weak water bubble pulses.
- **Defense and movement:** Slow floating movement; keeps distance.
- **Visual effects:** A slow spiral ring of water and bubbles with a clear radius.
- **Animation needs:** Bell spin, pulse, drift, ribbon sway, bubble pulse.
- **Limitations and counterplay:** Small radius, short duration, and cooldown. Strong enemies resist the pull, and enemies can leave the ring. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Tide Lift**

- **Objects:** Designated tide basins and water gates.
- **Recognition:** A blue ring and a lift icon show on the marked basin.
- **Action:** Nerith floats over the basin and pulses.
- **Feedback:** The water level rises or falls, and a floating platform or gate moves with a clear sound.
- **Limits:** Only marked basins, with fixed low, middle, or high states. No free water physics.

**Bonding**

- **First encounter:** Drifting in a tide pool that is cut off from the river.
- **Attracts attention:** Still water and calm light.
- **Likes:** Quiet pools and soft light.
- **Dislikes:** Rough splashing and loud noise.
- **Earning trust:** The player reconnects the marked pool to the river and stays calm.
- **Trust behavior:** Drifts close and pulses in rhythm with the guardian.
- **Distinctive interaction:** A shared glow: gentle light pulses between Nerith and the guardian.

**Recruitment**

- **Concept:** Bonding and Friendship. The player opens a marked water channel to reconnect the pool to the river. Nerith follows the fresh current and joins.
- **Why it joins:** Its pool is part of the living river again.
- **Memorable:** A trapped pool rejoins the flow.
- **Hybrid fit:** Calm help earns trust.
- **Feasible:** Reuses the water-channel state and simple float animations.

**Animation needs**

- Idle drift and pulse; float move; combat Undertow spin; Tide Lift pulse; bonding glow; happy bubble.

**Production considerations**

- **Model:** Moderate; translucent bell and several ribbon chains.
- **Animation:** Moderate; simple sway and spin.
- **VFX:** Low; bubbles and glow.
- **Risk:** Transparent materials can be costly on phones; use simple alpha and few ribbons.
- **Reuse:** Shared Tide-object system and floating-creature movement base.

---

### 12.6 Creature #06 — Brinetail [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 06
- **Name:** Brinetail
- **Element:** Tide (single-element)
- **Species concept:** Finned river gecko
- **Body type:** Semi-aquatic quadruped
- **Size:** Medium
- **Combat role:** Agile ranged attacker
- **Recommended rarity:** Uncommon
- **Personality traits:** Bold, energetic, and competitive

**Appearance**

- **Colors:** Teal-blue scales with silver ripple bands.
- **Features:** A long paddle tail with a translucent fin and a raised crest.
- **Face:** Bold, bright eyes and a confident grin.
- **Silhouette:** Long and low, with a high fin crest.
- **Elemental effects:** Thin arcs of water along the tail and crest.
- **Materials:** Glossy wet scales and soft fin membrane.
- **From a distance:** A teal streak with a raised sail tail.
- **Roster difference:** A fast, sharp water runner, unlike the soft Rillen and floating Nerith.

**Personality**

- **Idle:** Flicks its tail in water and skims across stones.
- **With guardian:** Trots ahead and looks back to check on the guardian.
- **In danger:** Raises its tail fin and steps forward, eager to fight.
- **With other creatures:** Playfully chases and teases them.
- **As the bond grows:** Becomes protective and shares its favorite sunny rock.

**Combat**

- **Role:** Agile ranged attacker. It deals line damage from a safe distance.
- **Behavior:** Circles at mid-range and keeps moving.
- **Signature ability — Razor Ripple:** Brinetail sweeps its tail along the ground and sends a fast, flat crescent of water forward. It pierces through enemies in a line.
- **Purpose:** Hit multiple enemies in a line from a safe distance.
- **Attack behavior:** A quick tail swipe at close range.
- **Defense and movement:** Fast scurry and short hop; slow to turn right after a cast.
- **Visual effects:** A fast blue crescent with a white edge and a clear travel line.
- **Animation needs:** Tail-sweep wind-up, cast, scurry, hop, tail swipe.
- **Limitations and counterplay:** A straight line and a fixed direction; solid objects block it; enemies can sidestep; cooldown. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Spout**

- **Objects:** Designated water vents and nozzles.
- **Recognition:** Bubbles rise at the marked vent and a spout icon shows.
- **Action:** Brinetail slaps the water source with its tail.
- **Feedback:** A jet of water rises from the marked vent and lifts a platform or the guardian.
- **Limits:** Only marked vents, with a fixed height and time. No free water control.

**Bonding**

- **First encounter:** Racing along a riverbank and skimming over stones.
- **Attracts attention:** Fast movement and playful challenges.
- **Likes:** Racing, splashing, and sunny rocks.
- **Dislikes:** Waiting still and being ignored.
- **Earning trust:** The player follows a short marked riverside path with it. It joins when the player keeps pace to the end.
- **Trust behavior:** Walks beside the guardian and brings back small river stones.
- **Distinctive interaction:** A splash race along the water.

**Recruitment**

- **Concept:** Bonding and Friendship. A short, marked race along the riverbank. If the player keeps up and finishes with Brinetail, it joins, impressed.
- **Why it joins:** The guardian matched its speed and spirit.
- **Memorable:** A joyful race along the water.
- **Hybrid fit:** Play and shared movement earn trust.
- **Feasible:** Uses a simple path trigger and finish check, with no new system.

**Animation needs**

- Idle and splash; run and hop; combat Razor Ripple wind-up and cast; Spout tail slap; bonding race and greeting.

**Production considerations**

- **Model:** Low-moderate; slim quadruped with a tail fin.
- **Animation:** Low-moderate; tail and leg motion.
- **VFX:** Low; one crescent projectile effect.
- **Risk:** A fast projectile needs a clear, readable edge on small screens.
- **Reuse:** Shared Tide-object system and agile-creature framework.

---

### 12.7 Creature #07 — Spriggle [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 07
- **Name:** Spriggle
- **Element:** Bloom (single-element)
- **Species concept:** Seed sprite
- **Body type:** Small bipedal hopper
- **Size:** Small
- **Combat role:** Healer
- **Recommended rarity:** Common
- **Personality traits:** Cheerful, shy, and generous

**Appearance**

- **Colors:** Warm cream seed body with soft green leaf ears.
- **Features:** Root-like feet, tiny hands, and a small sprout on the head.
- **Face:** Round, friendly face with small eyes and a small smile.
- **Silhouette:** Small pear shape with leaf ears.
- **Elemental effects:** Faint green-gold pollen sparkles.
- **Materials:** Smooth seed coat and soft leaf membranes.
- **From a distance:** A bouncing green-cream seed.
- **Roster difference:** Tiny and bouncy, unlike the other Bloom creatures.

**Personality**

- **Idle:** Hops in small circles and peeks from behind leaves.
- **With guardian:** Offers a small leaf and stays close.
- **In danger:** Puffs healing pollen and hides behind the guardian.
- **With other creatures:** Shares seeds and plays gently.
- **As the bond grows:** Becomes braver and greets the guardian with happy hops.

**Combat**

- **Role:** Healer. It keeps the guardian and companion healthy over time.
- **Behavior:** Stays back and heals at the right moment.
- **Signature ability — Bloomburst:** Spriggle releases a ring of golden-green pollen that heals the guardian and companion over a short time.
- **Purpose:** Sustain the team during longer fights.
- **Attack behavior:** A weak seed flick when an enemy is close.
- **Defense and movement:** Short, quick hops; stays away from enemies.
- **Visual effects:** A soft pollen ring with petals and a clear edge.
- **Animation needs:** Hop, puff, heal ring, seed flick, happy bounce.
- **Limitations and counterplay:** Small radius, short duration, and cooldown; healing takes time; enemies can interrupt it. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Sprout**

- **Objects:** Designated soil patches and plant anchors.
- **Recognition:** A tiny green sprout icon and a soft shimmer show on marked soil.
- **Action:** Spriggle pats the soil, drops a seed, and hops back.
- **Feedback:** A vine, leaf ladder, or leaf platform grows at the marked anchor.
- **Limits:** Only marked soil spots, with a fixed result. No free planting.

**Bonding**

- **First encounter:** Hiding in a wilted flower patch.
- **Attracts attention:** Gentle care and healthy plants.
- **Likes:** Damp soil, flowers, and small kindnesses.
- **Dislikes:** Loud voices and stepped-on plants.
- **Earning trust:** The player clears debris and waters a marked dry patch near it, calmly.
- **Trust behavior:** Hops beside the guardian and offers a small flower.
- **Distinctive interaction:** A tiny flower gift.

**Recruitment**

- **Concept:** Bonding and Friendship. The flower patch is dry and blocked. The player restores the marked patch with a normal interaction. Spriggle blooms it and joins.
- **Why it joins:** The guardian brought its flowers back.
- **Memorable:** A small patch blooms in bright colors.
- **Hybrid fit:** Gentle care earns trust.
- **Feasible:** Reuses soil and grow-anchor states with simple hop animations.

**Animation needs**

- Idle hop and peek; hop move; combat Bloomburst; Sprout pat; bonding leaf gift; happy bounce.

**Production considerations**

- **Model:** Low; simple round body with leaf parts.
- **Animation:** Low; hop and squash-and-stretch.
- **VFX:** Low; pollen ring and petals.
- **Risk:** Keep the design from looking too childish; use balanced, natural proportions.
- **Reuse:** Shared Bloom grow-anchor system and small-biped animation base.

---

### 12.8 Creature #08 — Briarback [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 08
- **Name:** Briarback
- **Element:** Bloom (single-element)
- **Species concept:** Bramble boar
- **Body type:** Medium quadruped
- **Size:** Medium
- **Combat role:** Controller and trapper
- **Recommended rarity:** Uncommon
- **Personality traits:** Gruff, protective, and honest

**Appearance**

- **Colors:** Dark earthy brown bristly fur with green bramble vines over the back.
- **Features:** Small pink blossoms and buds along the thorny back ridge; short sturdy tusks.
- **Face:** Small, grumpy eyes and a broad snout.
- **Silhouette:** Stout boar shape with a high, thorny back ridge.
- **Elemental effects:** Drifting petals and small leaf bits when active.
- **Materials:** Coarse fur, woody bramble, and soft petals.
- **From a distance:** A shaggy dark boar with a flowering back ridge.
- **Roster difference:** Bulky and thorny, unlike the tiny Spriggle and floating Dandelune.

**Personality**

- **Idle:** Snorts, scratches its back on trees, and tends its blossoms.
- **With guardian:** Nudges gently and stands between the guardian and trouble.
- **In danger:** Lowers its head and spreads its brambles with a low grunt.
- **With other creatures:** Grumpy but tolerant; lets small creatures rest in its shade.
- **As the bond grows:** Lets the guardian touch its blossoms and walks beside the guardian.

**Combat**

- **Role:** Controller and trapper. It limits enemy movement.
- **Behavior:** Stays front-mid and lays thorn patches to protect the guardian.
- **Signature ability — Briar Patch:** Briarback snorts and scatters thorn seeds at a target area. They quickly sprout into a low briar patch for a short time. Enemies that cross it are slowed and take minor damage.
- **Purpose:** Control space, block enemy paths, and protect the guardian.
- **Attack behavior:** A shaggy charge or headbutt.
- **Defense and movement:** Sturdy trot; medium speed; turns slowly during a charge.
- **Visual effects:** Quick green shoots with small pink buds and a clear floor patch.
- **Animation needs:** Snort, seed scatter, stomp, charge, patch grow.
- **Limitations and counterplay:** One patch at a time, short duration, and cooldown. Enemies can go around it, and large enemies are not stopped. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Grow Bridge**

- **Objects:** Designated bramble anchors beside gaps and ledges.
- **Recognition:** A green swirl and a bridge icon show on the marked anchor.
- **Action:** Briarback stomps, and thorn seeds sprout into a bridge or ramp.
- **Feedback:** Brambles grow across the gap and small blossoms open.
- **Limits:** Only marked anchor pairs. No free building or climbing on any surface.

**Bonding**

- **First encounter:** Snorting at a damaged bramble patch.
- **Attracts attention:** Flowers and firm patience.
- **Likes:** Flowers, berries, and respectful space.
- **Dislikes:** Grabbing its blossoms and rushing it.
- **Earning trust:** The player clears debris from a marked patch and helps it regrow, keeping a calm distance at first.
- **Trust behavior:** Allows the guardian to touch its blossoms and walks beside the guardian.
- **Distinctive interaction:** A shared blooming patch.

**Recruitment**

- **Concept:** Bonding and Friendship. Its damaged patch needs help. The player removes a marked blockage and opens rich soil. Briarback regrows the patch and joins.
- **Why it joins:** The guardian helped its garden return.
- **Memorable:** The gruff boar reveals soft pink blossoms.
- **Hybrid fit:** Respectful help earns trust.
- **Feasible:** Reuses the Bloom grow-anchor system and simple stomp animations.

**Animation needs**

- Idle snort and scratch; trot; combat Briar Patch and charge; Grow Bridge stomp; bonding blossom touch; rest.

**Production considerations**

- **Model:** Moderate; shaggy body with a bramble ridge.
- **Animation:** Moderate; shared quadruped base with extra spine motion.
- **VFX:** Low; shoots and petals.
- **Risk:** Soft vines can be costly; use a few rigid bramble meshes.
- **Reuse:** Shared Bloom grow-anchor system and controller-patch framework.

---

### 12.9 Creature #09 — Dandelune [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 09
- **Name:** Dandelune
- **Element:** Bloom (single-element)
- **Species concept:** Dandelion seed spirit
- **Body type:** Floating
- **Size:** Small
- **Combat role:** Support and controller
- **Recommended rarity:** Uncommon
- **Personality traits:** Whimsical, calm, and absent-minded

**Appearance**

- **Colors:** Fluffy cream-white seed head, green stem body, warm brown seed eyes.
- **Features:** Tiny leaf arms and a trail of drifting seeds.
- **Face:** Sleepy, gentle smile.
- **Silhouette:** Round floating puffball with a slender stem and drifting wisps.
- **Elemental effects:** Soft pollen glow and drifting seed particles.
- **Materials:** Fuzzy seed filaments and dewy leaves.
- **From a distance:** A floating white puffball.
- **Roster difference:** Airy plant shape, unlike the grounded Spriggle and Briarback.

**Personality**

- **Idle:** Drifts in slow circles and lets seeds float away.
- **With guardian:** Watches from above and drifts down near the guardian.
- **In danger:** Releases soft haze and drifts behind the guardian.
- **With other creatures:** Shares seeds and stays gentle.
- **As the bond grows:** Follows closer and drifts near the guardian to shield it.

**Combat**

- **Role:** Support and controller. It weakens enemy pressure.
- **Behavior:** Floats above and disrupts enemies with pollen.
- **Signature ability — Lullaseed:** Dandelune releases a small cloud of drifting seeds in an area. Enemies inside are slowed and make weaker attacks for a short time.
- **Purpose:** Soften enemies and protect the guardian.
- **Attack behavior:** A weak seed puff.
- **Defense and movement:** Slow floating movement; keeps its distance.
- **Visual effects:** Soft white-green seeds drifting in a clear visible area.
- **Animation needs:** Puff, gentle spin, seed release, drift, happy bob.
- **Limitations and counterplay:** Soft control only, short duration, and cooldown. Strong winds can break the cloud. **[ASSUMPTION]** Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Far Seed**

- **Objects:** Designated far soil anchors across gaps.
- **Recognition:** A seed icon glows on the far anchor when it is in view.
- **Action:** Dandelune releases one seed that drifts across the gap to the anchor and sprouts.
- **Feedback:** A vine bridge grows across the gap.
- **Limits:** Only marked anchor pairs, with a clear line of sight. This gives it a longer range than Spriggle's Sprout.

**Bonding**

- **First encounter:** Drifting over a field of wilted dandelions.
- **Attracts attention:** Soft movement and quiet sounds.
- **Likes:** Breeze, open sky, and yellow flowers.
- **Dislikes:** Being grabbed and heavy smoke.
- **Earning trust:** The player clears dead brush from a marked soil patch and stays calm.
- **Trust behavior:** Lands near the guardian and leaves a small seed trail.
- **Distinctive interaction:** A wish puff: it lets seeds drift around the guardian.

**Recruitment**

- **Concept:** Bonding and Friendship. Its field is choked by dead brush. The player clears the marked patch, Dandelune spreads seeds, and the meadow returns.
- **Why it joins:** The guardian cleared space for new life.
- **Memorable:** A field fills with floating seeds.
- **Hybrid fit:** Quiet care earns trust.
- **Feasible:** Reuses Bloom soil states with a simple long-range seed animation.

**Animation needs**

- Idle drift and spin; float move; combat Lullaseed; Far Seed release; bonding wish puff; resting bob.

**Production considerations**

- **Model:** Low-moderate; simple puffball with a few seed cards.
- **Animation:** Low; float and sway.
- **VFX:** Low-moderate; soft particles without heavy overdraw.
- **Risk:** Fluff and alpha cards can be costly on phones; use a soft mesh and few cards.
- **Reuse:** Shared floating-creature base and Bloom grow-anchor system.

### 12.10 Creature #10 — Craggoth [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 10
- **Name:** Craggoth
- **Element:** Terra (single-element)
- **Species concept:** Granite knuckle-walker
- **Body type:** Heavy knuckle-walker
- **Size:** Large
- **Combat role:** Defender
- **Recommended rarity:** Uncommon
- **Personality traits:** Calm, dependable, and slow to anger

**Appearance**

- **Colors:** Warm grey granite with pale sand-colored seams.
- **Features:** Huge rounded shoulders and forearms, small hind legs, and a flat head.
- **Face:** Small kind eyes under a heavy stone brow.
- **Silhouette:** Broad and low, with massive knuckles and a heavy back.
- **Elemental effects:** Dust puffs and a soft glow along the stone seams.
- **Materials:** Rough stone plates with smooth polished joints.
- **From a distance:** A walking boulder with big arms.
- **Roster difference:** Pure stone and arm-heavy, unlike the shelled Magmarrow and the root-covered Cairngrove.

**Personality**

- **Idle:** Rests its hands on the ground and taps stones.
- **With guardian:** Gives a slow nod and walks beside or behind the guardian.
- **In danger:** Steps forward and raises its forearms.
- **With other creatures:** Lets small creatures climb on its shoulders.
- **As the bond grows:** Sits close and lets the guardian lean on its arm.

**Combat**

- **Role:** Defender. It shields the guardian and blocks enemy paths.
- **Behavior:** Stands in front and creates cover.
- **Signature ability — Stonewall:** Craggoth slams both knuckles into the ground and raises a short stone wall in front of it. The wall blocks enemy movement and projectiles for a short time.
- **Purpose:** Protect the guardian and create cover for repositioning.
- **Attack behavior:** Heavy knuckle smash.
- **Defense and movement:** Slow; cannot move while the wall stands. **[ASSUMPTION]**
- **Visual effects:** Dust burst and rising stone slabs with a soft seam glow.
- **Animation needs:** Slam, wall rise, heavy walk, knuckle smash.
- **Limitations and counterplay:** Short duration and cooldown. Enemies can go around or break the wall with heavy attacks. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Shift Stone**

- **Objects:** Designated loose boulders and movable stone blocks.
- **Recognition:** A glowing seam and a push icon show on the marked block.
- **Action:** Craggoth pushes or lifts the block into a marked slot.
- **Feedback:** The block slides with a low rumble, and a path opens.
- **Limits:** Only marked blocks with fixed movement. No free physics.

**Bonding**

- **First encounter:** Sitting beside a blocked mountain path.
- **Attracts attention:** Steady quiet and helpful actions.
- **Likes:** Rocks, quiet, and being useful.
- **Dislikes:** Sudden noise and being rushed.
- **Earning trust:** The player clears marked stones from the path.
- **Trust behavior:** Walks beside the guardian and offers its arm.
- **Distinctive interaction:** A quiet sit together while the stone seams glow warm.

**Recruitment**

- **Concept:** Bonding and Friendship. Rocks block the path to its favorite ledge. The player moves the marked stones. Craggoth sees the open path and joins.
- **Why it joins:** The guardian opened the way.
- **Memorable:** A gentle boulder slowly stands up.
- **Hybrid fit:** Helpful effort earns trust.
- **Feasible:** Reuses marked rock states and heavy-quadruped animations.

**Animation needs**

- Idle sit and tap; heavy walk; combat Stonewall slam; Shift Stone push; bonding quiet sit; wake.

**Production considerations**

- **Model:** Moderate; large body with stone plates.
- **Animation:** Moderate; heavy rig with long recovery poses.
- **VFX:** Low; dust and seam glow.
- **Risk:** Large silhouettes need good ground contact and slow movement.
- **Reuse:** Shared heavy quadruped framework and Terra rock-object system.

---

### 12.11 Creature #11 — Quarrix [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 11
- **Name:** Quarrix
- **Element:** Terra (single-element)
- **Species concept:** Crystal-backed badger
- **Body type:** Medium quadruped
- **Size:** Medium
- **Combat role:** Heavy attacker
- **Recommended rarity:** Common
- **Personality traits:** Stubborn, proud, and determined

**Appearance**

- **Colors:** Charcoal-brown fur, slate plates, and warm amber quartz crystals.
- **Features:** Strong short legs, broad head, and a jagged crystal ridge along the shoulders and tail.
- **Face:** Bright determined eyes and a confident half-smile.
- **Silhouette:** Low, sturdy body with a spiky crystal ridge.
- **Elemental effects:** Brief shard sparkle and amber dust on impact.
- **Materials:** Coarse fur, matte slate, and glossy quartz.
- **From a distance:** A low dark creature with a bright amber ridge.
- **Roster difference:** Smaller, spikier, and more active than the massive Craggoth.

**Personality**

- **Idle:** Digs small holes and sharpens its claws on stone.
- **With guardian:** Bumps the guardian gently and walks ahead.
- **In danger:** Lowers its head and snorts, ready to charge.
- **With other creatures:** Competitive and eager to prove itself.
- **As the bond grows:** Softens, leans on the guardian, and shows its crystals with pride.

**Combat**

- **Role:** Heavy attacker. It deals burst damage and knocks enemies back.
- **Behavior:** Waits for an opening, then leaps and slams.
- **Signature ability — Slate Slam:** Quarrix leaps a short distance and slams its crystal forelimbs into the ground. A narrow shockwave line moves forward and knocks enemies back.
- **Purpose:** Burst damage and break enemy formation.
- **Attack behavior:** Claw swipes and headbutts.
- **Defense and movement:** Short heavy leap; slow run; long recovery after a slam.
- **Visual effects:** A ground crack line with amber crystal dust.
- **Animation needs:** Crouch, leap, slam, claw swipe, proud display.
- **Limitations and counterplay:** Short line, long recovery, and cooldown. It cannot turn during the leap, and enemies can move out of the line. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Fracture**

- **Objects:** Designated cracked rock barriers.
- **Recognition:** The cracks glow amber and a fracture icon shows.
- **Action:** Quarrix strikes the crack with its crystal forelimb or tail.
- **Feedback:** The rock breaks into rubble and the path opens.
- **Limits:** Only marked cracked rock. It cannot break solid walls or other terrain.

**Bonding**

- **First encounter:** Digging beside a cracked boulder near its den.
- **Attracts attention:** Shiny crystals and tough tasks.
- **Likes:** Hard work, shiny stones, and honest praise.
- **Dislikes:** Being coddled and being called slow.
- **Earning trust:** The player helps free its trapped crystal shard with a simple interaction and shows respect.
- **Trust behavior:** Lets the guardian scratch its chin and shares a found crystal.
- **Distinctive interaction:** A proud crystal display.

**Recruitment**

- **Concept:** Bonding and Friendship. A loose stone traps a crystal shard in its den. The player moves the stone, Quarrix breaks the rest, and it joins.
- **Why it joins:** The guardian respected its strength and helped it.
- **Memorable:** The proud badger shows off its amber ridge.
- **Hybrid fit:** Respect and small help earn trust.
- **Feasible:** Reuses rock states and basic quadruped animations.

**Animation needs**

- Idle dig; trot; combat Slate Slam; Fracture strike; bonding chin scratch; proud display.

**Production considerations**

- **Model:** Low-moderate; standard quadruped with rigid crystals.
- **Animation:** Low-moderate; shared quadruped base.
- **VFX:** Low; amber dust and crack line.
- **Risk:** The slam needs a clear hit area on a small screen.
- **Reuse:** Terra rock-object system and agile quadruped framework.

---

### 12.12 Creature #12 — Skirril [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 12
- **Name:** Skirril
- **Element:** Zephyr (single-element)
- **Species concept:** Four-winged storm swift
- **Body type:** Small flyer
- **Size:** Small
- **Combat role:** Mobility support
- **Recommended rarity:** Common
- **Personality traits:** Lively, impatient, and free-spirited

**Appearance**

- **Colors:** Sky blue and white feathers with dark slate wingtips.
- **Features:** Four slim wings and a forked streamer tail.
- **Face:** Sharp bright eyes and an open, expressive beak.
- **Silhouette:** Arrow-like swept wings and a long forked tail.
- **Elemental effects:** Pale wind streaks behind the wings.
- **Materials:** Smooth feathers and a sleek beak.
- **From a distance:** A blue-white dart with four wings.
- **Roster difference:** Fast feathery flyer, unlike the broad gliding Skywhisk.

**Personality**

- **Idle:** Zips in short circles, rides gusts, and chatters.
- **With guardian:** Flutters around the guardian's head or lands on the shoulder.
- **In danger:** Circles fast and calls a warning.
- **With other creatures:** Dive-chases them playfully.
- **As the bond grows:** Lands close and brings a small leaf or feather.

**Combat**

- **Role:** Mobility support. It creates space and helps the guardian move.
- **Behavior:** Makes fast passes and stays hard to hit.
- **Signature ability — Gale Ring:** Skirril flaps hard and sends out an expanding ring of wind. Nearby enemies are pushed back slightly, and the guardian gets a short burst of movement speed.
- **Purpose:** Create space, reposition, and support the guardian.
- **Attack behavior:** Quick dive peck or wind slash.
- **Defense and movement:** Fast flight; low health.
- **Visual effects:** A white-blue wind ring with light feather wisps.
- **Animation needs:** Wing clap, hover, dive, ring burst, landing.
- **Limitations and counterplay:** Small radius, short push, and cooldown. It deals little damage, and strong enemies resist the push. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Spin Gust**

- **Objects:** Designated windmills, weathervanes, and wind gates.
- **Recognition:** A pale blue glow and a spin icon show on the marked object.
- **Action:** Skirril flies up and beats its wings to spin the mechanism.
- **Feedback:** The mechanism turns and a gate or lift moves.
- **Limits:** Only marked wind objects, with a fixed result.

**Bonding**

- **First encounter:** Chasing leaves in a windy meadow.
- **Attracts attention:** Fast play and flying objects.
- **Likes:** Wind, high places, and games.
- **Dislikes:** Being kept still and heavy footsteps.
- **Earning trust:** The player plays along by following its short sky loops and activating a marked vane.
- **Trust behavior:** Lands near the guardian and brings small leaves.
- **Distinctive interaction:** A sky dance of loops around the guardian.

**Recruitment**

- **Concept:** Bonding and Friendship. A short flying game over the meadow. The player activates marked vanes as Skirril loops between them. It joins when the game is finished.
- **Why it joins:** The guardian played well and kept up.
- **Memorable:** A joyful dance through rising leaves.
- **Hybrid fit:** Play earns trust.
- **Feasible:** Uses simple trigger points and the existing wind-object state.

**Animation needs**

- Idle flutter; fast flight; combat Gale Ring; Spin Gust wing beat; bonding sky dance; landing.

**Production considerations**

- **Model:** Low-moderate; four wings can mirror one wing rig.
- **Animation:** Low; shared small-flyer base with wing flaps.
- **VFX:** Low; wind ring and streaks.
- **Risk:** Four wings need clear motion separation at small size.
- **Reuse:** Zephyr wind-object system and flyer framework.

---

### 12.13 Creature #13 — Skywhisk [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 13
- **Name:** Skywhisk
- **Element:** Zephyr (single-element)
- **Species concept:** Cloud manta
- **Body type:** Floating flyer
- **Size:** Medium
- **Combat role:** Controller
- **Recommended rarity:** Uncommon
- **Personality traits:** Serene, watchful, and gentle

**Appearance**

- **Colors:** Pearl white body with pale grey-blue wing undersides.
- **Features:** Wide flat manta wings and long trailing whisker fins.
- **Face:** Tiny calm eyes and a soft, gentle mouth line.
- **Silhouette:** Broad wings with long trailing streamers.
- **Elemental effects:** Faint cloud wisps trail from the wingtips.
- **Materials:** Smooth cloud-soft skin with a velvety finish.
- **From a distance:** A floating white-blue manta.
- **Roster difference:** Wide, slow glide, unlike the quick Skirril.

**Personality**

- **Idle:** Glides slowly and rests on rising air.
- **With guardian:** Circles overhead and stays near.
- **In danger:** Spreads its wings between the guardian and the enemy.
- **With other creatures:** Lets small creatures ride under its wings.
- **As the bond grows:** Descends low and lets the guardian touch its wing.

**Combat**

- **Role:** Controller. It disrupts enemies and deflects projectiles.
- **Behavior:** Floats above and places a whirlwind in the enemy path.
- **Signature ability — Cyclone:** Skywhisk flaps and releases a small moving whirlwind. It travels a short distance, briefly lifts light enemies, and deflects enemy projectiles that pass through it.
- **Purpose:** Break enemy lines and protect the guardian from ranged attacks.
- **Attack behavior:** Light wing buffet.
- **Defense and movement:** Slow gliding; stays at a distance.
- **Visual effects:** A clear white-blue funnel with a soft edge.
- **Animation needs:** Wing sweep, glide, funnel release, hover, gentle bank.
- **Limitations and counterplay:** Short range and duration, with a cooldown. The whirlwind is slow and easy to avoid, and heavy enemies are not lifted. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Updraft**

- **Objects:** Designated wind vents and updraft columns.
- **Recognition:** Rising wind lines and an updraft icon show on the marked vent.
- **Action:** Skywhisk floats over the vent and fans its wings.
- **Feedback:** A visible column of rising air lifts the guardian or a glider to a high ledge.
- **Limits:** Only marked vents, with a fixed height and time.

**Bonding**

- **First encounter:** Gliding above a cliff, watching the valley.
- **Attracts attention:** Quiet and open space.
- **Likes:** Gentle wind, quiet, and watching the sky.
- **Dislikes:** Shouting, being grabbed, and closed spaces.
- **Earning trust:** The player sits quietly at a high place and clears a marked wind vent.
- **Trust behavior:** Swoops low and spreads a wing to shield the guardian.
- **Distinctive interaction:** A shadow glide: it circles slowly above the guardian.

**Recruitment**

- **Concept:** Bonding and Friendship. A marked wind vent is clogged. The player clears it, Skywhisk opens the updraft, and it joins.
- **Why it joins:** The guardian opened the sky again.
- **Memorable:** A shared ride on a rising column of air.
- **Hybrid fit:** Calm help earns trust.
- **Feasible:** Reuses wind-vent states and a simple wing-fan animation.

**Animation needs**

- Idle glide; float move; combat Cyclone; Updraft fan; bonding wing touch; resting hover.

**Production considerations**

- **Model:** Moderate; wide wing membranes with a few motion bones.
- **Animation:** Moderate; wing bend and soft body motion.
- **VFX:** Low; soft cloud wisps and funnel.
- **Risk:** Soft wing bends can be costly; use two-bone wings.
- **Reuse:** Zephyr wind-object system and floating-creature movement base.

---

### 12.14 Creature #14 — Glyphix [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 14
- **Name:** Glyphix
- **Element:** Aether (single-element)
- **Species concept:** Rune hare
- **Body type:** Small hopping quadruped
- **Size:** Small
- **Combat role:** Support
- **Recommended rarity:** Uncommon
- **Personality traits:** Clever, observant, and mischievous

**Appearance**

- **Colors:** Ink-blue fur with violet-silver sigil lines.
- **Features:** Long upright rune-marked ears and a brush-like tail tip.
- **Face:** Large bright knowing eyes; often tilts its head.
- **Silhouette:** Compact hare body with tall glowing ears.
- **Elemental effects:** Faint floating rune fragments and soft violet light.
- **Materials:** Velvety fur with etched glowing lines.
- **From a distance:** A blue hare with tall glowing ears.
- **Roster difference:** Tall ears, cool colors, and floating runes, unlike Cindrel.

**Personality**

- **Idle:** Studies stones, taps its ears, and hops in patterns.
- **With guardian:** Tilts its head and shows its glowing runes.
- **In danger:** Marks the enemy with a warning rune and hops behind the guardian.
- **With other creatures:** Playful and teasing.
- **As the bond grows:** Draws a tiny rune in the air for the guardian.

**Combat**

- **Role:** Support. It marks a target to create an opening for the team.
- **Behavior:** Stays at mid-range and marks the most dangerous enemy.
- **Signature ability — Insight Mark:** Glyphix places a glowing rune on the nearest enemy in front. For a short time, that enemy takes more damage from all sources.
- **Purpose:** Focus fire and help the team deal with a strong enemy.
- **Attack behavior:** Quick kick or small rune spark.
- **Defense and movement:** Fast hops and quick dodges.
- **Visual effects:** A clear violet rune symbol above the marked target.
- **Animation needs:** Ear twitch, hop, mark gesture, dodge, rune draw.
- **Limitations and counterplay:** One target at a time, short duration, and cooldown. Marks do not stack, and strong enemies may resist. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Read Glyph**

- **Objects:** Designated rune stones and ancient carvings.
- **Recognition:** A faint violet glow and a glyph icon show on the marked carving.
- **Action:** Glyphix touches its nose or ear to the stone and traces the sigil.
- **Feedback:** The hidden rune lights up and reveals a cache, door, or path.
- **Limits:** Only marked glyph objects. It does not scan the whole world.

**Bonding**

- **First encounter:** Playing with an old rune puzzle at a shrine.
- **Attracts attention:** Puzzles and hidden things.
- **Likes:** Riddles, patterns, and quiet observation.
- **Dislikes:** Boredom and loud noise.
- **Earning trust:** The player solves the small rune sequence at the shrine.
- **Trust behavior:** Waits beside the guardian and shares each new discovery.
- **Distinctive interaction:** Rune pen: it draws a small bright rune in the air.

**Recruitment**

- **Concept:** Special Recruitment. Glyphix watches from a shrine while the player solves a short rune sequence. When the correct marked glyphs are lit in order, it hops down and joins.
- **Why it joins:** The guardian showed cleverness and patience.
- **Memorable:** A floating rune lights the shrine.
- **Hybrid fit:** A small unique challenge earns trust.
- **Feasible:** Uses three or four marked glyph objects and a simple order check.

**Animation needs**

- Idle and ear twitch; hop move; combat Insight Mark; Read Glyph trace; bonding rune draw; happy hop.

**Production considerations**

- **Model:** Low-moderate; small hare body with long ears.
- **Animation:** Low; ear secondary motion and hops.
- **VFX:** Low; rune sprites and soft glow.
- **Risk:** Readability of the rune mark on a small target; use a simple bright shape.
- **Reuse:** Aether reveal-object system and small-quadruped framework.

---

### 12.15 Creature #15 — Vastrel [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 15
- **Name:** Vastrel
- **Element:** Aether (single-element)
- **Species concept:** Sky whale
- **Body type:** Large floating flyer
- **Size:** Large
- **Combat role:** Support and controller
- **Recommended rarity:** Rare
- **Personality traits:** Serene, ancient, and knowing

**Appearance**

- **Colors:** Deep midnight blue back with a star-flecked mantle and a pale silver belly.
- **Features:** Long broad fins and a trailing veil-like tail.
- **Face:** Tiny calm eyes and a long gentle mouth line.
- **Silhouette:** Wide, majestic whale shape with long ribbons.
- **Elemental effects:** Faint constellations shimmer along the back with soft blue light.
- **Materials:** Smooth cloud-soft skin with pearly highlights.
- **From a distance:** A floating dark-blue whale with star patterns.
- **Roster difference:** Large and calm, unlike every other flyer.

**Personality**

- **Idle:** Glides slowly, hums low notes, and watches the land.
- **With guardian:** Lowers its head near the guardian and hums a greeting.
- **In danger:** Moves between the enemy and the guardian and sings.
- **With other creatures:** Lets small creatures shelter near its fins.
- **As the bond grows:** Glides low and surrounds the guardian with gentle light.

**Combat**

- **Role:** Support and controller. It protects the guardian's space.
- **Behavior:** Stays above the battlefield and sings soft fields.
- **Signature ability — Gravity Hush:** Vastrel sings a low note that forms a soft gravity field in an area. Enemies inside move slower, and knockback against the guardian is reduced.
- **Purpose:** Zone control and protection for the guardian.
- **Attack behavior:** Slow tail slap with light knockback.
- **Defense and movement:** Very slow; stays high above the fight.
- **Visual effects:** A soft blue field with star points and a clear edge.
- **Animation needs:** Song posture, field pulse, slow glide, tail slap, gentle turn.
- **Limitations and counterplay:** Short duration and cooldown. It deals no direct damage with its ability, and strong enemies resist the slow. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Reveal Path**

- **Objects:** Designated ancient mechanisms and hidden platforms.
- **Recognition:** A faint blue glow and a reveal icon show when Vastrel is near.
- **Action:** Vastrel sings a low note over the marked site.
- **Feedback:** Hidden platforms or paths shimmer into view, and an ancient door opens.
- **Limits:** Only marked Aether sites, with a fixed result. No free scanning.

**Bonding**

- **First encounter:** Drifting high over an ancient ruin.
- **Attracts attention:** Quiet and restored ancient places.
- **Likes:** Stars, silence, old stones, and gentle light.
- **Dislikes:** Loud noise and violence near ancient places.
- **Earning trust:** The player restores a marked ancient mechanism below the ruin.
- **Trust behavior:** Descends low and glides beside the guardian.
- **Distinctive interaction:** Star song: it shows slow constellations in the air.

**Recruitment**

- **Concept:** Special Recruitment. At an ancient Aether circle, the player reveals the marked mechanisms. Vastrel answers the restored shrine, descends, and joins.
- **Why it joins:** The guardian woke the old place again.
- **Memorable:** A vast sky whale lowers its head through the stars.
- **Hybrid fit:** A major discovery earns trust.
- **Feasible:** Reuses reveal states; no new system needed.

**Animation needs**

- Idle glide and hum; slow float; combat Gravity Hush; Reveal Path song; bonding descent and light; gentle turn.

**Production considerations**

- **Model:** High; large body and fins can be simple but must read well.
- **Animation:** High; slow soft-body motion adds cost.
- **VFX:** Moderate; star points and field.
- **Risk:** Large size and soft motion are costly on phones. Recommended simpler option: reduce it to medium-large size, use a simple fin rig, and keep the star field as a sprite. **[IDEA — NEEDS APPROVAL]**
- **Reuse:** Floating-creature base and Aether reveal-object system.

---

### 12.16 Creature #16 — Thermira [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 16
- **Name:** Thermira
- **Element:** Ember + Zephyr (dual-element)
- **Primary element:** Ember
- **Secondary element:** Zephyr
- **Species concept:** Sail-winged thermal glider
- **Body type:** Gliding quadruped
- **Size:** Medium
- **Combat role:** Mobility and controller
- **Recommended rarity:** Rare
- **Personality traits:** Proud, restless, and showy

**Appearance**

- **Colors:** Copper-orange back with a cream belly.
- **Features:** Large heat-sail membranes between the fore and hind legs, with glowing orange edges; a long tail with a small ember vent at the tip.
- **Face:** Sleek lizard head with bright confident eyes and a small crest.
- **Silhouette:** Low ready-to-spring body with open kite-like sails.
- **Elemental effects:** Heat shimmer and drifting embers from the sail edges.
- **Materials:** Fine leathery scales and thin translucent membranes.
- **From a distance:** A gliding orange diamond-winged lizard.
- **Roster difference:** Gliding sails and heat, unlike Cindrel's fox shape and the cool winds of the other Zephyr creatures.

**Personality**

- **Idle:** Basks with its sails half open and snaps at ember motes.
- **With guardian:** Flares its sails proudly and circles the guardian.
- **In danger:** Opens its sails to look large and hisses.
- **With other creatures:** Shows off its glides.
- **As the bond grows:** Rests with its sails near the guardian and shares warmth.

**Combat**

- **Role:** Mobility and controller. It repositions quickly and disrupts enemies.
- **Behavior:** Leaps and short-glides around the fight, away from Cindrel's ground dash.
- **Signature ability — Thermal Burst:** Thermira snaps its sails open and releases a cone of hot wind and embers forward. Enemies in the cone are pushed back and briefly staggered.
- **Purpose:** Create space, interrupt enemies, and help the guardian reposition.
- **Attack behavior:** Gliding tackle or ember bite.
- **Defense and movement:** Quick leaps and short glides; cannot fly for long.
- **Visual effects:** A clear cone of warm shimmering wind with small embers.
- **Animation needs:** Sail snap, crouch-leap, glide, landing, tail ember flare.
- **Limitations and counterplay:** Short cone, cooldown, and a landing pause that leaves it exposed. Heavy enemies resist the push. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Thermal Updraft**

- **Objects:** Designated Ember vents and warm braziers tied to marked air shafts.
- **Recognition:** Heat shimmer and an updraft icon show on the marked vent.
- **Action:** Thermira fans its warm sails over the vent and heats the air.
- **Feedback:** A warm rising column lifts the guardian or a glider to a high ledge.
- **Limits:** Only marked vents, with a fixed height and time. Combines Ember heat and Zephyr air.

**Bonding**

- **First encounter:** Sunning on a warm rock ridge and gliding between ledges.
- **Attracts attention:** Warm stones and an appreciative audience.
- **Likes:** Warm places, open heights, and showing off.
- **Dislikes:** Being ignored, cold water, and being held.
- **Earning trust:** The player watches its glides calmly and helps warm a marked vent.
- **Trust behavior:** Glides beside the guardian and shares the warmth of its sails.
- **Distinctive interaction:** A sail show: it opens its sails and loops above the guardian.

**Recruitment**

- **Concept:** Special Recruitment. Thermira wants to cross a wide ridge gap. The player warms the marked vents along the route so it can ride the rising air across. When the glide succeeds, it joins.
- **Why it joins:** The guardian helped it complete a proud flight.
- **Memorable:** A glowing lizard rides warm air across a canyon.
- **Hybrid fit:** A unique challenge earns trust, and the two elements work together.
- **Feasible:** Reuses warm-vent and updraft states with a glide animation.

**Animation needs**

- Idle bask; walk and short glide; combat Thermal Burst; Thermal Updraft sail fan; bonding sail show; landing.

**Production considerations**

- **Model:** Moderate; sail membranes need clean edges.
- **Animation:** High; wing and body motion must stay simple.
- **VFX:** Moderate; heat shimmer can be costly on phones.
- **Risk:** Glide and sail rig are complex. Simpler option: two simple sail meshes with one bone each, and a light sprite shimmer. **[IDEA — NEEDS APPROVAL]**
- **Reuse:** Shared quadruped base with added sails and the dual-element object framework.

---

### 12.17 Creature #17 — Miraine [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 17
- **Name:** Miraine
- **Element:** Tide + Aether (dual-element)
- **Primary element:** Tide
- **Secondary element:** Aether
- **Species concept:** Mirror-crest river serpent
- **Body type:** Serpentine semi-aquatic
- **Size:** Medium
- **Combat role:** Support and decoy specialist
- **Recommended rarity:** Rare
- **Personality traits:** Elegant, aloof, and observant

**Appearance**

- **Colors:** Deep teal-blue smooth scales with a silver-white belly.
- **Features:** A polished mirror-like crest fin along the head and back; a long ribbon body with small fins.
- **Face:** Narrow calm eyes and a serene expression.
- **Silhouette:** Flowing S-curve with a tall reflective crest.
- **Elemental effects:** Faint watery shimmer and light flecks around the crest.
- **Materials:** Glossy scales and a glassy crest.
- **From a distance:** A long teal serpent with a bright silver crest.
- **Roster difference:** Serpentine body and reflective crest, unlike all other Tide creatures.

**Personality**

- **Idle:** Coils in shallow water, watches reflections, and adjusts its crest.
- **With guardian:** Watches from a short distance and stays near.
- **In danger:** Flicks its crest and distracts the enemy.
- **With other creatures:** Aloof but calm; tolerates their company.
- **As the bond grows:** Approaches closer and shows calm reflections to the guardian.

**Combat**

- **Role:** Support and decoy specialist. It misdirects enemies.
- **Behavior:** Stays at mid-range and creates openings.
- **Signature ability — Mirror Veil:** Miraine raises its crest and forms a shimmering water-image copy of the guardian nearby. The copy draws enemy attention for a short time. It cannot attack and breaks after one hit or when the effect ends.
- **Purpose:** Distract enemies, create openings, and protect the guardian.
- **Attack behavior:** A thin water whip from the tail.
- **Defense and movement:** Glides quickly in water and on wet ground; slower on dry land.
- **Visual effects:** A translucent guardian-shaped water figure with a silver ripple. It is clearly not the real guardian.
- **Animation needs:** Crest raise, ripple, decoy appear, water whip, glide.
- **Limitations and counterplay:** One decoy, short duration, and cooldown. Strong enemies may ignore the decoy. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Reflect**

- **Objects:** Designated water mirrors, reflective pools, and Aether inscriptions.
- **Recognition:** A silver ripple and a reflect icon show on the marked pool.
- **Action:** Miraine hovers over the pool and flashes its crest.
- **Feedback:** Hidden symbols or a hidden path appear, and an ancient mechanism hums.
- **Limits:** Only marked pools. No generic mirror rendering.

**Bonding**

- **First encounter:** In a still pool beneath an old ruin, watching hidden reflections.
- **Attracts attention:** Calm, soft light, and careful observation.
- **Likes:** Still water, mirrors, and quiet.
- **Dislikes:** Muddy water and loud noise.
- **Earning trust:** The player restores water to the marked pool and reads its hidden inscription.
- **Trust behavior:** Coils near the guardian and shares calm reflections.
- **Distinctive interaction:** A mirror gift: it shows a small reflected image of the guardian's companion.

**Recruitment**

- **Concept:** Special Recruitment. An ancient water mirror is dry. The player redirects marked water to the pool and activates the mirror. Miraine appears in the restored reflection and joins.
- **Why it joins:** The guardian restored the mirror pool.
- **Memorable:** A hidden crest appears in the water's reflection.
- **Hybrid fit:** A discovery and puzzle earn trust, and both elements work together.
- **Feasible:** Reuses water-flow and reveal states.

**Animation needs**

- Idle coil and look; glide and swim; combat Mirror Veil; Reflect crest flash; bonding curl; water whip.

**Production considerations**

- **Model:** Moderate; serpent body with several bones and a flat crest.
- **Animation:** Moderate-high; smooth body motion.
- **VFX:** Low-moderate; decoy needs a simple effect.
- **Risk:** The decoy must reuse the guardian silhouette and a simple hit marker. Simpler option: a water-smoke decoy with a clear outline, not a full character copy. **[IDEA — NEEDS APPROVAL]**
- **Reuse:** Floating-creature base and water/reveal object systems.

---

### 12.18 Creature #18 — Cairngrove [RECOMMENDATION — NEEDS APPROVAL]

**Identity**

- **Number:** 18
- **Name:** Cairngrove
- **Element:** Bloom + Terra (dual-element)
- **Primary element:** Terra
- **Secondary element:** Bloom
- **Species concept:** Root-and-stone guardian
- **Body type:** Heavy quadruped
- **Size:** Large
- **Combat role:** Defender and controller
- **Recommended rarity:** Rare
- **Personality traits:** Gentle, ancient, kind, and slow to act

**Appearance**

- **Colors:** Weathered grey-brown stone with thick living roots, soft green leaves, and small white blossoms.
- **Features:** A round bear-like heavy body, broad paws, and a short tail of trailing roots.
- **Face:** Small kind eyes under a root brow and a calm expression.
- **Silhouette:** Heavy rounded shape with a leafy crown and root feet.
- **Elemental effects:** Soft leaf sway, drifting petals, and a warm earth glow between the roots.
- **Materials:** Rough stone, fibrous roots, and soft mossy leaves.
- **From a distance:** A walking hill of root-wrapped stone with blossoms.
- **Roster difference:** Covered in living roots, unlike the pure stone Craggoth and the kiln shell of Magmarrow.

**Personality**

- **Idle:** Dozes with tiny sprouts on its back; its slow breath moves the leaves.
- **With guardian:** Lowers its head and offers a blossom.
- **In danger:** Steps in front and spreads its roots, calm and steady.
- **With other creatures:** Lets small creatures nest in its back.
- **As the bond grows:** Grows a small blossom near the guardian and walks slowly beside it.

**Combat**

- **Role:** Defender and controller. It protects and binds enemies.
- **Behavior:** Stands at the front and controls a short line with roots.
- **Signature ability — Root Rise:** Cairngrove presses a forepaw into the ground and sends roots along a short line in front. Roots briefly bind and slow enemies in that area and raise a low root-stone barrier for cover.
- **Purpose:** Control space and protect the guardian.
- **Attack behavior:** Heavy paw slam.
- **Defense and movement:** Very slow; turns slowly.
- **Visual effects:** Green-brown roots rise with small blossoms and a clear ground line.
- **Animation needs:** Paw press, root rise, heavy walk, paw slam, blossom open.
- **Limitations and counterplay:** Short line, short duration, and cooldown. The barrier can be broken or avoided. Values are not set. **[IDEA — NEEDS APPROVAL]**

**Exploration — Rootway**

- **Objects:** Designated root anchors, broken stone gaps, and cracked barriers.
- **Recognition:** A leaf-and-stone icon and a warm glow show on the marked anchor.
- **Action:** Cairngrove presses a paw and grows roots across the gap or through the crack.
- **Feedback:** Roots weave a stable bridge or open a passage with stone and blossom.
- **Limits:** Only marked anchor sites, with fixed results. Combines Bloom growth and Terra stone work.

**Bonding**

- **First encounter:** Resting half-dormant in a ruined grove.
- **Attracts attention:** Patience and life returning to the grove.
- **Likes:** Quiet, growing things, and gentle rain.
- **Dislikes:** Harsh noise, rushing, and harm to plants.
- **Earning trust:** The player clears debris and helps a marked root anchor grow in the grove.
- **Trust behavior:** Grows blossoms on its shoulder when the guardian is near.
- **Distinctive interaction:** A blossom offering: it grows a tiny flower near the guardian.

**Recruitment**

- **Concept:** Special Recruitment. The ruined grove is silent. The player clears the marked root anchor and stone gap with existing interactions. Cairngrove wakes, sees the green returning, and joins.
- **Why it joins:** The guardian helped the grove live again.
- **Memorable:** The sleeping hill opens its eyes as flowers bloom.
- **Hybrid fit:** Restoration and care earn trust, and both elements work together.
- **Feasible:** Reuses Bloom grow anchors and Terra stone states.

**Animation needs**

- Idle rest and leaf sway; heavy walk; combat Root Rise; Rootway paw press; bonding blossom; wake.

**Production considerations**

- **Model:** High; stone body plus many roots and leaves.
- **Animation:** Moderate; heavy rig with a few root motion bones.
- **VFX:** Low; petals and soft earth glow.
- **Risk:** Root and blossom detail can grow costly. Simpler option: fewer large root shapes and blossoms as texture with a few small meshes. **[IDEA — NEEDS APPROVAL]**
- **Reuse:** Heavy-quadruped framework and the dual Bloom/Terra object systems.

---

### 12.19 Rarity framework [RECOMMENDATION — NEEDS APPROVAL]

No rarity framework existed before this update. This is a simple three-tier recommendation.

| Tier | Meaning | Rough count in the roster |
|---|---|---:|
| Common | Easy to find in its habitat, light bonding loop, simple role. Useful for a long time. Examples: Cindrel, Rillen, Spriggle, Quarrix. | 6 |
| Uncommon | Lives in a specific place or needs a small exploration step to find. More specialized role or a short encounter. Examples: Magmarrow, Nerith, Craggoth, Skywhisk, Glyphix. | 8 |
| Rare | Tied to a special encounter, a shrine, or an ancient place. Distinctive role, not automatically stronger. Examples: Vastrel, Thermira, Miraine, Cairngrove. | 4 |

**Rarity rules**

- Rarity shows how hard a creature is to find and earn, not how strong it is.
- Rarity is not a power level. A Common creature stays useful at every stage of the game.
- Dual-element creatures are not automatically Rare or stronger. They have specialized roles.
- There are no loot boxes, gacha, or paid random recruitment. Every creature is earned through exploration, encounters, and trust.
- Recommended counts: Common 6, Uncommon 8, Rare 4. Total 18.
- Rarity encounter weights are not needed if creatures appear in fixed places. The team may decide on weights later. **[IDEA — NEEDS APPROVAL]**
- Final rarity assignments need team approval. See Section 12.23.

### 12.20 Roster balance and diversity review

**Combat role spread**

| Role group | Creatures |
|---|---|
| Agile and ranged attackers | Cindrel (01), Brinetail (06) |
| Heavy attacker | Quarrix (11) |
| Defenders and area blockers | Magmarrow (02), Craggoth (10), Cairngrove (18) |
| Healers | Rillen (04), Spriggle (07) |
| Supports | Brasque (03), Glyphix (14), Miraine (17), Dandelune (09), Vastrel (15) |
| Controllers | Nerith (05), Briarback (08), Skywhisk (13) |
| Mobility specialists | Skirril (12), Thermira (16) |

**Diversity checks**

- **Body shapes:** Grounded quadrupeds (Cindrel, Quarrix, Glyphix, Briarback), semi-aquatic quadrupeds (Rillen, Brinetail), heavy quadrupeds and knuckle-walkers (Magmarrow, Craggoth, Cairngrove), one gliding quadruped (Thermira), one small biped hopper (Spriggle), one six-legged insect (Brasque), one jellyfish (Nerith), one floating seed spirit (Dandelune), flyers (Skirril, Skywhisk, Vastrel), and one serpent (Miraine). No two creatures share the same silhouette family without a clear difference in size, movement, or material.
- **Personalities:** Each creature has a different four-trait mix. No two creatures share the same full personality set. Playfulness, curiosity, or bravery from Cindrel appear only as secondary notes elsewhere.
- **Signature abilities:** No two creatures share the same ability function. Ember Dash is a ground pass. Razor Ripple is a line projectile. Slate Slam is a leaping line shockwave. Cyclone is a moving deflector. Each ability has a different read and purpose.
- **Recruitment:** Most creatures use Bonding and Friendship with different small activities. Glyphix, Vastrel, Thermira, Miraine, and Cairngrove use Special Recruitment with short shrine, glide, puzzle, or grove events. No recruitment is only repeated button pressing.
- **Elements:** All six elements have combat, exploration, and restoration roles. No element is a strict upgrade of another. Elemental interactions stay situational. See Section 11 and Section 12.21.
- **Dual-element gifts:** Each dual-element creature has a specialized role. Thermira moves and disrupts. Miraine distracts. Cairngrove defends and controls. None has higher raw power by default.
- **Collection purpose:** Every creature has a clear reason to collect it: a combat role, an exploration interaction, a personality, and a place in the world.
- **Single-element value:** Single-element creatures cover every core role, including healer, heavy attacker, defender, controller, and mobility. Dual-element creatures add options, not replacements.

### 12.21 World restoration roles by element

| Element | Restoration contribution | Example objects |
|---|---|---|
| Ember | Relights braziers, kilns, and warm places. | Old braziers, cold kilns, Ember vents |
| Tide | Restores streams, pools, and water systems. | Blocked channels, dry pools, water gates |
| Bloom | Regrows plants, soil, and groves. | Dry soil, wilted groves, seed anchors |
| Terra | Stabilizes and reopens stone paths and old structures. | Loose boulders, cracked rock, stone anchors |
| Zephyr | Restarts wind vents and air currents. | Windmills, weathervanes, updraft vents |
| Aether | Reveals and reactivates ancient places and mechanisms. | Rune stones, mirror pools, ancient shrines |

- Dual-element creatures combine two of these roles. Thermira warms air vents. Miraine restores water mirrors. Cairngrove reopens overgrown stone paths.
- Restoration uses the same exploration interaction framework. It does not add a separate system. See Section 14 for world progression.
- Restoring an area should change how it looks and sounds. The world should show the player's effort. See Section 16 and Section 17.
- The exact restoration objects and rewards are open. **[IDEA — NEEDS APPROVAL]**

### 12.22 Production and mobile performance [RECOMMENDATIONS — NEEDS APPROVAL]

**Shared production approach**

- **Skeletons:** Share bases where anatomy fits: small quadruped (Cindrel, Glyphix, Quarrix), heavy quadruped (Magmarrow, Craggoth, Cairngrove), semi-aquatic quadruped (Rillen, Brinetail), small flyer (Skirril), floating creature (Nerith, Dandelune, Skywhisk, Vastrel), serpent (Miraine), small biped (Spriggle), insect (Brasque), gliding quadruped (Thermira).
- **Animation frameworks:** Use shared sets for idle, move, hit, rest, ability cast, and bonding reaction. Add species-specific timing, weight, and a few unique moves.
- **Materials:** Use a small set of shared material types: fur, scales, stone, plant, membrane, and glow accents. Element color is shown with masks and simple emissive parts.
- **VFX:** Keep effects short, local, and low-density. Use sprite sheets and simple meshes. Cap full-screen flashes. Avoid many transparent layers at once.
- **Interaction systems:** Use one shared framework for compatible objects: marker, prompt, creature animation, state change, saved state. Each element has its own object type and rules.
- **Budgets:** Polygon, texture, and animation budgets are not set. They must be set by the team for mid-range phones. The aim is clear silhouettes first, then detail.

**Higher-risk creatures and simpler options**

| Creature | Risk | Simpler option |
|---|---|---|
| Vastrel (15) | Large body and soft motion | Medium-large scale, simple fin rig, sprite star field |
| Cairngrove (18) | Many roots and blossoms | Fewer large root shapes, blossoms as texture with a few meshes |
| Miraine (17) | Reflective crest and decoy copy | Flat crest material, water-outline decoy that reuses the guardian silhouette |
| Thermira (16) | Sail membranes and glide rig | Two simple sail meshes with one bone each |
| Dandelune (09) | Fluffy alpha particles | Soft mesh puff with a few seed cards |
| Nerith (05) | Transparent body and ribbons | Simple alpha bell with three ribbon bones |

- None of these risks is a reason to remove a creature's identity. The team should test them on real phones and adjust detail, not design, first. **[ASSUMPTION]**

### 12.23 Open roster details [IDEA — NEEDS APPROVAL]

- Approval of the recommended designs for creatures 02–18, including names, species, appearances, personalities, abilities, body types, sizes, and rarity assignments.
- Approval of the recommended rarity framework (Common, Uncommon, Rare) and the rarity counts.
- Approval of the Cindrel recommendations in Section 12.1.
- Prototype and balance testing for all 18 signature abilities: damage, cooldowns, ranges, durations, speeds, and timing windows.
- Final compatible object lists, prompt display, and saved states for all exploration abilities.
- Final recruitment encounter details, hints, and rules for Bonding and Friendship and for the five Special Recruitment creatures (Glyphix, Vastrel, Thermira, Miraine, Cairngrove).
- Starter creature selection. It is not decided. Cindrel is **not** confirmed as the starter.
- Team size, companion slots, and switching rules. See Section 9 and Section 13.
- Final art production specifications, polygon and texture budgets, and decisions on the high-risk creatures in Section 12.22.
- Final bonding method, bond levels, and trust display. See Section 14.
- Final ability upgrade rules and creature progression values. See Section 14.
- Whether enemies use the six elements. See Section 11.

---

## 13. Combat

Combat is a basic part of the first release. It supports exploration and creature collection. It is not the main focus of the game.

**Combat goals**

- Easy to learn in a few minutes.
- Clear feedback: the player sees what happened and why.
- Creature and element choice matter. Different creatures and elements suit different enemies and situations.
- Short battles that fit mobile play sessions.

**Combat model — DECIDED: real-time combat**

The team has selected **real-time combat**. This decision replaces the earlier turn-based proposal. Turn-based combat is no longer part of the design.

**Combat principles (approved)**

1. **Direct control.** The player directly controls their character (the guardian) during combat.
2. **Companion creature.** A companion creature fights alongside the player.
3. **Creature abilities.** The player can activate creature abilities during combat.
4. **Skill focus.** Combat emphasizes movement, timing, dodging, positioning, and ability selection.
5. **Distinct roles.** Every creature should have a distinct combat role and abilities.
6. **Touchscreen first.** Controls must be designed for touchscreens on Android and iOS, with mobile-friendly movement and accessible combat buttons.
7. **Small-team friendly.** The combat system must be achievable for a small development team. Keep the rules small, clear, and easy to test.

**Elemental interactions in combat — DECIDED**

- Combat uses situational elemental interactions, not a rigid elemental weakness chart. See Section 11.
- Elemental effectiveness depends on the individual abilities, the enemy's behavior, and the environmental circumstances.
- A companion creature's element is one factor in a fight, together with movement, timing, dodging, positioning, and ability selection.
- No creature should win a fight only because of its element.

**Documented creature combat abilities — roster summary**

All 18 creatures have a combat role and a signature ability in Section 12. Cindrel's Ember Dash is approved. The other 17 are recommendations that need approval.

| Creature | Role | Signature ability |
|---|---|---|
| Cindrel | Agile attacker | Ember Dash |
| Magmarrow | Defender / area blocker | Hearth Bulwark |
| Brasque | Support / controller | Lumen Burst |
| Rillen | Healer / support | Cleansing Spring |
| Nerith | Controller | Undertow |
| Brinetail | Agile ranged attacker | Razor Ripple |
| Spriggle | Healer | Bloomburst |
| Briarback | Controller / trapper | Briar Patch |
| Dandelune | Support / controller | Lullaseed |
| Craggoth | Defender | Stonewall |
| Quarrix | Heavy attacker | Slate Slam |
| Skirril | Mobility support | Gale Ring |
| Skywhisk | Controller | Cyclone |
| Glyphix | Support | Insight Mark |
| Vastrel | Support / controller | Gravity Hush |
| Thermira | Mobility / controller | Thermal Burst |
| Miraine | Support / decoy | Mirror Veil |
| Cairngrove | Defender / controller | Root Rise |

- Dual-element creatures are not automatically stronger. Their roles are specialized, not superior. See Section 12.20.
- Full ability descriptions, visuals, animation needs, and counterplay: Section 12.
- Damage, cooldown, range, speed, duration, and timing values for every ability are not set. They need combat-system testing. **[IDEA — NEEDS APPROVAL]**

**Cindrel: Ember Dash [APPROVED concept; values open]**

- **Role:** agile Ember attacker that closes distance quickly.
- **Ability:** Cindrel dashes toward an enemy and leaves a short-lived trail of glowing embers.
- The guardian activates Ember Dash during real-time combat.
- Full design, readability rules, and counterplay: Section 12.1.

**Draft combat flow [IDEA — NEEDS APPROVAL]**

This is a proposal for how a fight can work. It is not approved yet.

1. The player meets an enemy while exploring.
2. Combat starts. The player moves, attacks, dodges, and positions the guardian. The companion creature fights alongside.
3. The player selects and activates creature abilities at the right time.
4. The fight ends when the enemy is defeated or the player retreats or falls.

**Combat controls on touchscreens — not final [IDEA — NEEDS APPROVAL]**

- The player moves with the left virtual stick from Section 6.2.
- Combat needs clear buttons for attack, dodge, and creature abilities.
- The number, size, and layout of these buttons are not decided yet.
- Buttons must be easy to reach with the thumbs and large enough to press during action.
- Buttons should have clear icons and clear visual feedback.
- Players should be able to change button size and position. This helps players with different hand sizes and needs.
- The camera from Section 6.1 must still work during combat without blocking the buttons.

**Combat implementation details — open [IDEA — NEEDS APPROVAL]**

The following details are not approved yet. Do not treat them as final.

- The exact attack and dodge controls.
- The number and layout of ability buttons.
- Whether combat starts in the open world or in a separate combat space.
- How the companion creature acts: automatic actions, player commands, or both.
- Whether the player can switch the companion creature during combat.
- How much the guardian fights directly compared with the companion creature.
- Enemy behaviours, attack patterns, and movement.
- How elemental interactions are calculated and shown to the player.
- Balance values: health, damage, cooldowns, speeds, and timing windows.
- How losing a fight works. For example, the player returns to a safe point. **[ASSUMPTION]**
- How the companion creature recovers after a fight. **[ASSUMPTION]**

**Combat design rules**

- Keep the rule set small. A small team must be able to build, test, and balance it.
- Prefer a few clear, readable actions over many complex systems.
- Every creature must have a distinct combat role. All 18 roles are documented in Section 12. Cindrel's is approved. The other 17 are recommendations that need approval. **[IDEA — NEEDS APPROVAL]**
- Enemies are creatures or forces damaged by the Great Withering. **[IDEA — NEEDS APPROVAL]**
- The player can see enemy strength before a fight starts. **[IDEA — NEEDS APPROVAL]**
- Combat must stay readable on a phone screen. The player must see the guardian, the companion, the enemy, and danger warnings clearly. **[ASSUMPTION]**
- Combat should fit short mobile play sessions.

**Enemy types — first region**

The first region needs a **small number of enemy types**. The target is three to four basic enemy types. **[IDEA — NEEDS APPROVAL]**

| Enemy role | Purpose | Design status |
|---|---|---|
| Basic enemy | Teaches the combat basics | Open — needs concept |
| Ranged or evasive enemy | Rewards using different creatures | Open — needs concept |
| Strong enemy | A mini-boss or roadblock | Open — needs concept |
| Withering force | Linked to the story and restoration | Open — needs concept |

---

## 14. Progression

Everwild has two kinds of progression: the **guardian** and the **creatures**.

**Guardian progression**

- The guardian earns experience from exploration, collection, bonding, special recruitment, quests, and battles.
- Higher guardian levels unlock new features or improve the guardian. Details are open. **[IDEA — NEEDS APPROVAL]**
- The guardian gains new tools that help with exploration. Examples: better movement or new ways to use creature abilities. **[IDEA — NEEDS APPROVAL]**

**Creature progression**

- Creatures earn experience in battle and from use.
- Creatures learn or improve abilities as they grow. Details are open. **[IDEA — NEEDS APPROVAL]**
- Bonding and trust are part of creature progression. Bonding levels, stages, and numbers are not set yet. **[IDEA — NEEDS APPROVAL]**
- Does a higher bond unlock new abilities, new interactions, or other rewards? Not decided. **[IDEA — NEEDS APPROVAL]**
- Do creatures evolve or change form? Not decided. **[IDEA — NEEDS APPROVAL]**

**World progression**

- Restoring parts of the world is a visible sign of progress.
- World progression happens inside the open world. The player sees the changes when they return to a restored area.
- Each restored area can open new paths, creatures, or quests. **[IDEA — NEEDS APPROVAL]**
- Discovering new environments, creatures, and places counts as progress. How the game shows this is open. **[IDEA — NEEDS APPROVAL]**

**Progression rules**

- Progress must be clear to the player. Show what was gained after each step.
- No pay-to-win. No paid shortcuts that skip the game.
- The player should never feel punished for exploring.

**Saving progress**

- The game saves progress automatically. **[ASSUMPTION]**
- The player can have at least one save slot. More slots are optional. **[IDEA — NEEDS APPROVAL]**
- The save file stores: guardian progress, collected creatures, bonding progress for each creature, quest progress, restored areas, and position. **[ASSUMPTION]**
- Saving must work offline and must not lose data if the app closes. This is a hard requirement.

---

## 15. Story Premise

> **Draft story. This is not final canon.**

A mysterious event called the **Great Withering** disrupted the natural balance of the continent.
Parts of the world lost their energy. Creatures moved, changed, or went into hiding. Some places became dangerous.

The player becomes a **guardian**. A guardian helps the land and the creatures recover.
The player discovers creatures, earns their trust, and uses their abilities to restore parts of the world.

**Tone**

- Hopeful, not dark.
- Mystery and wonder instead of fear.
- The player is a helper, not a soldier.

**Guided questions for the writers [NEEDS APPROVAL]**

- What caused the Great Withering? The cause is **not decided**.
- Who or what is a guardian? The role is **not fully defined**.
- Is there a main villain, an organization, or no villain at all? **Not decided**.
- How do the creatures and the six elements connect to the story? **Not decided**.
- How much story is told in the first release? **Not decided**.

**Story rules for this stage**

- Do not treat this premise as final canon.
- Do not design final creature names or story details until the team approves the premise.
- Keep the first release story short and clear. It needs to fit a small questline.

---

## 16. Art Direction

**Visual direction — DECIDED: Premium Stylized Fantasy 3D**

- Everwild uses **Premium Stylized Fantasy 3D**. Realistic graphics are not the goal.
- Readable shapes and colors so players can find paths, creatures, and points of interest.
- A clear visual difference between healthy places and places damaged by the Great Withering.
- Restoring an area should be easy to see: more color, more life, more light. **[IDEA — NEEDS APPROVAL]**

**Creature art direction — DECIDED: Premium Stylized Fantasy 3D**

- Creatures should have expressive faces.
- Creatures should have recognizable silhouettes.
- Creatures should have detailed materials.
- Creatures should have natural movement.
- Creatures should have carefully designed elemental effects.
- Avoid cheap plastic-toy appearances.
- Avoid excessive visual effects.
- Optimize visual effects and materials for Android and iOS.

**Creature anatomy — DECIDED: Balanced proportions**

- Creatures use balanced proportions.
- Slightly exaggerated expressive features are allowed while keeping believable anatomy.
- Each species should have anatomy appropriate to its body type, movement, and abilities.
- Small, quadrupedal, heavy, flying, aquatic, and mystical creatures should each have distinct anatomical characteristics.
- Animations must respect each creature's anatomy, weight, and movement style.
- Avoid repetitive silhouettes and identical body proportions across the roster.

**Animation — direction and open details**

- **Decided:** creatures have natural movement. Animations must respect each creature's anatomy, weight, and movement style.
- Each creature should move in a way that is easy to recognize during exploration and combat. **[IDEA — NEEDS APPROVAL]**

Open animation details **[IDEA — NEEDS APPROVAL]**:

- The number and length of animations for each creature.
- The rigging and animation method.
- Animation budgets for mobile performance.
- How animations are shared between creatures for combat, exploration, and bonding.
- How expressions and personalities are shown through animation.

**Performance goals**

- Graphics must fit mid-range phones.
- Visual effects and materials must be optimized for Android and iOS.
- Use a clean, readable style that ages well and is cheaper to produce than realistic art.

**Open art questions [NEEDS APPROVAL]**

- Overall color palette and mood.
- Guardian character style.
- How the Great Withering looks and feels.
- Final production art, material details, and elemental effect designs for the 18 documented creature concepts. Only Cindrel's creature design is approved. See Section 12.
- Exact rendering details for the Premium Stylized Fantasy 3D direction, for example how stylized textures and lighting are made. **[IDEA — NEEDS APPROVAL]**

---

## 17. Audio Direction

**Audio goals**

- Music and sound should support a calm, adventurous, and hopeful feeling.
- Each area should have its own mood.
- Damaged areas should sound quiet or thin. Restored areas should sound full and alive. **[IDEA — NEEDS APPROVAL]**
- Creatures need clear, friendly sounds that help the player recognize them.
- Important actions need clear sound feedback, for example: bonding with or recruiting a creature, using an ability, winning a battle.

**Open audio questions [NEEDS APPROVAL]**

- Music style and instruments.
- Voice-over: none is planned for the first release. **[ASSUMPTION]**
- How much sound content the first region needs.

---

## 18. First-Release Scope

The first playable version is a small, complete slice of the game.
It proves the core idea: explore, collect, use creature abilities, and restore the world.

**In scope**

| Feature | Target |
|---|---|
| Playable area | One region of the continent. This is a slice of the seamless open world, not the full continent. |
| Creatures | 18 original creatures: 15 single-element (Ember 3, Tide 3, Bloom 3, Terra 2, Zephyr 2, Aether 2) and 3 dual-element (Ember + Zephyr, Tide + Aether, Bloom + Terra). All 18 slots have complete design profiles in Section 12. Cindrel (Section 12.1) is approved. The other 17 profiles are recommendations that need approval. See Section 12.23. |
| Elements | Six elements: Ember, Tide, Bloom, Terra, Zephyr, and Aether (Section 11) |
| Creature art, anatomy, and animation | Premium Stylized Fantasy 3D; balanced proportions; animations that respect anatomy, weight, and movement style (Section 16) |
| Enemy types | A small number (target: three to four) |
| Story | One short questline |
| Combat | Basic real-time combat with the guardian and a companion creature, using situational elemental interactions (Section 13) |
| Collection | Hybrid Bonding and Recruitment System (Section 9), with a simple journal. Bonding details stay basic for the first release. **[IDEA — NEEDS APPROVAL]** |
| Progression | Simple progression for the guardian and creatures |
| Saving | Save and load progress |
| Platforms | Android and iOS |
| Players | Single player only |

**Out of scope for the first release**

- Multiplayer
- Trading
- Breeding
- Live-service systems, battle passes, or seasonal content
- Online accounts
- In-app purchases that affect gameplay balance

**Scope rules**

- Do not add features that are not needed to prove the core loop.
- The first release must be finishable and stable before new features are added.
- Every feature in the table above needs a clear owner and a test plan before production starts. **[IDEA — NEEDS APPROVAL]**
- Combat in the first release uses the real-time model in Section 13. Turn-based combat is not in scope.
- The first release uses the one seamless open world structure from Section 8. It does not include the whole continent. The rest of the continent is future work.
- The first release includes all six elements and targets the 18-creature roster in Section 12. All 18 roster slots have documented creature profiles. Cindrel is approved (Section 12.1). The other 17 profiles and the remaining recommendations must be approved before art production starts. **[IDEA — NEEDS APPROVAL]**

---

## 19. Future Possibilities

These ideas are **not planned** for the first release. They are only possibilities for later. Each one needs approval and its own plan. **[IDEA — NEEDS APPROVAL]**

- More of the enormous continent, beyond the first playable region. The long-term goal is one seamless open world across the whole continent.
- More creatures beyond the first 18.
- More elements beyond the six elements in the first release.
- Deeper exploration puzzles that use creature abilities and elemental applications.
- A larger story that answers the open questions about the Great Withering.
- More ways to restore the world and make it change visually.
- Optional online features. Multiplayer, trading, and breeding remain out of scope until the team decides otherwise for a later product.

---

## 20. Open Decisions

This section separates **finalized design decisions** from **unresolved implementation details**. Only the items in the first table are decided. Every item in the second table is still open and must not be treated as final.

**Finalized decisions**

| Decision | Decision details | Section |
|---|---|---|
| Platforms | Android and iOS | 2 |
| Camera and exploration | Third-person camera and free exploration | 6 |
| Combat model | Real-time combat. The player directly controls the guardian, and a companion creature fights alongside. | 13 |
| World structure | One seamless open world across one enormous fantasy continent | 8 |
| First-release world scope | One region of the continent, not the full continent | 18 |
| Visual direction | Premium Stylized Fantasy 3D | 16 |
| Creature art direction | Expressive faces, recognizable silhouettes, detailed materials, natural movement, and carefully designed elemental effects. Avoid cheap plastic-toy appearances and excessive visual effects. Optimize effects and materials for Android and iOS. | 16 |
| Creature anatomy | Balanced proportions. Slightly exaggerated expressive features with believable anatomy. Distinct anatomy for each body type. Animations respect anatomy, weight, and movement style. | 16 |
| Creature acquisition | Hybrid Bonding and Recruitment System (Bonding and Friendship, and Special Recruitment) | 9 |
| Elemental system | Six elements: Ember, Tide, Bloom, Terra, Zephyr, and Aether. Situational interactions, not a rigid weakness chart. Elemental effectiveness depends on individual abilities, enemy behavior, and environmental circumstances. All elements have uses in combat, exploration, and world restoration. | 11 |
| Creature element identities | Most creatures have one primary element. A small minority have two elements, with a primary and a secondary element. Dual-element creatures give distinctive interactions, not automatically greater power. Single-element creatures stay valuable and viable. | 11 |
| Roster targets | Target of 18 original creatures: 15 single-element and 3 dual-element. Single-element distribution: Ember 3, Tide 3, Bloom 3, Terra 2, Zephyr 2, Aether 2. Dual-element combinations: Ember + Zephyr, Tide + Aether, Bloom + Terra. | 12 |
| Cindrel — identity | Creature #01: Cindrel. Single-element Ember, fox-like quadruped, medium-small size. Agile attacker combat role. Personality: playful, curious, brave, and loyal. Starter status is not decided. | 12.1 |
| Cindrel — appearance | Natural russet-orange fur, a tail with a glowing flame at its tip, subtle glowing ember markings on the shoulders and legs, warm expressive eyes, and a recognizable fox-like silhouette. Balanced medium-small proportions and functional quadruped anatomy. The flame brightens in combat and softens at rest. The markings stay subtle so the fur, face, and silhouette stay readable. | 12.1 |
| Cindrel — combat ability | Ember Dash: a fast dash toward an enemy that leaves a short-lived trail of glowing embers. Damage, cooldown, range, speed, and timing values are open and need combat testing. | 12.1 |
| Cindrel — exploration ability | Ignite: lights designated compatible objects such as unlit torches, campfires, and Ember-powered mechanisms. It does not burn other objects or scenery. | 12.1 |

**Unresolved implementation details [IDEA — NEEDS APPROVAL]**

| # | Item | Status |
|---|---|---|
| 1 | Game engine and tools | Open |
| 2 | Size of the first playable region and the full continent | Open |
| 3 | Environments (biomes) for the first playable region | Open |
| 4 | Technical approach for seamless travel (background loading, world streaming, level of detail, mobile optimization) | Open — under investigation |
| 5 | Approval of recommended designs for creatures 02–18: names, species, visual concepts, personalities, body types, and sizes | Open |
| 6 | Approval of recommended combat roles, signature abilities, exploration abilities, and restoration roles for creatures 02–18 (Cindrel is approved) | Open |
| 7 | Exact rules for situational elemental interactions, and how the game shows them to the player | Open |
| 8 | Element icons, colors, and how elements appear on creatures and in the journal | Open |
| 9 | Whether enemies also use the six elements | Open |
| 10 | Approval of the recommended rarity framework (Common, Uncommon, Rare) and the rarity assignment of each creature | Open |
| 11 | Approval and implementation details of each creature's bonding or Special Recruitment encounter | Open |
| 12 | Starter creature, if the first release has one (Cindrel's starter status is not decided) | Open |
| 13 | Bonding method, bonding levels, and how trust is shown | Open |
| 14 | Number of creatures the player can carry, and how the companion is chosen | Open |
| 15 | Whether creatures evolve or change form | Open |
| 16 | Guardian and creature progression numbers and rewards | Open |
| 17 | Enemy concepts | Open |
| 18 | Combat controls: attack, dodge, and ability buttons | Open |
| 19 | Companion behaviour and switching during combat | Open |
| 20 | Creature and enemy health, defense, and damage statistics (needs combat testing) | Open |
| 21 | Detailed art style beyond Premium Stylized Fantasy 3D, color palette, and audio style | Open |
| 22 | Guardian character style, and how the Great Withering looks and feels | Open |
| 23 | Final production art, material details, and elemental effect designs for the 18 creature concepts (beyond Cindrel's approved design) | Open |
| 24 | Animation production details: final animation count per creature, rigging methods, and mobile budgets | Open |
| 25 | Story details and the cause of the Great Withering | Open |
| 26 | Target age rating | Open |
| 27 | Behavior, bonding, recruitment, rarity, and animation recommendations for all 18 creatures (including Cindrel's recommendations) | Open — recommendations need approval |
| 28 | Numerical values for each signature ability: damage, cooldown, range, speed, duration, and timing windows | Open — needs combat testing |
| 29 | Targeting and counterplay implementation details for signature abilities (including Ember Dash) | Open |
| 30 | Exploration ability implementation details: compatible object lists, prompt display, blocked-object rules, and saved object states | Open |
| 31 | Basic attack sets and other combat details beyond signature abilities | Open |
| 32 | Final art production specifications and budgets for the 18 creatures, including decisions on high-risk designs | Open |
| 33 | Final object and location lists for the exploration interactions in Section 12 | Open |
| 34 | Rarity encounter weighting, if the team adds random encounters (no paid random recruitment is allowed) | Open |

---

## 21. Version History

| Version | Date | Summary |
|---|---|---|
| v0.1 | December 15, 2026 | Initial draft GDD. |
| v0.2 | December 15, 2026 | Finalized real-time combat with a directly controlled guardian and a companion creature. |
| v0.3 | December 15, 2026 | Finalized one seamless open world across one enormous fantasy continent. |
| v0.4 | December 15, 2026 | Finalized the Hybrid Bonding and Recruitment System for creature collection. Marked the stylized, polished 3D visual direction as decided. Added this version history. |
| v0.5 | December 15, 2026 | Finalized the six-element system with situational interactions, creature element identities, the 18-creature roster targets, Premium Stylized Fantasy 3D creature art direction, balanced-proportion anatomy, and animation rules. Flagged a roster number check for approval. Split the decisions section into finalized decisions and unresolved implementation details. |
| v0.6 | December 15, 2026 | Resolved the roster number check. Finalized the first-release roster distribution: 15 single-element creatures (Ember 3, Tide 3, Bloom 3, Terra 2, Zephyr 2, Aether 2) and 3 dual-element creatures (Ember + Zephyr, Tide + Aether, Bloom + Terra). Removed the mismatch warning. |
| v0.7 | December 15, 2026 | Documented the first complete creature design: Cindrel, a single-element Ember fox-like quadruped of medium-small size with an agile attacker combat role. Added the approved appearance, personality traits, Ember Dash combat ability, and Ignite exploration ability. Designed the complete 18-creature first-release roster (Section 12.2–12.18): 15 single-element creatures and 3 dual-element creatures. Added the master roster table, rarity framework, balance and diversity review, world restoration roles, production notes, and updated collection, elemental system, abilities, exploration, combat, scope, open decisions, and version history. |
