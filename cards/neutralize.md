# Neutralize

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All card guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/cards/neutralize.html)** · hover for exact numbers, sortable tables

A starting card. It is never offered as a reward, so it has no tier, pick rate, synergy or boss numbers. What matters is when to upgrade or get rid of it.

## Upgrade

- **Now** (0 energy): Deal 3 damage. Apply 1 Weak.
- **Upgraded** (0 energy): Deal 4 damage. Apply 2 Weak.
- **Changes:** Damage 3 → 4.

**Upgrade tier A**, ranked 6 of 61 in the [upgrade tier list](../tier-lists/upgrades.md). The AI upgrades it most in Act 1 (46%), least in Act 3 (4.5%); less before Slime Boss (29% against 47% across the Act 1 bosses).

### How often the AI upgrades it

![How often the AI upgrades it](charts/neutralize-picked.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Where | Picked | n |
|---|---:|---:|
| Campfire (smith) | 30% | 335k |
| Events | 34% | 11k |
| Neow | 100% | 9,299 |

</details>

Of the times this card could have been the upgrade, how often it was. Relics that upgrade (War Paint, Whetstone and Tiny House, like the Shining Light event) pick at random, so they are not in this count.

**By act**

At campfires. Shares tend to fall later partly because there is more to choose from.

![By act](charts/neutralize-picked-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Picked | Upgrade tier | n |
|---|---:|---:|---:|
| Act 1 | 46% | A | 204k |
| Act 2 | 5.4% | B | 71k |
| Act 3 | 4.5% | B | 42k |

</details>

**By act boss**

At campfires. The boss is random and shown on the map from the start of the act.

![By act boss](charts/neutralize-picked-by-act-boss.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act boss | Picked | n |
|---|---:|---:|
| Act 1: Slime Boss | 29% | 76k |
| Act 1: The Guardian | 59% | 61k |
| Act 1: Hexaghost | 54% | 65k |
| Act 2: Bronze Automaton | 5.4% | 24k |
| Act 2: The Champ | 5.2% | 23k |
| Act 2: The Collector | 5.3% | 23k |
| Act 3: Awakened One | 4.4% | 14k |
| Act 3: Time Eater | 4.8% | 14k |
| Act 3: Donu and Deca | 4.4% | 14k |

</details>

### What the upgrade is worth

![What the upgrade is worth](charts/neutralize-by-test.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Test | Wins per 100 | n |
|---|---:|---:|
| Random upgrade hit it | too few runs | – |
| Offered upgraded | too few runs | – |
| Smithed it (correlation) | -3.33 ±0.31 | 101k |

</details>

Extra Heart wins per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

- **Random upgrade:** War Paint, Whetstone, Tiny House and Shining Light choose what they upgrade at random, so runs where they hit this card can be compared fairly with runs where they hit others. It says how good a target this card is compared with the deck's other upgradable cards, not what an upgrade is worth against none: a minus means the upgrade would have done more somewhere else. The cleanest test here, but only runs that got one of those.
- **Offered upgraded:** whether a card reward arrives upgraded is random (Acts 2 and 3; runs holding the matching Egg are left out). It is per offer, so a card the AI rarely takes scores near zero however good the upgrade is.
- **Smithed:** same campfire floor, act and HP, both runs could upgrade this card. The AI chose which, for reasons such as its deck and the fight ahead, so this is a correlation and can point the wrong way.

### What it goes with

**Upgraded more often when the run also holds:**

| Also held | Picked with it | Expected | n with it |
|---|---:|---:|---:|
| [Heel Hook](heel-hook.md) | 35% | 22% | 21k |
| [After Image](after-image.md) | 15% | 10% | 50k |

**Upgraded less often when it holds:**

| Also held | Picked with it | Expected | n with it |
|---|---:|---:|---:|
| Apotheosis | 3% | 16% | 37k |
| [Malaise](malaise.md) | 4% | 13% | 44k |
| [Leg Sweep](leg-sweep.md) | 7% | 22% | 40k |
| [Well-Laid Plans](well-laid-plans.md) | 13% | 26% | 153k |

"Expected" = how often it is picked in the same acts without that card or relic. This is what the AI does, not a measured gain. A card that is itself a top upgrade takes picks away just by being there.

## Events

What events (Neow included) did to copies of this card across all 150,000 games (Neow includes what the relic it gave did, such as Pandora's Box). Normal card rewards after an event's fight are not counted. "Changed" = removed, transformed or upgraded; over 100 means more than one copy per visit.

<details>
<summary title="Show the table">▦ Table</summary>

| Event | Added | Removed | Transformed | Upgraded | Changed per 100 visits holding it | Visits holding it |
|---|---:|---:|---:|---:|---:|---:|
| Neow | – | – | – | 9,380 | 6 | 150k |
| Mind Bloom | – | – | – | 6,605 | 18 | 37k |
| Upgrade Shrine | – | – | – | 2,941 | 19 | 16k |
| Falling | – | 2,550 | – | – | 7 | 36k |
| Ominous Forge | – | – | – | 398 | 3 | 15k |
| Match and Keep! | 248 | – | – | – | – | 16k |
| Living Wall | – | – | – | 227 | 1 | 21k |
| Shining Light | – | – | – | 158 | <1 | 19k |
| Designer In-Spire | – | – | – | 73 | <1 | 8,219 |
| Duplicator | 40 | – | – | – | – | 10k |

</details>

Outside events: campfire upgrades 101k (67.4 per 100 runs that had it), shop removals 16 (<0.1 per 100). n = 150k runs had it.
