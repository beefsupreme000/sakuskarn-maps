# The Kiln of the Cinder-Crown — Avrae command package

**Dungeon:** Tier 3 Ashlands (Level 17, Party of 5, 2024 rules)  
**Repo folder:** https://github.com/beefsupreme000/sakuskarn-maps/tree/main/cinder-crown

---

## Opening Setup (run once before Room 1)

```
!multiline
!init begin
!i add 0 DM -p 20
!init add 0 "Ash-Lung Surge" -p 20 -desc "Init 20: roll 1d5 to pick one PC (party list order). Target and creatures within 10 ft (not Fire-immune) make a DC 17 Con save. Fail: 14 (4d6) fire + Blinded until start of next turn. Success: half damage, not Blinded. Replaced by Cinder-Crown Eruption in the boss room."
```

### Reusable Rolls, Saves & Effects

**Global Effect (Init 20, Rooms 1–5):**
```
!r 1d5 Ash-Lung Surge target
!i os <name> con -dc 17
!init effect <name> Blinded dis -dur 1 -desc "Blinded (Ash-Lung Surge / Cinder-Crown Eruption): attacks have disadvantage, attacks vs it have advantage until start of its next turn."
```

**Room Saves & Conditions:**
```
!i os <name> dex -dc 17
!i os <name> con -dc 17
!i os <name> wis -dc 17
!i os <name> str -dc 17
!i os <name> cha -dc 17
!i os <name> dex -dc 16
!i os <name> dex -dc 18
!i os <name> con -dc 18
!init effect <name> Prone dis -desc "Prone: melee attacks vs it have advantage, ranged have disadvantage; its attacks have disadvantage; half movement to stand."
!init effect <name> "Contract Circle" dis -dur 1 -desc "Contract Circle (R4): speed halved and disadvantage on attack rolls against Fiends until start of its next turn."
!init effect <name> Stunned -dur 1 -end -desc "Stunned (Spiked Charter ripped, R4): Incapacitated, can't move, auto-fails Str/Dex saves, attacks vs it have advantage until end of its next turn."
```

---

## Room Transition Steps (between rooms)
1. Remove dead monsters (or `!i remove <name>` for any stragglers) and keep PCs, `DM`, and `Ash-Lung Surge` in initiative.
2. Paste the next room's `!map -mapsize ... -bg ...` line.
3. Paste the room's `!multiline` block (includes `!i reroll`, `!init madd` lines, and `!init opt DM -p 20` / effect init).
4. Paste `!map` and the green start-zone overlay line; players reposition with `!move <square>`.

---

## Room 1 — The Slag Gate

**Grid:** 20×16 (A–T, rows 1–16) | **Image:** `r1-slag-gate.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/r1-slag-gate.jpg
```
Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/r1-slag-gate.jpg`

**Terrain (DM):**
- **Slag Trench:** **B7:S8** (excluding bridge **I7:L8**). Enter/start: DC 17 Dex or 21 (6d6) fire (half on success).
- **Sluice Wheel (interactable):** **R11** (Action, DC 17 Athletics → drains trench & grants Adv vs Ash-Lung Surge).
- **Shift-Plate (clue):** **D14**.

```
!multiline
!init madd "Azer Pyromancer" -name 1Pyromancer -group Pyromancers -note "Location: F4 | Size: M"
!init madd "Azer Pyromancer" -name 2Pyromancer -group Pyromancers -note "Location: O4 | Size: M"
!init madd "Fire Elemental" -name Elemental -note "Location: J5 | Size: L"
```

**Start zone (green overlay) & player move:**
```
!map
!map -over line,30,15,g,h15,m15
```
Players enter the green zone with `!move <square>` (e.g., `!move J15`).

---

## Room 2 — The Smelting Floor (Horde Room)

**Grid:** 24×20 (A–X, rows 1–20) | **Image:** `r2-smelting-floor.jpg` (1200×1000 px)

```
!map -mapsize 24x20 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/r2-smelting-floor.jpg
```
Fallback: `!map -mapsize 24x20 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/r2-smelting-floor.jpg`

**Terrain (DM):**
- **Overflowing Vats:** **E6:G8**, **K6:N8**, **R6:T8**. Start within 5 ft: DC 17 Con or 10 (3d6) fire (half).
- **Slag-Dump Lever (interactable):** **C11** (Action, DC 16 Athletics, once → cools all vats & floods **I9:P12**: DC 17 Dex, 28 (8d6) fire + Prone).
- **Tally-Slate (clue):** **D17**.

```
!multiline
!i reroll
!init madd Salamander -name 1Salamander -group Salamanders -note "Location: D9 | Size: L"
!init madd Salamander -name 2Salamander -group Salamanders -note "Location: H9 | Size: L"
!init madd Salamander -name 3Salamander -group Salamanders -note "Location: K9 | Size: L"
!init madd Salamander -name 4Salamander -group Salamanders -note "Location: N9 | Size: L"
!init madd Salamander -name 5Salamander -group Salamanders -note "Location: Q9 | Size: L"
!init madd Salamander -name 6Salamander -group Salamanders -note "Location: U9 | Size: L"
!init madd Salamander -name 7Salamander -group Salamanders -note "Location: J5 | Size: L"
!init madd Salamander -name 8Salamander -group Salamanders -note "Location: O5 | Size: L"
!init madd "Azer Sentinel" -name 1Sentinel -group Sentinels -note "Location: E13 | Size: M"
!init madd "Azer Sentinel" -name 2Sentinel -group Sentinels -note "Location: G13 | Size: M"
!init madd "Azer Sentinel" -name 3Sentinel -group Sentinels -note "Location: I13 | Size: M"
!init madd "Azer Sentinel" -name 4Sentinel -group Sentinels -note "Location: K13 | Size: M"
!init madd "Azer Sentinel" -name 5Sentinel -group Sentinels -note "Location: N13 | Size: M"
!init madd "Azer Sentinel" -name 6Sentinel -group Sentinels -note "Location: P13 | Size: M"
!init madd "Azer Sentinel" -name 7Sentinel -group Sentinels -note "Location: R13 | Size: M"
!init madd "Azer Sentinel" -name 8Sentinel -group Sentinels -note "Location: T13 | Size: M"
!init opt DM -p 20
!init opt "Ash-Lung Surge" -p 20
```

**Start zone (green overlay) & player move:**
```
!map
!map -over line,30,15,g,j19,o19
```
Players enter the green zone with `!move <square>` (e.g., `!move L19`).

---

## Room 3 — The Cinder Stables

**Grid:** 20×16 (A–T, rows 1–16) | **Image:** `r3-cinder-stables.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/r3-cinder-stables.jpg
```
Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/r3-cinder-stables.jpg`

