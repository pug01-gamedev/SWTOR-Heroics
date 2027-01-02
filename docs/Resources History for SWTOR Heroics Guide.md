# SWTOR Heroics Guide

## Project requirements, mission database and implementation guide

| Property | Value |
|---|---|
| Project | SWTOR Quick Heroics |
| Target version | 3.0 |
| Application type | Standalone HTML reference guide |
| Primary language | HTML5, CSS3, JavaScript |
| Deployment | Local browser or static website |
| External dependencies | None |
| Internet required | No, except for external reference links |
| Primary audience | Solo and casual SWTOR players |
| Development workflow | Codex with GitHub version control |
| Status | Requirements and mission data established |

---

# 1. Instructions for Codex

## 1.1 Primary objective

Create and maintain a standalone HTML application that helps Star Wars: The Old Republic players complete heroic and daily weekly missions as efficiently as possible.

The application must help players identify:

- The shortest heroic missions.
- Missions requiring minimal combat.
- Missions with difficult encounters.
- Missions involving ambushes.
- Missions involving multiple enemies.
- Missions benefiting from stealth.
- Additional missions required to finish a weekly.
- Efficient geographical routes.
- Opportunities to combine multiple mission objectives.
- Strategies for completing weeklies over one or two days.
- Opportunities to maximize weekly rewards.

The application should be useful during gameplay, particularly when displayed on a secondary monitor, tablet or mobile phone.

The guide should be concise, visually organized and immediately usable.

## 1.2 Development instructions

Before making changes:

1. Inspect the existing repository.
2. Read this requirements document.
3. Check for existing HTML versions.
4. Review any relevant project documentation.
5. Check the current Git status and remote repository.
6. Preserve existing functionality and verified information.
7. Identify any conflict between existing requirements and proposed changes.
8. Update the implementation and documentation together.
9. Test the resulting application.
10. Commit completed changes with a descriptive commit message.
11. Push to the configured GitHub repository when authorized and available.

Do not overwrite unrelated work or discard uncommitted user changes.

If a GitHub operation fails, report the failure clearly.

## 1.3 Source of truth

Once the initial HTML application has been created, the GitHub repository becomes the primary development source.

Future changes should be made directly to the project files.

The project should not depend on previous ChatGPT conversations.

Maintain the mission data, requirements, research sources and implementation inside the repository.

---

# 2. Recommended repository structure

```text
SWTOR-Heroics/
├── AGENTS.md
├── README.md
├── CHANGELOG.md
├── index.html
├── docs/
│   ├── requirements.md
│   ├── research-sources.md
│   ├── implementation-plan.md
│   └── validation.md
└── releases/
    └── SWTOR-Heroics-V3.html
```

This is a recommended structure.

The initial requirements document can remain at the repository root until the documentation structure is established.

## 2.1 Primary HTML file

The primary working application should be:

```text
index.html
```

Create versioned release files when significant changes are completed.

Example:

```text
SWTOR-Heroics-V3.html
SWTOR-Heroics-V3.1.html
SWTOR-Heroics-V4.html
```

The final HTML release must contain everything necessary for offline use.

Version control should preserve previous implementations.

## 2.2 Development architecture

During development, Codex may separate mission data, CSS and JavaScript into source files if that improves maintainability.

The distributable result must remain a single self-contained HTML file.

Avoid introducing unnecessary build tools, frameworks or dependencies.

---

# 3. Project history

## Version 1

Created a list of heroic missions classified as:

- Very short.
- Short.
- Difficult.

Separated Republic and Imperial missions.

## Version 2

Added:

- Planetary weekly requirements.
- Combat difficulty indicators.
- Additional missions to complete weeklies.
- Weekly completion strategies.
- Faction filtering.
- Responsive layout.
- Dark theme.
- Research references.

## Version 3

The intended next version includes:

- Everything from Version 2.
- Shared high-reward weekly areas.
- Ruhnuk.
- Kessan's Landing.
- Daily Area weekly requirements.
- Heroic Mission weekly requirements.
- One-day completion strategies.
- Two-day completion strategies.
- Geographical mission sequencing.
- Faction-specific differences.
- Collapsible route sections.

Version 3 was drafted in a previous conversation but has not been independently browser-tested or saved as a verified HTML release.

This document contains the information necessary to recreate it.

---

# 4. Application design

## 4.1 Visual style

Use a professional dark science-fiction-inspired interface.

The interface should be compact and readable without unnecessary decoration.

Use standard system fonts.

Avoid copyrighted game artwork, game screenshots and external image dependencies.

### Color palette

| Element | Color |
|---|---|
| Page background | `#09121E` |
| Primary panel | `#111E30` |
| Alternating row | `#152337` |
| Table header | `#22344C` |
| Border | `#2B3D54` |
| Main text | `#E6EDF7` |
| Secondary text | `#A8BAD0` |
| Gold accent | `#F5CE81` |
| Easy mission green | `#83E5B5` |
| Republic blue | `#8ED5FF` |
| Imperial red | `#FFAAAA` |
| Republic header background | `#173754` |
| Imperial header background | `#402535` |
| Warning background | `#30251F` |
| Warning text | `#F5D9BD` |

### Typography

| Element | Suggested size |
|---|---:|
| Main title | 32px |
| Section title | 23–26px |
| Subheading | 18px |
| Table text | 14–15px |
| Secondary information | 12–13px |
| Small uppercase labels | 11px |

### Layout

- Maximum desktop width approximately 1500px.
- Center the application horizontally.
- Use approximately 3% page padding.
- Use compact table rows.
- Use subtle alternating row backgrounds.
- Use visible borders between planetary rows.
- Use sticky column headings on desktop.
- Use rounded panels for supplementary information.
- Avoid excessive whitespace.
- Preserve comfortable reading contrast.

## 4.2 Header

The header should contain:

```text
SWTOR / SOLO GUIDE / V3

SWTOR 8.0 - Solo Guide for Heroics
```

Provide controls for:

- All
- Republic
- Imperial
- ⭐ Weekly Routes

The active faction button should be highlighted in gold.

The Weekly Routes button should scroll to the shared weekly section.

## 4.3 Faction filtering

Provide three faction filters.

| Filter | Visible content |
|---|---|
| All | Republic and Imperial |
| Republic | Republic only |
| Imperial | Imperial only |

The following sections must remain visible regardless of the selected faction:

- Legend.
- Weekly completion instructions.
- Ruhnuk.
- Kessan's Landing.
- Resource farming guide.
- Reference links.

The default selection is All.

---

# 5. Main heroic mission table

## 5.1 Required columns

The application must contain one primary table with five columns.

| Column | Purpose |
|---|---|
| Planet | Planet name and weekly requirement |
| Very short | Missions generally completed in two minutes or less |
| Short · Lower risk | Missions generally completed in two to five minutes with no known major difficulty |
| Short · Difficult | Missions with additional combat, boss, ambush or stealth concerns |
| Next quickest | Additional missions recommended to complete the weekly in one day |

Group the table into Republic and Imperial sections.

Each faction should have a visually distinct header spanning all five columns.

Display each individual mission on its own line.

Do not separate missions using long comma-separated text in the HTML.

## 5.2 Planetary weekly requirement

Display the weekly mission requirement directly after each planet name.

Example:

```text
Alderaan (4)
Balmorra (7)
Belsavis (5)
```

The number indicates how many qualifying heroic mission completions are required to complete one weekly mission.

The Republic and Imperial requirements may differ.

Do not assume the requirement for one faction automatically applies to another faction.

## 5.3 Duration classifications

| Classification | Approximate duration |
|---|---|
| Very short | Up to 2 minutes |
| Short | 2–5 minutes |
| Average | 5–7 minutes |
| Long | 7–10 minutes |
| Very long | More than 10 minutes |

The primary table should prioritize very short and short missions.

Average or longer missions should appear in the Next quickest column when needed.

Mission times are estimates.

Consider:

- Player experience.
- Character level.
- Equipment.
- Companion influence.
- Companion role.
- Stealth.
- Other players competing for objectives.
- Enemy respawn timers.
- Random item drops.
- Travel time.

## 5.4 Difficulty classifications

Duration and difficulty must be treated independently.

A mission may take less than two minutes and still contain a challenging encounter.

The Very short column may therefore contain difficulty indicators.

Difficulty assessments should assume:

- Solo player.
- Reasonable equipment.
- Healing companion.
- Average or limited combat experience.
- No mandatory reliance on stealth.

Do not automatically classify every short mission as easy.

## 5.5 Mission indicators

