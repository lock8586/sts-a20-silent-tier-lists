# Lots of Slimes

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/lots-of-slimes.html)** · hover for exact numbers, sortable tables

**Tier D** · Act 1 hallway fight. Ranked 56 of 68 overall, 6 of 14 among Act 1 hallway fights.

## The short answer

- **It kills 0.06 per 100 fights** at equal HP (0.13 as actually fought, 42 deaths in 31k fights).
- **It takes 7.0% of max HP** on average, over 5.1 turns. The AI drinks 0.21 potions per fight (20% of fights use one or more).
- **HP going in:** under 35% HP it kills 2.66 per 100; at 85%+ it kills 0.
- **Goes with less HP lost (relics):** [Gremlin Horn](../relics/gremlin-horn.md), [Ninja Scroll](../relics/ninja-scroll.md), [Thread and Needle](../relics/thread-and-needle.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Explosive Potion](../potions/explosive-potion.md).

## HP going in

![HP going in](charts/lots-of-slimes-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 2.66 | 5.4% | 0.21 | 1,505 |
| 35-59% | 0.03 | 6.5% | 0.15 | 6,910 |
| 60-84% | 0 | 7.1% | 0.21 | 15k |
| 85%+ | 0 | 7.5% | 0.25 | 7,477 |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/lots-of-slimes-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 4 | 0 | 11.7% | 6.1 | 1,088 |
| 5 | 0.11 | 11.1% | 6.0 | 2,744 |
| 6 | 0 | 9.4% | 5.8 | 255 |
| 7 | 0.06 | 9.5% | 5.9 | 3,173 |
| 8 | 0.19 | 8.5% | 5.5 | 2,598 |
| 10 | 0.16 | 6.9% | 5.3 | 3,214 |
| 11 | 0.12 | 6.4% | 5.0 | 4,038 |
| 12 | 0.12 | 5.9% | 4.8 | 4,044 |
| 13 | 0.20 | 5.1% | 4.7 | 4,042 |
| 14 | 0.15 | 4.6% | 4.6 | 6,081 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/lots-of-slimes-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Explosive Potion](../potions/explosive-potion.md) | 740 | 2.4% |
| [Regen Potion](../potions/regen-potion.md) | 468 | 1.5% |
| [Weak Potion](../potions/weak-potion.md) | 446 | 1.4% |
| [Speed Potion](../potions/speed-potion.md) | 387 | 1.2% |
| [Block Potion](../potions/block-potion.md) | 355 | 1.1% |
| [Essence of Steel](../potions/essence-of-steel.md) | 333 | 1.1% |
| [Energy Potion](../potions/energy-potion.md) | 304 | 1.0% |
| [Dexterity Potion](../potions/dexterity-potion.md) | 289 | 0.9% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/lots-of-slimes-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Gremlin Horn](../relics/gremlin-horn.md) | -4.30 ±0.76 | (-0.144 ±0.332) | 512 |
| [Ninja Scroll](../relics/ninja-scroll.md) | -4.22 ±0.77 | (-0.186 ±0.383) | 495 |
| [Thread and Needle](../relics/thread-and-needle.md) | -4.00 ±1.12 | (-0.146 ±0.493) | 234 |
| [Meat on the Bone](../relics/meat-on-the-bone.md) | -3.87 ±0.75 | (+0.099 ±0.267) | 529 |
| [Gambling Chip](../relics/gambling-chip.md) | -3.26 ±1.08 | (-0.158 ±0.495) | 252 |
| [Horn Cleat](../relics/horn-cleat.md) | -3.22 ±0.82 | (-0.159 ±0.374) | 444 |
| [Mercury Hourglass](../relics/mercury-hourglass.md) | -3.09 ±0.81 | (-0.164 ±0.376) | 452 |
| [Dead Branch](../relics/dead-branch.md) | -2.71 ±1.05 | (-0.097 ±0.377) | 269 |

</details>

**More HP lost with it**

![More HP lost with it](charts/lots-of-slimes-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +1.83 ±1.23 | (-0.195 ±0.630) | 192 |
| [Shovel](../relics/shovel.md) | +1.67 ±1.10 | (-0.176 ±0.533) | 241 |
| [Bottled Tornado](../relics/bottled-tornado.md) | +1.66 ±1.08 | (+0.219 ±0.527) | 254 |
| [Calipers](../relics/calipers.md) | +1.45 ±1.08 | (+0.177 ±0.594) | 250 |
| [Potion Belt](../relics/potion-belt.md) | +1.45 ±0.69 | (-0.005 ±0.322) | 633 |
| [Ceramic Fish](../relics/ceramic-fish.md) | +1.42 ±0.71 | (-0.034 ±0.373) | 584 |
| [Peace Pipe](../relics/peace-pipe.md) | +1.40 ±1.11 | (+0.176 ±0.637) | 238 |
| [Meal Ticket](../relics/meal-ticket.md) | +1.37 ±0.71 | (+0.039 ±0.299) | 593 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/lots-of-slimes-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -14.98 ±0.72 | (-0.202 ±0.367) | 570 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -6.73 ±1.39 | (-0.141 ±0.601) | 151 |
| [Explosive Potion](../potions/explosive-potion.md) | -5.68 ±0.47 | (-0.128 ±0.187) | 1,382 |
| [Block Potion](../potions/block-potion.md) | -2.29 ±0.47 | (-0.123 ±0.188) | 1,356 |
| [Essence of Steel](../potions/essence-of-steel.md) | -2.01 ±0.59 | (+0.238 ±0.239) | 849 |
| [Snecko Oil](../potions/snecko-oil.md) | -1.59 ±0.96 | (-0.176 ±0.463) | 319 |
| [Energy Potion](../potions/energy-potion.md) | -1.21 ±0.45 | (-0.121 ±0.177) | 1,495 |
| [Speed Potion](../potions/speed-potion.md) | -1.12 ±0.53 | (-0.053 ±0.233) | 1,067 |

</details>

**More HP lost with it**

![More HP lost with it](charts/lots-of-slimes-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | +0.98 ±0.38 | (-0.045 ±0.161) | 2,157 |
| [Fear Potion](../potions/fear-potion.md) | +0.77 ±0.43 | (-0.015 ±0.182) | 1,649 |
| [Ancient Potion](../potions/ancient-potion.md) | +0.74 ±0.55 | (+0.119 ±0.188) | 993 |
| [Flex Potion](../potions/flex-potion.md) | +0.71 ±0.41 | (-0.076 ±0.168) | 1,835 |
| [Strength Potion](../potions/strength-potion.md) | +0.39 ±0.38 | (-0.126 ±0.150) | 2,177 |

</details>
