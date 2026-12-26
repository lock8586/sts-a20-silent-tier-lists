# Weak Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/weak-potion.html)** · hover for exact numbers, sortable tables

**Tier D** common potion, ranked 32 of 33. Getting it as a fight drop instead of another potion is worth -1.04 Heart wins per 100 runs.

- **Timing:** hurts least when dropped in Act 3 (-0.66), most in Act 1 (-1.57).
- **In shops:** the AI buys it 3% of the times it can pay (53 gold on average).
- **Drunk most readily at:** The Heart (92% of fights it was carried into).

## Rating

![Rating](charts/weak-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | D | -1.04 ±0.27 | 81% | 64k |
| Fight drop | Act 1 | D | -1.57 ±0.52 | 91% | 23k |
| Fight drop | Act 2 | F | -0.91 ±0.47 | 85% | 20k |
| Fight drop | Act 3 | D | -0.66 ±0.40 | 70% | 19k |
| Shop | All acts | – | (-0.04 ±0.24) | 3% | 80k |
| Shop | Act 1 | – | (-0.24 ±0.57) | <1% | 21k |
| Shop | Act 2 | – | (0.00 ±0.46) | <1% | 25k |
| Shop | Act 3 | – | (-0.03 ±0.41) | <1% | 19k |
| Shop | Act 4 | – | (+0.17 ±0.39) | 12% | 14k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/weak-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | -1.20 ±0.34 | 81% | 42k |
| Elite | -0.59 ±0.51 | 75% | 15k |
| Boss | -0.94 ±0.90 | 95% | 5,299 |
| Event fight | (-1.38 ±1.66) | 85% | 1,262 |

</details>

![When it is worth most](charts/weak-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | -1.40 ±0.34 | 100% | 44k |
| All full | (-0.25 ±0.41) | 40% | 20k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/weak-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | <1% | 20k |
| Act 2 | <1% | 24k |
| Act 3 | <1% | 19k |
| Act 4 | 12% | 14k |

</details>

![When the AI buys it](charts/weak-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 4% | 1,986 |
| 75-149 | 2% | 18k |
| 150-224 | 2% | 21k |
| 225-299 | 3% | 17k |
| 300 or more | 4% | 19k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/weak-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 38% | 75k |
| Elite fights | 32% | 21k |
| Act 1 boss | 48% | 4,962 |
| Act 2 boss | 38% | 4,659 |
| Act 3 bosses | 16% | 9,438 |
| Shield and Spear | 18% | 3,913 |
| The Heart | 92% | 4,034 |

</details>

- **Turn:** 1: 42%, 2-3: 29%, 4-6: 20%, 7 or later: 8% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 2%, 30-60% 11%, 60% or more 86%.
- **Most often in:** The Heart (9%), 3 Darklings (4%), Orb Walker (3%), 3 Shapes (3%), Centurion and Healer (3%).
- **Thrown away instead:** 23% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**10 fights stand out** as places the AI turns to it; in 0 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 92% | 16% | +76 ±1 | 4,034 | -6.81 ±0.78 | -2.683 ±0.617 | No, worse |
| [Slime Boss](../enemies/slime-boss.md) (Act 1 boss) | 65% | 42% | +23 ±3 | 1,267 | -5.47 ±1.32 | -3.100 ±1.086 | No, worse |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 54% | 36% | +19 ±3 | 1,726 | -4.48 ±0.91 | -1.943 ±0.658 | No, worse |
| [2 Thieves](../enemies/2-thieves.md) (Act 2 hallway) | 61% | 42% | +19 ±2 | 2,043 | (-0.03 ±0.43) | (+0.016 ±0.054) | Not shown |
| [Gremlin Nob](../enemies/gremlin-nob.md) (Act 1 elite) | 49% | 37% | +13 ±3 | 1,777 | -8.03 ±1.01 | -0.694 ±0.499 | No, worse |
| [Orb Walker](../enemies/orb-walker.md) (Act 3 hallway) | 37% | 25% | +12 ±2 | 3,233 | (-0.04 ±0.13) | (+0.002 ±0.017) | Not shown |
| [Shelled Parasite and Fungi](../enemies/shelled-parasite-and-fungi.md) (Act 2 hallway) | 53% | 42% | +11 ±2 | 1,860 | (+0.04 ±0.49) | -0.301 ±0.300 | No, worse |
| [3 Shapes](../enemies/3-shapes.md) (Act 3 hallway) | 35% | 25% | +10 ±2 | 3,254 | -0.22 ±0.17 | (+0.007 ±0.030) | No, worse |
| [Lagavulin](../enemies/lagavulin.md) (Act 1 elite) | 47% | 37% | +10 ±3 | 1,893 | -1.71 ±0.73 | -0.767 ±0.334 | No, worse |
| [3 Darklings](../enemies/3-darklings.md) (Act 3 hallway) | 33% | 25% | +8 ±1 | 5,084 | -0.31 ±0.19 | (-0.038 ±0.042) | No, worse |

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

![Against the bosses](charts/weak-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | -7.76 ±1.05 | -6.39 ±1.40 | 881 |
| Act 1: The Guardian | -1.67 ±0.70 | -1.18 ±0.81 | 783 |
| Act 1: Hexaghost | -5.51 ±0.81 | -4.52 ±1.30 | 894 |
| Act 2: Bronze Automaton | (+0.18 ±0.83) | (-0.68 ±1.17) | 757 |
| Act 2: The Champ | (+0.34 ±0.91) | (-0.84 ±1.40) | 885 |
| Act 2: The Collector | -1.40 ±0.99 | -1.58 ±1.55 | 738 |
| Act 3: Awakened One | (+0.18 ±0.70) | (+0.26 ±0.94) | 648 |
| Act 3: Time Eater | -4.76 ±1.31 | -4.47 ±1.91 | 661 |
| Act 3: Donu and Deca | -1.38 ±0.68 | -1.61 ±0.92 | 545 |
| Act 4: Shield and Spear | -0.89 ±0.86 | (-0.60 ±0.78) | 841 |
| Act 4: The Heart | -4.98 ±0.46 | -2.56 ±0.57 | 4,868 |

</details>

## Where it comes from

Of the 55k times a run got one: fight drops 93%, bought in shops 4%, events 2%, Neow <1%, Cauldron <1%.
