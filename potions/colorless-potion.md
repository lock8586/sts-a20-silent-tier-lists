# Colorless Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/colorless-potion.html)** · hover for exact numbers, sortable tables

**Tier B** common potion, ranked 9 of 33. Getting it as a fight drop instead of another potion is worth +0.53 Heart wins per 100 runs.

- **Timing:** worth most when dropped in Act 1 (+1.07), least in Act 3 (-0.01).
- **In shops:** the AI buys it 13% of the times it can pay (53 gold on average).
- **Drunk most readily at:** The Heart (100% of fights it was carried into).

## Rating

![Rating](charts/colorless-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | B | +0.53 ±0.27 | 93% | 63k |
| Fight drop | Act 1 | A | +1.07 ±0.52 | 98% | 23k |
| Fight drop | Act 2 | C | (+0.47 ±0.47) | 96% | 20k |
| Fight drop | Act 3 | C | (-0.01 ±0.40) | 86% | 19k |
| Shop | All acts | – | +0.26 ±0.24 | 13% | 81k |
| Shop | Act 1 | – | (+0.46 ±0.57) | 12% | 21k |
| Shop | Act 2 | – | +0.49 ±0.45 | 13% | 26k |
| Shop | Act 3 | – | (-0.05 ±0.41) | 4% | 19k |
| Shop | Act 4 | – | (-0.04 ±0.39) | 25% | 15k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/colorless-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | +0.59 ±0.34 | 94% | 42k |
| Elite | (+0.26 ±0.51) | 88% | 14k |
| Boss | +1.00 ±0.90 | 98% | 5,353 |
| Event fight | (-0.23 ±1.69) | 94% | 1,255 |

</details>

![When it is worth most](charts/colorless-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | +0.72 ±0.34 | 100% | 44k |
| All full | (+0.12 ±0.41) | 77% | 19k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/colorless-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 12% | 20k |
| Act 2 | 13% | 25k |
| Act 3 | 4% | 19k |
| Act 4 | 26% | 14k |

</details>

![When the AI buys it](charts/colorless-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 17% | 2,029 |
| 75-149 | 9% | 18k |
| 150-224 | 11% | 21k |
| 225-299 | 14% | 18k |
| 300 or more | 17% | 20k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/colorless-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 17% | 120k |
| Elite fights | 44% | 45k |
| Act 1 boss | 74% | 8,497 |
| Act 2 boss | 42% | 8,098 |
| Act 3 bosses | 16% | 17k |
| Shield and Spear | 18% | 8,580 |
| The Heart | 100% | 7,904 |

</details>

- **Turn:** 1: 75%, 2-3: 17%, 4-6: 5%, 7 or later: 2% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 2%, 30-60% 10%, 60% or more 88%.
- **Most often in:** The Heart (14%), Slavers (5%), Gremlin Nob (5%), 3 Sentries (4%), Slime Boss (4%).
- **Thrown away instead:** 23% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**16 fights stand out** as places the AI turns to it; in 2 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 100% | 16% | +84 ±1 | 7,904 | -3.10 ±0.57 | -1.239 ±0.429 | No, worse |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 80% | 41% | +39 ±2 | 4,289 | (+0.03 ±0.59) | (-0.188 ±0.455) | Not shown |
| [Gremlin Nob (event fight)](../enemies/gremlin-nob-event.md) (Act 1 event fight) | 82% | 53% | +29 ±13 | 66 | (+0.68 ±5.07) | (+0.944 ±2.304) | Not shown |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 33% | 8% | +25 ±1 | 1,598 | (-0.05 ±0.69) | (+0.260 ±0.335) | Not shown |
| [Slime Boss](../enemies/slime-boss.md) (Act 1 boss) | 88% | 69% | +19 ±2 | 3,125 | +1.29 ±0.83 | (+0.031 ±0.697) | Yes |
| [Masked Bandits](../enemies/masked-bandits.md) (Act 2 event fight) | 64% | 45% | +19 ±5 | 1,045 | (+0.50 ±1.08) | (+0.154 ±0.538) | Not shown |
| [2 Orb Walkers](../enemies/2-orb-walkers.md) (Act 3 event fight) | 44% | 26% | +18 ±5 | 1,945 | (+0.19 ±0.61) | (+0.096 ±0.306) | Not shown |
| [Cultist and Chosen](../enemies/cultist-and-chosen.md) (Act 2 hallway) | 38% | 20% | +18 ±2 | 3,005 | (-0.40 ±0.49) | (+0.102 ±0.309) | Not shown |
| [Hexaghost](../enemies/hexaghost.md) (Act 1 boss) | 82% | 67% | +15 ±2 | 2,948 | +1.78 ±0.67 | (+0.296 ±0.639) | Yes |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 22% | 8% | +14 ±1 | 2,304 | -0.82 ±0.49 | (-0.054 ±0.172) | No, worse |
| [Gremlin Nob](../enemies/gremlin-nob.md) (Act 1 elite) | 79% | 68% | +12 ±2 | 3,935 | (+0.60 ±0.69) | -0.340 ±0.332 | No, worse |
| [Time Eater](../enemies/time-eater.md) (Act 3 boss) | 21% | 13% | +8 ±1 | 5,639 | (-0.42 ±0.49) | (-0.008 ±0.377) | Not shown |
| [Shelled Parasite and Fungi](../enemies/shelled-parasite-and-fungi.md) (Act 2 hallway) | 29% | 21% | +8 ±1 | 3,192 | (-0.28 ±0.38) | (-0.193 ±0.235) | Not shown |
| [3 Darklings](../enemies/3-darklings.md) (Act 3 hallway) | 22% | 15% | +7 ±1 | 8,184 | (-0.08 ±0.15) | (+0.013 ±0.024) | Not shown |
| [Lots of Slimes](../enemies/lots-of-slimes.md) (Act 1 hallway) | 15% | 9% | +6 ±2 | 1,470 | -0.61 ±0.46 | (+0.009 ±0.145) | No, worse |
| [Exordium Wildlife](../enemies/exordium-wildlife.md) (Act 1 hallway) | 14% | 9% | +5 ±1 | 2,298 | -0.42 ±0.39 | (+0.003 ±0.129) | No, worse |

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

![Against the bosses](charts/colorless-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | +0.91 ±0.58 | (+0.27 ±0.81) | 2,826 |
| Act 1: The Guardian | -2.13 ±0.58 | (-0.61 ±0.70) | 1,184 |
| Act 1: Hexaghost | +1.01 ±0.50 | (+0.63 ±0.79) | 2,477 |
| Act 2: Bronze Automaton | (-0.52 ±0.66) | (-0.01 ±0.97) | 1,190 |
| Act 2: The Champ | -1.50 ±0.82 | (-0.13 ±1.36) | 1,146 |
| Act 2: The Collector | -0.75 ±0.72 | (-0.75 ±1.14) | 1,420 |
| Act 3: Awakened One | (-0.63 ±0.66) | (-0.18 ±0.86) | 760 |
| Act 3: Time Eater | -3.61 ±0.91 | -1.95 ±1.34 | 1,367 |
| Act 3: Donu and Deca | -1.16 ±0.54 | (+0.17 ±0.75) | 831 |
| Act 4: Shield and Spear | -1.48 ±0.61 | (+0.17 ±0.55) | 1,667 |
| Act 4: The Heart | -2.21 ±0.34 | -1.13 ±0.41 | 9,092 |

</details>

## Where it comes from

Of the 71k times a run got one: fight drops 83%, bought in shops 14%, events 2%, Neow <1%, Cauldron <1%.
