# Masked Bandits

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/masked-bandits.html)** · hover for exact numbers, sortable tables

**Tier C**, ranked 26 of 50. Running into it is worth (-0.21 ±0.52) Heart wins per 100 runs, against running into another event (19k visits).

**Where:** Act 2.

## The short answer

- **Clicks:** **Fight!** 95% (19k), **Pay** 5% (915).

## What each button does

Bandits block the way.

- **Pay:** Give them all your gold.
- **Fight!:** Fight them for gold and the Red Mask relic.

On average a visit changes HP by +0.1, max HP by 0.0 and gold by -6 (up to the event's last button), and the deck by +0.52 cards (from arrival to the next floor). 20k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Fight! | +0.1 | 0.0 | 0 | +0.56 | 0.99 | 1.32% | 19k |
| Pay | 0.0 | 0.0 | -138 | 0.00 | 0.00 | – | 915 |

</details>

## What the AI clicks

### Fight! / Pay

![Fight! / Pay](charts/masked-bandits-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Times clicked | Share |
|---|---:|---:|
| Fight! | 19k | 95.3% |
| Pay | 915 | 4.7% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Fight! / Pay](charts/masked-bandits-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Fight! | Pay | n screens |
|---|---:|---:|---:|
| Act 2 | 95% | 5% | 20k |
| HP under 35% | 64% | 36% | 787 |
| HP 35-59% | 88% | 12% | 2,746 |
| HP 60-84% | 97% | 3% | 8,512 |
| HP 85%+ | 99% | 1% | 7,496 |
| Gold under 75 | 93% | 7% | 4,640 |
| Gold 75-199 | 96% | 4% | 8,253 |
| Gold 200+ | 96% | 4% | 6,648 |

</details>

## What it does with the click

### Fight!: the card taken afterwards (fight rewards included)

10k cards over 18k clicks.

![Fight!: the card taken afterwards (fight rewards included)](charts/masked-bandits-picks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| [Backflip](../cards/backflip.md) | 1,313 | 7 |
| [Acrobatics](../cards/acrobatics.md) | 1,224 | 7 |
| [Prepared](../cards/prepared.md) | 1,033 | 6 |
| [Calculated Gamble](../cards/calculated-gamble.md) | 546 | 3 |
| [Reflex](../cards/reflex.md) | 537 | 3 |
| [Tactician](../cards/tactician.md) | 507 | 3 |
| [Escape Plan](../cards/escape-plan.md) | 488 | 3 |
| [Footwork](../cards/footwork.md) | 454 | 2 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Fight! / Pay

**Fight! / Pay:** the AI presses Fight! 95% of the time. Matched on the state, Fight! goes with +24.88 ±3.16 more wins per 100 than the other buttons.

![Fight! / Pay](charts/masked-bandits-by-button.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Fight! | +24.88 ±3.16 | 95.3% | 20k | 86.3% |
| Pay | -24.88 ±3.16 | 4.7% | 20k | 49.7% |

</details>

## Running into it

![Running into it](charts/masked-bandits-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | C | (-0.21 ±0.52) | 19k |
| First half of the act | – | -0.78 ±0.62 | 14k |
| Second half of the act | – | +1.40 ±0.93 | 5,179 |
| HP under 35% | – | -4.23 ±3.73 | 748 |
| HP 35-59% | – | -2.66 ±1.70 | 2,728 |
| HP 60-84% | – | (+0.27 ±0.80) | 8,493 |
| HP 85%+ | – | (+0.49 ±0.68) | 7,480 |
| Gold under 35 | – | (+1.07 ±1.80) | 1,796 |
| Gold 35-49 | – | (+0.57 ±2.28) | 1,061 |
| Gold 50-74 | – | (+0.93 ±1.73) | 1,722 |
| Gold 75-149 | – | (+0.01 ±1.00) | 5,000 |
| Gold 150-299 | – | -0.83 ±0.81 | 7,846 |
| Gold 300+ | – | (-0.77 ±1.61) | 2,024 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/masked-bandits-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Champ](boss-the-champ.md) | (+0.33 ±0.90) | 6,456 |  |
| [The Collector](boss-the-collector.md) | -1.03 ±0.91 | 6,354 | yes |
| [Bronze Automaton](boss-bronze-automaton.md) | (+0.05 ±0.87) | 6,639 |  |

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

![Against the bosses](charts/masked-bandits-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 2: The Champ | (+0.1 ±0.2) | (-0.02 ±0.45) | 6,180 |
| Act 2: The Collector | (-0.3 ±0.3) | (-0.07 ±0.46) | 6,029 |
| Act 2: Bronze Automaton | (+0.1 ±0.2) | (+0.30 ±0.34) | 6,344 |

</details>

## Guides that mention it

- **Relics:** [Red Mask](../relics/red-mask.md).
