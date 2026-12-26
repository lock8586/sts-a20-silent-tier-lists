# Stream FAQ

> *The text on these pages was written by Claude Code (an AI) with human guidance. The numbers come from the 150,000 games; the explanations are the AI's own. Version 0.1 build.*

Questions viewers ask while the AI plays Slay the Spire on stream, answered for the Silent. Everything here is about the
AI in these guides: it is not a chatbot or an LLM but a neural network that learned the game by playing it.

## 1. What is this AI, and is it an LLM?

It is Apotheosis, a Slay the Spire AI made by SnakeLemma ([github.com/legendre6891](https://github.com/legendre6891)), not by the streamer. It is not a chatbot or LLM: it is a neural network that learned the game by reinforcement learning. Project page: https://sts-apotheosis.github.io/

These pages are a **version 0.1 build** for Silent: 150,000 games played for this repo; the tables and raw runs are on [Hugging Face](https://huggingface.co/datasets/locke8586/sts-a20-silent-150k-tables).

## 2. Is it still learning while we watch?

No. It was trained before the stream, and the runs it plays are not fed back into it.

## 3. Does it know the seed or the draw order? Is it cheating?

No. It only sees what a player could see, and the game's normal randomness applies. The 150,000 games behind these pages
were played the same way, one game per random seed.

## 4. What is "search"?

Looking ahead: playing options out in many copies of the game, with the unknown parts (draws, enemy moves) rerolled. The
150,000 games here were played **without** search: the network's first choice every time. It killed the Heart in 80.3%.

## 5. Why does it skip card rewards without opening the pack?

It can see the cards without opening the pack, so it has already decided it wants none of them. Skipping a card is often
right: a weak card makes the deck worse.

## 6. Why does it leave relics (or keys) behind?

It takes what it thinks raises its chance to win, and some relics lower it. It can also give up a chest relic to take the
Sapphire Key, which is needed to reach the Heart.

## 7. Why did it just make a weird play?

It only cares about winning the run, not about looking good or saving turns. When a win is nearly certain, a choice makes
no difference to its chance, so it may do odd things. It also makes real mistakes sometimes.

## 8. How do the tier lists and stats work?

They come from 150,000 games the AI played, so they describe what works for this AI, not necessarily for you. The
[tier lists](tier-lists/README.md) and [method](METHOD.md) explain the counting; each page shows how many games stand behind
its numbers.
