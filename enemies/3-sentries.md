# 3 Sentries

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/3-sentries.html)** · hover for exact numbers, sortable tables

**Tier B** · Act 1 elite. Ranked 25 of 68 overall, 3 of 3 among Act 1 elites.

## The short answer

- **It kills 0.56 per 100 fights** at equal HP (0.53 as actually fought, 356 deaths in 67k fights).
- **It takes 17.1% of max HP** on average, over 8.3 turns. The AI drinks 0.86 potions per fight (70% of fights use one or more).
- **HP going in:** under 35% HP it kills 12.29 per 100; at 85%+ it kills 0.17.
- **Goes with less HP lost (relics):** [Dead Branch](../relics/dead-branch.md), [Thread and Needle](../relics/thread-and-needle.md), [Neow's Lament](../relics/neow-s-lament.md).
- **Goes with less HP lost (potions):** [Smoke Bomb](../potions/smoke-bomb.md), [Regen Potion](../potions/regen-potion.md), [Entropic Brew](../potions/entropic-brew.md).

## HP going in

![HP going in](charts/3-sentries-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 12.29 | 10.5% | 0.93 | 968 |
| 35-59% | 1.44 | 14.0% | 0.79 | 8,151 |
| 60-84% | 0.24 | 16.4% | 0.86 | 33k |
| 85%+ | 0.17 | 19.3% | 0.88 | 25k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/3-sentries-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 6 | 0.87 | 19.9% | 7.9 | 6,239 |
| 7 | 0.45 | 22.8% | 8.7 | 12k |
| 8 | 0.95 | 20.7% | 8.5 | 4,611 |
| 10 | 0.70 | 18.0% | 8.5 | 9,308 |
| 11 | 0.45 | 16.9% | 8.4 | 7,504 |
| 12 | 0.53 | 14.7% | 8.2 | 8,348 |
| 13 | 0.36 | 13.3% | 8.0 | 8,571 |
| 14 | 0.30 | 11.9% | 7.9 | 11k |

</details>

## What the AI drinks here

![What the AI drinks here](charts/3-sentries-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Fire Potion](../potions/fire-potion.md) | 4,491 | 6.7% |
| [Flex Potion](../potions/flex-potion.md) | 4,422 | 6.6% |
| [Attack Potion](../potions/attack-potion.md) | 4,354 | 6.5% |
| [Power Potion](../potions/power-potion.md) | 3,299 | 4.9% |
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | 3,291 | 4.9% |
| [Colorless Potion](../potions/colorless-potion.md) | 2,950 | 4.4% |
| [Explosive Potion](../potions/explosive-potion.md) | 2,879 | 4.3% |
| [Strength Potion](../potions/strength-potion.md) | 2,605 | 3.9% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/3-sentries-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Dead Branch](../relics/dead-branch.md) | -8.84 ±1.21 | (-0.507 ±0.550) | 625 |
| [Thread and Needle](../relics/thread-and-needle.md) | -7.60 ±1.39 | (-0.146 ±0.530) | 487 |
| [Neow's Lament](../relics/neow-s-lament.md) | -7.51 ±0.49 | (-0.138 ±0.201) | 4,687 |
| [Preserved Insect](../relics/preserved-insect.md) | -6.36 ±0.75 | (-0.221 ±0.386) | 1,632 |
| [Pocketwatch](../relics/pocketwatch.md) | -5.49 ±1.27 | (-0.053 ±0.526) | 568 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -5.36 ±0.90 | -0.424 ±0.408 | 1,158 |
| [Horn Cleat](../relics/horn-cleat.md) | -5.08 ±0.95 | (-0.307 ±0.394) | 1,008 |
| [Ninja Scroll](../relics/ninja-scroll.md) | -4.87 ±0.92 | -0.440 ±0.431 | 1,078 |

</details>

**More HP lost with it**

![More HP lost with it](charts/3-sentries-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Darkstone Periapt](../relics/darkstone-periapt.md) | +3.58 ±1.01 | (-0.107 ±0.483) | 895 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +3.28 ±1.48 | +2.278 ±0.846 | 398 |
| [Unceasing Top](../relics/unceasing-top.md) | +3.24 ±1.51 | +1.134 ±0.603 | 397 |
| [Bottled Flame](../relics/bottled-flame.md) | +3.19 ±2.14 | (-0.340 ±1.281) | 191 |
| [Blue Candle](../relics/blue-candle.md) | +2.96 ±1.01 | (+0.318 ±0.494) | 899 |
| [Omamori](../relics/omamori.md) | +2.79 ±0.90 | +0.771 ±0.422 | 1,109 |
| [N'loth's Hungry Face](../relics/n-loth-s-hungry-face.md) | +2.71 ±2.50 | (+0.154 ±1.154) | 150 |
| [Ginger](../relics/ginger.md) | +2.68 ±1.39 | +1.322 ±0.585 | 465 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/3-sentries-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Smoke Bomb](../potions/smoke-bomb.md) | -17.55 ±1.47 | (-0.635 ±0.752) | 427 |
| [Regen Potion](../potions/regen-potion.md) | -13.43 ±0.80 | (-0.117 ±0.453) | 1,450 |
| [Entropic Brew](../potions/entropic-brew.md) | -6.24 ±2.01 | (-0.750 ±1.146) | 216 |
| [Essence of Steel](../potions/essence-of-steel.md) | -5.05 ±0.72 | (-0.267 ±0.315) | 1,865 |
| [Attack Potion](../potions/attack-potion.md) | -4.18 ±0.43 | -0.345 ±0.212 | 5,505 |
| [Power Potion](../potions/power-potion.md) | -3.90 ±0.50 | -0.294 ±0.224 | 3,897 |
| [Fire Potion](../potions/fire-potion.md) | -3.90 ±0.41 | -0.410 ±0.195 | 5,898 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -3.43 ±0.57 | (-0.189 ±0.270) | 2,963 |

</details>

**More HP lost with it**

![More HP lost with it](charts/3-sentries-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Liquid Bronze](../potions/liquid-bronze.md) | +4.50 ±0.77 | (-0.044 ±0.334) | 1,632 |
| [Fairy in a Bottle](../potions/fairy-in-a-bottle.md) | +4.07 ±0.57 | -0.893 ±0.352 | 2,800 |
| [Weak Potion](../potions/weak-potion.md) | +3.93 ±0.73 | +0.415 ±0.305 | 1,806 |
| [Ancient Potion](../potions/ancient-potion.md) | +3.74 ±0.73 | +0.595 ±0.295 | 1,830 |
| [Cultist Potion](../potions/cultist-potion.md) | +3.58 ±0.76 | (+0.019 ±0.332) | 1,662 |
| [Fear Potion](../potions/fear-potion.md) | +2.71 ±0.46 | (+0.018 ±0.220) | 4,640 |
| [Poison Potion](../potions/poison-potion.md) | +2.28 ±0.50 | (+0.004 ±0.222) | 3,940 |
| [Speed Potion](../potions/speed-potion.md) | +0.95 ±0.67 | (+0.198 ±0.309) | 2,113 |

</details>