| Indicator | Meaning |
|---|---|
| 💀 | Ambush or unexpected enemy appearance |
| ⚔️ | Multiple enemies, repeated fights or enemy waves |
| 👑 | Significant boss encounter |
| 🥷 | Stealth recommended or required for the stated completion time |
| 🔴 H4 | Heroic 4 mission, grouping recommended |
| 🔵 | Republic-specific mission |
| 🔴 | Imperial-specific mission |
| ⭐ | High-priority resource farming area |
| † | Requirement needs further verification |
| * | Special weekly rules |
| — | No applicable mission or standard weekly listed |

Indicators should appear immediately after the relevant mission name.

Where practical, provide a tooltip explaining the specific difficulty.

Do not use the skull for every difficult mission. It specifically indicates ambushes.

Do not use the swords exclusively as a general difficulty rating. They indicate multiple enemies or repeated combat.

A mission may have multiple indicators.

Example:

```text
Open Communications 💀⚔️
```

---

# 6. Republic heroic mission database

The following is the established Republic mission list.

Preserve the classifications unless subsequent research or direct gameplay provides better information.

Mission entries within a table cell are separated by `<br>` for readability.

| Planet | Very short | Short · Lower risk | Short · Difficult | Next quickest |
|---|---|---|---|---|
| Alderaan (4) | Special Delivery | Survivors | Proof of Treason ⚔️ | Turning the Tide ⚔️ |
| Balmorra (7) | Industrial Sabotage<br>Justice for the Lost<br>Local Predators | The Mandalorian Terror<br>Shifting Priorities | Hit 'Em Where They Live ⚔️<br>Colicoid Massacre ⚔️ | Already covered |
| Belsavis (5†) | Jungle Flight ⚔️<br>Open Communications 💀⚔️ | The Engineer's Tale | A Lesson Is Learned ⚔️ | The Stasis Generator |
| Corellia (3) | — | Starfighters of Corellia<br>Biological Warfare | — | Concierge |
| Coruscant (4) | Enemies of the Republic<br>Republic's Most Wanted | Trouble in Deed | — | The Face Merchants |
| Hoth (7†) | — | Prisoner Extraction<br>Frostclaw<br>Invisible Foes<br>Signal Jam<br>Tech Diagrams<br>Humanitarian Aid | — | Gamorrean Menace |
| Ilum (—) | — | Darkness on Ilum | — | — |
| Makeb (6*) | — | — | The Viper's Nest ⚔️ | Separate daily weekly |
| Nar Shaddaa (5) | — | Lab Animals | — | Hired Guns<br>Mandalorian Rage<br>Blood Money<br>Nar Shaddaa Blood Sport |
| Ord Mantell (—) | Cutting Off the Head<br>Destroy the Beacons<br>Buying Loyalty | — | — | — |
| Taris (5) | Rakghoul Release | Total Elimination<br>Knight Fall<br>Mutations<br>Fallen Stars | — | Already covered |
| Tatooine (5) | Pirate Bullies | Breaking the Code<br>The Long Goodbye | — | Reap the Whirlwind<br>Down the Hole |
| Tython (—) | — | The Chamber of Speech | — | — |

## 6.1 Republic mission totals

| Category | Count |
|---|---:|
| Planet rows | 13 |
| Original quick heroic missions | 40 |
| Additional heroic missions | 11 |
| Total listed heroic missions | 51 |

Makeb daily substitutions are excluded from the heroic mission totals.

## 6.2 Republic additional mission details

| Planet | Additional mission | Estimated time | Notes |
|---|---|---|---|
| Alderaan | Turning the Tide | 7–10 min | Multiple enemies. Combine with Survivors where possible. |
| Belsavis | The Stasis Generator | 5–7 min | Alternative to fighting The Tyrant. |
| Corellia | Concierge | Approximately 7 min | Approximately 3 minutes with stealth in a reported run. |
| Coruscant | The Face Merchants | 5–7 min | Access key drops and other players may delay completion. |
| Hoth | Gamorrean Menace | 5–7 min | Approximately 3 minutes with stealth in a reported run. |
| Nar Shaddaa | Hired Guns | Approximately 3 min with stealth | Random drops may increase the duration. |
| Nar Shaddaa | Mandalorian Rage | 5–7 min | Reasonable additional mission. |
| Nar Shaddaa | Blood Money | 5–7 min | Reasonable additional mission. |
| Nar Shaddaa | Nar Shaddaa Blood Sport | 5–7 min | Stealth may reduce travel and combat. |
| Tatooine | Reap the Whirlwind | 5–7 min | Reasonable additional mission. |
| Tatooine | Down the Hole | 5–7 min | Boss respawn may increase the duration. |

## 6.3 Republic combat notes

### Proof of Treason

- Multiple waves of enemies.
- Approximately three short waves.
- Mark with ⚔️.

### Hit 'Em Where They Live

- Multiple sniper targets.
- Other players may slow completion.
- Mark with ⚔️.

### Colicoid Massacre

- Requires defeating multiple Colicoids.
- Historical mission data indicates 15 enemies.
- Mark with ⚔️.

### Jungle Flight

- Additional enemies may accumulate without stealth.
- A companion can become separated while moving through the cave.
- Mark with ⚔️.

### Open Communications

- Enemies appear after interacting with an objective.
- Flamethrower attacks may cause substantial damage.
- Mark with 💀⚔️.

### A Lesson Is Learned

- Powerful enemies guard mission objectives.
- Stealth and crowd control can help.
- Mark with ⚔️.

### The Viper's Nest

- Large initial fight.
- Powerful enemies around subsequent objectives.
- A strong healing companion is recommended.
- Mark with ⚔️.

## 6.4 Republic mission combinations

Where appropriate, display short efficiency notes.

- Alderaan — Survivors and Turning the Tide.
- Hoth — Signal Jam and Tech Diagrams.
- Ord Mantell — All three listed heroics can be completed together.
- Balmorra — Consider combining nearby Colicoid objectives.

---

# 7. Imperial heroic mission database

| Planet | Very short | Short · Lower risk | Short · Difficult | Next quickest |
|---|---|---|---|---|
| Alderaan (5) | Spring Thaw | Reinforcements | Shock Doctrine ⚔️ | Sabotage<br>The Lanar Question |
| Balmorra (6) | Toxic Bombs<br>A Question of Motivation | The Republic's Last Gasp<br>Settling Debts<br>Comrades in Arms | — | Firestar |
| Belsavis (5) | A Rock and a Hard Place | Lights Out<br>Breakthrough | Old Enemies 👑<br>Freeing the Fallen 👑 | Already covered |
| Corellia (3) | — | Explosive Assault<br>Prison Busting | CorSec Crackdown 💀 | Already covered |
| Dromund Kaas (5) | Saving Face<br>Possessed Hunter<br>Personal Challenge | Shadow Spawn | — | Friends of Old |
| Hoth (7) | Pirated Lockbox<br>Deconstruction Efforts<br>Taking the Heat | The Big Find<br>Joint Training | The Brig Stompers ⚔️<br>Static 🥷 | Already covered |
| Hutta (—) | The Man with the Steel Voice | Factory Recall<br>Hostage Situation | — | — |
| Ilum (—) | Poisonous Strategy | — | — | — |
| Korriban (—) | The Hate Machine<br>Armed and Dangerous | — | — | — |
| Makeb (6*) | — | Weapons Test<br>Sharing the Blame | — | Separate daily weekly |
| Nar Shaddaa (5) | — | Hunger of the Vrblthers<br>A Pound of Flesh<br>Terminal Injuries | Crushing the Jedi Freedom Fighters ⚔️ | Glitch |
| Taris (5) | — | The Fathers of Taris<br>Last of the Tarisian Pirates<br>Spilling Chemicals | — | Blackout<br>Highway to Destruction |
| Tatooine (6) | Prison Labor<br>Jawa Trade | Call Down the Thunder<br>Supply Lines<br>Black Box<br>War on Spice | — | Already covered |

## 7.1 Imperial mission totals

| Category | Count |
|---|---:|
| Planet rows | 13 |
| Original quick heroic missions | 48 |
| Additional heroic missions | 7 |
| Total listed heroic missions | 55 |

Makeb daily substitutions are excluded from the heroic mission totals.

## 7.2 Imperial additional mission details

