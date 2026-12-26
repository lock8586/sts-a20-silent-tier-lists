# Exordium Thugs

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/exordium-thugs.html)** · hover for exact numbers, sortable tables

**Tier D** · Act 1 hallway fight. Ranked 39 of 68 overall, 2 of 14 among Act 1 hallway fights.

## The short answer

- **It kills 0.19 per 100 fights** at equal HP (0.37 as actually fought, 178 deaths in 48k fights).
- **It takes 9.3% of max HP** on average, over 5.0 turns. The AI drinks 0.28 potions per fight (26% of fights use one or more).
- **HP going in:** under 35% HP it kills 5.76 per 100; at 85%+ it kills 0.04.
- **Goes with less HP lost (relics):** [Meat on the Bone](../relics/meat-on-the-bone.md), [Gambling Chip](../relics/gambling-chip.md), [Thread and Needle](../relics/thread-and-needle.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Essence of Steel](../potions/essence-of-steel.md).

## HP going in

![HP going in](charts/exordium-thugs-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 5.76 | 6.8% | 0.30 | 2,154 |
| 35-59% | 0.32 | 8.2% | 0.22 | 10k |
| 60-84% | 0.07 | 9.4% | 0.28 | 24k |
| 85%+ | 0.04 | 10.3% | 0.33 | 12k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/exordium-thugs-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 4 | 0.30 | 16.3% | 5.8 | 2,331 |
| 5 | 0.39 | 15.2% | 5.7 | 5,411 |
| 6 | 0.46 | 13.6% | 5.7 | 435 |
| 7 | 0.25 | 12.0% | 5.5 | 5,235 |
| 8 | 0.69 | 10.8% | 5.3 | 4,188 |
| 10 | 0.40 | 9.0% | 5.1 | 4,702 |
| 11 | 0.52 | 7.9% | 4.9 | 5,798 |
| 12 | 0.39 | 6.9% | 4.8 | 5,902 |
| 13 | 0.19 | 6.0% | 4.7 | 5,865 |
| 14 | 0.28 | 5.7% | 4.5 | 8,329 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/exordium-thugs-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Weak Potion](../potions/weak-potion.md) | 785 | 1.6% |
| [Explosive Potion](../potions/explosive-potion.md) | 766 | 1.6% |
| [Regen Potion](../potions/regen-potion.md) | 716 | 1.5% |
| [Speed Potion](../potions/speed-potion.md) | 707 | 1.5% |
| [Block Potion](../potions/block-potion.md) | 652 | 1.4% |
| [Energy Potion](../potions/energy-potion.md) | 618 | 1.3% |
| [Essence of Steel](../potions/essence-of-steel.md) | 607 | 1.3% |
| [Dexterity Potion](../potions/dexterity-potion.md) | 596 | 1.2% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/exordium-thugs-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Meat on the Bone](../relics/meat-on-the-bone.md) | -4.43 ±0.83 | (-0.030 ±0.295) | 751 |
| [Gambling Chip](../relics/gambling-chip.md) | -3.62 ±1.15 | (-0.394 ±0.617) | 389 |
| [Thread and Needle](../relics/thread-and-needle.md) | -3.54 ±1.17 | (-0.257 ±0.502) | 388 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -3.50 ±1.23 | (-0.110 ±0.667) | 341 |
| [Ninja Scroll](../relics/ninja-scroll.md) | -3.39 ±0.88 | (-0.203 ±0.450) | 671 |
| [Tough Bandages](../relics/tough-bandages.md) | -2.79 ±1.09 | (+0.112 ±0.538) | 443 |
| [Anchor](../relics/anchor.md) | -2.73 ±0.78 | (-0.123 ±0.400) | 861 |
| [Dead Branch](../relics/dead-branch.md) | -2.50 ±1.21 | (-0.251 ±0.511) | 358 |

</details>

**More HP lost with it**

![More HP lost with it](charts/exordium-thugs-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Bottled Flame](../relics/bottled-flame.md) | +3.93 ±1.75 | (+0.050 ±1.206) | 156 |
| [Wing Boots](../relics/wing-boots.md) | +2.28 ±1.52 | (-0.383 ±0.798) | 224 |
| [Girya](../relics/girya.md) | +2.14 ±1.25 | (+0.655 ±0.823) | 323 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +1.99 ±1.35 | (+0.423 ±0.646) | 278 |
| [Blue Candle](../relics/blue-candle.md) | +1.87 ±0.86 | (+0.114 ±0.520) | 680 |
| [Blood Vial](../relics/blood-vial.md) | +1.67 ±0.77 | (+0.136 ±0.305) | 888 |
| [Potion Belt](../relics/potion-belt.md) | +1.61 ±0.73 | (+0.084 ±0.423) | 957 |
| [Meal Ticket](../relics/meal-ticket.md) | +1.42 ±0.79 | (+0.242 ±0.406) | 845 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/exordium-thugs-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -11.66 ±0.75 | (-0.087 ±0.455) | 935 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -9.16 ±1.48 | (-0.346 ±0.745) | 236 |
| [Essence of Steel](../potions/essence-of-steel.md) | -2.80 ±0.63 | (-0.167 ±0.323) | 1,377 |
| [Block Potion](../potions/block-potion.md) | -2.70 ±0.51 | -0.259 ±0.257 | 2,064 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -1.84 ±0.55 | -0.361 ±0.278 | 1,746 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -1.80 ±0.71 | (-0.253 ±0.401) | 1,038 |
| [Dexterity Potion](../potions/dexterity-potion.md) | -1.74 ±0.55 | (-0.260 ±0.264) | 1,752 |
| [Explosive Potion](../potions/explosive-potion.md) | -1.46 ±0.49 | (+0.060 ±0.259) | 2,256 |

</details>

**More HP lost with it**

![More HP lost with it](charts/exordium-thugs-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Liquid Bronze](../potions/liquid-bronze.md) | +0.69 ±0.64 | (+0.253 ±0.328) | 1,309 |
| [Ancient Potion](../potions/ancient-potion.md) | +0.63 ±0.60 | (-0.127 ±0.291) | 1,484 |

</details>
