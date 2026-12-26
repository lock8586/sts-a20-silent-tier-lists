# 3 Darklings

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/3-darklings.html)** · hover for exact numbers, sortable tables

**Tier D** · Act 3 hallway fight. Ranked 48 of 68 overall, 6 of 10 among Act 3 hallway fights.

## The short answer

- **It kills 0.12 per 100 fights** at equal HP (0.03 as actually fought, 41 deaths in 138k fights).
- **It takes 1.9% of max HP** on average, over 3.6 turns. The AI drinks 0.36 potions per fight (29% of fights use one or more).
- **HP going in:** under 35% HP it kills 3.66 per 100; at 85%+ it kills 0.01.
- **Goes with less HP lost (relics):** [Bird-Faced Urn](../relics/bird-faced-urn.md), [Face Of Cleric](../relics/face-of-cleric.md), [Gambling Chip](../relics/gambling-chip.md).
- **Goes with less HP lost (potions):** [Fruit Juice](../potions/fruit-juice.md), [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md).

## HP going in

![HP going in](charts/3-darklings-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 3.66 | 2.7% | 0.35 | 519 |
| 35-59% | 0.35 | 3.6% | 0.24 | 1,715 |
| 60-84% | 0.03 | 2.9% | 0.31 | 19k |
| 85%+ | 0.01 | 1.7% | 0.37 | 117k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/3-darklings-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 35 | 0.02 | 2.8% | 3.9 | 44k |
| 36 | 0.02 | 2.4% | 3.9 | 18k |
| 37 | 0.02 | 1.9% | 3.7 | 15k |
| 38 | 0.01 | 1.7% | 3.6 | 11k |
| 39 | 0.07 | 1.6% | 3.5 | 9,560 |
| 40 | 0 | 1.0% | 3.3 | 451 |
| 41 | 0.07 | 1.0% | 3.2 | 4,567 |
| 42 | 0.05 | 0.9% | 3.2 | 4,333 |
| 44 | 0.04 | 0.9% | 3.3 | 4,512 |
| 45 | 0.03 | 0.9% | 3.2 | 5,975 |
| 46 | 0.05 | 0.7% | 3.1 | 6,005 |
| 47 | 0.05 | 0.6% | 3.1 | 6,199 |
| 48 | 0.01 | 0.6% | 3.0 | 7,927 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/3-darklings-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Attack Potion](../potions/attack-potion.md) | 2,876 | 2.1% |
| [Explosive Potion](../potions/explosive-potion.md) | 2,769 | 2.0% |
| [Regen Potion](../potions/regen-potion.md) | 2,391 | 1.7% |
| [Fear Potion](../potions/fear-potion.md) | 2,351 | 1.7% |
| [Block Potion](../potions/block-potion.md) | 2,259 | 1.6% |
| [Weak Potion](../potions/weak-potion.md) | 2,228 | 1.6% |
| [Flex Potion](../potions/flex-potion.md) | 2,139 | 1.6% |
| [Colorless Potion](../potions/colorless-potion.md) | 2,092 | 1.5% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/3-darklings-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -1.71 ±0.19 | (-0.025 ±0.045) | 4,465 |
| [Face Of Cleric](../relics/face-of-cleric.md) | -1.34 ±0.43 | (-0.016 ±0.085) | 904 |
| [Gambling Chip](../relics/gambling-chip.md) | -0.99 ±0.19 | (-0.004 ±0.046) | 4,819 |
| [Mutagenic Strength](../relics/mutagenic-strength.md) | -0.73 ±0.27 | (-0.014 ±0.052) | 2,076 |
| [Dead Branch](../relics/dead-branch.md) | -0.70 ±0.22 | (-0.029 ±0.056) | 3,525 |
| [Coffee Dripper](../relics/coffee-dripper.md) | -0.70 ±0.09 | (-0.015 ±0.024) | 25k |
| [Bag of Preparation](../relics/bag-of-preparation.md) | -0.65 ±0.11 | (-0.027 ±0.027) | 14k |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -0.56 ±0.13 | (+0.026 ±0.034) | 9,661 |

</details>

**More HP lost with it**

![More HP lost with it](charts/3-darklings-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Calling Bell](../relics/calling-bell.md) | +1.20 ±0.25 | (+0.045 ±0.083) | 3,032 |
| [Bottled Flame](../relics/bottled-flame.md) | +1.13 ±0.44 | (+0.041 ±0.161) | 943 |
| [Ring of the Serpent](../relics/ring-of-the-serpent.md) | +1.03 ±0.34 | (+0.013 ±0.108) | 1,608 |
| [N'loth's Hungry Face](../relics/n-loth-s-hungry-face.md) | +0.95 ±0.47 | (+0.171 ±0.172) | 842 |
| [Regal Pillow](../relics/regal-pillow.md) | +0.92 ±0.16 | (+0.024 ±0.045) | 6,855 |
| [Sacred Bark](../relics/sacred-bark.md) | +0.90 ±0.39 | (-0.044 ±0.117) | 1,204 |
| [Slaver's Collar](../relics/slaver-s-collar.md) | +0.88 ±0.12 | (+0.011 ±0.034) | 14k |
| [Busted Crown](../relics/busted-crown.md) | +0.87 ±0.54 | (-0.029 ±0.134) | 631 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/3-darklings-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Fruit Juice](../potions/fruit-juice.md) | -6.54 ±0.98 | (-0.009 ±0.150) | 160 |
| [Regen Potion](../potions/regen-potion.md) | -6.04 ±0.30 | (-0.027 ±0.073) | 1,926 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -2.22 ±0.43 | (-0.024 ±0.103) | 902 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -0.97 ±0.14 | (-0.019 ±0.029) | 8,685 |
| [Block Potion](../potions/block-potion.md) | -0.74 ±0.15 | (-0.012 ±0.036) | 7,670 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -0.72 ±0.16 | (-0.021 ±0.034) | 7,172 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -0.66 ±0.14 | (-0.011 ±0.031) | 9,073 |
| [Swift Potion](../potions/swift-potion.md) | -0.64 ±0.13 | (-0.018 ±0.031) | 11k |

</details>

**More HP lost with it**

![More HP lost with it](charts/3-darklings-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Liquid Bronze](../potions/liquid-bronze.md) | +0.50 ±0.25 | (-0.031 ±0.067) | 2,635 |
| [Poison Potion](../potions/poison-potion.md) | +0.30 ±0.19 | (-0.013 ±0.050) | 5,040 |
| [Ancient Potion](../potions/ancient-potion.md) | +0.27 ±0.14 | (+0.013 ±0.040) | 8,587 |
| [Fairy in a Bottle](../potions/fairy-in-a-bottle.md) | +0.11 ±0.10 | -0.039 ±0.028 | 20k |

</details>
