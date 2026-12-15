# Everwild — Game Design Document

**Status:** Draft v0.6
**Platform:** Android and iOS
**Document owner:** Everwild team
**Last updated:** December 15, 2026

> **How to read this document**
> This is an early design draft. It describes the direction of the game, not final rules.
> Items marked **[ASSUMPTION]** are reasonable guesses that still need approval.
> Items marked **[IDEA — NEEDS APPROVAL]** are proposals that the team has not agreed on yet.
> Creature designs, names, and story details are **not final**. The team must approve them before art or writing starts.
> All creature names, species, and abilities suggested so far are provisional concepts, not approved canon.
> See Section 21 for the version history.

---

## 1. Game Overview

Everwild is an original 3D creature-collecting fantasy RPG for Android and iOS.
The player explores one enormous fantasy continent from a third-person camera.
The continent is **one seamless open world**. The player moves between natural environments in one continuous land, without region-selection screens.
The player discovers creatures, earns their trust, and builds a small team. Everwild uses the **Hybrid Bonding and Recruitment System** for creature collection. See Section 9.
Creatures help the player explore, solve environmental puzzles, fight enemies, and restore damaged parts of the world.

Creatures belong to **six elements**: **Ember, Tide, Bloom, Terra, Zephyr, and Aether**. The first release has 18 original creatures: 15 single-element creatures and 3 dual-element creatures. See Section 11 and Section 12.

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
- **Elements in the world.** All six elements have useful applications in exploration, combat, and world restoration. Elemental creature abilities help the player interact with the world and find new places. See Section 11.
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

Individual creature names, species, abilities, and designs are **not approved yet**. All previously suggested creature names, species, and abilities are provisional concepts, not canon.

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
- Every creature must have a distinct combat role and combat abilities. The 18 combat roles are not designed yet. **[IDEA — NEEDS APPROVAL]**
- Every element should have useful applications in combat, exploration, and world restoration. See Section 11.
- Abilities should show the creature's element in how they look and work. How this is shown is open. **[IDEA — NEEDS APPROVAL]**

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

- The exact exploration and restoration applications for each element are not set yet. **[IDEA — NEEDS APPROVAL]**
- Whether enemies also use the six elements is not decided. **[IDEA — NEEDS APPROVAL]**

**Creature Element Identities — DECIDED**

- Most creatures have one primary element.
- Only a small minority have two elements. In the first release, 3 of the 18 creatures are dual-element. See Section 12.
- The three dual-element combinations in the first release are Ember + Zephyr, Tide + Aether, and Bloom + Terra.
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

These combinations are approved as the distribution plan. Individual names, species, personalities, abilities, rarity, and recruitment conditions remain undecided.

**Roster table (design slots only)**

All 18 creatures are **not designed yet**. This table lists the element slots from the approved decisions. It does not assign names, species, abilities, or rarity.

| Element | Single-element slots | Dual-element slots |
|---|---:|---|
| Ember | 3 | Ember + Zephyr: 1 |
| Tide | 3 | Tide + Aether: 1 |
| Bloom | 3 | Bloom + Terra: 1 |
| Terra | 2 | — |
| Zephyr | 2 | — |
| Aether | 2 | — |
| Total | 15 | 3 |

**Roster design rules — DECIDED**

- Every creature has an element identity. Most creatures have one primary element. Only a small minority have two elements. See Section 11.
- Dual-element creatures are exceptional. They provide distinctive interactions, not automatically greater power.
- Single-element creatures must remain valuable and viable.
- Creature names, species, individual abilities, rarity assignments, and recruitment conditions are not approved yet.
- All creature names, species, and abilities suggested in earlier drafts or discussions are **provisional concepts**, not approved canon.

**Open roster details [IDEA — NEEDS APPROVAL]**

- Names, species, visual concepts, and personalities for all 18 creatures.
- Individual abilities, combat roles, and exploration and restoration uses for each creature.
- Rarity assignments for each creature.
- Recruitment approach (Bonding and Friendship or Special Recruitment) and conditions for each creature.
- The starter creature, if the first release has one.
- Body types and preferences for each creature. See Section 16 for anatomy direction.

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
- Every creature must have a distinct combat role. The 18 combat roles are not designed yet.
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
- Specific creature designs, material details, and elemental effect designs.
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
| Creatures | 18 original creatures: 15 single-element (Ember 3, Tide 3, Bloom 3, Terra 2, Zephyr 2, Aether 2) and 3 dual-element (Ember + Zephyr, Tide + Aether, Bloom + Terra). See Section 12. |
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
- The first release includes all six elements and targets the 18-creature roster in Section 12. Final creature concepts must be approved before art production starts. **[IDEA — NEEDS APPROVAL]**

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

**Unresolved implementation details [IDEA — NEEDS APPROVAL]**

| # | Item | Status |
|---|---|---|
| 1 | Game engine and tools | Open |
| 2 | Size of the first playable region and the full continent | Open |
| 3 | Environments (biomes) for the first playable region | Open |
| 4 | Technical approach for seamless travel (background loading, world streaming, level of detail, mobile optimization) | Open — under investigation |
| 5 | Names, species, visual concepts, and personalities for the 18 creatures | Open |
| 6 | Individual abilities, combat roles, and exploration and restoration uses for each creature | Open |
| 7 | Exact rules for situational elemental interactions, and how the game shows them to the player | Open |
| 8 | Element icons, colors, and how elements appear on creatures and in the journal | Open |
| 9 | Whether enemies also use the six elements | Open |
| 10 | Rarity assignments for each creature | Open |
| 11 | Recruitment approach and conditions for each creature | Open |
| 12 | Starter creature, if the first release has one | Open |
| 13 | Bonding method, bonding levels, and how trust is shown | Open |
| 14 | Number of creatures the player can carry, and how the companion is chosen | Open |
| 15 | Whether creatures evolve or change form | Open |
| 16 | Guardian and creature progression numbers and rewards | Open |
| 17 | Enemy concepts | Open |
| 18 | Combat controls: attack, dodge, and ability buttons | Open |
| 19 | Companion behaviour and switching during combat | Open |
| 20 | Combat balance values: health, damage, cooldowns, and timings | Open |
| 21 | Detailed art style beyond Premium Stylized Fantasy 3D, color palette, and audio style | Open |
| 22 | Guardian character style, and how the Great Withering looks and feels | Open |
| 23 | Specific creature designs, material details, and elemental effect designs | Open |
| 24 | Animation details: number of animations per creature, rigging method, and animation budgets for mobile | Open |
| 25 | Story details and the cause of the Great Withering | Open |
| 26 | Target age rating | Open |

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
