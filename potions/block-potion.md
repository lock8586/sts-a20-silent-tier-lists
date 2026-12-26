# Block Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/block-potion.html)** · hover for exact numbers, sortable tables

**Tier C** common potion, ranked 21 of 33. Getting it as a fight drop instead of another potion makes no measurable difference.

- **Timing:** worth most when dropped in Act 3 (+0.27), least in Act 1 (-0.40).
- **In shops:** the AI buys it 12% of the times it can pay (53 gold on average).
- **Drunk most readily at:** The Heart (99% of fights it was carried into).

## Rating

![Rating](charts/block-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | C | (-0.05 ±0.27) | 89% | 63k |
| Fight drop | Act 1 | C | (-0.40 ±0.52) | 95% | 22k |
| Fight drop | Act 2 | C | (0.00 ±0.48) | 93% | 19k |
| Fight drop | Act 3 | C | (+0.27 ±0.40) | 81% | 19k |
| Shop | All acts | – | (+0.04 ±0.24) | 12% | 80k |
| Shop | Act 1 | – | (-0.07 ±0.57) | 6% | 21k |
| Shop | Act 2 | – | (+0.19 ±0.46) | 8% | 25k |
| Shop | Act 3 | – | (+0.03 ±0.41) | 8% | 19k |
| Shop | Act 4 | – | (-0.02 ±0.39) | 33% | 14k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/block-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | (-0.12 ±0.34) | 90% | 42k |
| Elite | (+0.19 ±0.51) | 84% | 14k |
| Boss | (-0.49 ±0.91) | 97% | 5,209 |
| Event fight | (+1.26 ±1.62) | 92% | 1,354 |

</details>

![When it is worth most](charts/block-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | (+0.03 ±0.34) | 100% | 43k |
| All full | (-0.23 ±0.41) | 65% | 20k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/block-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 6% | 20k |
| Act 2 | 8% | 24k |
| Act 3 | 8% | 19k |
| Act 4 | 34% | 14k |

</details>

![When the AI buys it](charts/block-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 14% | 2,060 |
| 75-149 | 7% | 18k |
| 150-224 | 10% | 21k |
| 225-299 | 13% | 18k |
| 300 or more | 18% | 19k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/block-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 22% | 109k |
| Elite fights | 36% | 37k |
| Act 1 boss | 64% | 6,825 |
| Act 2 boss | 31% | 6,678 |
| Act 3 bosses | 17% | 18k |
| Shield and Spear | 15% | 8,993 |
| The Heart | 99% | 8,769 |

</details>

- **Turn:** 1: 34%, 2-3: 43%, 4-6: 16%, 7 or later: 7% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 2%, 30-60% 11%, 60% or more 87%.
- **Most often in:** The Heart (16%), 3 Darklings (4%), Gremlin Nob (3%), 3 Sentries (3%), Slavers (3%).
- **Thrown away instead:** 24% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**14 fights stand out** as places the AI turns to it; in 9 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 99% | 17% | +83 ±1 | 8,769 | (-0.04 ±0.54) | -0.733 ±0.393 | No, worse |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 66% | 42% | +24 ±2 | 2,804 | (+0.21 ±0.72) | -0.861 ±0.561 | No, worse |
| [2 Orb Walkers](../enemies/2-orb-walkers.md) (Act 3 event fight) | 32% | 14% | +18 ±4 | 1,674 | (+0.59 ±0.66) | (-0.199 ±0.319) | Not shown |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 34% | 16% | +17 ±2 | 1,472 | (+0.41 ±0.72) | (-0.148 ±0.338) | Not shown |
| [2 Thieves](../enemies/2-thieves.md) (Act 2 hallway) | 47% | 31% | +16 ±2 | 2,287 | +2.45 ±0.41 | (-0.014 ±0.070) | Yes |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 31% | 16% | +15 ±2 | 2,064 | +1.76 ±0.52 | (+0.104 ±0.196) | Yes |
| [Large Slime](../enemies/large-slime.md) (Act 1 hallway) | 29% | 16% | +14 ±1 | 2,550 | +1.42 ±0.39 | (+0.064 ±0.124) | Yes |
| [Shelled Parasite and Fungi](../enemies/shelled-parasite-and-fungi.md) (Act 2 hallway) | 43% | 29% | +13 ±2 | 2,639 | +1.70 ±0.42 | +0.339 ±0.261 | Yes |
| [Time Eater](../enemies/time-eater.md) (Act 3 boss) | 25% | 13% | +12 ±1 | 6,044 | (+0.16 ±0.47) | -0.721 ±0.353 | No, worse |
| [Orb Walker](../enemies/orb-walker.md) (Act 3 hallway) | 28% | 16% | +12 ±1 | 4,589 | +0.20 ±0.11 | (+0.002 ±0.015) | Yes |
| [3 Shapes](../enemies/3-shapes.md) (Act 3 hallway) | 27% | 16% | +11 ±1 | 4,607 | +0.17 ±0.14 | (+0.007 ±0.025) | Yes |
| [Lots of Slimes](../enemies/lots-of-slimes.md) (Act 1 hallway) | 26% | 16% | +10 ±2 | 1,356 | +1.65 ±0.48 | (+0.057 ±0.130) | Yes |
| [Exordium Wildlife](../enemies/exordium-wildlife.md) (Act 1 hallway) | 25% | 16% | +9 ±2 | 2,106 | +1.09 ±0.40 | (+0.036 ±0.128) | Yes |
| [3 Darklings](../enemies/3-darklings.md) (Act 3 hallway) | 24% | 16% | +8 ±1 | 7,670 | +0.37 ±0.15 | (+0.001 ±0.027) | Yes |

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

![Against the bosses](charts/block-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | -3.56 ±0.76 | -3.55 ±1.07 | 1,596 |
| Act 1: The Guardian | (+0.12 ±0.53) | (+0.22 ±0.65) | 1,410 |
| Act 1: Hexaghost | -0.79 ±0.64 | -1.42 ±1.01 | 1,518 |
| Act 2: Bronze Automaton | -1.78 ±0.86 | -1.72 ±1.30 | 721 |
| Act 2: The Champ | -1.85 ±0.94 | (-1.25 ±1.54) | 860 |
| Act 2: The Collector | -2.92 ±0.92 | -1.67 ±1.51 | 873 |
| Act 3: Awakened One | -0.99 ±0.66 | (-0.44 ±0.86) | 707 |
| Act 3: Time Eater | -3.43 ±0.83 | -3.43 ±1.19 | 1,688 |
| Act 3: Donu and Deca | -0.60 ±0.49 | (-0.13 ±0.66) | 954 |
| Act 4: Shield and Spear | -3.92 ±0.64 | (-0.52 ±0.57) | 1,456 |
| Act 4: The Heart | (-0.26 ±0.33) | -0.70 ±0.39 | 9,905 |

</details>

## Where it comes from

Of the 68k times a run got one: fight drops 83%, bought in shops 14%, events 2%, Neow <1%, Cauldron <1%.
