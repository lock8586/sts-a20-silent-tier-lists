# The Joust

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/the-joust.html)** · hover for exact numbers, sortable tables

**Tier F**, ranked 47 of 50. Running into it is worth -3.07 ±1.09 Heart wins per 100 runs, against running into another event (4,000 visits).

**Where:** Act 2; needs 50+ gold.

## The short answer

- **Clicks:** **Murderer** 87% (3,492), **Owner** 13% (522).

## What each button does

Bet on a fight.

- **Murderer:** Bet 50 gold on the likely winner.
- **Owner:** Bet 50 gold on the long shot, which pays more.

On average a visit changes HP by 0.0, max HP by 0.0 and gold by +20 (up to the event's last button), and the deck by 0.00 cards (from arrival to the next floor). 4,014 visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Murderer | 0.0 | 0.0 | -50 | 0.00 | 0.00 | – | 3,492 |
| Owner | 0.0 | 0.0 | -50 | 0.00 | 0.00 | – | 522 |

</details>

## What the AI clicks

### Murderer / Owner

![Murderer / Owner](charts/the-joust-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Times clicked | Share |
|---|---:|---:|
| Murderer | 3,492 | 87.0% |
| Owner | 522 | 13.0% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Murderer / Owner](charts/the-joust-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Murderer | Owner | n screens |
|---|---:|---:|---:|
| Act 2 | 87% | 13% | 4,014 |
| HP under 35% | 66% | 34% | 175 |
| HP 35-59% | 73% | 27% | 509 |
| HP 60-84% | 86% | 14% | 1,798 |
| HP 85%+ | 95% | 5% | 1,532 |
| Gold under 75 | 83% | 17% | 384 |
| Gold 75-199 | 87% | 13% | 1,993 |
| Gold 200+ | 88% | 12% | 1,637 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Murderer / Owner

**Murderer / Owner:** the AI presses Murderer 87% of the time. Matched on the state, Murderer goes with +15.91 ±3.94 more wins per 100 than the other buttons.

![Murderer / Owner](charts/the-joust-by-button.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Murderer | +15.91 ±3.94 | 87.0% | 4,014 | 85.2% |
| Owner | -15.91 ±3.94 | 13.0% | 4,014 | 63.8% |

</details>

## Running into it

![Running into it](charts/the-joust-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | F | -3.07 ±1.09 | 4,000 |
| First half of the act | – | -3.18 ±1.35 | 2,800 |
| Second half of the act | – | -2.80 ±1.84 | 1,200 |
| HP under 35% | – | -10.84 ±7.44 | 171 |
| HP 35-59% | – | -6.16 ±3.82 | 506 |
| HP 60-84% | – | -2.26 ±1.67 | 1,798 |
| HP 85%+ | – | -2.21 ±1.46 | 1,525 |
| Gold 50-74 | – | -4.49 ±3.54 | 381 |
| Gold 75-149 | – | -2.73 ±1.95 | 1,226 |
| Gold 150-299 | – | -2.85 ±1.59 | 1,887 |
| Gold 300+ | – | -3.68 ±3.17 | 506 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/the-joust-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Champ](boss-the-champ.md) | -4.25 ±1.93 | 1,327 |  |
| [The Collector](boss-the-collector.md) | -2.29 ±1.89 | 1,331 |  |
| [Bronze Automaton](boss-bronze-automaton.md) | -2.68 ±1.86 | 1,342 |  |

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

![Against the bosses](charts/the-joust-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 2: The Champ | -1.1 ±0.5 | (-0.79 ±0.95) | 1,275 |
| Act 2: The Collector | -0.6 ±0.6 | (-0.86 ±0.94) | 1,280 |
| Act 2: Bronze Automaton | -0.5 ±0.5 | (-0.46 ±0.72) | 1,291 |

</details>
