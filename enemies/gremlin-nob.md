# Gremlin Nob

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/gremlin-nob.html)** · hover for exact numbers, sortable tables

**Tier A** · Act 1 elite. Ranked 9 of 68 overall, 1 of 3 among Act 1 elites.

## The short answer

- **It kills 1.48 per 100 fights** at equal HP (1.57 as actually fought, 1,027 deaths in 65k fights).
- **It takes 18.8% of max HP** on average, over 3.5 turns. The AI drinks 1.01 potions per fight (77% of fights use one or more).
- **HP going in:** under 35% HP it kills 15.27 per 100; at 85%+ it kills 0.65.
- **Goes with less HP lost (relics):** [Preserved Insect](../relics/preserved-insect.md), [Neow's Lament](../relics/neow-s-lament.md), [Gambling Chip](../relics/gambling-chip.md).
- **Goes with less HP lost (potions):** [Smoke Bomb](../potions/smoke-bomb.md), [Fear Potion](../potions/fear-potion.md), [Flex Potion](../potions/flex-potion.md).

## HP going in

![HP going in](charts/gremlin-nob-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 15.27 | 8.6% | 1.06 | 753 |
| 35-59% | 4.34 | 13.3% | 0.97 | 7,703 |
| 60-84% | 1.29 | 17.6% | 1.02 | 33k |
| 85%+ | 0.65 | 22.5% | 1.01 | 24k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/gremlin-nob-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 6 | 2.99 | 22.6% | 3.3 | 6,296 |
| 7 | 1.61 | 25.0% | 3.6 | 11k |
| 8 | 2.47 | 22.3% | 3.5 | 4,572 |
| 10 | 1.90 | 20.6% | 3.6 | 9,177 |
| 11 | 1.30 | 18.4% | 3.5 | 7,287 |
| 12 | 1.28 | 16.2% | 3.5 | 7,995 |
| 13 | 0.92 | 14.1% | 3.4 | 8,191 |
| 14 | 0.92 | 12.6% | 3.3 | 11k |

</details>

## What the AI drinks here

![What the AI drinks here](charts/gremlin-nob-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Fear Potion](../potions/fear-potion.md) | 4,677 | 7.1% |
| [Fire Potion](../potions/fire-potion.md) | 4,391 | 6.7% |
| [Strength Potion](../potions/strength-potion.md) | 4,274 | 6.5% |
| [Flex Potion](../potions/flex-potion.md) | 4,201 | 6.4% |
| [Attack Potion](../potions/attack-potion.md) | 4,160 | 6.4% |
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | 3,885 | 5.9% |
| [Poison Potion](../potions/poison-potion.md) | 3,457 | 5.3% |
| [Colorless Potion](../potions/colorless-potion.md) | 3,162 | 4.8% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/gremlin-nob-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Preserved Insect](../relics/preserved-insect.md) | -9.00 ±1.02 | -1.116 ±0.612 | 1,619 |
| [Neow's Lament](../relics/neow-s-lament.md) | -8.50 ±0.69 | (-0.335 ±0.354) | 4,484 |
| [Gambling Chip](../relics/gambling-chip.md) | -8.24 ±1.81 | -1.110 ±0.985 | 517 |
| [Captain's Wheel](../relics/captain-s-wheel.md) | -5.57 ±1.84 | -1.207 ±1.062 | 482 |
| [Ninja Scroll](../relics/ninja-scroll.md) | -5.55 ±1.24 | (-0.625 ±0.665) | 1,111 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | -5.33 ±1.24 | (-0.104 ±0.655) | 1,138 |
| [Dead Branch](../relics/dead-branch.md) | -5.32 ±1.74 | (+0.157 ±0.959) | 578 |
| [Fossilized Helix](../relics/fossilized-helix.md) | -5.31 ±1.87 | (-0.671 ±1.011) | 487 |

</details>

**More HP lost with it**

![More HP lost with it](charts/gremlin-nob-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [The Specimen](../relics/the-specimen.md) | +6.19 ±3.12 | +4.006 ±1.858 | 177 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | +4.61 ±2.09 | (+1.043 ±1.275) | 377 |
| [Bottled Flame](../relics/bottled-flame.md) | +4.39 ±2.86 | +2.187 ±1.705 | 193 |
| [Bottled Tornado](../relics/bottled-tornado.md) | +3.98 ±1.94 | (+0.342 ±1.041) | 444 |
| [Stone Calendar](../relics/stone-calendar.md) | +3.52 ±1.87 | (+0.848 ±1.039) | 489 |
| [Darkstone Periapt](../relics/darkstone-periapt.md) | +3.11 ±1.42 | (+0.388 ±0.815) | 827 |
| [Pantograph](../relics/pantograph.md) | +2.81 ±1.45 | (+0.527 ±0.838) | 780 |
| [Singing Bowl](../relics/singing-bowl.md) | +2.76 ±1.40 | (-0.033 ±0.735) | 869 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/gremlin-nob-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Smoke Bomb](../potions/smoke-bomb.md) | -19.35 ±2.06 | -1.828 ±1.278 | 417 |
| [Fear Potion](../potions/fear-potion.md) | -9.00 ±0.61 | -1.175 ±0.368 | 5,135 |
| [Flex Potion](../potions/flex-potion.md) | -7.52 ±0.59 | -0.953 ±0.359 | 5,408 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -6.99 ±0.97 | -1.447 ±0.629 | 1,805 |
| [Attack Potion](../potions/attack-potion.md) | -5.94 ±0.59 | -0.912 ±0.359 | 5,420 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -5.88 ±0.78 | -0.739 ±0.476 | 2,936 |
| [Cunning Potion](../potions/cunning-potion.md) | -5.65 ±0.71 | -1.038 ±0.438 | 3,549 |
| [Entropic Brew](../potions/entropic-brew.md) | -5.61 ±2.67 | (-0.948 ±1.720) | 231 |

</details>

**More HP lost with it**

![More HP lost with it](charts/gremlin-nob-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Liquid Bronze](../potions/liquid-bronze.md) | +7.65 ±1.04 | +0.978 ±0.571 | 1,672 |
| [Dexterity Potion](../potions/dexterity-potion.md) | +7.11 ±0.92 | +0.866 ±0.500 | 2,152 |
| [Fairy in a Bottle](../potions/fairy-in-a-bottle.md) | +7.06 ±0.77 | -1.932 ±0.545 | 2,808 |
| [Weak Potion](../potions/weak-potion.md) | +6.15 ±1.01 | (+0.256 ±0.582) | 1,777 |
| [Cultist Potion](../potions/cultist-potion.md) | +4.87 ±1.01 | (+0.174 ±0.577) | 1,750 |
| [Speed Potion](../potions/speed-potion.md) | +3.35 ±0.93 | (+0.473 ±0.511) | 2,116 |
| [Essence of Steel](../potions/essence-of-steel.md) | +2.91 ±1.01 | (+0.163 ±0.589) | 1,775 |
| [Explosive Potion](../potions/explosive-potion.md) | +1.61 ±0.75 | (+0.202 ±0.420) | 3,356 |

</details>
