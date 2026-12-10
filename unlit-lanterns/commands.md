# The Shrine of Unlit Lanterns — Avrae command package

Cell size is **50 px** for every room (`-options c50`). Images are gridless and borderless; OTFBM draws its own grid and border.

All images are hosted on GitHub raw (`https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/unlit-lanterns/...`). **Discord CDN and Imgur do not work.** Each file is a .jpg under 1 MB.

Primary flag is **`-bg`**. If the alias on your server does not accept `-bg`, try **`-mapbg`** as a fallback.

OTFBM coordinates: column letters start at **A** on the left, row numbers start at **1** at the **top**. Large (`L`) is 2×2 from the listed square (the token's top-left). Medium (`M`) and Small (`S`) take one square.

Dense forest (dark canopy) around the edges of every map is impassable.

Start initiative, attach the map to a `DM` combatant, and put the global effect on the tracker at initiative 20 (Rooms 1 to 3; the boss block swaps it out):

```
!multiline
!init begin
!i add 0 DM -p 20
!init add 0 "Whispering Lanterns" -p 20 -desc "Init 20: roll 1d5 to pick one player character (party list order). DC 13 Wis save. Fail: Disadvantage on attack rolls until the end of its next turn. Replaced by Hungry Dark in the boss room."
```

**Each round at initiative 20:**

```
!r 1d5 Whispering Lanterns target
```

```
!i os <name> wis -dc 13
```

```
!init effect <name> "Lantern-Lost" dis -dur 1 -end -desc "Whispering Lanterns: Disadvantage on attack rolls until the end of its next turn."
```

**Moving to the next room (same combat):**
1. `!tidy` as its own message, to clear dead monsters (if it fails, `!init remove <name>` for each).
1b. `!map clear` as its own message, to wipe the finished room's overlay and token positions.
2. The next room's `!map` line.
3. One `!multiline` with `!i reroll` first, then the room's `!init madd` lines, then `!init opt DM -p 20` and `!init opt "Whispering Lanterns" -p 20`.
4. A bare `!map`, then the room's starting-area overlay and reposition line.

**Condition effects (paste when a condition lands).** Avrae attack automation can miss riders, so after each monster attack check the stat block (Boar charge and Prone, Bugbear Warrior Grab, Worg Advantage rider, Lamia Corrupting Touch curse).

```
!init effect <name> Prone dis -desc "Prone (gully, bridge, wallow, Boar charge): melee attacks vs it have advantage, ranged have disadvantage; its attacks have disadvantage; half movement to stand."
!init effect <name> Grappled -desc "Grappled by a Bugbear Warrior's Grab (escape DC 12): Speed 0."
!init effect <name> Poisoned dis -cdis all -dur 1 -desc "Poisoned (Lantern Smoke): disadvantage on attack rolls and ability checks until the start of its next turn."
!init effect <name> "Corrupting Touch" -desc "Lamia curse: Charmed and Poisoned for 1 hour (Poisoned: disadvantage on attacks and checks). No charm or poison while the Lady's Lamp is lit."
!init effect <name> "Worg Mark" -dur 1 -desc "Worg bite: the next attack roll against it before the Worg's next turn has Advantage."
```

---

## Room 1 — The Toll Gate

**Grid:** 20×16 (A–T, rows 1–16)  
**Image:** `r1-toll-gate.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/unlit-lanterns/r1-toll-gate.jpg
```

Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/unlit-lanterns/r1-toll-gate.jpg`

**Terrain (for the DM):**
- **Barricade (impassable, half cover for the Goblin Bosses on top):** **B3:S3**; the closed gate is **J3:K3**.
- **Gully:** **B9:S10**, the dark trench across the road.
- **Log Bridge (interactable):** **J9:K10**.
- **Toll board (clue):** **G4**. **Toll box with ledger (clue):** **N4**.
- **Dark lantern line:** hangs overhead along row **6** (no effect).
- **Dense forest:** columns **A** and **T**.

**Trigger zones (check these squares):**
- **Gully:** a creature that enters **B9:S10** for the first time on a turn makes a DC 12 Dex save (`!i os <name> dex -dc 12`). Fail: Prone at the bottom. Climbing out costs 10 extra ft. Ogrillon Ogres are immune.
  - *Read when triggered:* "The muddy lip gives way, and you slide to the bottom of the gully."
- **Log Bridge:** crossing it is normal terrain. From any square touching **J9:K10**, a creature can use an action + DC 13 Str (Athletics) to tip it. Each creature on it makes a DC 12 Dex save: 2d6 bludgeoning and Prone in the gully, half damage on a success. The bridge is gone afterward.
  - *Read when triggered:* "The ogrillon heaves, the planks roll, and the bridge pitches into the gully."
- **Whispering Lanterns (global):** at initiative 20.
  - *Read when triggered:* "One of the dark lanterns sways, and a voice you buried years ago says your name."

**Monsters:** the Goblin Bosses sit on the barricade; four Ogrillon Ogres wait north of the gully and two lurk south of it.

```
!multiline
!init madd "Goblin Boss" -name 1Boss -group Bosses -note "Location: H3 | Size: S (on barricade)"
!init madd "Goblin Boss" -name 2Boss -group Bosses -note "Location: M3 | Size: S (on barricade)"
!init madd "Ogrillon Ogre" -name 1Ogrillon -group Ogrillons -note "Location: F5 | Size: L"
!init madd "Ogrillon Ogre" -name 2Ogrillon -group Ogrillons -note "Location: N5 | Size: L"
!init madd "Ogrillon Ogre" -name 3Ogrillon -group Ogrillons -note "Location: P12 | Size: L"
!init madd "Goblin Boss" -name 3Boss -group Bosses -note "Location: D3 | Size: S (on barricade)"
!init madd "Goblin Boss" -name 4Boss -group Bosses -note "Location: Q3 | Size: S (on barricade)"
!init madd "Ogrillon Ogre" -name 4Ogrillon -group Ogrillons -note "Location: D6 | Size: L"
!init madd "Ogrillon Ogre" -name 5Ogrillon -group Ogrillons -note "Location: R6 | Size: L"
!init madd "Ogrillon Ogre" -name 6Ogrillon -group Ogrillons -note "Location: J12 | Size: L"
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

---

## Room 2 — The Lantern Orchard

**Grid:** 20×16 (A–T, rows 1–16)  
**Image:** `r2-lantern-orchard.jpg` (1000×800 px)

```
!map -mapsize 20x16 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/unlit-lanterns/r2-lantern-orchard.jpg
```

Fallback: `!map -mapsize 20x16 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/unlit-lanterns/r2-lantern-orchard.jpg`

**Terrain (for the DM):**
- **Wallow (difficult terrain):** **F9:N13**, the mud patch.
- **Sluice Board (interactable):** **S11**, with its ditch along row 11.
- **Boar pen:** **P3:S6**, fenced, open on the west side at rows 5-6.
- **Lantern trees (trunk impassable, half cover):** **C3**, **G4**, **K4** (Osric's lantern, clue), **C9**, **C13**, **Q9**, **R13**.
- **Dense forest:** columns **A** and **T**, and row **1**.

**Trigger zones (check these squares):**
- **Wallow:** a creature that enters **F9:N13** for the first time on a turn makes a DC 12 Dex save (`!i os <name> dex -dc 12`). Fail: Prone. Boars are immune.
  - *Read when triggered:* "Your feet shoot out from under you, and you land on your back in the mud."
- **Sluice Board:** from any square touching **S11**, action + DC 12 Str (Athletics). The wallow drains and becomes normal terrain for the rest of the fight.
  - *Read when triggered:* "The board lifts, and the wallow gurgles away down the ditch."
- **Whispering Lanterns (global):** at initiative 20.

**Monsters:** the Bugbear Warriors ring the wallow; the Boars start in the pen.

```
!multiline
!i reroll
!init madd "Bugbear Warrior" -name 1Bugbear -group Bugbears -note "Location: H8 | Size: M"
!init madd "Bugbear Warrior" -name 2Bugbear -group Bugbears -note "Location: K8 | Size: M"
!init madd "Bugbear Warrior" -name 3Bugbear -group Bugbears -note "Location: E7 | Size: M"
!init madd "Bugbear Warrior" -name 4Bugbear -group Bugbears -note "Location: N7 | Size: M"
!init madd "Bugbear Warrior" -name 5Bugbear -group Bugbears -note "Location: Q8 | Size: M"
!init madd "Bugbear Warrior" -name 6Bugbear -group Bugbears -note "Location: D11 | Size: M"
!init madd "Bugbear Warrior" -name 7Bugbear -group Bugbears -note "Location: O11 | Size: M"
!init madd "Bugbear Warrior" -name 8Bugbear -group Bugbears -note "Location: H15 | Size: M"
!init madd "Bugbear Warrior" -name 9Bugbear -group Bugbears -note "Location: M15 | Size: M"
!init madd Boar -name 1Boar -group Boars -note "Location: P3 | Size: M"
!init madd Boar -name 2Boar -group Boars -note "Location: R3 | Size: M"
!init madd Boar -name 3Boar -group Boars -note "Location: P5 | Size: M"
!init opt DM -p 20
!init opt "Whispering Lanterns" -p 20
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

---

## Room 3 — The Pilgrim Camp (horde)

**Grid:** 24×20 (A–X, rows 1–20)  
**Image:** `r3-pilgrim-camp.jpg` (1200×1000 px)

```
!map -mapsize 24x20 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/unlit-lanterns/r3-pilgrim-camp.jpg
```

Fallback: `!map -mapsize 24x20 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/unlit-lanterns/r3-pilgrim-camp.jpg`

**Terrain (for the DM):**
- **Lantern Smoke (grey haze, outlined):** **I7:P12**.
- **Bonfire (impassable):** **L9:M10**.
- **Cistern (interactable):** **L3**.
- **Wagons (impassable, half cover):** **D5:F6**, **S5:U6**, **D14:F15**, **S14:U15**.
- **Pilgrim packs with Osric's journal page (clue):** **H15**.
- **Stone stair (exit to the shrine):** **L1:M1**.
- **Dense forest:** columns **A** and **X**, and row **1** except the stair.

**Trigger zones (check these squares):**
- **Lantern Smoke:** Heavily Obscured. A creature that starts its turn in **I7:P12** makes a DC 12 Con save (`!i os <name> con -dc 12`). Fail: Poisoned until the start of its next turn. Ogres, Hobgoblin Warriors and Worgs are immune.
  - *Read when triggered:* "Burning paper and lamp oil fill your lungs, and your eyes stream."
- **Cistern:** from any square touching **L3**, action + DC 13 Str (Athletics). The bonfire goes out and the smoke clears at the end of that turn.
  - *Read when triggered:* "The cistern tips, water roars down the slope, and the bonfire dies in a hiss of steam."
- **Whispering Lanterns (global):** at initiative 20.

**Monsters:** the Ogres wait in the smoke; Hobgoblin Warriors and Worgs ring the camp.

```
!multiline
!i reroll
!init madd Ogre -name 1Ogre -group Ogres -note "Location: J8 | Size: L (in smoke)"
!init madd Ogre -name 2Ogre -group Ogres -note "Location: O8 | Size: L (in smoke)"
!init madd Ogre -name 3Ogre -group Ogres -note "Location: J11 | Size: L (in smoke)"
!init madd Ogre -name 4Ogre -group Ogres -note "Location: O11 | Size: L (in smoke)"
!init madd "Hobgoblin Warrior" -name 1Hobgoblin -group Hobgoblins -note "Location: D8 | Size: M"
!init madd "Hobgoblin Warrior" -name 2Hobgoblin -group Hobgoblins -note "Location: F11 | Size: M"
!init madd "Hobgoblin Warrior" -name 3Hobgoblin -group Hobgoblins -note "Location: S8 | Size: M"
!init madd "Hobgoblin Warrior" -name 4Hobgoblin -group Hobgoblins -note "Location: U11 | Size: M"
!init madd "Hobgoblin Warrior" -name 5Hobgoblin -group Hobgoblins -note "Location: H4 | Size: M"
!init madd "Hobgoblin Warrior" -name 6Hobgoblin -group Hobgoblins -note "Location: Q4 | Size: M"
!init madd Worg -name 1Worg -group Worgs -note "Location: B16 | Size: L"
!init madd Worg -name 2Worg -group Worgs -note "Location: V16 | Size: L"
!init madd Worg -name 3Worg -group Worgs -note "Location: E2 | Size: L"
!init madd Worg -name 4Worg -group Worgs -note "Location: S2 | Size: L"
!init opt DM -p 20
!init opt "Whispering Lanterns" -p 20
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

## Boss Room — The Dark Shrine

**Grid:** 24×20 (A–X, rows 1–20)  
**Image:** `boss-dark-shrine.jpg` (1200×1000 px)

```
!map -mapsize 24x20 -options c50 -bg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/unlit-lanterns/boss-dark-shrine.jpg
```

Fallback: `!map -mapsize 24x20 -options c50 -mapbg https://raw.githubusercontent.com/beefsupreme000/sakuskarn-maps/main/unlit-lanterns/boss-dark-shrine.jpg`

**Terrain (for the DM):**
- **Shrine wall (impassable):** row **1** (**B1:W1**), hung with dark lanterns.
- **Altar dais (raised 5 ft; climbing onto it costs 5 extra ft):** **J2:O4**.
- **The Lady's Lamp (objective):** the cold bronze lamp at **L3**.
- **Osric's bones and tinderbox (clue):** **O2**.
- **Pillars (impassable, half cover):** **F6**, **F13**, **S6**, **S13**.
- **Pilgrim cage (impassable; 4 pilgrims inside):** **S16:V18**. An action from an adjacent square opens it.
- **Dense forest:** columns **A** and **X**.

**Trigger zones (check these squares):**
- **Hungry Dark (replaces Whispering Lanterns):** at initiative 20, each player character outside the Lamp's light (until it's lit, that's everyone; once lit, anyone more than 30 ft / 6 squares from **L3**) makes a DC 13 Wis save (`!i os <name> wis -dc 13`). Fail: 2d6 psychic and Disadvantage on its next attack roll.
  - *Read when triggered:* "The dark between the lanterns leans in, and it is hungry."
- **Thousand Lanterns (once):** when the Keeper first drops to **48 HP or fewer** (from 97), each creature within 20 ft (4 squares) of him makes a DC 13 Dex save: 3d6 fire, half on a success. Its *Disguise Self* ends, revealing its true form.
  - *Read when triggered:* "Every lantern in the shrine flares blue at once. The old monk's face splits, and a lion-bodied fiend with a woman's torso and a cruel smile unfolds out of it."
- **The Lady's Lamp:** from any square touching **L3**, an action with fire (torch, the tinderbox from **O2**, or a fire spell) or with a DC 13 Wis (Religion) check lights it. Lit: Bright Light 30 ft; the Keeper's *Disguise Self* ends, and the Keeper's Corrupting Touch can't charm or poison. A Hobgoblin Iron Shadow adjacent to the Lamp can snuff it as an action (it can be relit).
  - *Read when triggered:* "Gold light pours from the lamp and races up the walls, and every shadow in the shrine flinches."

**Monsters:** the Keeper is disguised as Brother Osric, so his token uses the neutral label **Keeper**.

```
!multiline
!init remove "Whispering Lanterns"
!init add 0 "Hungry Dark" -p 20 -desc "Init 20: each PC outside the Lady's Lamp's light (everyone until it's lit; once lit, beyond 30 ft of L3) makes a DC 13 Wis save. Fail: 2d6 psychic and Disadvantage on its next attack roll."
!init add 0 "Ladys Lamp" -p 0 -desc "Objective at L3. Action with fire, or DC 13 Religion, lights it: 30 ft Bright Light; the Keeper's Disguise Self ends, and its Corrupting Touch can't charm or poison. An adjacent Hobgoblin Iron Shadow can snuff it as an action."
!i reroll
!init madd Lamia -name Keeper -note "Location: L5 | Size: L (disguised as Brother Osric)"
!init madd "Hobgoblin Iron Shadow" -name 1IronShadow -group IronShadows -note "Location: H6 | Size: M"
!init madd "Hobgoblin Iron Shadow" -name 2IronShadow -group IronShadows -note "Location: P6 | Size: M"
!init madd "Hobgoblin Iron Shadow" -name 3IronShadow -group IronShadows -note "Location: C9 | Size: M"
!init madd "Hobgoblin Iron Shadow" -name 4IronShadow -group IronShadows -note "Location: U9 | Size: M"
!init madd "Hobgoblin Iron Shadow" -name 5IronShadow -group IronShadows -note "Location: K12 | Size: M"
!init opt DM -p 20
!init opt "Hungry Dark" -p 20
```

Corrupting Touch (Lamia): a cursed target is Charmed and Poisoned for 1 hour. While the Lady's Lamp is lit, Corrupting Touch deals its damage but can't charm or poison.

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

When the Keeper drops to 0 HP, the fight ends (`!init end`). Open the cage to free the four pilgrims of Wickham's Rest.
