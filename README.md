# solution-prompt-library-
A minimal, version-controlled library of high-signal prompts for solutioning, planning, and review workflows.

## Goals

* Maximize insight per token
* Enable structured thinking
* Avoid verbose / low-value outputs

---

## How to Use

1. Pick a prompt from `/prompts`
2. Fill placeholders (PROBLEM, GOAL, etc.)
3. Paste into ChatGPT
4. Drive interaction using control commands:

   * `expand X`
   * `compare A vs B`
   * `refine`
   * `challenge`
   * `give me answer`

---

## Structure

* `/prompts` → main reusable prompts
* `/snippets` → reusable pieces (commands, rules)
* `/templates` → base structures for new prompts

---

## Conventions

* Keep prompts **compressed**
* Avoid duplication
* Prefer iteration over rewriting
* Use clear commit messages:

  * `feat:` new prompt
  * `refactor:` improved version
  * `test:` experiments

---

## Versioning

Prompts evolve. Don’t overwrite blindly:

* Improve incrementally
* Keep changes small
* Track what actually improves output quality

---

## Notes

This is optimized for **manual use in ChatGPT UI**.
Avoid over-automation unless repetition becomes a bottleneck.

