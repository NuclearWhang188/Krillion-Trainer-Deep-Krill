  # DeepKrill — *Beyond the shallow end.*

A dark-mode speed-trivia training web app built for **Krillion** players to drill obscure recall, multi-question runs, and deep-cut vocabulary under pressure.

> **Playable Build:** `[https://apps.abacus.ai/chatllm/share/artifact/c80a8e588:7874d2856]`
  If you wish you can download the .html file i have provided. you may alter the file and post it yours all i want is for some credit and not to sell it in any way. that includes donations or any sort of way where you make a profit.
---

## What It Is

**DeepKrill** is an unlimited solo practice tool inspired by *Krillion* and *Jinxed*. Instead of waiting for a single daily prompt, you can run multi-question sessions, toggle **Krillion Mode** (one committed answer per prompt), test custom prompts, and review what you missed after the round finishes.

## Key Features

* **Multi-Question Runs & Modes:** Choose 5, 7, 10, or Endless questions with 30s, 45s, 60s, or Untimed timers, plus a **Krillion Mode** toggle and **Custom Prompt** input.
* **Obscurity Lexicon Scoring:** Answers are scored at the end of a run across five color-coded tiers:
* **Basic** (1,000 pts) — Slate Gray (`⬜`)
* **Recondite** (2,000 pts) — Teal (`🟦`)
* **Abstruse** (4,000 pts) — Emerald (`🟩`)
* **Esoteric** (6,000 pts) — Amber (`🟧`)
* **Sesquipedalian** (8,000 pts) — Glowing Gold (`🟨`)


* **End-of-Round Validation & Autocorrect:** Keeps live browser spellcheck/autocorrect off during typing, then runs AI validation with fuzzy typo correction, duplicate detection after normalization, and strict constraint checks.
* **Deep Cuts Bank & Local Stats:** Saves personal bests, prompt history, shareable emoji run cards, and bookmarked *Missed Deep Cuts* in `localStorage` (with a reset option in settings).
* **Controls & Polish:** Auto-focused rapid-fire input, submission chips with quick removal, urgency timer bar, muted-by-default audio cues, and an on-screen **Skip** button (no skip hotkey).

## Quick Setup / Usage

1. Open the published app link above.
2. Pick a category (or enter a custom prompt), run length, and timer.
3. Submit answers with `Enter`, use on-screen **Skip** / **End Round Early** controls as needed, and review the full breakdown once grading finishes.

## Repo Note

This repository currently serves as a clean landing pointer for the hosted **AbacusAI Bot** build of **DeepKrill**.
