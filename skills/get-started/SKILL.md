---
name: get-started
description: First-run onboarding guide for GenPPT. Runs after installation to verify the connected GenPPT account, inspect recent decks, and guide the user through creating or exporting their first presentation or social carousel.
---

# Get Started with GenPPT

Use this skill when the user launches setup after installing GenPPT or asks what GenPPT can do.

## 1. Confirm Connection and Recent Work

1. Call `genppt_account_status` to confirm the OAuth connection, connected email, and current period deck allowance.
2. Call `genppt_list_decks({ limit: 5 })` to surface recent decks the user can open, revise, or export immediately.
3. If the account is not connected yet, guide the user to sign in on `https://genppt.com` and approve OAuth access. For plan details, direct users to `https://genppt.com/pricing`.

## 2. Offer Three Fast First Actions

Present a concise, actionable summary of the connected account and recent decks, then suggest three clear starting paths:

1. **Open or export an existing deck:** Preview any deck in the interactive slide viewer, revise specific slides with `genppt_revise_slides`, or export to instant PowerPoint (`pptx`), native Editable PowerPoint (`editable_pptx`), PDF (`pdf`), or slide PNGs (`images`).
2. **Turn a file or brief into a 16:9 presentation:** Upload a PDF, Word doc, spreadsheet, CSV, or paste meeting notes in chat and generate a structured pitch deck, board review, or executive deck with a concept preview before full slide rendering.
3. **Create a portrait social carousel:** Pull today's trending topics with `genppt_hot_topics` or supply your own angle to render a `4:5` LinkedIn PDF carousel, Instagram carousel, X portrait slideshow, or `9:16` TikTok Photo Mode deck.

## 3. Quick Capabilities Note

- Mention that users can `@`-mention any existing GenPPT deck in the composer, open `.pptx` files in the GenPPT PowerPoint inspector to inspect slides and kick off a redesign, and navigate slides directly inside the interactive viewer so follow-up edit prompts know which slide they are looking at.
- Never invent account metrics, deck IDs, or sample URLs. Only report data returned by GenPPT tools.
