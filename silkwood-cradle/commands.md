# The Silkwood Cradle — Avrae command package

Cell size is **50 px** for every room (`-options c50`). Images are gridless and borderless; OTFBM draws its own grid and border.

All images are hosted on GitHub raw (`https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/silkwood-cradle/...`). **Discord CDN and Imgur do not work.** Each file is a .jpg under 1 MB.

Primary flag is **`-bg`**. If the alias on your server does not accept `-bg`, try **`-mapbg`** as a fallback.

OTFBM coordinates: column letters start at **A** on the left, row numbers start at **1** at the **top**. Large (`L`) is 2×2 from the listed square (the token's top-left). Medium (`M`) takes one square.

Dense forest (dark canopy) around the edges of every map is impassable.

Start initiative, attach the map to a `DM` combatant, and put the global effect on the tracker at initiative 20 (Rooms 1 to 3; the puzzle room has no fight; the boss block swaps it out):

```
!multiline
!init begin
!i add 0 DM -p 20
!init add 0 "Thrumming Silk" -p 20 -desc "Init 20: roll 1d5 to pick one player character (party list order). DC 13 Dex save. Fail: yanked 10 ft toward the nearest monster and Prone. Replaced by Brood Pulse in the boss room."
```

**Each round at initiative 20:**

```
!r 1d5 Thrumming Silk target
```

```
!i os <name> dex -dc 13
```

**Moving to the next room (same combat):**
1. `!tidy` as its own message, to clear dead monsters (if it fails, `!init remove <name>` for each).
1b. `!map clear` as its own message, to wipe the finished room's overlay and token positions.
2. The next room's `!map` line.
3. One `!multiline` with `!i reroll` first, then the room's `!init madd` lines, then `!init opt DM -p 20` and `!init opt "Thrumming Silk" -p 20`.
4. A bare `!map`, then the room's starting-area overlay and reposition line.

**Condition effects (paste when a condition lands).** Avrae attack automation can miss riders, so after each monster attack check the stat block (Shambling Mound pull and Engulf, Ettercap Poisoned and Web Strand, Giant Spider Web, Phase Spider paralysis at 0 HP).

```
!init effect <name> Prone dis -desc "Prone (Thrumming Silk, Hidden Pit): melee attacks vs it have advantage, ranged have disadvantage; its attacks have disadvantage; half movement to stand."
!init effect <name> Restrained dis -sdis dex -desc "Restrained (webs, Web Strand, Brood Pulse): Speed 0; attacks vs it have advantage; its attacks have disadvantage; disadvantage on Dex saves."
!init effect <name> Grappled -desc "Grappled/Engulfed by a Shambling Mound (escape DC 14): Blinded and Restrained, takes damage at the start of the mound's turns (see stat block)."
!init effect <name> Poisoned dis -cdis all -dur 1 -desc "Poisoned (Ettercap bite): disadvantage on attack rolls and ability checks."
!init effect <name> "Bog Stuck" -dur 1 -desc "Bog: Speed 0 until the start of its next turn."
```

---

## Room 1 — The Drowned Ford

**Grid:** 20×16 (A–T, rows 1–16)  
**Image:** `r1-drowned-ford.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/silkwood-cradle/r1-drowned-ford.jpg
```

Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/silkwood-cradle/r1-drowned-ford.jpg`

**Terrain (for the DM):**
- **Bog (difficult terrain):** **B6:S11**, the dark water band across the map.
- **Dead Ash (interactable, impassable):** **J12:K13** on the south bank.
- **Warden's sign (clue):** **E3**. **Axe in stump (clue):** **Q3**.
- **Dense forest:** columns **A** and **T**, and row **1** except the trail at **I1:L1**.

**Trigger zones (check these squares):**
- **Bog:** a creature that starts its turn in **B6:S11** makes a DC 12 Str save (`!i os <name> str -dc 12`). Fail: Speed 0 until its next turn (paste Bog Stuck). Mounds are immune.
  - *Read when triggered:* "The black mud sucks at your legs and will not let go."
- **Dead Ash:** from any square touching **J12:K13**, action + DC 12 Str (Athletics). It falls north across **J6:K11**, which becomes normal terrain.
  - *Read when triggered:* "The rotten ash groans, cracks and crashes across the bog, a trunk-wide road over the water."
- **Thrumming Silk (global):** at initiative 20.
  - *Read when triggered:* "Every strand of silk in the trees hums at once, and one line snaps tight around your ankle."

**Monsters:** both Mounds wait submerged in the bog.

```
!multiline
!init madd "Shambling Mound" -name 1Mound -group Mounds -note "Location: E8 | Size: L (submerged)"
!init madd "Shambling Mound" -name 2Mound -group Mounds -note "Location: O8 | Size: L (submerged)"
```

Then, as its own message:

```
!map
```

**Starting area (H14:M16):** after the `!map`, draw it and tell players:

```
!map -over line,30,15,g,h15,m15
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move J15`).
```

---

## Room 2 — The Brood Nursery (horde)

**Grid:** 24×20 (A–X, rows 1–20)  
**Image:** `r2-brood-nursery.jpg` (1200×1000 px)

```
!map -mapsize 24x20 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/silkwood-cradle/r2-brood-nursery.jpg
```

Fallback: `!map -mapsize 24x20 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/silkwood-cradle/r2-brood-nursery.jpg`

**Terrain (for the DM):**
- **Sticky Webs (drawn webs with egg sacs):** **D4:I9**, **P4:U9**, **H12:Q15**.
- **Cocoons (hang overhead, squares passable):** **K9**, **L9** (Pell Harrow, alive, kicking), **M9**, **N9**.
- **Moth-sign banner (clue):** **K3:N3** (egg, worm, cocoon, moth).
- **Moth-Oil Lamp (interactable):** **W10**.
- **Dense forest:** columns **A** and **X**, and row **1** except the trail at **K1:N1**.

**Trigger zones (check these squares):**
- **Sticky Webs:** a creature that enters a web for the first time on a turn or starts its turn there makes a DC 12 Dex save. Fail: Restrained (escape: action + DC 12 Str (Athletics)). Ettercaps and Giant Spiders ignore webs.
  - *Read when triggered:* "The silk grabs like glue, and the whole sheet trembles under you."
- **Moth-Oil Lamp:** from **V9:V11** (or any square touching W10), action + DC 12 Dex check, or a ranged attack vs AC 12. Each creature in a web makes a DC 12 Dex save: 2d6 fire, half on a success. All webs burn away for the rest of the fight.
  - *Read when triggered:* "The lamp smashes, and blue flame races along every strand of silk at once."
- **Thrumming Silk (global):** at initiative 20.

**Monsters:** Ettercaps tend the webs; Giant Spiders cling to the trees at the clearing's corners.

```
!multiline
!i reroll
!init madd Ettercap -name 1Ettercap -group Ettercaps -note "Location: E5 | Size: M"
!init madd Ettercap -name 2Ettercap -group Ettercaps -note "Location: H8 | Size: M"
!init madd Ettercap -name 3Ettercap -group Ettercaps -note "Location: Q5 | Size: M"
!init madd Ettercap -name 4Ettercap -group Ettercaps -note "Location: T8 | Size: M"
!init madd Ettercap -name 5Ettercap -group Ettercaps -note "Location: J13 | Size: M"
!init madd Ettercap -name 6Ettercap -group Ettercaps -note "Location: M14 | Size: M"
!init madd Ettercap -name 7Ettercap -group Ettercaps -note "Location: P12 | Size: M"
!init madd "Giant Spider" -name 1GSpider -group GiantSpiders -note "Location: B4 | Size: L"
!init madd "Giant Spider" -name 2GSpider -group GiantSpiders -note "Location: V4 | Size: L"
!init madd "Giant Spider" -name 3GSpider -group GiantSpiders -note "Location: B14 | Size: L"
!init madd "Giant Spider" -name 4GSpider -group GiantSpiders -note "Location: V14 | Size: L"
!init opt DM -p 20
!init opt "Thrumming Silk" -p 20
```

Then, as its own message:

```
!map
```

**Starting area (J18:O20):**

```
!map -over line,30,15,g,j19,o19
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move L19`).
```

---

## Room 3 — The Larder

**Grid:** 20×16 (A–T, rows 1–16)  
**Image:** `r3-larder.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/silkwood-cradle/r3-larder.jpg
```

Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/silkwood-cradle/r3-larder.jpg`

