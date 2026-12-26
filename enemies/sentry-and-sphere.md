# Sentry and Sphere

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/sentry-and-sphere.html)** · hover for exact numbers, sortable tables

**Tier C** · Act 2 hallway fight. Ranked 30 of 68 overall, 4 of 13 among Act 2 hallway fights.

## The short answer

- **It kills 0.31 per 100 fights** at equal HP (0.60 as actually fought, 223 deaths in 37k fights).
- **It takes 4.4% of max HP** on average, over 4.9 turns. The AI drinks 0.37 potions per fight (30% of fights use one or more).
- **HP going in:** under 35% HP it kills 10.27 per 100; at 85%+ it kills 0.01.
- **Goes with less HP lost (relics):** [Bird-Faced Urn](../relics/bird-faced-urn.md), [Mutagenic Strength](../relics/mutagenic-strength.md), [Dead Branch](../relics/dead-branch.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Block Potion](../potions/block-potion.md).

## HP going in

![HP going in](charts/sentry-and-sphere-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 10.27 | 5.9% | 0.46 | 1,607 |
| 35-59% | 0.83 | 6.6% | 0.33 | 5,653 |
| 60-84% | 0.06 | 4.7% | 0.35 | 15k |
| 85%+ | 0.01 | 3.2% | 0.39 | 15k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/sentry-and-sphere-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 20 | 1.74 | 11.8% | 5.9 | 747 |
| 21 | 1.19 | 9.1% | 5.6 | 2,263 |
| 22 | 0.96 | 7.8% | 5.5 | 3,766 |
| 23 | 1.77 | 7.6% | 5.9 | 282 |
| 24 | 0.57 | 6.2% | 5.4 | 3,679 |
| 25 | 1.04 | 5.0% | 5.1 | 3,077 |
| 27 | 0.62 | 4.1% | 4.9 | 3,391 |
| 28 | 0.44 | 3.5% | 4.8 | 4,347 |
| 29 | 0.34 | 2.7% | 4.6 | 4,693 |
| 30 | 0.38 | 2.4% | 4.5 | 4,695 |
| 31 | 0.24 | 1.9% | 4.4 | 6,353 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/sentry-and-sphere-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Attack Potion](../potions/attack-potion.md) | 712 | 1.9% |
| [Fire Potion](../potions/fire-potion.md) | 679 | 1.8% |
| [Flex Potion](../potions/flex-potion.md) | 667 | 1.8% |
| [Regen Potion](../potions/regen-potion.md) | 642 | 1.7% |
| [Colorless Potion](../potions/colorless-potion.md) | 612 | 1.6% |
| [Block Potion](../potions/block-potion.md) | 602 | 1.6% |
| [Swift Potion](../potions/swift-potion.md) | 597 | 1.6% |
| [Skill Potion](../potions/skill-potion.md) | 593 | 1.6% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/sentry-and-sphere-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -3.18 ±0.68 | (-0.078 ±0.480) | 754 |
| [Mutagenic Strength](../relics/mutagenic-strength.md) | -2.20 ±1.05 | (-0.180 ±0.471) | 307 |
| [Dead Branch](../relics/dead-branch.md) | -2.11 ±0.68 | (-0.204 ±0.406) | 759 |
| [Captain's Wheel](../relics/captain-s-wheel.md) | -2.05 ±0.69 | (-0.273 ±0.364) | 778 |
| [Tough Bandages](../relics/tough-bandages.md) | -1.94 ±0.58 | (-0.215 ±0.327) | 1,060 |
| [Runic Pyramid](../relics/runic-pyramid.md) | -1.89 ±0.30 | -0.212 ±0.186 | 4,474 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -1.78 ±0.44 | (-0.078 ±0.308) | 1,960 |
| [Pandora's Box](../relics/pandora-s-box.md) | -1.72 ±0.28 | -0.172 ±0.172 | 5,247 |

</details>

**More HP lost with it**

![More HP lost with it](charts/sentry-and-sphere-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Calling Bell](../relics/calling-bell.md) | +3.33 ±0.84 | +1.189 ±0.697 | 572 |
| [Slaver's Collar](../relics/slaver-s-collar.md) | +3.27 ±0.56 | +1.272 ±0.505 | 1,224 |
| [Gremlin Visage](../relics/gremlin-visage.md) | +2.89 ±1.48 | (+1.275 ±1.413) | 175 |
| [Lee's Waffle](../relics/lee-s-waffle.md) | +2.83 ±0.97 | +0.982 ±0.743 | 387 |
| [Tiny House](../relics/tiny-house.md) | +2.68 ±0.68 | (-0.254 ±0.565) | 835 |
| [Bottled Flame](../relics/bottled-flame.md) | +2.38 ±1.29 | +1.807 ±1.502 | 238 |
| [Ring of the Serpent](../relics/ring-of-the-serpent.md) | +2.17 ±1.09 | (-0.385 ±0.877) | 324 |
| [Regal Pillow](../relics/regal-pillow.md) | +2.03 ±0.50 | +0.589 ±0.381 | 1,531 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/sentry-and-sphere-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -12.37 ±0.79 | (-0.473 ±0.764) | 636 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -4.14 ±1.51 | (-0.512 ±1.055) | 163 |
| [Block Potion](../potions/block-potion.md) | -1.46 ±0.48 | (-0.259 ±0.378) | 1,697 |
| [Flex Potion](../potions/flex-potion.md) | -1.30 ±0.42 | (-0.252 ±0.296) | 2,192 |
| [Liquid Memories](../potions/liquid-memories.md) | -1.11 ±0.49 | (-0.162 ±0.357) | 1,596 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -1.08 ±0.48 | -0.373 ±0.364 | 1,665 |
| [Fire Potion](../potions/fire-potion.md) | -1.00 ±0.39 | (-0.252 ±0.270) | 2,504 |
| [Cunning Potion](../potions/cunning-potion.md) | -0.76 ±0.49 | (-0.362 ±0.370) | 1,606 |

</details>

**More HP lost with it**

![More HP lost with it](charts/sentry-and-sphere-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Liquid Bronze](../potions/liquid-bronze.md) | +0.77 ±0.68 | (+0.344 ±0.451) | 788 |

</details>
