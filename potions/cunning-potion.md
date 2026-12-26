# Cunning Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/cunning-potion.html)** · hover for exact numbers, sortable tables

**Tier B** uncommon potion, ranked 12 of 33. Getting it as a fight drop instead of another potion is worth +0.33 Heart wins per 100 runs.

- **Timing:** worth most when dropped in Act 1 (+1.64), least in Act 3 (-0.51).
- **In shops:** the AI buys it 3% of the times it can pay (79 gold on average).
- **Drunk most readily at:** The Heart (94% of fights it was carried into).

## Rating

![Rating](charts/cunning-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | B | +0.33 ±0.31 | 85% | 46k |
| Fight drop | Act 1 | A | +1.64 ±0.61 | 100% | 16k |
| Fight drop | Act 2 | C | (-0.27 ±0.55) | 94% | 14k |
| Fight drop | Act 3 | D | -0.51 ±0.48 | 65% | 14k |
| Shop | All acts | – | (-0.22 ±0.28) | 3% | 59k |
| Shop | Act 1 | – | (-0.31 ±0.66) | 6% | 16k |
| Shop | Act 2 | – | (-0.46 ±0.52) | 3% | 18k |
| Shop | Act 3 | – | (+0.25 ±0.47) | <1% | 14k |
| Shop | Act 4 | – | (-0.28 ±0.45) | 4% | 11k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/cunning-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | +0.43 ±0.40 | 89% | 31k |
| Elite | (+0.04 ±0.60) | 70% | 10k |
| Boss | (+0.13 ±1.07) | 96% | 3,769 |
| Event fight | (+0.92 ±1.97) | 83% | 896 |

</details>

![When it is worth most](charts/cunning-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | +0.43 ±0.40 | 100% | 32k |
| All full | (+0.09 ±0.48) | 52% | 14k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/cunning-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 6% | 14k |
| Act 2 | 3% | 17k |
| Act 3 | <1% | 14k |
| Act 4 | 4% | 9,838 |

</details>

![When the AI buys it](charts/cunning-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 2% | 217 |
| 75-149 | 2% | 12k |
| 150-224 | 3% | 15k |
| 225-299 | 4% | 13k |
| 300 or more | 5% | 14k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/cunning-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 20% | 80k |
| Elite fights | 46% | 27k |
| Act 1 boss | 62% | 7,788 |
| Act 2 boss | 43% | 5,207 |
| Act 3 bosses | 23% | 4,240 |
| Shield and Spear | 23% | 1,246 |
| The Heart | 94% | 1,605 |

</details>

- **Turn:** 1: 43%, 2-3: 32%, 4-6: 18%, 7 or later: 7% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 3%, 30-60% 13%, 60% or more 83%.
- **Most often in:** Slime Boss (6%), Slavers (6%), The Heart (5%), Gremlin Nob (5%), 3 Sentries (5%).
- **Thrown away instead:** 19% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**13 fights stand out** as places the AI turns to it; in 5 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 94% | 23% | +71 ±2 | 1,605 | -9.55 ±1.23 | -4.950 ±1.013 | No, worse |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 72% | 33% | +40 ±2 | 3,291 | +2.04 ±0.67 | +1.033 ±0.509 | Yes |
| [Slime Boss](../enemies/slime-boss.md) (Act 1 boss) | 80% | 49% | +31 ±2 | 3,252 | +3.44 ±0.79 | +1.647 ±0.705 | Yes |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 30% | 5% | +25 ±1 | 1,444 | +2.30 ±0.71 | +0.451 ±0.375 | Yes |
| [Cultist and Chosen](../enemies/cultist-and-chosen.md) (Act 2 hallway) | 43% | 20% | +24 ±2 | 2,146 | (+0.11 ±0.57) | (+0.183 ±0.390) | Not shown |
| [Gremlin Nob](../enemies/gremlin-nob.md) (Act 1 elite) | 62% | 48% | +14 ±2 | 3,549 | +3.48 ±0.72 | +0.453 ±0.362 | Yes |
| [Chosen and Byrds](../enemies/chosen-and-byrds.md) (Act 2 hallway) | 34% | 21% | +14 ±2 | 1,513 | +0.65 ±0.60 | (-0.029 ±0.363) | Yes |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 18% | 5% | +13 ±1 | 1,917 | (+0.39 ±0.53) | (+0.094 ±0.203) | Not shown |
| [Sentry and Sphere](../enemies/sentry-and-sphere.md) (Act 2 hallway) | 31% | 21% | +10 ±2 | 1,606 | (+0.26 ±0.49) | (+0.124 ±0.294) | Not shown |
| [3 Shapes](../enemies/3-shapes.md) (Act 3 hallway) | 43% | 33% | +10 ±2 | 2,730 | (+0.05 ±0.18) | (+0.007 ±0.031) | Not shown |
| [3 Darklings](../enemies/3-darklings.md) (Act 3 hallway) | 42% | 32% | +9 ±2 | 3,812 | (0.00 ±0.21) | (-0.019 ±0.029) | Not shown |
| [2 Thieves](../enemies/2-thieves.md) (Act 2 hallway) | 31% | 21% | +9 ±2 | 2,214 | (+0.10 ±0.42) | (+0.015 ±0.051) | Not shown |
| [Lots of Slimes](../enemies/lots-of-slimes.md) (Act 1 hallway) | 13% | 6% | +8 ±1 | 1,301 | (+0.11 ±0.49) | (+0.091 ±0.164) | Not shown |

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

![Against the bosses](charts/cunning-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | +2.33 ±0.58 | +1.89 ±0.84 | 2,659 |
| Act 1: The Guardian | (-0.23 ±0.65) | (-0.63 ±0.79) | 924 |
| Act 1: Hexaghost | -4.30 ±0.68 | -3.83 ±1.11 | 1,333 |
| Act 2: Bronze Automaton | (-0.70 ±0.76) | -1.33 ±1.12 | 891 |
| Act 2: The Champ | (-0.48 ±0.94) | (-0.95 ±1.51) | 837 |
| Act 2: The Collector | -0.89 ±0.86 | (-0.16 ±1.32) | 984 |
| Act 3: Awakened One | (-0.33 ±0.86) | (-0.73 ±1.17) | 465 |
| Act 3: Time Eater | -2.03 ±1.43 | (-1.94 ±2.11) | 565 |
| Act 3: Donu and Deca | (-0.71 ±0.79) | (-0.06 ±1.17) | 434 |
| Act 4: Shield and Spear | +1.32 ±1.19 | (+0.34 ±1.12) | 485 |
| Act 4: The Heart | -5.03 ±0.65 | -2.86 ±0.81 | 2,347 |

</details>

## Where it comes from

Of the 43k times a run got one: fight drops 91%, bought in shops 4%, events 3%, Neow <1%, Cauldron <1%.
