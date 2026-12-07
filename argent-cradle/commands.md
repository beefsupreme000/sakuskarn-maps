# The Argent Cradle — Avrae command package

Cell size is **50 px** for every room (`-options c50`). Images are gridless and borderless; OTFBM draws its own grid and border.

All images are hosted on GitHub raw (`https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/...`). **Discord CDN and Imgur do not work.** Each file is a .jpg under 1 MB.

Primary flag is **`-bg`**. If the alias on your server does not accept `-bg`, try **`-mapbg`** as a fallback.

OTFBM coordinates: column letters start at **A** on the left, row numbers start at **1** at the **top**. A1 is the top-left cell. Large (`L`) is 2×2 from the listed square (the token's top-left). Huge (`H`) is 3×3 from the listed square.

Start initiative, attach the map to a `DM` combatant, and put the global effect on the tracker at initiative 20 (it stays for Rooms 1 to 5; it is paused for the puzzle room, and the boss block swaps it out):

```
!multiline
!init begin
!i add 0 DM -p 20
!init add 0 "Mothers Roar" -p 20 -desc "Init 20: each non-monster that is standing makes a DC 15 Dex save. Fail: 2d8 bludgeoning (falling stone) and Prone. Dungeon monsters are unaffected. Not in the puzzle room; replaced by Shard Rain in the boss room."
```

**Moving to the next room (same combat):**
1. `!tidy` as its own message, to clear dead monsters (if it fails, `!init remove <name>` for each).
1b. `!map clear` as its own message, to wipe the finished room's overlay and token positions, so characters must reposition in the green zone.
2. The next room's `!map` line.
3. One `!multiline` with `!i reroll` first, then the room's `!init madd` lines, then `!init opt DM -p 20` and `!init opt "Mothers Roar" -p 20`.
4. A bare `!map`, then the room's starting-area overlay and reposition line.

**Forced saves (PCs):** `!i os <name> <save> -dc X`, e.g. `!i os Gareth dex -dc 15` for Mother's Roar.

**Condition effects (paste when a condition lands).** A bare condition name does nothing in Avrae, so add the arguments. Avrae attack automation can also miss riders, so after each monster attack check the stat block and add anything it skipped.

```
!init effect <name> Prone dis -desc "Prone: melee attacks vs it have advantage, ranged have disadvantage; its attacks have disadvantage; half movement to stand."
!init effect <name> Restrained dis -sdis dex -desc "Restrained: speed 0, attacks vs it have advantage, its attacks have disadvantage, disadvantage on Dex saves."
!init effect <name> Incapacitated -dur 1 -end -desc "Incapacitated: no actions, bonus actions or reactions."
!init effect <name> Frightened dis -cdis all -desc "Frightened: disadvantage on attacks and ability checks while the source is in sight; can't move closer to it."
!init effect <name> "In a Tunnel" -desc "Xorn tunnel: Prone at the bottom. Xorns attack it with advantage. Leave: 10 ft of movement + DC 14 Athletics."
```

In the Tome of Beasts 1 (2023 Edition) stat blocks, an Adult or Young mithral dragon's Claw can leave a metallic shard in the wound: a non-construct, non-undead target that fails the Con save loses HP at the start of each of its turns (Adult: DC 19, 2d6; Young: DC 14, 1d6) until it receives magical healing or a creature uses an action for a DC 14 (Adult) or DC 12 (Young) Wisdom (Medicine) check. Wyrmlings have no Claw, only a Bite. Shard Breath (Adult: 60-ft cone, DC 19 Con; Young: 30-ft cone, DC 14 Dex; Wyrmling: 15-ft cone, DC 11 Dex, 4d6) leaves the area as difficult terrain (Adult and Young: 1 minute, Adult also 2d6 slashing per 5 feet moved; Wyrmling: until the start of its next turn). Track the Adult or Young claw shard with an effect:

```
!init effect <name> "Metal Shard" -desc "Claw shard: loses 2d6 HP (Adult claw) or 1d6 HP (Young claw) at the start of each of its turns. Ends on magical healing or a Wisdom (Medicine) check as an action (DC 14 Adult / DC 12 Young)."
```

---

## Room 1 — The Sundered Gate

**Grid:** 20×16 (A–T, rows 1–16)  
**Image:** `r1-sundered-gate.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/r1-sundered-gate.jpg
```

Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/r1-sundered-gate.jpg`

**Terrain (for the DM):**
- **Shard Furrow:** the glittering silver strip from the north door down the middle, **J2:K12**.
- **Breach:** the broken gate at the south edge (**H16:M16**), with snow outside and iron gate fragments around rows 14–15.
- **Pillars:** **E4**, **E9**, **P9**, **P12** (block movement and line of sight).
- **Brass plaque (clue):** on the north wall at **D2**.
- **Recall Horn (interactable):** the horn on a post at **S8**.

**Trigger zones (check these squares):**
- **Shard Furrow:** the moment a non-construct **enters J2:K12** (first time on a turn), or if it starts its turn there, it makes a DC 15 Dex save, taking 3d6 slashing on a failure.
  - *Read when triggered:* "The silver splinters underfoot shift like broken glass, and a dozen of them bite through your boots."
- **Recall Horn:** usable from any square touching **S8** (that is, **R7:T9**). It takes an action and a DC 15 Cha (Performance) check: every Horror is Incapacitated until the end of its next turn. Once per round.
  - *Read when triggered:* "The horn's note rolls down the hall, and every empty helm snaps to attention and freezes, waiting for an order that never comes."
- **Mother's Roar (global):** at initiative 20, it affects everyone; no squares involved.
  - *Read when triggered:* "Somewhere above, something enormous roars, and the whole mountain shudders. Dust and stone pour from the ceiling."

**Monsters:** the Horrors flank the furrow; the Gorgons wait by the pillars to charge anyone heading for the horn.

```
!multiline
!init madd "Brazen Gorgon" -name Gorgon1 -group Gorgons -note "Location: E6 | Size: L"
!init madd "Brazen Gorgon" -name Gorgon2 -group Gorgons -note "Location: O5 | Size: L"
!init madd "Helmed Horror" -name Horror1 -group Horrors -note "Location: H6 | Size: M"
!init madd "Helmed Horror" -name Horror2 -group Horrors -note "Location: M6 | Size: M"
!init madd "Helmed Horror" -name Horror3 -group Horrors -note "Location: J4 | Size: M"
!init madd "Helmed Horror" -name Horror4 -group Horrors -note "Location: D11 | Size: M"
!init madd "Helmed Horror" -name Horror5 -group Horrors -note "Location: Q11 | Size: M"
```

Then, as its own message:

```
!map
```

**Starting area (I13:L15, just inside the breach):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,i14,l14
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move I14`).
```

---

## Room 2 — The Cradle Gallery

**Grid:** 20×16 (A–T, rows 1–16)  
**Image:** `r2-cradle-gallery.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/r2-cradle-gallery.jpg
```

Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/r2-cradle-gallery.jpg`

