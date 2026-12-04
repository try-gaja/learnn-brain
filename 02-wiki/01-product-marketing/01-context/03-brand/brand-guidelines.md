---
status: emergent
scope: company
description: "How the company looks and sounds, and the pre-publish checks"
last-reviewed: 2026-12-01
tags: [brand, voice]
related: []
---

# Brand guidelines

<!-- ground-default: observed: 2026-12-01 | status: active | trust: trusted | weight: 0.9 | source: https://learnn.com/ · https://learnn.com/aziende · 05-projects/complete-your-brain/01-research/2026-12-01-learnn-voice.md · 05-projects/complete-your-brain/history.md -->

**Learnn writes white and grey on a near-black page, with one purple accent, #7945E3, and a yellow, #FFC93C, on the buttons that sell to companies, in Messina Sans under the wordmark "Learnn".** It sounds like a colleague who does the job: one reader addressed as "tu", short sentences, the price and the comparison in the open, every number with its source under it.

## Logo

The wordmark "Learnn", one raster file of 500 by 122 pixels at https://learnn.com/assets/logo.png, used on the dark background; no press kit, palette name or favicon is published.

## Colours

| Name | Hex | Used for |
|---|---|---|
| Background | #090909 | the page, the token gray-950 |
| Card | #19191C | cards and modals, gray-850 |
| Text | #FFFFFF | text and the white primary button |
| Purple, the brand accent | #7945E3 | the accent token: borders, highlights, active states |
| Purple tint | #7945E31A | the accent surface behind a highlighted block |
| Yellow highlight | #FFC93C | the call-to-action buttons and links of the companies page |
| Light neutral | #E9EAEF | gray-100, light text on dark |
| Muted grey | #696C73 | gray-500, secondary text and labels |
| Border | #27272C | gray-800, borders and inputs |
| Red | #FE5454 | errors |

## Typefaces

Messina Sans for headings and body, Light 300, Regular 400, SemiBold 600, Bold 700 and Black 800; JetBrains Mono 500, 700 and 800 for labels and code; Homemade Apple 400 as a handwritten accent.

## Do and do not

| Do | Do not |
|---|---|
| use the purple #7945E3 for one accent per view | use the Tailwind defaults #7C3AED and #A855F7 the stylesheet still carries with no token |
| keep the yellow #FFC93C for the action that sells: the demo, the price, the Team plan | use the promo purple #8C52FF outside the promo bar |
| set every text in Messina Sans | set body text in JetBrains Mono or Homemade Apple |
| place the wordmark on the dark background | recolour or redraw the wordmark |

## Voice principles

1. **"Tu", one reader.** Every page speaks to one person, the companies page too: "Pro è per te. Team è per il tuo team."
2. **The practitioner speaks.** "Non sono docenti. Sono esperti che fanno il mestiere ogni giorno.": name the expert and their employer.
3. **The price and the comparison in the open.** "Confronto onesto. A parità di obiettivo, che strada conviene davvero?": each option with its price and what is left after six months.
4. **The number with its source.** A figure leads a section and its source sits under it, "Fonte: WEF Future of Jobs 2025".
5. **The objection in the buyer's own voice.** A heading quotes the doubt in the first person: "Guardo un video, poi provo ad applicarlo e non funziona."

## Checklist before publishing

1. **Conversation.** Would the author say this to a customer in a working session? If it reads too polished, rewrite it.
2. **Specificity.** Could this line appear unchanged in a competitor's post? If yes, it is not ours.
3. **Experience.** Does it require having built, sold or failed at something? If it could be written from reading alone, the voice is missing.
4. **Value.** Does it teach something new, raise trust, or make the reader want to send it to a peer?
5. **Numbers.** Are all the numbers real, and does the piece say where each one comes from?
6. **Cold read.** Read it as a stranger would: ask a third party, or an LLM told to read it cold, then read it aloud.
7. **AI patterns.** Does it sound like AI? Readers spot the patterns, such as "X isn't just Y, it's Z" or "The hard truth".
8. **Terminology.** Are the terms the ones of the messaging and the positioning, or has the piece drifted into generic language?

**This page is read from the public site.** Put the brand book, the press kit or the logo files in `09-sources/raw/` and ask the brain to process them: `ingest` rewrites this page from them.

## Related documents

- [[01-foundations/04-narrative/messaging.md]], what the company says; this page decides how it looks and sounds
- [[01-foundations/04-narrative/positioning.md]], the position every piece holds
- [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]], what each author writes about in their own name
- [[.claude/rules/banned-formulas.md]], the phrases no page and no post uses
