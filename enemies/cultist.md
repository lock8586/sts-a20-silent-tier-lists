# Cultist

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/cultist.html)** · hover for exact numbers, sortable tables

**Tier F** · Act 1 hallway fight. Ranked 59 of 68 overall, 9 of 14 among Act 1 hallway fights.

## The short answer

- **It kills 0.02 per 100 fights** at equal HP (0.01 as actually fought, 8 deaths in 112k fights).
- **It takes 3.2% of max HP** on average, over 4.2 turns. The AI drinks 0.06 potions per fight (6% of fights use one or more).
- **HP going in:** under 35% HP it kills 0.78 per 100; at 85%+ it kills <0.01.
- **Goes with less HP lost (relics):** [Fossilized Helix](../relics/fossilized-helix.md), [Toy Ornithopter](../relics/toy-ornithopter.md), [Pocketwatch](../relics/pocketwatch.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Speed Potion](../potions/speed-potion.md).

## HP going in

![HP going in](charts/cultist-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 0.78 | 1.7% | 0.05 | 510 |
| 35-59% | 0.06 | 1.9% | 0.07 | 4,784 |
| 60-84% | 0 | 2.6% | 0.07 | 33k |
| 85%+ | <0.01 | 3.6% | 0.05 | 74k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/cultist-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 1 | <0.01 | 5.8% | 4.7 | 37k |
| 2 | 0.01 | 2.8% | 4.3 | 21k |
| 3 | <0.01 | 2.2% | 4.0 | 21k |
| 4 | 0.01 | 1.6% | 3.8 | 16k |
| 5 | 0.02 | 1.3% | 3.7 | 9,056 |
| 6 | 0 | 1.4% | 3.9 | 396 |
| 7 | 0 | 0.7% | 3.6 | 3,553 |
| 8 | 0.07 | 0.6% | 3.4 | 1,485 |
| 10 | 0 | 0.3% | 3.2 | 1,067 |
| 11 | 0 | 0.3% | 3.1 | 811 |
| 12 | 0 | 0.2% | 3.0 | 408 |
| 13 | 0 | 0.2% | 2.9 | 173 |
| 14 | 0 | 0.1% | 2.9 | 126 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/cultist-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Weak Potion](../potions/weak-potion.md) | 829 | 0.7% |
| [Regen Potion](../potions/regen-potion.md) | 694 | 0.6% |
| [Speed Potion](../potions/speed-potion.md) | 656 | 0.6% |
| [Liquid Bronze](../potions/liquid-bronze.md) | 637 | 0.6% |
| [Dexterity Potion](../potions/dexterity-potion.md) | 505 | 0.4% |
| [Snecko Oil](../potions/snecko-oil.md) | 487 | 0.4% |
| [Smoke Bomb](../potions/smoke-bomb.md) | 465 | 0.4% |
| [Swift Potion](../potions/swift-potion.md) | 212 | 0.2% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/cultist-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Fossilized Helix](../relics/fossilized-helix.md) | -1.99 ±0.90 | (-0.002 ±0.072) | 183 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -1.96 ±0.76 | (-0.018 ±0.168) | 241 |
| [Pocketwatch](../relics/pocketwatch.md) | -1.83 ±0.98 | (-0.010 ±0.162) | 154 |
| [Du-Vu Doll](../relics/du-vu-doll.md) | -1.82 ±0.93 | (-0.008 ±0.140) | 169 |
| [Thread and Needle](../relics/thread-and-needle.md) | -1.69 ±0.95 | (-0.002 ±0.070) | 164 |
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -1.59 ±0.93 | (-0.014 ±0.182) | 165 |
| [Neow's Lament](../relics/neow-s-lament.md) | -1.44 ±0.23 | (-0.001 ±0.009) | 3,628 |
| [Gambling Chip](../relics/gambling-chip.md) | -1.44 ±0.91 | (-0.005 ±0.107) | 182 |

</details>

**More HP lost with it**

![More HP lost with it](charts/cultist-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Unceasing Top](../relics/unceasing-top.md) | +1.13 ±0.91 | (-0.008 ±0.134) | 173 |
| [Warped Tongs](../relics/warped-tongs.md) | +0.59 ±0.53 | (-0.005 ±0.063) | 516 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/cultist-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -8.36 ±0.33 | (-0.011 ±0.058) | 1,333 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -2.52 ±0.56 | (-0.004 ±0.057) | 453 |
| [Speed Potion](../potions/speed-potion.md) | -1.18 ±0.29 | (-0.008 ±0.043) | 1,715 |
| [Snecko Oil](../potions/snecko-oil.md) | -1.16 ±0.44 | (-0.021 ±0.100) | 766 |
| [Weak Potion](../potions/weak-potion.md) | -1.15 ±0.32 | (-0.007 ±0.045) | 1,428 |
| [Essence of Steel](../potions/essence-of-steel.md) | -1.06 ±0.32 | (-0.007 ±0.043) | 1,423 |
| [Dexterity Potion](../potions/dexterity-potion.md) | -1.05 ±0.30 | (-0.012 ±0.055) | 1,633 |
| [Liquid Bronze](../potions/liquid-bronze.md) | -1.00 ±0.35 | (-0.011 ±0.059) | 1,212 |

</details>