**Terrain (for the DM):**
- **Silver nursery bubble:** the pale oval at the north end, **G1:N4**, with three empty egg hollows at **I2**, **K2**, **M2**.
- **Chalk tally (clue):** on the rock at **F2**.
- **Xorn Sinkholes:** the eight black cracked holes at **E6, H9, K7, N10, P6, F12, M13, R9**.

**Trigger zones (check these squares):**
- **Xorn Sinkholes:** when a non-elemental **enters** one of **E6, H9, K7, N10, P6, F12, M13, R9**, it makes a DC 16 Dex save. On a failure it takes 2d6 bludgeoning, is Prone in the tunnel, and needs 10 ft of movement + DC 14 Athletics to climb out; Xorns attack it with advantage (paste the "In a Tunnel" effect).
  - *Read when triggered:* "The cracked stone gives way, and you drop into a tunnel chewed through the rock. Claws scrape in the dark beside you."
- **Mother's Roar (global):** at initiative 20.

**Monsters:** the Dao squats at the hollows; the Xorns are spread through the gallery and Earth Glide to sinkhole victims.

```
!multiline
!init madd Dao -name Dao -note "Location: J4 | Size: L"
!init madd Xorn -name Xorn1 -group Xorns -note "Location: D4 | Size: M"
!init madd Xorn -name Xorn2 -group Xorns -note "Location: G7 | Size: M"
!init madd Xorn -name Xorn3 -group Xorns -note "Location: O7 | Size: M"
!init madd Xorn -name Xorn4 -group Xorns -note "Location: E10 | Size: M"
!init madd Xorn -name Xorn5 -group Xorns -note "Location: Q12 | Size: M"
```

