# The Gilded Hunt — Avrae command package

Cell size is **50 px** for every room (`-options c50`). Images are gridless and borderless; OTFBM draws its own grid and border.

All images are hosted on GitHub raw (`https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/gilded-hunt/...`). **Discord CDN and Imgur do not work.** Each file is a .jpg under 1 MB.

Primary flag is **`-bg`**. If the alias on your server does not accept `-bg`, try **`-mapbg`** as a fallback.

OTFBM coordinates: column letters start at **A** on the left, row numbers start at **1** at the **top**. A1 is the top-left cell. Large (`L`) is 2×2 from the listed square (the token's top-left). Medium (`M`) takes one square.

Dense forest (dark canopy) around the edges of every map is impassable unless the text says otherwise.

Start initiative, attach the map to a `DM` combatant, and put the global effect on the tracker at initiative 20 (it stays for Rooms 1 to 3; the boss block swaps it out):

```
!multiline
!init begin
!i add 0 DM -p 20
!init add 0 "Gilded Mark" -p 20 -desc "Init 20: roll 1d5 to pick one player character (order of the party list). It makes a DC 13 Wis save. Fail: it is Quarry until init 20 next round; attack rolls against it have Advantage. Monsters are never marked. Replaced by The Last Hunt in the boss room."
```

**Each round at initiative 20:** roll the target, then the save, then mark a failure:

```
!r 1d5 Gilded Mark target
```

```
!i os <name> wis -dc 13
```

```
!init effect <name> Quarry -dur 1 -desc "Gilded Mark: attack rolls against this creature have Advantage until initiative 20 next round."
```

**Moving to the next room (same combat):**
1. `!tidy` as its own message, to clear dead monsters (if it fails, `!init remove <name>` for each).
1b. `!map clear` as its own message, to wipe the finished room's overlay and token positions, so characters must reposition in the green zone.
2. The next room's `!map` line.
3. One `!multiline` with `!i reroll` first, then the room's `!init madd` lines, then `!init opt DM -p 20` and `!init opt "Gilded Mark" -p 20`.
4. A bare `!map`, then the room's starting-area overlay and reposition line.

**Forced saves (PCs):** `!i os <name> <save> -dc X`, e.g. `!i os Gareth dex -dc 14` for the Log Run.

**Condition effects (paste when a condition lands).** A bare condition name does nothing in Avrae, so add the arguments. Avrae attack automation can also miss riders, so after each monster attack check the stat block and add anything it skipped (Saber-Toothed/Dire Wolf Prone riders, Weretiger curse, Rakshasa curse).

```
!init effect <name> Prone dis -desc "Prone (Log Run, snare drop, Dire Wolf bite): melee attacks vs it have advantage, ranged have disadvantage; its attacks have disadvantage; half movement to stand."
!init effect <name> Restrained dis -sdis dex -desc "Restrained (Snare Field): hoisted upside down. Speed 0; attacks vs it have advantage; its attacks have disadvantage; disadvantage on Dex saves. Escape: action + DC 13 Athletics/Acrobatics, or cut the rope (AC 10, 5 HP)."
!init effect <name> Frightened dis -cdis all -desc "Frightened (Unsettling Visage / Shed the Face / Baleful Command): disadvantage on attacks and checks while the source is in sight; can't move closer to it."
!init effect <name> Incapacitated -dur 1 -end -desc "Incapacitated (Baleful Command): no actions, bonus actions or reactions until the start of the Rakshasa's next turn."
!init effect <name> "Weretiger Curse" -desc "Cursed by a Weretiger bite: if it drops to 0 HP it becomes a Weretiger under the DM's control instead (see stat block)."
!init effect <name> "Rakshasa Curse" -desc "Cursed Touch: gains no benefit from a Short or Long Rest while cursed."
```

---

## Room 1 — The Felling Ground

**Grid:** 20×16 (A–T, rows 1–16)  
**Image:** `r1-felling-ground.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/gilded-hunt/r1-felling-ground.jpg
```

Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/gilded-hunt/r1-felling-ground.jpg`

**Terrain (for the DM):**
- **Log stack (impassable):** the chained trunks on the slope at **C1:G3**.
- **Felling Lane (orange outline):** the bare earth lane **C4:G16**.
- **Chain Pin (interactable):** the iron pin with a gold cap at **I2**, chained to the stack.
- **Rowan stumps (half cover):** **K5**, **O3**, **R8**, **I11**, **P13**; the carved stump with the red rowan knot (clue) is **L9**.
- **Tally board (clue):** **S2**.
- **Dense forest:** columns **A:B** are impassable.

**Trigger zones (check these squares):**
- **Log Run:** when the pin is pulled, every creature in **C4:G16** makes a DC 14 Dex save: 3d8 bludgeoning and Prone on a failure, half on a success. The stack holds two runs; after the second, the lane is just open ground.
  - *Read when triggered:* "The pin snaps free, the chain whips away, and a wall of tumbling trunks thunders down the lane."
- **Chain Pin:** usable from any square touching **I2** (**H1:J3**). Action + DC 13 Str (Athletics), or any single hit of 10+ damage against AC 12. Weretigers pull it when two or more players stand in the lane.
- **Gilded Mark (global):** at initiative 20.
  - *Read when triggered:* "A hunting horn sounds somewhere in the trees, and golden eyes open in the leaves, all of them looking at one of you."

**Monsters:** 1Weretiger waits beside the pin; 2Weretiger is on the east side among the stumps. The Sabers spread across the clearing, one at the lane's east edge.

```
!multiline
!init madd "Weretiger" -name 1Weretiger -group Weretigers -note "Location: J2 | Size: M"
!init madd "Weretiger" -name 2Weretiger -group Weretigers -note "Location: Q4 | Size: M"
!init madd "Saber-Toothed Tiger" -name 1Saber -group Sabers -note "Location: H7 | Size: L"
!init madd "Saber-Toothed Tiger" -name 2Saber -group Sabers -note "Location: L6 | Size: L"
!init madd "Saber-Toothed Tiger" -name 3Saber -group Sabers -note "Location: O9 | Size: L"
!init madd "Saber-Toothed Tiger" -name 4Saber -group Sabers -note "Location: R11 | Size: L"
!init madd "Saber-Toothed Tiger" -name 5Saber -group Sabers -note "Location: J12 | Size: L"
```

Weretigers start Medium in human form; on their first turn they Shape-Shift to hybrid form (Large, 2×2), so treat their tokens as Large from then on.

Then, as its own message:

```
!map
```

**Starting area (K14:P16):** after the `!map`, draw it and tell players:

```
!map -over line,30,15,g,k15,p15
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move M15`).
```

---

## Room 2 — The Quarry Pens

**Grid:** 20×16 (A–T, rows 1–16)  
**Image:** `r2-quarry-pens-v2.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/gilded-hunt/r2-quarry-pens-v2.jpg
```

Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/gilded-hunt/r2-quarry-pens-v2.jpg`

**Terrain (for the DM):**
- **Ancient oak trunk (impassable):** **I2:L5**.
- **Hanging cages:** **G3** (Doppel1), **N3** (Wenna Pike, the real prisoner), **M6** (Doppel2). They hang 10 ft up; a creature can drop from one as part of its move.
- **Gilt card (clue):** nailed to the oak at **J6**.
- **Snare Field (hidden, not drawn on the map):** **F8:O12**.
- **Snare Winch (interactable):** **C9**, its line running east into the field.
- **Dense forest:** the canopy border (column **A**, row **1**, column **T**, and the south corners) is impassable.

**Trigger zones (check these squares):**
- **Snare Field:** a creature that isn't a monster and enters **F8:O12** for the first time on a turn makes a DC 13 Dex save. Fail: hoisted upside down and Restrained (paste the Restrained effect). Escape: action + DC 13 Str (Athletics) or Dex (Acrobatics), or cut the rope (AC 10, 5 HP).
  - *Read when triggered:* "A loop snaps tight around your ankle and the world flips; you swing upside down over the leaves."
- **Snare Winch:** usable from any square touching **C9** (**B8:D10**). Action + DC 12 Str (Athletics), or thieves' tools. Every snare springs empty; hoisted creatures drop for 1d6 bludgeoning and land Prone. The field is then safe.
  - *Read when triggered:* "The winch spins free with a crack, and every rope in the clearing leaps out of the leaves at once."
- **Gilded Mark (global):** at initiative 20.

**Monsters:** The Doppelgangers start in the cages at G3 and M6, looking like woodcutters. The Displacer Beasts lurk at the clearing's corners and close in once someone is snared.

```
!multiline
!i reroll
!init madd "Doppelganger" -name 1Doppel -group Doppelgangers -note "Location: G3 | Size: M"
!init madd "Doppelganger" -name 2Doppel -group Doppelgangers -note "Location: M6 | Size: M"
!init madd "Displacer Beast" -name 1Displacer -group Displacers -note "Location: C3 | Size: L"
!init madd "Displacer Beast" -name 2Displacer -group Displacers -note "Location: Q4 | Size: L"
!init madd "Displacer Beast" -name 3Displacer -group Displacers -note "Location: C12 | Size: L"
!init madd "Displacer Beast" -name 4Displacer -group Displacers -note "Location: Q12 | Size: L"
!init opt DM -p 20
!init opt "Gilded Mark" -p 20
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

## Room 3 — The Burning Run (horde)

**Grid:** 24×20 (A–X, rows 1–20)  
**Image:** `r3-burning-run.jpg` (1200×1000 px)

```
!map -mapsize 24x20 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/gilded-hunt/r3-burning-run.jpg
```

Fallback: `!map -mapsize 24x20 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/gilded-hunt/r3-burning-run.jpg`

**Terrain (for the DM):**
- **Briar wall (impassable):** column **A**.
- **Burning Bracken (orange-outlined fire):** **B4:F9**, **S4:W9**, **I10:P12**.
- **Standing stone (clue):** **L5**.
- **Flume (impassable channel):** column **X**; the **Flume Gate** (interactable) is the wooden gate at **X16**.

**Trigger zones (check these squares):**
- **Burning Bracken:** a creature that enters a burning patch for the first time on a turn or starts its turn there makes a DC 13 Dex save: 2d6 fire on a failure, half on a success. Hell Hounds are immune.
  - *Read when triggered:* "The bracken flares around your legs, and heat bites through your boots."
- **Flume Gate:** usable from any square touching **X16** (**W15:W17**). Action + DC 13 Str (Athletics). Water floods the run and puts out all three patches for the rest of the fight.
  - *Read when triggered:* "The gate bangs open and spring water pours across the run in a hissing wave of steam."
- **Gilded Mark (global):** at initiative 20.

**Monsters:** The Hounds lie inside the burning patches; the Dire Wolves wait outside the fire, one beside the flume gate.

```
!multiline
!i reroll
!init madd "Hell Hound" -name 1Hound -group HellHounds -note "Location: C5 | Size: M"
!init madd "Hell Hound" -name 2Hound -group HellHounds -note "Location: E8 | Size: M"
!init madd "Hell Hound" -name 3Hound -group HellHounds -note "Location: T5 | Size: M"
!init madd "Hell Hound" -name 4Hound -group HellHounds -note "Location: V8 | Size: M"
!init madd "Hell Hound" -name 5Hound -group HellHounds -note "Location: J11 | Size: M"
!init madd "Hell Hound" -name 6Hound -group HellHounds -note "Location: L10 | Size: M"
!init madd "Hell Hound" -name 7Hound -group HellHounds -note "Location: N11 | Size: M"
!init madd "Hell Hound" -name 8Hound -group HellHounds -note "Location: O12 | Size: M"
!init madd "Dire Wolf" -name 1DireWolf -group DireWolves -note "Location: H6 | Size: L"
!init madd "Dire Wolf" -name 2DireWolf -group DireWolves -note "Location: Q6 | Size: L"
!init madd "Dire Wolf" -name 3DireWolf -group DireWolves -note "Location: V15 | Size: L"
!init madd "Dire Wolf" -name 4DireWolf -group DireWolves -note "Location: G14 | Size: L"
!init opt DM -p 20
!init opt "Gilded Mark" -p 20
```

Then, as its own message:

```
!map
```

**Starting area (J18:O20):** after the `!map`, draw it and tell players:

```
!map -over line,30,15,g,j19,o19
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move L19`).
```

---

## Boss Room — The Hollow Oak

**Grid:** 24×20 (A–X, rows 1–20)  
**Image:** `boss-hollow-oak.jpg` (1200×1000 px)

```
!map -mapsize 24x20 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/gilded-hunt/boss-hollow-oak.jpg
```

Fallback: `!map -mapsize 24x20 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/gilded-hunt/boss-hollow-oak.jpg`

**Terrain (for the DM):**
- **Hollow Oak (impassable):** **J1:O6**. Panthers can climb it and drop to any square within 10 ft (2 squares) of the trunk.
- **Crane's corpse (clue):** at the mouth of the hollow, **M7**. Vashkar's antler chair is at **J7**.
- **Gilded Cage (objective):** the gold cage holding the rowan sapling at **L9**.
- **Rowan's Ring (red outline):** **H8:Q13**.
- **Fallen crown limbs (difficult terrain, half cover):** **C5:F9** and **S5:V9**.

**Trigger zones (check these squares):**
- **The Last Hunt (replaces the Gilded Mark):** at initiative 20, each player character makes a DC 15 Wis save (`!i os <name> wis -dc 15`). Fail: 3d6 psychic and Quarry until init 20 next round (paste the Quarry effect). Once the cage is open, anyone standing in **H8:Q13** is immune.
  - *Read when triggered:* "The man in Crane's coat laughs, and for a moment every shadow in the glade has stripes. Something inside you wants very badly to run."
- **Shed the Face (once):** when Vashkar first drops to **110 HP or fewer** (bloodied, from 221), every creature within 30 ft (6 squares) makes a DC 15 Wis save or is Frightened of him until the end of its next turn; he then moves up to his speed without provoking Opportunity Attacks.
  - *Read when triggered:* "He hooks his claws under his own jaw and peels Crane's face away like a mask. Beneath it is a tiger's head, grinning."
- **Gilded Cage (objective):** L9, AC 15, 30 HP, immune to poison and psychic. Or, from an adjacent square, action + DC 15 Str (Athletics), or thieves' tools + DC 15 Dex. When it opens: remove The Last Hunt's effect on creatures in **H8:Q13**; Vashkar loses Greater Magic Resistance, can't cast Fly, Invisibility or Plane Shift, and his Fiendish Restoration fails if he dies. Vashkar never touches the cage himself.
  - *Read when triggered:* "The gold bars spring apart. The sapling straightens, and red-berried roots race out across the glade. Vashkar hisses as if burned."

**Monsters:**

```
!multiline
!init remove "Gilded Mark"
!init add 0 "Last Hunt" -p 20 -desc "Init 20: each PC makes a DC 15 Wis save. Fail: 3d6 psychic and Quarry (attacks vs it have Advantage) until init 20 next round. After the Gilded Cage opens, creatures in H8:Q13 are immune."
!init add 0 "Gilded Cage" -p 0 -hp 30 -ac 15 -desc "Object at L9. Immune poison and psychic. Or action + DC 15 Athletics / thieves' tools DC 15 Dex. Opening it: Vashkar loses Greater Magic Resistance, Fly, Invisibility, Plane Shift and Fiendish Restoration."
!i reroll
!init madd Rakshasa -name Vashkar -note "Location: K7 | Size: M"
!init madd Panther -name 1Panther -group Panthers -note "Location: J4 | Size: M (in the oak)"
!init madd Panther -name 2Panther -group Panthers -note "Location: O4 | Size: M (in the oak)"
!init madd Panther -name 3Panther -group Panthers -note "Location: M11 | Size: M"
!init opt DM -p 20
!init opt "Last Hunt" -p 20
```

Then, as its own message:

```
!map
```

Vashkar starts beside his antler chair at **K7**, two squares from the cage. Two Panthers crouch on the oak's limbs (**J4**, **O4**), and one sits beside the cage at **M11**. If `-hp`/`-ac` aren't accepted on `!init add` on your server, add the cage with `!init add 0 "Gilded Cage" -p 0` and then `!init opt "Gilded Cage" -hp 30 -ac 15`.

**Starting area (J18:O20, south edge):** after the `!map`, draw it and tell players:

```
!map -over line,30,15,g,j19,o19
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move L19`).
```

When Vashkar drops to 0 HP, the fight ends (`!init end`). If the cage was still closed, his body turns to ichor and he will return at the next new moon; if it was open, he's gone for good.