**Terrain (for the DM):**
- **Hidden Pit (hidden, not drawn on the map):** **I6:L9**, 10 ft deep, under a silk sheet that looks like the rest of the floor.
- **Cocoon rack (impassable):** **C3:F4**.
- **Hoist Rope (interactable):** the stake at **P4**.
- **Vaelith's journal (clue):** pinned to the stake at **R6**.
- **Dense forest:** columns **A** and **T**, and row **1** except the trail at **I1:L1**.

**Trigger zones (check these squares):**
- **Hidden Pit:** a creature that isn't a monster and enters **I6:L9** for the first time on a turn makes a DC 13 Dex save. Fail: falls 10 ft, 1d6 bludgeoning and Prone. Climbing out costs 15 ft of movement. Once revealed (fall, Hoist Rope, or Pell's warning), creatures can walk around it.
  - *Read when triggered:* "The silk gives way under your boot, and you drop into a pit of gnawed bones."
- **Hoist Rope:** from any square touching **P4**, an action pulls the sheet off the pit and reveals **I6:L9** to everyone.
  - *Read when triggered:* "The rope runs up into the branches, and a whole sheet of silk lifts away from the middle of the clearing, showing a black pit."
- **Thrumming Silk (global):** at initiative 20.

**Monsters:** the Owlbears wait on the north side of the pit.

