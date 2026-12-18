# The Crimson Tap — Avrae command package

**Dungeon:** Tier 2 Forest, Hex Zone 19 (Level 10, Party of 5, 2024 rules)  
**Repo folder:** https://github.com/beefsupreme000/sakuskarn-maps/tree/main/crimson-tap

---

## Opening Setup (run once before Room 1)

```
!multiline
!init begin
!i add 0 DM -p 20
!init add 0 "Crimson Sap Mist" -p 20 -desc "Init 20: roll 1d5 to pick one PC (party list order). Target and creatures within 10 ft (not Undead or Plants) make a DC 15 Con save. Fail: 10 (3d6) necrotic + Poisoned until start of next turn. Success: half damage, not Poisoned. Replaced by Heartwood Drain in the boss room."
```

### Reusable Rolls, Saves & Effects

**Global Effect (Init 20, Rooms 1–4):**
```
!r 1d5 Crimson Sap Mist target
!i os <name> con -dc 15
!init effect <name> Poisoned dis -dur 1 -desc "Poisoned (Crimson Sap Mist / Sanguine Canopy Burst): Disadvantage on attack rolls and ability checks until start/end of next turn."
```

**Room & Boss Saves / Conditions:**
```
!i os <name> str -dc 15
!i os <name> dex -dc 15
!i os <name> con -dc 15
!i os <name> wis -dc 15
!i os <name> con -dc 16
!i os <name> wis -dc 17
!init effect <name> "Sap-Stuck" -dur 1 -desc "Sap Sluice Trench (R1): Speed reduced to 0 until start of next turn."
!init effect <name> Prone dis -desc "Prone: melee attacks vs it have advantage, ranged have disadvantage; its attacks have disadvantage; half movement to stand."
!init effect <name> Frightened dis -dur 1 -desc "Weeping Canopy Veil (R4): Frightened of the Banshee until start of next turn (disadvantage on checks/attacks while in sight, cannot move closer)."
!init effect <name> "No Reaction" -dur 1 -desc "Silver Bell-Cord (R4): Cannot take reactions until start of next turn."
```

---

## Room Transition Steps (between rooms)
1. Remove dead monsters (or `!i remove <name>` for any stragglers) and keep PCs, `DM`, and `Crimson Sap Mist` in initiative.
2. Paste the next room's `!map -mapsize ... -bg ...` line.
3. Paste the room's `!multiline` block (includes `!i reroll`, `!init madd` lines, and `!init opt DM -p 20` / effect init).
4. Paste `!map` and the green start-zone overlay line; players reposition with `!move <square>`.

---

## Room 1 — The Tapping Gate

**Grid:** 20×16 (A–T, rows 1–16) | **Image:** `r1-tapping-gate.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/crimson-tap/r1-tapping-gate.jpg
```
Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/crimson-tap/r1-tapping-gate.jpg`

**Monsters:**
```
!multiline
!init madd "Green Hag" -name Hag -note "Location: J4 | Size: M"
!init madd "Will-o'-Wisp" -name 1Wisp -group Wisps -note "Location: E6 | Size: T"
!init madd "Will-o'-Wisp" -name 2Wisp -group Wisps -note "Location: H5 | Size: T"
!init madd "Will-o'-Wisp" -name 3Wisp -group Wisps -note "Location: M5 | Size: T"
!init madd "Will-o'-Wisp" -name 4Wisp -group Wisps -note "Location: P6 | Size: T"
```

**Start Zone Overlay & Reposition:**
```
!map
!map -over line,30,15,g,h15,m15
```
Players enter with `!move <square>` (e.g., `!move J15`).

---

## Room 2 — The Boar-Keeper's Glade

**Grid:** 20×16 (A–T, rows 1–16) | **Image:** `r2-boar-glade.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/crimson-tap/r2-boar-glade.jpg
```
Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/crimson-tap/r2-boar-glade.jpg`

**Monsters:**
```
!multiline
!i reroll
!init madd Wereboar -name 1Wereboar -group Wereboars -note "Location: G5 | Size: M"
!init madd Wereboar -name 2Wereboar -group Wereboars -note "Location: N5 | Size: M"
!init madd "Giant Boar" -name GiantBoar -note "Location: J6 | Size: L"
!init opt DM -p 20
!init opt "Crimson Sap Mist" -p 20
```

**Start Zone Overlay & Reposition:**
```
!map
!map -over line,30,15,g,h15,m15
```
Players enter with `!move <square>` (e.g., `!move J15`).

---

## Room 3 — The Bleed-Orchard (Horde)

**Grid:** 24×20 (A–X, rows 1–20) | **Image:** `r3-bleed-orchard.jpg` (1200×1000 px)

```
!map -mapsize 24x20 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/crimson-tap/r3-bleed-orchard.jpg
```
Fallback: `!map -mapsize 24x20 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/crimson-tap/r3-bleed-orchard.jpg`

