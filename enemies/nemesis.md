# Nemesis

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/nemesis.html)** · hover for exact numbers, sortable tables

**Tier B** · Act 3 elite. Ranked 20 of 68 overall, 2 of 3 among Act 3 elites.

## The short answer

- **It kills 0.75 per 100 fights** at equal HP (0.38 as actually fought, 381 deaths in 101k fights).
- **It takes 2.0% of max HP** on average, over 4.7 turns. The AI drinks 0.44 potions per fight (34% of fights use one or more).
- **HP going in:** under 35% HP it kills 11.35 per 100; at 85%+ it kills 0.17.
- **Goes with less HP lost (relics):** [Runic Pyramid](../relics/runic-pyramid.md), [Bird-Faced Urn](../relics/bird-faced-urn.md), [Medical Kit](../relics/medical-kit.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Ghost in a Jar](../potions/ghost-in-a-jar.md).

## HP going in

![HP going in](charts/nemesis-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 11.35 | 4.3% | 0.62 | 705 |
| 35-59% | 2.94 | 5.5% | 0.60 | 2,721 |
| 60-84% | 0.48 | 3.0% | 0.49 | 19k |
| 85%+ | 0.17 | 1.7% | 0.42 | 79k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/nemesis-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 40 | 0.64 | 3.2% | 5.1 | 23k |
| 41 | 0.54 | 3.0% | 5.0 | 11k |
| 42 | 0.36 | 2.2% | 4.8 | 14k |
| 44 | 0.44 | 1.7% | 4.6 | 13k |
| 45 | 0.18 | 1.3% | 4.5 | 8,717 |
| 46 | 0.23 | 1.1% | 4.4 | 9,407 |
| 47 | 0.12 | 1.0% | 4.3 | 9,542 |
| 48 | 0.12 | 0.8% | 4.1 | 12k |

</details>

## What the AI drinks here

![What the AI drinks here](charts/nemesis-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | 2,609 | 2.6% |
| [Swift Potion](../potions/swift-potion.md) | 2,470 | 2.4% |
| [Gambler's Brew](../potions/gambler-s-brew.md) | 2,137 | 2.1% |
| [Fire Potion](../potions/fire-potion.md) | 2,059 | 2.0% |
| [Power Potion](../potions/power-potion.md) | 2,012 | 2.0% |
| [Explosive Potion](../potions/explosive-potion.md) | 2,002 | 2.0% |
| [Fear Potion](../potions/fear-potion.md) | 1,838 | 1.8% |
| [Attack Potion](../potions/attack-potion.md) | 1,836 | 1.8% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/nemesis-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Runic Pyramid](../relics/runic-pyramid.md) | -1.32 ±0.13 | -0.318 ±0.086 | 21k |
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -1.23 ±0.26 | (+0.073 ±0.158) | 3,918 |
| [Medical Kit](../relics/medical-kit.md) | -1.07 ±0.53 | (-0.100 ±0.383) | 1,007 |
| [Face Of Cleric](../relics/face-of-cleric.md) | -1.06 ±0.64 | (-0.120 ±0.392) | 685 |
| [Mark of the Bloom](../relics/mark-of-the-bloom.md) | -1.01 ±0.15 | -0.221 ±0.093 | 15k |
| [Dead Branch](../relics/dead-branch.md) | -1.01 ±0.31 | -0.208 ±0.192 | 2,912 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -0.97 ±0.20 | (+0.008 ±0.129) | 7,724 |
| [Mutagenic Strength](../relics/mutagenic-strength.md) | -0.80 ±0.43 | (-0.210 ±0.307) | 1,442 |

</details>

**More HP lost with it**

![More HP lost with it](charts/nemesis-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Ring of the Serpent](../relics/ring-of-the-serpent.md) | +1.79 ±0.49 | +0.787 ±0.406 | 1,325 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +1.24 ±0.38 | +0.350 ±0.293 | 2,168 |
| [Regal Pillow](../relics/regal-pillow.md) | +1.17 ±0.25 | +0.224 ±0.187 | 5,137 |
| [Runic Dome](../relics/runic-dome.md) | +1.08 ±0.16 | +0.353 ±0.116 | 12k |
| [Busted Crown](../relics/busted-crown.md) | +1.00 ±0.75 | (-0.274 ±0.718) | 562 |
| [Necronomicon](../relics/necronomicon.md) | +0.98 ±0.54 | (+0.037 ±0.415) | 1,109 |
| [Fusion Hammer](../relics/fusion-hammer.md) | +0.98 ±0.20 | (+0.042 ±0.142) | 7,587 |
| [Sozu](../relics/sozu.md) | +0.95 ±0.29 | +0.409 ±0.219 | 3,513 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/nemesis-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -5.94 ±0.47 | (-0.086 ±0.331) | 1,335 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -1.83 ±0.89 | (-0.371 ±0.632) | 356 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -0.94 ±0.21 | -0.223 ±0.136 | 6,881 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -0.90 ±0.19 | (-0.117 ±0.122) | 8,110 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -0.89 ±0.19 | -0.177 ±0.123 | 8,723 |
| [Liquid Memories](../potions/liquid-memories.md) | -0.61 ±0.20 | (-0.107 ±0.136) | 7,193 |
| [Swift Potion](../potions/swift-potion.md) | -0.61 ±0.17 | (-0.083 ±0.117) | 11k |
| [Power Potion](../potions/power-potion.md) | -0.50 ±0.18 | -0.133 ±0.121 | 9,194 |

</details>

**More HP lost with it**

![More HP lost with it](charts/nemesis-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Liquid Bronze](../potions/liquid-bronze.md) | +1.08 ±0.40 | (-0.195 ±0.298) | 1,794 |
| [Explosive Potion](../potions/explosive-potion.md) | +0.62 ±0.34 | (+0.073 ±0.250) | 2,532 |
| [Poison Potion](../potions/poison-potion.md) | +0.46 ±0.31 | (+0.156 ±0.231) | 3,022 |
| [Attack Potion](../potions/attack-potion.md) | +0.33 ±0.27 | (+0.018 ±0.196) | 3,958 |
| [Fairy in a Bottle](../potions/fairy-in-a-bottle.md) | +0.32 ±0.15 | -0.258 ±0.106 | 17k |

</details>
