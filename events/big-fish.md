# Big Fish

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/big-fish.html)** · hover for exact numbers, sortable tables

**Tier B**, ranked 13 of 50. Running into it is worth +1.55 ±0.60 Heart wins per 100 runs, against running into another event (19k visits).

**Where:** Act 1.

## The short answer

- **Clicks:** **Banana** 85% (16k), **Donut** 15% (2,956), Box 12 times.

## What each button does

Pick one of three gifts.

- **Banana:** Heal a third of max HP.
- **Donut:** Gain 5 max HP.
- **Box:** Gain a random relic and the Regret curse.

On average a visit changes HP by +13.9, max HP by +0.8 and gold by 0 (up to the event's last button), and the deck by 0.00 cards (from arrival to the next floor). 19k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Banana | +15.5 | 0.0 | 0 | 0.00 | 0.00 | – | 16k |
| Donut | +5.0 | +5.0 | 0 | 0.00 | 0.00 | – | 2,956 |
| Box | +0.6 | +0.6 | 0 | 0.00 | 1.00 | – | 12 |

</details>

## What the AI clicks

### Banana / Box / Donut

![Banana / Box / Donut](charts/big-fish-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Times clicked | Share |
|---|---:|---:|
| Banana | 16k | 84.7% |
| Donut | 2,956 | 15.3% |
| Box | 12 | 0.1% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Banana / Box / Donut](charts/big-fish-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Banana | Donut | n screens |
|---|---:|---:|---:|
| Act 1 | 85% | 15% | 19k |
| HP under 35% | 100% | 0% | 665 |
| HP 35-59% | 100% | 0% | 2,947 |
| HP 60-84% | 99% | 1% | 8,728 |
| HP 85%+ | 59% | 41% | 7,003 |
| Gold under 75 | 80% | 20% | 5,695 |
| Gold 75-199 | 87% | 13% | 10k |
| Gold 200+ | 88% | 12% | 3,381 |

</details>

- **Box leans on Omamori**, a relic that blocks curses (here, Regret). The AI presses Box in 5.8% of visits once it has picked up Omamori and 0.0% when it has not, so much of what Box shows comes from runs that paid no curse. The comparisons below do not match on Omamori.

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Banana / Box / Donut

**Banana / Box / Donut:** the AI presses Banana 85% of the time. Matched on the state, Donut goes with +4.24 ±1.90 more wins per 100 than the other buttons.

![Banana / Box / Donut](charts/big-fish-by-button.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Banana | -4.24 ±1.90 | 84.7% | 19k | 80.9% |
| Donut | +4.24 ±1.90 | 15.3% | 19k | 84.0% |
| Box | – | 0.1% | 19k | 83.3% |

</details>

## Running into it

![Running into it](charts/big-fish-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | B | +1.55 ±0.60 | 19k |
| First half of the act | – | +1.65 ±0.70 | 14k |
| Second half of the act | – | +1.27 ±1.15 | 5,216 |
| HP under 35% | – | +4.99 ±3.78 | 649 |
| HP 35-59% | – | +4.48 ±1.59 | 2,933 |
| HP 60-84% | – | +1.50 ±0.89 | 8,715 |
| HP 85%+ | – | (+0.09 ±0.97) | 6,986 |
| Gold under 35 | – | (+0.87 ±1.73) | 2,292 |
| Gold 35-49 | – | +3.31 ±2.25 | 1,351 |
| Gold 50-74 | – | (+1.31 ±1.85) | 2,023 |
| Gold 75-149 | – | +1.16 ±0.91 | 8,225 |
| Gold 150-299 | – | +1.66 ±1.30 | 4,149 |
| Gold 300+ | – | +3.56 ±2.34 | 1,243 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/big-fish-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Guardian](boss-the-guardian.md) | (+0.72 ±0.91) | 6,923 | yes |
| [Hexaghost](boss-hexaghost.md) | +2.69 ±1.06 | 6,388 | yes |
| [Slime Boss](boss-slime-boss.md) | +1.28 ±1.15 | 5,972 |  |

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

![Against the bosses](charts/big-fish-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 1: The Guardian | -0.3 ±0.2 | +0.49 ±0.27 | 6,876 |
| Act 1: Hexaghost | -2.2 ±0.3 | +0.69 ±0.52 | 6,362 |
| Act 1: Slime Boss | -0.8 ±0.4 | +0.83 ±0.59 | 5,956 |

</details>

## Guides that mention it

- **Relics:** [Art of War](../relics/art-of-war.md), [Darkstone Periapt](../relics/darkstone-periapt.md), [Eternal Feather](../relics/eternal-feather.md), [Horn Cleat](../relics/horn-cleat.md), [Letter Opener](../relics/letter-opener.md), [Nunchaku](../relics/nunchaku.md), [Singing Bowl](../relics/singing-bowl.md), [Strawberry](../relics/strawberry.md), [Toy Ornithopter](../relics/toy-ornithopter.md).
