---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-12-01
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-12-01 | status: active | trust: trusted | weight: 0.75 | source: 01-foundations/02-audience/01-icp/icp.md · 05-projects/complete-your-brain/history.md -->

**How well a company fits Learnn, from 0 to 100, read from LinkedIn, the company's site and its job ads with nobody on a call.** The weights are our reading, built on 2026-12-01 from the ICP and Learnn's public pages; they are re-derived from the company's closed deals after 20 won and 20 lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | headquartered in Italy, the team working in Italian, **10** | an Italian team inside a foreign group, **5** | no Italian team, **0** |
| 2 | Business model | digital-first: an agency, an e-commerce or consumer brand, software, a marketplace, **10** | a service or manufacturing SME with an office team, **5** | no desk work, **0** |
| 3 | Size | 10 to 250 employees, **20** | 3 to 9, or 251 to 800, **10** | 1 or 2, or more than 800, **0** |
| 4 | Employees already on Learnn | two or more employees showing a Learnn certificate on LinkedIn, **15** | one, **8** | none, **0** |
| 5 | The role that opens the door | a head of marketing, growth, L&D or innovation hired in the last twelve months, **10** | the role exists, **5** | absent, **0** |
| 6 | AI rolled out to the team | a post or a job ad naming Claude, ChatGPT Enterprise or Copilot for the whole team, **20** | AI named among the tools of one role, **10** | no AI named, **0** |
| 7 | Momentum | headcount up more than 10% in twelve months, or a round in the last six, **5** | up in twelve months, **3** | flat or down, **0** |
| 8 | Hiring into the function | several marketing, sales or AI roles open, **10** | one role open, **5** | none, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the LinkedIn company page's headquarters and the language of its site |
| Business model | the company's site and its LinkedIn industry |
| Size | the LinkedIn headcount |
| Employees already on Learnn | a LinkedIn search of the company's people with Learnn in their licences and certifications |
| The role that opens the door | the LinkedIn people search by title, and the start date on the profile |
| AI rolled out to the team | the company's posts and its job ads naming AI tools |
| Momentum | the LinkedIn headcount history, and a funding database for the round |
| Hiring into the function | the company's job board and LinkedIn Jobs |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
