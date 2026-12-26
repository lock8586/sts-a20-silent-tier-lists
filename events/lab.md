# Lab

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/lab.html)** · hover for exact numbers, sortable tables

**Tier D**, ranked 32 of 50. Running into it is worth -1.33 ±0.57 Heart wins per 100 runs, against running into another event (15k visits).

**Where:** Any act.

## What each button does

Potions on a table.

- **Search:** Collect potions.

On average a visit changes HP by 0.0, max HP by 0.0 and gold by 0 (up to the event's last button), and the deck by 0.00 cards (from arrival to the next floor). 15k visits.

## What the AI clicks

There is only one thing to press here, so there is no choice to study.

## Running into it

![Running into it](charts/lab-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | D | -1.33 ±0.57 | 15k |
| Act 1 | – | -1.28 ±1.11 | 5,289 |
| Act 2 | – | (-0.81 ±1.03) | 4,603 |
| Act 3 | – | -1.86 ±0.79 | 4,966 |
| First half of the act | – | -1.70 ±0.69 | 10k |
| Second half of the act | – | (-0.46 ±1.01) | 4,508 |
| HP under 35% | – | (-2.45 ±4.88) | 398 |
| HP 35-59% | – | (+0.59 ±2.15) | 1,558 |
| HP 60-84% | – | -1.65 ±1.04 | 5,435 |
| HP 85%+ | – | -1.43 ±0.69 | 7,467 |
| Gold under 35 | – | (+0.79 ±1.96) | 1,477 |
| Gold 35-49 | – | (-0.35 ±2.59) | 832 |
| Gold 50-74 | – | (-0.49 ±2.15) | 1,206 |
| Gold 75-149 | – | (-0.74 ±1.08) | 4,413 |
| Gold 150-299 | – | -2.04 ±0.92 | 5,237 |
| Gold 300+ | – | -3.52 ±1.52 | 1,693 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/lab-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Guardian](boss-the-guardian.md) | (-1.58 ±1.68) | 1,926 |  |
| [Hexaghost](boss-hexaghost.md) | (-1.29 ±2.01) | 1,685 |  |
| [Slime Boss](boss-slime-boss.md) | (-0.92 ±2.10) | 1,678 |  |
| [The Champ](boss-the-champ.md) | (-0.78 ±1.76) | 1,568 |  |
| [The Collector](boss-the-collector.md) | (-0.62 ±1.83) | 1,513 |  |
| [Bronze Automaton](boss-bronze-automaton.md) | (-1.04 ±1.76) | 1,522 |  |
| [Awakened One](boss-awakened-one.md) | (-0.68 ±1.38) | 1,630 | yes |
| [Time Eater](boss-time-eater.md) | -2.35 ±1.41 | 1,640 |  |
| [Donu and Deca](boss-donu-and-deca.md) | -2.51 ±1.34 | 1,696 |  |

</details>

## Synergies and anti-synergies

**Is it better or worse to run into with what you already hold?** Numbers are extra Heart wins per 100 visits.

- **With it:** what drawing this event is worth to runs already holding that card or relic.
- **Without:** what it is worth to runs not holding it.
- **Better or worse than expected** ("Difference" in the table): how far "With it" is from what you would expect if the two did not interact. Plus is a synergy, minus is a clash.

"Expected" is not the same as "Without", because runs that lose more often have more to gain. These are strong hints, not proof ([how they are picked](../METHOD.md#event-guides)).

**Better with**

No card or relic passes the bar.

**Worse with**

No card or relic passes the bar.

Runs holding something can also differ in other ways (a bigger deck, another plan).

## Against the bosses

The act's boss after drawing this event, against runs that could have drawn it. Which boss a run meets is random. Positive is good. Only runs that reached the boss count.

![Against the bosses](charts/lab-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 1: The Guardian | (-0.2 ±0.4) | (-0.12 ±0.50) | 1,916 |
| Act 1: Hexaghost | (0.0 ±0.6) | (+0.46 ±0.99) | 1,669 |
| Act 1: Slime Boss | (+0.5 ±0.7) | (+0.59 ±1.09) | 1,672 |
| Act 2: The Champ | -0.6 ±0.5 | (-0.63 ±0.88) | 1,525 |
| Act 2: The Collector | (-0.5 ±0.5) | (+0.19 ±0.92) | 1,475 |
| Act 2: Bronze Automaton | (-0.2 ±0.4) | (-0.16 ±0.69) | 1,494 |
| Act 3: Awakened One | -0.2 ±0.2 | (-0.19 ±0.24) | 3,266 |
| Act 3: Time Eater | -1.1 ±0.4 | (-0.34 ±0.57) | 3,268 |
| Act 3: Donu and Deca | -0.5 ±0.2 | (-0.22 ±0.24) | 3,311 |

</details>
