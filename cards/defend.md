# Defend

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All card guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/cards/defend.html)** · hover for exact numbers, sortable tables

A starting card. It is never offered as a reward, so it has no tier, pick rate, synergy or boss numbers. What matters is when to upgrade or get rid of it.

## Upgrade

- **Now** (1 energy): Gain 5 Block.
- **Upgraded** (1 energy): Gain 8 Block.
- **Changes:** Block 5 → 8.

**Upgrade tier C**, ranked 35 of 61 in the [upgrade tier list](../tier-lists/upgrades.md). The AI upgrades it most in Act 3 (14%), least in Act 1 (<0.1%).

### How often the AI upgrades it

![How often the AI upgrades it](charts/defend-picked.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Where | Picked | n |
|---|---:|---:|
| Campfire (smith) | 3.6% | 785k |
| Events | 2.3% | 22k |
| Neow | 0.0% | 9,299 |

</details>

Of the times this card could have been the upgrade, how often it was. Relics that upgrade (War Paint, Whetstone and Tiny House, like the Shining Light event) pick at random, so they are not in this count.

**By act**

At campfires. Shares tend to fall later partly because there is more to choose from.

![By act](charts/defend-picked-by-act.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act | Picked | Upgrade tier | n |
|---|---:|---:|---:|
| Act 1 | <0.1% | F | 369k |
| Act 2 | 0.6% | C | 236k |
| Act 3 | 14% | A | 121k |

</details>

**By act boss**

At campfires. The boss is random and shown on the map from the start of the act.

![By act boss](charts/defend-picked-by-act-boss.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Act boss | Picked | n |
|---|---:|---:|
| Act 1: Slime Boss | <0.1% | 110k |
| Act 1: The Guardian | <0.1% | 128k |
| Act 1: Hexaghost | <0.1% | 129k |
| Act 2: Bronze Automaton | 0.5% | 80k |
| Act 2: The Champ | 0.6% | 77k |
| Act 2: The Collector | 0.6% | 77k |
| Act 3: Awakened One | 14% | 41k |
| Act 3: Time Eater | 14% | 40k |
| Act 3: Donu and Deca | 14% | 40k |

</details>

### What the upgrade is worth

![What the upgrade is worth](charts/defend-by-test.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Test | Wins per 100 | n |
|---|---:|---:|
| Random upgrade hit it | too few runs | – |
| Offered upgraded | too few runs | – |
| Smithed it (correlation) | +2.82 ±0.31 | 28k |

</details>

Extra Heart wins per 100 runs. ± = 2 standard errors. (Brackets) = cannot be told from zero.

- **Random upgrade:** War Paint, Whetstone, Tiny House and Shining Light choose what they upgrade at random, so runs where they hit this card can be compared fairly with runs where they hit others. It says how good a target this card is compared with the deck's other upgradable cards, not what an upgrade is worth against none: a minus means the upgrade would have done more somewhere else. The cleanest test here, but only runs that got one of those.
- **Offered upgraded:** whether a card reward arrives upgraded is random (Acts 2 and 3; runs holding the matching Egg are left out). It is per offer, so a card the AI rarely takes scores near zero however good the upgrade is.
- **Smithed:** same campfire floor, act and HP, both runs could upgrade this card. The AI chose which, for reasons such as its deck and the fight ahead, so this is a correlation and can point the wrong way.

### What it goes with

**Upgraded more often when the run also holds:**

| Also held | Picked with it | Expected | n with it |
|---|---:|---:|---:|
| [Toxic Egg](../relics/toxic-egg.md) | 27% | 6% | 36k |
| Apotheosis | 18% | 7% | 59k |
| [Runic Pyramid](../relics/runic-pyramid.md) | 14% | 7% | 80k |

**Upgraded less often when it holds:**

| Also held | Picked with it | Expected | n with it |
|---|---:|---:|---:|
| Apparition | 2% | 7% | 26k |

"Expected" = how often it is picked in the same acts without that card or relic. This is what the AI does, not a measured gain. A card that is itself a top upgrade takes picks away just by being there.

## Events

What events (Neow included) did to copies of this card across all 150,000 games (Neow includes what the relic it gave did, such as Pandora's Box). Normal card rewards after an event's fight are not counted. "Changed" = removed, transformed or upgraded; over 100 means more than one copy per visit.

<details>
<summary title="Show the table">▦ Table</summary>

| Event | Added | Removed | Transformed | Upgraded | Changed per 100 visits holding it | Visits holding it |
|---|---:|---:|---:|---:|---:|---:|
| Mind Bloom | – | – | – | 22k | 81 | 27k |
| Falling | – | 5,159 | – | – | 19 | 27k |
| Ancient Writing | – | 1,012 | – | 2,643 | 21 | 17k |
| Augmenter | – | – | 2,314 | – | 14 | 17k |
| Designer In-Spire | – | 1,289 | – | 703 | 31 | 6,447 |
| Purifier | – | 1,419 | – | – | 10 | 14k |
| Transmogrifier | – | – | 1,376 | – | 10 | 13k |
| Shining Light | – | – | – | 1,018 | 5 | 19k |
| Old Beggar | – | 841 | – | – | 6 | 13k |
| Bonfire Spirits | – | 833 | – | – | 6 | 13k |

</details>

Outside events: campfire upgrades 28k (18.7 per 100 runs that had it), shop removals 37k (24.8 per 100). n = 150k runs had it.