Then, as its own message:

```
!map
```

**Starting area (I13:L15, south end of the gallery):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,i14,l14
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move J14`).
```

---

## Room 3 — The Counting Hall

**Grid:** 18×16 (A–R, rows 1–16)  
**Image:** `r3-counting-hall.jpg` (900×800 px)

```
!map -mapsize 18x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/r3-counting-hall.jpg
```

Fallback: `!map -mapsize 18x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/r3-counting-hall.jpg`

**Terrain (for the DM):**
- **Counting table + ledger (clue):** the long table at **I2:L2**, ledger at **J2**.
- **Great Scale:** pivot pillar at **I4**; the ore-loaded pan hangs over **F4:H6**; the resting pan with the two cracked shell halves is at **K4:L5**.
- **Scale lever (interactable):** **D9** (red knob, chain running up to the pan).
- **Strongbox stacks (half cover):** **C13**, **P4**, **P12**.

**Trigger zones (check these squares):**
- **The Great Scale:** usable from any square touching **D9** (that is, **C8:E10**). It takes an action and a DC 16 Str check, once. Every creature in **F4:H6** makes a DC 16 Dex save: 6d10 bludgeoning on a failure (half on a success), and a Golem that fails is Restrained until the end of its next turn.
  - *Read when triggered:* "The lever slams down, the chain snaps taut, and the great pan tips. Two tons of ore thunder onto the floor below."
- **Mother's Roar (global):** at initiative 20.

**Monsters:** Golem1 starts right under the loaded pan (a Huge token at **F4** covers **F4:H6**); Golem2 stands on the rug.

```
!multiline
!init madd "Hoard Golem" -name Golem1 -group Golems -note "Location: F4 | Size: H"
!init madd "Hoard Golem" -name Golem2 -group Golems -note "Location: L8 | Size: H"
```

Then, as its own message:

```
!map
```

**Starting area (H13:K15, south door):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,h14,k14
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move H14`).
```

---

## Room 4 — The Barred Hall

**Grid:** 20×14 (A–T, rows 1–14)  
**Image:** `r4-barred-hall.jpg` (1000×700 px)

```
!map -mapsize 20x14 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/r4-barred-hall.jpg
```

Fallback: `!map -mapsize 20x14 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/r4-barred-hall.jpg`

**Terrain (for the DM):**
- **Round iron door (clue: "He never once touched the anvil" scratched low on it):** north wall, **I1:L1**. It leads to the puzzle room.
- **Ore Buckets:** twelve buckets hanging on a rail over **H4:M5**.
- **Winch (interactable):** **R4**.
- **Ore-cart barricades (half cover):** **D8:G8** and **N8:Q8**.

**Trigger zones (check these squares):**
- **Ore Buckets:** an action at the winch (any square touching **R4**, that is **Q3:S5**) or any attack on the chain (AC 15, 10 HP) drops them, once. Every creature in **H4:M5** makes a DC 16 Dex save: 5d10 bludgeoning on a failure, half on a success.
  - *Read when triggered:* "The chain shrieks through the winch, and a dozen iron buckets of ore crash down onto the floor below."
- **Mother's Roar (global):** at initiative 20.

**Monsters:** the Aspirant holds the door from **J4**, right under the buckets; the Revenants claw at the door and turn on whoever hurts him.

```
!multiline
!init madd "Death Knight Aspirant" -name Aspirant -note "Location: J4 | Size: M"
!init madd Revenant -name Revenant1 -group Revenants -note "Location: E5 | Size: M"
!init madd Revenant -name Revenant2 -group Revenants -note "Location: P5 | Size: M"
!init madd Revenant -name Revenant3 -group Revenants -note "Location: G10 | Size: M"
!init madd Revenant -name Revenant4 -group Revenants -note "Location: N10 | Size: M"
```

Then, as its own message:

```
!map
```

