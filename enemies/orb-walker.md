# Orb Walker

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/orb-walker.html)** · hover for exact numbers, sortable tables

**Tier F** · Act 3 hallway fight. Ranked 60 of 68 overall, 10 of 10 among Act 3 hallway fights.

## The short answer

- **It kills 0.02 per 100 fights** at equal HP (<0.01 as actually fought, 4 deaths in 88k fights).
- **It takes 0.7% of max HP** on average, over 2.7 turns. The AI drinks 0.36 potions per fight (29% of fights use one or more).
- **HP going in:** under 35% HP it kills 0.79 per 100; at 85%+ it kills <0.01.
- **Goes with less HP lost (relics):** [Bird-Faced Urn](../relics/bird-faced-urn.md), [Face Of Cleric](../relics/face-of-cleric.md), [Toy Ornithopter](../relics/toy-ornithopter.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Block Potion](../potions/block-potion.md).

## HP going in

![HP going in](charts/orb-walker-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 0.79 | 2.0% | 0.31 | 127 |
| 35-59% | 0 | 1.9% | 0.23 | 581 |
| 60-84% | 0.02 | 1.1% | 0.29 | 11k |
| 85%+ | <0.01 | 0.6% | 0.37 | 77k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/orb-walker-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 35 | <0.01 | 0.8% | 2.8 | 44k |
| 36 | 0.01 | 0.6% | 2.8 | 18k |
| 37 | 0.01 | 0.6% | 2.7 | 13k |
| 38 | 0 | 0.4% | 2.6 | 7,785 |
| 39 | 0 | 0.4% | 2.5 | 3,658 |
| 40 | 0 | 0.5% | 2.5 | 109 |
| 41 | 0 | 0.2% | 2.2 | 734 |
| 42 | 0 | 0.2% | 2.4 | 462 |
| 44 | 0 | 0.2% | 2.3 | 283 |
| 45 | 0 | 0.4% | 2.3 | 229 |
| 46 | 0 | 0.2% | 2.2 | 103 |
| 47 | 0 | 0.0% | 2.3 | 63 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/orb-walker-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Fear Potion](../potions/fear-potion.md) | 2,200 | 2.5% |
| [Poison Potion](../potions/poison-potion.md) | 1,918 | 2.2% |
| [Attack Potion](../potions/attack-potion.md) | 1,771 | 2.0% |
| [Explosive Potion](../potions/explosive-potion.md) | 1,742 | 2.0% |
| [Weak Potion](../potions/weak-potion.md) | 1,662 | 1.9% |
| [Block Potion](../potions/block-potion.md) | 1,631 | 1.8% |
| [Regen Potion](../potions/regen-potion.md) | 1,620 | 1.8% |
| [Fire Potion](../potions/fire-potion.md) | 1,560 | 1.8% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/orb-walker-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -2.08 ±0.14 | (-0.005 ±0.028) | 2,530 |
| [Face Of Cleric](../relics/face-of-cleric.md) | -1.46 ±0.29 | (-0.003 ±0.047) | 582 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -1.06 ±0.09 | (+0.013 ±0.019) | 5,847 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -0.48 ±0.14 | (-0.005 ±0.028) | 2,615 |
| [Gambling Chip](../relics/gambling-chip.md) | -0.44 ±0.13 | (-0.005 ±0.026) | 2,727 |
| [Runic Pyramid](../relics/runic-pyramid.md) | -0.32 ±0.06 | (-0.004 ±0.011) | 14k |
| [Dead Branch](../relics/dead-branch.md) | -0.31 ±0.14 | (-0.006 ±0.031) | 2,303 |
| [Tough Bandages](../relics/tough-bandages.md) | -0.31 ±0.12 | (-0.003 ±0.019) | 3,204 |

</details>

**More HP lost with it**

![More HP lost with it](charts/orb-walker-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [N'loth's Hungry Face](../relics/n-loth-s-hungry-face.md) | +0.48 ±0.32 | (-0.009 ±0.079) | 552 |
| [Lee's Waffle](../relics/lee-s-waffle.md) | +0.39 ±0.21 | (-0.008 ±0.052) | 1,177 |
| [Bottled Flame](../relics/bottled-flame.md) | +0.35 ±0.32 | (-0.005 ±0.058) | 575 |
| [Orange Pellets](../relics/orange-pellets.md) | +0.35 ±0.29 | (-0.004 ±0.049) | 635 |
| [Gremlin Visage](../relics/gremlin-visage.md) | +0.34 ±0.32 | (-0.008 ±0.076) | 531 |
| [Regal Pillow](../relics/regal-pillow.md) | +0.32 ±0.11 | (-0.006 ±0.024) | 4,371 |
| [Slaver's Collar](../relics/slaver-s-collar.md) | +0.32 ±0.09 | (+0.008 ±0.018) | 7,712 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +0.32 ±0.19 | (-0.010 ±0.047) | 1,644 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/orb-walker-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -5.45 ±0.19 | (-0.005 ±0.039) | 1,324 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -0.71 ±0.27 | (-0.004 ±0.051) | 666 |
| [Block Potion](../potions/block-potion.md) | -0.35 ±0.11 | (-0.004 ±0.018) | 4,589 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -0.31 ±0.10 | (-0.004 ±0.018) | 4,844 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -0.20 ±0.10 | (-0.004 ±0.019) | 4,966 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -0.18 ±0.12 | (-0.004 ±0.020) | 3,772 |
| [Skill Potion](../potions/skill-potion.md) | -0.17 ±0.09 | (-0.004 ±0.017) | 6,048 |
| [Liquid Memories](../potions/liquid-memories.md) | -0.16 ±0.11 | (-0.003 ±0.017) | 4,281 |

</details>

**More HP lost with it**

![More HP lost with it](charts/orb-walker-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Poison Potion](../potions/poison-potion.md) | +0.15 ±0.12 | (-0.004 ±0.022) | 3,681 |
| [Explosive Potion](../potions/explosive-potion.md) | +0.14 ±0.12 | +0.028 ±0.019 | 3,376 |
| [Ancient Potion](../potions/ancient-potion.md) | +0.14 ±0.11 | (-0.003 ±0.017) | 4,486 |

</details>
