# Wing Statue

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/wing-statue.html)** · hover for exact numbers, sortable tables

**Tier A**, ranked 9 of 50. Running into it is worth +2.23 ±0.60 Heart wins per 100 runs, against running into another event (19k visits).

**Where:** Act 1.

## The short answer

- **Clicks:** **Pray** 98% (10k), **Leave** 2% (174).
- **Clicks:** **Pray** 76% (6,574), **Destroy** 24% (2,034), Leave 17 times.
- **Pray takes out:** Strike 93%, Doubt 2%, Defend 1%.

## What each button does

A statue with a winged shape.

- **Pray:** Take 7 damage, remove a card.
- **Destroy:** Gain 50-80 gold (needs a strong attack card).
- **Leave:** Nothing.

On average a visit changes HP by -6.2, max HP by 0.0 and gold by +7 (up to the event's last button), and the deck by -0.88 cards (from arrival to the next floor). 19k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Pray | -7.0 | 0.0 | 0 | -1.00 | 0.00 | – | 17k |
| Destroy | 0.0 | 0.0 | +65 | 0.00 | 0.00 | – | 2,034 |
| Leave | 0.0 | 0.0 | 0 | 0.00 | 0.00 | – | 191 |

</details>

## What the AI clicks

### Leave / Pray

![Leave / Pray](charts/wing-statue-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 1 | Times clicked | Share |
|---|---:|---:|
| Pray | 10k | 98.4% |
| Leave | 174 | 1.6% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Leave / Pray](charts/wing-statue-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Pray | Leave | n screens |
|---|---:|---:|---:|
| Act 1 | 98% | 2% | 11k |
| HP under 35% | 74% | 26% | 223 |
| HP 35-59% | 96% | 4% | 1,237 |
| HP 60-84% | 99% | 1% | 4,594 |
| HP 85%+ | 100% | 0% | 4,603 |
| Gold under 75 | 98% | 2% | 2,861 |
| Gold 75-199 | 99% | 1% | 5,857 |
| Gold 200+ | 97% | 3% | 1,939 |

</details>

### Destroy / Leave / Pray

![Destroy / Leave / Pray](charts/wing-statue-clicks-destroy-leave-pray.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 2 | Times clicked | Share |
|---|---:|---:|
| Pray | 6,574 | 76.2% |
| Destroy | 2,034 | 23.6% |
| Leave | 17 | 0.2% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Destroy / Leave / Pray](charts/wing-statue-switch-destroy-leave-pray.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Pray | Destroy | n screens |
|---|---:|---:|---:|
| Act 1 | 76% | 24% | 8,625 |
| HP under 35% | 47% | 49% | 369 |
| HP 35-59% | 79% | 21% | 1,452 |
| HP 60-84% | 79% | 21% | 4,077 |
| HP 85%+ | 74% | 26% | 2,727 |
| Gold under 75 | 82% | 18% | 2,699 |
| Gold 75-199 | 71% | 29% | 4,538 |
| Gold 200+ | 81% | 18% | 1,388 |

</details>

## What it does with the click

### Pray: the card it takes out

17k cards over 17k clicks.

![Pray: the card it takes out](charts/wing-statue-picks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| [Strike](../cards/strike.md) | 16k | 93 |
| Doubt | 343 | 2 |
| [Defend](../cards/defend.md) | 110 | 1 |
| Pain | 109 | 1 |
| Regret | 91 | 1 |
| Parasite | 73 | <1 |
| Shame | 68 | <1 |
| Decay | 68 | <1 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Leave / Pray

**Leave / Pray:** the AI presses Pray 98% of the time. Matched on the state, Pray goes with +18.65 ±6.50 more wins per 100 than the other buttons.

![Leave / Pray](charts/wing-statue-by-button-screen-1.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 1 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Pray | +18.65 ±6.50 | 98.4% | 11k | 82.5% |
| Leave | -18.65 ±6.50 | 1.6% | 11k | 60.9% |

</details>

### Destroy / Leave / Pray

**Destroy / Leave / Pray:** the AI presses Pray 76% of the time. Matched on the state, Pray goes with +9.01 ±2.08 more wins per 100 than the other buttons.

![Destroy / Leave / Pray](charts/wing-statue-by-button-screen-2.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 2 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Pray | +9.01 ±2.08 | 76.2% | 8,625 | 83.7% |
| Destroy | -9.00 ±2.08 | 23.6% | 8,625 | 74.3% |
| Leave | – | 0.2% | 8,625 | 64.7% |

</details>

## Running into it

![Running into it](charts/wing-statue-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | A | +2.23 ±0.60 | 19k |
| First half of the act | – | +2.29 ±0.70 | 14k |
| Second half of the act | – | +2.08 ±1.17 | 5,077 |
| HP under 35% | – | (-0.30 ±4.08) | 582 |
| HP 35-59% | – | +2.88 ±1.67 | 2,672 |
| HP 60-84% | – | +2.38 ±0.90 | 8,662 |
| HP 85%+ | – | +2.00 ±0.94 | 7,314 |
| Gold under 35 | – | (+1.33 ±1.69) | 2,410 |
| Gold 35-49 | – | +4.80 ±2.29 | 1,285 |
| Gold 50-74 | – | (+1.72 ±1.95) | 1,838 |
| Gold 75-149 | – | +2.24 ±0.91 | 8,322 |
| Gold 150-299 | – | +2.38 ±1.30 | 4,167 |
| Gold 300+ | – | (+1.55 ±2.38) | 1,208 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/wing-statue-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Guardian](boss-the-guardian.md) | +2.76 ±0.92 | 6,862 |  |
| [Hexaghost](boss-hexaghost.md) | +1.90 ±1.06 | 6,413 |  |
| [Slime Boss](boss-slime-boss.md) | +1.98 ±1.15 | 5,955 |  |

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

![Against the bosses](charts/wing-statue-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 1: The Guardian | +0.8 ±0.2 | (+0.01 ±0.28) | 6,760 |
| Act 1: Hexaghost | +0.8 ±0.3 | (-0.13 ±0.52) | 6,335 |
| Act 1: Slime Boss | (-0.2 ±0.4) | (-0.42 ±0.59) | 5,896 |

</details>

## Guides that mention it

- **Cards:** [Setup](../cards/setup.md), [Strike](../cards/strike.md).
