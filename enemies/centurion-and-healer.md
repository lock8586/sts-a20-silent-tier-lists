# Centurion and Healer

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/centurion-and-healer.html)** · hover for exact numbers, sortable tables

**Tier D** · Act 2 hallway fight. Ranked 55 of 68 overall, 13 of 13 among Act 2 hallway fights.

## The short answer

- **It kills 0.07 per 100 fights** at equal HP (0.15 as actually fought, 140 deaths in 95k fights).
- **It takes 2.3% of max HP** on average, over 5.1 turns. The AI drinks 0.25 potions per fight (22% of fights use one or more).
- **HP going in:** under 35% HP it kills 3.12 per 100; at 85%+ it kills 0.
- **Goes with less HP lost (relics):** [Bird-Faced Urn](../relics/bird-faced-urn.md), [Toy Ornithopter](../relics/toy-ornithopter.md), [Meat on the Bone](../relics/meat-on-the-bone.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Block Potion](../potions/block-potion.md).

## HP going in

![HP going in](charts/centurion-and-healer-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 3.12 | 3.5% | 0.25 | 4,075 |
| 35-59% | 0.08 | 3.3% | 0.19 | 14k |
| 60-84% | 0.01 | 2.4% | 0.25 | 40k |
| 85%+ | 0 | 1.7% | 0.29 | 37k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/centurion-and-healer-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 20 | 0.07 | 4.8% | 6.0 | 2,814 |
| 21 | 0.20 | 4.0% | 5.8 | 8,331 |
| 22 | 0.32 | 3.5% | 5.7 | 12k |
| 23 | 0.44 | 3.4% | 5.6 | 915 |
| 24 | 0.07 | 3.0% | 5.5 | 9,821 |
| 25 | 0.24 | 2.4% | 5.1 | 7,896 |
| 27 | 0.13 | 1.9% | 5.0 | 8,348 |
| 28 | 0.11 | 1.7% | 4.8 | 10k |
| 29 | 0.12 | 1.4% | 4.7 | 10k |
| 30 | 0.08 | 1.3% | 4.5 | 10k |
| 31 | 0.08 | 1.1% | 4.4 | 14k |

</details>

## What the AI drinks here

![What the AI drinks here](charts/centurion-and-healer-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | 1,648 | 1.7% |
| [Weak Potion](../potions/weak-potion.md) | 1,565 | 1.7% |
| [Block Potion](../potions/block-potion.md) | 1,281 | 1.4% |
| [Fear Potion](../potions/fear-potion.md) | 1,172 | 1.2% |
| [Swift Potion](../potions/swift-potion.md) | 1,101 | 1.2% |
| [Poison Potion](../potions/poison-potion.md) | 1,078 | 1.1% |
| [Attack Potion](../potions/attack-potion.md) | 1,039 | 1.1% |
| [Speed Potion](../potions/speed-potion.md) | 1,030 | 1.1% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/centurion-and-healer-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -4.12 ±0.29 | (-0.097 ±0.143) | 1,862 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -1.86 ±0.18 | (-0.068 ±0.110) | 4,898 |
| [Meat on the Bone](../relics/meat-on-the-bone.md) | -1.38 ±0.20 | (-0.063 ±0.075) | 4,449 |
| [Face Of Cleric](../relics/face-of-cleric.md) | -1.12 ±0.56 | (-0.152 ±0.327) | 546 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -1.08 ±0.29 | (+0.018 ±0.132) | 1,945 |
| [Gambling Chip](../relics/gambling-chip.md) | -1.00 ±0.27 | (-0.085 ±0.125) | 2,116 |
| [Anchor](../relics/anchor.md) | -0.98 ±0.18 | (-0.047 ±0.095) | 5,443 |
| [Enchiridion](../relics/enchiridion.md) | -0.84 ±0.53 | (-0.226 ±0.345) | 730 |

</details>

**More HP lost with it**

![More HP lost with it](charts/centurion-and-healer-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Slaver's Collar](../relics/slaver-s-collar.md) | +1.29 ±0.24 | (+0.159 ±0.165) | 3,177 |
| [Calling Bell](../relics/calling-bell.md) | +1.29 ±0.37 | (+0.084 ±0.272) | 1,419 |
| [Ring of the Serpent](../relics/ring-of-the-serpent.md) | +1.28 ±0.47 | +0.418 ±0.297 | 829 |
| [N'loth's Hungry Face](../relics/n-loth-s-hungry-face.md) | +1.26 ±0.62 | (-0.174 ±0.374) | 481 |
| [Lee's Waffle](../relics/lee-s-waffle.md) | +1.11 ±0.42 | (+0.172 ±0.256) | 923 |
| [Sacred Bark](../relics/sacred-bark.md) | +1.08 ±0.62 | +0.504 ±0.490 | 493 |
| [Gremlin Visage](../relics/gremlin-visage.md) | +0.97 ±0.64 | (-0.153 ±0.364) | 441 |
| [Bottled Flame](../relics/bottled-flame.md) | +0.95 ±0.57 | (+0.286 ±0.489) | 601 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/centurion-and-healer-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -12.62 ±0.34 | (-0.182 ±0.264) | 1,644 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -2.00 ±0.62 | (-0.136 ±0.348) | 431 |
| [Block Potion](../potions/block-potion.md) | -0.76 ±0.20 | -0.173 ±0.124 | 4,322 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -0.63 ±0.24 | (-0.084 ±0.142) | 2,940 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -0.48 ±0.21 | -0.162 ±0.131 | 4,118 |
| [Snecko Oil](../potions/snecko-oil.md) | -0.45 ±0.41 | (+0.024 ±0.250) | 1,039 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -0.44 ±0.20 | (-0.057 ±0.114) | 4,452 |
| [Essence of Steel](../potions/essence-of-steel.md) | -0.42 ±0.27 | (-0.076 ±0.139) | 2,370 |

</details>

**More HP lost with it**

![More HP lost with it](charts/centurion-and-healer-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Ancient Potion](../potions/ancient-potion.md) | +0.30 ±0.21 | (-0.003 ±0.108) | 3,770 |
| [Explosive Potion](../potions/explosive-potion.md) | +0.25 ±0.19 | (+0.068 ±0.098) | 4,976 |

</details>
