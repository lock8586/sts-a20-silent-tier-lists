# Chosen

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/chosen.html)** · hover for exact numbers, sortable tables

**Tier C** · Act 2 hallway fight. Ranked 37 of 68 overall, 7 of 13 among Act 2 hallway fights.

## The short answer

- **It kills 0.20 per 100 fights** at equal HP (0.10 as actually fought, 56 deaths in 57k fights).
- **It takes 5.0% of max HP** on average, over 4.5 turns. The AI drinks 0.27 potions per fight (23% of fights use one or more).
- **HP going in:** under 35% HP it kills 5.54 per 100; at 85%+ it kills 0.02.
- **Goes with less HP lost (relics):** [Runic Pyramid](../relics/runic-pyramid.md), [Bird-Faced Urn](../relics/bird-faced-urn.md), [Dead Branch](../relics/dead-branch.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Ancient Potion](../potions/ancient-potion.md).

## HP going in

![HP going in](charts/chosen-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 5.54 | 4.7% | 0.24 | 343 |
| 35-59% | 0.61 | 6.4% | 0.20 | 2,603 |
| 60-84% | 0.08 | 5.8% | 0.24 | 20k |
| 85%+ | 0.02 | 4.5% | 0.29 | 35k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/chosen-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 18 | 0.03 | 5.8% | 4.5 | 29k |
| 19 | 0.16 | 4.8% | 4.4 | 9,612 |
| 20 | 0.09 | 4.4% | 4.4 | 8,956 |
| 21 | 0.29 | 4.1% | 4.4 | 5,495 |
| 22 | 0.24 | 3.8% | 4.4 | 2,892 |
| 23 | 0 | 2.3% | 4.6 | 80 |
| 24 | 0.13 | 3.4% | 4.4 | 741 |
| 25 | 0.28 | 2.9% | 4.1 | 351 |
| 27 | 0 | 1.3% | 3.8 | 190 |
| 28 | 0 | 1.2% | 3.6 | 161 |
| 29 | 0 | 1.4% | 3.8 | 98 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/chosen-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Fear Potion](../potions/fear-potion.md) | 1,092 | 1.9% |
| [Liquid Bronze](../potions/liquid-bronze.md) | 1,008 | 1.8% |
| [Weak Potion](../potions/weak-potion.md) | 940 | 1.6% |
| [Regen Potion](../potions/regen-potion.md) | 792 | 1.4% |
| [Ancient Potion](../potions/ancient-potion.md) | 754 | 1.3% |
| [Block Potion](../potions/block-potion.md) | 688 | 1.2% |
| [Swift Potion](../potions/swift-potion.md) | 664 | 1.2% |
| [Strength Potion](../potions/strength-potion.md) | 655 | 1.1% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/chosen-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Runic Pyramid](../relics/runic-pyramid.md) | -4.17 ±0.39 | -0.140 ±0.133 | 3,020 |
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -3.99 ±0.71 | (+0.054 ±0.183) | 820 |
| [Dead Branch](../relics/dead-branch.md) | -3.43 ±0.66 | (-0.059 ±0.159) | 922 |
| [Captain's Wheel](../relics/captain-s-wheel.md) | -3.41 ±0.71 | (-0.088 ±0.204) | 826 |
| [Clockwork Souvenir](../relics/clockwork-souvenir.md) | -2.99 ±1.42 | (-0.128 ±0.485) | 211 |
| [Pocketwatch](../relics/pocketwatch.md) | -2.96 ±0.67 | (-0.055 ±0.155) | 912 |
| [Gambling Chip](../relics/gambling-chip.md) | -2.92 ±0.67 | (-0.081 ±0.186) | 905 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -2.87 ±0.69 | (-0.082 ±0.192) | 870 |

</details>

**More HP lost with it**

![More HP lost with it](charts/chosen-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Cultist Headpiece](../relics/cultist-headpiece.md) | +2.57 ±1.53 | (+0.418 ±0.537) | 181 |
| [Slaver's Collar](../relics/slaver-s-collar.md) | +2.53 ±0.62 | (+0.221 ±0.269) | 1,165 |
| [Gremlin Visage](../relics/gremlin-visage.md) | +1.78 ±1.51 | +0.453 ±0.433 | 186 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +1.55 ±0.77 | (-0.001 ±0.270) | 738 |
| [Runic Dome](../relics/runic-dome.md) | +1.54 ±0.46 | (-0.063 ±0.169) | 2,167 |
| [Bottled Flame](../relics/bottled-flame.md) | +1.53 ±1.08 | (-0.180 ±0.431) | 372 |
| [Lee's Waffle](../relics/lee-s-waffle.md) | +1.45 ±1.19 | (-0.062 ±0.291) | 292 |
| [Calling Bell](../relics/calling-bell.md) | +1.44 ±0.94 | +0.558 ±0.419 | 502 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/chosen-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -8.74 ±0.68 | (-0.069 ±0.267) | 936 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -5.25 ±0.94 | (-0.139 ±0.303) | 464 |
| [Ancient Potion](../potions/ancient-potion.md) | -1.78 ±0.45 | (-0.090 ±0.128) | 2,139 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -1.72 ±0.59 | (-0.108 ±0.185) | 1,224 |
| [Block Potion](../potions/block-potion.md) | -1.65 ±0.43 | (-0.105 ±0.134) | 2,270 |
| [Fear Potion](../potions/fear-potion.md) | -1.43 ±0.46 | (-0.102 ±0.139) | 2,065 |
| [Fire Potion](../potions/fire-potion.md) | -1.35 ±0.37 | (-0.095 ±0.108) | 3,214 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -1.26 ±0.44 | (-0.068 ±0.142) | 2,196 |

</details>
