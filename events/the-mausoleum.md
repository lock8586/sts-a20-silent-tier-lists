# The Mausoleum

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/the-mausoleum.html)** · hover for exact numbers, sortable tables

**Tier D**, ranked 33 of 50. Running into it is worth -1.52 ±0.52 Heart wins per 100 runs, against running into another event (19k visits).

**Where:** Act 2.

## The short answer

- **Clicks:** **Leave** 96% (18k), **Open Coffin** 4% (780).
- **Open Coffin brings in:** Writhe 100%.

## What each button does

A sealed coffin.

- **Open Coffin:** Gain a relic and the Writhe curse.
- **Leave:** Nothing.

On average a visit changes HP by 0.0, max HP by 0.0 and gold by 0 (up to the event's last button), and the deck by 0.00 cards (from arrival to the next floor). 19k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Leave | 0.0 | 0.0 | 0 | 0.00 | 0.00 | – | 18k |
| Open Coffin | +0.4 | +0.4 | 0 | +0.07 | 1.00 | – | 780 |

</details>

## What the AI clicks

### Leave / Open Coffin

![Leave / Open Coffin](charts/the-mausoleum-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Times clicked | Share |
|---|---:|---:|
| Leave | 18k | 95.9% |
| Open Coffin | 780 | 4.1% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Leave / Open Coffin](charts/the-mausoleum-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Leave | Open Coffin | n screens |
|---|---:|---:|---:|
| Act 2 | 96% | 4% | 19k |
| HP under 35% | 93% | 7% | 794 |
| HP 35-59% | 96% | 4% | 2,741 |
| HP 60-84% | 95% | 5% | 8,282 |
| HP 85%+ | 97% | 3% | 7,389 |
| Gold under 75 | 96% | 4% | 4,529 |
| Gold 75-199 | 96% | 4% | 8,074 |
| Gold 200+ | 96% | 4% | 6,603 |

</details>

- **Open Coffin leans on Omamori**, a relic that blocks curses (here, Writhe). The AI presses Open Coffin in 91.9% of visits once it has picked up Omamori and 0.4% when it has not, so much of what Open Coffin shows comes from runs that paid no curse. The comparisons below do not match on Omamori.

## What it does with the click

### Open Coffin: the card that comes in

51 cards over 777 clicks.

![Open Coffin: the card that comes in](charts/the-mausoleum-picks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| Writhe | 51 | 7 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Leave / Open Coffin

**Leave / Open Coffin:** the AI presses Leave 96% of the time. No button can be shown to do better than the others.

![Leave / Open Coffin](charts/the-mausoleum-by-button.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Leave | (+1.26 ±2.72) | 95.9% | 19k | 83.7% |
| Open Coffin | (-1.26 ±2.72) | 4.1% | 19k | 80.6% |

</details>

## Running into it

![Running into it](charts/the-mausoleum-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | D | -1.52 ±0.52 | 19k |
| First half of the act | – | -1.48 ±0.62 | 14k |
| Second half of the act | – | -1.63 ±0.94 | 4,978 |
| HP under 35% | – | -7.85 ±3.63 | 770 |
| HP 35-59% | – | -2.60 ±1.69 | 2,721 |
| HP 60-84% | – | -1.60 ±0.81 | 8,270 |
| HP 85%+ | – | (-0.43 ±0.69) | 7,373 |
| Gold under 35 | – | -2.63 ±1.82 | 1,804 |
| Gold 35-49 | – | (-1.02 ±2.33) | 996 |
| Gold 50-74 | – | (-0.78 ±1.74) | 1,682 |
| Gold 75-149 | – | -1.76 ±1.00 | 4,891 |
| Gold 150-299 | – | -1.39 ±0.82 | 7,644 |
| Gold 300+ | – | (-1.32 ±1.56) | 2,117 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/the-mausoleum-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Champ](boss-the-champ.md) | -2.08 ±0.90 | 6,398 |  |
| [The Collector](boss-the-collector.md) | -1.39 ±0.92 | 6,269 |  |
| [Bronze Automaton](boss-bronze-automaton.md) | -1.10 ±0.87 | 6,467 |  |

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

![Against the bosses](charts/the-mausoleum-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 2: The Champ | -0.8 ±0.2 | -0.62 ±0.45 | 6,194 |
| Act 2: The Collector | -0.7 ±0.3 | (-0.46 ±0.46) | 6,059 |
| Act 2: Bronze Automaton | -0.5 ±0.2 | -0.41 ±0.33 | 6,281 |

</details>

## Guides that mention it

- **Relics:** 87 guides list it in their Events table ([all relics](../relics/README.md)).
