# Strength Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/strength-potion.html)** · hover for exact numbers, sortable tables

**Tier C** common potion, ranked 17 of 33. Getting it as a fight drop instead of another potion makes no measurable difference.

- **Timing:** worth most when dropped in Act 1 (+0.53), least in Act 3 (-0.51).
- **In shops:** the AI buys it 12% of the times it can pay (53 gold on average).
- **Drunk most readily at:** The Heart (100% of fights it was carried into).

## Rating

![Rating](charts/strength-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | C | (+0.06 ±0.27) | 85% | 63k |
| Fight drop | Act 1 | B | +0.53 ±0.52 | 99% | 23k |
| Fight drop | Act 2 | C | (+0.14 ±0.48) | 92% | 19k |
| Fight drop | Act 3 | D | -0.51 ±0.40 | 67% | 19k |
| Shop | All acts | – | (-0.06 ±0.24) | 11% | 80k |
| Shop | Act 1 | – | (-0.09 ±0.57) | 28% | 21k |
| Shop | Act 2 | – | (-0.10 ±0.46) | 8% | 25k |
| Shop | Act 3 | – | (+0.10 ±0.41) | <1% | 19k |
| Shop | Act 4 | – | (-0.17 ±0.39) | 8% | 14k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/strength-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | (+0.11 ±0.34) | 88% | 42k |
| Elite | (+0.22 ±0.51) | 73% | 15k |
| Boss | (-0.60 ±0.91) | 96% | 5,210 |
| Event fight | (-0.77 ±1.65) | 85% | 1,306 |

</details>

![When it is worth most](charts/strength-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | (+0.20 ±0.34) | 100% | 44k |
| All full | (-0.27 ±0.41) | 52% | 20k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/strength-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 29% | 20k |
| Act 2 | 8% | 24k |
| Act 3 | <1% | 19k |
| Act 4 | 9% | 14k |

</details>

![When the AI buys it](charts/strength-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 15% | 1,970 |
| 75-149 | 14% | 18k |
| 150-224 | 10% | 21k |
| 225-299 | 11% | 18k |
| 300 or more | 12% | 19k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/strength-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 13% | 115k |
| Elite fights | 43% | 42k |
| Act 1 boss | 86% | 14k |
| Act 2 boss | 58% | 8,314 |
| Act 3 bosses | 18% | 8,325 |
| Shield and Spear | 16% | 3,174 |
| The Heart | 100% | 3,421 |

</details>

- **Turn:** 1: 77%, 2-3: 13%, 4-6: 8%, 7 or later: 3% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 2%, 30-60% 14%, 60% or more 83%.
- **Most often in:** Slime Boss (10%), The Heart (7%), Gremlin Nob (7%), Hexaghost (6%), Lagavulin (4%).
- **Thrown away instead:** 22% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**16 fights stand out** as places the AI turns to it; in 2 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 100% | 18% | +82 ±2 | 3,421 | -8.26 ±0.85 | -2.704 ±0.695 | No, worse |
| [Lagavulin (event fight)](../enemies/lagavulin-event.md) (Act 1 event fight) | 89% | 34% | +55 ±16 | 35 | (-0.23 ±7.37) | (+1.076 ±3.355) | Not shown |
| [Gremlin Nob (event fight)](../enemies/gremlin-nob-event.md) (Act 1 event fight) | 69% | 30% | +39 ±9 | 118 | (+1.84 ±3.88) | (+0.935 ±1.730) | Not shown |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 64% | 36% | +28 ±2 | 3,890 | -1.15 ±0.62 | (+0.120 ±0.453) | No, worse |
| [3 Sentries (event fight)](../enemies/3-sentries-event.md) (Act 1 event fight) | 56% | 30% | +26 ±7 | 189 | (+0.39 ±2.52) | (-0.266 ±0.852) | Not shown |
| [Gremlin Nob](../enemies/gremlin-nob.md) (Act 1 elite) | 71% | 45% | +26 ±2 | 6,015 | +2.14 ±0.57 | +0.375 ±0.279 | Yes |
| [Slime Boss](../enemies/slime-boss.md) (Act 1 boss) | 98% | 77% | +21 ±1 | 6,098 | +3.64 ±0.60 | +1.735 ±0.535 | Yes |
| [Cultist and Chosen](../enemies/cultist-and-chosen.md) (Act 2 hallway) | 37% | 17% | +20 ±1 | 3,001 | (-0.27 ±0.49) | (-0.009 ±0.309) | Not shown |
| [2 Orb Walkers](../enemies/2-orb-walkers.md) (Act 3 event fight) | 42% | 24% | +18 ±6 | 1,202 | (-0.26 ±0.77) | (+0.064 ±0.391) | Not shown |
| [Masked Bandits](../enemies/masked-bandits.md) (Act 2 event fight) | 54% | 37% | +16 ±5 | 912 | (-1.14 ±1.15) | (-0.085 ±0.564) | Not shown |
| [Time Eater](../enemies/time-eater.md) (Act 3 boss) | 27% | 14% | +14 ±2 | 2,864 | -2.12 ±0.67 | -0.847 ±0.544 | No, worse |
| [2 Thieves](../enemies/2-thieves.md) (Act 2 hallway) | 31% | 18% | +13 ±2 | 2,249 | -0.80 ±0.42 | (-0.023 ±0.062) | No, worse |
| [Reptomancer](../enemies/reptomancer.md) (Act 3 elite) | 32% | 21% | +12 ±2 | 3,988 | -0.52 ±0.34 | (+0.020 ±0.228) | No, worse |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 12% | 2% | +10 ±1 | 2,390 | -0.89 ±0.57 | (-0.160 ±0.271) | No, worse |
| [Chosen and Byrds](../enemies/chosen-and-byrds.md) (Act 2 hallway) | 26% | 18% | +8 ±2 | 1,914 | (-0.43 ±0.54) | (+0.104 ±0.312) | Not shown |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 7% | 2% | +5 ±1 | 3,278 | -0.86 ±0.42 | (+0.002 ±0.142) | No, worse |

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

![Against the bosses](charts/strength-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | +3.12 ±0.40 | +2.43 ±0.58 | 6,027 |
| Act 1: The Guardian | (-0.03 ±0.42) | +0.56 ±0.52 | 2,218 |
| Act 1: Hexaghost | +0.90 ±0.40 | +1.82 ±0.65 | 3,901 |
| Act 2: Bronze Automaton | (+0.41 ±0.56) | (+0.76 ±0.80) | 1,647 |
| Act 2: The Champ | +0.97 ±0.61 | +1.90 ±0.96 | 1,945 |
| Act 2: The Collector | (+0.50 ±0.62) | +1.07 ±0.93 | 1,878 |
| Act 3: Awakened One | -1.46 ±0.83 | -1.42 ±1.19 | 472 |
| Act 3: Time Eater | -3.25 ±1.07 | -3.09 ±1.64 | 998 |
| Act 3: Donu and Deca | -1.50 ±0.75 | -1.55 ±1.04 | 468 |
| Act 4: Shield and Spear | (+0.21 ±0.99) | (-0.05 ±0.92) | 662 |
| Act 4: The Heart | -5.20 ±0.48 | -2.22 ±0.60 | 4,559 |

</details>

## Where it comes from

Of the 65k times a run got one: fight drops 83%, bought in shops 14%, events 2%, Neow <1%, Cauldron <1%.