| Planet | Additional mission | Estimated time | Notes |
|---|---|---|---|
| Alderaan | Sabotage | Approximately 4 min with stealth | Added through supplementary research. |
| Alderaan | The Lanar Question | Approximately 7 min | Preferred over Droid Repossession for this guide. |
| Balmorra | Firestar | 3 min with stealth, otherwise allow 5–7 min | Additional weekly completion option. |
| Dromund Kaas | Friends of Old | Approximately 7 min | May be slower when crowded. |
| Nar Shaddaa | Glitch | 4 min with stealth, otherwise allow 5–7 min | Additional weekly completion option. |
| Taris | Blackout | 2 min with stealth, otherwise allow 5–7 min | Stealth can substantially reduce duration. |
| Taris | Highway to Destruction | Approximately 6 min | Preferred over Enclave Raid for this guide. |

## 7.3 Imperial combat notes

### Shock Doctrine

- Multiple targets or corpses required.
- Open-world mission.
- Mark with ⚔️.

### Old Enemies

- Requires defeating Lord Raxxus.
- Champion-level encounter in historical mission data.
- Mark with 👑.

### Freeing the Fallen

- Requires defeating Jedi Master Averon.
- Mark with 👑.

### CorSec Crackdown

- Ambush can be challenging for solo players.
- Mark with 💀.

### The Brig Stompers

- Requires defeating numerous pirates.
- Historical mission data indicates 20 pirates.
- Mark with ⚔️.

### Static

- Short completion time assumes stealth.
- Mark with 🥷.

### Crushing the Jedi Freedom Fighters

- Multiple Jedi Rebel Leaders.
- Historical mission data indicates five leaders.
- Mark with ⚔️.

## 7.4 Imperial efficiency notes

### A Rock and a Hard Place

The mission can potentially be completed very quickly by prioritizing the mission console and avoiding unnecessary enemies.

### Possessed Hunter

The actual fight can be short, but competition and boss respawn times may significantly increase completion time.

### Breakthrough

It may be possible to activate some consoles from positions that reduce unnecessary enemy encounters.

---

# 8. Combined mission totals

These totals apply to the established main heroic tables.

| Category | Republic | Imperial | Combined |
|---|---:|---:|---:|
| Planet rows | 13 | 13 | 26 |
| Quick heroics | 40 | 48 | 88 |
| Additional heroics | 11 | 7 | 18 |
| Total heroics | 51 | 55 | 106 |

The shared Ruhnuk and Kessan's Landing sections are additional to these totals.

Their shared missions must not be duplicated in the Republic and Imperial totals.

---

# 9. Planetary weekly requirements

## 9.1 Established working requirements

| Planet | Republic | Imperial |
|---|---:|---:|
| Alderaan | 4 | 5 |
| Balmorra | 7 | 6 |
| Belsavis | 5† | 5 |
| Corellia | 3 | 3 |
| Coruscant | 4 | — |
| Dromund Kaas | — | 5 |
| Hoth | 7† | 7 |
| Hutta | — | — |
| Ilum | — | — |
| Korriban | — | — |
| Makeb | 6* | 6* |
| Nar Shaddaa | 5 | 5 |
| Ord Mantell | — | — |
| Taris | 5 | 5 |
| Tatooine | 5 | 6 |
| Tython | — | — |

### Verification notes

- Republic Belsavis is provisionally recorded as five.
- Republic Hoth is provisionally recorded as seven.
- These two requirements were not independently confirmed in the previous research.
- Retain the † indicator until verified.
- Makeb uses a separate Daily Area weekly.
- A dash indicates that no standard planetary heroic weekly was established in the previous research.
- Starter-world access may depend on the character's origin story.

Recheck these requirements when updating the application for a new game version.

---

# 10. Next quickest column

## 10.1 Purpose

The existing quick mission list does not always contain enough missions to complete the planetary weekly in one day.

The fifth column provides the minimum number of additional recommended missions necessary to meet the weekly objective.

## 10.2 Calculation

For a standard heroic weekly:

```javascript
const additionalRequired = Math.max(
  0,
  weeklyRequirement -
    (
      veryShort.length +
      shortLowerRisk.length +
      shortDifficult.length
    )
);
```

The calculation must use distinct eligible missions.

Do not count missions twice if a mission appears in more than one category.

Do not assume that bonus objectives count.

## 10.3 Display behavior

If more missions are required, display:

```text
+2 to finish

Mission A
5–7 min

Mission B
Approximately 6 min
```

If enough missions already exist, display:

```text
Already covered
```

If no standard weekly is listed, display:

```text
—
```

If a special weekly applies, provide a specific explanation.

## 10.4 Example

Republic Nar Shaddaa requires five heroic completions.

The original quick list contains one:

- Lab Animals.

Four additional missions are required.

Recommended additional missions:

1. Hired Guns.
2. Mandalorian Rage.
3. Blood Money.
4. Nar Shaddaa Blood Sport.

The fifth column should therefore display `+4 to finish`.

## 10.5 Selection criteria

Choose additional missions based on:

1. Likely completion time.
2. Combat difficulty.
3. Amount of unavoidable combat.
4. Availability of stealth shortcuts.
5. Travel distance.
6. Shared mission locations.
7. Boss respawn timers.
8. Random item drops.
9. Ability to complete objectives alongside other missions.

A slightly longer mission may be preferable when another selected mission already requires travelling to the same location.

---

# 11. General weekly completion strategy

Place a concise explanation below the primary table.

## 11.1 Display text

### How to finish more weeklies

1. Accept the weekly before starting the individual missions.
2. Select the quickest missions you can comfortably complete.
3. Prioritize planets where those missions cover at least half the weekly requirement each day.
4. Repeat suitable missions after the daily reset.
5. Use the Next quickest column when you want to finish in a single day.
6. Collect the weekly again when another completion is available.
7. Plan both completions before the weekly reset.

## 11.2 Republic Alderaan example

Alderaan requires four heroic completions.

The recommended easier missions are:

- Special Delivery.
- Survivors.

### Four-day schedule

| Day | Missions | Weekly progress |
|---|---|---|
| Day 1 | Special Delivery, Survivors | 2/4 |
| Day 2 | Special Delivery, Survivors | 4/4 |
| Day 3 | Special Delivery, Survivors | 2/4 on second weekly |
| Day 4 | Special Delivery, Survivors | 4/4 on second weekly |

This produces two weekly completions in four days where the current reset and repeat rules permit it.

### One-day alternative

Complete:

1. Special Delivery.
2. Survivors.
3. Proof of Treason.
4. Turning the Tide.

Pick up Turning the Tide before starting Survivors to take advantage of overlapping combat where applicable.

## 11.3 Seven-mission example

For a weekly requiring seven completions:

| Day | Completions |
|---|---:|
| Day 1 | 4 |
| Day 2 | 3 |
| Day 3 | 4 |
| Day 4 | 3 |

This can produce two weekly completions over four days.

If completing the weekly partway through a session, pick up the next available weekly before completing additional missions.

## 11.4 Weekly repeat limits

Historical Game Update 7.0.1 documentation established two weekly completions for Daily and Heroic weeklies.

Current game behavior should be checked before presenting this as a universal rule.

Reference:

https://www.swtor.com/patchnotes/game-update-7-0-1/

---

# 12. Makeb special handling

Makeb uses a Daily Area weekly requiring six qualifying daily missions.

Do not automatically treat this as six standard heroic missions.

Display:

```text
Makeb (6*)
```

## 12.1 Republic Makeb

Original quick heroic:

- The Viper's Nest ⚔️.

Example daily selection:

1. Signal Intelligence.
2. Operation: Overwatch.
3. Reverse Engineering.
4. Hostage Rescue.
5. Stone and Steel.
6. Too Close to Home.

## 12.2 Imperial Makeb

Original quick heroics:

- Weapons Test.
- Sharing the Blame.

Example daily selection:

1. A Trace of Guilt.
2. Clean Bill of Health.
3. Covering Your Tracks.
4. Eviction Notice.
5. Inciting Incident.
6. Twisting the Truth.

## 12.3 Notes

Makeb daily availability may be affected by mission staging and story progression.

The example selections should be described as suggested routes.

Do not claim these are definitively the six fastest missions without comparative timing evidence.

Reference:

https://swtorista.com/articles/swtor-makeb-reputation-and-daily-area-guide/

---

# 13. Shared high-reward weekly routes

## 13.1 Purpose

Some newer daily areas offer both:

- A Heroic Missions weekly.
- A Daily Area weekly.

Qualifying heroic missions can contribute to both objectives.

This makes these areas particularly attractive for players farming resources, equipment and reputation.

The application should identify these areas separately from the original faction tables.

## 13.2 Initial supported shared areas

- Ruhnuk.
- Kessan's Landing.

Both areas are accessible to Republic and Imperial characters, subject to applicable story, level and unlock requirements.

Use one shared section for each area.

