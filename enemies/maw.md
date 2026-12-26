# Maw

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/maw.html)** · hover for exact numbers, sortable tables

**Tier D** · Act 3 hallway fight. Ranked 49 of 68 overall, 7 of 10 among Act 3 hallway fights.

## The short answer

- **It kills 0.11 per 100 fights** at equal HP (0.05 as actually fought, 27 deaths in 59k fights).
- **It takes 0.4% of max HP** on average, over 4.6 turns. The AI drinks 0.21 potions per fight (17% of fights use one or more).
- **HP going in:** under 35% HP it kills 4.15 per 100; at 85%+ it kills <0.01.
- **Goes with less HP lost (relics):** [Bird-Faced Urn](../relics/bird-faced-urn.md), [Face Of Cleric](../relics/face-of-cleric.md), [Toy Ornithopter](../relics/toy-ornithopter.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Distilled Chaos](../potions/distilled-chaos.md), [Fairy in a Bottle](../potions/fairy-in-a-bottle.md).

## HP going in

![HP going in](charts/maw-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 4.15 | 1.8% | 0.31 | 506 |
| 35-59% | 0.12 | 1.5% | 0.25 | 1,621 |
| 60-84% | 0.02 | 0.8% | 0.22 | 11k |
| 85%+ | <0.01 | 0.3% | 0.21 | 47k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/maw-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 37 | 0.07 | 0.9% | 5.4 | 2,681 |
| 38 | 0.07 | 0.8% | 5.1 | 5,991 |
| 39 | 0.06 | 0.7% | 4.9 | 8,242 |
| 40 | 0.21 | 0.4% | 4.7 | 477 |
| 41 | 0.12 | 0.4% | 4.6 | 5,038 |
| 42 | 0 | 0.4% | 4.5 | 4,779 |
| 44 | 0 | 0.4% | 4.6 | 5,070 |
| 45 | 0.03 | 0.3% | 4.5 | 6,463 |
| 46 | 0.05 | 0.3% | 4.4 | 6,258 |
| 47 | 0.05 | 0.2% | 4.3 | 6,339 |
| 48 | 0.01 | 0.2% | 4.3 | 8,066 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/maw-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Fear Potion](../potions/fear-potion.md) | 962 | 1.6% |
| [Regen Potion](../potions/regen-potion.md) | 937 | 1.6% |
| [Poison Potion](../potions/poison-potion.md) | 840 | 1.4% |
| [Explosive Potion](../potions/explosive-potion.md) | 820 | 1.4% |
| [Fire Potion](../potions/fire-potion.md) | 721 | 1.2% |
| [Attack Potion](../potions/attack-potion.md) | 684 | 1.2% |
| [Weak Potion](../potions/weak-potion.md) | 595 | 1.0% |
| [Strength Potion](../potions/strength-potion.md) | 557 | 0.9% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/maw-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -1.31 ±0.13 | (+0.030 ±0.051) | 2,317 |
| [Face Of Cleric](../relics/face-of-cleric.md) | -1.11 ±0.36 | (-0.036 ±0.188) | 389 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -0.71 ±0.10 | (-0.007 ±0.065) | 4,535 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -0.27 ±0.14 | (-0.039 ±0.079) | 2,398 |
| [Runic Pyramid](../relics/runic-pyramid.md) | -0.25 ±0.07 | (-0.013 ±0.032) | 13k |
| [Pandora's Box](../relics/pandora-s-box.md) | -0.20 ±0.06 | (-0.026 ±0.033) | 16k |
| [Peace Pipe](../relics/peace-pipe.md) | -0.18 ±0.16 | (-0.057 ±0.096) | 2,228 |
| [Horn Cleat](../relics/horn-cleat.md) | -0.17 ±0.10 | (+0.008 ±0.055) | 4,782 |

</details>

**More HP lost with it**

![More HP lost with it](charts/maw-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Necronomicon](../relics/necronomicon.md) | +0.78 ±0.32 | (+0.097 ±0.227) | 565 |
| [Cursed Key](../relics/cursed-key.md) | +0.34 ±0.11 | (+0.029 ±0.072) | 4,581 |
| [Calling Bell](../relics/calling-bell.md) | +0.28 ±0.20 | (+0.104 ±0.155) | 1,469 |
| [Slaver's Collar](../relics/slaver-s-collar.md) | +0.28 ±0.08 | (+0.050 ±0.053) | 7,700 |
| [Dream Catcher](../relics/dream-catcher.md) | +0.28 ±0.13 | (+0.023 ±0.099) | 3,398 |
| [Ninja Scroll](../relics/ninja-scroll.md) | +0.25 ±0.13 | (-0.009 ±0.070) | 3,159 |
| [Molten Egg](../relics/molten-egg.md) | +0.24 ±0.12 | (-0.008 ±0.061) | 3,754 |
| [Girya](../relics/girya.md) | +0.24 ±0.19 | (+0.062 ±0.126) | 1,523 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/maw-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -6.44 ±0.25 | (+0.043 ±0.183) | 830 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -0.12 ±0.10 | (-0.010 ±0.052) | 4,588 |
| [Fairy in a Bottle](../potions/fairy-in-a-bottle.md) | -0.11 ±0.08 | (-0.044 ±0.046) | 9,685 |

</details>

**More HP lost with it**

![More HP lost with it](charts/maw-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Cunning Potion](../potions/cunning-potion.md) | +0.23 ±0.20 | +0.163 ±0.155 | 1,232 |
| [Attack Potion](../potions/attack-potion.md) | +0.17 ±0.15 | (+0.019 ±0.070) | 2,214 |
| [Essence of Steel](../potions/essence-of-steel.md) | +0.17 ±0.16 | (+0.016 ±0.091) | 1,809 |
| [Power Potion](../potions/power-potion.md) | +0.12 ±0.10 | (-0.031 ±0.048) | 5,061 |

</details>
