# The Lanternglass Reef — `!map` commands

Cell size is **50 px** for every room (`-options c50`). Images are gridless and borderless; OTFBM draws its own grid and border.

Host each `.jpg` somewhere OTFBM can fetch (GitHub raw, Flickr original, photouploads.com, or Pinterest `originals`). **Discord CDN and Imgur do not work.** Replace `<URL>` with the hosted link. The URL must end in `.jpg`, `.jpeg`, `.png`, or `.gif`, and the file must stay under 1 MB.

Primary flag is **`-bg`**. If the alias on your server does not accept `-bg`, try **`-mapbg`** as a fallback (that form showed up in community posts; official OTFBM docs use `-bg`).

OTFBM coordinates: column letters start at **A** on the left, row numbers start at **1** at the **top**. A1 is the top-left cell.

Start initiative, attach the map to a `DM` combatant, and put the global effect on the tracker at initiative 20 (it stays for Rooms 1 to 4; the boss block swaps it out):

```
!multiline
!init begin
!i add 0 DM -p 20
!init add 0 "Glowflare" -p 20 -desc "Init 20: each creature that can see makes a DC 15 Con save. Fail: 2d6 radiant and Blinded until end of its next turn. Eyes shut: auto-success but Blinded until start of its next turn. Reef monsters are immune and have advantage vs Blinded targets."
```

**Moving to the next room (same combat):**
1. `!tidy` as its own message, to clear dead monsters (if it fails, `!init remove <name>` for each).
1b. `!map clear` as its own message, to wipe the finished room's overlay and token positions, so characters aren't already placed on the next map and must reposition in the green zone.
2. The next room's `!map` line.
3. One `!multiline` with `!i reroll` first, then the room's `!init madd` lines, then `!init opt DM -p 20` and `!init opt Glowflare -p 20`.
4. A bare `!map`, then the room's starting-area overlay and reposition line.

**Forced saves (PCs):** `!i os <name> <save> -dc X`, e.g. `!i os Gareth con -dc 15` for Glowflare.

**Condition effects (paste when a condition lands).** A bare condition name does nothing in Avrae, so add the arguments. Avrae attack automation can also miss riders, so after each monster attack check the stat block and add anything it skipped.

```
!init effect <name> Blinded dis -dur 1 -end -desc "Blinded: can't see, attacks vs it have advantage, its attacks have disadvantage."
!init effect <name> Restrained dis -sdis dex -desc "Restrained: speed 0, attacks vs it have advantage, its attacks have disadvantage, disadvantage on Dex saves."
!init effect <name> Poisoned dis -cdis all -dur 1 -end -desc "Poisoned: disadvantage on attacks and ability checks."
!init effect <name> Prone dis -desc "Prone: melee attacks vs it have advantage, ranged have disadvantage; its attacks have disadvantage; half movement to stand."
```

Eel Hound bite hit: Avrae applies the grapple but not Restrained, so add the Restrained line by hand.

Then paste the room's `!map` line, then the `!init madd` lines. Token sizes below are suggested from typical 5e/ToB sizes; confirm against your stat block if a creature should occupy more than one square. Large (`L`) is 2×2 from the listed square (the token's top-left). Huge (`H`) is 3×3 from the listed square.

---

## Room 1 — The Lantern Shallows

**Grid:** 20×15 (A–T, rows 1–15)  
**Image:** `r1-lantern-shallows.jpg` (1000×750 px)

```
!map -mapsize 20x15 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/lanternglass/r1-lantern-shallows.jpg
```

Fallback: `!map -mapsize 20x15 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/lanternglass/r1-lantern-shallows.jpg`

**Terrain (for the DM):**
- **Bone line (Harpoon Lines trigger):** a clear east–west band of bones through **row 8**, from about **E8 to R8**. The trap fires the first time a creature crosses that mid-terrace line.
- **Harpoon lines:** taut cables strung between the four coral pillars (around **H4**, **P4**, **G12**, **O12**) and smaller posts, with sailors' boots hanging from them.
- **Bell Winch (interactable):** left alcove at **B7** (the winch body sits on **B6:C7**). An action and a DC 12 Strength check slackens the lines.