**Starting area (I11:L13, south end):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,i12,l12
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move I12`).
```

---

## Puzzle Room — The Thane's Vault Door

**Grid:** 14×10 (A–N, rows 1–10)  
**Image:** `puzzle-vault-door.jpg` (700×500 px)

No combat. You can end initiative here (`!init end`) and restart it with the opening block before Room 5, or keep it running and remove "Mothers Roar" for this room:

```
!init remove "Mothers Roar"
```

```
!map -mapsize 14x10 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/puzzle-vault-door.jpg
```

Fallback: `!map -mapsize 14x10 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/puzzle-vault-door.jpg`

**Terrain (for the DM):**
- **Vault door:** **F1:I1**.
- **Dais:** **E2:J4**, with the four plates at **F3** (Hammer), **G3** (Anvil), **H3** (Coin), **I3** (Crown).

**Trigger zones:**
- **Solution:** press **F3 → H3 → I3** (Hammer, Coin, Crown), one action each. Never G3 (Anvil).
- **Wrong plate:** every creature in **D2:K5** makes a DC 16 Con save: 4d10 force and pushed 15 ft (3 squares) south on a failure.

```
!i os <name> con -dc 16
```

- **Brute force:** the door has AC 19 and 120 HP. Breaking it: every creature in **D1:K3** makes a DC 16 Dex save, taking 6d10 bludgeoning (half on a success).

```
!i os <name> dex -dc 16
```

**Starting area (F8:I10):**

