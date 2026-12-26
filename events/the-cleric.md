# The Cleric

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/the-cleric.html)** · hover for exact numbers, sortable tables

**Tier C**, ranked 30 of 50. Running into it is worth (-0.45 ±0.64) Heart wins per 100 runs, against running into another event (17k visits).

**Where:** Act 1; needs 35+ gold.

## The short answer

- **Clicks:** **Purify** 50% (7,875), **Heal** 41% (6,371), **Leave** 9% (1,436).
- **Clicks:** **Heal** 76% (934), **Leave** 24% (297).
- **Purify takes out:** Strike 89%, Doubt 4%, Pain 2%.

## What each button does

A healer who works for gold.

- **Heal:** Pay 35 gold, heal a quarter of max HP.
- **Purify:** Pay 75 gold, remove a card.
- **Leave:** Nothing.

On average a visit changes HP by +6.4, max HP by 0.0 and gold by -50 (up to the event's last button), and the deck by -0.47 cards (from arrival to the next floor). 17k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Purify | 0.0 | 0.0 | -75 | -1.00 | 0.00 | – | 7,875 |
| Heal | +14.7 | 0.0 | -35 | 0.00 | 0.00 | – | 7,305 |
| Leave | 0.0 | 0.0 | 0 | 0.00 | 0.00 | – | 1,733 |

</details>

## What the AI clicks

### Heal / Leave / Purify

![Heal / Leave / Purify](charts/the-cleric-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 1 | Times clicked | Share |
|---|---:|---:|
| Purify | 7,875 | 50.2% |
| Heal | 6,371 | 40.6% |
| Leave | 1,436 | 9.2% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Heal / Leave / Purify](charts/the-cleric-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Purify | Heal | Leave | n screens |
|---|---:|---:|---:|---:|
| Act 1 | 50% | 41% | 9% | 16k |
| HP under 35% | 14% | 86% | 0% | 580 |
| HP 35-59% | 29% | 71% | 0% | 2,466 |
| HP 60-84% | 45% | 53% | 2% | 7,136 |
| HP 85%+ | 71% | 6% | 24% | 5,500 |
| Gold under 75 | 0% | 72% | 28% | 1,847 |
| Gold 75-199 | 56% | 35% | 8% | 10k |
| Gold 200+ | 58% | 40% | 2% | 3,388 |

</details>

### Heal / Leave

![Heal / Leave](charts/the-cleric-clicks-heal-leave.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 2 | Times clicked | Share |
|---|---:|---:|
| Heal | 934 | 75.9% |
| Leave | 297 | 24.1% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Heal / Leave](charts/the-cleric-switch-heal-leave.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Heal | Leave | n screens |
|---|---:|---:|---:|
| Act 1 | 76% | 24% | 1,231 |
| HP under 35% | 100% | 0% | 31 |
| HP 35-59% | 100% | 0% | 159 |
| HP 60-84% | 96% | 4% | 546 |
| HP 85%+ | 44% | 56% | 495 |
| Gold under 75 | 76% | 24% | 1,231 |

</details>

## What it does with the click

### Purify: the card it takes out

7,872 cards over 7,872 clicks.

![Purify: the card it takes out](charts/the-cleric-picks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| [Strike](../cards/strike.md) | 6,973 | 89 |
| Doubt | 326 | 4 |
| Pain | 130 | 2 |
| Regret | 94 | 1 |
| Normality | 60 | 1 |
| Injury | 51 | 1 |
| Parasite | 46 | 1 |
| Decay | 46 | 1 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Heal / Leave / Purify

**Heal / Leave / Purify:** the AI presses Purify 50% of the time. Matched on the state, Purify goes with +5.63 ±1.55 more wins per 100 than the other buttons.

![Heal / Leave / Purify](charts/the-cleric-by-button-screen-1.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 1 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Purify | +5.63 ±1.55 | 50.2% | 16k | 82.5% |
| Heal | -5.23 ±1.70 | 40.6% | 16k | 76.5% |
| Leave | -3.49 ±2.64 | 9.2% | 16k | 77.1% |

</details>

### Heal / Leave

**Heal / Leave:** the AI presses Heal 76% of the time. No button can be shown to do better than the others.

![Heal / Leave](charts/the-cleric-by-button-screen-2.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 2 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Heal | (-6.01 ±6.96) | 75.9% | 1,231 | 78.6% |
| Leave | (+6.01 ±6.96) | 24.1% | 1,231 | 81.1% |

</details>

## Running into it

![Running into it](charts/the-cleric-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | C | (-0.45 ±0.64) | 17k |
| First half of the act | – | -1.06 ±0.76 | 12k |
| Second half of the act | – | (+1.10 ±1.19) | 4,761 |
| HP under 35% | – | +4.47 ±3.98 | 604 |
| HP 35-59% | – | (+0.20 ±1.68) | 2,616 |
| HP 60-84% | – | (-0.10 ±0.94) | 7,673 |
| HP 85%+ | – | -1.65 ±1.04 | 5,982 |
| Gold 35-49 | – | (-1.20 ±2.35) | 1,219 |
| Gold 50-74 | – | -1.96 ±1.93 | 1,834 |
| Gold 75-149 | – | (-0.57 ±0.91) | 8,313 |
| Gold 150-299 | – | (+0.02 ±1.29) | 4,250 |
| Gold 300+ | – | (+1.77 ±2.36) | 1,259 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/the-cleric-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Guardian](boss-the-guardian.md) | (+0.24 ±0.98) | 6,077 |  |
| [Hexaghost](boss-hexaghost.md) | (-0.10 ±1.15) | 5,453 |  |
| [Slime Boss](boss-slime-boss.md) | -1.59 ±1.21 | 5,345 | yes |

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

![Against the bosses](charts/the-cleric-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 1: The Guardian | (-0.1 ±0.2) | (+0.20 ±0.29) | 6,008 |
| Act 1: Hexaghost | -0.9 ±0.3 | (-0.14 ±0.56) | 5,412 |
| Act 1: Slime Boss | -1.1 ±0.4 | (-0.61 ±0.63) | 5,302 |

</details>
