# Reptomancer

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

[All enemy guides](README.md) · A20 Silent · played by an AI, not a human

**[Interactive version of this page](https://lock8586.github.io/sts-a20-silent-tier-lists/enemies/reptomancer.html)** · hover for exact numbers, sortable tables

**Tier A** · Act 3 elite. Ranked 10 of 68 overall, 1 of 3 among Act 3 elites.

## The short answer

- **It kills 1.38 per 100 fights** at equal HP (0.69 as actually fought, 702 deaths in 101k fights).
- **It takes 2.7% of max HP** on average, over 4.0 turns. The AI drinks 0.48 potions per fight (36% of fights use one or more).
- **HP going in:** under 35% HP it kills 15.29 per 100; at 85%+ it kills 0.28.
- **Goes with less HP lost (relics):** [Gremlin Horn](../relics/gremlin-horn.md), [Mark of the Bloom](../relics/mark-of-the-bloom.md), [Gambling Chip](../relics/gambling-chip.md).
- **Goes with less HP lost (potions):** [Regen Potion](../potions/regen-potion.md), [Smoke Bomb](../potions/smoke-bomb.md), [Ghost in a Jar](../potions/ghost-in-a-jar.md).

## HP going in

![HP going in](charts/reptomancer-by-hp-going-in.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| HP going in | Deaths per 100 | HP lost | Potions | n fights |
|---|---:|---:|---:|---:|
| under 35% | 15.29 | 5.5% | 0.88 | 680 |
| 35-59% | 5.84 | 7.7% | 0.74 | 2,584 |
| 60-84% | 1.18 | 4.1% | 0.57 | 19k |
| 85%+ | 0.28 | 2.2% | 0.45 | 79k |

</details>

Low-HP runs are different runs (they have been struggling), so this is not only the effect of the HP. HP lost can be smaller at low HP because a fight cannot take more than you have.

## By floor

![By floor](charts/reptomancer-by-floor.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Floor | Deaths per 100 | HP lost | Turns | n fights |
|---|---:|---:|---:|---:|
| 40 | 1.27 | 4.2% | 4.4 | 23k |
| 41 | 0.91 | 3.7% | 4.2 | 11k |
| 42 | 0.71 | 2.9% | 4.1 | 14k |
| 44 | 0.66 | 2.5% | 3.9 | 13k |
| 45 | 0.54 | 2.1% | 3.8 | 8,737 |
| 46 | 0.30 | 1.6% | 3.7 | 9,337 |
| 47 | 0.23 | 1.3% | 3.6 | 9,572 |
| 48 | 0.16 | 1.1% | 3.5 | 12k |

</details>

## What the AI drinks here

![What the AI drinks here](charts/reptomancer-drunk-here.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | Fights it was drunk in | Share of fights |
|---|---:|---:|
| [Blessing of the Forge](../potions/blessing-of-the-forge.md) | 2,698 | 2.7% |
| [Swift Potion](../potions/swift-potion.md) | 2,524 | 2.5% |
| [Fire Potion](../potions/fire-potion.md) | 2,385 | 2.4% |
| [Energy Potion](../potions/energy-potion.md) | 2,229 | 2.2% |
| [Power Potion](../potions/power-potion.md) | 2,164 | 2.1% |
| [Explosive Potion](../potions/explosive-potion.md) | 2,113 | 2.1% |
| [Gambler's Brew](../potions/gambler-s-brew.md) | 1,953 | 1.9% |
| [Fear Potion](../potions/fear-potion.md) | 1,953 | 1.9% |

</details>

## Relics and potions that go with doing better or worse

Fights where the run held the thing, against fights where it did not, matched on HP going in, floor and deck size. **HP lost** here is what is still missing on the first screen after the fight (so healing counts), in points of max HP: negative is better. **Correlation, not proof:** which relics a run holds is partly the AI's choice, and runs that pick them differ in other ways. Potions are closer to chance, since drops are random. Smoke Bomb escapes the fight, which is why it looks so good.

### Relics

**Less HP lost with it**

![Less HP lost with it](charts/reptomancer-relic-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Gremlin Horn](../relics/gremlin-horn.md) | -1.74 ±0.26 | -0.586 ±0.203 | 6,953 |
| [Mark of the Bloom](../relics/mark-of-the-bloom.md) | -1.61 ±0.18 | -0.462 ±0.129 | 15k |
| [Gambling Chip](../relics/gambling-chip.md) | -1.43 ±0.33 | -0.235 ±0.220 | 4,264 |
| [Pandora's Box](../relics/pandora-s-box.md) | -1.19 ±0.15 | -0.322 ±0.111 | 27k |
| [Letter Opener](../relics/letter-opener.md) | -1.03 ±0.24 | -0.275 ±0.176 | 8,108 |
| [Bird-Faced Urn](../relics/bird-faced-urn.md) | -0.95 ±0.33 | (+0.177 ±0.216) | 3,986 |
| [Dead Branch](../relics/dead-branch.md) | -0.86 ±0.38 | (-0.239 ±0.273) | 3,021 |
| [Tough Bandages](../relics/tough-bandages.md) | -0.84 ±0.32 | -0.263 ±0.215 | 4,418 |

</details>

**More HP lost with it**

![More HP lost with it](charts/reptomancer-relic-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Relic | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Sozu](../relics/sozu.md) | +2.84 ±0.37 | +0.635 ±0.295 | 3,542 |
| [Busted Crown](../relics/busted-crown.md) | +2.57 ±0.97 | (+0.786 ±0.856) | 542 |
| [Ring of the Serpent](../relics/ring-of-the-serpent.md) | +2.04 ±0.60 | (+0.449 ±0.499) | 1,352 |
| [Necronomicon](../relics/necronomicon.md) | +2.00 ±0.67 | +0.832 ±0.598 | 1,082 |
| [Calling Bell](../relics/calling-bell.md) | +1.88 ±0.43 | +0.579 ±0.358 | 2,646 |
| [Ectoplasm](../relics/ectoplasm.md) | +1.70 ±0.62 | (+0.164 ±0.520) | 1,250 |
| [Cursed Key](../relics/cursed-key.md) | +1.59 ±0.25 | +0.465 ±0.199 | 8,310 |
| [Regal Pillow](../relics/regal-pillow.md) | +1.53 ±0.30 | +0.438 ±0.257 | 5,275 |

</details>

### Potions

**Less HP lost with it**

![Less HP lost with it](charts/reptomancer-potion-saves.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Regen Potion](../potions/regen-potion.md) | -5.74 ±0.59 | (+0.204 ±0.515) | 1,310 |
| [Smoke Bomb](../potions/smoke-bomb.md) | -2.79 ±1.22 | (-0.751 ±0.953) | 320 |
| [Ghost in a Jar](../potions/ghost-in-a-jar.md) | -1.69 ±0.26 | -0.566 ±0.181 | 6,954 |
| [Distilled Chaos](../potions/distilled-chaos.md) | -1.37 ±0.24 | -0.399 ±0.170 | 8,226 |
| [Gambler's Brew](../potions/gambler-s-brew.md) | -1.33 ±0.23 | -0.312 ±0.171 | 8,732 |
| [Liquid Memories](../potions/liquid-memories.md) | -1.31 ±0.25 | -0.381 ±0.186 | 7,369 |
| [Swift Potion](../potions/swift-potion.md) | -1.26 ±0.22 | -0.424 ±0.159 | 10k |
| [Fire Potion](../potions/fire-potion.md) | -0.88 ±0.32 | (-0.200 ±0.243) | 4,405 |

</details>

**More HP lost with it**

![More HP lost with it](charts/reptomancer-potion-costs.svg)

<details>
<summary title="Show the table">▦ Table</summary>

| Potion | HP lost | Deaths per 100 | n fights holding it |
|---|---:|---:|---:|
| [Liquid Bronze](../potions/liquid-bronze.md) | +1.10 ±0.53 | +0.483 ±0.419 | 1,637 |
| [Fairy in a Bottle](../potions/fairy-in-a-bottle.md) | +0.84 ±0.18 | -0.321 ±0.143 | 17k |
| [Poison Potion](../potions/poison-potion.md) | +0.43 ±0.38 | (+0.130 ±0.302) | 3,185 |
| [Weak Potion](../potions/weak-potion.md) | +0.38 ±0.36 | (+0.094 ±0.284) | 3,532 |

</details>