Only duplicate information when there are genuine faction differences.

## 13.3 Shared section heading

```text
REPUBLIC + IMPERIAL

⭐ High-Reward Weekly Routes
```

## 13.4 Summary table

| Area | Heroic weekly | Daily weekly | Combined selection |
|---|---:|---:|---|
| Ruhnuk | 3 | 6 | 3 heroics + 3 other dailies |
| Kessan's Landing | 3 | 10 | 3 heroics + 7 other dailies |

These combinations assume all three selected heroics contribute to the Daily Area weekly.

## 13.5 Presentation

Each area should have:

- Its own visually distinct panel.
- Area name.
- Shared faction identification.
- Three numerical summary cards.
- Two-day strategy.
- One-day strategy.
- Additional missions.
- Faction-specific differences.
- Travel shortcuts.
- Combat warnings.
- Research references.

Use collapsible HTML `details` and `summary` elements.

Recommended default behavior:

- Two-day strategy expanded.
- One-day strategy collapsed.
- Additional information collapsed.

The user must be able to expand multiple sections simultaneously.

## 13.6 Route indicators

For both areas, underline the mission board heading and list the Heroic Missions and Daily Area weeklies above both routes. On Day 1, check the mission log and accept any missing weeklies, especially when travelling directly without using Activities.

| Indicator | Description |
|---|---|
| 🟢 | Two-day strategy emphasizing easier combat |
| 🟡 | One-day strategy emphasizing full completion |
| ⚔️ | Multiple enemies |
| 💀 | Ambush |
| 👑 | Boss |
| 🥷 | Stealth shortcut |
| 🔴 H4 | Heroic 4 |
| 🔵 | Republic-specific |
| 🔴 | Imperial-specific |

---

# 14. Ruhnuk

## 14.1 Weekly information

| Requirement | Quantity |
|---|---:|
| Heroic Missions weekly | 3 |
| Daily Area weekly | 6 |
| Available standard heroics | 3 |
| Available standard solo dailies | 7 |
| Recommended combined selection | 3 heroics + 3 dailies |

Accept the Heroic Missions and Daily Area weeklies at the Ruhnuk mission board.

Collect the Patrol mission when available.

The world boss weekly is separate from the main scope of this guide.

## 14.2 Heroic missions

| Mission | Type | Difficulty | Notes |
|---|---|---|---|
| The Strongest Links | Heroic 2+ | Moderate ⚔️ | Antenna scanning followed by a combat encounter |
| Weak Links | Heroic 2+ | Longer ⚔️ | Multiple datapads, tunnels and officer access cards |
| Natural Resources | Heroic 4 | Difficult 🔴 👑 | Wildlife objectives followed by a boss encounter |

## 14.3 Daily missions

| Mission | Suggested use |
|---|---|
| Ani Ara'novor | Combine with excavation and quarry objectives |
| One Mando's Trash | Combine with Ani Ara'novor |
| Proving Our Strength | Complete while travelling between regions |
| Ruhnuk Rarebit | Combine with wildlife objectives |
| Snapping the Chain | Optional alternative |
| Unconventional Methods | Optional alternative |
| What's in the Works? | Optional alternative |

## 14.4 Mission relationships

### Mission pickups and travel

Use the Ruhnuk Mission Board near the landing point (Deserted Tunnels, then west).
Outpost Delta is a travel point for The Strongest Links. Ventilation Maintenance
is the Maintenance Tunnel objective for Weak Links. Neither is a mission pickup.
Use Excavation Overlook for the upper bridges (player correction, also listed by VULKK below) and Western Quarry for the descent.
Finish Ani Ara’novor at Dilapidated Waterworks after collecting the explosives.

