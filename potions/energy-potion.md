# Energy Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/energy-potion.html)** · hover for exact numbers, sortable tables

**Tier C** common potion, ranked 23 of 33. Getting it as a fight drop instead of another potion is worth -0.35 Heart wins per 100 runs.

- **Timing:** hurts least when dropped in Act 2 (-0.01), most in Act 1 (-0.86).
- **In shops:** the AI buys it 12% of the times it can pay (53 gold on average).
- **Drunk most readily at:** The Heart (99% of fights it was carried into).

## Rating

![Rating](charts/energy-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | C | -0.35 ±0.27 | 88% | 63k |
| Fight drop | Act 1 | D | -0.86 ±0.52 | 94% | 23k |
| Fight drop | Act 2 | C | (-0.01 ±0.47) | 92% | 20k |
| Fight drop | Act 3 | C | (-0.15 ±0.41) | 79% | 19k |
| Shop | All acts | – | (+0.03 ±0.24) | 11% | 80k |
| Shop | Act 1 | – | (+0.04 ±0.57) | 4% | 21k |
| Shop | Act 2 | – | (+0.10 ±0.46) | 11% | 25k |
| Shop | Act 3 | – | (-0.10 ±0.41) | 8% | 19k |
| Shop | Act 4 | – | (+0.06 ±0.39) | 28% | 14k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/energy-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | -0.61 ±0.34 | 88% | 42k |
| Elite | (+0.20 ±0.51) | 83% | 14k |
| Boss | (+0.23 ±0.90) | 98% | 5,358 |
| Event fight | (-0.38 ±1.65) | 91% | 1,303 |

</details>

![When it is worth most](charts/energy-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | -0.49 ±0.34 | 100% | 44k |
| All full | (-0.05 ±0.41) | 61% | 19k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/energy-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 4% | 20k |
| Act 2 | 12% | 24k |
| Act 3 | 8% | 19k |
| Act 4 | 29% | 14k |

</details>

![When the AI buys it](charts/energy-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 13% | 2,047 |
| 75-149 | 7% | 18k |
| 150-224 | 10% | 21k |
| 225-299 | 13% | 17k |
| 300 or more | 17% | 19k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/energy-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 13% | 129k |
| Elite fights | 36% | 44k |
| Act 1 boss | 60% | 7,976 |
| Act 2 boss | 40% | 8,748 |
| Act 3 bosses | 21% | 18k |
| Shield and Spear | 22% | 8,382 |
| The Heart | 99% | 7,288 |

</details>

- **Turn:** 1: 58%, 2-3: 27%, 4-6: 10%, 7 or later: 4% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 3%, 30-60% 12%, 60% or more 85%.
- **Most often in:** The Heart (15%), Slavers (5%), Reptomancer (4%), Book of Stabbing (3%), 3 Sentries (3%).
- **Thrown away instead:** 30% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**16 fights stand out** as places the AI turns to it; in 5 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 99% | 21% | +78 ±1 | 7,288 | -1.86 ±0.59 | -1.150 ±0.448 | No, worse |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 71% | 44% | +26 ±2 | 4,157 | +0.99 ±0.60 | (-0.198 ±0.448) | Yes |
| [2 Orb Walkers](../enemies/2-orb-walkers.md) (Act 3 event fight) | 45% | 19% | +26 ±4 | 2,267 | +0.59 ±0.57 | (-0.041 ±0.289) | Yes |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 32% | 11% | +21 ±2 | 1,648 | +0.73 ±0.68 | (+0.065 ±0.365) | Yes |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 26% | 11% | +16 ±1 | 2,327 | (-0.11 ±0.49) | (-0.122 ±0.161) | Not shown |
| [3 Sentries](../enemies/3-sentries.md) (Act 1 elite) | 60% | 45% | +15 ±2 | 3,174 | +0.57 ±0.56 | (-0.194 ±0.207) | Yes |
| [Time Eater](../enemies/time-eater.md) (Act 3 boss) | 28% | 17% | +11 ±1 | 6,193 | (-0.17 ±0.47) | (-0.086 ±0.357) | Not shown |
| [Hexaghost](../enemies/hexaghost.md) (Act 1 boss) | 66% | 55% | +11 ±2 | 2,751 | -0.96 ±0.69 | -1.030 ±0.661 | No, worse |
| [Cultist and Chosen](../enemies/cultist-and-chosen.md) (Act 2 hallway) | 26% | 15% | +11 ±1 | 3,147 | -1.01 ±0.47 | (-0.245 ±0.322) | No, worse |
| [Reptomancer](../enemies/reptomancer.md) (Act 3 elite) | 28% | 18% | +10 ±1 | 7,591 | (0.00 ±0.25) | -0.186 ±0.162 | No, worse |
| [Lots of Slimes](../enemies/lots-of-slimes.md) (Act 1 hallway) | 20% | 11% | +9 ±2 | 1,495 | +0.55 ±0.46 | (+0.065 ±0.131) | Yes |
| [Shelled Parasite and Fungi](../enemies/shelled-parasite-and-fungi.md) (Act 2 hallway) | 24% | 15% | +8 ±1 | 3,437 | -0.45 ±0.37 | (-0.103 ±0.217) | No, worse |
| [2 Thieves](../enemies/2-thieves.md) (Act 2 hallway) | 23% | 16% | +7 ±1 | 2,840 | (-0.26 ±0.37) | (-0.016 ±0.054) | Not shown |
| [Chosen and Byrds](../enemies/chosen-and-byrds.md) (Act 2 hallway) | 22% | 15% | +6 ±2 | 2,146 | -0.70 ±0.51 | -0.351 ±0.312 | No, worse |
| [Exordium Wildlife](../enemies/exordium-wildlife.md) (Act 1 hallway) | 17% | 11% | +6 ±1 | 2,262 | (+0.20 ±0.39) | (-0.127 ±0.138) | Not shown |
| [Jaw Worm](../enemies/jaw-worm.md) (Act 1 hallway) | 19% | 13% | +5 ±2 | 1,863 | (+0.17 ±0.37) | (+0.014 ±0.054) | Not shown |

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

![Against the bosses](charts/energy-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | -3.09 ±0.73 | -2.61 ±1.02 | 1,758 |
| Act 1: The Guardian | -1.12 ±0.55 | (-0.29 ±0.67) | 1,289 |
| Act 1: Hexaghost | -1.21 ±0.58 | -1.42 ±0.92 | 1,849 |
| Act 2: Bronze Automaton | -1.71 ±0.66 | (-0.72 ±0.96) | 1,206 |
| Act 2: The Champ | (-0.60 ±0.82) | (-0.47 ±1.33) | 1,158 |
| Act 2: The Collector | -0.73 ±0.72 | (+0.30 ±1.11) | 1,453 |
| Act 3: Awakened One | (-0.31 ±0.53) | (-0.17 ±0.71) | 1,070 |
| Act 3: Time Eater | (-0.43 ±0.75) | (-0.09 ±1.07) | 1,902 |
| Act 3: Donu and Deca | (+0.16 ±0.45) | (+0.19 ±0.59) | 1,108 |
| Act 4: Shield and Spear | +0.66 ±0.54 | (-0.03 ±0.48) | 1,945 |
| Act 4: The Heart | -1.17 ±0.36 | -0.58 ±0.43 | 8,378 |

</details>

## Where it comes from

Of the 66k times a run got one: fight drops 83%, bought in shops 14%, events 2%, Neow <1%, Cauldron <1%.
