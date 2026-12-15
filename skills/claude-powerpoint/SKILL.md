---
name: claude-powerpoint
description: Create, revise, and export designed 16:9 PowerPoint (.pptx) presentations and social carousels from prompts, local files, repositories, PRDs, PDFs, or web research using the GenPPT remote MCP server. Use whenever the user asks Claude to make a PowerPoint, slide deck, pitch deck, QBR, architecture overview, or carousel.
---

# GenPPT for Claude PowerPoint

Turn prompts, local files, repositories, PRDs, PDFs, notes, or web research into designed PowerPoint (`.pptx`), PDF, and slide image decks using the `genppt` MCP server (`https://genppt.com/mcp`).

## When to Use Which Tool

1. **You already read the user's files, repo, numbers, or research (recommended):**
   - Structure a clean slide-by-slide plan (usually 6 to 12 slides, `aspectRatio: "16:9"` for PowerPoint decks, `"1:1"` or `"4:5"` for LinkedIn/Instagram carousels, `"9:16"` for TikTok).
   - Call `genppt_create_slideshow` with `title`, `thesis`, `aspectRatio`, `artDirection`, and `slides[]`.
   - Set `autoRender: true` when the user wants finished slides immediately, or `autoRender: false` when they want to approve the visual concept contact sheet first.
2. **The user gave only a short topic, URL, or rough notes:**
   - Call `genppt_create_deck` with `prompt`, `aspectRatio: "16:9"`, optional `websiteUrl`, and optional `attachmentUrls` / `referenceImageUrls`.
   - Poll `genppt_get_deck(deckId, waitSeconds: 45)` until `phase` reaches `concepts_ready`.
   - Show the user `conceptPreviewUrl`, then call `genppt_generate_slides(deckId)` to render the full slides.

## Slide Craft Rules

- **Verify every number:** Keep every figure, metric, date, and KPI faithful to the source files or research. Never invent statistics.
- **One idea per slide:** Slide 1 is a clean cover (4 to 8 word title, short subtitle, zero clutter). Every body slide carries one sharp headline, concise supporting points, and real visual proof.
- **Attach real visual proof whenever available:**
  - Use `websiteUrls` or per-slide `screenshotUrl` to capture live product pages, docs, or dashboards in a browser frame.
  - Use `slides[].imageUrl` for public logos, charts, or UI screenshots.
  - Use `slides[].unsplashQuery` for real photography of physical settings or teams.
  - Specify a clear `visual` direction on every slide (chart, architecture diagram, comparison layout, KPI grid, or framed UI). Never request plain text-only dark boxes.
- **Clean prose:** Never use em dashes (`U+2014`), filler buzzwords, or repeated numbers on the same slide.

## Polling, Revisions & PowerPoint Export

1. After `genppt_create_slideshow`, `genppt_create_deck`, `genppt_generate_slides`, or `genppt_revise_slides`, call `genppt_get_deck(deckId, waitSeconds: 45)` until `phase === "ready"`.
2. Show the user the finished slide URLs (`slideImageUrls`) and the Studio link (`https://genppt.com/deck/<deckId>`).
3. If the user asks to tweak a headline, fix a number, swap a chart, or redraw one slide, call `genppt_revise_slides` with only the changed slide numbers (no need to regenerate the entire deck).
4. Call `genppt_export_deck(deckId, format: "pptx")` for an instant full-slide `.pptx`, `format: "editable_pptx"` for native editable PowerPoint text boxes, tables, and Excel-backed charts (async 5 to 10 min build; poll `genppt_get_deck` for `editablePptx.downloadUrl` or re-call `genppt_export_deck`), `format: "pdf"` for LinkedIn document posts, or `format: "images"` for PNG ZIPs.
5. Note clearly that GenPPT does not populate locked corporate `.potx` Slide Masters.

## Auth & Plan Guardrails

- If a tool reports authentication is required, guide the user to sign in via the OAuth connector prompt (or run `claude mcp login genppt`).
- GenPPT MCP tools never process payments or purchases. If a tool returns `plan_required` or `limit_reached`, explain the account limit and direct the user to `https://genppt.com/pricing` in their browser.
