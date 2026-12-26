# Flex Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/flex-potion.html)** · hover for exact numbers, sortable tables

**Tier C** common potion, ranked 15 of 33. Getting it as a fight drop instead of another potion makes no measurable difference.

- **Timing:** worth most when dropped in Act 1 (+0.62), least in Act 2 (-0.25).
- **In shops:** the AI buys it 11% of the times it can pay (53 gold on average).
- **Drunk most readily at:** The Heart (94% of fights it was carried into).

## Rating

![Rating](charts/flex-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | C | (+0.16 ±0.27) | 85% | 63k |
| Fight drop | Act 1 | B | +0.62 ±0.52 | 99% | 23k |
| Fight drop | Act 2 | C | (-0.25 ±0.48) | 92% | 19k |
| Fight drop | Act 3 | C | (+0.01 ±0.41) | 67% | 19k |
| Shop | All acts | – | (-0.07 ±0.24) | 11% | 80k |
| Shop | Act 1 | – | (+0.43 ±0.58) | 24% | 21k |
| Shop | Act 2 | – | (-0.35 ±0.46) | 10% | 25k |
| Shop | Act 3 | – | (-0.06 ±0.41) | <1% | 19k |
| Shop | Act 4 | – | (-0.34 ±0.39) | 7% | 14k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/flex-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | (+0.20 ±0.34) | 88% | 42k |
| Elite | +0.53 ±0.51 | 73% | 14k |
| Boss | -1.13 ±0.91 | 96% | 5,209 |
| Event fight | (0.00 ±1.72) | 87% | 1,230 |

</details>

![When it is worth most](charts/flex-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | (+0.28 ±0.34) | 100% | 44k |
| All full | (-0.11 ±0.41) | 53% | 19k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/flex-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 25% | 20k |
| Act 2 | 10% | 24k |
| Act 3 | <1% | 19k |
| Act 4 | 7% | 14k |

</details>

![When the AI buys it](charts/flex-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 14% | 2,007 |
| 75-149 | 12% | 18k |
| 150-224 | 10% | 21k |
| 225-299 | 10% | 17k |
| 300 or more | 12% | 19k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/flex-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 16% | 118k |
| Elite fights | 50% | 41k |
| Act 1 boss | 68% | 10k |
| Act 2 boss | 35% | 7,757 |
| Act 3 bosses | 16% | 7,832 |
| Shield and Spear | 19% | 2,477 |
| The Heart | 94% | 2,709 |

</details>

- **Turn:** 1: 43%, 2-3: 31%, 4-6: 19%, 7 or later: 7% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 3%, 30-60% 14%, 60% or more 83%.
- **Most often in:** 3 Sentries (7%), Gremlin Nob (7%), Slime Boss (7%), Slavers (6%), The Heart (6%).
- **Thrown away instead:** 24% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**15 fights stand out** as places the AI turns to it; in 6 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 94% | 16% | +77 ±2 | 2,709 | -6.93 ±0.95 | -3.071 ±0.767 | No, worse |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 84% | 30% | +54 ±2 | 4,511 | +1.19 ±0.58 | +0.602 ±0.430 | Yes |
| [Slime Boss](../enemies/slime-boss.md) (Act 1 boss) | 90% | 52% | +39 ±2 | 4,440 | +2.96 ±0.70 | +1.210 ±0.595 | Yes |
| [3 Sentries (event fight)](../enemies/3-sentries-event.md) (Act 1 event fight) | 83% | 48% | +35 ±9 | 133 | (+0.87 ±2.93) | (+0.181 ±0.747) | Not shown |
| [2 Orb Walkers](../enemies/2-orb-walkers.md) (Act 3 event fight) | 50% | 17% | +33 ±5 | 1,386 | (+0.08 ±0.72) | (+0.284 ±0.357) | Not shown |
| [Gremlin Nob (event fight)](../enemies/gremlin-nob-event.md) (Act 1 event fight) | 74% | 51% | +23 ±10 | 114 | (+3.81 ±3.89) | (-1.117 ±1.740) | Not shown |
| [Masked Bandits](../enemies/masked-bandits.md) (Act 2 event fight) | 71% | 49% | +22 ±5 | 1,134 | +1.05 ±1.04 | (-0.050 ±0.500) | Yes |
| [Cultist and Chosen](../enemies/cultist-and-chosen.md) (Act 2 hallway) | 38% | 18% | +20 ±1 | 3,091 | (-0.28 ±0.48) | (-0.200 ±0.292) | Not shown |
| [2 Thieves](../enemies/2-thieves.md) (Act 2 hallway) | 36% | 18% | +19 ±1 | 2,883 | (+0.13 ±0.37) | (+0.031 ±0.063) | Not shown |
| [3 Sentries](../enemies/3-sentries.md) (Act 1 elite) | 78% | 63% | +15 ±2 | 5,621 | +1.17 ±0.43 | (+0.137 ±0.158) | Yes |
| [Gremlin Nob](../enemies/gremlin-nob.md) (Act 1 elite) | 77% | 64% | +13 ±2 | 5,408 | +5.09 ±0.60 | +0.342 ±0.297 | Yes |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 16% | 5% | +12 ±1 | 1,986 | -0.87 ±0.62 | (+0.036 ±0.306) | No, worse |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 16% | 4% | +12 ±1 | 2,851 | -0.62 ±0.45 | (-0.107 ±0.149) | No, worse |
| [Time Eater](../enemies/time-eater.md) (Act 3 boss) | 23% | 13% | +10 ±2 | 2,640 | -1.03 ±0.70 | (-0.442 ±0.554) | No, worse |
| [Sentry and Sphere](../enemies/sentry-and-sphere.md) (Act 2 hallway) | 27% | 19% | +9 ±2 | 2,192 | +0.76 ±0.42 | (+0.036 ±0.236) | Yes |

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

![Against the bosses](charts/flex-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | +2.76 ±0.48 | +2.03 ±0.68 | 4,088 |
| Act 1: The Guardian | -0.83 ±0.57 | (+0.15 ±0.72) | 1,239 |
| Act 1: Hexaghost | -2.82 ±0.57 | -1.13 ±0.93 | 1,907 |
| Act 2: Bronze Automaton | -1.03 ±0.76 | (-0.62 ±1.13) | 934 |
| Act 2: The Champ | (-0.14 ±0.82) | (+1.13 ±1.28) | 1,146 |
| Act 2: The Collector | -1.44 ±0.79 | -1.35 ±1.22 | 1,177 |
| Act 3: Awakened One | (-0.79 ±0.85) | (+0.30 ±1.27) | 487 |
| Act 3: Time Eater | (-0.80 ±1.18) | (-0.08 ±1.72) | 863 |
| Act 3: Donu and Deca | (+0.20 ±0.74) | (+0.11 ±0.96) | 484 |
| Act 4: Shield and Spear | (+0.69 ±0.97) | (-0.12 ±0.95) | 708 |
| Act 4: The Heart | -4.26 ±0.53 | -1.47 ±0.66 | 3,637 |

</details>

## Where it comes from

Of the 65k times a run got one: fight drops 84%, bought in shops 13%, events 2%, Neow <1%, Cauldron <1%.
