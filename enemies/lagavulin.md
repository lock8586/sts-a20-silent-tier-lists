# Lagavulin

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/lagavulin.html)** · hover for exact numbers, sortable tables

**Tier B** · Act 1 elite. Ranked 18 of 68 overall, 2 of 3 among Act 1 elites.

## The short answer

- **It kills 0.83 per 100 fights** at equal HP (0.79 as actually fought, 530 deaths in 67k fights).
- **It takes 13.1% of max HP** on average, over 6.7 turns. The AI drinks 0.79 potions per fight (63% of fights use one or more).
- **HP going in:** under 35% HP it kills 9.17 per 100; at 85%+ it kills 0.64.
- **Goes with less HP lost (relics):** [Toy Ornithopter](../relics/toy-ornithopter.md), [Neow's Lament](../relics/neow-s-lament.md), [Ice Cream](../relics/ice-cream.md).
- **Goes with less HP lost (potions):** [Smoke Bomb](../potions/smoke-bomb.md), [Regen Potion](../potions/regen-potion.md), [Entropic Brew](../potions/entropic-brew.md).

## HP going in

![HP going in](charts/lagavulin-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 9.17 | 8.2% | 0.75 | 1,102 |
| 35-59% | 1.20 | 9.8% | 0.63 | 8,576 |
| 60-84% | 0.52 | 12.5% | 0.79 | 33k |
| 85%+ | 0.64 | 15.5% | 0.86 | 24k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/lagavulin-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 6 | 1.88 | 19.5% | 6.3 | 6,173 |
| 7 | 1.29 | 19.7% | 6.9 | 11k |
| 8 | 1.27 | 17.2% | 6.8 | 4,707 |
| 10 | 1.00 | 14.2% | 6.9 | 9,329 |
| 11 | 0.44 | 11.8% | 6.8 | 7,578 |
| 12 | 0.46 | 10.1% | 6.8 | 8,202 |
| 13 | 0.25 | 8.2% | 6.6 | 8,488 |
| 14 | 0.20 | 7.0% | 6.5 | 11k |

</details>

## What the AI drinks here

![What the AI drinks here](charts/lagavulin-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | 3,928 | 5.9% |
| [Power Potion](../potions/power-potion.md) | 3,338 | 5.0% |
| [Fear Potion](../potions/fear-potion.md) | 3,226 | 4.8% |
| [Strength Potion](../potions/strength-potion.md) | 2,865 | 4.3% |
| [Attack Potion](../potions/attack-potion.md) | 2,705 | 4.0% |
| [Fire Potion](../potions/fire-potion.md) | 2,693 | 4.0% |
| [Flex Potion](../potions/flex-potion.md) | 2,657 | 4.0% |
| [Colorless Potion](../potions/colorless-potion.md) | 2,487 | 3.7% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/lagavulin-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -6.22 ±0.88 | (-0.113 ±0.431) | 1,242 |
| [Neow's Lament](../relics/neow-s-lament.md) | -5.47 ±0.51 | (-0.060 ±0.277) | 4,738 |
| [Ice Cream](../relics/ice-cream.md) | -5.24 ±1.44 | (-0.456 ±0.750) | 454 |
| [Dead Branch](../relics/dead-branch.md) | -4.98 ±1.26 | (-0.271 ±0.609) | 615 |
| [Pocketwatch](../relics/pocketwatch.md) | -4.50 ±1.32 | (-0.422 ±0.653) | 548 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -4.33 ±1.33 | (+0.080 ±0.599) | 535 |
| [Preserved Insect](../relics/preserved-insect.md) | -4.25 ±0.74 | (-0.251 ±0.373) | 1,688 |
| [Kunai](../relics/kunai.md) | -4.02 ±1.01 | (-0.349 ±0.430) | 948 |

</details>

**More HP lost with it**

![More HP lost with it](charts/lagavulin-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [The Specimen](../relics/the-specimen.md) | +5.00 ±2.48 | (+0.018 ±1.225) | 160 |
| [N'loth's Hungry Face](../relics/n-loth-s-hungry-face.md) | +4.56 ±2.47 | +2.315 ±1.510 | 153 |
| [Bottled Flame](../relics/bottled-flame.md) | +3.20 ±2.17 | +1.066 ±1.025 | 189 |
| [Ginger](../relics/ginger.md) | +3.03 ±1.44 | (+0.636 ±0.777) | 446 |
| [Girya](../relics/girya.md) | +2.98 ±1.50 | (+0.068 ±0.770) | 416 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +2.70 ±1.51 | +1.112 ±0.783 | 401 |
| [Calipers](../relics/calipers.md) | +2.59 ±1.53 | (-0.142 ±0.781) | 397 |
| [Turnip](../relics/turnip.md) | +2.59 ±1.47 | (+0.319 ±0.723) | 438 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/lagavulin-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Smoke Bomb](../potions/smoke-bomb.md) | -13.61 ±1.49 | -1.062 ±0.945 | 441 |
| [Regen Potion](../potions/regen-potion.md) | -13.40 ±0.86 | (+0.100 ±0.582) | 1,320 |
| [Entropic Brew](../potions/entropic-brew.md) | -7.27 ±2.14 | (-0.388 ±1.305) | 202 |
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | -4.59 ±0.42 | -0.760 ±0.245 | 6,129 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -4.28 ±0.58 | (-0.296 ±0.334) | 2,995 |
| [Cultist Potion](../potions/cultist-potion.md) | -3.80 ±0.73 | -0.664 ±0.386 | 1,868 |
| [Power Potion](../potions/power-potion.md) | -3.22 ±0.51 | -0.525 ±0.284 | 3,989 |
| [Block Potion](../potions/block-potion.md) | -3.02 ±0.57 | (-0.085 ±0.323) | 3,133 |

</details>

**More HP lost with it**

![More HP lost with it](charts/lagavulin-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Fairy in a Bottle](../potions/fairy-in-a-bottle.md) | +3.49 ±0.57 | -0.685 ±0.362 | 2,851 |
| [Liquid Bronze](../potions/liquid-bronze.md) | +3.41 ±0.78 | (+0.011 ±0.414) | 1,651 |
| [Explosive Potion](../potions/explosive-potion.md) | +2.14 ±0.56 | (-0.111 ±0.312) | 3,239 |
| [Weak Potion](../potions/weak-potion.md) | +0.87 ±0.73 | +0.559 ±0.390 | 1,893 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | +0.66 ±0.60 | (-0.303 ±0.333) | 2,835 |
| [Fire Potion](../potions/fire-potion.md) | +0.62 ±0.44 | -0.333 ±0.255 | 5,565 |
| [Energy Potion](../potions/energy-potion.md) | +0.61 ±0.57 | (+0.213 ±0.312) | 3,183 |

</details>
