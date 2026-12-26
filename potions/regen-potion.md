# Regen Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/regen-potion.html)** · hover for exact numbers, sortable tables

**Tier B** uncommon potion, ranked 10 of 33. Getting it as a fight drop instead of another potion is worth +0.48 Heart wins per 100 runs.

- **Timing:** worth most when dropped in Act 1 (+0.83), least in Act 3 (+0.03).
- **In shops:** the AI buys it 6% of the times it can pay (79 gold on average).
- **Drunk most readily at:** The Heart (100% of fights it was carried into).

## Rating

![Rating](charts/regen-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | B | +0.48 ±0.31 | 92% | 46k |
| Fight drop | Act 1 | B | +0.83 ±0.61 | 99% | 16k |
| Fight drop | Act 2 | C | (+0.53 ±0.55) | 98% | 14k |
| Fight drop | Act 3 | C | (+0.03 ±0.47) | 82% | 14k |
| Shop | All acts | – | -0.44 ±0.28 | 6% | 59k |
| Shop | Act 1 | – | (-0.51 ±0.66) | 4% | 15k |
| Shop | Act 2 | – | -0.61 ±0.52 | 7% | 19k |
| Shop | Act 3 | – | (-0.36 ±0.47) | 3% | 14k |
| Shop | Act 4 | – | (-0.16 ±0.45) | 9% | 11k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/regen-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | +0.61 ±0.39 | 94% | 31k |
| Elite | (+0.09 ±0.60) | 85% | 10k |
| Boss | (+0.40 ±1.06) | 99% | 3,819 |
| Event fight | (+0.64 ±1.91) | 93% | 956 |

</details>

![When it is worth most](charts/regen-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | +0.48 ±0.40 | 100% | 32k |
| All full | +0.48 ±0.47 | 76% | 15k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/regen-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 4% | 14k |
| Act 2 | 7% | 17k |
| Act 3 | 3% | 14k |
| Act 4 | 10% | 9,712 |

</details>

![When the AI buys it](charts/regen-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 7% | 179 |
| 75-149 | 3% | 12k |
| 150-224 | 4% | 15k |
| 225-299 | 6% | 13k |
| 300 or more | 10% | 14k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/regen-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 78% | 39k |
| Elite fights | 91% | 11k |
| Act 1 boss | 99% | 2,432 |
| Act 2 boss | 94% | 2,166 |
| Act 3 bosses | 62% | 2,322 |
| Shield and Spear | 53% | 1,264 |
| The Heart | 100% | 1,761 |

</details>

- **Turn:** 1: 72%, 2-3: 16%, 4-6: 9%, 7 or later: 3% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 2%, 30-60% 14%, 60% or more 84%.
- **Most often in:** The Heart (4%), 3 Darklings (4%), Giant Head (3%), 3 Shapes (3%), Centurion and Healer (3%).
- **Thrown away instead:** 2% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**5 fights stand out** as places the AI turns to it; in 4 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 100% | 60% | +40 ±3 | 1,761 | -1.82 ±1.16 | -2.161 ±0.835 | No, worse |
| [Large Slime](../enemies/large-slime.md) (Act 1 hallway) | 80% | 66% | +14 ±3 | 1,023 | +14.25 ±0.60 | (+0.079 ±0.253) | Yes |
| [Lots of Slimes](../enemies/lots-of-slimes.md) (Act 1 hallway) | 80% | 68% | +12 ±4 | 570 | +14.30 ±0.72 | (+0.075 ±0.227) | Yes |
| [3 Cultists](../enemies/3-cultists.md) (Act 2 hallway) | 91% | 79% | +12 ±3 | 968 | +13.64 ±0.56 | (-0.077 ±0.409) | Yes |
| [3 Louse](../enemies/3-louse.md) (Act 1 hallway) | 77% | 67% | +10 ±3 | 1,056 | +13.93 ±0.40 | (+0.059 ±0.146) | Yes |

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

![Against the bosses](charts/regen-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | +6.66 ±0.97 | (-0.96 ±1.49) | 886 |
| Act 1: The Guardian | +11.30 ±0.70 | +1.00 ±0.93 | 789 |
| Act 1: Hexaghost | +9.38 ±0.77 | +1.69 ±1.40 | 935 |
| Act 2: Bronze Automaton | +10.35 ±0.75 | +1.57 ±1.15 | 887 |
| Act 2: The Champ | +10.21 ±0.88 | (+1.41 ±1.43) | 928 |
| Act 2: The Collector | +10.52 ±0.89 | +2.88 ±1.47 | 871 |
| Act 3: Awakened One | +4.96 ±0.64 | +0.88 ±0.83 | 766 |
| Act 3: Time Eater | +6.85 ±1.19 | +3.14 ±1.64 | 843 |
| Act 3: Donu and Deca | +5.40 ±0.55 | +1.03 ±0.75 | 837 |
| Act 4: Shield and Spear | +4.26 ±0.79 | (+0.35 ±0.70) | 1,004 |
| Act 4: The Heart | (-0.57 ±0.62) | -1.36 ±0.73 | 2,587 |

</details>

## Where it comes from

Of the 48k times a run got one: fight drops 89%, bought in shops 7%, events 3%, Neow <1%, Cauldron <1%.