**Monsters:**
```
!multiline
!i reroll
!init madd "Awakened Tree" -name 1Tree -group Trees -note "Location: D5 | Size: H"
!init madd "Awakened Tree" -name 2Tree -group Trees -note "Location: G5 | Size: H"
!init madd "Awakened Tree" -name 3Tree -group Trees -note "Location: J4 | Size: H"
!init madd "Awakened Tree" -name 4Tree -group Trees -note "Location: M4 | Size: H"
!init madd "Awakened Tree" -name 5Tree -group Trees -note "Location: P4 | Size: H"
!init madd "Awakened Tree" -name 6Tree -group Trees -note "Location: S5 | Size: H"
!init madd "Awakened Tree" -name 7Tree -group Trees -note "Location: E11 | Size: H"
!init madd "Awakened Tree" -name 8Tree -group Trees -note "Location: R11 | Size: H"
!init madd Wight -name 1Wight -group Wights -note "Location: F8 | Size: M"
!init madd Wight -name 2Wight -group Wights -note "Location: L6 | Size: M"
!init madd Wight -name 3Wight -group Wights -note "Location: R8 | Size: M"
!init opt DM -p 20
!init opt "Crimson Sap Mist" -p 20
```

**Start Zone Overlay & Reposition:**
```
!map
!map -over line,30,15,g,j19,o19
```
Players enter with `!move <square>` (e.g., `!move L19`).

---

## Room 4 — The Root-Chapel

**Grid:** 20×16 (A–T, rows 1–16) | **Image:** `r4-root-chapel.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/crimson-tap/r4-root-chapel.jpg
```
Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/crimson-tap/r4-root-chapel.jpg`

**Monsters:**
```
!multiline
!i reroll
!init madd "Vampire Spawn" -name Spawn -note "Location: H6 | Size: M"
!init madd Banshee -name Banshee -note "Location: M6 | Size: M"
!init opt DM -p 20
!init opt "Crimson Sap Mist" -p 20
```

**Start Zone Overlay & Reposition:**
```
!map
!map -over line,30,15,g,h15,m15
```
Players enter with `!move <square>` (e.g., `!move J15`).

---

## Boss Room — The Hollow of the Mother-Oak

**Grid:** 26×22 (A–Z, rows 1–22) | **Image:** `boss-mother-oak.jpg` (1300×1100 px)

```
!map -mapsize 26x22 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/crimson-tap/boss-mother-oak.jpg
```
Fallback: `!map -mapsize 26x22 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/crimson-tap/boss-mother-oak.jpg`

**Swap Global Effect & Add Boss + Minions:**
```
!multiline
!init remove "Crimson Sap Mist"
!init add 0 "Heartwood Drain" -p 20 -desc "Init 20: non-Undead/Plant creatures not on a Raised Sun-Stone (G15, M13, S15) make DC 16 Con save. Fail: 14 (4d6) necrotic (half on success). Veylan heals 10 HP per live Vine Blight; each Blight heals 5 HP. Ends when all 3 Blood-Spiles break."
!init add 0 "Silver Blood-Spiles" -p 0 -desc "3 spiles at F8, M4, T8 (AC 16, 40 HP, immune necrotic/poison/psychic; or Action DC 17 Athletics). Each broken spile opens 15-ft Sunlight and deals 20 radiant to Veylan. All 3 broken: whole hollow floods with Sunlight (Veylan Sunlight Weakness: 20 radiant start of turn, dis on attacks/checks), Heartwood Drain ends, Veylan loses Legendary Resistances."
!i reroll
!init madd Vampire -name Veylan -note "Location: M9 | Size: M (Heartwood Coffin-Dais L8:N10)"
!init madd "Vine Blight" -name 1Blight -group Blights -note "Location: H8 | Size: M"
!init madd "Vine Blight" -name 2Blight -group Blights -note "Location: M6 | Size: M"
!init madd "Vine Blight" -name 3Blight -group Blights -note "Location: R8 | Size: M"
!init opt DM -p 20
!init opt "Heartwood Drain" -p 20
```

**Dedicated Legendary Action Turns (Veylan):** After PCs roll initiative, add one reminder turn right after each PC's initiative:
```
!i add 0 "LA - Veylan (after PC1)" -p <PC1_init> -desc "Veylan Legendary Action (3/round, 1-cost): Beguile (Command DC 17, 1/round) or Deathless Strike (move half speed + Grave Strike)."
!i add 0 "LA - Veylan (after PC2)" -p <PC2_init> -desc "Veylan Legendary Action (3/round, 1-cost): Beguile (Command DC 17, 1/round) or Deathless Strike (move half speed + Grave Strike)."
!i add 0 "LA - Veylan (after PC3)" -p <PC3_init> -desc "Veylan Legendary Action (3/round, 1-cost): Beguile (Command DC 17, 1/round) or Deathless Strike (move half speed + Grave Strike)."
!i add 0 "LA - Veylan (after PC4)" -p <PC4_init> -desc "Veylan Legendary Action (3/round, 1-cost): Beguile (Command DC 17, 1/round) or Deathless Strike (move half speed + Grave Strike)."
!i add 0 "LA - Veylan (after PC5)" -p <PC5_init> -desc "Veylan Legendary Action (3/round, 1-cost): Beguile (Command DC 17, 1/round) or Deathless Strike (move half speed + Grave Strike)."
```

**Start Zone Overlay & Reposition:**
```
!map
!map -over line,30,15,g,k21,p21
```
Players enter with `!move <square>` (e.g., `!move M21`).
