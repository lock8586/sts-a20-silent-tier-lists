# 3 Shapes

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/3-shapes.html)** · hover for exact numbers, sortable tables

**Tier D** · Act 3 hallway fight. Ranked 46 of 68 overall, 5 of 10 among Act 3 hallway fights.

## The short answer

- **It kills 0.14 per 100 fights** at equal HP (0.02 as actually fought, 16 deaths in 89k fights).
- **It takes 1.0% of max HP** on average, over 4.1 turns. The AI drinks 0.35 potions per fight (28% of fights use one or more).
- **HP going in:** under 35% HP it kills 3.81 per 100; at 85%+ it kills 0.01.
- **Goes with less HP lost (relics):** [Bird-Faced Urn](../relics/bird-faced-urn.md), [Face Of Cleric](../relics/face-of-cleric.md), [Toy Ornithopter](../relics/toy-ornithopter.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Snecko Oil](../potions/snecko-oil.md).

## HP going in

![HP going in](charts/3-shapes-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 3.81 | 3.4% | 0.19 | 105 |
| 35-59% | 0.53 | 2.9% | 0.29 | 568 |
| 60-84% | 0.02 | 1.6% | 0.29 | 11k |
| 85%+ | 0.01 | 0.9% | 0.36 | 77k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/3-shapes-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 35 | 0.01 | 1.1% | 4.2 | 44k |
| 36 | 0.03 | 1.0% | 4.2 | 17k |
| 37 | 0.02 | 0.9% | 3.9 | 13k |
| 38 | 0.05 | 0.8% | 3.7 | 7,831 |
| 39 | 0.03 | 0.6% | 3.5 | 3,735 |
| 40 | 0 | 0.2% | 3.2 | 99 |
| 41 | 0 | 0.3% | 3.3 | 809 |
| 42 | 0 | 0.5% | 3.2 | 461 |
| 44 | 0 | 0.4% | 3.1 | 298 |
| 45 | 0 | 0.1% | 3.2 | 244 |
| 46 | 0 | 0.4% | 3.3 | 109 |
| 47 | 0 | 1.0% | 3.0 | 63 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/3-shapes-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Fear Potion](../potions/fear-potion.md) | 2,083 | 2.4% |
| [Explosive Potion](../potions/explosive-potion.md) | 1,769 | 2.0% |
| [Poison Potion](../potions/poison-potion.md) | 1,708 | 1.9% |
| [Regen Potion](../potions/regen-potion.md) | 1,664 | 1.9% |
| [Attack Potion](../potions/attack-potion.md) | 1,602 | 1.8% |
| [Weak Potion](../potions/weak-potion.md) | 1,581 | 1.8% |
| [Block Potion](../potions/block-potion.md) | 1,567 | 1.8% |
| [Fire Potion](../potions/fire-potion.md) | 1,563 | 1.8% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/3-shapes-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -2.09 ±0.19 | (-0.016 ±0.050) | 2,531 |
| [Face Of Cleric](../relics/face-of-cleric.md) | -1.48 ±0.38 | (-0.011 ±0.086) | 620 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -1.03 ±0.13 | (-0.005 ±0.038) | 5,885 |
| [Gambling Chip](../relics/gambling-chip.md) | -0.58 ±0.18 | (-0.013 ±0.043) | 2,768 |
| [Tough Bandages](../relics/tough-bandages.md) | -0.52 ±0.16 | (-0.012 ±0.039) | 3,266 |
| [Letter Opener](../relics/letter-opener.md) | -0.44 ±0.13 | (-0.013 ±0.030) | 5,915 |
| [Anchor](../relics/anchor.md) | -0.41 ±0.11 | (-0.008 ±0.035) | 7,226 |
| [Mutagenic Strength](../relics/mutagenic-strength.md) | -0.40 ±0.25 | (-0.011 ±0.058) | 1,312 |

</details>

**More HP lost with it**

![More HP lost with it](charts/3-shapes-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Necronomicon](../relics/necronomicon.md) | +1.16 ±0.34 | (-0.035 ±0.119) | 924 |
| [Gremlin Visage](../relics/gremlin-visage.md) | +0.99 ±0.42 | (-0.055 ±0.194) | 534 |
| [Busted Crown](../relics/busted-crown.md) | +0.91 ±0.51 | (-0.035 ±0.186) | 374 |
| [N'loth's Hungry Face](../relics/n-loth-s-hungry-face.md) | +0.58 ±0.41 | (-0.049 ±0.178) | 568 |
| [Lee's Waffle](../relics/lee-s-waffle.md) | +0.49 ±0.28 | (-0.016 ±0.072) | 1,221 |
| [Ring of the Serpent](../relics/ring-of-the-serpent.md) | +0.40 ±0.32 | (-0.043 ±0.128) | 951 |
| [The Specimen](../relics/the-specimen.md) | +0.39 ±0.33 | (+0.093 ±0.102) | 870 |
| [Slaver's Collar](../relics/slaver-s-collar.md) | +0.38 ±0.12 | +0.049 ±0.041 | 7,739 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/3-shapes-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -6.15 ±0.26 | (-0.028 ±0.089) | 1,346 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -1.25 ±0.35 | (-0.011 ±0.078) | 713 |
| [Snecko Oil](../potions/snecko-oil.md) | -0.37 ±0.30 | (-0.017 ±0.081) | 999 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -0.36 ±0.15 | (-0.014 ±0.039) | 3,820 |
| [Block Potion](../potions/block-potion.md) | -0.36 ±0.14 | (-0.015 ±0.035) | 4,607 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -0.28 ±0.14 | (-0.014 ±0.035) | 4,702 |
| [Fire Potion](../potions/fire-potion.md) | -0.28 ±0.13 | (-0.014 ±0.034) | 4,927 |
| [Essence of Steel](../potions/essence-of-steel.md) | -0.25 ±0.18 | (-0.017 ±0.050) | 2,655 |

</details>
