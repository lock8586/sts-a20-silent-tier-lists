# Distilled Chaos

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/distilled-chaos.html)** · hover for exact numbers, sortable tables

**Tier A** uncommon potion, ranked 4 of 33. Getting it as a fight drop instead of another potion is worth +0.81 Heart wins per 100 runs.

- **Timing:** worth most when dropped in Act 1 (+1.30), least in Act 3 (+0.42).
- **In shops:** the AI buys it 15% of the times it can pay (79 gold on average).
- **Drunk most readily at:** The Heart (87% of fights it was carried into).

## Rating

![Rating](charts/distilled-chaos-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | A | +0.81 ±0.31 | 99% | 46k |
| Fight drop | Act 1 | A | +1.30 ±0.61 | 100% | 16k |
| Fight drop | Act 2 | A | +0.68 ±0.55 | 100% | 14k |
| Fight drop | Act 3 | C | (+0.42 ±0.47) | 98% | 14k |
| Shop | All acts | – | (-0.10 ±0.28) | 14% | 59k |
| Shop | Act 1 | – | (-0.14 ±0.66) | 3% | 16k |
| Shop | Act 2 | – | (-0.15 ±0.53) | 8% | 18k |
| Shop | Act 3 | – | (-0.18 ±0.47) | 9% | 14k |
| Shop | Act 4 | – | (+0.17 ±0.45) | 46% | 11k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/distilled-chaos-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | +0.98 ±0.39 | 99% | 31k |
| Elite | (+0.16 ±0.59) | 97% | 10k |
| Boss | +1.20 ±1.08 | 100% | 3,682 |
| Event fight | (+1.04 ±1.90) | 100% | 965 |

</details>

![When it is worth most](charts/distilled-chaos-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | +0.99 ±0.40 | 100% | 32k |
| All full | (+0.42 ±0.47) | 96% | 15k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/distilled-chaos-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 3% | 14k |
| Act 2 | 9% | 17k |
| Act 3 | 9% | 14k |
| Act 4 | 50% | 9,762 |

</details>

![When the AI buys it](charts/distilled-chaos-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 21% | 191 |
| 75-149 | 8% | 13k |
| 150-224 | 11% | 15k |
| 225-299 | 17% | 13k |
| 300 or more | 23% | 14k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/distilled-chaos-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 14% | 111k |
| Elite fights | 35% | 43k |
| Act 1 boss | 70% | 6,858 |
| Act 2 boss | 35% | 7,048 |
| Act 3 bosses | 18% | 24k |
| Shield and Spear | 17% | 14k |
| The Heart | 87% | 12k |

</details>

- **Turn:** 1: 50%, 2-3: 35%, 4-6: 11%, 7 or later: 4% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 2%, 30-60% 10%, 60% or more 88%.
- **Most often in:** The Heart (20%), Slavers (5%), Shield and Spear (4%), Time Eater (4%), 3 Sentries (4%).
- **Thrown away instead:** 14% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**16 fights stand out** as places the AI turns to it; in 14 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 87% | 18% | +69 ±1 | 12k | +3.79 ±0.46 | +0.828 ±0.320 | Yes |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 75% | 45% | +31 ±2 | 3,435 | +4.92 ±0.65 | +0.728 ±0.505 | Yes |
| [2 Orb Walkers](../enemies/2-orb-walkers.md) (Act 3 event fight) | 43% | 13% | +30 ±3 | 2,432 | +1.99 ±0.55 | (+0.151 ±0.265) | Yes |
| [Hexaghost](../enemies/hexaghost.md) (Act 1 boss) | 80% | 63% | +17 ±3 | 2,297 | +3.17 ±0.75 | (-0.012 ±0.715) | Yes |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 24% | 8% | +16 ±2 | 1,227 | (+0.30 ±0.77) | (+0.102 ±0.403) | Not shown |
| [Masked Bandits](../enemies/masked-bandits.md) (Act 2 event fight) | 58% | 42% | +16 ±6 | 818 | +2.18 ±1.21 | (+0.075 ±0.532) | Yes |
| [2 Thieves](../enemies/2-thieves.md) (Act 2 hallway) | 37% | 22% | +15 ±2 | 1,934 | +1.79 ±0.45 | (+0.029 ±0.075) | Yes |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 22% | 8% | +14 ±1 | 1,746 | +0.81 ±0.56 | (+0.167 ±0.191) | Yes |
| [Shelled Parasite and Fungi](../enemies/shelled-parasite-and-fungi.md) (Act 2 hallway) | 33% | 21% | +12 ±2 | 2,475 | +1.36 ±0.43 | (+0.227 ±0.267) | Yes |
| [Time Eater](../enemies/time-eater.md) (Act 3 boss) | 26% | 14% | +12 ±1 | 7,950 | +0.79 ±0.41 | (+0.014 ±0.306) | Yes |
| [The Collector](../enemies/the-collector.md) (Act 2 boss) | 43% | 31% | +12 ±2 | 2,326 | +1.27 ±0.72 | (+0.528 ±0.625) | Yes |
| [3 Darklings](../enemies/3-darklings.md) (Act 3 hallway) | 14% | 7% | +7 ±1 | 8,685 | +0.64 ±0.14 | (+0.010 ±0.021) | Yes |
| [Large Slime](../enemies/large-slime.md) (Act 1 hallway) | 15% | 9% | +6 ±1 | 2,111 | (+0.29 ±0.42) | (+0.064 ±0.140) | Not shown |
| [Nemesis](../enemies/nemesis.md) (Act 3 elite) | 19% | 14% | +6 ±1 | 8,110 | +0.64 ±0.19 | (+0.046 ±0.107) | Yes |
| [Reptomancer](../enemies/reptomancer.md) (Act 3 elite) | 19% | 14% | +6 ±1 | 8,226 | +0.90 ±0.24 | +0.217 ±0.144 | Yes |
| [Exordium Wildlife](../enemies/exordium-wildlife.md) (Act 1 hallway) | 14% | 9% | +6 ±1 | 1,763 | +0.63 ±0.44 | (-0.081 ±0.149) | Yes |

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

![Against the bosses](charts/distilled-chaos-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | (+0.29 ±0.69) | (+0.33 ±0.99) | 1,898 |
| Act 1: The Guardian | +0.91 ±0.58 | (+0.11 ±0.71) | 1,148 |
| Act 1: Hexaghost | +2.21 ±0.57 | (+0.47 ±0.92) | 1,880 |
| Act 2: Bronze Automaton | -1.93 ±0.83 | -1.65 ±1.27 | 753 |
| Act 2: The Champ | -2.11 ±0.96 | -1.65 ±1.56 | 823 |
| Act 2: The Collector | (-0.18 ±0.81) | (+0.51 ±1.28) | 1,064 |
| Act 3: Awakened One | (+0.10 ±0.51) | (+0.16 ±0.66) | 1,012 |
| Act 3: Time Eater | (-0.19 ±0.70) | (-0.95 ±0.95) | 2,191 |
| Act 3: Donu and Deca | +0.49 ±0.40 | (+0.44 ±0.55) | 1,297 |
| Act 4: Shield and Spear | +2.17 ±0.48 | +0.47 ±0.40 | 2,375 |
| Act 4: The Heart | +1.95 ±0.31 | +0.68 ±0.35 | 11k |

</details>

## Where it comes from

Of the 56k times a run got one: fight drops 82%, bought in shops 15%, events 3%, Neow <1%, Cauldron <1%.