```
!multiline
!i reroll
!init madd Owlbear -name 1Owlbear -group Owlbears -note "Location: J3 | Size: L"
!init madd Owlbear -name 2Owlbear -group Owlbears -note "Location: D7 | Size: L"
!init madd Owlbear -name 3Owlbear -group Owlbears -note "Location: O7 | Size: L"
!init opt DM -p 20
!init opt "Thrumming Silk" -p 20
```

Then, as its own message:

```
!map
```

**Starting area (H14:M16):**

```
!map -over line,30,15,g,h15,m15
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move J15`).
```

After the fight: `!tidy` and `!map clear`. The puzzle room has no combat, so you can `!init end` here and `!init begin` again for the boss, or keep initiative running and skip turns.

---

## Room 4 — The Moonmoth Loom (puzzle, no combat)

**Grid:** 16×12 (A–P, rows 1–12)  
**Image:** `r4-moonmoth-loom.jpg` (800×600 px)

```
!map -mapsize 16x12 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/silkwood-cradle/r4-moonmoth-loom.jpg
```

Fallback: `!map -mapsize 16x12 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/silkwood-cradle/r4-moonmoth-loom.jpg`

**Terrain (for the DM):**
- **Loom beam (impassable):** **D3:M3**; the carving "Sing me as I grow" is at **H3**.
- **Strands:** **E4** Wing (moth), **G4** Egg, **J4** Shroud (cocoon), **L4** Worm (caterpillar).
- **Silk Gate (sealed):** **G1:J1**. AC 12, 30 HP, Vulnerability to fire.
- **Dense forest:** columns **A** and **P**, and row **1** outside the gate.

**Solution:** pluck in order **G4, L4, J4, E4** (an action each, from an adjacent square).
- *Read on each right pluck:* "The strand rings like a harp, and a thread of moonlight runs along the beam."
- *Read on success:* "The silk gate parts like a curtain. On the beam, a silver cocoon splits, and a moth the size of your hand flutters down onto your shoulder, glowing."
- **Wrong pluck:** order resets; each creature in the room: `!i os <name> con -dc 13`, 2d6 thunder, half on a success.
- **Brute force (gate broken):** the party rolls initiative with Disadvantage in the boss room.

**Starting area (F10:K12):**

```
!map -over line,30,15,g,f11,k11
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move H11`).
```

---

## Boss Room — The Cradle

