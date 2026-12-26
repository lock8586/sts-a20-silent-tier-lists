# Masked Bandits

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/masked-bandits.html)** · hover for exact numbers, sortable tables

**Tier A** · Act 2 event fight. Ranked 14 of 68 overall, 2 of 3 among Act 2 event fights.

**Starts from:** [Masked Bandits](../events/masked-bandits.md).

## The short answer

- **It kills 1.03 per 100 fights** at equal HP (1.32 as actually fought, 245 deaths in 19k fights).
- **It takes 10.9% of max HP** on average, over 3.9 turns. The AI drinks 0.84 potions per fight (64% of fights use one or more).
- **HP going in:** under 35% HP it kills 8.58 per 100; at 85%+ it kills 0.32.
- **Goes with less HP lost (relics):** [Pandora's Box](../relics/pandora-s-box.md), [Gambling Chip](../relics/gambling-chip.md), [Tough Bandages](../relics/tough-bandages.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Cunning Potion](../potions/cunning-potion.md), [Fire Potion](../potions/fire-potion.md).

## HP going in

![HP going in](charts/masked-bandits-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 8.58 | 6.2% | 0.90 | 501 |
| 35-59% | 3.07 | 10.9% | 0.86 | 2,414 |
| 60-84% | 1.27 | 12.2% | 0.84 | 8,202 |
| 85%+ | 0.32 | 9.8% | 0.82 | 7,509 |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/masked-bandits-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 19 | 2.67 | 19.1% | 4.2 | 3,299 |
| 20 | 1.92 | 15.2% | 4.1 | 2,917 |
| 21 | 1.25 | 12.1% | 4.0 | 2,641 |
| 22 | 0.57 | 9.4% | 3.9 | 2,435 |
| 23 | 2.11 | 9.8% | 3.8 | 95 |
| 24 | 1.11 | 8.3% | 3.9 | 1,171 |
| 25 | 0.84 | 6.4% | 3.8 | 950 |
| 27 | 0.75 | 5.9% | 3.7 | 938 |
| 28 | 0.50 | 5.0% | 3.7 | 1,198 |
| 29 | 0.38 | 4.5% | 3.7 | 1,058 |
| 30 | 0.61 | 4.2% | 3.6 | 991 |
| 31 | 0.86 | 3.9% | 3.5 | 933 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/masked-bandits-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Attack Potion](../potions/attack-potion.md) | 895 | 4.8% |
| [Fire Potion](../potions/fire-potion.md) | 881 | 4.7% |
| [Flex Potion](../potions/flex-potion.md) | 843 | 4.5% |
| [Explosive Potion](../potions/explosive-potion.md) | 812 | 4.4% |
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | 740 | 4.0% |
| [Colorless Potion](../potions/colorless-potion.md) | 697 | 3.7% |
| [Power Potion](../potions/power-potion.md) | 689 | 3.7% |
| [Skill Potion](../potions/skill-potion.md) | 670 | 3.6% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/masked-bandits-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Pandora's Box](../relics/pandora-s-box.md) | -5.55 ±0.71 | -0.795 ±0.440 | 2,615 |
| [Gambling Chip](../relics/gambling-chip.md) | -4.32 ±1.89 | (-0.977 ±1.085) | 321 |
| [Tough Bandages](../relics/tough-bandages.md) | -4.29 ±1.77 | (-0.424 ±0.864) | 367 |
| [Ninja Scroll](../relics/ninja-scroll.md) | -4.20 ±1.31 | (-0.858 ±0.866) | 673 |
| [Dead Branch](../relics/dead-branch.md) | -4.16 ±1.84 | (-0.512 ±0.977) | 334 |
| [Letter Opener](../relics/letter-opener.md) | -3.39 ±1.28 | (-0.505 ±0.813) | 710 |
| [Mercury Hourglass](../relics/mercury-hourglass.md) | -2.94 ±1.28 | (-0.032 ±0.853) | 706 |
| [Gremlin Horn](../relics/gremlin-horn.md) | -2.84 ±1.27 | (-0.287 ±0.838) | 714 |

</details>

**More HP lost with it**

![More HP lost with it](charts/masked-bandits-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Calling Bell](../relics/calling-bell.md) | +5.52 ±1.82 | +2.547 ±1.373 | 340 |
| [Ectoplasm](../relics/ectoplasm.md) | +4.16 ±2.17 | (+0.378 ±1.650) | 239 |
| [Sozu](../relics/sozu.md) | +3.92 ±1.71 | +1.616 ±1.104 | 395 |
| [Ring of the Serpent](../relics/ring-of-the-serpent.md) | +3.75 ±2.40 | (-1.023 ±1.746) | 193 |
| [Slaver's Collar](../relics/slaver-s-collar.md) | +3.37 ±1.29 | (+0.120 ±0.830) | 692 |
| [Meal Ticket](../relics/meal-ticket.md) | +3.12 ±1.18 | +1.106 ±0.674 | 858 |
| [Dream Catcher](../relics/dream-catcher.md) | +3.10 ±1.20 | (-0.479 ±0.778) | 803 |
| [Blood Vial](../relics/blood-vial.md) | +2.88 ±1.17 | +1.231 ±0.686 | 846 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/masked-bandits-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -9.53 ±1.93 | (+0.018 ±1.460) | 297 |
| [Cunning Potion](../potions/cunning-potion.md) | -4.87 ±1.15 | -1.158 ±0.742 | 890 |
| [Fire Potion](../potions/fire-potion.md) | -4.56 ±0.96 | -0.970 ±0.637 | 1,304 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -4.43 ±1.19 | (-0.696 ±0.750) | 818 |
| [Attack Potion](../potions/attack-potion.md) | -4.34 ±0.96 | -0.787 ±0.655 | 1,280 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -4.22 ±1.12 | -0.768 ±0.747 | 920 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -3.83 ±1.45 | -1.286 ±1.008 | 542 |
| [Explosive Potion](../potions/explosive-potion.md) | -3.56 ±1.07 | -0.957 ±0.711 | 1,027 |

</details>

**More HP lost with it**

![More HP lost with it](charts/masked-bandits-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Fairy in a Bottle](../potions/fairy-in-a-bottle.md) | +2.93 ±0.88 | -0.861 ±0.624 | 1,565 |
| [Weak Potion](../potions/weak-potion.md) | +2.02 ±1.44 | (-0.251 ±0.896) | 561 |

</details>
