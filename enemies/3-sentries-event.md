# 3 Sentries (event fight)

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/3-sentries-event.html)** · hover for exact numbers, sortable tables

**Tier C** · Act 1 event fight. Ranked 28 of 68 overall, 3 of 4 among Act 1 event fights.

**Starts from:** [Dead Adventurer](../events/dead-adventurer.md).

## The short answer

- **It kills 0.42 per 100 fights** at equal HP (0.79 as actually fought, 17 deaths in 2,163 fights).
- **It takes 17.4% of max HP** on average, over 8.5 turns. The AI drinks 0.84 potions per fight (69% of fights use one or more).
- **HP going in:** under 35% HP it kills 6.67 per 100; at 85%+ it kills 0.
- **Goes with less HP lost (potions):** [Fire Potion](../potions/fire-potion.md), [Strength Potion](../potions/strength-potion.md).

## HP going in

![HP going in](charts/3-sentries-event-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 6.67 | 10.6% | 0.90 | 90 |
| 35-59% | 0.70 | 13.6% | 0.86 | 430 |
| 60-84% | 0.70 | 18.3% | 0.83 | 1,144 |
| 85%+ | 0 | 19.8% | 0.85 | 499 |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/3-sentries-event-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 7 | 1.10 | 26.4% | 9.8 | 365 |
| 8 | 0.40 | 22.5% | 9.1 | 249 |
| 10 | 0.37 | 19.2% | 8.9 | 272 |
| 11 | 1.63 | 16.1% | 8.3 | 368 |
| 12 | 0.60 | 13.5% | 7.9 | 333 |
| 13 | 0.60 | 12.7% | 7.9 | 331 |
| 14 | 0.41 | 10.3% | 7.5 | 245 |

</details>

## What the AI drinks here

![What the AI drinks here](charts/3-sentries-event-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Fire Potion](../potions/fire-potion.md) | 125 | 5.8% |
| [Attack Potion](../potions/attack-potion.md) | 113 | 5.2% |
| [Flex Potion](../potions/flex-potion.md) | 111 | 5.1% |
| [Strength Potion](../potions/strength-potion.md) | 106 | 4.9% |
| [Power Potion](../potions/power-potion.md) | 105 | 4.9% |
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | 101 | 4.7% |
| [Explosive Potion](../potions/explosive-potion.md) | 100 | 4.6% |
| [Skill Potion](../potions/skill-potion.md) | 86 | 4.0% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random.

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/3-sentries-event-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Fire Potion](../potions/fire-potion.md) | -6.20 ±2.66 | (-0.725 ±1.335) | 161 |
| [Strength Potion](../potions/strength-potion.md) | -2.98 ±2.46 | (-0.120 ±1.222) | 189 |

</details>
