# Vampires

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/vampires.html)** · hover for exact numbers, sortable tables

**Tier D**, ranked 34 of 50. Running into it is worth -1.52 ±0.52 Heart wins per 100 runs, against running into another event (19k visits).

**Where:** Act 2.

## The short answer

- **Clicks:** **Refuse** 95% (17k), **Accept** 5% (985).
- **Clicks:** **Refuse** 88% (807), **Give the Blood Vial** 12% (110), Accept 3 times.
- **Accept takes out:** Strike 100%.
- **Accept brings in:** Bite 100%.
- **Give the Blood Vial takes out:** Strike 100%.
- **Give the Blood Vial brings in:** Bite 100%.

## What each button does

Vampires offer to share their gift.

- **Accept:** Swap every Strike for five Bites, lose 30% of max HP.
- **Give the Blood Vial:** Get the Bites without losing max HP.
- **Refuse:** Nothing.

On average a visit changes HP by -0.1, max HP by -1.0 and gold by 0 (up to the event's last button), and the deck by +0.05 cards (from arrival to the next floor). 19k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Refuse | 0.0 | 0.0 | 0 | 0.00 | 0.00 | – | 18k |
| Accept | -1.7 | -20.1 | +3 | +0.87 | 0.00 | – | 988 |
| Give the Blood Vial | 0.0 | 0.0 | +1 | +0.91 | 0.00 | – | 110 |

</details>

## What the AI clicks

### Accept / Refuse

![Accept / Refuse](charts/vampires-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 1 | Times clicked | Share |
|---|---:|---:|
| Refuse | 17k | 94.6% |
| Accept | 985 | 5.4% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Accept / Refuse](charts/vampires-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Refuse | Accept | n screens |
|---|---:|---:|---:|
| Act 2 | 95% | 5% | 18k |
| HP under 35% | 75% | 25% | 847 |
| HP 35-59% | 87% | 13% | 2,631 |
| HP 60-84% | 95% | 5% | 8,020 |
| HP 85%+ | 99% | 1% | 6,874 |
| Gold under 75 | 95% | 5% | 4,357 |
| Gold 75-199 | 96% | 4% | 7,710 |
| Gold 200+ | 93% | 7% | 6,305 |

</details>

### Accept / Refuse / Give the Blood Vial

![Accept / Refuse / Give the Blood Vial](charts/vampires-clicks-accept-refuse-give-the-blood-vial.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 2 | Times clicked | Share |
|---|---:|---:|
| Refuse | 807 | 87.7% |
| Give the Blood Vial | 110 | 12.0% |
| Accept | 3 | 0.3% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Accept / Refuse / Give the Blood Vial](charts/vampires-switch-accept-refuse-give-the-blood-vial.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Refuse | Give the Blood Vial | n screens |
|---|---:|---:|---:|
| Act 2 | 88% | 12% | 920 |
| HP under 35% | 62% | 32% | 47 |
| HP 35-59% | 82% | 18% | 127 |
| HP 60-84% | 86% | 14% | 339 |
| HP 85%+ | 94% | 6% | 407 |
| Gold under 75 | 94% | 6% | 216 |
| Gold 75-199 | 90% | 10% | 401 |
| Gold 200+ | 81% | 19% | 303 |

</details>

## What it does with the click

### Accept: the card it takes out

3,994 cards over 967 clicks.

![Accept: the card it takes out](charts/vampires-picks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| [Strike](../cards/strike.md) | 3,994 | 413 |

</details>

### Accept: the card that comes in

4,835 cards over 967 clicks.

![Accept: the card that comes in](charts/vampires-picks-accept-the-card-that-comes-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| Bite | 4,835 | 500 |

</details>

### Give the Blood Vial: the card it takes out

450 cards over 110 clicks.

![Give the Blood Vial: the card it takes out](charts/vampires-picks-give-the-blood-vial-the-card-it-takes-out.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| [Strike](../cards/strike.md) | 450 | 409 |

</details>

### Give the Blood Vial: the card that comes in

550 cards over 110 clicks.

![Give the Blood Vial: the card that comes in](charts/vampires-picks-give-the-blood-vial-the-card-that-comes-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| Bite | 550 | 500 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Accept / Refuse

**Accept / Refuse:** the AI presses Refuse 95% of the time. Matched on the state, Refuse goes with +20.88 ±2.92 more wins per 100 than the other buttons.

![Accept / Refuse](charts/vampires-by-button-screen-1.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 1 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Refuse | +20.88 ±2.92 | 94.6% | 18k | 85.1% |
| Accept | -20.88 ±2.92 | 5.4% | 18k | 56.9% |

</details>

### Accept / Refuse / Give the Blood Vial

**Accept / Refuse / Give the Blood Vial:** the AI presses Refuse 88% of the time. Matched on the state, Refuse goes with +10.65 ±8.41 more wins per 100 than the other buttons.

![Accept / Refuse / Give the Blood Vial](charts/vampires-by-button-screen-2.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 2 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Refuse | +10.65 ±8.41 | 87.7% | 920 | 82.8% |
| Give the Blood Vial | -9.36 ±8.44 | 12.0% | 920 | 71.8% |
| Accept | – | 0.3% | 920 | – |

</details>

## Running into it

![Running into it](charts/vampires-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | D | -1.52 ±0.52 | 19k |
| First half of the act | – | -1.29 ±0.62 | 14k |
| Second half of the act | – | -2.17 ±0.92 | 5,157 |
| HP under 35% | – | -3.92 ±3.43 | 872 |
| HP 35-59% | – | -2.09 ±1.68 | 2,743 |
| HP 60-84% | – | -1.60 ±0.80 | 8,348 |
| HP 85%+ | – | -0.95 ±0.69 | 7,259 |
| Gold under 35 | – | (-1.53 ±1.78) | 1,875 |
| Gold 35-49 | – | (-2.26 ±2.35) | 984 |
| Gold 50-74 | – | -3.41 ±1.75 | 1,670 |
| Gold 75-149 | – | -1.41 ±1.00 | 4,943 |
| Gold 150-299 | – | -1.66 ±0.82 | 7,641 |
| Gold 300+ | – | (+0.54 ±1.56) | 2,109 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/vampires-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Champ](boss-the-champ.md) | -1.53 ±0.91 | 6,331 |  |
| [The Collector](boss-the-collector.md) | -1.61 ±0.91 | 6,331 |  |
| [Bronze Automaton](boss-bronze-automaton.md) | -1.42 ±0.87 | 6,560 |  |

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

![Against the bosses](charts/vampires-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 2: The Champ | -0.5 ±0.2 | (-0.32 ±0.45) | 6,152 |
| Act 2: The Collector | -0.6 ±0.3 | (-0.29 ±0.46) | 6,139 |
| Act 2: Bronze Automaton | -0.5 ±0.2 | (+0.03 ±0.34) | 6,372 |

</details>

## Guides that mention it

- **Relics:** [Blood Vial](../relics/blood-vial.md).
