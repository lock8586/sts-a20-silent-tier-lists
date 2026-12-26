# Winding Halls

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/winding-halls.html)** · hover for exact numbers, sortable tables

**Tier D**, ranked 36 of 50. Running into it is worth -1.86 ±0.31 Heart wins per 100 runs, against running into another event (36k visits).

**Where:** Act 3.

## The short answer

- **Clicks:** **Retrace Your Steps** 96% (35k), **Focus** 4% (1,611), Embrace Madness 1 times.

## What each button does

A maze with no good way out.

- **Embrace Madness:** Take damage, gain two Madness cards.
- **Focus:** Heal, and get the Writhe curse.
- **Retrace Your Steps:** Lose 5% of max HP.

On average a visit changes HP by -0.8, max HP by -3.2 and gold by 0 (up to the event's last button), and the deck by 0.00 cards (from arrival to the next floor). 36k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Retrace Your Steps | -1.1 | -3.3 | 0 | 0.00 | 0.00 | – | 35k |
| Focus | +5.9 | 0.0 | 0 | +0.03 | 0.00 | – | 1,611 |

</details>

## What the AI clicks

### Embrace Madness / Focus / Retrace Your Steps

![Embrace Madness / Focus / Retrace Your Steps](charts/winding-halls-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Times clicked | Share |
|---|---:|---:|
| Retrace Your Steps | 35k | 95.5% |
| Focus | 1,611 | 4.5% |
| Embrace Madness | 1 | 0.0% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Embrace Madness / Focus / Retrace Your Steps](charts/winding-halls-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Retrace Your Steps | Focus | n screens |
|---|---:|---:|---:|
| Act 3 | 96% | 4% | 36k |
| HP under 35% | 75% | 25% | 249 |
| HP 35-59% | 92% | 8% | 800 |
| HP 60-84% | 94% | 6% | 6,928 |
| HP 85%+ | 96% | 4% | 28k |
| Gold under 75 | 95% | 5% | 3,798 |
| Gold 75-199 | 96% | 4% | 14k |
| Gold 200+ | 96% | 4% | 18k |

</details>

- **Focus leans on Omamori**, a relic that blocks curses (here, Writhe). The AI presses Focus in 83.3% of visits once it has picked up Omamori and 0.2% when it has not, so much of what Focus shows comes from runs that paid no curse. The comparisons below do not match on Omamori.

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Embrace Madness / Focus / Retrace Your Steps

**Embrace Madness / Focus / Retrace Your Steps:** the AI presses Retrace Your Steps 96% of the time. Matched on the state, Retrace Your Steps goes with +2.61 ±1.64 more wins per 100 than the other buttons.

![Embrace Madness / Focus / Retrace Your Steps](charts/winding-halls-by-button.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Retrace Your Steps | +2.61 ±1.64 | 95.5% | 36k | 89.6% |
| Focus | -2.62 ±1.64 | 4.5% | 36k | 84.0% |
| Embrace Madness | – | 0.0% | 36k | – |

</details>

## Running into it

![Running into it](charts/winding-halls-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | D | -1.86 ±0.31 | 36k |
| First half of the act | – | -1.68 ±0.38 | 25k |
| Second half of the act | – | -2.29 ±0.54 | 11k |
| HP under 35% | – | (-5.09 ±7.74) | 197 |
| HP 35-59% | – | -3.78 ±3.78 | 722 |
| HP 60-84% | – | -3.88 ±0.96 | 6,864 |
| HP 85%+ | – | -1.33 ±0.31 | 28k |
| Gold under 35 | – | -2.36 ±1.82 | 1,536 |
| Gold 35-49 | – | (-1.75 ±2.38) | 753 |
| Gold 50-74 | – | -2.48 ±1.64 | 1,348 |
| Gold 75-149 | – | -1.84 ±0.68 | 7,442 |
| Gold 150-299 | – | -1.93 ±0.45 | 17k |
| Gold 300+ | – | -1.56 ±0.67 | 7,628 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/winding-halls-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [Awakened One](boss-awakened-one.md) | -1.65 ±0.53 | 12k |  |
| [Time Eater](boss-time-eater.md) | -2.10 ±0.55 | 12k |  |
| [Donu and Deca](boss-donu-and-deca.md) | -1.84 ±0.54 | 12k |  |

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

![Against the bosses](charts/winding-halls-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 3: Awakened One | -0.2 ±0.1 | -0.12 ±0.09 | 24k |
| Act 3: Time Eater | -0.7 ±0.2 | -0.43 ±0.22 | 24k |
| Act 3: Donu and Deca | -0.2 ±0.1 | -0.16 ±0.09 | 24k |

</details>
