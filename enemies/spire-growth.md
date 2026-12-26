# Spire Growth

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/spire-growth.html)** · hover for exact numbers, sortable tables

**Tier D** · Act 3 hallway fight. Ranked 42 of 68 overall, 4 of 10 among Act 3 hallway fights.

## The short answer

- **It kills 0.18 per 100 fights** at equal HP (0.07 as actually fought, 41 deaths in 59k fights).
- **It takes 0.7% of max HP** on average, over 3.4 turns. The AI drinks 0.21 potions per fight (17% of fights use one or more).
- **HP going in:** under 35% HP it kills 5.73 per 100; at 85%+ it kills <0.01.
- **Goes with less HP lost (relics):** [Bird-Faced Urn](../relics/bird-faced-urn.md), [Face Of Cleric](../relics/face-of-cleric.md), [Toy Ornithopter](../relics/toy-ornithopter.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Distilled Chaos](../potions/distilled-chaos.md).

## HP going in

![HP going in](charts/spire-growth-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 5.73 | 2.2% | 0.32 | 489 |
| 35-59% | 0.51 | 2.6% | 0.26 | 1,567 |
| 60-84% | 0.03 | 1.4% | 0.22 | 10k |
| 85%+ | <0.01 | 0.5% | 0.21 | 47k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/spire-growth-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 37 | 0.07 | 1.7% | 4.0 | 2,718 |
| 38 | 0.05 | 1.2% | 3.8 | 5,881 |
| 39 | 0.05 | 1.1% | 3.6 | 8,294 |
| 40 | 0.22 | 0.8% | 3.4 | 453 |
| 41 | 0.16 | 0.8% | 3.4 | 4,915 |
| 42 | 0.10 | 0.6% | 3.3 | 4,897 |
| 44 | 0.06 | 0.7% | 3.4 | 5,019 |
| 45 | 0.09 | 0.4% | 3.2 | 6,345 |
| 46 | 0.05 | 0.4% | 3.3 | 6,258 |
| 47 | 0.03 | 0.4% | 3.2 | 6,193 |
| 48 | 0.05 | 0.3% | 3.1 | 8,203 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/spire-growth-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Fear Potion](../potions/fear-potion.md) | 923 | 1.6% |
| [Regen Potion](../potions/regen-potion.md) | 823 | 1.4% |
| [Poison Potion](../potions/poison-potion.md) | 806 | 1.4% |
| [Explosive Potion](../potions/explosive-potion.md) | 797 | 1.3% |
| [Attack Potion](../potions/attack-potion.md) | 694 | 1.2% |
| [Fire Potion](../potions/fire-potion.md) | 646 | 1.1% |
| [Strength Potion](../potions/strength-potion.md) | 592 | 1.0% |
| [Flex Potion](../potions/flex-potion.md) | 589 | 1.0% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/spire-growth-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -1.16 ±0.16 | (+0.088 ±0.093) | 2,260 |
| [Face Of Cleric](../relics/face-of-cleric.md) | -0.79 ±0.44 | (-0.045 ±0.210) | 393 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -0.48 ±0.13 | (+0.022 ±0.078) | 4,529 |
| [Clockwork Souvenir](../relics/clockwork-souvenir.md) | -0.48 ±0.29 | (-0.129 ±0.223) | 898 |
| [Runic Pyramid](../relics/runic-pyramid.md) | -0.44 ±0.08 | (-0.029 ±0.043) | 13k |
| [Horn Cleat](../relics/horn-cleat.md) | -0.32 ±0.13 | (-0.038 ±0.068) | 4,775 |
| [Gambling Chip](../relics/gambling-chip.md) | -0.32 ±0.17 | (-0.012 ±0.087) | 2,505 |
| [Tough Bandages](../relics/tough-bandages.md) | -0.26 ±0.15 | (-0.037 ±0.067) | 3,207 |

</details>

**More HP lost with it**

![More HP lost with it](charts/spire-growth-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Busted Crown](../relics/busted-crown.md) | +1.00 ±0.59 | (-0.191 ±0.491) | 272 |
| [Calling Bell](../relics/calling-bell.md) | +0.86 ±0.25 | (+0.084 ±0.177) | 1,478 |
| [Lee's Waffle](../relics/lee-s-waffle.md) | +0.59 ±0.32 | (-0.003 ±0.231) | 846 |
| [Nilry's Codex](../relics/nilry-s-codex.md) | +0.58 ±0.35 | (-0.022 ±0.289) | 703 |
| [Enchiridion](../relics/enchiridion.md) | +0.57 ±0.35 | (-0.036 ±0.146) | 662 |
| [Sacred Bark](../relics/sacred-bark.md) | +0.56 ±0.37 | (+0.183 ±0.297) | 607 |
| [Fusion Hammer](../relics/fusion-hammer.md) | +0.51 ±0.14 | (-0.088 ±0.095) | 4,390 |
| [Slaver's Collar](../relics/slaver-s-collar.md) | +0.50 ±0.11 | (+0.021 ±0.071) | 7,732 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/spire-growth-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -5.97 ±0.32 | (+0.039 ±0.206) | 764 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -0.68 ±0.63 | (-0.038 ±0.280) | 186 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -0.22 ±0.13 | (-0.038 ±0.057) | 4,656 |
| [Block Potion](../potions/block-potion.md) | -0.21 ±0.14 | (+0.008 ±0.072) | 3,694 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -0.17 ±0.13 | (-0.045 ±0.061) | 4,781 |
| [Ancient Potion](../potions/ancient-potion.md) | -0.16 ±0.13 | (-0.045 ±0.074) | 4,555 |
| [Swift Potion](../potions/swift-potion.md) | -0.14 ±0.12 | (-0.003 ±0.061) | 5,901 |

</details>
