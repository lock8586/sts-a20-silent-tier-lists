# 3 Cultists

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/3-cultists.html)** · hover for exact numbers, sortable tables

**Tier C** · Act 2 hallway fight. Ranked 33 of 68 overall, 5 of 13 among Act 2 hallway fights.

## The short answer

- **It kills 0.26 per 100 fights** at equal HP (0.46 as actually fought, 257 deaths in 55k fights).
- **It takes 2.8% of max HP** on average, over 4.4 turns. The AI drinks 0.30 potions per fight (25% of fights use one or more).
- **HP going in:** under 35% HP it kills 6.72 per 100; at 85%+ it kills 0.04.
- **Goes with less HP lost (relics):** [Bird-Faced Urn](../relics/bird-faced-urn.md), [Toy Ornithopter](../relics/toy-ornithopter.md), [Face Of Cleric](../relics/face-of-cleric.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Gambler's Brew](../potions/gambler-s-brew.md).

## HP going in

![HP going in](charts/3-cultists-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 6.72 | 4.1% | 0.41 | 2,397 |
| 35-59% | 0.78 | 4.3% | 0.29 | 8,297 |
| 60-84% | 0.10 | 2.9% | 0.29 | 23k |
| 85%+ | 0.04 | 2.0% | 0.31 | 22k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/3-cultists-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 20 | 1.26 | 8.0% | 5.1 | 1,429 |
| 21 | 1.01 | 6.3% | 4.9 | 4,175 |
| 22 | 0.98 | 5.0% | 4.9 | 6,232 |
| 23 | 1.23 | 3.9% | 4.7 | 488 |
| 24 | 0.50 | 3.9% | 4.7 | 5,412 |
| 25 | 0.56 | 2.9% | 4.6 | 4,602 |
| 27 | 0.23 | 2.2% | 4.4 | 5,183 |
| 28 | 0.31 | 1.9% | 4.3 | 6,203 |
| 29 | 0.34 | 1.5% | 4.2 | 6,196 |
| 30 | 0.09 | 1.3% | 4.1 | 6,492 |
| 31 | 0.21 | 1.1% | 4.1 | 8,996 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/3-cultists-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | 1,057 | 1.9% |
| [Explosive Potion](../potions/explosive-potion.md) | 849 | 1.5% |
| [Weak Potion](../potions/weak-potion.md) | 842 | 1.5% |
| [Block Potion](../potions/block-potion.md) | 839 | 1.5% |
| [Swift Potion](../potions/swift-potion.md) | 760 | 1.4% |
| [Poison Potion](../potions/poison-potion.md) | 736 | 1.3% |
| [Attack Potion](../potions/attack-potion.md) | 733 | 1.3% |
| [Colorless Potion](../potions/colorless-potion.md) | 724 | 1.3% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/3-cultists-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -3.28 ±0.48 | (+0.140 ±0.377) | 1,167 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -2.19 ±0.31 | (-0.030 ±0.234) | 2,898 |
| [Face Of Cleric](../relics/face-of-cleric.md) | -1.84 ±1.00 | (-0.570 ±0.854) | 287 |
| [Meat on the Bone](../relics/meat-on-the-bone.md) | -1.53 ±0.34 | (+0.082 ±0.202) | 2,643 |
| [Dead Branch](../relics/dead-branch.md) | -1.43 ±0.49 | (-0.211 ±0.274) | 1,095 |
| [Pandora's Box](../relics/pandora-s-box.md) | -1.29 ±0.20 | -0.174 ±0.130 | 7,686 |
| [Gambling Chip](../relics/gambling-chip.md) | -1.29 ±0.48 | -0.326 ±0.321 | 1,181 |
| [Coffee Dripper](../relics/coffee-dripper.md) | -1.11 ±0.23 | -0.295 ±0.201 | 6,052 |

</details>

**More HP lost with it**

![More HP lost with it](charts/3-cultists-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Slaver's Collar](../relics/slaver-s-collar.md) | +4.18 ±0.40 | +0.940 ±0.362 | 1,809 |
| [Calling Bell](../relics/calling-bell.md) | +2.74 ±0.58 | +1.400 ±0.552 | 904 |
| [Sacred Bark](../relics/sacred-bark.md) | +2.59 ±1.02 | (+0.302 ±0.991) | 281 |
| [Bottled Flame](../relics/bottled-flame.md) | +1.86 ±0.90 | +1.517 ±0.990 | 369 |
| [Ring of the Serpent](../relics/ring-of-the-serpent.md) | +1.84 ±0.79 | (+0.338 ±0.754) | 472 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +1.78 ±0.65 | (-0.183 ±0.565) | 712 |
| [Lee's Waffle](../relics/lee-s-waffle.md) | +1.73 ±0.70 | (+0.296 ±0.551) | 545 |
| [Tiny House](../relics/tiny-house.md) | +1.71 ±0.50 | (+0.210 ±0.465) | 1,190 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/3-cultists-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -13.99 ±0.55 | (-0.295 ±0.552) | 968 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -2.75 ±1.08 | (-0.333 ±0.715) | 246 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -0.73 ±0.34 | -0.406 ±0.279 | 2,608 |
| [Explosive Potion](../potions/explosive-potion.md) | -0.69 ±0.31 | -0.281 ±0.220 | 3,019 |
| [Cunning Potion](../potions/cunning-potion.md) | -0.67 ±0.35 | -0.344 ±0.296 | 2,402 |
| [Colorless Potion](../potions/colorless-potion.md) | -0.63 ±0.31 | -0.316 ±0.251 | 3,139 |
| [Fire Potion](../potions/fire-potion.md) | -0.60 ±0.28 | -0.248 ±0.207 | 3,859 |
| [Block Potion](../potions/block-potion.md) | -0.49 ±0.34 | (+0.092 ±0.259) | 2,587 |

</details>

**More HP lost with it**

![More HP lost with it](charts/3-cultists-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Cultist Potion](../potions/cultist-potion.md) | +0.53 ±0.46 | (-0.047 ±0.338) | 1,339 |
| [Speed Potion](../potions/speed-potion.md) | +0.45 ±0.36 | (+0.114 ±0.280) | 2,182 |

</details>
