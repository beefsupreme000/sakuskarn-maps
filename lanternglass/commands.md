# The Lanternglass Reef — `!map` commands

Cell size is **50 px** for every room (`-options c50`). Images are gridless and borderless; OTFBM draws its own grid and border.

Host each `.jpg` somewhere OTFBM can fetch (GitHub raw, Flickr original, photouploads.com, or Pinterest `originals`). **Discord CDN and Imgur do not work.** Replace `<URL>` with the hosted link. The URL must end in `.jpg`, `.jpeg`, `.png`, or `.gif`, and the file must stay under 1 MB.

Primary flag is **`-bg`**. If the alias on your server does not accept `-bg`, try **`-mapbg`** as a fallback (that form showed up in community posts; official OTFBM docs use `-bg`).

OTFBM coordinates: column letters start at **A** on the left, row numbers start at **1** at the **top**. A1 is the top-left cell.

Start initiative and attach the map to a `DM` / `Map` / `Lair` combatant before loading a room:

```
!init begin
!i add 0 DM -p 20
```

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

**Monsters:** Merrows wait just north of the bone line to harpoon-pull people across it, EelHound1 guards the Bell Winch, and EelHound2 lurks south of the line to flank.

```
!init madd Merrow -name Merrow1 -note "Location: G6 | Size: L"
!init madd Merrow -name Merrow2 -note "Location: O6 | Size: L"
!init madd "Eel Hound" -name EelHound1 -note "Location: D7 | Size: M"
!init madd "Eel Hound" -name EelHound2 -note "Location: Q9 | Size: M"
!map
```

Suggested party start (south shallows): **I14, J14, K14, L14**.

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

**Monsters:**

```
!init madd Lorelei -name Lorelei -note "Location: E4 | Size: M"
!init madd Archelon -name Archelon -note "Location: I4 | Size: L"
!map
```

The Lorelei starts on the dry perch. The Archelon starts in the water at the sluice mouth, ready to bite whatever the current delivers.

Suggested party start (south rim): **H13, I13, J13, K13**.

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

**Monsters:**

```
!init madd "Sea Hag" -name SeaHag -note "Location: Q7 | Size: M"
!init madd "Giant Shark" -name GiantShark -note "Location: I12 | Size: H"
!map
```

The hag starts on the quarterdeck. The shark starts in the south pool (a Huge token at **I12** covers **I12:K14**).

Suggested party start (southern coral shelf): **F15, G15, H15, I15**.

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

**Monsters:**

```
!init madd "Coral Drake" -name CoralDrake -note "Location: I7 | Size: L"
!init madd "Water Leaper" -name WaterLeaper -note "Location: F8 | Size: M"
!map
```

The drake starts camouflaged in the center of the nursery pool (a Large token at **I7** covers **I7:J8**). The leaper starts on the western pool rim, ready to grapple targets into the swarm.

Suggested party start (southern shelves): **G13, H13, I13, J13**.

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

**Monster:**

```
!init madd "Dragon Eel" -name Ssevarrun -note "Location: I11 | Size: H"
!map
```

Ssevarrun starts hidden in the water south of the spire (a Huge token at **I11** covers **I11:K13**). If your Dragon Eel stat block is Gargantuan, use `Size: G` and shift the origin to **I10**.

Suggested party start (southwest dry ledge): **D15, E15, F15, E16**.