**Trigger zones (check these squares):**
- **Harpoon Lines:** fire the first time a non-monster moves into or across **row 8 between E8 and R8**. Every non-monster on the map then makes a DC 14 Dex save; on a failure it takes 2d8 piercing and is Restrained (escape DC 14 Str, or cut a line: AC 12, 5 HP). This fires once.
  - *Read when triggered:* "As your foot comes down past the line of bleached bones, a bell rings in the left alcove and every harpoon line between the pillars snaps taut. Barbed cables whip across the shallows at chest height, dragging the hanging boots with them."
- **Bell Winch:** usable from any square touching **B6:C7** (that is, **A5:D8**). It takes an action and a DC 12 Str check, and it disarms the trap or frees everyone Restrained. 1EelHound starts on D7 to block it.
- **Glowflare (global):** at initiative 20, it affects everyone; no squares involved.
  - *Read when triggered:* "Every coral branch in the cavern pulses at once, a silent white-teal flash that sears straight through your eyelids."

**Monsters:** Merrows wait just north of the bone line to harpoon-pull people across it, 1EelHound guards the Bell Winch, and 2EelHound lurks south of the line to flank.

```
!multiline
!init madd Merrow -name 1Merrow -note "Location: G6 | Size: L"
!init madd Merrow -name 2Merrow -note "Location: O6 | Size: L"
!init madd "Eel Hound" -name 1EelHound -note "Location: D7 | Size: M"
!init madd "Eel Hound" -name 2EelHound -note "Location: Q9 | Size: M"
```

Then, as its own message:

```
!map
```

**Starting area (I12:L14, south shallows):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,i13,l13
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move I13`).
```

---

## Room 2 — The Singing Garden

**Grid:** 18×14 (A–R, rows 1–14)  
**Image:** `r2-singing-garden.jpg` (900×700 px)

```
!map -mapsize 18x14 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/lanternglass/r2-singing-garden.jpg
```

Fallback: `!map -mapsize 18x14 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/lanternglass/r2-singing-garden.jpg`

**Terrain (for the DM):**
- **Central glittering silt pool:** roughly **F5:M11**, irregular, with silt streaks flowing north toward the sluice.
- **Dry rock perch:** the pale boulder on the west side of the pool, about **D3:G6**.
- **Sluice mouth:** the barred stone gate on the far (north) wall at **I2:J2**.
- **Sluice Wheel (interactable):** the pearl-crusted wheel immediately to the right of the gate, at **L2** (the wheel occupies about **K2:M3**). An action and a DC 14 Strength check closes the sluice and ends the current.

**Trigger zones (check these squares):**
- **Sluice Current:** the moment a creature **enters F5:M11** (first time on a turn), or if it starts its turn there, it makes a DC 14 Str save. On a failure it moves 10 ft (2 squares) north toward **I2:J2**, and if that brings it to **row 2** it takes 2d6 bludgeoning. The Archelon on I4 is right where the current dumps people.
  - *Read when triggered:* "The glittering silt grips your legs like a living thing, and the whole pool lurches toward the barred sluice mouth, hauling you with it."
- **Sluice Wheel:** usable from any square touching **K2:M3** (that is, **J1:N4**). It takes an action and a DC 14 Str check to end the current.
- **Glowflare (global):** at initiative 20, it affects everyone.

**Monsters:**

```
!multiline
!init madd Lorelei -name Lorelei -note "Location: E4 | Size: M"
!init madd Archelon -name Archelon -note "Location: I4 | Size: L"
```

Then, as its own message:

```
!map
```

The Lorelei starts on the dry perch. The Archelon starts in the water at the sluice mouth, ready to bite whatever the current delivers.

