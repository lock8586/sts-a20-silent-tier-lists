# 4 Shapes

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/4-shapes.html)** · hover for exact numbers, sortable tables

**Tier D** · Act 3 hallway fight. Ranked 40 of 68 overall, 3 of 10 among Act 3 hallway fights.

## The short answer

- **It kills 0.18 per 100 fights** at equal HP (0.08 as actually fought, 41 deaths in 54k fights).
- **It takes 1.3% of max HP** on average, over 4.1 turns. The AI drinks 0.24 potions per fight (20% of fights use one or more).
- **HP going in:** under 35% HP it kills 5.22 per 100; at 85%+ it kills 0.01.
- **Goes with less HP lost (relics):** [Bird-Faced Urn](../relics/bird-faced-urn.md), [Gambling Chip](../relics/gambling-chip.md), [Face Of Cleric](../relics/face-of-cleric.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Ghost in a Jar](../potions/ghost-in-a-jar.md).

## HP going in

![HP going in](charts/4-shapes-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 5.22 | 2.9% | 0.32 | 460 |
| 35-59% | 0.62 | 3.5% | 0.24 | 1,460 |
| 60-84% | 0.03 | 2.0% | 0.24 | 9,351 |
| 85%+ | 0.01 | 1.1% | 0.24 | 43k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/4-shapes-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 37 | 0.05 | 2.7% | 5.1 | 1,821 |
| 38 | 0.02 | 2.2% | 4.8 | 4,202 |
| 39 | 0.13 | 1.9% | 4.5 | 6,860 |
| 40 | 0 | 1.5% | 4.2 | 408 |
| 41 | 0.09 | 1.4% | 4.2 | 4,512 |
| 42 | 0.09 | 1.3% | 4.2 | 4,452 |
| 44 | 0.10 | 1.2% | 4.1 | 4,916 |
| 45 | 0.08 | 1.1% | 4.0 | 6,161 |
| 46 | 0.13 | 1.0% | 3.8 | 6,200 |
| 47 | 0.02 | 0.9% | 3.8 | 6,239 |
| 48 | 0.04 | 0.9% | 3.8 | 8,068 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/4-shapes-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Fear Potion](../potions/fear-potion.md) | 839 | 1.6% |
| [Regen Potion](../potions/regen-potion.md) | 829 | 1.5% |
| [Explosive Potion](../potions/explosive-potion.md) | 738 | 1.4% |
| [Poison Potion](../potions/poison-potion.md) | 638 | 1.2% |
| [Attack Potion](../potions/attack-potion.md) | 632 | 1.2% |
| [Fire Potion](../potions/fire-potion.md) | 608 | 1.1% |
| [Flex Potion](../potions/flex-potion.md) | 560 | 1.0% |
| [Strength Potion](../potions/strength-potion.md) | 556 | 1.0% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/4-shapes-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -1.46 ±0.23 | (+0.057 ±0.088) | 2,119 |
| [Gambling Chip](../relics/gambling-chip.md) | -0.82 ±0.23 | (-0.042 ±0.083) | 2,324 |
| [Face Of Cleric](../relics/face-of-cleric.md) | -0.79 ±0.60 | (-0.048 ±0.229) | 358 |
| [Anchor](../relics/anchor.md) | -0.61 ±0.16 | (+0.003 ±0.073) | 5,501 |
| [Tough Bandages](../relics/tough-bandages.md) | -0.52 ±0.21 | (-0.061 ±0.088) | 2,937 |
| [Bag of Preparation](../relics/bag-of-preparation.md) | -0.51 ±0.15 | (+0.020 ±0.065) | 6,316 |
| [Mark of the Bloom](../relics/mark-of-the-bloom.md) | -0.48 ±0.14 | (-0.028 ±0.055) | 7,760 |
| [Ink Bottle](../relics/ink-bottle.md) | -0.45 ±0.17 | (-0.055 ±0.070) | 4,455 |

</details>

**More HP lost with it**

![More HP lost with it](charts/4-shapes-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Ring of the Serpent](../relics/ring-of-the-serpent.md) | +1.25 ±0.45 | (+0.172 ±0.256) | 692 |
| [Bottled Flame](../relics/bottled-flame.md) | +1.16 ±0.66 | +0.699 ±0.450 | 342 |
| [Necronomicon](../relics/necronomicon.md) | +0.85 ±0.55 | (+0.236 ±0.348) | 498 |
| [The Specimen](../relics/the-specimen.md) | +0.83 ±0.43 | (+0.158 ±0.233) | 753 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +0.70 ±0.39 | (+0.169 ±0.248) | 935 |
| [Lee's Waffle](../relics/lee-s-waffle.md) | +0.52 ±0.42 | (+0.049 ±0.204) | 763 |
| [Calling Bell](../relics/calling-bell.md) | +0.50 ±0.33 | (+0.030 ±0.188) | 1,319 |
| [Blood Vial](../relics/blood-vial.md) | +0.44 ±0.16 | (-0.006 ±0.064) | 4,953 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/4-shapes-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -6.02 ±0.41 | (-0.078 ±0.198) | 743 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -1.40 ±0.78 | (-0.042 ±0.286) | 200 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -0.46 ±0.19 | (-0.053 ±0.075) | 3,582 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -0.42 ±0.17 | (-0.035 ±0.074) | 4,335 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -0.39 ±0.18 | (-0.022 ±0.066) | 4,195 |
| [Explosive Potion](../potions/explosive-potion.md) | -0.37 ±0.31 | (-0.095 ±0.160) | 1,364 |
| [Swift Potion](../potions/swift-potion.md) | -0.36 ±0.16 | (-0.072 ±0.072) | 5,346 |
| [Block Potion](../potions/block-potion.md) | -0.33 ±0.20 | (-0.036 ±0.088) | 3,336 |

</details>

**More HP lost with it**

![More HP lost with it](charts/4-shapes-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Fear Potion](../potions/fear-potion.md) | +0.44 ±0.35 | (-0.001 ±0.183) | 1,079 |
| [Strength Potion](../potions/strength-potion.md) | +0.33 ±0.25 | (-0.074 ±0.116) | 2,064 |
| [Poison Potion](../potions/poison-potion.md) | +0.32 ±0.28 | (-0.070 ±0.125) | 1,736 |

</details>
