# Scrap Ooze

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/scrap-ooze.html)** · hover for exact numbers, sortable tables

**Tier D**, ranked 38 of 50. Running into it is worth -2.26 ±0.60 Heart wins per 100 runs, against running into another event (19k visits).

**Where:** Act 1.

## The short answer

- **One visit:** it reaches in 1.5 times on average (middle half 0-3) and pays 9 HP.
- **It usually stays until the relic comes out:** it gets the relic in 56% of visits, walks past without reaching in 35% and gives up after at least one miss in 9%.
- **Most common visits:** Leave (35%); Reach, relic (17%); Reach ×2, relic (16%).

## A whole visit

Here one button can be pressed again and again, so these follow each of 19k visits from arrival to the end. They are the AI's choices, not a test of which is best.

The first reach costs 5 HP and works 26% of the time. Every miss makes the next one cost 1 HP more and work 10 points more often: 36%, 46%, 56%, 66%, 76%, 86%, 96%, then always.

### How the visit ends

![How the visit ends](charts/scrap-ooze-how-it-ended.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| How it ended | Visits | Share |
|---|---:|---:|
| Relic on reach 1 | 3,351 | 17% |
| Relic on reach 2 | 3,192 | 16% |
| Relic on reach 3 | 2,352 | 12% |
| Relic on reach 4 | 1,348 | 7% |
| Relic on reach 5 | 485 | 3% |
| Relic on reach 6 | 114 | 1% |
| Relic on reach 7 or later | 6 | <1% |
| Left without reaching | 6,756 | 35% |
| Left after 1 miss | 489 | 3% |
| Left after 2 misses | 413 | 2% |
| Left after 3 misses | 429 | 2% |
| Left after 4 or more misses | 422 | 2% |
| Died reaching in | 1 | <1% |

</details>

### Most common visits

![Most common visits](charts/scrap-ooze-in-order.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| In order | Visits | Share |
|---|---:|---:|
| Leave | 6,756 | 35% |
| Reach, relic | 3,351 | 17% |
| Reach ×2, relic | 3,192 | 16% |
| Reach ×3, relic | 2,352 | 12% |
| Reach ×4, relic | 1,348 | 7% |
| Reach, Leave | 489 | 3% |
| Reach ×5, relic | 485 | 3% |
| Reach ×3, Leave | 429 | 2% |
| Reach ×2, Leave | 413 | 2% |
| Reach ×4, Leave | 284 | 1% |

</details>

The ten above are 99% of all visits.

### When it keeps reaching

Each time it had the choice, by the state at that moment. HP is the HP it had just before pressing.

![When it keeps reaching](charts/scrap-ooze-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Reach | Leave | n screens |
|---|---:|---:|---:|
| HP: under 13 | 5% | 95% | 224 |
| HP: 13-20 | 27% | 73% | 678 |
| HP: 21-30 | 54% | 46% | 2,696 |
| HP: 31-45 | 75% | 25% | 13k |
| HP: 46-60 | 84% | 16% | 21k |
| HP: 61+ | 88% | 12% | 1,432 |
| Max HP: under 70 | 78% | 22% | 37k |
| Max HP: 70-84 | 78% | 22% | 1,515 |
| Max HP: 85-99 | 94% | 6% | 18 |
| Reach: number 1 | 65% | 35% | 19k |
| Reach: number 2 | 95% | 5% | 9,251 |
| Reach: number 3 | 93% | 7% | 5,570 |
| Reach: number 4 | 85% | 15% | 2,804 |
| Reach: number 5 | 72% | 28% | 1,027 |
| Reach: number 6 | 59% | 41% | 258 |
| Reach: number 7 or later | 18% | 82% | 39 |

</details>

### When it gives up

The share that leaves instead of going on, by HP now and which reach is next.

<details>
<summary title="Show the table">▦ Table</summary>

| HP now | Reach 1 | Reach 2 | Reach 3 | Reach 4 | Reach 5 | Reach 6+ |
|---|---:|---:|---:|---:|---:|---:|
| HP under 13 | 99% | – | – | 87% | 87% | 97% |
| HP 13-20 | 94% | 50% | 44% | 55% | 73% | 61% |
| HP 21-30 | 82% | 32% | 24% | 28% | 28% | 28% |
| HP 31-45 | 51% | 9% | 8% | 10% | 16% | – |
| HP 46-60 | 25% | 2% | 3% | 8% | – | – |
| HP 61+ | 14% | 2% | – | – | – | – |

</details>

### How far it goes, by how it arrived

Average reaches in a visit, by the state on arrival.

![How far it goes, by how it arrived](charts/scrap-ooze-arrived.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Arrived with | Average reaches | Got the relic | HP paid | n visits |
|---|---:|---:|---:|---:|
| HP: under 35% | 0.08 | 3% | 0.5 | 565 |
| HP: 35-59% | 0.63 | 21% | 3.6 | 2,656 |
| HP: 60-84% | 1.53 | 55% | 9.1 | 8,692 |
| HP: 85%+ | 1.99 | 74% | 12.1 | 7,445 |
| Gold: under 75 | 1.51 | 55% | 9.1 | 5,620 |
| Gold: 75-199 | 1.63 | 60% | 9.8 | 10k |
| Gold: 200+ | 1.30 | 46% | 7.7 | 3,326 |
| Max HP: under 70 | 1.54 | 56% | 9.2 | 19k |
| Max HP: 70-84 | 1.55 | 57% | 9.4 | 765 |
| Floor: first half of the act | 1.64 | 60% | 9.9 | 14k |
| Floor: second half of the act | 1.26 | 44% | 7.4 | 5,167 |
| Free potion slots: 0 | 1.52 | 54% | 9.1 | 4,684 |
| Free potion slots: 1 | 1.52 | 56% | 9.1 | 8,746 |
| Free potion slots: 2 or more | 1.58 | 58% | 9.5 | 5,928 |

</details>

### HP it pays

9.2 HP a visit on average (14.0 in visits that got the relic).

![HP it pays](charts/scrap-ooze-hp-paid-in-the-visit.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP paid in the visit | Visits | Share |
|---|---:|---:|
| nothing | 6,756 | 35% |
| 1-9 HP | 3,856 | 20% |
| 10-19 HP | 6,371 | 33% |
| 20-29 HP | 1,632 | 8% |
| 30-39 HP | 592 | 3% |
| 40-49 HP | 144 | 1% |
| 50+ HP | 7 | <1% |

</details>

### HP it has left when it leaves

Only visits that walked out without the relic.

![HP it has left when it leaves](charts/scrap-ooze-hp-left.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP left | Visits | Share |
|---|---:|---:|
| 10 or less | 140 | 2% |
| 11-20 | 570 | 7% |
| 21-30 | 1,231 | 14% |
| 31-40 | 1,989 | 23% |
| 41-50 | 2,129 | 25% |
| 51-60 | 2,284 | 27% |
| 61 or more | 166 | 2% |

</details>

## What each button does

A slime with a relic inside.

- **Reach Inside:** Take damage for a small chance of a relic.
- **Deeper:** Try again: more damage, better chance.
- **Leave:** Stop.

The table and the comparison further down count one press at a time, not a whole visit.

On average a visit changes HP by -9.1, max HP by +0.2 and gold by +1 (up to the event's last button), and the deck by 0.00 cards (from arrival to the next floor). 19k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Deeper | -6.6 | +0.1 | +1 | 0.00 | 0.86 | – | 17k |
| Reach Inside | -4.9 | +0.1 | 0 | 0.00 | 0.86 | – | 13k |
| Leave | 0.0 | 0.0 | 0 | 0.00 | 0.00 | – | 8,509 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Leave / Reach Inside

**Leave / Reach Inside:** the AI presses Reach Inside 65% of the time. Matched on the state, Reach Inside goes with +5.16 ±1.35 more wins per 100 than the other buttons.

![Leave / Reach Inside](charts/scrap-ooze-by-button-screen-1.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 1 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Reach Inside | +5.16 ±1.35 | 65.1% | 19k | 80.4% |
| Leave | -5.16 ±1.35 | 34.9% | 19k | 73.5% |

</details>

### Deeper / Leave

**Deeper / Leave:** the AI presses Deeper 91% of the time. Matched on the state, Deeper goes with +2.97 ±2.33 more wins per 100 than the other buttons.

![Deeper / Leave](charts/scrap-ooze-by-button-screen-2.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 2 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Deeper | +2.97 ±2.33 | 90.7% | 19k | 77.4% |
| Leave | -2.97 ±2.33 | 9.3% | 19k | 72.5% |

</details>

## Best and worst relics to get

Which one you get is random. Wins per 100 = extra Heart kills per 100 runs that got it, against runs that got something else from this event, matched on act, half of the act, HP and boss. 0 is an average result, so a minus means worse than the others, not worse than nothing. A run cannot be given a relic it already has, so treat small differences with care.

![Best and worst relics to get](../images/events-got-scrap-ooze.jpg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | Tier | Wins per 100 | vs The Guardian | vs Hexaghost | vs Slime Boss | n |
|---|---:|---:|---:|---:|---:|---:|
| [Pocketwatch](../relics/pocketwatch.md) | S | +17.44 ±9.45 | – | – | – | 68 |
| [Prayer Wheel](../relics/prayer-wheel.md) | S | +12.88 ±9.44 | – | – | – | 68 |
| [Tough Bandages](../relics/tough-bandages.md) | S | +10.82 ±9.00 | – | – | – | 75 |
| [Toxic Egg](../relics/toxic-egg.md) | S | +10.55 ±6.88 | – | (+10.4 ±11.0) | – | 127 |
| [Gambling Chip](../relics/gambling-chip.md) | S | +9.44 ±8.92 | – | – | – | 76 |
| [Dead Branch](../relics/dead-branch.md) | C | (+9.40 ±9.84) | – | – | – | 60 |
| [Du-Vu Doll](../relics/du-vu-doll.md) | C | (+8.03 ±10.15) | – | – | – | 58 |
| [Mercury Hourglass](../relics/mercury-hourglass.md) | A | +7.69 ±6.91 | – | – | (+7.6 ±12.2) | 127 |
| [Wing Boots](../relics/wing-boots.md) | C | (+7.51 ±9.26) | – | – | – | 71 |
| [Bag of Preparation](../relics/bag-of-preparation.md) | A | +7.42 ±6.20 | +10.1 ±9.7 | (+4.3 ±10.5) | (+8.4 ±12.0) | 156 |
| [Happy Flower](../relics/happy-flower.md) | A | +7.29 ±5.61 | (+5.8 ±9.0) | (+4.2 ±9.6) | +12.1 ±10.3 | 194 |
| [Strike Dummy](../relics/strike-dummy.md) | A | +7.12 ±6.65 | +10.4 ±9.9 | (+8.8 ±11.9) | – | 135 |
| [Incense Burner](../relics/incense-burner.md) | C | (+7.04 ±11.28) | – | – | – | 46 |
| [Tingsha](../relics/tingsha.md) | C | (+6.72 ±9.01) | – | – | – | 72 |
| [Vajra](../relics/vajra.md) | A | +6.59 ±6.26 | (+5.5 ±10.3) | (+4.3 ±10.7) | (+10.1 ±11.3) | 156 |
| [Shuriken](../relics/shuriken.md) | C | (+6.08 ±6.17) | (+6.8 ±8.6) | – | (+9.6 ±11.8) | 157 |
| [Kunai](../relics/kunai.md) | C | (+6.01 ±6.55) | (+5.2 ±9.5) | – | – | 139 |
| [Stone Calendar](../relics/stone-calendar.md) | C | (+5.88 ±9.19) | – | – | – | 74 |
| [Ninja Scroll](../relics/ninja-scroll.md) | C | (+4.93 ±6.74) | (+1.7 ±10.0) | (+4.8 ±11.7) | – | 130 |
| [Old Coin](../relics/old-coin.md) | C | (+4.81 ±9.68) | – | – | – | 62 |
| [Frozen Egg](../relics/frozen-egg.md) | C | (+4.55 ±6.58) | – | (+7.4 ±11.6) | (-2.2 ±11.7) | 141 |
| [Captain's Wheel](../relics/captain-s-wheel.md) | C | (+4.47 ±9.22) | – | – | – | 71 |
| [Horn Cleat](../relics/horn-cleat.md) | C | (+4.39 ±6.77) | – | (+0.7 ±11.7) | – | 133 |
| [Paper Krane](../relics/paper-krane.md) | C | (+3.85 ±6.25) | (+2.6 ±9.6) | (-0.2 ±11.3) | (+9.2 ±11.6) | 153 |
| [Thread and Needle](../relics/thread-and-needle.md) | C | (+3.82 ±9.67) | – | – | – | 66 |
| [Meat on the Bone](../relics/meat-on-the-bone.md) | C | (+3.72 ±6.58) | (+3.8 ±10.0) | (+7.6 ±11.4) | – | 138 |
| [Fossilized Helix](../relics/fossilized-helix.md) | C | (+3.07 ±9.36) | – | – | – | 67 |
| [Anchor](../relics/anchor.md) | C | (+2.57 ±5.90) | (-0.3 ±9.6) | (+4.0 ±10.1) | (+3.5 ±10.6) | 175 |
| [Bag of Marbles](../relics/bag-of-marbles.md) | C | (+2.42 ±5.86) | (-0.7 ±9.4) | (+0.6 ±9.4) | (+8.8 ±11.9) | 176 |
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | C | (+2.32 ±10.67) | – | – | – | 54 |
| [Ice Cream](../relics/ice-cream.md) | C | (+2.18 ±9.38) | – | – | – | 68 |
| [Oddly Smooth Stone](../relics/oddly-smooth-stone.md) | C | (+2.06 ±5.91) | (+6.8 ±8.5) | (-1.2 ±11.6) | (-1.1 ±11.2) | 170 |
| [Ink Bottle](../relics/ink-bottle.md) | C | (+1.93 ±6.67) | (-2.8 ±9.5) | – | – | 132 |
| [Gremlin Horn](../relics/gremlin-horn.md) | C | (+1.62 ±6.72) | (+1.5 ±9.9) | (+4.1 ±11.2) | – | 130 |
| [Preserved Insect](../relics/preserved-insect.md) | C | (+1.41 ±6.16) | (-4.7 ±9.5) | (+3.5 ±10.8) | (+5.7 ±11.7) | 159 |
| [Tungsten Rod](../relics/tungsten-rod.md) | C | (+1.37 ±9.16) | – | – | – | 71 |
| [Molten Egg](../relics/molten-egg.md) | C | (+1.34 ±6.98) | (-1.1 ±10.1) | – | – | 121 |
| [Unceasing Top](../relics/unceasing-top.md) | C | (+1.33 ±9.27) | – | – | – | 70 |
| [Orichalcum](../relics/orichalcum.md) | C | (+0.96 ±5.53) | (+1.6 ±8.5) | (-7.6 ±8.9) | +13.8 ±11.7 | 197 |
| [Letter Opener](../relics/letter-opener.md) | C | (+0.96 ±7.43) | – | – | – | 109 |
| [Matryoshka](../relics/matryoshka.md) | C | (+0.68 ±6.97) | – | (+4.6 ±11.8) | – | 124 |
| [The Boot](../relics/the-boot.md) | C | (+0.62 ±5.69) | (-2.1 ±8.2) | (+6.2 ±11.2) | (-0.7 ±10.7) | 184 |
| [Calipers](../relics/calipers.md) | C | (+0.43 ±9.92) | – | – | – | 61 |
| [Centennial Puzzle](../relics/centennial-puzzle.md) | C | (+0.24 ±6.34) | (-1.4 ±9.1) | (+3.0 ±11.6) | – | 145 |
| [Mango](../relics/mango.md) | C | (+0.18 ±10.78) | – | – | – | 53 |
| [Bronze Scales](../relics/bronze-scales.md) | C | (+0.15 ±5.95) | (+2.2 ±8.9) | (-6.0 ±10.8) | (+4.2 ±11.5) | 168 |
| [Turnip](../relics/turnip.md) | C | (-0.04 ±8.94) | – | – | – | 73 |
| [Pantograph](../relics/pantograph.md) | C | (-0.31 ±7.11) | – | – | (+3.0 ±12.2) | 121 |
| [Akabeko](../relics/akabeko.md) | C | (-0.42 ±6.46) | (-2.6 ±9.5) | – | (+2.5 ±12.3) | 144 |
| [Maw Bank](../relics/maw-bank.md) | C | (-0.50 ±5.88) | (-2.8 ±9.5) | (+5.2 ±9.8) | (-5.4 ±11.3) | 175 |
| [Ginger](../relics/ginger.md) | C | (-0.69 ±9.17) | – | – | – | 70 |
| [White Beast Statue](../relics/white-beast-statue.md) | C | (-0.74 ±7.39) | – | – | – | 110 |
| [Eternal Feather](../relics/eternal-feather.md) | C | (-0.84 ±6.32) | (-1.2 ±9.6) | (+2.2 ±11.3) | (-3.7 ±12.1) | 151 |
| [Shovel](../relics/shovel.md) | C | (-0.97 ±9.45) | – | – | – | 67 |
| [Strawberry](../relics/strawberry.md) | C | (-1.51 ±6.16) | (-4.0 ±9.7) | (+3.8 ±9.7) | – | 158 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | C | (-1.52 ±6.26) | (+0.3 ±9.8) | (+2.4 ±10.1) | – | 155 |
| [Ornamental Fan](../relics/ornamental-fan.md) | C | (-1.80 ±6.64) | (+6.1 ±9.5) | (-8.6 ±11.8) | – | 133 |
| [War Paint](../relics/war-paint.md) | C | (-1.90 ±5.77) | (-0.9 ±8.9) | (-4.2 ±9.8) | (-0.1 ±11.4) | 180 |
| [Sundial](../relics/sundial.md) | C | (-2.02 ±7.03) | – | -17.8 ±11.6 | – | 120 |
| [Blood Vial](../relics/blood-vial.md) | C | (-2.17 ±6.15) | (-0.6 ±9.3) | (+1.9 ±10.6) | (-9.2 ±12.4) | 158 |
| [Ceramic Fish](../relics/ceramic-fish.md) | C | (-2.19 ±6.02) | (-2.9 ±9.0) | (-0.2 ±10.7) | (-3.6 ±11.9) | 166 |
| [Pen Nib](../relics/pen-nib.md) | C | (-2.51 ±6.36) | (-4.2 ±9.8) | (+3.9 ±10.7) | – | 149 |
| [Omamori](../relics/omamori.md) | C | (-2.75 ±6.22) | (-7.7 ±9.0) | (+2.3 ±10.6) | – | 154 |
| [Blue Candle](../relics/blue-candle.md) | C | (-2.77 ±6.52) | (-0.6 ±9.9) | (-6.6 ±11.1) | – | 142 |
| [Singing Bowl](../relics/singing-bowl.md) | C | (-2.83 ±6.59) | – | (+0.7 ±11.2) | (-7.1 ±12.4) | 140 |
| [Nunchaku](../relics/nunchaku.md) | C | (-3.18 ±5.93) | (-5.4 ±9.3) | (-8.0 ±10.5) | (+4.0 ±10.9) | 172 |
| [Meal Ticket](../relics/meal-ticket.md) | C | (-3.48 ±5.70) | (-0.2 ±8.7) | (-8.8 ±9.4) | (+0.4 ±12.1) | 185 |
| [Torii](../relics/torii.md) | C | (-3.65 ±9.39) | – | – | – | 68 |
| [Dream Catcher](../relics/dream-catcher.md) | C | (-3.69 ±5.81) | (+0.4 ±8.5) | (-8.9 ±10.9) | (-3.5 ±11.1) | 178 |
| [The Courier](../relics/the-courier.md) | C | (-3.69 ±6.94) | – | (-9.3 ±11.1) | – | 124 |
| [Mummified Hand](../relics/mummified-hand.md) | C | (-3.75 ±7.04) | – | – | – | 122 |
| [Tiny Chest](../relics/tiny-chest.md) | C | (-3.79 ±5.71) | (-0.9 ±8.1) | (-2.5 ±10.6) | (-9.7 ±11.7) | 181 |
| [Question Card](../relics/question-card.md) | C | (-3.93 ±6.27) | (-1.1 ±9.1) | – | (-3.7 ±11.6) | 153 |
| [Pear](../relics/pear.md) | C | (-4.68 ±6.45) | (-0.8 ±9.3) | -13.9 ±11.9 | – | 142 |
| [Lantern](../relics/lantern.md) | C | (-5.03 ±6.15) | (-2.7 ±9.0) | (-6.3 ±11.8) | (-6.6 ±11.5) | 157 |
| [Potion Belt](../relics/potion-belt.md) | C | (-5.14 ±6.04) | -11.9 ±9.2 | (-1.7 ±11.7) | (-1.3 ±10.6) | 166 |
| [Lizard Tail](../relics/lizard-tail.md) | C | (-5.18 ±8.91) | – | – | – | 76 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | C | (-5.22 ±6.06) | (-6.3 ±8.7) | (-4.8 ±11.5) | (-4.2 ±12.0) | 161 |
| [Snecko Skull](../relics/snecko-skull.md) | C | (-5.99 ±6.16) | (-3.8 ±9.4) | (-3.0 ±11.6) | (-10.7 ±11.1) | 160 |
| [Girya](../relics/girya.md) | C | (-6.52 ±9.16) | – | – | – | 72 |
| [Peace Pipe](../relics/peace-pipe.md) | C | (-6.98 ±9.92) | – | – | – | 62 |
| [Smiling Mask](../relics/smiling-mask.md) | F | -7.83 ±5.81 | (-4.5 ±10.0) | -9.5 ±9.5 | (-8.5 ±10.5) | 182 |
| [Regal Pillow](../relics/regal-pillow.md) | F | -7.85 ±5.39 | (-3.1 ±7.8) | (-9.0 ±9.9) | -12.6 ±10.6 | 204 |
| [Darkstone Periapt](../relics/darkstone-periapt.md) | F | -8.28 ±6.70 | (-7.4 ±9.9) | – | -12.1 ±11.7 | 131 |
| [Ancient Tea Set](../relics/ancient-tea-set.md) | F | -8.81 ±6.12 | -10.3 ±9.0 | (-6.9 ±12.0) | (-8.8 ±11.1) | 160 |
| [Art of War](../relics/art-of-war.md) | F | -11.26 ±5.92 | (-4.5 ±9.2) | (-7.2 ±9.8) | -25.5 ±12.1 | 173 |
| [The Specimen](../relics/the-specimen.md) | F | -16.28 ±9.81 | – | – | – | 63 |

</details>

## Running into it

![Running into it](charts/scrap-ooze-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | D | -2.26 ±0.60 | 19k |
| First half of the act | – | -2.16 ±0.70 | 14k |
| Second half of the act | – | -2.52 ±1.15 | 5,134 |
| HP under 35% | – | (-3.81 ±4.21) | 543 |
| HP 35-59% | – | -4.05 ±1.67 | 2,644 |
| HP 60-84% | – | -2.53 ±0.89 | 8,683 |
| HP 85%+ | – | -1.20 ±0.94 | 7,428 |
| Gold under 35 | – | -2.95 ±1.71 | 2,330 |
| Gold 35-49 | – | (-2.03 ±2.27) | 1,307 |
| Gold 50-74 | – | -2.18 ±1.89 | 1,950 |
| Gold 75-149 | – | -2.20 ±0.90 | 8,398 |
| Gold 150-299 | – | -1.86 ±1.30 | 4,089 |
| Gold 300+ | – | -3.05 ±2.35 | 1,224 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/scrap-ooze-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Guardian](boss-the-guardian.md) | -1.50 ±0.91 | 6,957 | yes |
| [Hexaghost](boss-hexaghost.md) | -2.85 ±1.07 | 6,280 |  |
| [Slime Boss](boss-slime-boss.md) | -2.51 ±1.14 | 6,061 |  |

</details>

## Synergies and anti-synergies

**Is it better or worse to run into with what you already hold?** Numbers are extra Heart wins per 100 visits.

- **With it:** what drawing this event is worth to runs already holding that card or relic.
- **Without:** what it is worth to runs not holding it.
- **Better or worse than expected** ("Difference" in the table): how far "With it" is from what you would expect if the two did not interact. Plus is a synergy, minus is a clash.

"Expected" is not the same as "Without", because runs that lose more often have more to gain. These are strong hints, not proof ([how they are picked](../METHOD.md#event-guides)).

**Better with**

No card or relic passes the bar.

**Worse with**

No card or relic passes the bar.

Runs holding something can also differ in other ways (a bigger deck, another plan).

## Against the bosses

The act's boss after drawing this event, against runs that could have drawn it. Which boss a run meets is random. Positive is good. Only runs that reached the boss count.

![Against the bosses](charts/scrap-ooze-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 1: The Guardian | -0.4 ±0.2 | -0.54 ±0.27 | 6,857 |
| Act 1: Hexaghost | (-0.3 ±0.3) | -1.42 ±0.52 | 6,192 |
| Act 1: Slime Boss | (-0.3 ±0.4) | (-0.30 ±0.59) | 5,970 |

</details>

## Guides that mention it

- **Relics:** 87 guides list it in their Events table ([all relics](../relics/README.md)).
- **Cards:** [Survivor](../cards/survivor.md).
