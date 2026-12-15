# Visual Styles and Aspect-Ratio Safe Zones for Social Carousels

Consult this guide when choosing `aspectRatio` and writing `artDirection` for `genppt_create_slideshow` on social platforms.

## Platform Aspect Ratios and Safe Zones

| Platform | `aspectRatio` | Recommended Slides | Layout Safe Zones |
|---|---|---|---|
| LinkedIn PDF Carousel | `"4:5"` (or `"3:4"`) | 6 to 10 | Keep headlines bold and readable on mobile; leave 8% outer margin so viewer chrome never clips text. |
| Instagram Feed Carousel | `"4:5"` | 5 to 10 | Keep top/bottom 10% clear of page-dot indicators and slide counters; strong swipe hook on Slide 1. |
| X Portrait Image Post | `"4:5"` or `"3:4"` | 4 to 20 | High contrast thumbnail readability in timeline grids; one focal chart, screenshot, or visual per slide. |
| TikTok Photo Mode / Reels | `"9:16"` | 5 to 9 | Keep top 15% and bottom 25% clear of platform UI (captions, handle, right-side action buttons). Center primary copy and visuals in the middle 60% band. |
| Square Feed Post | `"1:1"` | 4 to 8 | Balanced symmetrical composition with generous whitespace. |
| Pinterest Pin Series | `"2:3"` | 3 to 6 | Strong top headline and crisp central visual proof. |

## Curated Art-Direction Worlds

Pick one cohesive visual world and keep typography, color tokens, and texture consistent across all slides in the deck:

1. **Warm Editorial Print:** Warm off-white paper canvas (`#F7F4EC`), deep ink black grotesk headlines (`#141413`), one warm amber or vermilion accent (`#D94E28`), crisp hairline dividers, generous margins, zero neon glow. Great for founder essays, strategy teardowns, and LinkedIn carousels.
2. **Financial Journalism:** Crisp newsprint cream (`#FAF8F3`), authoritative serif headlines paired with tabular sans-serif numbers, muted slate charts with one forest-green or signal-blue highlight (`#1D4ED8`), clear source captions. Ideal for market data, benchmarks, and earnings breakdowns.
3. **Tactile Product Poster:** Soft studio stone background (`#EFECE6`), elevated framed browser/device screenshots with soft natural drop shadows, oversized geometric numerals, bold high-contrast accent pills. Ideal for SaaS launches, feature walkthroughs, and tool comparisons.
4. **Swiss Technical Grid:** Pure gallery white (`#FFFFFF`), strict visible micro-grid lines (`#E5E7EB`), tight Helvetica-style display headings, signal yellow (`#FACC15`) or cobalt (`#2563EB`) highlights, clean architectural diagrams. Great for engineering explainers and developer tools.
5. **High-Contrast Dark Editorial (only when requested or fitting night/dev topics):** Rich charcoal (`#111216`) with crisp off-white typography (`#F5F5F4`), one disciplined accent color, real high-res photography or framed UI screenshots (never plain text-only dark cards).

## Visual Proof Priority

1. Real product webpage screenshot (`slides[].screenshotUrl` or `websiteUrls`).
2. User-provided image, chart, or brand logo (`slides[].imageUrl`, `referenceFiles`, or `referenceImageUrls`).
3. Authentic photography for real places or human contexts (`slides[].unsplashQuery`).
4. Clean custom data charts, diagrams, or one bold tactile object metaphor described specifically in `slides[].visual`.
