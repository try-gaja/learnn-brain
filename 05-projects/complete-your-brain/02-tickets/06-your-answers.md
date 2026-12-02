---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Do most companies on the Team plan have 10 to 250 people?
- [ ] Does a plan paid by Fondimpresa with Learnn need an agreement with the RSU?

### [[02-wiki/01-product-marketing/01-context/02-personas/ceo-or-founder/profile.md]]

- [ ] CEO or founder is our reading of who buys: right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-marketing/profile.md]]

- [ ] Head of marketing is our reading of who buys: right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/hr-or-ld-manager/profile.md]]

- [ ] HR or L&D manager is our reading of who buys: right, and what would you change?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Is the skills assessment of the team in Business only, as the FAQ says?

### [[01-foundations/04-narrative/messaging.md]]

- [ ] On how many companies is the 2025 survey behind 85% and 88% satisfaction based?
- [ ] Does the 23% to 80% use figure come from your Team dashboards?
- [ ] Should the companies page cite PwC's 2025 premium of 56%, in place of 25 to 30%?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Was Learnn listed in HolonIQ's Europe EdTech 200 in 2024 and 2025?
- [ ] Does the AI Act register of Business follow article 4 as amended on 2026-07-27?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you run a free skills assessment on ten people of a prospect's team?

### [[01-foundations/01-identity/identity.md]]

- [ ] Are more than 1,200 companies clients today, as the pricing page says, against 1,000 on the companies page?
- [ ] Is the team 15 people today, as the post of 2026-10-27 says?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Is Gianluca Carucci COO and CTO today, as the experts page says?

### [[01-foundations/03-offer/offerings.md]]

- [ ] Are AI sessions and intensive days for a team sold today, apart from the subscription?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the Team paid once online, never on an invoice at 30 days as the pricing page says?

### [[02-wiki/01-product-marketing/01-context/05-product/product-features.md]]

- [ ] Are there more than 50 guided paths, as the FAQ says, against 30 on the companies page?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Udemy Business, LinkedIn Learning and Coursera for Business the competitors you meet, with no other to research by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
