# Pleading Vagrant

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/pleading-vagrant.html)** · hover for exact numbers, sortable tables

**Tier D**, ranked 35 of 50. Running into it is worth -1.66 ±0.52 Heart wins per 100 runs, against running into another event (19k visits).

**Where:** Act 2.

## The short answer

- **Clicks:** **Leave** 54% (7,736), **Offer Gold** 44% (6,374), **Rob** 2% (260).
- **Clicks:** **Leave** 98% (4,938), **Rob** 2% (123).

## What each button does

A vagrant with a relic for sale.

- **Offer Gold:** Pay 85 gold for a relic.
- **Rob:** Take the relic and the Shame curse.
- **Leave:** Nothing.

On average a visit changes HP by +0.1, max HP by +0.1 and gold by -27 (up to the event's last button), and the deck by 0.00 cards (from arrival to the next floor). 19k visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Leave | 0.0 | 0.0 | 0 | 0.00 | 0.00 | – | 13k |
| Offer Gold | +0.3 | +0.3 | -84 | 0.00 | 1.00 | – | 6,374 |
| Rob | +0.2 | +0.2 | +2 | +0.01 | 1.00 | – | 383 |

</details>

## What the AI clicks

### Leave / Offer Gold / Rob

![Leave / Offer Gold / Rob](charts/pleading-vagrant-clicks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 1 | Times clicked | Share |
|---|---:|---:|
| Leave | 7,736 | 53.8% |
| Offer Gold | 6,374 | 44.4% |
| Rob | 260 | 1.8% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Leave / Offer Gold / Rob](charts/pleading-vagrant-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Leave | Offer Gold | Rob | n screens |
|---|---:|---:|---:|---:|
| Act 2 | 54% | 44% | 2% | 14k |
| HP under 35% | 26% | 72% | 2% | 528 |
| HP 35-59% | 37% | 60% | 2% | 2,016 |
| HP 60-84% | 51% | 47% | 2% | 6,170 |
| HP 85%+ | 66% | 33% | 1% | 5,656 |
| Gold 75-199 | 60% | 38% | 2% | 7,516 |
| Gold 200+ | 47% | 51% | 2% | 6,854 |

</details>

### Leave / Rob

![Leave / Rob](charts/pleading-vagrant-clicks-leave-rob.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 2 | Times clicked | Share |
|---|---:|---:|
| Leave | 4,938 | 97.6% |
| Rob | 123 | 2.4% |

</details>

**When does it switch?** The share of clicks by the state it arrived in:

![Leave / Rob](charts/pleading-vagrant-switch-leave-rob.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Leave | Rob | n screens |
|---|---:|---:|---:|
| Act 2 | 98% | 2% | 5,061 |
| HP under 35% | 94% | 6% | 243 |
| HP 35-59% | 97% | 3% | 849 |
| HP 60-84% | 98% | 2% | 2,262 |
| HP 85%+ | 98% | 2% | 1,707 |
| Gold under 75 | 98% | 2% | 4,477 |
| Gold 75-199 | 97% | 3% | 584 |

</details>

- **Rob leans on Omamori**, a relic that blocks curses (here, Shame). The AI presses Rob in 49.0% of visits once it has picked up Omamori and 0.0% when it has not, so much of what Rob shows comes from runs that paid no curse. The comparisons below do not match on Omamori.

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Leave / Offer Gold / Rob

**Leave / Offer Gold / Rob:** the AI presses Leave 54% of the time. Matched on the state, Leave goes with +4.63 ±1.25 more wins per 100 than the other buttons.

![Leave / Offer Gold / Rob](charts/pleading-vagrant-by-button-screen-1.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 1 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Leave | +4.63 ±1.25 | 53.8% | 14k | 87.3% |
| Offer Gold | -4.35 ±1.26 | 44.4% | 14k | 80.1% |
| Rob | (-3.99 ±4.73) | 1.8% | 14k | 78.1% |

</details>

### Leave / Rob

**Leave / Rob:** the AI presses Leave 98% of the time. Matched on the state, Leave goes with +8.07 ±7.17 more wins per 100 than the other buttons.

![Leave / Rob](charts/pleading-vagrant-by-button-screen-2.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 2 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Leave | +8.07 ±7.17 | 97.6% | 5,061 | 82.1% |
| Rob | -8.07 ±7.17 | 2.4% | 5,061 | 71.5% |

</details>

## Best and worst relics to get

Which one you get is random. Wins per 100 = extra Heart kills per 100 runs that got it, against runs that got something else from this event, matched on act, half of the act, HP and boss. 0 is an average result, so a minus means worse than the others, not worse than nothing. A run cannot be given a relic it already has, so treat small differences with care.

![Best and worst relics to get](../images/events-got-pleading-vagrant.jpg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | Tier | Wins per 100 | vs The Champ | vs The Collector | vs Bronze Automaton | n |
|---|---:|---:|---:|---:|---:|---:|
| [Oddly Smooth Stone](../relics/oddly-smooth-stone.md) | S | +8.90 ±8.13 | – | – | – | 100 |
| [Tungsten Rod](../relics/tungsten-rod.md) | C | (+8.18 ±11.68) | – | – | – | 45 |
| [Strike Dummy](../relics/strike-dummy.md) | C | (+7.12 ±8.60) | – | – | – | 85 |
| [Happy Flower](../relics/happy-flower.md) | C | (+7.06 ±8.28) | – | – | – | 90 |
| [Toxic Egg](../relics/toxic-egg.md) | C | (+6.93 ±8.18) | – | – | – | 98 |
| [Preserved Insect](../relics/preserved-insect.md) | C | (+5.83 ±7.71) | – | – | – | 104 |
| [Kunai](../relics/kunai.md) | C | (+5.51 ±8.72) | – | – | – | 85 |
| [Pear](../relics/pear.md) | C | (+4.54 ±8.80) | – | – | – | 82 |
| [Bronze Scales](../relics/bronze-scales.md) | C | (+4.12 ±7.72) | – | – | – | 104 |
| [Anchor](../relics/anchor.md) | C | (+3.90 ±7.46) | (+5.0 ±12.0) | – | – | 113 |
| [Regal Pillow](../relics/regal-pillow.md) | C | (+3.81 ±7.61) | (+2.9 ±11.7) | – | – | 111 |
| [Gremlin Horn](../relics/gremlin-horn.md) | C | (+3.74 ±8.48) | – | – | – | 87 |
| [Centennial Puzzle](../relics/centennial-puzzle.md) | C | (+3.13 ±7.22) | (-4.3 ±11.4) | – | – | 120 |
| [Bag of Marbles](../relics/bag-of-marbles.md) | C | (+2.95 ±7.29) | – | – | – | 116 |
| [Darkstone Periapt](../relics/darkstone-periapt.md) | C | (+2.64 ±8.55) | – | – | – | 86 |
| [The Courier](../relics/the-courier.md) | C | (+2.20 ±9.11) | – | – | – | 77 |
| [Shuriken](../relics/shuriken.md) | C | (+2.17 ±9.27) | – | – | – | 71 |
| [Mummified Hand](../relics/mummified-hand.md) | C | (+1.54 ±7.87) | – | – | – | 100 |
| [Frozen Egg](../relics/frozen-egg.md) | C | (+1.50 ±9.17) | – | – | – | 73 |
| [Sundial](../relics/sundial.md) | C | (+1.20 ±8.45) | – | – | – | 89 |
| [Ginger](../relics/ginger.md) | C | (+0.96 ±11.22) | – | – | – | 49 |
| [Ceramic Fish](../relics/ceramic-fish.md) | C | (+0.71 ±7.97) | – | – | – | 99 |
| [Vajra](../relics/vajra.md) | C | (+0.62 ±7.91) | – | – | – | 102 |
| [Ancient Tea Set](../relics/ancient-tea-set.md) | C | (+0.16 ±7.68) | – | – | – | 110 |
| [Ink Bottle](../relics/ink-bottle.md) | C | (+0.14 ±8.80) | – | – | – | 83 |
| [Omamori](../relics/omamori.md) | C | (+0.12 ±7.78) | – | – | – | 103 |
| [Molten Egg](../relics/molten-egg.md) | C | (-0.06 ±9.06) | – | – | – | 78 |
| [Meal Ticket](../relics/meal-ticket.md) | C | (-0.07 ±7.29) | – | – | (-3.6 ±11.4) | 117 |
| [Mercury Hourglass](../relics/mercury-hourglass.md) | C | (-0.27 ±9.57) | – | – | – | 69 |
| [Horn Cleat](../relics/horn-cleat.md) | C | (-0.52 ±8.79) | – | – | – | 78 |
| [Meat on the Bone](../relics/meat-on-the-bone.md) | C | (-0.74 ±8.41) | – | – | – | 86 |
| [Ninja Scroll](../relics/ninja-scroll.md) | C | (-0.91 ±8.30) | – | – | – | 93 |
| [White Beast Statue](../relics/white-beast-statue.md) | C | (-0.91 ±8.91) | – | – | – | 74 |
| [Potion Belt](../relics/potion-belt.md) | C | (-0.93 ±7.29) | (-6.1 ±12.0) | – | – | 119 |
| [Pantograph](../relics/pantograph.md) | C | (-0.97 ±9.58) | – | – | – | 68 |
| [Letter Opener](../relics/letter-opener.md) | C | (-1.64 ±9.04) | – | – | – | 78 |
| [Ornamental Fan](../relics/ornamental-fan.md) | C | (-1.84 ±9.05) | – | – | – | 77 |
| [Lantern](../relics/lantern.md) | C | (-1.92 ±7.72) | – | – | – | 102 |
| [Art of War](../relics/art-of-war.md) | C | (-1.95 ±7.71) | – | – | – | 108 |
| [Bag of Preparation](../relics/bag-of-preparation.md) | C | (-2.00 ±7.02) | – | (-0.5 ±11.6) | – | 128 |
| [Eternal Feather](../relics/eternal-feather.md) | C | (-2.08 ±9.50) | – | – | – | 72 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | C | (-2.27 ±7.01) | – | – | – | 128 |
| [The Boot](../relics/the-boot.md) | C | (-2.90 ±8.53) | – | – | – | 85 |
| [War Paint](../relics/war-paint.md) | C | (-2.99 ±7.75) | – | – | – | 105 |
| [Smiling Mask](../relics/smiling-mask.md) | C | (-3.00 ±8.55) | – | – | – | 87 |
| [Singing Bowl](../relics/singing-bowl.md) | C | (-3.03 ±9.10) | – | – | – | 73 |
| [Blood Vial](../relics/blood-vial.md) | C | (-3.36 ±7.67) | – | – | – | 107 |
| [Pen Nib](../relics/pen-nib.md) | C | (-3.42 ±7.18) | (-1.0 ±11.8) | – | – | 123 |
| [Question Card](../relics/question-card.md) | C | (-3.61 ±8.51) | – | – | – | 88 |
| [Nunchaku](../relics/nunchaku.md) | C | (-3.63 ±7.30) | (-8.5 ±11.9) | – | – | 117 |
| [Blue Candle](../relics/blue-candle.md) | C | (-3.91 ±8.56) | – | – | – | 87 |
| [Dream Catcher](../relics/dream-catcher.md) | C | (-4.10 ±7.65) | – | – | – | 104 |
| [Peace Pipe](../relics/peace-pipe.md) | C | (-4.59 ±10.18) | – | – | – | 57 |
| [Paper Krane](../relics/paper-krane.md) | C | (-4.62 ±8.96) | – | – | – | 76 |
| [Akabeko](../relics/akabeko.md) | C | (-4.66 ±7.70) | – | – | – | 106 |
| [Snecko Skull](../relics/snecko-skull.md) | C | (-4.70 ±7.11) | – | – | – | 122 |
| [Maw Bank](../relics/maw-bank.md) | C | (-5.32 ±7.57) | – | – | – | 107 |
| [Tiny Chest](../relics/tiny-chest.md) | C | (-5.44 ±8.24) | – | – | – | 90 |
| [Matryoshka](../relics/matryoshka.md) | C | (-6.56 ±8.65) | – | – | – | 84 |
| [Orichalcum](../relics/orichalcum.md) | C | (-6.67 ±7.99) | – | – | – | 98 |
| [Juzu Bracelet](../relics/juzu-bracelet.md) | C | (-6.86 ±7.25) | – | – | – | 115 |
| [Strawberry](../relics/strawberry.md) | C | (-7.31 ±7.77) | – | – | – | 104 |

</details>

## Running into it

![Running into it](charts/pleading-vagrant-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | D | -1.66 ±0.52 | 19k |
| First half of the act | – | -1.93 ±0.62 | 14k |
| Second half of the act | – | (-0.90 ±0.93) | 5,066 |
| HP under 35% | – | (-1.56 ±3.68) | 746 |
| HP 35-59% | – | (-0.80 ±1.66) | 2,850 |
| HP 60-84% | – | -2.14 ±0.80 | 8,417 |
| HP 85%+ | – | -1.44 ±0.69 | 7,346 |
| Gold under 35 | – | -2.05 ±1.83 | 1,795 |
| Gold 35-49 | – | (-1.61 ±2.34) | 985 |
| Gold 50-74 | – | -1.80 ±1.76 | 1,654 |
| Gold 75-149 | – | -1.15 ±1.01 | 4,811 |
| Gold 150-299 | – | -1.74 ±0.81 | 7,914 |
| Gold 300+ | – | -2.12 ±1.53 | 2,200 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/pleading-vagrant-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Champ](boss-the-champ.md) | -1.84 ±0.90 | 6,387 |  |
| [The Collector](boss-the-collector.md) | -1.67 ±0.91 | 6,399 |  |
| [Bronze Automaton](boss-bronze-automaton.md) | -1.49 ±0.87 | 6,573 |  |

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

![Against the bosses](charts/pleading-vagrant-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 2: The Champ | -0.6 ±0.2 | -0.60 ±0.45 | 6,217 |
| Act 2: The Collector | -1.0 ±0.3 | -0.57 ±0.46 | 6,200 |
| Act 2: Bronze Automaton | -0.6 ±0.2 | (-0.18 ±0.33) | 6,386 |

</details>

## Guides that mention it

- **Relics:** 87 guides list it in their Events table ([all relics](../relics/README.md)).
- **Cards:** [Survivor](../cards/survivor.md).
