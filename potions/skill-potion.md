# Skill Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/skill-potion.html)** · hover for exact numbers, sortable tables

**Tier C** common potion, ranked 19 of 33. Getting it as a fight drop instead of another potion makes no measurable difference.

- **In shops:** the AI buys it 18% of the times it can pay (53 gold on average).
- **Drunk most readily at:** The Heart (100% of fights it was carried into).

## Rating

![Rating](charts/skill-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | C | (+0.04 ±0.27) | 94% | 64k |
| Fight drop | Act 1 | C | (+0.20 ±0.52) | 96% | 22k |
| Fight drop | Act 2 | C | (+0.10 ±0.47) | 97% | 20k |
| Fight drop | Act 3 | C | (-0.24 ±0.41) | 91% | 19k |
| Shop | All acts | – | (-0.08 ±0.24) | 18% | 80k |
| Shop | Act 1 | – | (-0.21 ±0.57) | 8% | 21k |
| Shop | Act 2 | – | (-0.14 ±0.46) | 15% | 25k |
| Shop | Act 3 | – | (-0.10 ±0.41) | 11% | 19k |
| Shop | Act 4 | – | (+0.24 ±0.39) | 44% | 14k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/skill-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | (-0.04 ±0.34) | 95% | 43k |
| Elite | (+0.25 ±0.51) | 91% | 14k |
| Boss | (+0.38 ±0.91) | 99% | 5,177 |
| Event fight | (-0.65 ±1.69) | 96% | 1,253 |

</details>

![When it is worth most](charts/skill-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | (+0.13 ±0.34) | 100% | 44k |
| All full | (-0.14 ±0.41) | 81% | 20k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/skill-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 9% | 20k |
| Act 2 | 15% | 24k |
| Act 3 | 11% | 19k |
| Act 4 | 46% | 14k |

</details>

![When the AI buys it](charts/skill-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 20% | 2,014 |
| 75-149 | 12% | 18k |
| 150-224 | 15% | 21k |
| 225-299 | 20% | 18k |
| 300 or more | 25% | 19k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/skill-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 15% | 140k |
| Elite fights | 34% | 51k |
| Act 1 boss | 67% | 8,531 |
| Act 2 boss | 33% | 9,037 |
| Act 3 bosses | 15% | 25k |
| Shield and Spear | 16% | 15k |
| The Heart | 100% | 13k |

</details>

- **Turn:** 1: 65%, 2-3: 24%, 4-6: 7%, 7 or later: 3% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 2%, 30-60% 9%, 60% or more 89%.
- **Most often in:** The Heart (21%), Slavers (5%), Gremlin Nob (4%), Shield and Spear (3%), 3 Sentries (3%).
- **Thrown away instead:** 24% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**13 fights stand out** as places the AI turns to it; in 5 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 100% | 15% | +85 ±1 | 13k | (-0.27 ±0.46) | (-0.055 ±0.325) | Not shown |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 75% | 37% | +38 ±2 | 4,477 | +1.63 ±0.58 | (+0.290 ±0.440) | Yes |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 33% | 8% | +25 ±1 | 1,646 | +1.30 ±0.68 | (+0.122 ±0.325) | Yes |
| [2 Orb Walkers](../enemies/2-orb-walkers.md) (Act 3 event fight) | 38% | 13% | +24 ±3 | 2,659 | +0.61 ±0.53 | (-0.049 ±0.251) | Yes |
| [Gremlin Nob](../enemies/gremlin-nob.md) (Act 1 elite) | 76% | 54% | +22 ±2 | 3,634 | (-0.08 ±0.71) | (-0.342 ±0.345) | Not shown |
| [Hexaghost](../enemies/hexaghost.md) (Act 1 boss) | 74% | 59% | +15 ±2 | 2,969 | +1.81 ±0.67 | +0.800 ±0.635 | Yes |
| [Masked Bandits](../enemies/masked-bandits.md) (Act 2 event fight) | 55% | 41% | +14 ±5 | 1,168 | (+0.84 ±1.03) | (-0.169 ±0.478) | Not shown |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 21% | 8% | +13 ±1 | 2,319 | (+0.18 ±0.49) | (+0.108 ±0.181) | Not shown |
| [Cultist and Chosen](../enemies/cultist-and-chosen.md) (Act 2 hallway) | 30% | 20% | +10 ±1 | 3,191 | -0.53 ±0.47 | (-0.065 ±0.297) | No, worse |
| [Time Eater](../enemies/time-eater.md) (Act 3 boss) | 22% | 12% | +10 ±1 | 8,298 | (-0.31 ±0.41) | -0.419 ±0.305 | No, worse |
| [Shelled Parasite and Fungi](../enemies/shelled-parasite-and-fungi.md) (Act 2 hallway) | 29% | 20% | +9 ±1 | 3,407 | (+0.16 ±0.37) | (+0.154 ±0.208) | Not shown |
| [Lots of Slimes](../enemies/lots-of-slimes.md) (Act 1 hallway) | 17% | 9% | +9 ±1 | 1,534 | (-0.02 ±0.45) | (+0.065 ±0.129) | Not shown |
| [3 Darklings](../enemies/3-darklings.md) (Act 3 hallway) | 15% | 9% | +6 ±1 | 11k | +0.23 ±0.13 | (-0.019 ±0.021) | Yes |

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

![Against the bosses](charts/skill-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | -2.79 ±0.68 | -1.76 ±0.92 | 2,133 |
| Act 1: The Guardian | -1.04 ±0.53 | (+0.28 ±0.63) | 1,455 |
| Act 1: Hexaghost | +0.57 ±0.53 | +1.09 ±0.83 | 2,259 |
| Act 2: Bronze Automaton | -2.39 ±0.75 | (-1.06 ±1.14) | 973 |
| Act 2: The Champ | -3.23 ±0.89 | -2.86 ±1.46 | 1,004 |
| Act 2: The Collector | -2.85 ±0.77 | -1.84 ±1.25 | 1,233 |
| Act 3: Awakened One | -1.15 ±0.60 | (-0.30 ±0.79) | 877 |
| Act 3: Time Eater | -4.05 ±0.77 | -3.50 ±1.10 | 1,932 |
| Act 3: Donu and Deca | -0.84 ±0.47 | (-0.15 ±0.65) | 1,146 |
| Act 4: Shield and Spear | -1.81 ±0.50 | (-0.15 ±0.44) | 2,372 |
| Act 4: The Heart | (-0.22 ±0.28) | (+0.16 ±0.33) | 14k |

</details>

## Where it comes from

Of the 76k times a run got one: fight drops 79%, bought in shops 19%, events 2%, Neow <1%, Cauldron <1%.
