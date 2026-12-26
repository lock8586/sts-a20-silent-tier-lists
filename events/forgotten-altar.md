# Forgotten Altar

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/forgotten-altar.html)** · hover for exact numbers, sortable tables

**Tier F**, ranked 50 of 50. Running into it is worth -4.77 ±0.51 Heart wins per 100 runs, against running into another event (20k visits).

**Where:** Act 2.

## The short answer

- **Clicks:** **Sacrifice** 91% (18k), **Desecrate** 9% (1,890).
- **Desecrate brings in:** Decay 100%.

## What each button does

An altar that wants blood or an idol.

- **Offer: Golden Idol:** Swap the Golden Idol for the Bloody Idol.
- **Sacrifice:** Gain 5 max HP, take heavy damage.
- **Desecrate:** Get the Decay curse.

On average a visit changes HP by -16.1, max HP by +4.6 and gold by 0 (up to the event's last button), and the deck by +0.06 cards (from arrival to the next floor). 20k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Sacrifice | -17.8 | +5.0 | 0 | 0.00 | 0.00 | – | 18k |
| Desecrate | +0.3 | +0.3 | 0 | +0.70 | 0.00 | – | 1,890 |

</details>

## What the AI clicks

### Desecrate / Sacrifice

![Desecrate / Sacrifice](charts/forgotten-altar-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Times clicked | Share |
|---|---:|---:|
| Sacrifice | 18k | 90.5% |
| Desecrate | 1,890 | 9.5% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Desecrate / Sacrifice](charts/forgotten-altar-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Sacrifice | Desecrate | n screens |
|---|---:|---:|---:|
| Act 2 | 91% | 9% | 20k |
| HP under 35% | 15% | 85% | 721 |
| HP 35-59% | 70% | 30% | 2,370 |
| HP 60-84% | 95% | 5% | 8,911 |
| HP 85%+ | 99% | 1% | 7,947 |
| Gold under 75 | 89% | 11% | 4,635 |
| Gold 75-199 | 92% | 8% | 8,496 |
| Gold 200+ | 90% | 10% | 6,818 |

</details>

- **Desecrate leans on Omamori**, a relic that blocks curses (here, Decay). The AI presses Desecrate in 67.0% of visits once it has picked up Omamori and 6.8% when it has not, so much of what Desecrate shows comes from runs that paid no curse. The comparisons below do not match on Omamori.

## What it does with the click

### Desecrate: the card that comes in

1,282 cards over 1,840 clicks.

![Desecrate: the card that comes in](charts/forgotten-altar-picks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| Decay | 1,282 | 70 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Desecrate / Sacrifice

**Desecrate / Sacrifice:** the AI presses Sacrifice 91% of the time. Matched on the state, Sacrifice goes with +15.03 ±2.64 more wins per 100 than the other buttons.

![Desecrate / Sacrifice](charts/forgotten-altar-by-button.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Sacrifice | +15.03 ±2.64 | 90.5% | 20k | 83.4% |
| Desecrate | -15.03 ±2.64 | 9.5% | 20k | 54.7% |

</details>

## Running into it

![Running into it](charts/forgotten-altar-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | F | -4.77 ±0.51 | 20k |
| First half of the act | – | -5.38 ±0.61 | 15k |
| Second half of the act | – | -2.99 ±0.91 | 5,227 |
| HP under 35% | – | -12.99 ±3.86 | 685 |
| HP 35-59% | – | -10.92 ±1.86 | 2,356 |
| HP 60-84% | – | -5.00 ±0.78 | 8,893 |
| HP 85%+ | – | -2.08 ±0.66 | 7,926 |
| Gold under 35 | – | -4.18 ±1.76 | 1,897 |
| Gold 35-49 | – | -7.28 ±2.37 | 972 |
| Gold 50-74 | – | -6.06 ±1.73 | 1,707 |
| Gold 75-149 | – | -3.77 ±0.97 | 5,154 |
| Gold 150-299 | – | -5.22 ±0.79 | 8,008 |
| Gold 300+ | – | -3.85 ±1.56 | 2,122 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/forgotten-altar-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Champ](boss-the-champ.md) | -4.96 ±0.88 | 6,634 |  |
| [The Collector](boss-the-collector.md) | -4.90 ±0.90 | 6,495 |  |
| [Bronze Automaton](boss-bronze-automaton.md) | -4.45 ±0.85 | 6,731 |  |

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

![Against the bosses](charts/forgotten-altar-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 2: The Champ | -0.9 ±0.2 | -1.61 ±0.44 | 6,297 |
| Act 2: The Collector | -1.5 ±0.3 | -1.97 ±0.45 | 6,159 |
| Act 2: Bronze Automaton | -1.0 ±0.2 | -1.14 ±0.33 | 6,438 |

</details>
