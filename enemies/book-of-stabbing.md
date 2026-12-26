# Book of Stabbing

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/book-of-stabbing.html)** · hover for exact numbers, sortable tables

**Tier B** · Act 2 elite. Ranked 15 of 68 overall, 2 of 3 among Act 2 elites.

## The short answer

- **It kills 0.97 per 100 fights** at equal HP (1.32 as actually fought, 804 deaths in 61k fights).
- **It takes 6.0% of max HP** on average, over 4.8 turns. The AI drinks 0.64 potions per fight (50% of fights use one or more).
- **HP going in:** under 35% HP it kills 13.46 per 100; at 85%+ it kills 0.31.
- **Goes with less HP lost (relics):** [Toy Ornithopter](../relics/toy-ornithopter.md), [Bird-Faced Urn](../relics/bird-faced-urn.md), [Dead Branch](../relics/dead-branch.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Distilled Chaos](../potions/distilled-chaos.md).

## HP going in

![HP going in](charts/book-of-stabbing-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 13.46 | 6.3% | 0.88 | 2,065 |
| 35-59% | 3.17 | 7.6% | 0.71 | 8,454 |
| 60-84% | 0.71 | 6.0% | 0.65 | 26k |
| 85%+ | 0.31 | 5.4% | 0.60 | 25k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/book-of-stabbing-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 23 | 2.65 | 8.5% | 5.0 | 8,525 |
| 24 | 1.83 | 9.0% | 5.1 | 12k |
| 25 | 1.65 | 7.1% | 4.9 | 5,893 |
| 27 | 0.92 | 5.3% | 4.8 | 8,707 |
| 28 | 1.00 | 4.9% | 4.7 | 6,299 |
| 29 | 0.85 | 4.2% | 4.7 | 6,021 |
| 30 | 0.63 | 3.3% | 4.5 | 5,587 |
| 31 | 0.45 | 2.9% | 4.5 | 8,178 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/book-of-stabbing-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | 2,672 | 4.4% |
| [Power Potion](../potions/power-potion.md) | 2,358 | 3.9% |
| [Swift Potion](../potions/swift-potion.md) | 2,215 | 3.6% |
| [Energy Potion](../potions/energy-potion.md) | 1,997 | 3.3% |
| [Dexterity Potion](../potions/dexterity-potion.md) | 1,706 | 2.8% |
| [Distilled Chaos](../potions/distilled-chaos.md) | 1,705 | 2.8% |
| [Skill Potion](../potions/skill-potion.md) | 1,690 | 2.8% |
| [Colorless Potion](../potions/colorless-potion.md) | 1,643 | 2.7% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/book-of-stabbing-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -3.95 ±0.47 | (-0.224 ±0.372) | 3,249 |
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -3.18 ±0.74 | +0.541 ±0.521 | 1,226 |
| [Dead Branch](../relics/dead-branch.md) | -2.69 ±0.65 | -0.509 ±0.427 | 1,616 |
| [Gambling Chip](../relics/gambling-chip.md) | -2.66 ±0.70 | -0.644 ±0.484 | 1,415 |
| [Coffee Dripper](../relics/coffee-dripper.md) | -2.66 ±0.34 | -1.006 ±0.334 | 6,794 |
| [Thread and Needle](../relics/thread-and-needle.md) | -2.53 ±0.72 | (-0.341 ±0.529) | 1,308 |
| [Tough Bandages](../relics/tough-bandages.md) | -2.16 ±0.80 | (-0.505 ±0.606) | 1,072 |
| [Preserved Insect](../relics/preserved-insect.md) | -1.82 ±0.41 | -0.918 ±0.358 | 4,333 |

</details>

**More HP lost with it**

![More HP lost with it](charts/book-of-stabbing-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Calling Bell](../relics/calling-bell.md) | +4.58 ±0.85 | +1.800 ±0.794 | 946 |
| [Lee's Waffle](../relics/lee-s-waffle.md) | +4.13 ±0.97 | +1.739 ±0.718 | 710 |
| [Ring of the Serpent](../relics/ring-of-the-serpent.md) | +3.64 ±1.17 | +1.363 ±1.031 | 499 |
| [Bottled Flame](../relics/bottled-flame.md) | +3.62 ±1.28 | +1.994 ±1.208 | 412 |
| [Tiny House](../relics/tiny-house.md) | +2.93 ±0.73 | +2.003 ±0.652 | 1,301 |
| [Sacred Bark](../relics/sacred-bark.md) | +2.78 ±1.45 | (-0.041 ±1.461) | 323 |
| [Regal Pillow](../relics/regal-pillow.md) | +2.69 ±0.51 | +0.707 ±0.422 | 2,693 |
| [N'loth's Hungry Face](../relics/n-loth-s-hungry-face.md) | +2.69 ±1.41 | (+0.470 ±1.308) | 339 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/book-of-stabbing-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -10.92 ±0.79 | (+0.387 ±0.799) | 1,117 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -5.52 ±1.45 | -1.223 ±1.194 | 321 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -3.16 ±0.46 | -0.643 ±0.399 | 3,403 |
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | -2.15 ±0.38 | -0.783 ±0.342 | 5,056 |
| [Power Potion](../potions/power-potion.md) | -2.09 ±0.42 | -0.635 ±0.359 | 4,189 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -2.08 ±0.45 | -0.771 ±0.396 | 3,536 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -1.95 ±0.57 | (-0.424 ±0.504) | 2,129 |
| [Dexterity Potion](../potions/dexterity-potion.md) | -1.88 ±0.46 | -0.706 ±0.366 | 3,349 |

</details>

**More HP lost with it**

![More HP lost with it](charts/book-of-stabbing-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Fairy in a Bottle](../potions/fairy-in-a-bottle.md) | +1.49 ±0.36 | -0.996 ±0.333 | 5,940 |
| [Explosive Potion](../potions/explosive-potion.md) | +1.41 ±0.47 | +0.725 ±0.379 | 3,224 |
| [Ancient Potion](../potions/ancient-potion.md) | +1.20 ±0.58 | +0.980 ±0.439 | 2,104 |
| [Poison Potion](../potions/poison-potion.md) | +0.68 ±0.49 | (-0.317 ±0.393) | 2,889 |
| [Fire Potion](../potions/fire-potion.md) | +0.60 ±0.39 | (-0.048 ±0.335) | 4,783 |

</details>
