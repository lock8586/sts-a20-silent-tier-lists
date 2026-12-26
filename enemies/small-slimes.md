# Small Slimes

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/small-slimes.html)** · hover for exact numbers, sortable tables

**Tier F** · Act 1 hallway fight. Ranked 63 of 68 overall, 12 of 14 among Act 1 hallway fights.

## The short answer

- **It kills 0.01 per 100 fights** at equal HP (<0.01 as actually fought, 3 deaths in 112k fights).
- **It takes 3.0% of max HP** on average, over 4.4 turns. The AI drinks 0.05 potions per fight (5% of fights use one or more).
- **HP going in:** under 35% HP it kills 0.50 per 100; at 85%+ it kills 0.
- **Goes with less HP lost (relics):** [Thread and Needle](../relics/thread-and-needle.md), [Fossilized Helix](../relics/fossilized-helix.md), [Neow's Lament](../relics/neow-s-lament.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Speed Potion](../potions/speed-potion.md).

## HP going in

![HP going in](charts/small-slimes-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 0.50 | 2.5% | 0.04 | 604 |
| 35-59% | 0 | 2.6% | 0.05 | 5,317 |
| 60-84% | 0 | 2.8% | 0.06 | 34k |
| 85%+ | 0 | 3.2% | 0.05 | 73k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/small-slimes-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 1 | 0 | 3.9% | 4.9 | 38k |
| 2 | <0.01 | 3.1% | 4.4 | 22k |
| 3 | 0 | 2.7% | 4.2 | 21k |
| 4 | 0.01 | 2.5% | 4.1 | 16k |
| 5 | 0.01 | 2.2% | 3.9 | 9,452 |
| 6 | 0 | 1.9% | 4.0 | 283 |
| 7 | 0 | 1.6% | 3.8 | 2,604 |
| 8 | 0 | 1.5% | 3.4 | 1,170 |
| 10 | 0 | 1.3% | 3.4 | 843 |
| 11 | 0 | 1.1% | 3.2 | 752 |
| 12 | 0 | 1.0% | 3.1 | 400 |
| 13 | 0 | 0.9% | 2.8 | 238 |
| 14 | 0 | 0.6% | 2.9 | 124 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/small-slimes-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Weak Potion](../potions/weak-potion.md) | 885 | 0.8% |
| [Speed Potion](../potions/speed-potion.md) | 743 | 0.7% |
| [Regen Potion](../potions/regen-potion.md) | 706 | 0.6% |
| [Dexterity Potion](../potions/dexterity-potion.md) | 524 | 0.5% |
| [Liquid Bronze](../potions/liquid-bronze.md) | 490 | 0.4% |
| [Snecko Oil](../potions/snecko-oil.md) | 420 | 0.4% |
| [Smoke Bomb](../potions/smoke-bomb.md) | 367 | 0.3% |
| [Block Potion](../potions/block-potion.md) | 217 | 0.2% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/small-slimes-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Thread and Needle](../relics/thread-and-needle.md) | -2.31 ±0.66 | (0.000 ±0.000) | 192 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -2.09 ±0.69 | (0.000 ±0.000) | 175 |
| [Neow's Lament](../relics/neow-s-lament.md) | -2.07 ±0.17 | (-0.001 ±0.009) | 3,660 |
| [Anchor](../relics/anchor.md) | -1.26 ±0.59 | (0.000 ±0.000) | 239 |
| [Akabeko](../relics/akabeko.md) | -1.17 ±0.59 | (-0.001 ±0.047) | 249 |
| [Gambling Chip](../relics/gambling-chip.md) | -1.10 ±0.70 | (0.000 ±0.000) | 170 |
| [Pocketwatch](../relics/pocketwatch.md) | -1.10 ±0.66 | (0.000 ±0.000) | 190 |
| [Toolbox](../relics/toolbox.md) | -1.08 ±0.48 | (-0.002 ±0.045) | 369 |

</details>

**More HP lost with it**

![More HP lost with it](charts/small-slimes-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Calipers](../relics/calipers.md) | +1.00 ±0.69 | (-0.002 ±0.067) | 173 |
| [Peace Pipe](../relics/peace-pipe.md) | +0.93 ±0.70 | (-0.002 ±0.068) | 172 |
| [Blood Vial](../relics/blood-vial.md) | +0.89 ±0.63 | (-0.002 ±0.055) | 212 |
| [Ice Cream](../relics/ice-cream.md) | +0.83 ±0.71 | (-0.002 ±0.070) | 167 |
| [Unceasing Top](../relics/unceasing-top.md) | +0.77 ±0.67 | (-0.002 ±0.063) | 186 |
| [Ginger](../relics/ginger.md) | +0.74 ±0.70 | (-0.015 ±0.186) | 168 |
| [Tiny Chest](../relics/tiny-chest.md) | +0.67 ±0.61 | (0.000 ±0.000) | 231 |
| [Warped Tongs](../relics/warped-tongs.md) | +0.60 ±0.43 | (-0.008 ±0.083) | 466 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/small-slimes-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -9.41 ±0.26 | (-0.003 ±0.033) | 1,236 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -2.68 ±0.48 | (-0.002 ±0.046) | 355 |
| [Speed Potion](../potions/speed-potion.md) | -1.41 ±0.23 | (-0.003 ±0.026) | 1,624 |
| [Snecko Oil](../potions/snecko-oil.md) | -0.95 ±0.36 | (-0.009 ±0.073) | 646 |
| [Dexterity Potion](../potions/dexterity-potion.md) | -0.91 ±0.24 | (-0.003 ±0.029) | 1,525 |
| [Block Potion](../potions/block-potion.md) | -0.90 ±0.21 | (-0.005 ±0.033) | 1,904 |
| [Weak Potion](../potions/weak-potion.md) | -0.90 ±0.24 | (-0.002 ±0.025) | 1,522 |
| [Essence of Steel](../potions/essence-of-steel.md) | -0.88 ±0.25 | (-0.005 ±0.037) | 1,335 |

</details>
