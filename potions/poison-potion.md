# Poison Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/poison-potion.html)** · hover for exact numbers, sortable tables

**Tier D** common potion, ranked 26 of 33. Getting it as a fight drop instead of another potion is worth -0.45 Heart wins per 100 runs.

- **Timing:** hurts least when dropped in Act 3 (-0.01), most in Act 2 (-0.66).
- **In shops:** the AI buys it 5% of the times it can pay (53 gold on average).
- **Drunk most readily at:** The Heart (100% of fights it was carried into).

## Rating

![Rating](charts/poison-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | D | -0.45 ±0.27 | 83% | 63k |
| Fight drop | Act 1 | D | -0.63 ±0.53 | 96% | 22k |
| Fight drop | Act 2 | D | -0.66 ±0.47 | 88% | 20k |
| Fight drop | Act 3 | C | (-0.01 ±0.40) | 66% | 19k |
| Shop | All acts | – | (-0.13 ±0.24) | 5% | 81k |
| Shop | Act 1 | – | (-0.09 ±0.57) | 10% | 21k |
| Shop | Act 2 | – | (-0.28 ±0.46) | 2% | 25k |
| Shop | Act 3 | – | (0.00 ±0.41) | <1% | 20k |
| Shop | Act 4 | – | (-0.12 ±0.39) | 8% | 14k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/poison-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | -0.47 ±0.34 | 85% | 42k |
| Elite | (-0.28 ±0.51) | 72% | 14k |
| Boss | (-0.82 ±0.92) | 95% | 5,139 |
| Event fight | (-0.33 ±1.69) | 85% | 1,237 |

</details>

![When it is worth most](charts/poison-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | -0.49 ±0.34 | 100% | 43k |
| All full | (-0.38 ±0.41) | 44% | 20k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/poison-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 10% | 20k |
| Act 2 | 2% | 24k |
| Act 3 | <1% | 19k |
| Act 4 | 8% | 14k |

</details>

![When the AI buys it](charts/poison-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 7% | 2,019 |
| 75-149 | 5% | 18k |
| 150-224 | 4% | 21k |
| 225-299 | 5% | 17k |
| 300 or more | 6% | 20k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/poison-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 20% | 97k |
| Elite fights | 46% | 30k |
| Act 1 boss | 65% | 8,294 |
| Act 2 boss | 39% | 6,164 |
| Act 3 bosses | 17% | 6,348 |
| Shield and Spear | 22% | 2,686 |
| The Heart | 100% | 2,864 |

</details>

- **Turn:** 1: 51%, 2-3: 25%, 4-6: 17%, 7 or later: 7% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 2%, 30-60% 12%, 60% or more 86%.
- **Most often in:** The Heart (7%), Gremlin Nob (6%), Hexaghost (5%), Lagavulin (4%), Giant Head (4%).
- **Thrown away instead:** 25% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**11 fights stand out** as places the AI turns to it; in 0 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 100% | 17% | +83 ±2 | 2,864 | -8.28 ±0.93 | -3.191 ±0.750 | No, worse |
| [Gremlin Nob (event fight)](../enemies/gremlin-nob-event.md) (Act 1 event fight) | 77% | 32% | +45 ±11 | 77 | (-3.14 ±4.65) | -2.185 ±1.978 | No, worse |
| [Gremlin Nob](../enemies/gremlin-nob.md) (Act 1 elite) | 81% | 45% | +36 ±2 | 4,220 | (+0.44 ±0.67) | (+0.243 ±0.320) | Not shown |
| [Hexaghost](../enemies/hexaghost.md) (Act 1 boss) | 81% | 53% | +28 ±2 | 2,977 | -1.21 ±0.67 | (+0.102 ±0.633) | No, worse |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 31% | 7% | +24 ±1 | 1,726 | (+0.16 ±0.66) | (+0.239 ±0.313) | Not shown |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 52% | 29% | +23 ±2 | 2,856 | -3.84 ±0.72 | (-0.364 ±0.525) | No, worse |
| [Cultist and Chosen](../enemies/cultist-and-chosen.md) (Act 2 hallway) | 37% | 20% | +18 ±2 | 2,564 | (-0.45 ±0.52) | (-0.191 ±0.330) | Not shown |
| [Chosen and Byrds](../enemies/chosen-and-byrds.md) (Act 2 hallway) | 33% | 20% | +12 ±2 | 1,704 | (-0.40 ±0.57) | (-0.035 ±0.342) | Not shown |
| [Giant Head](../enemies/giant-head.md) (Act 3 elite) | 46% | 35% | +11 ±2 | 3,167 | (-0.11 ±0.16) | (-0.043 ±0.104) | Not shown |
| [Orb Walker](../enemies/orb-walker.md) (Act 3 hallway) | 39% | 29% | +11 ±2 | 3,681 | -0.27 ±0.12 | (+0.003 ±0.017) | No, worse |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 18% | 7% | +10 ±1 | 2,376 | -0.96 ±0.48 | (-0.059 ±0.164) | No, worse |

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

![Against the bosses](charts/poison-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | -7.36 ±0.78 | -3.64 ±1.03 | 1,684 |
| Act 1: The Guardian | -2.09 ±0.54 | -0.70 ±0.65 | 1,375 |
| Act 1: Hexaghost | -0.99 ±0.49 | (+0.53 ±0.80) | 2,493 |
| Act 2: Bronze Automaton | -0.72 ±0.70 | -1.64 ±1.01 | 1,017 |
| Act 2: The Champ | -1.47 ±0.85 | (-1.08 ±1.32) | 1,021 |
| Act 2: The Collector | -0.89 ±0.83 | -1.76 ±1.26 | 1,035 |
| Act 3: Awakened One | (+0.38 ±0.77) | (-0.05 ±1.00) | 600 |
| Act 3: Time Eater | -3.82 ±1.39 | -2.53 ±2.06 | 648 |
| Act 3: Donu and Deca | (-0.12 ±0.74) | (-0.87 ±1.03) | 508 |
| Act 4: Shield and Spear | +1.07 ±0.84 | (+0.47 ±0.79) | 919 |
| Act 4: The Heart | -5.54 ±0.50 | -2.79 ±0.63 | 4,060 |

</details>

## Where it comes from

Of the 58k times a run got one: fight drops 90%, bought in shops 7%, events 2%, Neow <1%, Cauldron <1%.
