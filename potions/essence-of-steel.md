# Essence of Steel

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/essence-of-steel.html)** · hover for exact numbers, sortable tables

**Tier D** uncommon potion, ranked 25 of 33. Getting it as a fight drop instead of another potion is worth -0.43 Heart wins per 100 runs.

- **Timing:** worth most when dropped in Act 3 (+0.10), least in Act 1 (-0.98).
- **In shops:** the AI buys it 2% of the times it can pay (79 gold on average).
- **Drunk most readily at:** The Heart (100% of fights it was carried into).

## Rating

![Rating](charts/essence-of-steel-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | D | -0.43 ±0.31 | 84% | 46k |
| Fight drop | Act 1 | D | -0.98 ±0.61 | 94% | 16k |
| Fight drop | Act 2 | C | (-0.32 ±0.55) | 88% | 14k |
| Fight drop | Act 3 | C | (+0.10 ±0.47) | 71% | 14k |
| Shop | All acts | – | (-0.24 ±0.28) | 2% | 59k |
| Shop | Act 1 | – | (-0.13 ±0.66) | <1% | 16k |
| Shop | Act 2 | – | (-0.33 ±0.53) | <1% | 18k |
| Shop | Act 3 | – | (-0.11 ±0.47) | <1% | 14k |
| Shop | Act 4 | – | (-0.42 ±0.45) | 7% | 11k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/essence-of-steel-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | -0.63 ±0.39 | 85% | 31k |
| Elite | (-0.11 ±0.60) | 79% | 10k |
| Boss | (-0.14 ±1.06) | 95% | 3,799 |
| Event fight | (+1.46 ±1.86) | 87% | 1,016 |

</details>

![When it is worth most](charts/essence-of-steel-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | -0.49 ±0.40 | 100% | 32k |
| All full | (-0.30 ±0.47) | 49% | 14k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/essence-of-steel-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | <1% | 14k |
| Act 2 | <1% | 17k |
| Act 3 | <1% | 14k |
| Act 4 | 7% | 9,853 |

</details>

![When the AI buys it](charts/essence-of-steel-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 3% | 188 |
| 75-149 | <1% | 13k |
| 150-224 | 1% | 15k |
| 225-299 | 2% | 13k |
| 300 or more | 3% | 14k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/essence-of-steel-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 26% | 62k |
| Elite fights | 43% | 19k |
| Act 1 boss | 77% | 3,969 |
| Act 2 boss | 42% | 3,818 |
| Act 3 bosses | 25% | 7,431 |
| Shield and Spear | 15% | 2,317 |
| The Heart | 100% | 2,947 |

</details>

- **Turn:** 1: 61%, 2-3: 27%, 4-6: 9%, 7 or later: 3% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 2%, 30-60% 11%, 60% or more 88%.
- **Most often in:** The Heart (10%), 3 Sentries (4%), 3 Darklings (3%), Lagavulin (3%), Hexaghost (3%).
- **Thrown away instead:** 28% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**14 fights stand out** as places the AI turns to it; in 6 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 100% | 25% | +75 ±2 | 2,947 | -3.72 ±0.91 | -1.721 ±0.683 | No, worse |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 73% | 45% | +27 ±3 | 1,383 | -1.77 ±1.01 | -1.229 ±0.742 | No, worse |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 44% | 19% | +25 ±2 | 1,377 | +1.79 ±0.63 | (-0.033 ±0.232) | Yes |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 43% | 19% | +24 ±3 | 930 | (+0.03 ±0.88) | (-0.027 ±0.468) | Not shown |
| [2 Orb Walkers](../enemies/2-orb-walkers.md) (Act 3 event fight) | 43% | 21% | +22 ±6 | 939 | (-0.26 ±0.86) | (-0.036 ±0.420) | Not shown |
| [3 Sentries](../enemies/3-sentries.md) (Act 1 elite) | 84% | 64% | +20 ±3 | 1,865 | +3.69 ±0.72 | (+0.092 ±0.255) | Yes |
| [Lots of Slimes](../enemies/lots-of-slimes.md) (Act 1 hallway) | 38% | 19% | +18 ±3 | 849 | +1.31 ±0.60 | -0.302 ±0.174 | Mixed |
| [Time Eater](../enemies/time-eater.md) (Act 3 boss) | 37% | 19% | +18 ±2 | 2,547 | (-0.64 ±0.71) | (-0.516 ±0.535) | Not shown |
| [Large Slime](../enemies/large-slime.md) (Act 1 hallway) | 35% | 19% | +16 ±2 | 1,493 | +1.27 ±0.50 | (-0.061 ±0.144) | Yes |
| [2 Thieves](../enemies/2-thieves.md) (Act 2 hallway) | 51% | 36% | +15 ±3 | 1,259 | +0.96 ±0.55 | (+0.014 ±0.065) | Yes |
| [Shelled Parasite and Fungi](../enemies/shelled-parasite-and-fungi.md) (Act 2 hallway) | 49% | 35% | +15 ±3 | 1,452 | +0.57 ±0.55 | (-0.151 ±0.338) | Yes |
| [Cultist and Chosen](../enemies/cultist-and-chosen.md) (Act 2 hallway) | 46% | 35% | +11 ±3 | 1,378 | (+0.10 ±0.70) | (+0.095 ±0.453) | Not shown |
| [Exordium Wildlife](../enemies/exordium-wildlife.md) (Act 1 hallway) | 29% | 20% | +10 ±2 | 1,320 | +1.00 ±0.51 | (+0.026 ±0.176) | Yes |
| [Hexaghost](../enemies/hexaghost.md) (Act 1 boss) | 81% | 73% | +8 ±3 | 1,386 | (+0.24 ±0.96) | (-0.249 ±0.919) | Not shown |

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

![Against the bosses](charts/essence-of-steel-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | -4.62 ±0.98 | -3.36 ±1.34 | 969 |
| Act 1: The Guardian | (+0.10 ±0.61) | (-0.01 ±0.73) | 1,056 |
| Act 1: Hexaghost | (-0.05 ±0.71) | (+0.13 ±1.15) | 1,171 |
| Act 2: Bronze Automaton | -1.39 ±0.93 | (-0.64 ±1.36) | 603 |
| Act 2: The Champ | (-0.09 ±1.04) | (+0.61 ±1.70) | 692 |
| Act 2: The Collector | -1.50 ±1.06 | (-1.21 ±1.67) | 662 |
| Act 3: Awakened One | -0.90 ±0.82 | (+0.08 ±1.05) | 485 |
| Act 3: Time Eater | -1.51 ±1.03 | (-0.09 ±1.45) | 1,083 |
| Act 3: Donu and Deca | -1.12 ±0.67 | (+0.36 ±0.91) | 539 |
| Act 4: Shield and Spear | -1.39 ±1.22 | (-0.36 ±1.15) | 429 |
| Act 4: The Heart | -2.84 ±0.52 | -1.41 ±0.62 | 3,767 |

</details>

## Where it comes from

Of the 42k times a run got one: fight drops 93%, bought in shops 2%, events 4%, Neow <1%, Cauldron <1%.
