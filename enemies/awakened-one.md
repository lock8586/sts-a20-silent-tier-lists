# Awakened One

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/awakened-one.html)** · hover for exact numbers, sortable tables

**Tier B** · Act 3 boss. Ranked 22 of 68 overall, 3 of 3 among Act 3 bosses.

## The short answer

- **It kills 0.73 per 100 fights** at equal HP (0.43 as actually fought, 371 deaths in 87k fights).
- **It takes 1.6% of max HP** on average, over 6.8 turns. The AI drinks 0.25 potions per fight (20% of fights use one or more).
- **HP going in:** under 35% HP it kills 14.45 per 100; at 85%+ it kills 0.07.
- **Goes with less HP lost (relics):** [Mark of the Bloom](../relics/mark-of-the-bloom.md), [Bird-Faced Urn](../relics/bird-faced-urn.md), [Tough Bandages](../relics/tough-bandages.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Ghost in a Jar](../potions/ghost-in-a-jar.md), [Gambler's Brew](../potions/gambler-s-brew.md).

## HP going in

![HP going in](charts/awakened-one-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 14.45 | 5.1% | 0.41 | 1,218 |
| 35-59% | 2.86 | 5.4% | 0.39 | 3,007 |
| 60-84% | 0.40 | 2.4% | 0.29 | 15k |
| 85%+ | 0.07 | 1.2% | 0.23 | 68k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/awakened-one-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 50 | 0.25 | 1.5% | 6.8 | 44k |
| 51 | 0.61 | 1.7% | 6.7 | 43k |

</details>

## What the AI drinks here

![What the AI drinks here](charts/awakened-one-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Swift Potion](../potions/swift-potion.md) | 1,466 | 1.7% |
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | 1,338 | 1.5% |
| [Gambler's Brew](../potions/gambler-s-brew.md) | 1,264 | 1.5% |
| [Dexterity Potion](../potions/dexterity-potion.md) | 1,200 | 1.4% |
| [Energy Potion](../potions/energy-potion.md) | 1,070 | 1.2% |
| [Liquid Memories](../potions/liquid-memories.md) | 1,056 | 1.2% |
| [Distilled Chaos](../potions/distilled-chaos.md) | 1,012 | 1.2% |
| [Duplication Potion](../potions/duplication-potion.md) | 917 | 1.1% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/awakened-one-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Mark of the Bloom](../relics/mark-of-the-bloom.md) | -0.91 ±0.11 | -0.301 ±0.096 | 20k |
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -0.87 ±0.20 | (+0.082 ±0.152) | 4,620 |
| [Tough Bandages](../relics/tough-bandages.md) | -0.68 ±0.18 | -0.238 ±0.140 | 5,969 |
| [Coffee Dripper](../relics/coffee-dripper.md) | -0.66 ±0.12 | -0.283 ±0.110 | 19k |
| [Runic Pyramid](../relics/runic-pyramid.md) | -0.59 ±0.11 | -0.144 ±0.089 | 19k |
| [Toxic Egg](../relics/toxic-egg.md) | -0.56 ±0.15 | -0.166 ±0.124 | 9,498 |
| [Kunai](../relics/kunai.md) | -0.49 ±0.14 | -0.236 ±0.120 | 10k |
| [Fossilized Helix](../relics/fossilized-helix.md) | -0.48 ±0.20 | (-0.064 ±0.177) | 4,847 |

</details>

**More HP lost with it**

![More HP lost with it](charts/awakened-one-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Busted Crown](../relics/busted-crown.md) | +1.86 ±0.73 | +0.856 ±0.786 | 441 |
| [Enchiridion](../relics/enchiridion.md) | +1.67 ±0.46 | +0.688 ±0.465 | 1,017 |
| [Cursed Key](../relics/cursed-key.md) | +1.60 ±0.19 | +0.684 ±0.199 | 6,800 |
| [Necronomicon](../relics/necronomicon.md) | +1.57 ±0.51 | +0.549 ±0.548 | 874 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +1.46 ±0.33 | (+0.021 ±0.358) | 2,176 |
| [Calling Bell](../relics/calling-bell.md) | +1.39 ±0.32 | (+0.110 ±0.330) | 2,168 |
| [Dead Branch](../relics/dead-branch.md) | +1.38 ±0.27 | +0.302 ±0.238 | 2,636 |
| [Fusion Hammer](../relics/fusion-hammer.md) | +1.37 ±0.18 | +0.430 ±0.173 | 6,254 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/awakened-one-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -2.77 ±0.48 | (+0.136 ±0.363) | 760 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -0.93 ±0.17 | -0.162 ±0.117 | 7,206 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -0.87 ±0.16 | -0.163 ±0.116 | 8,205 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -0.84 ±0.16 | -0.186 ±0.124 | 7,810 |
| [Swift Potion](../potions/swift-potion.md) | -0.83 ±0.15 | -0.245 ±0.116 | 9,882 |
| [Liquid Memories](../potions/liquid-memories.md) | -0.69 ±0.17 | -0.189 ±0.135 | 6,673 |
| [Dexterity Potion](../potions/dexterity-potion.md) | -0.57 ±0.13 | -0.163 ±0.093 | 14k |
| [Skill Potion](../potions/skill-potion.md) | -0.54 ±0.16 | -0.149 ±0.123 | 8,216 |

</details>

**More HP lost with it**

![More HP lost with it](charts/awakened-one-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Liquid Bronze](../potions/liquid-bronze.md) | +0.67 ±0.36 | (+0.266 ±0.323) | 1,566 |
| [Fear Potion](../potions/fear-potion.md) | +0.57 ±0.38 | +0.470 ±0.321 | 1,331 |
| [Poison Potion](../potions/poison-potion.md) | +0.55 ±0.31 | (-0.021 ±0.266) | 2,127 |
| [Strength Potion](../potions/strength-potion.md) | +0.53 ±0.27 | (+0.094 ±0.233) | 2,717 |
| [Fire Potion](../potions/fire-potion.md) | +0.37 ±0.29 | (+0.051 ±0.242) | 2,407 |
| [Flex Potion](../potions/flex-potion.md) | +0.35 ±0.28 | (-0.135 ±0.245) | 2,569 |
| [Fairy in a Bottle](../potions/fairy-in-a-bottle.md) | +0.17 ±0.12 | -0.396 ±0.115 | 15k |

</details>

## More on this boss

Each [card](../cards/README.md), [relic](../relics/README.md) and [potion](../potions/README.md) page has a table against every boss. Card pages use the same test as above. The relic tables compare runs that were offered the relic with runs that were not, which is a fairer test than the one for relics above. See also [events with Awakened One on the map](../events/boss-awakened-one.md).
