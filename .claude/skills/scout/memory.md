---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-12-01 | company | home, companies, pricing, FAQ, MCP, experts, team, jobs, partner pages, the founder's posts | curl -sL raw HTML, server-rendered, about 60 reads; Firecrawl search for press and podcast, scrape for Trustpilot | LinkedIn school page 999 to curl and refused by Firecrawl; Trustpilot 403 to curl; Medium 403 |
| 2026-12-01 | competitors | Udemy Business, LinkedIn Learning and Coursera for Business plans and business pages, Learnn's comparison posts, Italian providers | curl -sL raw HTML, about 36 reads; Firecrawl scrape for the pages curl was refused, Firecrawl search for reviews | Udemy Business 403 to curl; Trustpilot 403; Coursera /business/pricing 404 |
| 2026-12-01 | audience | the companies page and its logos in the img alt, reviews, FAQ, job pages | curl -sL raw HTML, 16 reads; Firecrawl scrape for Trustpilot, the Substack and the podcast | a LinkedIn post, not supported by the scraper; jobs_search returned no ad naming Learnn |
| 2026-12-01 | audience-deep | the law at EUR-Lex, the funds' pages, INAPP and ISTAT reports, LinkedIn job list pages | Firecrawl scrape and search, 33 calls; curl for LinkedIn job pages and reports | Reddit and a LinkedIn list page not supported by the scraper; no persona voice found on forums or podcasts |
| 2026-12-01 | narrative | proof on the site, the publishers of the quoted figures, the ad libraries, the LinkedIn school page's posts | curl -sL for learnn.com; Firecrawl search for the publishers; Chrome for Trustpilot, both ad libraries and LinkedIn | Playwright 403 on the Meta Ad Library and Trustpilot; curl 403 on WEF, PwC, DataCamp; the subagent waited on an MCP permission prompt |
| 2026-12-01 | voice | the site copy, ten compiled stylesheets, the logo, the blog sitemap, the founder's Substack archive by its JSON API | curl -sL for the site, the CSS and the Substack API; Firecrawl branding as a cross-check and scrape for Spotify | the LinkedIn school page not supported by the scraper; YouTube returned a signed-out 401 page |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
