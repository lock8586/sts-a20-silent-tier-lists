# Chosen and Byrds

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/chosen-and-byrds.html)** · hover for exact numbers, sortable tables

**Tier C** · Act 2 hallway fight. Ranked 27 of 68 overall, 2 of 13 among Act 2 hallway fights.

## The short answer

- **It kills 0.49 per 100 fights** at equal HP (0.85 as actually fought, 300 deaths in 35k fights).
- **It takes 5.2% of max HP** on average, over 5.4 turns. The AI drinks 0.42 potions per fight (35% of fights use one or more).
- **HP going in:** under 35% HP it kills 10.25 per 100; at 85%+ it kills 0.05.
- **Goes with less HP lost (relics):** [Clockwork Souvenir](../relics/clockwork-souvenir.md), [Bird-Faced Urn](../relics/bird-faced-urn.md), [Runic Pyramid](../relics/runic-pyramid.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Ancient Potion](../potions/ancient-potion.md).

## HP going in

![HP going in](charts/chosen-and-byrds-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 10.25 | 5.9% | 0.53 | 1,522 |
| 35-59% | 1.93 | 7.4% | 0.38 | 5,286 |
| 60-84% | 0.24 | 5.4% | 0.41 | 15k |
| 85%+ | 0.05 | 4.1% | 0.44 | 14k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/chosen-and-byrds-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 20 | 1.94 | 10.6% | 6.0 | 515 |
| 21 | 1.09 | 10.2% | 5.9 | 1,743 |
| 22 | 1.69 | 9.3% | 5.9 | 3,196 |
| 23 | 2.68 | 7.3% | 5.7 | 261 |
| 24 | 1.20 | 7.2% | 5.7 | 3,338 |
| 25 | 0.84 | 5.7% | 5.6 | 2,871 |
| 27 | 0.92 | 5.2% | 5.4 | 3,357 |
| 28 | 0.74 | 4.4% | 5.2 | 4,310 |
| 29 | 0.70 | 3.6% | 5.1 | 4,568 |
| 30 | 0.32 | 3.3% | 5.1 | 4,743 |
| 31 | 0.57 | 3.1% | 5.0 | 6,363 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/chosen-and-byrds-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Fear Potion](../potions/fear-potion.md) | 785 | 2.2% |
| [Attack Potion](../potions/attack-potion.md) | 724 | 2.1% |
| [Ancient Potion](../potions/ancient-potion.md) | 717 | 2.0% |
| [Poison Potion](../potions/poison-potion.md) | 660 | 1.9% |
| [Fire Potion](../potions/fire-potion.md) | 659 | 1.9% |
| [Swift Potion](../potions/swift-potion.md) | 649 | 1.8% |
| [Regen Potion](../potions/regen-potion.md) | 628 | 1.8% |
| [Colorless Potion](../potions/colorless-potion.md) | 616 | 1.7% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/chosen-and-byrds-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Clockwork Souvenir](../relics/clockwork-souvenir.md) | -3.85 ±1.27 | (-0.804 ±0.961) | 327 |
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -3.46 ±0.82 | (-0.307 ±0.603) | 738 |
| [Runic Pyramid](../relics/runic-pyramid.md) | -3.10 ±0.37 | -0.502 ±0.255 | 4,092 |
| [Dead Branch](../relics/dead-branch.md) | -2.97 ±0.84 | (-0.423 ±0.475) | 717 |
| [Meat on the Bone](../relics/meat-on-the-bone.md) | -2.57 ±0.57 | (-0.240 ±0.400) | 1,724 |
| [Gambling Chip](../relics/gambling-chip.md) | -2.41 ±0.80 | (-0.384 ±0.494) | 795 |
| [Tough Bandages](../relics/tough-bandages.md) | -2.35 ±0.70 | (+0.131 ±0.408) | 1,060 |
| [Captain's Wheel](../relics/captain-s-wheel.md) | -2.27 ±0.83 | (-0.416 ±0.527) | 766 |

</details>

**More HP lost with it**

![More HP lost with it](charts/chosen-and-byrds-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Slaver's Collar](../relics/slaver-s-collar.md) | +4.15 ±0.69 | (+0.385 ±0.563) | 1,129 |
| [Lee's Waffle](../relics/lee-s-waffle.md) | +2.78 ±1.16 | (+0.135 ±0.820) | 373 |
| [Gremlin Visage](../relics/gremlin-visage.md) | +2.71 ±1.59 | (+0.378 ±1.358) | 209 |
| [Tiny House](../relics/tiny-house.md) | +2.65 ±0.83 | +0.773 ±0.746 | 766 |
| [Sacred Bark](../relics/sacred-bark.md) | +2.61 ±1.68 | (-0.052 ±1.502) | 187 |
| [Calling Bell](../relics/calling-bell.md) | +2.38 ±0.97 | +1.477 ±0.902 | 563 |
| [Runic Dome](../relics/runic-dome.md) | +2.14 ±0.46 | +0.507 ±0.375 | 2,596 |
| [Sozu](../relics/sozu.md) | +2.08 ±0.86 | +0.724 ±0.621 | 702 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/chosen-and-byrds-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -11.30 ±0.93 | (-0.639 ±0.923) | 613 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -4.99 ±1.82 | (-0.655 ±1.266) | 155 |
| [Ancient Potion](../potions/ancient-potion.md) | -3.08 ±0.60 | -0.577 ±0.433 | 1,447 |
| [Cunning Potion](../potions/cunning-potion.md) | -1.31 ±0.59 | (-0.368 ±0.471) | 1,513 |
| [Liquid Bronze](../potions/liquid-bronze.md) | -1.29 ±0.86 | -0.760 ±0.687 | 693 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -1.27 ±0.59 | (-0.197 ±0.474) | 1,537 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -1.18 ±0.67 | -0.591 ±0.521 | 1,166 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -1.11 ±0.57 | -0.580 ±0.433 | 1,659 |

</details>
