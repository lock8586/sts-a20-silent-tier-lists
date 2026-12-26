# Looter

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/looter.html)** · hover for exact numbers, sortable tables

**Tier F** · Act 1 hallway fight. Ranked 64 of 68 overall, 13 of 14 among Act 1 hallway fights.

## The short answer

- **It kills 0.01 per 100 fights** at equal HP (0.02 as actually fought, 10 deaths in 62k fights).
- **It takes 1.4% of max HP** on average, over 3.3 turns. The AI drinks 0.11 potions per fight (11% of fights use one or more).
- **HP going in:** under 35% HP it kills 0.33 per 100; at 85%+ it kills 0.
- **Goes with less HP lost (relics):** [Meat on the Bone](../relics/meat-on-the-bone.md), [Bird-Faced Urn](../relics/bird-faced-urn.md), [Toy Ornithopter](../relics/toy-ornithopter.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Snecko Oil](../potions/snecko-oil.md).

## HP going in

![HP going in](charts/looter-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 0.33 | 1.4% | 0.09 | 3,010 |
| 35-59% | 0 | 1.3% | 0.09 | 13k |
| 60-84% | 0 | 1.4% | 0.12 | 31k |
| 85%+ | 0 | 1.6% | 0.13 | 15k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/looter-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 4 | 0 | 2.8% | 3.8 | 3,075 |
| 5 | 0.01 | 2.6% | 3.7 | 6,999 |
| 6 | 0 | 2.5% | 3.7 | 601 |
| 7 | 0 | 1.8% | 3.6 | 6,993 |
| 8 | 0.04 | 1.6% | 3.4 | 5,387 |
| 10 | 0.03 | 1.3% | 3.3 | 6,137 |
| 11 | 0.01 | 1.1% | 3.2 | 7,618 |
| 12 | 0 | 1.1% | 3.1 | 7,397 |
| 13 | 0 | 0.9% | 3.0 | 7,353 |
| 14 | 0.04 | 0.8% | 2.9 | 11k |

</details>

## What the AI drinks here

![What the AI drinks here](charts/looter-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Weak Potion](../potions/weak-potion.md) | 801 | 1.3% |
| [Regen Potion](../potions/regen-potion.md) | 716 | 1.2% |
| [Speed Potion](../potions/speed-potion.md) | 534 | 0.9% |
| [Liquid Bronze](../potions/liquid-bronze.md) | 444 | 0.7% |
| [Snecko Oil](../potions/snecko-oil.md) | 348 | 0.6% |
| [Smoke Bomb](../potions/smoke-bomb.md) | 330 | 0.5% |
| [Explosive Potion](../potions/explosive-potion.md) | 326 | 0.5% |
| [Swift Potion](../potions/swift-potion.md) | 303 | 0.5% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/looter-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Meat on the Bone](../relics/meat-on-the-bone.md) | -2.66 ±0.25 | (-0.009 ±0.061) | 928 |
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -2.07 ±0.37 | (-0.021 ±0.138) | 429 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -1.99 ±0.23 | (+0.074 ±0.085) | 1,095 |
| [Gambling Chip](../relics/gambling-chip.md) | -1.10 ±0.34 | (-0.012 ±0.099) | 494 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -1.00 ±0.36 | (-0.017 ±0.121) | 453 |
| [Thread and Needle](../relics/thread-and-needle.md) | -0.84 ±0.36 | (-0.013 ±0.110) | 443 |
| [Pocketwatch](../relics/pocketwatch.md) | -0.78 ±0.35 | (-0.016 ±0.117) | 460 |
| [Horn Cleat](../relics/horn-cleat.md) | -0.72 ±0.26 | (-0.017 ±0.089) | 874 |

</details>

**More HP lost with it**

![More HP lost with it](charts/looter-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Warped Tongs](../relics/warped-tongs.md) | +1.26 ±0.22 | (-0.018 ±0.078) | 1,148 |
| [Bottled Flame](../relics/bottled-flame.md) | +1.19 ±0.53 | (-0.035 ±0.248) | 228 |
| [Wing Boots](../relics/wing-boots.md) | +0.63 ±0.44 | (-0.012 ±0.127) | 299 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +0.61 ±0.40 | (-0.018 ±0.138) | 374 |
| [Turnip](../relics/turnip.md) | +0.58 ±0.36 | (-0.018 ±0.128) | 448 |
| [Regal Pillow](../relics/regal-pillow.md) | +0.53 ±0.23 | (+0.073 ±0.078) | 1,133 |
| [Dream Catcher](../relics/dream-catcher.md) | +0.53 ±0.22 | (-0.017 ±0.078) | 1,144 |
| [Ice Cream](../relics/ice-cream.md) | +0.48 ±0.37 | (-0.018 ±0.129) | 426 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/looter-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -10.19 ±0.23 | (-0.025 ±0.093) | 1,137 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -1.28 ±0.42 | (-0.040 ±0.218) | 316 |
| [Snecko Oil](../potions/snecko-oil.md) | -0.58 ±0.30 | (-0.013 ±0.090) | 638 |
| [Block Potion](../potions/block-potion.md) | -0.37 ±0.15 | (-0.015 ±0.048) | 2,580 |
| [Speed Potion](../potions/speed-potion.md) | -0.24 ±0.17 | (-0.014 ±0.052) | 2,117 |
| [Essence of Steel](../potions/essence-of-steel.md) | -0.23 ±0.18 | (+0.049 ±0.055) | 1,664 |
| [Swift Potion](../potions/swift-potion.md) | -0.19 ±0.14 | (-0.011 ±0.038) | 3,179 |

</details>

**More HP lost with it**

![More HP lost with it](charts/looter-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Liquid Bronze](../potions/liquid-bronze.md) | +0.24 ±0.19 | (-0.015 ±0.060) | 1,655 |

</details>