```
!map -over line,20,15,g,f9,i9
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move F9`).
```

Before Room 5, put the Roar back:

```
!init add 0 "Mothers Roar" -p 20 -desc "Init 20: each non-monster that is standing makes a DC 15 Dex save. Fail: 2d8 bludgeoning (falling stone) and Prone. Dungeon monsters are unaffected."
```

---

## Room 5 — The Scaled Stair (horde)

**Grid:** 18×22 (A–R, rows 1–22)  
**Image:** `r5-scaled-stair.jpg` (900×1100 px)

```
!map -mapsize 18x22 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/r5-scaled-stair.jpg
```

Fallback: `!map -mapsize 18x22 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/r5-scaled-stair.jpg`

**Terrain (for the DM):**
- **Rockfall Chute:** the dark polished channel up the middle, **H1:K22**.
- **Stairs:** the stepped bands on both sides of the chute (normal terrain).
- **Chock Timbers (interactable):** the timber pile at the top of the stair, **L2**.
- **Deserter's body + note (clue):** **B18**.

**Trigger zones (check these squares):**
- **Rockfall Chute:** on **initiative count 10** (no roll), every creature in **H1:K22** that isn't a Galeb Duhr makes a DC 16 Dex save: 4d10 bludgeoning and Prone on a failure, half on a success. Add it as a tracker entry:

```
!init add 0 Rockfall -p 10 -desc "Init 10: every non-Galeb creature in the chute H1:K22 makes a DC 16 Dex save. Fail: 4d10 bludgeoning and Prone; success: half. Chocks at L2 (action, DC 15 Str) end it."
```

  - *Read when triggered:* "A grinding roar comes from above, and a boulder the size of a cart bounds down the chute, smashing everything in its path."
- **Chock Timbers:** usable from any square touching **L2** (that is, **K1:M3**). An action and a DC 15 Str check end the Rockfall (`!init remove Rockfall`).
- **Mother's Roar (global):** at initiative 20.

**Monsters:** nine Galeb Duhr sit like boulders along both sides of the stair, and one waits in the chute.

```
!multiline
!init madd "Galeb Duhr" -name Galeb1 -group Galebs -note "Location: C3 | Size: M"
!init madd "Galeb Duhr" -name Galeb2 -group Galebs -note "Location: E6 | Size: M"
!init madd "Galeb Duhr" -name Galeb3 -group Galebs -note "Location: N3 | Size: M"
!init madd "Galeb Duhr" -name Galeb4 -group Galebs -note "Location: P6 | Size: M"
!init madd "Galeb Duhr" -name Galeb5 -group Galebs -note "Location: I8 | Size: M"
!init madd "Galeb Duhr" -name Galeb6 -group Galebs -note "Location: C11 | Size: M"
!init madd "Galeb Duhr" -name Galeb7 -group Galebs -note "Location: O10 | Size: M"
!init madd "Galeb Duhr" -name Galeb8 -group Galebs -note "Location: E15 | Size: M"
!init madd "Galeb Duhr" -name Galeb9 -group Galebs -note "Location: P15 | Size: M"
```

Then, as its own message:

```
!map
```

**Starting area (C19:F21, west foot of the stair, out of the chute):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,c20,f20
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move D20`).
```

---

## Boss Room — The Silver Cradle

**Grid:** 26×22 (A–Z, rows 1–22)  
**Image:** `boss-silver-cradle.jpg` (1300×1100 px)

```
!map -mapsize 26x22 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/boss-silver-cradle.jpg
```

Fallback: `!map -mapsize 26x22 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/argent-cradle/boss-silver-cradle.jpg`

**Terrain (for the DM):**
- **Nest (difficult terrain):** the round bed of shed scales, **K3:P8**.
- **The Empty Hollow (objective):** the dark ringed hollow in the nest, **M5:N6**.
- **Overhangs (cover from Shard Rain):** the dark rock lips along both walls, **B3:D18** (west) and **W3:Y18** (east).
- **Boulders (half cover):** **G9**, **S9**, **J14**, **Q14**.

**Trigger zones (check these squares):**
- **Shard Rain (replaces Mother's Roar):** at initiative 20, every non-dragon **not** under an overhang (**B3:D18** or **W3:Y18**) makes a DC 17 Dex save, taking 3d8 slashing on a failure.
  - *Read when triggered:* "The silver haze overhead thickens, then falls all at once in a hissing rain of razor-edged scales."
- **Mother's Fury (once):** when Velsharra is first bloodied, her Shard Breath recharges and every Young and every Wyrmling can use its reaction to move up to its speed.
  - *Read when triggered:* "Velsharra's scream shakes silver from the cliffs, and her children wheel toward her from every side."
- **The Empty Hollow:** a creature carrying the egg that stands in **M5:N6** takes an action to set it down, and the fight ends at once (`!init end`). Velsharra never aims her Shard Breath or Wing Attack at the egg carrier.
  - *Read when triggered:* "The egg settles into the hollow with a soft chime. Velsharra goes still, lowers her head over it and begins to sing, and her children fold their wings."

**Monster:**

```
!multiline
!init remove "Mothers Roar"
!init add 0 "Shard Rain" -p 20 -desc "Init 20: every non-dragon not under an overhang (B3:D18 or W3:Y18) makes a DC 17 Dex save. Fail: 3d8 slashing."
!i reroll
!init madd "Adult Mithral Dragon" -name Velsharra -note "Location: L9 | Size: H"
!init madd "Young Mithral Dragon" -name Young1 -group Young -note "Location: G5 | Size: L"
!init madd "Young Mithral Dragon" -name Young2 -group Young -note "Location: S5 | Size: L"
!init madd "Young Mithral Dragon" -name Young3 -group Young -note "Location: F12 | Size: L"
!init madd "Young Mithral Dragon" -name Young4 -group Young -note "Location: T12 | Size: L"
!init madd "Mithral Dragon Wyrmling" -name Wyrmling1 -group Wyrmlings -note "Location: H16 | Size: M"
!init madd "Mithral Dragon Wyrmling" -name Wyrmling2 -group Wyrmlings -note "Location: R16 | Size: M"
!init opt DM -p 20
!init opt "Shard Rain" -p 20
```

Then, as its own message:

```
!map
```

Velsharra starts in front of the nest (a Huge token at **L9** covers **L9:N11**), between the party and the hollow. The four Young start as Large tokens: two on the nest flanks at **G5** (covers **G5:H6**) and **S5** (covers **S5:T6**), and two mid-field at **F12** (covers **F12:G13**) and **T12** (covers **T12:U13**), all clear of the nest, the overhangs, the boulders and Velsharra. The two Medium wyrmlings start at **H16** and **R16**, just north of the start zone, ready to dive on anyone under the overhangs.

**Starting area (K19:P21, south rim):** after the `!map`, draw it and tell players:

```
!map -over line,30,15,g,k20,p20
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move L20`).
```
