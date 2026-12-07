# The Hollow Saint of Vauremont — Avrae command package

Cell size is **50 px** for every room (`-options c50`). Images are gridless and borderless; OTFBM draws its own grid and border.

All images are hosted on GitHub raw (`https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/...`). **Discord CDN and Imgur do not work.** Each file is a .jpg under 1 MB.

Primary flag is **`-bg`**. If the alias on your server does not accept `-bg`, try **`-mapbg`** as a fallback.

OTFBM coordinates: column letters start at **A** on the left, row numbers start at **1** at the **top**. A1 is the top-left cell. Large (`L`) is 2×2, Huge (`H`) is 3×3 and Gargantuan (`G`) is 4×4 from the listed square (the token's top-left). Tiny (`T`) and Small (`S`) take one square.

Start initiative, attach the map to a `DM` combatant, and put the global effect on the tracker at initiative 20 (it stays for Rooms 1 to 6; it does nothing in the puzzle room, and the boss block swaps it out):

```
!multiline
!init begin
!i add 0 DM -p 20
!init add 0 "Hearts Pull" -p 20 -desc "Init 20: each creature that is not a Construct, not Undead and not wearing a soul-iron collar makes a DC 18 Cha save. Fail: 3d10 necrotic and can't regain HP until the start of its next turn. All dungeon monsters are immune. Replaced by Hearts Hunger in the boss room."
```

**Moving to the next room (same combat):**
1. `!tidy` as its own message, to clear dead monsters (if it fails, `!init remove <name>` for each).
1b. `!map clear` as its own message, to wipe the finished room's overlay and token positions, so characters must reposition in the green zone.
2. The next room's `!map` line.
3. One `!multiline` with `!i reroll` first, then the room's `!init madd` lines, then `!init opt DM -p 20` and `!init opt "Hearts Pull" -p 20`.
4. A bare `!map`, then the room's starting-area overlay and reposition line.

**Forced saves (PCs):** `!i os <name> <save> -dc X`, e.g. `!i os Gareth cha -dc 18` for the Heart's Pull.

**Condition effects (paste when a condition lands).** A bare condition name does nothing in Avrae, so add the arguments. Avrae attack automation can also miss riders, so after each monster attack check the stat block and add anything it skipped.

```
!init effect <name> "No Healing" -dur 1 -desc "Heart's Pull / Natron Haze: can't regain HP until the start of its next turn."
!init effect <name> Prone dis -desc "Prone: melee attacks vs it have advantage, ranged have disadvantage; its attacks have disadvantage; half movement to stand. On the Sheer Stair (R1) it also slides 10 ft south."
!init effect <name> Incapacitated -dur 1 -end -desc "Incapacitated: no actions, bonus actions or reactions."
!init effect <name> Blinded dis -desc "Blinded (Dust Lanes): attacks vs it have advantage, its attacks have disadvantage; fails sight checks. Ends at the end of its next turn." -dur 1 -end
!init effect <name> Stunned -dur 1 -end -desc "Stunned: incapacitated, can't move, fails Str and Dex saves, attacks vs it have advantage."
!init effect <name> Poisoned dis -cdis all -desc "Poisoned (Corpse Mound Noxious Aura): disadvantage on attacks and ability checks."
!init effect <name> Grappled -desc "Grappled: speed 0."
```

---

## Room 1 — The Pilgrim Stair

**Grid:** 20×16 (A–T, rows 1–16)  
**Image:** `r1-pilgrim-stair.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r1-pilgrim-stair.jpg
```

Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r1-pilgrim-stair.jpg`

**Terrain (for the DM):**
- **The Sheer Stair (difficult terrain):** the stepped band **H4:M13**, with black drops on both sides at **G4:G13** and **N4:N13** (impassable gaps).
- **Upper landing and gate:** **G1:N3**; the carved gate is at **I1:L1**.
- **Side ledges:** **A1:F16** (west) and **N1:T16** (east), dotted with small pilgrim cairns.
- **Large cairns (half cover):** **C6**, **E10**, **P6**, **R11**.
- **Carved cairn stone (clue):** **D3**.
- **Pilgrim Bell (interactable):** the bronze bell on its post at **S8**.

**Trigger zones (check these squares):**
- **Sheer Stair:** **H4:M13** is difficult terrain for walkers. A creature that becomes Prone on these squares slides 10 ft (2 squares) south at once (move its token). The sphinxes fly.
  - *Read when triggered:* "Your footing goes, and you slither down the worn steps before you can catch yourself."
- **Pilgrim Bell:** usable from any square touching **S8** (**R7:T9**). It takes an action and a DC 22 Cha (Religion or Performance) check: every Sphinx is Incapacitated until the end of its next turn. Once per round; it cracks after its third ring.
  - *Read when triggered:* "The bell's deep note rolls down the stair, and every collared guardian stops mid-stride and bows its head, waiting for a pilgrim's question."
- **Heart's Pull (global):** at initiative 20.
  - *Read when triggered:* "Something deep in the mountain pulls at you, as though a hand were closing around your heart."

**Monsters:** The Valors hold the upper landing; the Lores wait on the side ledges, ready to Arcane Prowl to the bell.

```
!multiline
!init madd "Sphinx of Valor" -name Valor1 -group Valors -note "Location: H1 | Size: L"
!init madd "Sphinx of Valor" -name Valor2 -group Valors -note "Location: L1 | Size: L"
!init madd "Sphinx of Lore" -name Lore1 -group Lores -note "Location: B4 | Size: L"
!init madd "Sphinx of Lore" -name Lore2 -group Lores -note "Location: Q5 | Size: L"
!init madd "Sphinx of Lore" -name Lore3 -group Lores -note "Location: C11 | Size: L"
!init madd "Sphinx of Lore" -name Lore4 -group Lores -note "Location: P11 | Size: L"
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
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move I15`).
```

---

## Room 2 — The Carvers' Cloister

**Grid:** 20×16 (A–T, rows 1–16)  
**Image:** `r2-carvers-cloister.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r2-carvers-cloister.jpg
```

Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r2-carvers-cloister.jpg`

**Terrain (for the DM):**
- **Natron vats:** the two round vats at **C3:E5** and **P3:R5** (impassable).
- **Haze zones (pale tint):** **A1:G7** and **N1:T7**.
- **Vat Valves (interactable):** the red wheels at **F4** and **O4**.
- **Lectern (clue):** **J3**.
- **Trestles with giant stone hands (impassable, block line of sight):** **D10:G12** and **N10:Q12**.

**Trigger zones (check these squares):**
- **Natron Haze:** a creature that **starts its turn in A1:G7 or N1:T7** makes a DC 20 Con save, taking 4d10 necrotic on a failure and being unable to regain HP until the start of its next turn (paste the "No Healing" effect). Mummy Lords and Ushabti are immune.
  - *Read when triggered:* "The dry white haze sucks the moisture from your mouth and eyes, and your skin tightens like old parchment."
- **Vat Valves:** a creature on or next to **F4** (west vat) or **O4** (east vat) takes an action and makes a DC 18 Str (Athletics) check or uses thieves' tools. On a success, that vat's haze zone is gone.
  - *Read when triggered:* "The valve shrieks shut, and the haze over the vat thins and settles as white dust."
- **Heart's Pull (global):** at initiative 20.

**Monsters:** The Mummy Lords work beside the vats, inside the haze; the Ushabti stand by the trestles and Telekinesis players into the haze.

```
!multiline
!i reroll
!init madd "Mummy Lord" -name MummyLord1 -group MummyLords -note "Location: D6 | Size: M"
!init madd "Mummy Lord" -name MummyLord2 -group MummyLords -note "Location: Q6 | Size: M"
!init madd "Ushabti Royal Guard" -name Ushabti1 -group Ushabtis -note "Location: H10 | Size: L"
!init madd "Ushabti Royal Guard" -name Ushabti2 -group Ushabtis -note "Location: L10 | Size: L"
!init opt DM -p 20
!init opt "Hearts Pull" -p 20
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

## Room 3 — The Hollow Ossuary

**Grid:** 24×20 (A–X, rows 1–20)  
**Image:** `r3-hollow-ossuary.jpg` (1200×1000 px)

```
!map -mapsize 24x20 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r3-hollow-ossuary.jpg
```

Fallback: `!map -mapsize 24x20 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r3-hollow-ossuary.jpg`

**Terrain (for the DM):**
- **Bone Drifts (difficult terrain):** **A1:X5** (the north band), **C10:F15** and **S10:V15**.
- **Pilgrims' Font (interactable):** the stone basin at **L9:M10**, inside the blue-outlined flood area **J7:O12**.
- **Ledger page (clue):** nailed beside the font at **L8**.

**Trigger zones (check these squares):**
- **Bone Drifts:** difficult terrain for everyone except Corpse Mounds and Mallqui (and their zombies).
- **Pilgrims' Font:** a creature next to **L9:M10** takes an action and makes a DC 18 Str (Athletics) check, or deals 20+ damage to it in one hit. The water floods **J7:O12** for the rest of the fight. Undead that start their turn in **J7:O12** take 4d10 radiant; a Mallqui moving through it also takes 1d4 radiant per 5 ft (Water Hypersusceptibility).
  - *Read when triggered:* "The crust shatters, and holy meltwater pours across the floor. Where it touches the dead, they smoke and hiss."
- **Heart's Pull (global):** at initiative 20.

**Monsters:** The Mounds wade the drifts and envelop anyone heading for the font; the Mallqui hold back, outside the flood area.

```
!multiline
!i reroll
!init madd "Corpse Mound" -name Mound1 -group Mounds -note "Location: B2 | Size: H"
!init madd "Corpse Mound" -name Mound2 -group Mounds -note "Location: J2 | Size: H"
!init madd "Corpse Mound" -name Mound3 -group Mounds -note "Location: T2 | Size: H"
!init madd "Corpse Mound" -name Mound4 -group Mounds -note "Location: D11 | Size: H"
!init madd "Corpse Mound" -name Mound5 -group Mounds -note "Location: S11 | Size: H"
!init madd "Mallqui" -name Mallqui1 -group Mallquis -note "Location: H8 | Size: M"
!init madd "Mallqui" -name Mallqui2 -group Mallquis -note "Location: Q8 | Size: M"
!init madd "Mallqui" -name Mallqui3 -group Mallquis -note "Location: H14 | Size: M"
!init madd "Mallqui" -name Mallqui4 -group Mallquis -note "Location: Q14 | Size: M"
!init opt DM -p 20
!init opt "Hearts Pull" -p 20
```

Zombies from a Corpse Mound's Zombie Drop: `!init madd Zombie -name MoundZombie -group MoundZombies -note "Location: <square next to the mound> | Size: M"`.

Then, as its own message:

```
!map
```

**Starting area (K18:N20):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,k19,n19
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move L19`).
```

---

## Room 4 — The Chapel of the Answer

**Grid:** 18×16 (A–R, rows 1–16)  
**Image:** `r4-chapel-of-the-answer.jpg` (900×800 px)

```
!map -mapsize 18x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r4-chapel-of-the-answer.jpg
```

Fallback: `!map -mapsize 18x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r4-chapel-of-the-answer.jpg`

**Terrain (for the DM):**
- **Altar (clue):** **I1:J2**.
- **Soul-Iron Anchors (interactable):** **D3** (Solar1's) and **O3** (Solar2's), with chains running to each Solar.
- **Pews (half cover):** rows **8**, **10** and **12**, columns **C:G** and **L:P**.

**Trigger zones (check these squares):**
- **Bound Answer:** while its anchor stands, a Solar has Resistance to all damage and can't move more than 30 ft (6 squares) from it. Track it with `!init effect Solar1 "Bound Answer" -desc "Anchor D3 stands: halve all damage it takes; 30 ft leash."` (and the same for Solar2 with O3).
- **Soul-Iron Anchors:** each has AC 20 and 120 HP, and is immune to poison and psychic damage. Alternatively, a creature next to one takes an action for a DC 25 Str (Athletics) check to tear it out. When an anchor breaks, remove that Solar's Bound Answer effect; the Solar is Incapacitated until the end of its next turn, then flies away (`!init remove Solar1`).
  - *Read when triggered:* "The anchor tears loose. The chained angel goes still, the white fire draining from its eyes, and in a clear voice it says, 'Thank you.' Then it is gone."
- **Heart's Pull (global):** at initiative 20.

**Monsters:** Each Solar stands in front of its own anchor.

```
!multiline
!i reroll
!init madd "Solar" -name Solar1 -group Solars -note "Location: E5 | Size: L"
!init madd "Solar" -name Solar2 -group Solars -note "Location: M5 | Size: L"
!init opt DM -p 20
!init opt "Hearts Pull" -p 20
```

Then, as its own message:

```
!map
```

**Starting area (H14:K16):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,h15,k15
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move I15`).
```

---

## Room 5 — The Idol Workshop

**Grid:** 22×18 (A–V, rows 1–18)  
**Image:** `r5-idol-workshop.jpg` (1100×900 px)

```
!map -mapsize 22x18 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r5-idol-workshop.jpg
```

Fallback: `!map -mapsize 22x18 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r5-idol-workshop.jpg`

**Terrain (for the DM):**
- **Idol shelves (impassable):** column **A** (A1:A18), column **V** (V3:V18) and row **1** (B1:T1).
- **Dust Lanes (heavily obscured):** the pale band **A8:V11**.
- **Workbench with journal (clue):** **J3:M3**; the journal is at **K3**.
- **Shutter Wheel (interactable):** **U2**.

**Trigger zones (check these squares):**
- **Dust Lanes:** **A8:V11** is heavily obscured. A creature that **ends its turn in A8:V11** makes a DC 20 Con save or is Blinded until the end of its next turn. Constructs are immune.
  - *Read when triggered:* "Stone dust fills your eyes, as fine as flour and as sharp as glass."
- **Shutter Wheel:** a creature at or next to **U2** takes an action for a DC 20 Str (Athletics) check. On a success, the vents open and the Dust Lanes are gone for the rest of the fight.
  - *Read when triggered:* "Shutters grind open far overhead, cold air pours in, and the dust drains away in long grey streamers."
- **Heart's Pull (global):** at initiative 20.

**Monsters:** The Idols stand among the lanes' edges (False Appearance), then Shadow Stealth inside the dust; the golems guard the workbench.

```
!multiline
!i reroll
!init madd "Smaragdine Golem" -name Smaragdine1 -group Smaragdines -note "Location: E3 | Size: L"
!init madd "Smaragdine Golem" -name Smaragdine2 -group Smaragdines -note "Location: P3 | Size: L"
!init madd "Idolic Deity" -name Idol1 -group Idols -note "Location: D7 | Size: S"
!init madd "Idolic Deity" -name Idol2 -group Idols -note "Location: H6 | Size: S"
!init madd "Idolic Deity" -name Idol3 -group Idols -note "Location: L6 | Size: S"
!init madd "Idolic Deity" -name Idol4 -group Idols -note "Location: P7 | Size: S"
!init madd "Idolic Deity" -name Idol5 -group Idols -note "Location: S6 | Size: S"
!init madd "Idolic Deity" -name Idol6 -group Idols -note "Location: D12 | Size: S"
!init madd "Idolic Deity" -name Idol7 -group Idols -note "Location: H13 | Size: S"
!init madd "Idolic Deity" -name Idol8 -group Idols -note "Location: L13 | Size: S"
!init madd "Idolic Deity" -name Idol9 -group Idols -note "Location: P13 | Size: S"
!init madd "Idolic Deity" -name Idol10 -group Idols -note "Location: S12 | Size: S"
!init opt DM -p 20
!init opt "Hearts Pull" -p 20
```

Then, as its own message:

```
!map
```

**Starting area (J16:M18):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,j17,m17
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move K17`).
```

---

## Room 6 — The Choir of Chains

**Grid:** 26×20 (A–Z, rows 1–20)  
**Image:** `r6-choir-of-chains.jpg` (1300×1000 px)

```
!map -mapsize 26x20 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r6-choir-of-chains.jpg
```

Fallback: `!map -mapsize 26x20 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/r6-choir-of-chains.jpg`

**Terrain (for the DM):**
- **Choir Anchor (interactable):** the great iron ring at **M2:N3**; every chain runs to it.
- **Choir tiers:** rows **4-6**, columns **C:X** (flavor only; normal terrain).
- **Pillars (block movement and line of sight):** **E8**, **V8**, **E15**, **V15**.

**Trigger zones (check these squares):**
- **Binding Hymn:** while the Choir Anchor stands, each celestial regains 15 HP at the start of its turn. Use `!i hp <name> +15` at the start of each Deva, Buraq and Chained Angel turn.
- **Choir Anchor:** AC 20, 150 HP, immune to poison and psychic damage. When it breaks, the Hymn ends and every Chained Angel is Stunned until the end of its next turn (paste the Stunned effect on each).
  - *Read when triggered:* "The great ring cracks, and the endless note breaks off into silence. Along every chain, the engraved names flicker like candle flames."
- **Heart's Pull (global):** at initiative 20.

**Monsters:** The Devas stand on the tiers near the anchor; the Buraqs wait mid-room to charge; the Chained Angels form the front rank.

```
!multiline
!i reroll
!init madd "Deva" -name Deva1 -group Devas -note "Location: E4 | Size: M"
!init madd "Deva" -name Deva2 -group Devas -note "Location: J5 | Size: M"
!init madd "Deva" -name Deva3 -group Devas -note "Location: Q5 | Size: M"
!init madd "Deva" -name Deva4 -group Devas -note "Location: V4 | Size: M"
!init madd "Deva" -name Deva5 -group Devas -note "Location: M7 | Size: M"
!init madd "Buraq" -name Buraq1 -group Buraqs -note "Location: C9 | Size: M"
!init madd "Buraq" -name Buraq2 -group Buraqs -note "Location: H10 | Size: M"
!init madd "Buraq" -name Buraq3 -group Buraqs -note "Location: M11 | Size: M"
!init madd "Buraq" -name Buraq4 -group Buraqs -note "Location: S10 | Size: M"
!init madd "Buraq" -name Buraq5 -group Buraqs -note "Location: X9 | Size: M"
!init madd "Chained Angel" -name Chained1 -group ChainedAngels -note "Location: F13 | Size: M"
!init madd "Chained Angel" -name Chained2 -group ChainedAngels -note "Location: K13 | Size: M"
!init madd "Chained Angel" -name Chained3 -group ChainedAngels -note "Location: P13 | Size: M"
!init madd "Chained Angel" -name Chained4 -group ChainedAngels -note "Location: U13 | Size: M"
!init opt DM -p 20
!init opt "Hearts Pull" -p 20
```

Then, as its own message:

```
!map
```

**Starting area (K18:P20):** after the `!map`, draw it and tell players:

```
!map -over line,30,15,g,k19,p19
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move L19`).
```

---

## Puzzle Room — The Votive Gate

**Grid:** 14×10 (A–N, rows 1–10)  
**Image:** `puzzle-votive-gate.jpg` (700×500 px)

No combat here; show the map so players can point at things.

```
!map -mapsize 14x10 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/puzzle-votive-gate.jpg
```

Fallback: `!map -mapsize 14x10 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/puzzle-votive-gate.jpg`

**Terrain (for the DM):**
- **The Votive Gate:** **E1:J1**, with four sockets at **F2**, **G2**, **H2**, **I2** (the iron chain hangs from **I2**).
- **Founding plaque (clue):** **C2**.
- **Offering racks:** rope at **B5**, chisels at **M5**, candles at **G9**, chains at **B8** and **M8** (decoys).

**Solution:** Rope into F2, Chisel into G2, Candle into H2 (one action each), then pull the chain out of I2 and leave it empty. The gate opens onto the Saint's Nave.

**Toll (failure):** a wrong offering, or finishing with the chain still in I2, or any round in which the gate (AC 22, 300 HP) takes damage: everyone in the room makes a DC 20 Cha save, taking 8d10 necrotic on a failure or half on a success, and the sockets empty.

```
!i os <name> cha -dc 20
```

- *Read when triggered:* "A bell you cannot see tolls inside the stone, and for a heartbeat you feel your soul lean out of your body toward the dark beyond the gate."

---

## Boss Room — The Saint's Nave

**Grid:** 26×24 (A–Z, rows 1–24)  
**Image:** `boss-saints-nave.jpg` (1300×1200 px)

```
!map -mapsize 26x24 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/boss-saints-nave.jpg
```

Fallback: `!map -mapsize 26x24 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/hollow-saint/boss-saints-nave.jpg`

**Terrain (for the DM):**
- **The Colossus's starting place:** the pale glow at **L4:O7**.
- **Scaffold towers (20 ft tall):** **G6:H7**, **S6:T7**, **G15:H16**, **S15:T16**. Climbing one costs 10 extra feet of movement.
- **Pilgrim cairns (half cover):** **E11**, **V11**, **J18**, **Q18**.
- **The abbot's body and ledger page (clue):** the dark footprint at **M12**.

**Trigger zones (check these squares):**
- **Heart's Hunger (replaces the Heart's Pull):** at initiative 20, each creature that is not a Construct or Undead makes a DC 22 Cha save. Fail: 6d10 necrotic and pulled 15 ft (3 squares) straight toward the Colossus. Success: half damage, no pull. Each Abbot regains 20 HP per failure (`!i hp Abbot1 +20`). Ends when the Reliquary breaks (`!init remove "Hearts Hunger"`).
  - *Read when triggered:* "The crystal in the Saint's chest flares, and a hundred faces inside it open their mouths at once. The pull drags you forward across the stone."
- **The Saint Kneels (once):** when the Colossus first drops to 276 HP or fewer, it kneels until the end of its next turn. Everyone within 15 ft (3 squares) of its token makes a DC 24 Dex save: 6d10 bludgeoning and Prone on a failure. While it kneels, creatures next to it can make melee attacks against the Reliquary from the ground.
  - *Read when triggered:* "The Saint drops to one knee, and the floor bucks like a struck drum. For a moment the blazing crystal hangs within reach."
- **Heart Reliquary (objective):** AC 20, 200 HP, immune to poison and psychic damage, 25 ft up on the Colossus's chest. Hit it with ranged attacks or spells, by flying, from a scaffold top next to the Colossus, or by climbing it (DC 22 Str (Athletics) as part of a move while next to the Colossus). Track it as a combatant (below). When it breaks: remove Hearts Hunger; the Colossus loses Legendary Resistance and Magic Resistance and its Divine Beam no longer recharges; each Abbot takes 6d10 radiant.
  - *Read when triggered:* "The crystal bursts. Seven hundred pale lights pour out of the Saint's chest and rise through the stone, singing, and the great figure staggers like a man who has forgotten why he stood up."
- **Scaffold collapse:** any Slam or Stomp that hits a creature standing on a scaffold destroys that scaffold; everyone on it falls 20 ft (2d6 bludgeoning) and lands Prone.

**Monsters:**

```
!multiline
!init remove "Hearts Pull"
!init add 0 "Hearts Hunger" -p 20 -desc "Init 20: each creature that is not a Construct or Undead makes a DC 22 Cha save. Fail: 6d10 necrotic and pulled 15 ft toward the Colossus. Success: half, no pull. Each Abbot regains 20 HP per failure. Ends when the Heart Reliquary breaks."
!init add 0 "Heart Reliquary" -p 0 -hp 200 -ac 20 -desc "Object on the Colossus's chest, 25 ft up. Immune poison and psychic. Breaking it ends Hearts Hunger, removes Legendary and Magic Resistance and Divine Beam recharge, and deals 6d10 radiant to each Abbot."
!i reroll
!init madd Colossus -name "Hollow Saint" -note "Location: L4 | Size: G"
!init madd Demilich -name Abbot1 -group Abbots -note "Location: J3 | Size: T"
!init madd Demilich -name Abbot2 -group Abbots -note "Location: Q3 | Size: T"
!init madd Demilich -name Abbot3 -group Abbots -note "Location: I10 | Size: T"
!init madd Demilich -name Abbot4 -group Abbots -note "Location: R10 | Size: T"
!init opt DM -p 20
!init opt "Hearts Hunger" -p 20
```

Then, as its own message:

```
!map
```

The Hollow Saint starts as a Gargantuan token at **L4** (covers **L4:O7**). The four Abbots (Tiny, hovering) start beside it at **J3**, **Q3**, **I10** and **R10**, near the scaffolds. If `-hp`/`-ac` aren't accepted on `!init add` on your server, add the Reliquary with `!init add 0 "Heart Reliquary" -p 0` and then `!init opt "Heart Reliquary" -hp 200 -ac 20`.

**Starting area (K21:P23, south end):** after the `!map`, draw it and tell players:

```
!map -over line,30,15,g,k22,p22
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move L22`).
```

When the Colossus drops to 0 HP, the fight ends (`!init end`).
