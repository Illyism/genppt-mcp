---
name: data-to-deck
description: Turn uploaded PDFs, Word documents, spreadsheets, CSVs, financial notes, or public report URLs into fact-checked executive and board decks with GenPPT while preserving every verified number and flagging missing data. Use when the user uploads files or pastes KPI tables and asks for a board deck, investor update, QBR, or data-backed PowerPoint.
---

# Turn Documents and Spreadsheets into Fact-Checked Decks with GenPPT

Use this skill whenever the user attaches files in chat (PDF, DOCX, XLSX, CSV, images) or provides structured KPI tables, financial notes, or public report URLs to build an executive presentation, board review, QBR, or investor update.

Explicit user instructions always take priority over the defaults below.

## Strict Data Integrity Rules

1. **Zero invented numbers:** Copy every metric, currency figure, percentage, date, and headcount verbatim from the user's uploaded files or pasted notes.
2. **Flag missing figures explicitly:** If the user's prompt asks for a section whose data is absent from the source files (for example, competitor pricing or next-year forecasts), do NOT extrapolate or fill in placeholder numbers. Put an explicit missing-data note on the relevant slide so executives see what still needs input.
3. **Control web search intentionally:** When the user asks for a closed-source or confidential board deck strictly from their files, pass `webSearchEnabled: false` (on `genppt_create_deck`) or write every slide from the verified source pack via `genppt_create_slideshow`.
4. **File input boundaries:**
   - Pass files uploaded in the conversation via the `files` (and `referenceFiles` for logos/charts) parameters so the host supplies temporary signed download URLs.
   - Public `https://` links go in `attachmentUrls` or `referenceImageUrls`.
   - Raw local disk path strings (like `/Users/.../report.pdf`) cannot be read from disk by the remote server. Ask the user to attach the file in chat, paste the relevant text/table, or share a public `https://` link.

## Workflow

### 1. Extract and verify the source metrics

- Read the uploaded files or pasted tables carefully.
- Build a compact verified-metric checklist (metric name, exact value, period, unit, and any requested items that are missing from the source).
- For blueprint structure (Board Review, QBR, Investor Update, Executive Summary), consult `../create-presentation/references/deck-blueprints.md` if needed.

### 2. Generate the deck

- **Preferred for strict number fidelity (`genppt_create_slideshow`):**
  - Write each slide's `title`, `purpose` (embedding the exact verified figures and any explicit missing-data flags), and `visual` (labeled bar/line charts, clean KPI tables, milestone timelines, never text-only dark walls).
  - Pass uploaded source files via `files[]` and logos/charts via `referenceFiles[]`.
  - Use `aspectRatio: "16:9"` unless requested otherwise. Set `autoRender: false` if the user wants to review the concept preview first, or `autoRender: true` for direct rendering.
- **Alternative for rapid synthesis (`genppt_create_deck`):**
  - Pass a detailed `prompt` listing the verified numbers and missing-data rules, plus `files[]` and `webSearchEnabled: false` for closed-source decks.
  - Wait for `phase: "concepts_ready"` via `genppt_get_deck({ deckId, waitSeconds: 30 })`, share `conceptPreviewUrl`, and call `genppt_generate_slides({ deckId })` once approved.

### 3. Verify and export

- Poll `genppt_get_deck({ deckId, waitSeconds: 30 })` until `phase` is `ready`.
- Summarize the finished slides and note any flagged missing items clearly.
- Offer export via `genppt_export_deck`:
  - `format: "pptx"` for instant full-slide PowerPoint download.
  - `format: "editable_pptx"` when the user needs native editable PowerPoint text boxes, tables, and Excel-backed charts (async 5 to 10 min build; poll `genppt_get_deck` and check `editablePptx.downloadUrl` or re-call `genppt_export_deck`).
  - `format: "pdf"` for email/board-pack distribution.
- Mention cleanly that GenPPT does not populate locked corporate `.potx` Slide Masters.
