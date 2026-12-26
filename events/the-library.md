# The Library

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/the-library.html)** · hover for exact numbers, sortable tables

**Tier A**, ranked 6 of 50. Running into it is worth +3.16 ±0.52 Heart wins per 100 runs, against running into another event (19k visits).

**Where:** Act 2.

## The short answer

- **Clicks:** **Read** 99% (19k), **Sleep** 1% (222).
- **Read brings in:** Acrobatics 15%, Reflex 12%, Calculated Gamble 11%.

## What each button does

Books and a comfortable chair.

- **Read:** Choose one of 20 cards.
- **Sleep:** Heal.

On average a visit changes HP by +0.2, max HP by 0.0 and gold by 0 (up to the event's last button), and the deck by +0.99 cards (from arrival to the next floor). 19k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Read | 0.0 | 0.0 | 0 | +1.00 | 0.00 | – | 19k |
| Sleep | +13.3 | 0.0 | 0 | 0.00 | 0.00 | – | 222 |

</details>

## What the AI clicks

### Read / Sleep

![Read / Sleep](charts/the-library-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Times clicked | Share |
|---|---:|---:|
| Read | 19k | 98.9% |
| Sleep | 222 | 1.1% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Read / Sleep](charts/the-library-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Read | Sleep | n screens |
|---|---:|---:|---:|
| Act 2 | 99% | 1% | 19k |
| HP under 35% | 81% | 19% | 899 |
| HP 35-59% | 99% | 1% | 2,863 |
| HP 60-84% | 100% | 0% | 8,307 |
| HP 85%+ | 100% | 0% | 7,361 |
| Gold under 75 | 98% | 2% | 4,558 |
| Gold 75-199 | 99% | 1% | 8,239 |
| Gold 200+ | 99% | 1% | 6,633 |

</details>

## What it does with the click

### Read: the card that comes in

19k cards over 19k clicks.

![Read: the card that comes in](charts/the-library-picks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| [Acrobatics](../cards/acrobatics.md) | 2,919 | 15 |
| [Reflex](../cards/reflex.md) | 2,359 | 12 |
| [Calculated Gamble](../cards/calculated-gamble.md) | 2,172 | 11 |
| [Concentrate](../cards/concentrate.md) | 2,033 | 11 |
| [Backflip](../cards/backflip.md) | 2,021 | 11 |
| [Tactician](../cards/tactician.md) | 1,835 | 10 |
| [Well-Laid Plans](../cards/well-laid-plans.md) | 1,546 | 8 |
| [Footwork](../cards/footwork.md) | 1,001 | 5 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Read / Sleep

**Read / Sleep:** the AI presses Read 99% of the time. No button can be shown to do better than the others.

![Read / Sleep](charts/the-library-by-button.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Read | (+5.96 ±6.75) | 98.9% | 19k | 87.8% |
| Sleep | (-5.96 ±6.75) | 1.1% | 19k | 63.5% |

</details>

## Running into it

![Running into it](charts/the-library-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | A | +3.16 ±0.52 | 19k |
| First half of the act | – | +3.47 ±0.62 | 14k |
| Second half of the act | – | +2.29 ±0.93 | 5,204 |
| HP under 35% | – | +6.73 ±3.41 | 879 |
| HP 35-59% | – | +4.30 ±1.66 | 2,844 |
| HP 60-84% | – | +3.25 ±0.81 | 8,295 |
| HP 85%+ | – | +2.22 ±0.69 | 7,344 |
| Gold under 35 | – | +3.36 ±1.83 | 1,828 |
| Gold 35-49 | – | +2.49 ±2.38 | 973 |
| Gold 50-74 | – | +4.07 ±1.73 | 1,720 |
| Gold 75-149 | – | +3.58 ±1.01 | 4,967 |
| Gold 150-299 | – | +3.26 ±0.81 | 7,819 |
| Gold 300+ | – | (+1.08 ±1.60) | 2,055 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/the-library-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Champ](boss-the-champ.md) | +2.60 ±0.91 | 6,322 |  |
| [The Collector](boss-the-collector.md) | +3.06 ±0.92 | 6,313 |  |
| [Bronze Automaton](boss-bronze-automaton.md) | +3.77 ±0.87 | 6,727 |  |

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

![Against the bosses](charts/the-library-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 2: The Champ | +0.6 ±0.2 | +0.87 ±0.46 | 6,180 |
| Act 2: The Collector | +0.9 ±0.3 | +0.79 ±0.47 | 6,185 |
| Act 2: Bronze Automaton | +0.6 ±0.2 | +0.64 ±0.34 | 6,610 |

</details>

## Guides that mention it

- **Cards:** 18 guides list it in their Events table ([all cards](../cards/README.md)).
