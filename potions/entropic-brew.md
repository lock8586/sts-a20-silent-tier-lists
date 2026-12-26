# Entropic Brew

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/entropic-brew.html)** · hover for exact numbers, sortable tables

**Tier B** rare potion, ranked 7 of 33. Getting it as a fight drop instead of another potion is worth +0.59 Heart wins per 100 runs.

- **In shops:** the AI buys it 2% of the times it can pay (106 gold on average).
- **Drunk most readily at:** The Heart (99% of fights it was carried into).

## Rating

![Rating](charts/entropic-brew-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | B | +0.59 ±0.43 | 91% | 24k |
| Fight drop | Act 1 | C | (+0.81 ±0.84) | 98% | 8,450 |
| Fight drop | Act 2 | C | (+0.64 ±0.76) | 96% | 7,437 |
| Fight drop | Act 3 | C | (+0.30 ±0.66) | 80% | 7,070 |
| Shop | All acts | – | +0.48 ±0.38 | 2% | 31k |
| Shop | Act 1 | – | (+0.61 ±0.90) | 1% | 8,095 |
| Shop | Act 2 | – | (+0.42 ±0.71) | <1% | 9,690 |
| Shop | Act 3 | – | +0.78 ±0.65 | <1% | 7,275 |
| Shop | Act 4 | – | (0.00 ±0.61) | 8% | 5,505 |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/entropic-brew-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | +0.72 ±0.55 | 93% | 16k |
| Elite | (+0.61 ±0.83) | 83% | 5,309 |
| Boss | (-0.28 ±1.45) | 98% | 2,005 |
| Event fight | (-0.05 ±2.63) | 91% | 510 |

</details>

![When it is worth most](charts/entropic-brew-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | +0.89 ±0.55 | 100% | 16k |
| All full | (-0.09 ±0.66) | 70% | 7,275 |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/entropic-brew-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 1% | 6,894 |
| Act 2 | 1% | 8,472 |
| Act 3 | <1% | 6,880 |
| Act 4 | 9% | 4,880 |

</details>

![When the AI buys it](charts/entropic-brew-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 5% | 58 |
| 75-149 | 1% | 5,143 |
| 150-224 | 1% | 7,942 |
| 225-299 | 3% | 6,570 |
| 300 or more | 5% | 7,413 |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/entropic-brew-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 25% | 3,143 |
| Elite fights | 82% | 1,313 |
| Act 1 boss | 96% | 131 |
| Act 2 boss | 95% | 82 |
| Act 3 bosses | 55% | 104 |
| Shield and Spear | 46% | 37 |
| The Heart | 99% | 181 |

</details>

- **Turn:** 1: 37%, 2-3: 33%, 4-6: 23%, 7 or later: 6% (of the times it was drunk in a fight).
- **Outside fights:** 75% of the times it was drunk.
- **HP when drunk:** under 30% HP 3%, 30-60% 14%, 60% or more 82%.
- **Most often in:** The Heart (9%), 3 Darklings (6%), Reptomancer (4%), Giant Head (4%), Nemesis (3%).
- **Thrown away instead:** 1% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**2 fights stand out** as places the AI turns to it; in 0 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 99% | 55% | +45 ±12 | 181 | -5.67 ±3.62 | (-1.767 ±2.542) | No, worse |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 14% | 3% | +11 ±4 | 64 | (+0.85 ±3.23) | (+0.574 ±1.845) | Not shown |

- **Drunk there / Expected:** of the fights entered with it in a slot, the share in which it was drunk, against its share in the other fights of that act and type at the same HP going in. Difference is in percentage points.
- **HP saved** (points of max HP, healing counted) and **deaths avoided:** runs holding it in that fight against runs holding other potions, at the same HP, floor, deck size and number of potions. Positive is good. ± = 2 standard errors. (Brackets) = cannot be told from zero.
- **Beats other potions there?** Yes = better on HP or deaths and worse on neither; Mixed = better on one and worse on the other; No, worse = the AI reaches for it, yet another potion would have served better. Not shown = neither number can be told from zero. This is not a test against an empty slot.
- **The Heart** is set against the Act 3 bosses. It is the last fight, so there is nothing left to save a potion for.

## Synergies and anti-synergies

### Getting it, given what you already hold

**Does it get better or worse with what you already hold?** Numbers are extra Heart wins per 100 runs whose fight dropped this potion, against a drop of another potion.

- **With it:** what the drop is worth to runs already holding that card, relic or potion.
- **Without:** what it is worth to runs not holding it.
- **Better or worse than expected** ("Difference" in the table): how far "With it" is from what you would expect if the two did not interact. Plus is a synergy, minus is a clash.

"Expected" is not the same as "Without", because runs that lose more often have more to gain. These are strong hints, not proof ([how they are picked](../METHOD.md#potion-guides)).

**Better with**

No card, relic or potion passes the bar.

**Worse with**

No card, relic or potion passes the bar.

### Cards, while it sits in a slot

The other direction, from the [card guides](../cards/README.md): what being offered a card is worth to runs carrying this potion at the time, against runs that are not.

No card passes the bar.

Runs holding something can also differ in other ways (a bigger deck, another plan). Potions get used up and replaced, so read potion rows with more caution.

## Against the bosses

Boss fights where the AI drank this potion, against fights with the same boss where it drank a different one, starting at similar HP and drinking as many potions. Positive is good. ± = 2 standard errors. (Brackets) = cannot be told from zero. The AI chose what to drink and when, so this is weaker evidence than the rating.

![Against the bosses](charts/entropic-brew-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | +5.56 ±3.57 | (+2.97 ±5.49) | 73 |
| Act 1: The Guardian | (+2.04 ±2.91) | (+0.40 ±4.75) | 63 |
| Act 1: Hexaghost | +2.94 ±2.50 | +5.10 ±4.94 | 106 |
| Act 2: Bronze Automaton | +4.97 ±2.36 | +4.78 ±3.41 | 174 |
| Act 2: The Champ | +6.50 ±2.98 | +5.63 ±4.90 | 129 |
| Act 2: The Collector | +7.02 ±2.58 | +4.91 ±3.82 | 159 |
| Act 3: Awakened One | +4.86 ±2.33 | +4.36 ±3.28 | 137 |
| Act 3: Time Eater | +10.46 ±2.92 | +10.82 ±4.38 | 227 |
| Act 3: Donu and Deca | +1.87 ±1.79 | (+1.69 ±2.37) | 148 |
| Act 4: Shield and Spear | +5.70 ±2.58 | (+2.54 ±2.81) | 177 |
| Act 4: The Heart | -2.45 ±1.15 | (-0.14 ±1.35) | 735 |

</details>

## Where it comes from

Of the 24k times a run got one: fight drops 89%, bought in shops 3%, events 6%, Neow 2%, Cauldron <1%.