Map labels vary between [Swtorista’s guide](https://swtorista.com/articles/ruhnuk-daily-guide/)
and [VULKK’s route](https://vulkk.com/2022/12/13/swtor-ruhnuk-daily-area-guide/). Check the exact travel labels in game.
For Kessan’s Landing, distinguish the Ardak Point terminal from the
[separate NPC pickups](https://swtorista.com/articles/swtor-kessans-landing-daily-area-and-ord-mantell-reputation-guide/)
and [travel routes](https://vulkk.com/2023/12/06/swtor-kessans-landing-daily-area-and-achievements-guide/).

### The Strongest Links

Begin near Outpost Delta and the Overgrown Mining Site.

Use the required scanning equipment to locate antenna objectives.

The final encounter is located at the Reconstructed Combat Arena.

When fighting Rubassa and his squad, eliminating supporting enemies first can simplify the encounter.

### Weak Links

Collect three status reports or datapads.

Relevant locations include:

- Ventilation Maintenance.
- Ruined Dig Site.
- Freight Center or corresponding quarry interior.

Collect the Freight Center datapad last because subsequent objectives are nearby.

The next stages include:

- Accessing the mainframe.
- Recovering officer access cards.
- Returning to the terminal.
- Transmitting the recovered information.

This mission can be lengthy when completed independently.

It is more attractive when combined with nearby quarry missions.

### Ani Ara'novor

Sabotage excavation vehicles and complete the related explosive objectives.

Combine with One Mando's Trash while descending through the excavation area.

### One Mando's Trash

Collect the required equipment and materials.

Take advantage of locations already being visited for other excavation missions.

### Proving Our Strength

Burn clan banners and defeat the enemies they summon.

This mission is useful when completing objectives across several different regions.

### Natural Resources

The initial wildlife objectives can overlap with Ruhnuk Rarebit.

Having Natural Resources active can cause otherwise neutral wildlife to become hostile.

The final encounter involves the Lizard Tamer and two lizards, Bark and Bite.

A strong healing companion or additional player is recommended.

Consider defeating the lizards before concentrating on the Lizard Tamer.

### Ruhnuk Rarebit

Collect ingredients from wildlife.

Relevant targets include:

- Irewings.
- Tinebacks.
- Dewbacks.

Relevant areas include:

- Hollow Chasm.
- Dilapidated Waterworks.
- Verdant Ravine.

Return the ingredients to Mandalore's Encampment.

---

# 15. Ruhnuk two-day strategy

## 🟢 Objective

Complete both weekly missions while avoiding the Heroic 4 encounter where repeated Heroic 2+ credit is accepted.

This is a proposed solo-friendly route.

Repeated heroic credit must be verified in the current game version.

## Day 1 — Excavation route

| Order | Location | Action |
|---:|---|---|
| 1 | Ruhnuk Mission Board near Deserted Tunnels | Collect missing weeklies and required missions |
| 2 | QT to Outpost Delta | Begin The Strongest Links |
| 3 | Overgrown Mining Site | Complete antenna scanning |
| 4 | Excavation Overlook → Maintenance Tunnel | Collect first Weak Links datapad |
| 5 | Ruined Dig Site | Collect second Weak Links datapad |
| 6 | Reconstructed Combat Arena | Finish The Strongest Links ⚔️ |
| 7 | Machine Scrapyard | Begin or continue Ani Ara'novor and One Mando's Trash |
| 8 | Excavation Site | Complete excavation objectives while descending |
| 9 | Freight Center | Collect final datapad and finish Weak Links objectives |
| 10 | Mandalore's Encampment | Complete remaining hand-ins |

### Day 1 mission totals

- The Strongest Links.
- Weak Links.
- Ani Ara'novor.
- One Mando's Trash.

| Weekly | Progress |
|---|---:|
| Heroic Missions | 2/3 |
| Daily Area | 4/6 |

## Day 2 — After the daily reset

| Order | Location | Action |
|---:|---|---|
| 1 | Mission board | Collect available repeatable missions |
| 2 | QT to Outpost Delta | Repeat The Strongest Links |
| 3 | Reconstructed Combat Arena | Finish the heroic |
| 4 | Machine Scrapyard | Repeat One Mando's Trash |
| 5 | Mandalore's Encampment | Complete hand-ins and check weekly progress |

### Day 2 target

| Weekly | Target |
|---|---:|
| Heroic Missions | 3/3 |
| Daily Area | 6/6 |

### Important verification warning

The proposed two-day route depends on repeated heroic missions receiving additional weekly credit.

If repeating The Strongest Links does not advance the heroic counter, complete Natural Resources with assistance.

If a repeated daily does not qualify, select another available standard daily.

Do not display this route as guaranteed until verified.

---

# 16. Ruhnuk one-day strategy

## 🟡 Objective

Complete all three heroic missions and three qualifying daily missions in one session.

## Required missions

### Heroics

1. The Strongest Links.
2. Weak Links.
3. Natural Resources.

### Dailies

1. Ani Ara'novor.
2. One Mando's Trash.
3. Ruhnuk Rarebit.

## Recommended route

| Order | Location | Missions and objectives |
|---:|---|---|
| 1 | Mandalore's Encampment | Accept all required missions and weeklies |
| 2 | QT to Outpost Delta | Begin The Strongest Links and wildlife objectives |
| 3 | Overgrown Mining Site | Scan antennas |
| 4 | Excavation Overlook → Maintenance Tunnel | Collect first Weak Links datapad |
| 5 | Ruined Dig Site | Collect second datapad |
| 6 | Reconstructed Combat Arena | Finish The Strongest Links |
| 7 | Machine Scrapyard | Work on Ani Ara'novor and One Mando's Trash |
| 8 | Excavation Site | Finish vehicle and explosive objectives |
| 9 | Freight Center | Collect final datapad and finish Weak Links |
| 10 | Dilapidated Waterworks | Continue wildlife objectives |
| 11 | Verdant Ravine | Complete remaining Ruhnuk Rarebit requirements |
| 12 | Water Treatment Plant | Complete Natural Resources 🔴 H4 👑 |
| 13 | Mandalore's Encampment | Finish hand-ins and collect weekly rewards |

## Expected result

| Weekly | Target |
|---|---:|
| Heroic Missions | 3/3 |
| Daily Area | 6/6 |

## Travel optimization

Unlocking the Repulsor Unit through the Ruhnuk Relic Hunt missions can considerably reduce travel time.

The associated jump pads provide shortcuts around:

- Excavation Site.
- Machine Scrapyard.
- Ventilation Maintenance.
- Waterworks.

Routes must remain usable by players who have not yet unlocked these shortcuts.

Explain when alternative travel is required.

---

# 17. Kessan's Landing

## 17.1 Weekly information

| Requirement | Quantity |
|---|---:|
| Heroic Missions weekly | 3 |
| Daily Area weekly | 10 |
| Available standard heroics | 3 |
| Recommended combined selection | 3 heroics + 7 dailies |

Kessan's Landing is located on Ord Mantell.

This is a separate daily area from the original Ord Mantell starter-world heroics.

Accept both weekly missions before beginning the route.

## 17.2 Heroic missions

| Mission | Type | Difficulty | Notes |
|---|---|---|---|
| Volcanic Disruption | Heroic 2+ | Lower | Equipment interactions, stealth useful |
| Into the Fire | Heroic 2+ | Moderate ⚔️ | Multiple Savrip enemies |
| The Droidbuster | Heroic 4 | Difficult 🔴 👑 | Significant boss mechanics |

## 17.3 Daily missions

| Mission | Faction | Primary location |
|---|---|---|
| Chain of Command | Both | Power station, farmland and Fort Ronnig |
| Everything Must Go | Both | Fort Ronnig trenches |
| Island Assessment | Both | Port Granost, farmland and Fort Ronnig |
| Separating the Separatists | Both | Fort Ronnig interior |
| Short Circuiting | Both | Fort Ronnig trenches and nearby droid locations |
| Turn the Lights On | Both | Power station |
| Unstable Readings | Both | Multiple regions |
| Grateful Grazers | Republic | Port Granost and farmland |
| Panther Training | Imperial | Fort Ronnig |

Check individual faction objectives and availability during future validation.

## 17.4 Important mission collection locations

### Turn the Lights On

Mission giver:

- Ramalla Ash'yn.

Location:

- Beside the Ardak Point taxi.

This mission is not obtained from the primary mission terminal.

Display a prominent reminder.

### Grateful Grazers

Faction:

- Republic.

Mission giver:

- Daltist Se'gen.

Location:

- Near the Port Granost quick-travel point.

This mission is not obtained from the primary mission terminal.

## 17.5 Mission relationships

### Savrip tunnels

Complete the following missions together:

- Volcanic Disruption.
- Into the Fire.

Both missions take place in the same tunnel system.

Activate the monitoring equipment while defeating the necessary Savrips.

This combination minimizes unnecessary repeat travel and combat.

### Power station

Complete the following objectives together:

- Turn the Lights On.
- Initial Chain of Command objectives.

Use the eastern exit when continuing toward the farmland.

### Port Granost and farmland

Combine:

- Island Assessment.
- Chain of Command.
- Grateful Grazers, Republic only.

The first Island Assessment objectives are near the second Chain of Command location.

### Fort Ronnig trenches

Combine:

- Everything Must Go.
- Short Circuiting.
- Final Island Assessment objectives.
- Panther Training opening objectives, Imperial only.

Remember that the Extreme Environment Droid needed for Short Circuiting is outside the main trench area.

### Fort Ronnig interior

Combine:

- Chain of Command.
- Separating the Separatists.
- Panther Training, Imperial only.

Some enemies and nearby interactive objectives can contribute to progress across multiple missions.

### Unstable Readings

This mission provides an alternative daily when another mission is unavailable or undesirable.

Its objectives are distributed around the island.

Collect readings while travelling between other mission hubs whenever practical.

---

# 18. Kessan's Landing two-day strategy

## 🟢 Objective

Complete both weeklies while avoiding The Droidbuster where repeated Heroic 2+ credit is accepted.

This route emphasizes avoiding the most demanding encounter.

## Day 1 — Savrip tunnels and Fort Ronnig

| Order | Location | Missions and objectives |
|---:|---|---|
| 1 | Ardak Point | Accept both weeklies and relevant missions |
| 2 | Savrip tunnels | Volcanic Disruption |
| 3 | Savrip tunnels | Into the Fire ⚔️ alongside Volcanic Disruption |
| 4 | Fort Ronnig trenches | Everything Must Go |
| 5 | Fort Ronnig trenches | Short Circuiting |
| 6 | Fort Ronnig interior | Separating the Separatists ⚔️ |
| 7 | Ardak Point | Finish outstanding hand-ins |

### Day 1 mission totals

- Volcanic Disruption.
- Into the Fire.
- Everything Must Go.
- Short Circuiting.
- Separating the Separatists.

| Weekly | Progress |
|---|---:|
| Heroic Missions | 2/3 |
| Daily Area | 5/10 |

## Day 2 — Power station, farmland and fort

| Order | Location | Missions and objectives |
|---:|---|---|
| 1 | Ardak Point | Collect repeatable missions |
| 2 | Savrip tunnels | Repeat Volcanic Disruption |
| 3 | Ardak Point taxi | Collect Turn the Lights On |
| 4 | Power station | Turn the Lights On and begin Chain of Command |
| 5 | Port Granost | Begin Island Assessment and progress Chain of Command |
| 6 | Farmland | Continue Island Assessment and Chain of Command |
| 7 | Fort Ronnig trenches | Repeat Everything Must Go and finish Island Assessment |
| 8 | Fort Ronnig interior | Finish Chain of Command |
| 9 | Ardak Point | Finish hand-ins and collect weekly rewards |

### Day 2 mission totals

- Volcanic Disruption.
- Turn the Lights On.
- Chain of Command.
- Island Assessment.
- Everything Must Go.

| Weekly | Target |
|---|---:|
| Heroic Missions | 3/3 |
| Daily Area | 10/10 |

### Important verification warning

The proposed route assumes that repeating Volcanic Disruption after the daily reset advances the Heroic Missions weekly.

Verify this in the live game.

If the repeated heroic does not count, complete The Droidbuster with assistance.

If Everything Must Go does not qualify again, substitute:

- Grateful Grazers for Republic.
- Panther Training for Imperial.
- Unstable Readings where available.

---

# 19. Kessan's Landing one-day strategy

## 🟡 Objective

Complete three heroics and seven qualifying daily missions in one session.

## 19.1 Required heroic missions

1. Volcanic Disruption.
2. Into the Fire.
3. The Droidbuster.

## 19.2 Required common daily missions

1. Turn the Lights On.
2. Chain of Command.
3. Island Assessment.
4. Everything Must Go.
5. Short Circuiting.
6. Separating the Separatists.

## 19.3 Seventh daily mission

Choose the applicable faction mission:

- Republic — Grateful Grazers.
- Imperial — Panther Training.

Alternative:

- Unstable Readings.

## 19.4 Recommended mission order

| Order | Location | Missions and objectives |
|---:|---|---|
| 1 | Ardak Point | Accept both weeklies and relevant missions |
| 2 | Ardak Point taxi | Collect Turn the Lights On |
| 3 | Power station | Turn the Lights On and Chain of Command |
| 4 | Port Granost | Island Assessment and Chain of Command |
| 5 | Port Granost quick travel | Republic collects Grateful Grazers |
| 6 | Farmland | Continue Island Assessment, Chain of Command and Republic objectives |
| 7 | Fort Ronnig trenches | Everything Must Go, Short Circuiting and Island Assessment |
| 8 | Fort Ronnig trenches | Imperial begins Panther Training |
| 9 | Fort Ronnig interior | Finish Chain of Command and Separating the Separatists |
| 10 | Fort Ronnig interior | Imperial finishes Panther Training |
| 11 | Savrip tunnels | Volcanic Disruption and Into the Fire together |
| 12 | Upper heroic instance | The Droidbuster 🔴 H4 👑 |
| 13 | Ardak Point | Complete hand-ins and collect weekly rewards |

## 19.5 Expected result

| Weekly | Target |
|---|---:|
| Heroic Missions | 3/3 |
| Daily Area | 10/10 |

## 19.6 Travel considerations

- Use available quick-travel points.
- Collect missions before travelling to their locations.
- Avoid returning to Ardak Point unnecessarily.
- Collect overlapping Fort Ronnig objectives before entering the fort.
- Complete both Savrip tunnel heroics in the same visit.
- Leave the Heroic 4 encounter until assistance is available if necessary.

---

# 20. The Droidbuster combat information

The Droidbuster is a Heroic 4 encounter.

Grouping is recommended for players with limited combat experience.

## Seeking Missiles

- Multiple red circles appear.
- Move away from the targeted areas.
- Avoid positioning circles near the healing companion.

## Fist Wave

- A directional attack.
- Move outside the indicated attack area.
- Avoid directing the attack toward the companion.

## Electroshock Dance

- The boss moves toward an indicated location.
- Electrical fields may remain dangerous.
- Avoid the landing area.
- Keep the companion away from electrical fields.
- Be aware of knockback positioning.

## Enrage mechanic

At approximately 30% health, the boss may begin a powerful arena-wide attack.

Interact with an appropriate pillar to interrupt or deactivate the mechanic.

## Companion management

A ranged healing companion can be useful.

The player may need to use companion passive mode to reposition the companion during dangerous attacks.

This encounter should be clearly marked as difficult.

Do not classify it as an ordinary quick solo heroic.

---

# 21. Resource farming guide

Include a highlighted information panel near the bottom of the application.

## Suggested display text

### Maximize weekly rewards

1. Accept both the Heroic Missions and Daily Area weeklies before completing individual missions.
2. Prioritize heroics that advance both weekly objectives.
3. Collect missions that share locations before leaving the mission hub.
4. Complete objectives geographically instead of following the mission log from top to bottom.
5. Choose the two-day route when avoiding difficult solo encounters.
6. Choose the one-day route when assistance is available or a full weekly completion is required immediately.
7. Check both weekly counters before leaving the area.
8. Collect another weekly when an additional completion is available.

The combined daily and heroic rewards make these areas particularly attractive for resource farming.

Do not publish exact currency totals unless the quantities have been verified against the current game version.

## 21.1 Potential reward categories

The guide may discuss:

- Tech Fragments.
- Conquest Commendations.
- Equipment containers.
- Reputation items.
- Credits.
- Other applicable endgame currencies.

These categories may change with game updates.

Avoid presenting historical reward values as current guaranteed rewards.

---

# 22. Implementation design

## 22.1 Mission data

Use a structured JavaScript data model.

Avoid embedding all mission-specific information directly in rendering functions.

The following is an example structure.

```javascript
const missionData = {
  republic: [
    {
      planet: "Alderaan",
      weeklyRequired: 4,
      weeklyType: "heroic",
      verified: true,
      veryShort: [
        {
          name: "Special Delivery",
          indicators: []
        }
      ],
      shortEasy: [
        {
          name: "Survivors",
          indicators: []
        }
      ],
      shortDifficult: [
        {
          name: "Proof of Treason",
          indicators: ["multipleEnemies"],
          notes: "Three short waves of enemies."
        }
      ],
      additional: [
        {
          name: "Turning the Tide",
          indicators: ["multipleEnemies"],
          duration: "7–10 min",
          notes: "Combine with Survivors."
        }
      ]
    }
  ],
  imperial: [],
  shared: []
};
```

The specific internal implementation may be adjusted as long as all required information is preserved.

## 22.2 Shared area data

Example:

```javascript
const sharedAreas = [
  {
    name: "Ruhnuk",
    factions: ["Republic", "Imperial"],
    heroicWeekly: 3,
    dailyWeekly: 6,
    heroicsCountAsDailies: true,
    repeatCreditVerified: false,
    heroics: [],
    dailies: [],
    routes: {
      oneDay: [],
      twoDay: {
        dayOne: [],
        dayTwo: []
      }
    },
    warnings: [],
    references: []
  }
];
```

## 22.3 Indicator mapping

```javascript
const indicators = {
  ambush: "💀",
  multipleEnemies: "⚔️",
  boss: "👑",
  stealth: "🥷",
  heroic4: "🔴 H4",
  republic: "🔵",
  imperial: "🔴",
  priority: "⭐"
};
```

## 22.4 Rendering

Generate consistent HTML from the mission data.

Recommended functions:

```javascript
renderMissionTable();
renderFactionSection();
renderMission();
renderAdditionalMissions();
renderSharedAreas();
renderWeeklyRoute();
filterFaction();
```

Keep presentation logic separate from mission data.

Do not hard-code mission totals where they can be calculated reliably from the data.

## 22.5 GitHub Pages

GitHub Pages serves `index.html` from the root of `main`. Keep the guide self-contained for offline use without a download button.

## 22.6 Offline operation

The application must function through a local `file://` browser URL.

Do not require:

- A web server.
- Node.js at runtime.
- An internet connection.
- External JavaScript libraries.
- External CSS libraries.
- External JSON fetches.
- CDN resources.
- Google Fonts.
- Database connections.
- Authentication.
- API keys.

External research links may require internet access when clicked.

---

# 23. Responsive design

## Desktop

Use the full five-column table.

The planetary name and weekly requirement should remain easy to locate.

The table header should remain visible during scrolling.

## Tablet

Use the desktop table when enough horizontal space is available.

Allow the layout to adapt without truncating mission names.

## Mobile

At approximately 930px or below, use a stacked layout if necessary.

Each planetary row should become a readable block.

Example:

```text
Alderaan (4)

Very short
    Special Delivery

Short · Lower risk
    Survivors

Short · Difficult
    Proof of Treason ⚔️

Next quickest
    +1 to finish
    Turning the Tide ⚔️
    7–10 minutes
```

Preserve all mission information.

Avoid requiring horizontal scrolling on narrow screens.

The shared route panels should stack naturally.

## Accessibility

- Use semantic headings.
- Use real buttons.
- Provide keyboard-accessible controls.
- Use accessible labels for icons.
- Keep sufficient color contrast.
- Do not rely exclusively on color.
- Support browser zoom.
- Make explanatory notes accessible without requiring mouse hover.

---

# 24. Printing

Include a print stylesheet.

Recommended behavior:

- Landscape orientation.
- White background.
- Black text.
- Compact margins.
- Hide navigation controls.
- Expand route information for printing.
- Avoid splitting individual mission rows where possible.
- Repeat table headings where supported.
- Preserve the legend.
- Keep source references readable.

Printing must not permanently change the user's selected application state.

---

# 25. Research sources and resources

The following resources were used during the original project research.

They should be retained in the repository documentation.

A shorter selection may be displayed in the HTML footer.

## 25.1 Original heroic mission timings

### KotFE 4.0 Heroics List — Reformatted

Primary historical source for the original mission classifications.

https://www.reddit.com/r/swtor/comments/43vv79/kotfe_40_heroics_list_reformatted/

Original duration classifications:

- Very short — 2 minutes or less.
- Short — 2–5 minutes.
- Average — 5–7 minutes.
- Long — 7–10 minutes.
- Very long — 10 minutes or more.

This is a historical community resource.

Its mission classifications should be treated as estimates.

## 25.2 Updated community heroic list

### Heroics quests — Short and very short heroics list

https://www.reddit.com/r/swtor/comments/1fa9gea/heroics_quests_short_very_short_heroics_list/

Useful for:

- Updated player observations.
- CorSec Crackdown ambush.
- Fast mission shortcuts.
- Stealth-related improvements.
- Community feedback.

## 25.3 Individual heroic timing reports

### Some Daily Heroic Times

https://www.reddit.com/r/swtor/comments/1ivke4n/

Useful for:

- Reported stealth completion times.
- Additional mission selection.
- Mission combinations.
- Comparison against older timings.

### Heroic Missions — Approximate Time to Complete Each

https://www.reddit.com/r/swtor/comments/11yrbf0/

Useful for:

- Republic heroic timings.
- Alternative mission durations.
- Mission comparison.

### Imperial solo timing report

https://www.reddit.com/r/swtor/comments/tb2mlh/

Useful for:

- Non-stealth performance comparisons.
- Credit efficiency.
- Planet selection.

## 25.4 Video timing reference

### SWTOR Ultimate Heroic Mission Guide

https://www.youtube.com/watch?v=9ROLKgh4yyI

Useful for comparing reported completion times across multiple planets.

Verify the video's game version and character conditions before treating its timings as representative.

## 25.5 Combat and stealth shortcuts

### SWTOR Easy Heroics and Dailies

https://gq-game-mods.blogspot.com/2019/12/swtor-easy-heroics-and-dailies.html

Useful for:

- Stealth routes.
- Avoiding unnecessary combat.
- Mission interactions.
- Belsavis encounter information.
- Champion-level enemy locations.

### SWTOR Heroic Quest Guide

https://swtorista.com/articles/swtor-heroic-quest-guide/

### SWTOR Difficult Fight Tips

https://swtorista.com/articles/swtor-difficult-fight-tips/

## 25.6 Mission databases

### SWTORISTA Quest Database

https://swtorista.com/quests/

https://swtorista.com/quests/index.php?planet=all

### TORCommunity

https://torcommunity.com/

https://torcommunity.com/database/

https://torcommunity.com/?catid=0&id=41

### Jedipedia SWTOR Database

https://swtor.jedipedia.net/en/

Useful for:

- Mission objectives.
- Enemy classifications.
- Required tasks.
- Faction restrictions.
- Weekly mission records.

Database entries can contain historical or deprecated mission versions.

Check that the mission record corresponds to the active game version.

## 25.7 Weekly repeat rules

### Official Game Update 7.0.1

https://www.swtor.com/patchnotes/game-update-7-0-1/

Historical official confirmation of weekly availability and repeat limits.

Review more recent patch notes before making current-version guarantees.

## 25.8 Makeb

### Makeb Reputation and Daily Area Guide

https://swtorista.com/articles/swtor-makeb-reputation-and-daily-area-guide/

### Makeb Daily Area Weekly

https://swtorista.com/quests/index.php?quest=republic-makeb-daily-area-makeb

### Basilisk Companion Guide

https://swtorista.com/companion/basilisk

The Basilisk guide also contains useful descriptions of individual mission encounters and efficient mission combinations.

## 25.9 Ruhnuk

### SWTORISTA Ruhnuk Daily Guide

https://swtorista.com/articles/ruhnuk-daily-guide/

Primary source for:

- Weekly requirements.
- Heroic mission objectives.
- Daily mission objectives.
- Natural Resources boss fight.
- Wildlife objectives.
- Repulsor Unit shortcuts.

### VULKK Ruhnuk Daily Area Guide

https://vulkk.com/2022/12/13/swtor-ruhnuk-daily-area-guide/

Primary source for:

- Geographical mission routing.
- Combined objectives.
- Heroics contributing to Daily Area progress.
- Excavation Site routes.
- Travel shortcuts.
- Recommended mission sequences.

### Ruhnuk Quest Database

https://swtorista.com/quests/index.php?planet=ruhnuk

## 25.10 Kessan's Landing

### SWTORISTA Kessan's Landing Daily Area and Reputation Guide

https://swtorista.com/articles/swtor-kessans-landing-daily-area-and-ord-mantell-reputation-guide/

Primary source for:

- Daily weekly requirements.
- Heroic weekly requirements.
- Heroics counting toward daily completion.
- Savrip tunnel mission combinations.
- Fort Ronnig objectives.
- Faction-specific missions.
- Mission giver locations.
- Droidbuster mechanics.

### Jedipedia Heroic Missions Weekly

https://swtor.jedipedia.net/en/qst/weekly-heroic-missions-kessans-landing

## 25.11 Specific planetary weekly references

### Republic Alderaan

https://swtorista.com/quests/index.php?quest=republic-alderaan-heroic-missions-alderaan

### Imperial Alderaan

https://swtorista.com/quests/index.php?quest=empire-alderaan-heroic-missions-alderaan

https://torcommunity.com/database/mission/USffFzE/heroic%2Bmissions:%2Balderaan/

### Imperial Balmorra

https://swtorista.com/quests/index.php?quest=empire-balmorra-heroic-missions-balmorra

### Imperial Belsavis

https://swtorista.com/quests/index.php?quest=empire-belsavis-heroic-missions-belsavis

### Imperial Corellia

https://swtorista.com/quests/index.php?quest=empire-corellia-heroic-missions-corellia

### Republic Coruscant

https://swtorista.com/quests/index.php?quest=republic-coruscant-heroic-missions-coruscant

### Imperial Dromund Kaas

https://swtorista.com/quests/index.php?quest=empire-dromund-kaas-heroic-missions-dromund-kaas

### Imperial Hoth

https://swtorista.com/quests/index.php?quest=empire-hoth-heroic-missions-hoth

### Republic Nar Shaddaa

https://torcommunity.com/database/mission/pHvH9dF/heroic%2Bmissions:%2Bnar%2Bshaddaa/

### Imperial Nar Shaddaa

https://swtorista.com/quests/index.php?quest=empire-nar-shaddaa-heroic-missions-nar-shaddaa

### Republic Taris

https://swtorista.com/quests/index.php?quest=republic-taris-heroic-missions-taris

### Imperial Taris

https://swtorista.com/quests/index.php?quest=empire-taris-heroic-missions-taris

### Republic Tatooine

https://torcommunity.com/database/mission/vCjAta7/heroic%2Bmissions:%2Btatooine/

### Imperial Tatooine

https://swtorista.com/quests/index.php?quest=empire-tatooine-heroic-missions-tatooine

## 25.12 Specific combat objective references

### The Brig Stompers

https://torcommunity.com/database/mission/BjNLRSB/heroic%2B2%2B%2Bthe%2Bbrig%2Bstompers/

### Crushing the Jedi Freedom Fighters

https://torcommunity.com/database/mission/tIfQnA9/heroic%2B2%2B%2Bcrushing%2Bthe%2Bjedi%2Bfreedom%2Bfighters/

---

# 26. Research methodology for future additions

When adding another planet or daily area, investigate the following.

## 26.1 Mission availability

- Is the area available to both factions?
- Are there different faction objectives?
- Are missions restricted by origin story?
- Is story progression required?
- Is a particular character level required?
- Are any missions collected from NPCs instead of terminals?
- Are there prerequisite missions?

## 26.2 Weekly objectives

- How many heroics are required?
- How many dailies are required?
- Do heroics count toward the daily weekly?
- Does repeating the same mission after reset count?
- How many times can the weekly be completed?
- Is a world boss required?
- Are bonus objectives eligible?
- Does a daily patrol provide overlapping progress?

## 26.3 Mission difficulty

Investigate:

- Mandatory enemy kills.
- Champion-level enemies.
- Elite enemies.
- Enemy waves.
- Ambushes.
- Boss mechanics.
- Interrupt requirements.
- Companion positioning requirements.
- Environmental hazards.
- Crowd control opportunities.
- Stealth shortcuts.
- Random item drops.
- Respawn delays.
- Group requirements.

## 26.4 Geographical optimization

Determine:

- Mission collection locations.
- Quick-travel locations.
- Heroic transport destinations.
- Shared mission locations.
- Shared enemy objectives.
- Shared interactive objects.
- Mission hand-in locations.
- Unlockable shortcuts.
- Opportunities to avoid returning to the same area.

The objective is to minimize total route time and combat exposure.

Do not rank missions exclusively by their individual completion time.

## 26.5 Route development

For every suitable shared area, attempt to establish:

### One-day strategy

A route capable of completing both weekly objectives in one day.

### Two-day strategy

A route that prioritizes easier missions and uses daily resets to avoid more difficult encounters where permitted.

### Alternative route

A substitution route for players who:

- Cannot complete an H4.
- Do not have stealth.
- Do not have certain travel unlocks.
- Have incomplete story progression.
- Encounter a crowded mission area.

## 26.6 Evidence quality

Prefer sources in the following order when available:

1. Direct testing in the current game version.
2. Official SWTOR patch notes.
3. Current mission objectives and mission logs.
4. Current mission databases.
5. Established walkthroughs.
6. Community timing reports.
7. Older community guides.

Keep historical estimates available when useful.

Clearly identify unverified assumptions.

Never invent mission completion times, requirements or reward quantities.

---

# 27. Known outstanding research

The following items require further verification.

## High priority

- [ ] Confirm Republic Belsavis weekly requirement.
- [ ] Confirm Republic Hoth weekly requirement.
- [ ] Confirm current weekly repeat limits.
- [ ] Confirm repeated Heroic 2+ credit for Ruhnuk.
- [ ] Confirm repeated Heroic 2+ credit for Kessan's Landing.
- [ ] Confirm repeated daily mission credit for both shared areas.
- [ ] Confirm whether both shared weeklies can be completed twice per character per week.
- [ ] Verify all selected missions against the current game version.
- [ ] Check whether game updates have changed mission availability.
- [ ] Verify current resource reward quantities.

## Medium priority

- [ ] Verify current non-stealth completion times.
- [ ] Verify combat difficulty for all unmarked missions.
- [ ] Compare stealth and non-stealth routes.
- [ ] Confirm the most efficient Makeb daily selection.
- [ ] Verify all named mission giver locations.
- [ ] Confirm faction differences in Everything Must Go.
- [ ] Verify the availability and prerequisites of Unstable Readings.
- [ ] Validate the Ruhnuk route without the Repulsor Unit.
- [ ] Validate the Kessan's Landing route without lava shortcuts.
- [ ] Review additional eligible planetary missions missing from the original historical list.

Do not prevent implementation of the existing guide while these research items remain open.

Keep appropriate indicators and warnings visible.

---

# 28. Possible future enhancements

These are optional proposals.

They are not required for the initial Version 3 implementation.

Do not implement them automatically without an additional request.

## 28.1 Interactive mission checkboxes

Allow users to mark missions as completed.

Update weekly progress automatically.

Example:

```text
Alderaan (4) — 2/4 completed
```

## 28.2 Character profiles

Allow separate tracking for multiple characters.

Possible profile information:

- Character name.
- Faction.
- Server.
- Combat style.
- Stealth availability.
- Companion influence.
- Current weekly progress.

## 28.3 Local storage

Persist progress through browser localStorage.

No external account or server should be required.

Include export and import functionality if implemented.

## 28.4 Mission filters

Potential filters:

- Very short only.
- Lower risk only.
- Hide ambushes.
- Hide bosses.
- Hide multiple-enemy missions.
- Hide Heroic 4 missions.
- Stealth available.
- Non-stealth player.
- Completed missions.
- Incomplete weeklies.

## 28.5 Automatic weekly planner

Allow users to enter:

- Available playtime.
- Number of available days.
- Preferred difficulty.
- Faction.
- Character capabilities.
- Completed missions.
- Remaining weekly objectives.

Produce a recommended schedule.

## 28.6 Estimated resource farming efficiency

Once current rewards are verified, calculate:

- Tech Fragments per minute.
- Commendations per minute.
- Credits per minute.
- Expected completion time.
- Combined weekly rewards.
- Rewards per character.
- Rewards across multiple characters.

Avoid double-counting rewards from overlapping objectives.

## 28.7 Additional areas

Potential future research candidates include:

- Ossus.
- Onderon.
- Mek-Sha.
- Iokath.
- Yavin IV.
- CZ-198.
- Black Hole.
- Section X.
- Oricon.
- Ziost.
- Manaan.
- Voss Interpreter's Retreat.
- Other current daily and heroic areas.

These areas require independent research before inclusion.

Do not assume their weekly structures match Ruhnuk or Kessan's Landing.

---

# 29. Testing and acceptance criteria

## 29.1 Mission database validation

Verify:

- [ ] 13 Republic planetary rows.
- [ ] 13 Imperial planetary rows.
- [ ] 26 total faction rows.
- [ ] 40 original Republic quick missions.
- [ ] 48 original Imperial quick missions.
- [ ] 88 combined original quick missions.
- [ ] 11 additional Republic heroics.
- [ ] 7 additional Imperial heroics.
- [ ] 106 total listed faction-specific heroics.
- [ ] Makeb daily selections excluded from heroic totals.
- [ ] Shared areas counted separately.
- [ ] No accidental duplicate missions within the same planet and faction.
- [ ] Weekly gap calculations are correct.
- [ ] All provisional requirements retain their indicators.

## 29.2 Faction filtering validation

Verify:

- [ ] All displays both factions.
- [ ] Republic displays only Republic planetary rows.
- [ ] Imperial displays only Imperial planetary rows.
- [ ] Shared areas remain visible with every filter.
- [ ] The selected faction button is highlighted.
- [ ] Switching filters does not duplicate rows.
- [ ] Switching filters does not remove shared area information.

## 29.3 Route validation

Verify:

- [ ] Ruhnuk has a one-day route.
- [ ] Ruhnuk has a two-day route.
- [ ] Kessan's Landing has a one-day route.
- [ ] Kessan's Landing has a two-day route.
- [ ] Each route displays weekly requirements.
- [ ] Each route contains a numbered mission sequence.
- [ ] Faction-specific substitutions are clearly identified.
- [ ] Difficult bosses are clearly marked.
- [ ] Repeat-credit assumptions are explicitly identified.
- [ ] Mission totals match the stated target.
- [ ] Required NPC pickups are included.

## 29.4 Browser testing

Test in available modern browsers.

Recommended:

- Google Chrome.
- Microsoft Edge.
- Firefox.
- Android Chrome.
- Samsung Internet.

Recommended viewport widths:

- 1920px.
- 1440px.
- 1280px.
- 1024px.
- 768px.
- 412px.
- 375px.
- 360px.

Verify:

- [ ] No unintended horizontal overflow.
- [ ] No clipped mission names.
- [ ] No overlapping buttons.
- [ ] Icons render correctly.
- [ ] The table remains readable.
- [ ] Route panels expand and collapse.
- [ ] Browser zoom works correctly.
- [ ] Keyboard navigation is usable.
- [ ] No JavaScript console errors.

## 29.5 Offline testing

Verify:

- [ ] The HTML opens directly from disk.
- [ ] All data is available without internet access.
- [ ] Faction filtering works offline.
- [ ] Collapsible sections work offline.
- [ ] No external libraries are requested at runtime.

## 29.6 Printing

Verify:

- [ ] Print preview is readable.
- [ ] Navigation buttons are excluded.
- [ ] Route details are printed.
- [ ] Dark backgrounds are removed.
- [ ] Mission names remain legible.
- [ ] Pages do not contain unnecessary blank sections.

---

# 30. Definition of completion

The initial project implementation is complete when:

1. The standalone HTML guide has been generated.
2. All established Republic and Imperial mission data is included.
3. The fifth mission column is functional.
4. Weekly requirements are displayed.
5. Difficulty indicators and the legend are present.
6. The general weekly completion strategy is included.
7. Both shared daily areas are implemented.
8. Both one-day and two-day routes are provided for each shared area.
9. Faction filtering functions correctly.
10. The HTML works offline.
11. The interface is usable on desktop and mobile.
12. The reference links are included.
13. Outstanding research is identified honestly.
14. Available browser and functional tests have been completed.
15. Documentation reflects the implemented version.
16. Changes have been committed to the configured GitHub repository where available and authorized.

---

# 31. Initial Codex implementation request

When beginning this project in a new Codex workspace, use the following instruction.

> Read this entire requirements document before starting.
>
> Inspect the existing project folder and GitHub repository.
>
> Create a standalone HTML application named index.html
> using the requirements, mission data, geographical routes,
> design specifications and research sources provided here.
>
> Implement the complete Version 3 scope.
>
> Preserve the original mission classifications, weekly requirements,
> difficulty indicators and additional mission selections unless
> better evidence establishes that a correction is needed.
>
> Include the shared Ruhnuk and Kessan's Landing sections with
> collapsible one-day and two-day strategies.
>
> Keep both shared areas visible regardless of faction selection.
>
> Use a responsive dark-themed interface designed for quick reference
> during gameplay.
>
> The final application must be a single standalone HTML file that
> functions offline without external dependencies.
>
> Review outstanding research items and verify what is practical.
> Keep unverified information clearly identified.
>
> Test the application at multiple desktop and mobile resolutions.
> Verify the mission counts, faction filtering, weekly calculations,
> collapsible routes and offline behavior.
>
> Create the appropriate project documentation, README and changelog.
>
> Use the configured GitHub repository for version control.
> Commit meaningful completed changes and synchronize with the
> remote repository when authorized.
>
> Do not implement the optional future enhancements until requested.
>
> Provide a concise completion report identifying the files created,
> tests performed, outstanding verification items and GitHub status.

---

End of project specification.