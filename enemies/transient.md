# Transient

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/transient.html)** · hover for exact numbers, sortable tables

**Tier C** · Act 3 hallway fight. Ranked 32 of 68 overall, 2 of 10 among Act 3 hallway fights.

## The short answer

- **It kills 0.27 per 100 fights** at equal HP (0.10 as actually fought, 62 deaths in 59k fights).
- **It takes 1.0% of max HP** on average, over 6.0 turns. The AI drinks 0.24 potions per fight (19% of fights use one or more).
- **HP going in:** under 35% HP it kills 4.60 per 100; at 85%+ it kills 0.01.
- **Goes with less HP lost (relics):** [Bird-Faced Urn](../relics/bird-faced-urn.md), [Face Of Cleric](../relics/face-of-cleric.md), [Fossilized Helix](../relics/fossilized-helix.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Distilled Chaos](../potions/distilled-chaos.md).

## HP going in

![HP going in](charts/transient-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 4.60 | 2.4% | 0.39 | 500 |
| 35-59% | 1.51 | 3.5% | 0.33 | 1,524 |
| 60-84% | 0.12 | 1.7% | 0.25 | 10k |
| 85%+ | 0.01 | 0.8% | 0.23 | 47k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/transient-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 37 | 0.21 | 2.1% | 6.0 | 2,836 |
| 38 | 0.17 | 1.6% | 6.0 | 5,894 |
| 39 | 0.10 | 1.3% | 6.0 | 8,231 |
| 40 | 0.44 | 1.0% | 6.0 | 456 |
| 41 | 0.06 | 0.9% | 6.0 | 4,957 |
| 42 | 0.17 | 1.1% | 6.0 | 4,775 |
| 44 | 0.08 | 0.9% | 6.0 | 5,083 |
| 45 | 0.05 | 0.9% | 6.0 | 6,441 |
| 46 | 0.11 | 0.7% | 6.0 | 6,228 |
| 47 | 0.06 | 0.6% | 6.0 | 6,207 |
| 48 | 0.09 | 0.7% | 6.0 | 8,127 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/transient-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | 944 | 1.6% |
| [Poison Potion](../potions/poison-potion.md) | 881 | 1.5% |
| [Fear Potion](../potions/fear-potion.md) | 869 | 1.5% |
| [Explosive Potion](../potions/explosive-potion.md) | 815 | 1.4% |
| [Fire Potion](../potions/fire-potion.md) | 677 | 1.1% |
| [Attack Potion](../potions/attack-potion.md) | 640 | 1.1% |
| [Flex Potion](../potions/flex-potion.md) | 602 | 1.0% |
| [Weak Potion](../potions/weak-potion.md) | 599 | 1.0% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/transient-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -1.43 ±0.22 | (-0.013 ±0.099) | 2,308 |
| [Face Of Cleric](../relics/face-of-cleric.md) | -1.03 ±0.53 | (-0.067 ±0.253) | 408 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -0.71 ±0.23 | (-0.114 ±0.133) | 2,359 |
| [Coffee Dripper](../relics/coffee-dripper.md) | -0.45 ±0.11 | -0.067 ±0.064 | 13k |
| [Gambling Chip](../relics/gambling-chip.md) | -0.44 ±0.22 | (+0.074 ±0.090) | 2,504 |
| [Pandora's Box](../relics/pandora-s-box.md) | -0.42 ±0.10 | (-0.017 ±0.052) | 16k |
| [Mark of the Bloom](../relics/mark-of-the-bloom.md) | -0.40 ±0.13 | -0.069 ±0.063 | 8,312 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -0.39 ±0.17 | (-0.047 ±0.090) | 4,471 |

</details>

**More HP lost with it**

![More HP lost with it](charts/transient-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Calling Bell](../relics/calling-bell.md) | +1.20 ±0.32 | (+0.159 ±0.231) | 1,420 |
| [Ring of the Serpent](../relics/ring-of-the-serpent.md) | +1.13 ±0.44 | +0.388 ±0.298 | 725 |
| [Gremlin Visage](../relics/gremlin-visage.md) | +0.90 ±0.66 | (-0.227 ±0.503) | 314 |
| [Slaver's Collar](../relics/slaver-s-collar.md) | +0.83 ±0.14 | (+0.051 ±0.081) | 7,685 |
| [Cursed Key](../relics/cursed-key.md) | +0.75 ±0.18 | (+0.092 ±0.110) | 4,559 |
| [Nilry's Codex](../relics/nilry-s-codex.md) | +0.72 ±0.46 | (+0.001 ±0.286) | 686 |
| [Sacred Bark](../relics/sacred-bark.md) | +0.65 ±0.49 | (-0.112 ±0.398) | 604 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +0.62 ±0.39 | (+0.106 ±0.283) | 966 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/transient-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -5.94 ±0.40 | (-0.060 ±0.292) | 804 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -0.95 ±0.73 | (-0.112 ±0.440) | 222 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -0.52 ±0.16 | (+0.002 ±0.077) | 4,630 |
| [Attack Potion](../potions/attack-potion.md) | -0.50 ±0.24 | (-0.114 ±0.140) | 2,194 |
| [Fire Potion](../potions/fire-potion.md) | -0.48 ±0.22 | (-0.052 ±0.120) | 2,504 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -0.47 ±0.16 | -0.089 ±0.083 | 4,758 |
| [Cunning Potion](../potions/cunning-potion.md) | -0.40 ±0.32 | (+0.014 ±0.206) | 1,287 |
| [Block Potion](../potions/block-potion.md) | -0.36 ±0.19 | (+0.016 ±0.103) | 3,618 |

</details>

**More HP lost with it**

![More HP lost with it](charts/transient-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Liquid Bronze](../potions/liquid-bronze.md) | +0.51 ±0.34 | (+0.139 ±0.227) | 1,060 |
| [Weak Potion](../potions/weak-potion.md) | +0.28 ±0.24 | (-0.021 ±0.141) | 2,181 |
| [Ancient Potion](../potions/ancient-potion.md) | +0.18 ±0.17 | +0.166 ±0.088 | 4,628 |

</details>
