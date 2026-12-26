# The Colosseum

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/the-colosseum.html)** · hover for exact numbers, sortable tables

**Tier A**, ranked 7 of 50. Running into it is worth +2.65 ±0.89 Heart wins per 100 runs, against running into another event (5,663 visits).

**Where:** Act 2; needs the second half of the act.

## The short answer

- **Clicks:** **VICTORY** 86% (8,560), **COWARDICE** 14% (1,391).

## What each button does

A forced fight, then an optional harder one.

- **VICTORY:** Fight a second, much harder battle for two relics and gold.
- **COWARDICE:** Leave.

On average a visit changes HP by -1.0, max HP by 0.0 and gold by 0 (up to the event's last button), and the deck by +0.38 cards (from arrival to the next floor). 5,695 visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| VICTORY | +0.1 | 0.0 | 0 | +0.52 | 1.78 | 0.84% | 8,560 |
| COWARDICE | 0.0 | 0.0 | 0 | 0.00 | 0.00 | 0.00% | 1,391 |

</details>

## What the AI clicks

### COWARDICE / VICTORY

![COWARDICE / VICTORY](charts/the-colosseum-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Times clicked | Share |
|---|---:|---:|
| VICTORY | 8,560 | 86.0% |
| COWARDICE | 1,391 | 14.0% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![COWARDICE / VICTORY](charts/the-colosseum-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | VICTORY | COWARDICE | n screens |
|---|---:|---:|---:|
| Act 2 | 86% | 14% | 9,951 |
| HP under 35% | 70% | 30% | 727 |
| HP 35-59% | 85% | 15% | 1,846 |
| HP 60-84% | 87% | 13% | 4,033 |
| HP 85%+ | 88% | 12% | 3,345 |
| Gold under 75 | 85% | 15% | 2,323 |
| Gold 75-199 | 87% | 13% | 5,235 |
| Gold 200+ | 86% | 14% | 2,393 |

</details>

## What it does with the click

### VICTORY: the card taken afterwards (fight rewards included)

2,188 cards over 4,187 clicks.

![VICTORY: the card taken afterwards (fight rewards included)](charts/the-colosseum-picks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| [Backflip](../cards/backflip.md) | 270 | 6 |
| [Acrobatics](../cards/acrobatics.md) | 255 | 6 |
| [Prepared](../cards/prepared.md) | 204 | 5 |
| [Tactician](../cards/tactician.md) | 144 | 3 |
| [Footwork](../cards/footwork.md) | 143 | 3 |
| [Reflex](../cards/reflex.md) | 126 | 3 |
| [Calculated Gamble](../cards/calculated-gamble.md) | 124 | 3 |
| [Escape Plan](../cards/escape-plan.md) | 117 | 3 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### COWARDICE / VICTORY

**COWARDICE / VICTORY:** the AI presses VICTORY 86% of the time. Matched on the state, VICTORY goes with +2.08 ±1.78 more wins per 100 than the other buttons.

![COWARDICE / VICTORY](charts/the-colosseum-by-button.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| VICTORY | +2.08 ±1.78 | 86.0% | 9,951 | 90.7% |
| COWARDICE | -2.08 ±1.78 | 14.0% | 9,951 | 86.3% |

</details>

## Running into it

![Running into it](charts/the-colosseum-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | A | +2.65 ±0.89 | 5,663 |
| Second half of the act | – | +2.65 ±0.89 | 5,663 |
| HP under 35% | – | (+2.44 ±5.11) | 373 |
| HP 35-59% | – | +3.33 ±2.59 | 1,009 |
| HP 60-84% | – | +2.69 ±1.35 | 2,315 |
| HP 85%+ | – | +2.30 ±1.23 | 1,966 |
| Gold under 35 | – | +6.25 ±3.77 | 436 |
| Gold 35-49 | – | (+3.23 ±4.29) | 292 |
| Gold 50-74 | – | (+2.48 ±2.88) | 598 |
| Gold 75-149 | – | +1.98 ±1.46 | 2,063 |
| Gold 150-299 | – | +2.31 ±1.51 | 1,840 |
| Gold 300+ | – | +3.86 ±3.03 | 434 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/the-colosseum-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Champ](boss-the-champ.md) | +2.52 ±1.59 | 1,836 |  |
| [The Collector](boss-the-collector.md) | +1.93 ±1.57 | 1,919 |  |
| [Bronze Automaton](boss-bronze-automaton.md) | +3.49 ±1.49 | 1,908 |  |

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

![Against the bosses](charts/the-colosseum-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 2: The Champ | +0.8 ±0.4 | (+0.53 ±0.84) | 1,780 |
| Act 2: The Collector | +0.6 ±0.5 | (+0.39 ±0.85) | 1,867 |
| Act 2: Bronze Automaton | +1.0 ±0.4 | +1.02 ±0.63 | 1,873 |

</details>

## Guides that mention it

- **Relics:** 57 guides list it in their Events table ([all relics](../relics/README.md)).
