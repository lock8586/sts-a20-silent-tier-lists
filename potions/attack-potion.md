# Attack Potion

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All potion guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/potions/attack-potion.html)** · hover for exact numbers, sortable tables

**Tier A** common potion, ranked 3 of 33. Getting it as a fight drop instead of another potion is worth +0.89 Heart wins per 100 runs.

- **Timing:** worth most when dropped in Act 1 (+1.81), least in Act 3 (+0.09).
- **In shops:** the AI buys it 14% of the times it can pay (53 gold on average).
- **Drunk most readily at:** The Heart (99% of fights it was carried into).

## Rating

![Rating](charts/attack-potion-rating.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Offered as | Act | Tier | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|---:|---:|
| Fight drop | All acts | A | +0.89 ±0.27 | 86% | 63k |
| Fight drop | Act 1 | A | +1.81 ±0.52 | 100% | 22k |
| Fight drop | Act 2 | A | +0.84 ±0.48 | 94% | 19k |
| Fight drop | Act 3 | C | (+0.09 ±0.41) | 68% | 19k |
| Shop | All acts | – | +0.31 ±0.24 | 13% | 80k |
| Shop | Act 1 | – | (+0.49 ±0.57) | 25% | 21k |
| Shop | Act 2 | – | +0.65 ±0.46 | 12% | 25k |
| Shop | Act 3 | – | (+0.08 ±0.41) | 1% | 19k |
| Shop | Act 4 | – | (-0.23 ±0.39) | 13% | 15k |

</details>

- **Fight drop:** against runs whose drop in the same spot was a different potion. The tiers come from these rows. Taken = the share that ended up in a slot (the rest dropped onto full slots and were left).
- **Shop:** being shown it on a shop shelf, against another potion there, as in the [images](../tier-lists/README.md#shop-potions). Most shelves are not bought from, so these numbers are far smaller. Taken = bought.
- Wins per 100 = extra Heart kills per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

## When it is worth most

![When it is worth most](charts/attack-potion-by-dropped-after.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Dropped after | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| Normal fight | +1.00 ±0.34 | 90% | 42k |
| Elite | (+0.35 ±0.51) | 73% | 14k |
| Boss | +1.41 ±0.91 | 97% | 5,170 |
| Event fight | (+0.84 ±1.73) | 85% | 1,198 |

</details>

![When it is worth most](charts/attack-potion-by-potion-slots.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion slots | Wins per 100 | Taken | n offered |
|---|---:|---:|---:|
| A slot free | +1.06 ±0.34 | 100% | 43k |
| All full | +0.49 ±0.41 | 57% | 20k |

</details>

## When the AI buys it

Shop shelves that had it, where the run could pay.

![When the AI buys it](charts/attack-potion-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Bought it | n |
|---|---:|---:|
| Act 1 | 26% | 20k |
| Act 2 | 13% | 24k |
| Act 3 | 1% | 19k |
| Act 4 | 13% | 14k |

</details>

![When the AI buys it](charts/attack-potion-by-gold-on-entering-the-shop.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Gold on entering the shop | Bought it | n |
|---|---:|---:|
| under 75 | 15% | 1,940 |
| 75-149 | 13% | 18k |
| 150-224 | 12% | 21k |
| 225-299 | 13% | 17k |
| 300 or more | 17% | 19k |

</details>

## When the AI drinks it

How often a fight entered with it in a slot saw it drunk:

![When the AI drinks it](charts/attack-potion-drunk.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Fight | Used it | n |
|---|---:|---:|
| Normal fights | 18% | 120k |
| Elite fights | 53% | 43k |
| Act 1 boss | 68% | 11k |
| Act 2 boss | 40% | 7,392 |
| Act 3 bosses | 21% | 7,209 |
| Shield and Spear | 24% | 3,261 |
| The Heart | 99% | 3,097 |

</details>

- **Turn:** 1: 52%, 2-3: 29%, 4-6: 14%, 7 or later: 5% (of the times it was drunk in a fight).
- **HP when drunk:** under 30% HP 2%, 30-60% 12%, 60% or more 85%.
- **Most often in:** 3 Sentries (6%), The Heart (6%), Gremlin Nob (6%), Slavers (6%), Slime Boss (6%).
- **Thrown away instead:** 18% of the times it left a slot by drinking or discarding.

### Fights where it stands out

**15 fights stand out** as places the AI turns to it; in 6 of them, runs holding it also did better there than runs holding other potions.

| Fight | Drunk there | Expected | Difference | n | HP saved | Deaths avoided per 100 | Beats other potions there? |
|---|---:|---:|---:|---:|---:|---:|---:|
| [The Heart](../enemies/the-heart.md) (Act 4 boss) | 99% | 21% | +79 ±2 | 3,097 | -8.38 ±0.89 | -4.502 ±0.715 | No, worse |
| [Slavers](../enemies/slavers.md) (Act 2 elite) | 80% | 39% | +41 ±2 | 5,053 | +2.44 ±0.55 | +0.939 ±0.425 | Yes |
| [Slime Boss](../enemies/slime-boss.md) (Act 1 boss) | 84% | 58% | +27 ±2 | 4,391 | +2.08 ±0.70 | +1.367 ±0.604 | Yes |
| [Gremlin Gang](../enemies/gremlin-gang.md) (Act 1 hallway) | 27% | 4% | +23 ±1 | 2,030 | +1.35 ±0.62 | (+0.270 ±0.291) | Yes |
| [Cultist and Chosen](../enemies/cultist-and-chosen.md) (Act 2 hallway) | 38% | 18% | +20 ±1 | 3,290 | (-0.34 ±0.47) | (+0.059 ±0.306) | Not shown |
| [2 Orb Walkers](../enemies/2-orb-walkers.md) (Act 3 event fight) | 52% | 34% | +18 ±7 | 1,328 | -0.85 ±0.73 | (-0.008 ±0.378) | No, worse |
| [Masked Bandits](../enemies/masked-bandits.md) (Act 2 event fight) | 66% | 50% | +16 ±5 | 1,280 | +2.00 ±0.98 | (+0.171 ±0.500) | Yes |
| [3 Sentries](../enemies/3-sentries.md) (Act 1 elite) | 78% | 64% | +15 ±2 | 5,505 | +2.72 ±0.43 | (+0.096 ±0.170) | Yes |
| [Exordium Thugs](../enemies/exordium-thugs.md) (Act 1 hallway) | 17% | 5% | +12 ±1 | 2,939 | (-0.04 ±0.44) | (+0.143 ±0.154) | Not shown |
| [3 Darklings](../enemies/3-darklings.md) (Act 3 hallway) | 38% | 26% | +12 ±1 | 6,071 | (-0.06 ±0.17) | (+0.002 ±0.035) | Not shown |
| [Gremlin Nob](../enemies/gremlin-nob.md) (Act 1 elite) | 76% | 65% | +11 ±2 | 5,420 | +3.42 ±0.60 | (+0.286 ±0.296) | Yes |
| [Chosen and Byrds](../enemies/chosen-and-byrds.md) (Act 2 hallway) | 30% | 19% | +11 ±2 | 2,172 | (+0.15 ±0.51) | (-0.261 ±0.320) | Not shown |
| [Shelled Parasite and Fungi](../enemies/shelled-parasite-and-fungi.md) (Act 2 hallway) | 27% | 19% | +8 ±1 | 3,432 | (-0.28 ±0.37) | (-0.039 ±0.217) | Not shown |
| [Sentry and Sphere](../enemies/sentry-and-sphere.md) (Act 2 hallway) | 27% | 19% | +8 ±2 | 2,341 | (-0.12 ±0.41) | (+0.166 ±0.234) | Not shown |
| [Lots of Slimes](../enemies/lots-of-slimes.md) (Act 1 hallway) | 11% | 5% | +6 ±1 | 1,942 | (-0.35 ±0.40) | (+0.073 ±0.121) | Not shown |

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

![Against the bosses](charts/attack-potion-bosses.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Boss | HP saved | Deaths avoided per 100 | n fights |
|---|---:|---:|---:|
| Act 1: Slime Boss | +1.68 ±0.50 | +1.94 ±0.72 | 3,768 |
| Act 1: The Guardian | -1.32 ±0.57 | -0.88 ±0.72 | 1,210 |
| Act 1: Hexaghost | -2.08 ±0.52 | -0.90 ±0.83 | 2,345 |
| Act 2: Bronze Automaton | -1.66 ±0.67 | -1.30 ±0.95 | 1,173 |
| Act 2: The Champ | -1.30 ±0.81 | (-0.93 ±1.29) | 1,195 |
| Act 2: The Collector | -1.32 ±0.77 | (-0.41 ±1.19) | 1,239 |
| Act 3: Awakened One | (-0.67 ±0.74) | (-0.10 ±1.00) | 611 |
| Act 3: Time Eater | -2.82 ±1.20 | -3.44 ±1.77 | 848 |
| Act 3: Donu and Deca | -0.86 ±0.67 | (-0.54 ±0.89) | 596 |
| Act 4: Shield and Spear | (-0.40 ±0.79) | (-0.53 ±0.72) | 1,013 |
| Act 4: The Heart | -5.41 ±0.49 | -3.88 ±0.61 | 4,278 |

</details>

## Where it comes from

Of the 67k times a run got one: fight drops 81%, bought in shops 16%, events 2%, Neow <1%, Cauldron <1%.
