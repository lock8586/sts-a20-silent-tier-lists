# Large Slime

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/large-slime.html)** · hover for exact numbers, sortable tables

**Tier D** · Act 1 hallway fight. Ranked 54 of 68 overall, 5 of 14 among Act 1 hallway fights.

## The short answer

- **It kills 0.08 per 100 fights** at equal HP (0.18 as actually fought, 102 deaths in 57k fights).
- **It takes 6.6% of max HP** on average, over 6.1 turns. The AI drinks 0.20 potions per fight (19% of fights use one or more).
- **HP going in:** under 35% HP it kills 3.12 per 100; at 85%+ it kills 0.
- **Goes with less HP lost (relics):** [Meat on the Bone](../relics/meat-on-the-bone.md), [Fossilized Helix](../relics/fossilized-helix.md), [Thread and Needle](../relics/thread-and-needle.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Snecko Oil](../potions/snecko-oil.md).

## HP going in

![HP going in](charts/large-slime-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 3.12 | 4.7% | 0.19 | 2,756 |
| 35-59% | 0.11 | 5.6% | 0.14 | 13k |
| 60-84% | 0.01 | 6.7% | 0.20 | 28k |
| 85%+ | 0 | 7.5% | 0.25 | 14k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/large-slime-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 4 | 0.17 | 14.6% | 7.6 | 2,297 |
| 5 | 0.26 | 13.0% | 7.5 | 5,451 |
| 6 | 0.37 | 11.0% | 7.4 | 534 |
| 7 | 0.10 | 9.9% | 7.1 | 5,995 |
| 8 | 0.33 | 8.1% | 6.7 | 4,893 |
| 10 | 0.17 | 6.5% | 6.3 | 5,830 |
| 11 | 0.20 | 5.2% | 5.9 | 7,321 |
| 12 | 0.16 | 4.4% | 5.6 | 7,367 |
| 13 | 0.10 | 3.8% | 5.4 | 7,291 |
| 14 | 0.15 | 3.2% | 5.2 | 10k |

</details>

## What the AI drinks here

![What the AI drinks here](charts/large-slime-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Weak Potion](../potions/weak-potion.md) | 888 | 1.5% |
| [Regen Potion](../potions/regen-potion.md) | 851 | 1.5% |
| [Speed Potion](../potions/speed-potion.md) | 833 | 1.4% |
| [Block Potion](../potions/block-potion.md) | 758 | 1.3% |
| [Explosive Potion](../potions/explosive-potion.md) | 555 | 1.0% |
| [Dexterity Potion](../potions/dexterity-potion.md) | 546 | 0.9% |
| [Essence of Steel](../potions/essence-of-steel.md) | 534 | 0.9% |
| [Swift Potion](../potions/swift-potion.md) | 490 | 0.9% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/large-slime-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Meat on the Bone](../relics/meat-on-the-bone.md) | -3.75 ±0.63 | (-0.090 ±0.196) | 921 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -3.05 ±0.89 | (-0.117 ±0.313) | 461 |
| [Thread and Needle](../relics/thread-and-needle.md) | -2.98 ±0.88 | (-0.165 ±0.362) | 465 |
| [Dead Branch](../relics/dead-branch.md) | -2.49 ±0.91 | (+0.118 ±0.317) | 437 |
| [Pocketwatch](../relics/pocketwatch.md) | -2.22 ±0.92 | (-0.213 ±0.444) | 418 |
| [Du-Vu Doll](../relics/du-vu-doll.md) | -2.12 ±0.93 | (+0.314 ±0.387) | 422 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -2.01 ±0.59 | (-0.160 ±0.242) | 1,066 |
| [Gambling Chip](../relics/gambling-chip.md) | -1.84 ±0.86 | (+0.034 ±0.367) | 492 |

</details>

**More HP lost with it**

![More HP lost with it](charts/large-slime-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [The Specimen](../relics/the-specimen.md) | +3.50 ±1.52 | (-0.217 ±0.734) | 153 |
| [Bottled Flame](../relics/bottled-flame.md) | +1.51 ±1.23 | (+0.629 ±0.644) | 230 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +1.35 ±0.94 | (+0.244 ±0.500) | 398 |
| [Girya](../relics/girya.md) | +1.27 ±0.97 | (-0.263 ±0.519) | 375 |
| [Regal Pillow](../relics/regal-pillow.md) | +1.16 ±0.59 | (-0.171 ±0.250) | 1,062 |
| [Potion Belt](../relics/potion-belt.md) | +1.15 ±0.58 | +0.387 ±0.254 | 1,087 |
| [Meal Ticket](../relics/meal-ticket.md) | +0.99 ±0.59 | (+0.132 ±0.241) | 1,062 |
| [The Courier](../relics/the-courier.md) | +0.96 ±0.65 | (+0.054 ±0.288) | 861 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/large-slime-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -14.85 ±0.60 | (-0.192 ±0.327) | 1,023 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -6.15 ±1.21 | (-0.130 ±0.446) | 252 |
| [Snecko Oil](../potions/snecko-oil.md) | -2.13 ±0.80 | (-0.183 ±0.352) | 571 |
| [Block Potion](../potions/block-potion.md) | -2.00 ±0.39 | (-0.146 ±0.167) | 2,550 |
| [Speed Potion](../potions/speed-potion.md) | -1.98 ±0.44 | (-0.075 ±0.187) | 1,944 |
| [Essence of Steel](../potions/essence-of-steel.md) | -1.90 ±0.50 | (-0.004 ±0.192) | 1,493 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -1.33 ±0.55 | (-0.158 ±0.225) | 1,207 |
| [Explosive Potion](../potions/explosive-potion.md) | -1.09 ±0.38 | (-0.016 ±0.162) | 2,586 |

</details>

**More HP lost with it**

![More HP lost with it](charts/large-slime-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Ancient Potion](../potions/ancient-potion.md) | +0.57 ±0.45 | (-0.075 ±0.196) | 1,829 |
| [Cultist Potion](../potions/cultist-potion.md) | +0.56 ±0.49 | (+0.037 ±0.202) | 1,544 |
| [Strength Potion](../potions/strength-potion.md) | +0.33 ±0.31 | (-0.046 ±0.121) | 4,048 |

</details>
