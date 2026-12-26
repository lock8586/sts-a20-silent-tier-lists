# Writhing Mass

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/writhing-mass.html)** · hover for exact numbers, sortable tables

**Tier D** · Act 3 hallway fight. Ranked 50 of 68 overall, 8 of 10 among Act 3 hallway fights.

## The short answer

- **It kills 0.10 per 100 fights** at equal HP (0.03 as actually fought, 20 deaths in 59k fights).
- **It takes 0.9% of max HP** on average, over 4.9 turns. The AI drinks 0.21 potions per fight (18% of fights use one or more).
- **HP going in:** under 35% HP it kills 2.54 per 100; at 85%+ it kills 0.
- **Goes with less HP lost (relics):** [Bird-Faced Urn](../relics/bird-faced-urn.md), [Face Of Cleric](../relics/face-of-cleric.md), [Toy Ornithopter](../relics/toy-ornithopter.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Gambler's Brew](../potions/gambler-s-brew.md).

## HP going in

![HP going in](charts/writhing-mass-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 2.54 | 2.3% | 0.27 | 472 |
| 35-59% | 0.45 | 2.9% | 0.21 | 1,570 |
| 60-84% | 0.01 | 1.4% | 0.21 | 10k |
| 85%+ | 0 | 0.7% | 0.21 | 47k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/writhing-mass-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 37 | 0.04 | 1.7% | 5.9 | 2,689 |
| 38 | 0.10 | 1.5% | 5.6 | 5,977 |
| 39 | 0.02 | 1.2% | 5.3 | 8,321 |
| 40 | 0 | 1.1% | 5.2 | 473 |
| 41 | 0.08 | 1.0% | 5.0 | 4,954 |
| 42 | 0 | 0.9% | 4.9 | 4,675 |
| 44 | 0.02 | 0.7% | 4.9 | 5,017 |
| 45 | 0.05 | 0.6% | 4.8 | 6,391 |
| 46 | 0.02 | 0.6% | 4.6 | 6,005 |
| 47 | 0 | 0.5% | 4.6 | 6,238 |
| 48 | 0.02 | 0.5% | 4.5 | 8,453 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/writhing-mass-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Fear Potion](../potions/fear-potion.md) | 942 | 1.6% |
| [Regen Potion](../potions/regen-potion.md) | 889 | 1.5% |
| [Explosive Potion](../potions/explosive-potion.md) | 886 | 1.5% |
| [Poison Potion](../potions/poison-potion.md) | 728 | 1.2% |
| [Fire Potion](../potions/fire-potion.md) | 657 | 1.1% |
| [Attack Potion](../potions/attack-potion.md) | 592 | 1.0% |
| [Flex Potion](../potions/flex-potion.md) | 565 | 1.0% |
| [Strength Potion](../potions/strength-potion.md) | 535 | 0.9% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/writhing-mass-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -1.45 ±0.16 | (-0.013 ±0.048) | 2,296 |
| [Face Of Cleric](../relics/face-of-cleric.md) | -0.82 ±0.41 | (-0.016 ±0.123) | 404 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -0.39 ±0.12 | +0.057 ±0.056 | 4,524 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -0.38 ±0.17 | (-0.025 ±0.063) | 2,414 |
| [Runic Pyramid](../relics/runic-pyramid.md) | -0.36 ±0.08 | (-0.023 ±0.027) | 13k |
| [Coffee Dripper](../relics/coffee-dripper.md) | -0.36 ±0.08 | (-0.021 ±0.034) | 13k |
| [Tough Bandages](../relics/tough-bandages.md) | -0.31 ±0.14 | (+0.020 ±0.040) | 3,212 |
| [Gambling Chip](../relics/gambling-chip.md) | -0.28 ±0.17 | (-0.022 ±0.058) | 2,493 |

</details>

**More HP lost with it**

![More HP lost with it](charts/writhing-mass-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Necronomicon](../relics/necronomicon.md) | +1.07 ±0.37 | (+0.119 ±0.179) | 599 |
| [Runic Dome](../relics/runic-dome.md) | +0.90 ±0.11 | (+0.010 ±0.052) | 7,018 |
| [Lee's Waffle](../relics/lee-s-waffle.md) | +0.60 ±0.30 | (-0.036 ±0.128) | 851 |
| [Dream Catcher](../relics/dream-catcher.md) | +0.38 ±0.15 | +0.080 ±0.066 | 3,538 |
| [Regal Pillow](../relics/regal-pillow.md) | +0.37 ±0.17 | +0.106 ±0.089 | 2,930 |
| [Omamori](../relics/omamori.md) | +0.35 ±0.16 | (-0.008 ±0.073) | 3,006 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +0.33 ±0.29 | (+0.042 ±0.149) | 992 |
| [Blood Vial](../relics/blood-vial.md) | +0.32 ±0.11 | (-0.028 ±0.043) | 5,431 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/writhing-mass-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -6.54 ±0.30 | (-0.080 ±0.190) | 800 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -0.79 ±0.59 | (-0.014 ±0.163) | 205 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -0.20 ±0.12 | (-0.030 ±0.048) | 4,789 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -0.20 ±0.12 | (+0.002 ±0.039) | 4,606 |
| [Block Potion](../potions/block-potion.md) | -0.19 ±0.14 | (-0.021 ±0.047) | 3,769 |
| [Swift Potion](../potions/swift-potion.md) | -0.19 ±0.11 | (+0.009 ±0.043) | 5,855 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -0.18 ±0.13 | (-0.010 ±0.031) | 3,921 |
| [Colorless Potion](../potions/colorless-potion.md) | -0.16 ±0.14 | (+0.035 ±0.046) | 3,761 |

</details>

**More HP lost with it**

![More HP lost with it](charts/writhing-mass-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Liquid Bronze](../potions/liquid-bronze.md) | +0.31 ±0.27 | (+0.069 ±0.106) | 1,027 |
| [Poison Potion](../potions/poison-potion.md) | +0.24 ±0.20 | (+0.008 ±0.090) | 1,915 |

</details>
