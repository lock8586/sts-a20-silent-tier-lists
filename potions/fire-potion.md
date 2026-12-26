# Fire Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/fire-potion.html)** · hover for exact numbers, sortable tables

**Tier C** common potion, ranked 14 of 33. Getting it as a fight drop instead of another potion makes no measurable difference.

- **Timing:** worth most when dropped in Act 2 (+0.56), least in Act 3 (-0.09).
- **In shops:** the AI buys it 13% of the times it can pay (53 gold on average).
- **Drunk most readily at:** The Heart (100% of fights it was carried into).

## Rating

![Rating](charts/fire-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | C | (+0.23 ±0.27) | 86% | 63k |
| Fight drop | Act 1 | C | (+0.23 ±0.52) | 99% | 23k |
| Fight drop | Act 2 | A | +0.56 ±0.47 | 94% | 20k |
| Fight drop | Act 3 | C | (-0.09 ±0.41) | 67% | 19k |
| Shop | All acts | – | (-0.03 ±0.24) | 12% | 80k |
| Shop | Act 1 | – | (+0.03 ±0.57) | 27% | 21k |
| Shop | Act 2 | – | (-0.08 ±0.45) | 11% | 25k |
| Shop | Act 3 | – | (+0.12 ±0.41) | <1% | 19k |
| Shop | Act 4 | – | (-0.25 ±0.39) | 9% | 14k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/fire-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | (+0.31 ±0.34) | 89% | 42k |
| Elite | (+0.12 ±0.51) | 72% | 14k |
| Boss | (-0.13 ±0.91) | 97% | 5,206 |
| Event fight | (+0.66 ±1.67) | 87% | 1,282 |

</details>

![When it is worth most](charts/fire-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | (+0.28 ±0.34) | 100% | 44k |
| All full | (+0.14 ±0.41) | 54% | 20k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/fire-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 29% | 20k |
| Act 2 | 12% | 25k |
| Act 3 | <1% | 19k |
| Act 4 | 9% | 14k |

</details>

![When the AI buys it](charts/fire-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 15% | 2,003 |
| 75-149 | 13% | 18k |
| 150-224 | 11% | 21k |
| 225-299 | 12% | 18k |
| 300 or more | 15% | 20k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/fire-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 15% | 131k |
| Elite fights | 51% | 45k |
| Act 1 boss | 61% | 10k |
| Act 2 boss | 32% | 8,180 |
| Act 3 bosses | 16% | 7,113 |
| Shield and Spear | 20% | 2,612 |
| The Heart | 100% | 2,816 |

</details>

- **Turn:** 1: 45%, 2-3: 30%, 4-6: 18%, 7 or later: 7% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 3%, 30-60% 13%, 60% or more 84%.
- **Most often in:** 3 Sentries (7%), Gremlin Nob (7%), The Heart (6%), Slavers (6%), Slime Boss (6%).
- **Thrown away instead:** 22% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**17 fights stand out** as places the AI turns to it; in 10 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 100% | 16% | +84 ±2 | 2,816 | -6.78 ±0.93 | -3.180 ±0.764 | No, worse |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 72% | 32% | +40 ±2 | 5,086 | +0.69 ±0.55 | +0.689 ±0.408 | Yes |
| [Slime Boss](../enemies/slime-boss.md) (Act 1 boss) | 83% | 48% | +35 ±2 | 4,244 | +2.13 ±0.71 | +1.417 ±0.602 | Yes |
| [3 Sentries (event fight)](../enemies/3-sentries-event.md) (Act 1 event fight) | 77% | 52% | +25 ±9 | 161 | +3.71 ±2.71 | (+0.293 ±0.842) | Yes |
| [Masked Bandits](../enemies/masked-bandits.md) (Act 2 event fight) | 64% | 40% | +25 ±5 | 1,304 | +2.12 ±0.98 | (+0.385 ±0.484) | Yes |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 27% | 4% | +23 ±1 | 2,091 | +1.65 ±0.60 | +0.433 ±0.314 | Yes |
| [Cultist and Chosen](../enemies/cultist-and-chosen.md) (Act 2 hallway) | 32% | 15% | +18 ±1 | 3,725 | +0.46 ±0.44 | (+0.158 ±0.268) | Yes |
| [2 Orb Walkers](../enemies/2-orb-walkers.md) (Act 3 event fight) | 34% | 19% | +15 ±5 | 1,391 | -1.15 ±0.71 | (-0.383 ±0.386) | No, worse |
| [Gremlin Nob](../enemies/gremlin-nob.md) (Act 1 elite) | 76% | 62% | +14 ±2 | 5,705 | +2.79 ±0.58 | +0.475 ±0.287 | Yes |
| [3 Sentries](../enemies/3-sentries.md) (Act 1 elite) | 76% | 62% | +13 ±2 | 5,898 | +2.42 ±0.42 | +0.174 ±0.154 | Yes |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 18% | 5% | +13 ±1 | 3,054 | (+0.25 ±0.43) | (+0.155 ±0.156) | Not shown |
| [The Collector](../enemies/the-collector.md) (Act 2 boss) | 39% | 29% | +10 ±2 | 2,732 | (-0.27 ±0.67) | (-0.092 ±0.551) | Not shown |
| [Reptomancer](../enemies/reptomancer.md) (Act 3 elite) | 41% | 32% | +10 ±2 | 4,405 | +0.37 ±0.32 | (+0.014 ±0.208) | Yes |
| [Sentry and Sphere](../enemies/sentry-and-sphere.md) (Act 2 hallway) | 25% | 15% | +9 ±1 | 2,504 | +0.44 ±0.40 | (+0.062 ±0.203) | Yes |
| [Chosen and Byrds](../enemies/chosen-and-byrds.md) (Act 2 hallway) | 25% | 16% | +9 ±1 | 2,449 | (+0.33 ±0.48) | (+0.156 ±0.292) | Not shown |
| [2 Thieves](../enemies/2-thieves.md) (Act 2 hallway) | 23% | 15% | +8 ±1 | 3,262 | (-0.22 ±0.35) | (-0.024 ±0.067) | Not shown |
| [Time Eater](../enemies/time-eater.md) (Act 3 boss) | 20% | 14% | +6 ±2 | 2,348 | -2.20 ±0.73 | -1.048 ±0.580 | No, worse |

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

![Against the bosses](charts/fire-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | +1.72 ±0.52 | +2.08 ±0.73 | 3,559 |
| Act 1: The Guardian | (+0.16 ±0.53) | (+0.12 ±0.64) | 1,424 |
| Act 1: Hexaghost | -6.19 ±0.63 | -4.47 ±1.04 | 1,536 |
| Act 2: Bronze Automaton | -1.04 ±0.72 | -1.36 ±1.05 | 1,015 |
| Act 2: The Champ | (-0.53 ±0.87) | (-1.19 ±1.39) | 986 |
| Act 2: The Collector | -1.17 ±0.75 | (-0.94 ±1.16) | 1,278 |
| Act 3: Awakened One | (-0.33 ±0.76) | (-0.23 ±1.04) | 590 |
| Act 3: Time Eater | -2.69 ±1.25 | -3.94 ±1.81 | 799 |
| Act 3: Donu and Deca | (-0.65 ±0.74) | -1.66 ±1.07 | 492 |
| Act 4: Shield and Spear | +1.35 ±0.87 | (-0.43 ±0.79) | 876 |
| Act 4: The Heart | -4.63 ±0.51 | -2.82 ±0.64 | 4,016 |

</details>

## Where it comes from

Of the 66k times a run got one: fight drops 82%, bought in shops 15%, events 2%, Neow <1%, Cauldron <1%.