**Grid:** 24×20 (A–X, rows 1–20)  
**Image:** `boss-cradle.jpg` (1200×1000 px)

```
!map -mapsize 24x20 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/silkwood-cradle/boss-cradle.jpg
```

Fallback: `!map -mapsize 24x20 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/silkwood-cradle/boss-cradle.jpg`

**Terrain (for the DM):**
- **Dead Oak (impassable, climbable by Vaelith and Phase Spiders):** **K2:N5**.
- **Silk Bowl (outlined white):** **G7:R15**.
- **Brood Sac (objective):** **L10:M11**.
- **Cocoons with living woodcutters:** **C4**, **E15**, **T5**, **V14** (an action from an adjacent square cuts one free).
- **Dense forest:** columns **A** and **X**, and row **1**.

**Trigger zones (check these squares):**
- **Brood Pulse (replaces Thrumming Silk):** at initiative 20, each player character in **G7:R15** makes a DC 13 Dex save (`!i os <name> dex -dc 13`). Fail: Restrained until the start of its next turn (`!init effect <name> Restrained dis -sdis dex -dur 1 -desc "Brood Pulse"`). Ends when the sac is destroyed.
  - *Read when triggered:* "The sac heaves, and a wave of wet silk rolls across the bowl."
- **Silk Shroud (once):** when Vaelith first drops to **61 HP or fewer** (from 123): she gains 20 temp HP (`!init thp Vaelith 20`) and Magic of the Spider Queen recharges.
  - *Read when triggered:* "She spins so fast she blurs, and comes out wrapped in armor of fresh silk."
- **Brood Sac:** AC 12, 40 HP, Vulnerability to fire, Immunity to poison and psychic. While it stands, Vaelith regains 10 HP at the start of each of her turns (`!init hp Vaelith 10`).
  - *Read when destroyed:* "The sac bursts in a flood of grey fluid, and the silk across the glade goes slack."
- **Moonmoth (if the puzzle was solved):** for 1 minute (10 rounds) its light is sunlight in a 15-ft Emanation (3 squares) from the character it rides. While Vaelith is inside it she has Disadvantage on attack rolls and ability checks (`!init effect Vaelith "Moonmoth Light" dis -desc "Sunlight Sensitivity while within 15 ft of the moonmoth's character"` while she's in range).

**Monsters:**

```
!multiline
!init remove "Thrumming Silk"
!init add 0 "Brood Pulse" -p 20 -desc "Init 20: each PC in G7:R15 makes a DC 13 Dex save or is Restrained until the start of its next turn. Ends when the Brood Sac is destroyed."
!init add 0 "Brood Sac" -p 0 -hp 40 -ac 12 -desc "Object at L10:M11. Vulnerable to fire; immune to poison and psychic. While it stands, Vaelith regains 10 HP at the start of each of her turns."
!i reroll
!init madd Drider -name Vaelith -note "Location: L6 | Size: L"
!init madd "Phase Spider" -name 1Phase -group PhaseSpiders -note "Location: H8 | Size: L"
!init madd "Phase Spider" -name 2Phase -group PhaseSpiders -note "Location: Q8 | Size: L"
!init madd "Phase Spider" -name 3Phase -group PhaseSpiders -note "Location: H13 | Size: L"
!init madd "Phase Spider" -name 4Phase -group PhaseSpiders -note "Location: Q13 | Size: L"
!init opt DM -p 20
!init opt "Brood Pulse" -p 20
```

If `-hp`/`-ac` aren't accepted on `!init add`, add the sac with `!init add 0 "Brood Sac" -p 0` and then `!init opt "Brood Sac" -hp 40 -ac 12`. If the gate was broken, the party rolled with Disadvantage: use `!i reroll` and have players `!init opt <name> -p <lower roll>` as needed.

Then, as its own message:

```
!map
```

**Starting area (J18:O20, south edge):**

```
!map -over line,30,15,g,j19,o19
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move L19`).
```

When Vaelith drops to 0 HP, the fight ends (`!init end`). If the sac still stands, the brood will hatch within a tenday; if it's destroyed, the Silkwood is free. Cut the four woodcutters out of their cocoons.
