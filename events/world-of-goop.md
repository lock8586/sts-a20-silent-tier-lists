# World of Goop

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/world-of-goop.html)** · hover for exact numbers, sortable tables

**Tier F**, ranked 43 of 50. Running into it is worth -2.69 ±0.60 Heart wins per 100 runs, against running into another event (19k visits).

**Where:** Act 1.

## The short answer

- **Clicks:** **Gather Gold** 86% (17k), **Leave It** 14% (2,618).

## What each button does

Gold lying in a pool of slime.

- **Gather Gold:** Take damage, gain 75 gold.
- **Leave It:** Lose some gold.

On average a visit changes HP by -9.5, max HP by 0.0 and gold by +59 (up to the event's last button), and the deck by 0.00 cards (from arrival to the next floor). 19k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Gather Gold | -11.0 | 0.0 | +75 | 0.00 | 0.00 | – | 17k |
| Leave It | 0.0 | 0.0 | -42 | 0.00 | 0.00 | – | 2,618 |

</details>

## What the AI clicks

### Gather Gold / Leave It

![Gather Gold / Leave It](charts/world-of-goop-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Times clicked | Share |
|---|---:|---:|
| Gather Gold | 17k | 86.5% |
| Leave It | 2,618 | 13.5% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Gather Gold / Leave It](charts/world-of-goop-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Gather Gold | Leave It | n screens |
|---|---:|---:|---:|
| Act 1 | 86% | 14% | 19k |
| HP under 35% | 39% | 61% | 582 |
| HP 35-59% | 77% | 23% | 2,799 |
| HP 60-84% | 87% | 13% | 8,658 |
| HP 85%+ | 93% | 7% | 7,331 |
| Gold under 75 | 79% | 21% | 5,806 |
| Gold 75-199 | 90% | 10% | 10k |
| Gold 200+ | 87% | 13% | 3,080 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Gather Gold / Leave It

**Gather Gold / Leave It:** the AI presses Gather Gold 86% of the time. Matched on the state, Gather Gold goes with +7.47 ±1.88 more wins per 100 than the other buttons.

![Gather Gold / Leave It](charts/world-of-goop-by-button.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Gather Gold | +7.47 ±1.88 | 86.5% | 19k | 78.9% |
| Leave It | -7.47 ±1.88 | 13.5% | 19k | 69.5% |

</details>

## Running into it

![Running into it](charts/world-of-goop-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | F | -2.69 ±0.60 | 19k |
| First half of the act | – | -2.52 ±0.70 | 14k |
| Second half of the act | – | -3.14 ±1.14 | 5,198 |
| HP under 35% | – | -5.60 ±4.14 | 566 |
| HP 35-59% | – | -4.25 ±1.64 | 2,786 |
| HP 60-84% | – | -3.40 ±0.89 | 8,645 |
| HP 85%+ | – | -1.05 ±0.94 | 7,315 |
| Gold under 35 | – | -2.70 ±1.70 | 2,407 |
| Gold 35-49 | – | (-1.90 ±2.22) | 1,361 |
| Gold 50-74 | – | -2.77 ±1.85 | 2,010 |
| Gold 75-149 | – | -2.23 ±0.90 | 8,494 |
| Gold 150-299 | – | -3.52 ±1.33 | 3,922 |
| Gold 300+ | – | -4.04 ±2.45 | 1,118 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/world-of-goop-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Guardian](boss-the-guardian.md) | -1.19 ±0.90 | 7,056 | yes |
| [Hexaghost](boss-hexaghost.md) | -3.38 ±1.07 | 6,304 |  |
| [Slime Boss](boss-slime-boss.md) | -3.72 ±1.14 | 5,952 | yes |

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

![Against the bosses](charts/world-of-goop-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 1: The Guardian | -0.4 ±0.2 | -0.33 ±0.27 | 6,972 |
| Act 1: Hexaghost | (+0.1 ±0.3) | -1.17 ±0.52 | 6,209 |
| Act 1: Slime Boss | -0.7 ±0.4 | -1.30 ±0.59 | 5,872 |

</details>
