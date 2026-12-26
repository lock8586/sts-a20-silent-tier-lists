# Dead Adventurer

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All event guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/events/dead-adventurer.html)** · hover for exact numbers, sortable tables

**Tier C**, ranked 24 of 50. Running into it is worth (-0.05 ±0.92) Heart wins per 100 runs, against running into another event (8,062 visits).

**Where:** Act 1; needs floor 7 or later.

## The short answer

- **One visit:** it searches 1.0 times on average and ends up in the elite fight in 49% of visits.
- **It usually keeps searching:** it leaves without searching in 42% of visits and stops after a search in 7%. It comes out with the relic in 51%.
- **Most common visits:** Leave (42%); Search, elite fight (21%); Search ×2, elite fight (19%).

## A whole visit

Here one button can be pressed again and again, so these follow each of 8,100 visits from arrival to the end. They are the AI's choices, not a test of which is best.

Three searches at most. Behind them are 30 gold, a relic and nothing, in random order. Each search can instead wake an elite: 35% on the first, 60% on the second, 85% on the third. Win the fight and you still get what was left to find.

### How the visit ends

![How the visit ends](charts/dead-adventurer-how-it-ended.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| How it ended | Visits | Share |
|---|---:|---:|
| Elite on search 1 | 1,693 | 21% |
| Elite on search 2 | 1,579 | 19% |
| Elite on search 3 | 687 | 8% |
| Left without searching | 3,433 | 42% |
| Left after 1 search | 314 | 4% |
| Left after 2 searches | 283 | 3% |
| All three searches, no elite | 111 | 1% |

</details>

### Most common visits

![Most common visits](charts/dead-adventurer-in-order.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| In order | Visits | Share |
|---|---:|---:|
| Leave | 3,433 | 42% |
| Search, elite fight | 1,693 | 21% |
| Search ×2, elite fight | 1,579 | 19% |
| Search ×3, elite fight | 687 | 8% |
| Search, Leave | 314 | 4% |
| Search ×2, Leave | 283 | 3% |
| Search ×3 | 111 | 1% |

</details>

The ten above are 100% of all visits.

### When it keeps searching

Each time it had the choice, by the state at that moment. HP is the HP it had just before pressing.

![When it keeps searching](charts/dead-adventurer-switch.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Search | Leave | n screens |
|---|---:|---:|---:|
| HP: under 13 | 31% | 69% | 167 |
| HP: 13-20 | 43% | 57% | 316 |
| HP: 21-30 | 54% | 46% | 1,035 |
| HP: 31-45 | 64% | 36% | 3,994 |
| HP: 46-60 | 72% | 28% | 5,518 |
| HP: 61+ | 72% | 28% | 1,125 |
| Gold: under 100 | 66% | 34% | 5,045 |
| Gold: 100-199 | 70% | 30% | 4,912 |
| Gold: 200-299 | 66% | 34% | 1,673 |
| Gold: 300+ | 51% | 49% | 525 |
| Max HP: under 70 | 67% | 33% | 11k |
| Max HP: 70-84 | 70% | 30% | 940 |
| Search: number 1 | 58% | 42% | 8,100 |
| Search: number 2 | 89% | 11% | 2,974 |
| Search: number 3 | 74% | 26% | 1,081 |

</details>

### When it gives up

The share that leaves instead of going on, by HP now and which search is next.

<details>
<summary title="Show the table">▦ Table</summary>

| HP now | Search 1 | Search 2 | Search 3 |
|---|---:|---:|---:|
| HP under 13 | 79% | 14% | – |
| HP 13-20 | 65% | 14% | 56% |
| HP 21-30 | 55% | 12% | 51% |
| HP 31-45 | 45% | 12% | 30% |
| HP 46-60 | 36% | 10% | 21% |
| HP 61+ | 38% | 7% | 13% |

</details>

### How far it goes, by how it arrived

Average searches in a visit, by the state on arrival.

![How far it goes, by how it arrived](charts/dead-adventurer-arrived.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Arrived with | Average searches | Fought | Got the relic | n visits |
|---|---:|---:|---:|---:|
| HP: under 35% | 0.52 | 25% | 26% | 515 |
| HP: 35-59% | 0.85 | 41% | 43% | 1,871 |
| HP: 60-84% | 1.08 | 53% | 56% | 3,935 |
| HP: 85%+ | 1.14 | 56% | 58% | 1,779 |
| Gold: under 75 | 0.98 | 47% | 50% | 2,494 |
| Gold: 75-199 | 1.06 | 52% | 54% | 4,178 |
| Gold: 200+ | 0.88 | 44% | 45% | 1,428 |
| Max HP: under 70 | 1.00 | 49% | 51% | 7,484 |
| Max HP: 70-84 | 1.08 | 53% | 55% | 611 |
| Floor: first half of the act | 0.77 | 37% | 40% | 2,549 |
| Floor: second half of the act | 1.11 | 54% | 57% | 5,551 |
| Free potion slots: 0 | 1.21 | 58% | 62% | 3,151 |
| Free potion slots: 1 | 0.94 | 46% | 48% | 3,572 |
| Free potion slots: 2 or more | 0.70 | 35% | 36% | 1,377 |

</details>

### The elite fight

Which of the three it is was set when the event appeared.

<details>
<summary title="Show the table">▦ Table</summary>

| Elite | Fights | HP lost | Died |
|---|---:|---:|---:|
| 3 Sentries | 2,163 | 11.3 | 0.8% |
| Gremlin Nob | 1,422 | 10.5 | 1.3% |
| Lagavulin | 374 | 15.0 | 2.7% |

</details>

### HP it has left when it leaves

Only visits that walked away without a fight.

![HP it has left when it leaves](charts/dead-adventurer-hp-left.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP left | Visits | Share |
|---|---:|---:|
| 10 or less | 80 | 2% |
| 11-20 | 214 | 5% |
| 21-30 | 473 | 12% |
| 31-40 | 877 | 22% |
| 41-50 | 1,104 | 27% |
| 51-60 | 971 | 24% |
| 61 or more | 311 | 8% |

</details>

## What each button does

A corpse to loot, with something still nearby.

- **Search:** Search for gold, a relic or nothing. Each search can start an elite fight, more likely every time.
- **Continue:** Search again, at a higher risk.
- **Leave:** Stop with what you have.

The table and the comparison further down count one press at a time, not a whole visit.

On average a visit changes HP by +0.1, max HP by +0.1 and gold by +5 (up to the event's last button), and the deck by +0.36 cards (from arrival to the next floor). 8,100 visits.

Measured averages for each button. HP, max HP and gold are read right after the press. Cards (the net change in deck size; a transform or upgrade counts as 0) and relics gained cover the whole visit, from arrival to the next floor, in visits where the button was pressed.

<details>
<summary title="Show the table">▦ Table</summary>

| Button | HP | Max HP | Gold | Cards | Relics | Died in the fight it started | n presses |
|---|---:|---:|---:|---:|---:|---:|---:|
| Search | +0.1 | +0.1 | +7 | +0.63 | 0.90 | 1.16% | 4,667 |
| Leave | 0.0 | 0.0 | 0 | 0.00 | 0.07 | – | 4,030 |
| Continue | 0.0 | 0.0 | +4 | +0.64 | 0.94 | 0.75% | 3,458 |

</details>

## What it does with the click

### Search: the card taken afterwards (fight rewards included)

2,917 cards over 4,611 clicks.

![Search: the card taken afterwards (fight rewards included)](charts/dead-adventurer-picks.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| [Backflip](../cards/backflip.md) | 277 | 6 |
| [Acrobatics](../cards/acrobatics.md) | 268 | 6 |
| [Prepared](../cards/prepared.md) | 225 | 5 |
| [Sneaky Strike](../cards/sneaky-strike.md) | 174 | 4 |
| [Dagger Throw](../cards/dagger-throw.md) | 152 | 3 |
| [Blade Dance](../cards/blade-dance.md) | 122 | 3 |
| [Calculated Gamble](../cards/calculated-gamble.md) | 111 | 2 |
| [Footwork](../cards/footwork.md) | 109 | 2 |

</details>

### Continue: the card taken afterwards (fight rewards included)

1,675 cards over 2,635 clicks.

![Continue: the card taken afterwards (fight rewards included)](charts/dead-adventurer-picks-continue-the-card-taken-afterwards-fight-rewards-included.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Card | Times | Per 100 clicks |
|---|---:|---:|
| [Acrobatics](../cards/acrobatics.md) | 155 | 6 |
| [Backflip](../cards/backflip.md) | 153 | 6 |
| [Prepared](../cards/prepared.md) | 139 | 5 |
| [Sneaky Strike](../cards/sneaky-strike.md) | 111 | 4 |
| [Dagger Throw](../cards/dagger-throw.md) | 90 | 3 |
| [Blade Dance](../cards/blade-dance.md) | 71 | 3 |
| [Calculated Gamble](../cards/calculated-gamble.md) | 69 | 3 |
| [Reflex](../cards/reflex.md) | 63 | 2 |

</details>

## Does the button matter?

**The AI chose these, they were not dealt at random.** Runs are matched on act, half of the act, HP, gold and deck size, but the AI also sees things this cannot match, so read a difference as a lead, not proof.

### Leave / Search

**Leave / Search:** the AI presses Search 58% of the time. Matched on the state, Search goes with +5.69 ±1.87 more wins per 100 than the other buttons.

![Leave / Search](charts/dead-adventurer-by-button-screen-1.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 1 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Search | +5.69 ±1.87 | 57.6% | 8,100 | 82.9% |
| Leave | -5.69 ±1.87 | 42.4% | 8,100 | 75.8% |

</details>

### Continue / Leave

**Continue / Leave:** the AI presses Continue 85% of the time. No button can be shown to do better than the others.

![Continue / Leave](charts/dead-adventurer-by-button-screen-2.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Button, screen 2 | Wins per 100 | Taken | n offered | Heart kills |
|---|---:|---:|---:|---:|
| Continue | (+2.41 ±3.39) | 85.3% | 4,055 | 83.3% |
| Leave | (-2.41 ±3.39) | 14.7% | 4,055 | 80.4% |

</details>

## Best and worst relics to get

Which one you get is random. Wins per 100 = extra Heart kills per 100 runs that got it, against runs that got something else from this event, matched on act, half of the act, HP and boss. 0 is an average result, so a minus means worse than the others, not worse than nothing. A run cannot be given a relic it already has, so treat small differences with care.

![Best and worst relics to get](../images/events-got-dead-adventurer.jpg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | Tier | Wins per 100 | vs The Guardian | vs Hexaghost | vs Slime Boss | n |
|---|---:|---:|---:|---:|---:|---:|
| [Bag of Marbles](../relics/bag-of-marbles.md) | S | +12.37 ±9.89 | – | – | – | 55 |
| [Mercury Hourglass](../relics/mercury-hourglass.md) | C | (+7.69 ±10.58) | – | – | – | 48 |
| [Bronze Scales](../relics/bronze-scales.md) | C | (+7.25 ±10.07) | – | – | – | 51 |
| [Toxic Egg](../relics/toxic-egg.md) | C | (+6.80 ±10.18) | – | – | – | 49 |
| [Anchor](../relics/anchor.md) | C | (+6.77 ±9.11) | – | – | – | 65 |
| [Bag of Preparation](../relics/bag-of-preparation.md) | C | (+6.76 ±8.48) | – | – | – | 72 |
| [Lantern](../relics/lantern.md) | C | (+6.68 ±9.11) | – | – | – | 65 |
| [White Beast Statue](../relics/white-beast-statue.md) | C | (+6.14 ±9.84) | – | – | – | 54 |
| [Happy Flower](../relics/happy-flower.md) | C | (+5.52 ±9.60) | – | – | – | 58 |
| [Meal Ticket](../relics/meal-ticket.md) | C | (+5.46 ±8.92) | – | – | – | 64 |
| [Frozen Egg](../relics/frozen-egg.md) | C | (+4.08 ±9.65) | – | – | – | 55 |
| [Shuriken](../relics/shuriken.md) | C | (+3.24 ±10.37) | – | – | – | 49 |
| [Meat on the Bone](../relics/meat-on-the-bone.md) | C | (+2.92 ±9.32) | – | – | – | 62 |
| [War Paint](../relics/war-paint.md) | C | (+2.67 ±9.64) | – | – | – | 59 |
| [Oddly Smooth Stone](../relics/oddly-smooth-stone.md) | C | (+2.54 ±8.88) | – | – | – | 68 |
| [Blood Vial](../relics/blood-vial.md) | C | (+2.34 ±8.74) | – | – | – | 72 |
| [Ceramic Fish](../relics/ceramic-fish.md) | C | (+1.71 ±9.39) | – | – | – | 59 |
| [Ancient Tea Set](../relics/ancient-tea-set.md) | C | (+1.29 ±9.06) | – | – | – | 67 |
| [Ink Bottle](../relics/ink-bottle.md) | C | (+1.13 ±10.58) | – | – | – | 48 |
| [Horn Cleat](../relics/horn-cleat.md) | C | (+0.54 ±10.78) | – | – | – | 46 |
| [Pen Nib](../relics/pen-nib.md) | C | (+0.13 ±7.90) | – | – | – | 85 |
| [Ninja Scroll](../relics/ninja-scroll.md) | C | (-0.16 ±10.37) | – | – | – | 50 |
| [Dream Catcher](../relics/dream-catcher.md) | C | (-0.21 ±8.81) | – | – | – | 69 |
| [Vajra](../relics/vajra.md) | C | (-0.22 ±9.49) | – | – | – | 58 |
| [Centennial Puzzle](../relics/centennial-puzzle.md) | C | (-0.85 ±9.33) | – | – | – | 61 |
| [The Courier](../relics/the-courier.md) | C | (-1.41 ±9.66) | – | – | – | 55 |
| [Snecko Skull](../relics/snecko-skull.md) | C | (-1.41 ±8.88) | – | – | – | 69 |
| [Tiny Chest](../relics/tiny-chest.md) | C | (-1.95 ±10.22) | – | – | – | 51 |
| [Pantograph](../relics/pantograph.md) | C | (-2.01 ±10.68) | – | – | – | 46 |
| [Ornamental Fan](../relics/ornamental-fan.md) | C | (-2.25 ±9.60) | – | – | – | 57 |
| [Smiling Mask](../relics/smiling-mask.md) | C | (-2.44 ±8.77) | – | – | – | 68 |
| [Strawberry](../relics/strawberry.md) | C | (-2.70 ±8.02) | – | – | – | 80 |
| [Akabeko](../relics/akabeko.md) | C | (-2.74 ±8.91) | – | – | – | 69 |
| [Nunchaku](../relics/nunchaku.md) | C | (-2.83 ±9.19) | – | – | – | 64 |
| [The Boot](../relics/the-boot.md) | C | (-2.97 ±8.17) | – | – | – | 78 |
| [Mummified Hand](../relics/mummified-hand.md) | C | (-3.06 ±10.32) | – | – | – | 49 |
| [Regal Pillow](../relics/regal-pillow.md) | C | (-3.36 ±8.88) | – | – | – | 68 |
| [Matryoshka](../relics/matryoshka.md) | C | (-3.42 ±10.66) | – | – | – | 47 |
| [Singing Bowl](../relics/singing-bowl.md) | C | (-3.60 ±10.14) | – | – | – | 52 |
| [Sundial](../relics/sundial.md) | C | (-3.97 ±10.31) | – | – | – | 51 |
| [Question Card](../relics/question-card.md) | C | (-4.13 ±10.58) | – | – | – | 49 |
| [Omamori](../relics/omamori.md) | C | (-4.24 ±10.05) | – | – | – | 54 |
| [Maw Bank](../relics/maw-bank.md) | C | (-5.36 ±9.36) | – | – | – | 59 |
| [Gremlin Horn](../relics/gremlin-horn.md) | C | (-5.80 ±9.63) | – | – | – | 57 |
| [Orichalcum](../relics/orichalcum.md) | C | (-5.90 ±8.81) | – | – | – | 67 |
| [Art of War](../relics/art-of-war.md) | C | (-5.94 ±8.76) | – | – | – | 70 |
| [Toy Ornithopter](../relics/toy-ornithopter.md) | C | (-6.47 ±9.44) | – | – | – | 64 |
| [Potion Belt](../relics/potion-belt.md) | C | (-7.33 ±9.06) | – | – | – | 63 |
| [Blue Candle](../relics/blue-candle.md) | C | (-7.82 ±10.41) | – | – | – | 48 |
| [Strike Dummy](../relics/strike-dummy.md) | C | (-7.93 ±9.33) | – | – | – | 58 |
| [Whetstone](../relics/whetstone.md) | C | (-8.53 ±10.39) | – | – | – | 52 |
| [Molten Egg](../relics/molten-egg.md) | C | (-9.23 ±9.64) | – | – | – | 57 |

</details>

## Running into it

![Running into it](charts/dead-adventurer-by-state.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| State | Tier | Wins per 100 | n visits |
|---|---:|---:|---:|
| All | C | (-0.05 ±0.92) | 8,062 |
| First half of the act | – | (-1.53 ±1.63) | 2,539 |
| Second half of the act | – | (+0.64 ±1.11) | 5,523 |
| HP under 35% | – | (+2.60 ±4.36) | 504 |
| HP 35-59% | – | (-1.07 ±1.98) | 1,865 |
| HP 60-84% | – | (+0.39 ±1.29) | 3,920 |
| HP 85%+ | – | (-0.64 ±1.88) | 1,773 |
| Gold under 35 | – | (-1.29 ±2.98) | 773 |
| Gold 35-49 | – | (-1.33 ±3.56) | 536 |
| Gold 50-74 | – | -2.58 ±2.43 | 1,165 |
| Gold 75-149 | – | (+0.65 ±1.54) | 2,783 |
| Gold 150-299 | – | (+0.22 ±1.68) | 2,443 |
| Gold 300+ | – | +5.66 ±4.68 | 362 |

</details>

Wins per 100 = extra Heart kills per 100 runs whose ? room became this event, against runs where it was still possible and became another one. It includes whatever the AI then presses. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## By the boss on the map

The map shows the act's boss from the start of the act. This is the same value, counted only among runs facing that boss. **Differs: yes** means the boss changes it, within its act, by more than luck would usually explain.

![By the boss on the map](charts/dead-adventurer-by-boss-on-the-map.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss on the map | Wins per 100 | n visits | Differs |
|---|---:|---:|---:|
| [The Guardian](boss-the-guardian.md) | (-1.02 ±1.40) | 2,872 |  |
| [Hexaghost](boss-hexaghost.md) | (-0.16 ±1.65) | 2,642 |  |
| [Slime Boss](boss-slime-boss.md) | (+1.17 ±1.75) | 2,548 |  |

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

![Against the bosses](charts/dead-adventurer-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n visits |
|---|---:|---:|---:|
| Act 1: The Guardian | -0.6 ±0.4 | (-0.44 ±0.44) | 2,839 |
| Act 1: Hexaghost | (+0.4 ±0.5) | (-0.83 ±0.86) | 2,608 |
| Act 1: Slime Boss | (+0.5 ±0.6) | (+0.90 ±0.93) | 2,529 |

</details>

## Guides that mention it

- **Relics:** 91 guides list it in their Events table ([all relics](../relics/README.md)).