**Starting area (H12:K14, south rim, out of the silt pool):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,h13,k13
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move H13`).
```

---

## Room 3 — The Wrecker's Deck

**Grid:** 20×16 (A–T, rows 1–16)  
**Image:** `r3-wreckers-deck.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/lanternglass/r3-wreckers-deck.jpg
```

Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/lanternglass/r3-wreckers-deck.jpg`

**Terrain (for the DM):**
- **Rotted galleon deck:** the ship is wedged across the cavern, bow west / stern east, roughly **D7:S10**. The raised quarterdeck is the stern platform around **P6:S9**. Ending a turn on the deck risks falling into the pool.
- **Dark pool:** the water around and under the ship, especially the open water south of the hull (around **F11:N15**) and north of it.
- **Hold hatch:** the dark square opening in the main deck at **J8**.
- **Bilge Valve (interactable):** the bronze wheel immediately east of the hatch, at **K8**. An action and a DC 13 Strength check drains the pool.

**Trigger zones (check these squares):**
- **Rotted Deck:** the moment a creature **steps onto D7:S10** (first time on a turn; the quarterdeck **P6:S9** counts), or if it starts its turn there, it makes a DC 13 Dex save. On a failure it falls Prone into the pool, within 5 ft of the shark; move its token next to GiantShark.
  - *Read when triggered:* "The planks groan under your weight, then burst into wet splinters, and you drop into the black water below. Something large turns toward the splash."
- **Bilge Valve:** usable from any square touching **K8** (that is, **J7:L9**). It takes an action and a DC 13 Str check to drain the pool.
- **Glowflare (global):** at initiative 20, it affects everyone.

**Monsters:**

```
!multiline
!init madd "Sea Hag" -name SeaHag -note "Location: Q7 | Size: M"
!init madd "Giant Shark" -name GiantShark -note "Location: J11 | Size: H"
```

Then, as its own message:

```
!map
```

The hag starts on the quarterdeck. The shark starts in the south pool (a Huge token at **J11** covers **J11:L13**, clear of the start zone).

**Starting area (F14:I16, southern coral shelf, off the rotted deck):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,f15,i15
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move F15`).
```

---

## Room 4 — The Brood Terrace

**Grid:** 16×14 (A–P, rows 1–14)  
**Image:** `r4-brood-terrace.jpg` (800×700 px)

```
!map -mapsize 16x14 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/lanternglass/r4-brood-terrace.jpg
```

Fallback: `!map -mapsize 16x14 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/lanternglass/r4-brood-terrace.jpg`

**Terrain (for the DM):**
- **Nursery pool (Fry Swarm):** the glowing central water, roughly **G5:K10**.
- **Coral shelves:** terraced dry / damp coral around the pool, especially west, south, and east.
- **Egg Clutch (interactable):** the cluster of translucent violet eggs on the upper-right ledge, centered on **N3** (the clutch covers about **L2:O5**). AC 11, 15 HP; destroying it ends Fry Swarm.

**Trigger zones (check these squares):**
- **Fry Swarm:** the moment a creature **enters G5:K10** (first time on a turn), or if it starts its turn there, it makes a DC 14 Con save, taking 2d6 piercing on a failure. CoralDrake (I7) starts inside it, and WaterLeaper (F8) grapples people into it.
  - *Read when triggered:* "The glowing water boils with thousands of needle-toothed fry, and they swarm your legs in a stinging, biting cloud."
- **Egg Clutch:** at **L2:O5** (AC 11, 15 HP); hit it with melee from **K1:P6**, or with any ranged attack. Destroying it ends Fry Swarm.
- **Glowflare (global):** at initiative 20, it affects everyone.

**Monsters:**

```
!multiline
!init madd "Coral Drake" -name CoralDrake -note "Location: I7 | Size: M"
!init madd "Water Leaper" -name WaterLeaper -note "Location: F8 | Size: L"
```

Then, as its own message:

```
!map
```

The drake (Medium in ToB) starts camouflaged in the center of the nursery pool at **I7**. The Large leaper covers **F8:G9**. The leaper starts on the western pool rim, ready to grapple targets into the swarm.

**Starting area (G12:J14, southern shelves, out of the fry swarm):** after the `!map`, draw it and tell players:

```
!map -over line,20,15,g,g13,j13
```

```
Reposition anywhere within the **green rectangle** with `!move <square>` (e.g. `!move G13`).
```

---

## Boss Room — The Lightning Heart

**Grid:** 24×20 (A–X, rows 1–20)  
**Image:** `boss-lightning-heart.jpg` (1200×1000 px)

```
!map -mapsize 24x20 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/lanternglass/boss-lightning-heart.jpg
```

Fallback: `!map -mapsize 24x20 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/lanternglass/boss-lightning-heart.jpg`

**Terrain (for the DM):**
- **Central black-water pool:** most of the interior; this is where Stormglass Surge strikes.
- **Stormglass Spire (counterplay):** the lightning-charged crystal in the center, at **L10**. The spire's footprint is about **K8:N12**. AC 16, 50 HP; destroying it ends the Surge.
- **Three dry ledges** (safe from the Surge; climbing up from the pool is a DC 12 Athletics check as an action):
  - **North wall-ledge:** about **H2:O4** (suggested stand: **K2**)
  - **Southwest ledge:** about **C13:G17** (suggested stand: **E15**)
  - **Southeast ledge:** about **R13:V17** (suggested stand: **T15**)
- **Three glassweed pillars** (AC 15, 30 HP; total cover from Lightning Breath):
  - Northwest pillar: **F6** (about **D4:G8**)
  - Northeast pillar: **T6** (about **S4:V8**)
  - South pillar: **L16** (about **K15:N18**)

**Trigger zones (check these squares):**
- **Stormglass Surge (replaces Glowflare):** at initiative 20, every creature **not** on a dry ledge (**H2:O4**, **C13:G17** or **R13:V17**) makes a DC 16 Dex save. On a failure it takes 2d10 lightning and can't take reactions until the end of its next turn. Destroying the Spire (**K8:N12**, AC 16, 50 HP) ends it.
  - *Read when triggered:* "The Spire hums, then splits the dark with a blinding arc that races across the surface of the pool, and every drop of water around you crackles with lightning."
- **Maelstrom Thrash:** triggers once, when Ssevarrun is first bloodied, against every creature **within 3 squares of the eel's token**. DC 18 Str save; on a failure, 4d10 bludgeoning, a push of 3 squares away and Prone.
  - *Read when triggered:* "Bleeding and furious, Ssevarrun coils and lashes out in a full-body spin, churning the pool into a roaring whirlpool that hurls everything near it aside."
- **Climbing onto a ledge:** costs an action and a DC 12 Athletics check from an adjacent water square.

**Monster:**

```
!multiline
!init remove Glowflare
!init add 0 "Stormglass Surge" -p 20 -desc "Init 20: each creature not on a dry ledge makes a DC 16 Dex save. Fail: 2d10 lightning and no reactions until end of its next turn. Destroy the Spire (K8:N12, AC 16, 50 HP) to end it."
!init add 0 Spire -p 1 -ac 16 -hp 50 -note "Location: K9 | Size: H"
!init madd "Dragon Eel" -name Ssevarrun -note "Location: H12 | Size: H"
```

Then, as its own message:

```
!map
```

Ssevarrun starts hidden in the water south of the spire (a Huge token at **H12** covers **H12:J14**, clear of the Spire). The Spire is its own combatant (AC 16, 50 HP) so players can target it.

**Starting area (D15:F17, southwest dry ledge, safe from the Surge):** after the `!map`, draw it and tell players:

```
!map -over square,15,g,d15
```

```
Reposition anywhere within the **green square** with `!move <square>` (e.g. `!move E16`).
```