**Terrain (DM):**
- **Coal-Smoke Drift:** **F4:O11** (lightly obscured + 7 (2d6) fire on enter/start, no save).
- **Anvil (half cover):** **J6:K7**.
- **Basket Pulley Chain (interactable):** **P12** (AC 16, 25 HP or DC 16 Athletics → clears smoke & drops baskets on **I7:L8**, DC 17 Dex or 21 (6d6) bludgeoning + Prone).
- **Harness Tag (clue):** **E13**.

```
!multiline
!i reroll
!init madd "Fire Giant" -name Giant -note "Location: J4 | Size: H"
!init madd Nightmare -name 1Nightmare -group Nightmares -note "Location: G8 | Size: L"
!init madd Nightmare -name 2Nightmare -group Nightmares -note "Location: N8 | Size: L"
!init opt DM -p 20
!init opt "Ash-Lung Surge" -p 20
```

**Start zone (green overlay) & player move:**
```
!map
!map -over line,30,15,g,h15,m15
```
Players enter the green zone with `!move <square>` (e.g., `!move J15`).

---

## Room 4 — The Charter Vault

**Grid:** 20×16 (A–T, rows 1–16) | **Image:** `r4-charter-vault.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/r4-charter-vault.jpg
```
Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/r4-charter-vault.jpg`

**Terrain (DM):**
- **Contract Circle:** **G5:N10** (non-Fiend start of turn: DC 17 Wis or half speed + Disadvantage vs Fiends).
- **Spiked Charter (interactable & clue):** **J7** (Action, DC 16 Athletics/Arcana → ends circle & Devils make DC 17 Cha save or Stunned 1 round).

```
!multiline
!i reroll
!init madd "Barbed Devil" -name 1Devil -group Devils -note "Location: H7 | Size: M"
!init madd "Barbed Devil" -name 2Devil -group Devils -note "Location: L7 | Size: M"
!init madd "Barbed Devil" -name 3Devil -group Devils -note "Location: J4 | Size: M"
!init opt DM -p 20
!init opt "Ash-Lung Surge" -p 20
```

**Start zone (green overlay) & player move:**
```
!map
!map -over line,30,15,g,h15,m15
```
Players enter the green zone with `!move <square>` (e.g., `!move J15`).

---

## Room 5 — The Flue Bridge

**Grid:** 22×16 (A–V, rows 1–16) | **Image:** `r5-flue-bridge.jpg` (1100×800 px)

```
!map -mapsize 22x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/r5-flue-bridge.jpg
```
Fallback: `!map -mapsize 22x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/r5-flue-bridge.jpg`

**Terrain (DM):**
- **Bridge / Updraft Gust:** **I4:N12** (start on bridge: DC 17 Str or pushed 10 ft toward chasm; DC 16 Dex to catch ledge or 30 ft fall for 3d6 bludgeoning + 3d6 fire).
- **Flue Damper Lever (interactable):** **G12** (Action, DC 16 Athletics → ends gust & blasts northern ledges **C2:T4**, DC 17 Dex or 21 (6d6) fire).
- **Foreman's Body & Note (clue):** **I13**.

```
!multiline
!i reroll
!init madd Chimera -name 1Chimera -group Chimeras -note "Location: F3 | Size: L"
!init madd Chimera -name 2Chimera -group Chimeras -note "Location: P3 | Size: L"
!init madd Flameskull -name Flameskull -note "Location: K6 | Size: T (20 ft up)"
!init opt DM -p 20
!init opt "Ash-Lung Surge" -p 20
```

**Start zone (green overlay) & player move:**
```
!map
!map -over line,30,15,g,i15,n15
```
Players enter the green zone with `!move <square>` (e.g., `!move K15`).

---

## Boss Room — The Crown Crucible

**Grid:** 26×22 (A–Z, rows 1–22) | **Image:** `boss-crown-crucible.jpg` (1300×1100 px)

```
!map -mapsize 26x22 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/boss-crown-crucible.jpg
```
Fallback: `!map -mapsize 26x22 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/cinder-crown/boss-crown-crucible.jpg`

**Terrain (DM):**
- **Obsidian Dais:** **J8:Q13** (elevated 5 ft; open ground). Crushed key at **M10**.
- **Magma Ring:** Sunken channel around the dais, crossed by three basalt bridges at **M14:N17** (south), **G10:I11** (west), and **R10:T11** (east). Entering/starting in magma: DC 18 Dex or 28 (8d6) fire (half).
- **Three Basalt Pylons & Anchor Chains (objective):** **F7**, **M4**, **T7** (AC 18, 60 HP, or DC 19 Athletics/Thieves' Tools; full cover vs Eruption, half cover vs attacks).

```
!multiline
!init remove "Ash-Lung Surge"
!init add 0 "Cinder-Crown Eruption" -p 20 -desc "Init 20: non-Fire-immune creatures not behind a Basalt Pylon (F7, M4, T7) make DC 18 Dex save. Fail: 18 (4d8) fire + Blinded until start of next turn (half, no blind on success). Wyrmlings within 30 ft of Ignis-Vael heal 10 HP. Ends when all 3 Anchor Chains break."
!init add 0 "Anchor Chains" -p 0 -desc "3 chains at F7, M4, T7 (AC 18, 60 HP, immune fire/poison/psychic; or Action DC 19 Athletics/Thieves' Tools). Each broken chain deals 22 (4d10) force to Ignis-Vael. All 3 broken: Eruption ends, boss loses Legendary Resistances, Fire Breath recharges on 6 only."
!i reroll
!init madd "Adult Red Dragon" -name IgnisVael -note "Location: L9 | Size: H (Oath-Crown chained to F7, M4, T7)"
!init madd "Red Dragon Wyrmling" -name 1Wyrmling -group Wyrmlings -note "Location: F9 | Size: M"
!init madd "Red Dragon Wyrmling" -name 2Wyrmling -group Wyrmlings -note "Location: H6 | Size: M"
!init madd "Red Dragon Wyrmling" -name 3Wyrmling -group Wyrmlings -note "Location: L5 | Size: M"
!init madd "Red Dragon Wyrmling" -name 4Wyrmling -group Wyrmlings -note "Location: O5 | Size: M"
!init madd "Red Dragon Wyrmling" -name 5Wyrmling -group Wyrmlings -note "Location: R6 | Size: M"
!init madd "Red Dragon Wyrmling" -name 6Wyrmling -group Wyrmlings -note "Location: T9 | Size: M"
!init madd "Red Dragon Wyrmling" -name 7Wyrmling -group Wyrmlings -note "Location: M13 | Size: M"
!init opt DM -p 20
!init opt "Cinder-Crown Eruption" -p 20
```

**Dedicated Legendary Action Turns (Ignis-Vael — Adult Red Dragon):**
After PCs roll initiative, add one Legendary Action reminder turn immediately below each PC's initiative (replace `<PC_init>` with each PC's rolled initiative minus 0.1, or the same initiative placed right after them):
```
!i add 0 "LA - IgnisVael (after PC1)" -p <PC1_init> -desc "Ignis-Vael Legendary Action (3/round, 1-cost): Commanding Presence, Fiery Teleport, or Pounce."
!i add 0 "LA - IgnisVael (after PC2)" -p <PC2_init> -desc "Ignis-Vael Legendary Action (3/round, 1-cost): Commanding Presence, Fiery Teleport, or Pounce."
!i add 0 "LA - IgnisVael (after PC3)" -p <PC3_init> -desc "Ignis-Vael Legendary Action (3/round, 1-cost): Commanding Presence, Fiery Teleport, or Pounce."
!i add 0 "LA - IgnisVael (after PC4)" -p <PC4_init> -desc "Ignis-Vael Legendary Action (3/round, 1-cost): Commanding Presence, Fiery Teleport, or Pounce."
!i add 0 "LA - IgnisVael (after PC5)" -p <PC5_init> -desc "Ignis-Vael Legendary Action (3/round, 1-cost): Commanding Presence, Fiery Teleport, or Pounce."
```

**Start zone (green overlay) & player move:**
```
!map
!map -over line,30,15,g,k21,p21
```
Players enter the green zone with `!move <square>` (e.g., `!move M21`).
