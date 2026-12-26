# Ancient Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/ancient-potion.html)** · hover for exact numbers, sortable tables

**Tier D** uncommon potion, ranked 27 of 33. Getting it as a fight drop instead of another potion is worth -0.46 Heart wins per 100 runs.

- **Timing:** worth most when dropped in Act 3 (+0.11), least in Act 1 (-1.19).
- **In shops:** the AI buys it 8% of the times it can pay (79 gold on average).
- **Drunk most readily at:** The Heart (100% of fights it was carried into).

## Rating

![Rating](charts/ancient-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | D | -0.46 ±0.31 | 87% | 46k |
| Fight drop | Act 1 | D | -1.19 ±0.61 | 90% | 16k |
| Fight drop | Act 2 | C | (-0.31 ±0.55) | 88% | 14k |
| Fight drop | Act 3 | C | (+0.11 ±0.47) | 83% | 14k |
| Shop | All acts | – | (-0.01 ±0.28) | 7% | 59k |
| Shop | Act 1 | – | (-0.08 ±0.66) | 0% | 16k |
| Shop | Act 2 | – | (+0.19 ±0.53) | <1% | 18k |
| Shop | Act 3 | – | (-0.20 ±0.47) | 4% | 14k |
| Shop | Act 4 | – | (-0.01 ±0.45) | 33% | 11k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/ancient-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | -0.61 ±0.40 | 86% | 31k |
| Elite | (-0.35 ±0.60) | 86% | 10k |
| Boss | (+0.58 ±1.06) | 96% | 3,785 |
| Event fight | (-0.94 ±1.93) | 90% | 954 |

</details>

![When it is worth most](charts/ancient-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | -0.76 ±0.40 | 100% | 32k |
| All full | (+0.20 ±0.48) | 57% | 14k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/ancient-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | <1% | 14k |
| Act 2 | <1% | 17k |
| Act 3 | 5% | 14k |
| Act 4 | 35% | 9,814 |

</details>

![When the AI buys it](charts/ancient-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 13% | 213 |
| 75-149 | 4% | 13k |
| 150-224 | 5% | 15k |
| 225-299 | 8% | 13k |
| 300 or more | 13% | 14k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/ancient-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 11% | 105k |
| Elite fights | 15% | 35k |
| Act 1 boss | 31% | 4,998 |
| Act 2 boss | 28% | 6,246 |
| Act 3 bosses | 13% | 25k |
| Shield and Spear | 3% | 13k |
| The Heart | 100% | 14k |

</details>

- **Turn:** 1: 76%, 2-3: 13%, 4-6: 8%, 7 or later: 4% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 2%, 30-60% 10%, 60% or more 88%.
- **Most often in:** The Heart (37%), Time Eater (6%), Gremlin Nob (3%), Cultist and Chosen (3%), Snecko (3%).
- **Thrown away instead:** 31% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**16 fights stand out** as places the AI turns to it; in 5 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 100% | 13% | +87 ±1 | 14k | +2.96 ±0.45 | +0.880 ±0.339 | Yes |
| [Gremlin Nob (event fight)](../enemies/gremlin-nob-event.md) (Act 1 event fight) | 61% | 16% | +45 ±13 | 36 | (+1.58 ±6.84) | (+0.382 ±2.081) | Not shown |
| [Gremlin Nob](../enemies/gremlin-nob.md) (Act 1 elite) | 66% | 23% | +43 ±2 | 1,925 | -2.49 ±0.98 | (+0.164 ±0.439) | No, worse |
| [Masked Bandits](../enemies/masked-bandits.md) (Act 2 event fight) | 69% | 29% | +40 ±6 | 706 | (+0.15 ±1.31) | (+0.198 ±0.608) | Not shown |
| [Cultist and Chosen](../enemies/cultist-and-chosen.md) (Act 2 hallway) | 54% | 18% | +36 ±2 | 2,171 | +3.61 ±0.56 | +0.437 ±0.348 | Yes |
| [Slime Boss](../enemies/slime-boss.md) (Act 1 boss) | 52% | 23% | +29 ±3 | 1,448 | -7.03 ±1.23 | -3.499 ±1.009 | No, worse |
| [Chosen and Byrds](../enemies/chosen-and-byrds.md) (Act 2 hallway) | 46% | 19% | +27 ±2 | 1,447 | +2.43 ±0.61 | (+0.309 ±0.347) | Yes |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 38% | 13% | +25 ±2 | 2,085 | -4.65 ±0.84 | -1.149 ±0.559 | No, worse |
| [Time Eater](../enemies/time-eater.md) (Act 3 boss) | 28% | 5% | +23 ±1 | 8,617 | (+0.13 ±0.40) | (-0.115 ±0.306) | Not shown |
| [Snecko](../enemies/snecko.md) (Act 2 hallway) | 41% | 18% | +23 ±2 | 2,838 | +1.62 ±0.36 | +0.188 ±0.160 | Yes |
| [Chosen](../enemies/chosen.md) (Act 2 hallway) | 32% | 18% | +14 ±2 | 2,139 | +0.87 ±0.45 | (+0.049 ±0.094) | Yes |
| [The Collector](../enemies/the-collector.md) (Act 2 boss) | 37% | 23% | +14 ±2 | 2,083 | (-0.07 ±0.77) | (+0.131 ±0.611) | Not shown |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 26% | 12% | +14 ±2 | 1,062 | -3.58 ±0.84 | -0.472 ±0.428 | No, worse |
| [Large Slime](../enemies/large-slime.md) (Act 1 hallway) | 23% | 12% | +11 ±2 | 1,829 | -1.08 ±0.45 | (-0.010 ±0.143) | No, worse |
| [2 Orb Walkers](../enemies/2-orb-walkers.md) (Act 3 event fight) | 14% | 5% | +9 ±2 | 2,055 | -1.79 ±0.60 | -0.480 ±0.273 | No, worse |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 20% | 13% | +7 ±2 | 1,484 | -1.50 ±0.61 | (-0.052 ±0.203) | No, worse |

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

![Against the bosses](charts/ancient-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | -10.58 ±1.10 | -9.22 ±1.47 | 797 |
| Act 1: The Guardian | -8.74 ±1.01 | -6.10 ±1.20 | 403 |
| Act 1: Hexaghost | -10.56 ±1.17 | -16.88 ±1.90 | 443 |
| Act 2: Bronze Automaton | -3.02 ±1.24 | -2.40 ±1.88 | 375 |
| Act 2: The Champ | -3.33 ±1.07 | -2.63 ±1.73 | 690 |
| Act 2: The Collector | -1.71 ±0.93 | (-0.09 ±1.40) | 862 |
| Act 3: Awakened One | -1.47 ±0.81 | (-0.69 ±1.10) | 473 |
| Act 3: Time Eater | (-0.59 ±0.68) | -1.08 ±0.95 | 2,571 |
| Act 3: Donu and Deca | -0.86 ±0.76 | (-1.05 ±1.12) | 444 |
| Act 4: Shield and Spear | -5.88 ±1.33 | -4.77 ±1.24 | 384 |
| Act 4: The Heart | +1.64 ±0.28 | +0.91 ±0.34 | 14k |

</details>

## Where it comes from

Of the 46k times a run got one: fight drops 87%, bought in shops 9%, events 3%, Neow <1%, Cauldron <1%.
