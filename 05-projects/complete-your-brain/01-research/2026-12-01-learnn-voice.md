---
status: emergent
scope: company
description: "Learnn voice evidence from 24 public sources"
last-reviewed: 2026-12-01
tags: [research, onboarding]
related: []
---

# Learnn, voice from public sources

Fetched 2026-12-01, 24 sources. Site pages read by `curl` on the raw HTML (server-rendered Next.js), the compiled stylesheets counted by frequency, Firecrawl branding as cross-check on `/` and `/aziende`. The ad copy that `scout narrative` reads in the Meta and LinkedIn ad libraries is NOT in this file: no [[05-projects/complete-your-brain/01-research/2026-12-01-learnn-narrative.md]] existed in this folder when the run ended (the folder held `-company` and `-competitors` only), so the ad hooks are missing here. A quoted title that prints an em-dash is written below with `[dash]` in its place.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

### Logo
- One raster logo, a PNG of 500 x 122 pixels at `/assets/logo.png`, also served through the Next image proxy at 256 and 384 pixels wide; alt text "Learnn" · observed · https://learnn.com/assets/logo.png (fetched 2026-12-01, `curl`)
- The same file on `/` and `/aziende`; the scraper returns `"logoAlt":"Learnn"` and `"favicon":null` · observed · https://learnn.com/ (Firecrawl branding)
- No `<link rel="icon">` was found in the raw head of `/` · observed · https://learnn.com/
- The open graph image is generated per page: `https://learnn.com/opengraph-image` on `/`, `https://learnn.com/aziende/opengraph-image-1u1r2s?df87810d30d9dfd8` on `/aziende`, 1200 x 630, alt "Learnn [dash] Formazione digitale per professionisti e aziende" · observed · https://learnn.com/ , https://learnn.com/aziende
- No press kit, brand site or brand download found on the site, the footer or the sitemap (0 of 6 press-kit downloads used) · observed · https://learnn.com/sitemap.xml

### Colours (counted in the compiled CSS of `/`, `/aziende`, `/prezzo`, `/formazione-ai`: 10 stylesheet files, fetched 2026-12-01)
The site is dark: background token `--color-bg:var(--color-gray-950)`, cards `--color-bg-card:var(--color-gray-850)`. Hex values by frequency (6-digit and 3-digit forms, alpha variants apart):

| Hex | Count | Where the file names it |
|---|---|---|
| `#fff` | 115 | `--color-white`, `--color-brand-primary:#fff`: text and the white primary button |
| `#000` | 38 | promo-bar backgrounds |
| `#27272c` | 25 | `--color-gray-800`: borders and input borders |
| `#aeb4bb` | 12 | `--color-gray-300`: secondary text |
| `#696c73` | 12 | `--color-gray-500` |
| `#19191c` | 11 | `--color-gray-850`: card and modal background |
| `#7c3aed` | 9 | no token; the default Tailwind violet-600 value (`#7c3aed33` 4 more times) |
| `#a855f7` | 7 | no token; the default Tailwind purple-500 value (`#a855f773` 4 more times) |
| `#121214` | 7 | `--color-gray-900` |
| `#7945e3` | 6 | `--color-purple-500`, and `--color-accent:var(--color-purple-500)`, `--color-accent-surface:#7945e31a`, `--color-accent-border:#7945e34d` |
| `#ffc93c` | 5 | no token in the files read; the accent Firecrawl returns as link and primary button |
| `#8c52ff` | 4 | only in the Cyber Week promo bar: `--color-promo-bar-cy-cta-bg:#8c52ff`, `--color-promo-bar-cy-border:#8c52ff99` |
| `#090909` | token | `--color-gray-950`: the page background |
| `#f2b322` | token | `--color-yellow-500`, `--color-warning`, `--color-star` (the review stars) |
| `#23c48c`, `#fe5454` | token | `--color-success`, `--color-red-500` |

The accent variable is used `var(--color-purple-500)` 8 times, `var(--color-accent)` 3 times, plus the utilities `border-purple-500` 6, `bg-purple-500` 3, `text-purple-500` 1 · observed · https://learnn.com/_next/static/chunks/0pmqy8j1g94io.css and nine other chunks linked from the four pages.
The promo bar has three variants of its own: Cyber Week (`#000` background, `#8c52ff` button, `#a97dff` accent), black and white (`#000`, `#fff`), and a red one (`#050506` background, `#ff1f3d` family) · observed · same CSS.
The gray scale in full: 50 `#fff`, 100 `#e9eaef`, 200 `#d0d5de`, 300 `#aeb4bb`, 400 `#8d9098`, 500 `#696c73`, 600 `#46474d`, 700 `#37393e`, 800 `#27272c`, 850 `#19191c`, 900 `#121214`, 950 `#090909` · observed · same CSS.

Firecrawl branding, kept as returned (cross-check, 2026-12-01):
- `/`: primary `#8C52FF`, secondary `#7945E3`, accent `#FFC93C`, background `#090909`, text `#F4F4F6`, link `#FFC93C`; primary button `#FFFFFF` with `#0A0A0A` text, radius 16px; confidence colours 0.90, overall 0.67 · observed · https://learnn.com/ (scrape `01a232ea-6a40-7682-91ad-933acd6de40b`)
- `/aziende`: primary `#FFC93C`, secondary `#D8CBEC`, accent `#8C52FF`, link `#8C52FF`; primary button `#FFC93C` with a yellow glow shadow `rgba(255, 201, 60, 0.65) 0px 18px 34px -14px`; confidence colours 0.81, overall 0.815 · observed · https://learnn.com/aziende (scrape `01a232ea-6a88-7647-bf9e-5825680b6237`)
- Both: colour scheme dark, framework tailwind, no component library, h1 66px on `/` and 76px on `/aziende`, h2 54px, body 16px, radius 16 to 18px.

Where the files and the scraper disagree: `#D8CBEC` and `#F4F4F6` are not among the counted values (the file's light text values are `#e7e9ea` 8 times and `#e9eaef`); the scraper gives a different primary on each page (purple on `/`, yellow on `/aziende`) while the file has one brand token, `#7945e3`, and `#ffc93c` 5 times with no token.

### Typefaces (the `@font-face` rules of the compiled CSS, fetched 2026-12-01)
- Headings and body: `messinaSans` (Messina Sans), self-hosted woff2 in five weights: Light 300, Regular 400, SemiBold 600, Bold 700, Black declared as 800. Stack `--font-sans: var(--font-messina), -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`; the fallback `messinaSans Fallback` is local Arial · observed · https://learnn.com/_next/static/chunks/21ce8b1expg3j.css (`--font-messina:"messinaSans", "messinaSans Fallback"`) and the files `/_next/static/media/MessinaSans_{Light,Regular,SemiBold,Bold,Black}-s.p.*.woff2`
- Monospace: `JetBrains Mono` at 500, 700 and 800 (18 `font-family` uses), with `--font-mono: ui-monospace, "SFMono-Regular", monospace` · observed · https://learnn.com/_next/static/chunks/0pmqy8j1g94io.css
- Script face: `Homemade Apple` 400, declared once · observed · same CSS
- Firecrawl returns only `Messina Sans`, role body · observed · https://learnn.com/
- No Google Fonts query in any of the four pages: the faces are `next/font` files served from learnn.com.

### Design system
- Tailwind CSS with its default utilities left in the file (`#7c3aed`, `#a855f7`, `--color-neutral-*`) and a custom token layer on top (`--color-gray-*`, `--color-accent`, `--color-bg-card`, `--color-promo-bar-*`). No UI kit and no component library named (Firecrawl: `"componentLibrary":""`). The brand purple lives in a token, `--color-purple-500` · observed · compiled CSS.

### Voice principles (observed on the site copy)
- Individual pages (`/`, `/prezzo`, `/formazione-ai`) address one reader as "tu": "Dici cosa devi ottenere, ricevi il percorso da seguire." · said · https://learnn.com/
- The company page `/aziende` also says "tu" and "il tuo team", never "voi" as an address: "Pro è per te. Team è per il tuo team." The only plural possessive hits are two phrases in the demo FAQ, "ROI atteso applicato al vostro team" and "un caso simile al vostro" · said · https://learnn.com/aziende
- Counts of second person singular forms in the raw copy: `/` 38, `/aziende` 32, `/prezzo` 34, `/formazione-ai` 39; plural address forms 0, 2, 0, 0 · observed · the four raw pages.
- Short declaratives, often in a pair: "Non sono docenti. Sono esperti che fanno il mestiere ogni giorno." · said · https://learnn.com/
- Objections quoted in the first person as headings: "Guardo un video, poi provo ad applicarlo e non funziona." · said · https://learnn.com/
- Numbers lead a section ("39%", "+56%", "+4h", "4,2x"), each with a line "Fonte: WEF Future of Jobs 2025" under it · said · https://learnn.com/ (third-party figures, read at their publishers by another scout, not here)
- An honest-comparison register, four options with price and what is left after six months: "Confronto onesto. A parità di obiettivo, che strada conviene davvero?" · said · https://learnn.com/
- Emoji inside path names ("Claude completo ⚡", "AI, Agenti e Vibe Coding 🤖") and a "🎉 CYBER WEEK" promo bar · observed · https://learnn.com/

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

Main tagline and public phrase:
- Footer of every page: "La più grande Digital Academy in Italia." then "Learnn è stata selezionata tra le Top 200 EdTech startup in Europa secondo HolonIQ nel 2024 e 2025." · said · https://learnn.com/
- LinkedIn school page as indexed by search: "Learnn è piattaforma di formazione #1 in Italia per formarsi nel d in AI, Business, Marketing e Design in un unico piano" (it.linkedin.com) and "Learnn aiuta oltre 280.000 professionisti e 1.000 team a formarsi sulle competenze digitali che servono davvero tutto incluso in un unico piano." (www.linkedin.com) · said · https://it.linkedin.com/school/learnn-srl/ , https://www.linkedin.com/school/learnn-srl/ (search excerpts; the scraper refused the page)
- YouTube channel description: "Qui trovi grandi professionisti/e che condividono le loro strategie, mindset e difficoltà." · said · https://www.youtube.com/channel/UCx7TKRx5pbrtNxXVVRtcVZQ
- Spotify show description: "Il podcast di Learnn. Registrati su https://learnn.com" · said · https://open.spotify.com/show/2Y9MLzd4itd9lyj8BVbKfR
- Home `<title>`: "Learnn | Il tool operativo per lavorare meno e meglio ⚡️" · said · https://learnn.com/

Website headlines (h1 and the line under it, as published 2026-12-01):

| Page | Headline | Under the headline |
|---|---|---|
| `/` | "Corsi pratici su AI e digitale per la tua crescita." | "400 corsi inclusi in un solo abbonamento su AI, marketing, social, e-commerce, carriera, vendite e business. Formati con i top esperti a soli 16€ al mese, provalo gratis." |
| `/aziende` | "Rendi il tuo team Digital e AI-Ready." | "1.000 aziende italiane formano il loro team su Learnn con un sistema di adozione che funziona davvero. A partire da €13,33 a utente al mese, AI Academy inclusa, assessment competenze e dashboard ROI dentro l'abbonamento." |
| `/prezzo` | "Formazione illimitata con top esperti inclusa in un solo piano." | "Formati tutto l'anno con tutti gli esperti, 400+ corsi e Learnn AI. Senza upsell, senza spendere migliaia di euro in singoli prodotti." |
| `/formazione-ai` | "Chi usa l'AI nel suo lavoro guadagna il 56% in più. Decidi tu da che parte stare." | "Impara a usare Claude, ChatGPT, Gemini, MCP e agenti AI nel lavoro vero. 40+ corsi di Filippo Greco, Luca Mastella, Giada Franceschini e degli altri practitioner che l'AI la usano sul campo ogni giorno." |
| `/blog` | "Casi studio, risorse e tool per chi fa marketing e business" | "Articoli, guide e approfondimenti dal team Learnn per crescere nel marketing, nel business e nella carriera." |

All said · https://learnn.com/ , https://learnn.com/aziende , https://learnn.com/prezzo , https://learnn.com/formazione-ai , https://learnn.com/blog
Page titles: `/aziende` "Learnn per Aziende · Il sistema di formazione AI per il tuo team"; `/prezzo` "Prezzo Learnn [dash] Un solo abbonamento, tutti gli esperti e Learnn AI | Learnn"; `/formazione-ai` "Formati in AI e crea una carriera a prova di sostituzione" · said · same pages.
Section headlines of `/aziende`, in order: "Il gap di competenze è il primo ostacolo alla trasformazione digitale." · "Compri formazione che nessuno usa. E lo scopri tardi." · "Costruire una AI Academy interna costa tra €80.000 e €280.000. Solo per partire." · "Un team AI-ready genera 5 volte il valore dell'investimento ogni anno." · "Come fanno le aziende che davvero formano il team." · "Un sistema di adozione che fa usare la piattaforma davvero." · "Pro è per te. Team è per il tuo team." · "Alta qualità a un prezzo accessibile." · "Dalla survey sulle aziende clienti, zero "no" al rinnovo." · "1.000 aziende formano i loro team su Learnn." · "Un percorso per ogni team del tuo organico." · "Scegli il punto di partenza. Poi cresciamo insieme." · "Da formazione random a team AI-ready." · said · https://learnn.com/aziende
Section headlines of `/`, in order: "Ci hai già provato in tre modi diversi." · "Learnn è il tuo partner per formarti e lavorare meglio, tutto incluso in un solo abbonamento." · "La formazione continua oggi vale più di un titolo." · "L'AI non sta sostituendo le persone. Sta sostituendo chi non si forma." · "Dici cosa devi ottenere, ricevi il percorso da seguire." · "Oppure parti da uno schema pronto." · "Impari come lavora chi quel mestiere lo fa ogni giorno." · "Le risposte arrivano dentro Claude e ChatGPT." · "A parità di obiettivo, che strada conviene davvero?" · "Cosa cambia dopo qualche mese di abitudine." · "800€+ in vantaggi sui tool partner." · "Formi il team con lo stesso abbonamento." · "Inizia oggi. Cresci ogni giorno." · said · https://learnn.com/
The company page's plan lines: "Self-checkout fino a 19 utenti con prezzo visibile e sconti a scaglioni in base al numero di account. Modello partner formativo per team più grandi, con offerta su misura per esigenze enterprise." and the headings "Team" ("Totale 599,98€ all'anno per 3 persone, IVA inclusa"), "Business 10+ persone" ("Da 10 persone, 2.998,80€ all'anno, IVA inclusa"), "Enterprise 20+ persone" ("Preventivo in base a persone e obiettivi") · said · https://learnn.com/aziende
Promo bar, every page: "🎉 CYBER WEEK: risparmia sul piano annuale e i gift Learnn", "13,33€ 16,67€ ... -20% risparmi 40€ ... 159,99€ in un'unica soluzione per 1 anno, IVA inclusa" (a promotion, not the price) · said · https://learnn.com/

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

Read: the blog (246 `/blog/` URLs in the sitemap, 227 of them post slugs), the founder's Substack archive (20 most recent posts), the founder's LinkedIn posts (10 excerpts from search), the Spotify show, the YouTube channel as indexed by search. The posts of the company's LinkedIn school page could NOT be read (the scraper refuses LinkedIn school pages).

### The three groups that hold most of what is published
Slug keyword counts over the 227 blog post slugs (a slug can fall in more than one group, counted by us): marketing, social, ads, SEO, e-commerce, brand and platform names 77; AI, agents, Claude, ChatGPT, MCP 32; course-selection guides ("corsi ... quale scegliere") 14; case studies and analyses 12; comparisons and reviews ("udemy-vs-learnn", "recensione-linkedin-learning", "alternative-coursera") 7; company and team training 6 · observed · https://learnn.com/sitemap.xml
1. How to do a digital job, step by step: marketing, social, ads, SEO, e-commerce, design, freelancing. As published: "Piano editoriale social: come farlo partendo dai dati", "Keyword research: come trovare le parole che cercano i tuoi clienti", "Il metodo per fare grafiche professionali con Canva", "Come diventare freelance partendo da zero" · said · https://learnn.com/blog
2. AI at work: Claude, agents, MCP, vibe coding, and AI in the company. As published: "Come formare il team sull'AI con un piano di 90 giorni" (published 2026-10-27), "AI Act per aziende e professionisti: come metterti a norma" (published 2026-08-11), "Claude Code", "Agenti AI: cosa sono e come usarli per automatizzare il lavoro", "Tool AI per creare video velocemente" · said · https://learnn.com/blog/formazione-ai-team , https://learnn.com/blog/ai-act-aziende
3. Which course or provider to choose, and the company's own story. As published: "Corsi di leadership: quale scegliere per guidare un team", "Udemy o Learnn: quale scegliere nel 2026", and the story post "Learnn: come lanciare un progetto da zero e validare l'idea | Learnn #1" (published 2023-07-19) · said · https://learnn.com/blog , https://learnn.com/blog/udemy-vs-learnn , https://learnn.com/blog/come-lanciare-un-progetto-da-zero-learnn
Blog categories as published: Advertising, Analisi Dati, Branding, Copywriting, Design, E-commerce, Episodi, Finanza, Fotografia e Video, Growth Hacking, Imprenditoria, Intelligenza Artificiale, Management, Marketing, SEO, Siti Web, Social Media, Soft Skill, Vendita · observed · https://learnn.com/blog

The other channels hold the same groups:
- Founder's Substack, 20 posts from 2025-07-22 to 2026-10-29, every one `only_subscribers`: (a) growth playbooks of named companies: "Come cresce WeRoad: da un foglio Word a 130 milioni di fatturato e investimento Airbnb", "Da 0 a €12 milioni ARR in 20 mesi: il playbook completo di Lexroom", "Come è cresciuta Intercom: da una caffetteria di Dublino ai $3,6 miliardi di Salesforce", "7 regole per scalare usate dai CEO di WeRoad, Jet HR, Will e Serenis", "Da $1M a $100M in 18 mesi con un team growth di 5 persone | Davide Grieco, Head of Growth di Clay"; (b) practical Claude and AI guides: "MCP e Skills su Claude: la guida pratica per integrarli nel tuo lavoro", "Claude Opus 4.7 + Claude Design: la guida pratica per usarli nel tuo lavoro", "5 modi per usare l'AI nel tuo lavoro", "Utilizzo di Agenti AI nel team"; (c) how Learnn itself works: "Come stiamo evolvendo il nostro prodotto con l'AI", "Come è organizzato il lavoro in Learnn: Notion, Linear, GitHub e Claude" (2026-10-29) · said · https://lucamastella.substack.com/api/v1/archive?sort=new&limit=20 , https://lucamastella.substack.com/p/come-e-organizzato-il-lavoro-in-learnn
- Founder's LinkedIn posts (10 excerpts): Claude Code and agents in practice ("Nei miei progetti con Claude Code aggiungo un controllo che le regole di stile da sole non coprono: il contrasto di ogni evidenziazione sul ..."; "10 agenti AI che lavorano mentre tu non sei a computer"), Learnn announcements ("28.597 professionisti iscritti alla Claude Week e oggi è l'ultimo giorno per entrare"; "Learnn cambierà nel 2025. Ecco come"; "EXPERT È IL NUOVO PRODOTTO LEARNN"), and the company's way of working ("La tecnologia è un mezzo non il fine. Usiamo tool per aiutarci a creare più velocemente: Lovable per prototipi ed a/b test, Cursor per codice, Claude per ..."; "Ma Learnn sta venendo sostituita dall'AI?") · said · https://it.linkedin.com/posts/lucamastella_ai-agenti-esecuzione-activity-7509558410779205632-XzQU , https://it.linkedin.com/posts/lucamastella_ai-claude-learnn-activity-7457078265762025473-PxMK , https://it.linkedin.com/posts/lucamastella_ai-formazione-lavoro-activity-7532820889030041600-5uVx
- The Learnn Podcast on Spotify (the footer's podcast): 6 episodes visible, 2024-12-30 to 2026-04-21: weekly recaps numbered #238, #239, #242 (4 to 14 minutes), a 54-minute episode "Nel 2025 cambiamo tutto su Learnn! Ecco le novità" (2025-01-08), then one interview, "Gestire la crescita di una startup da $3B - Davide Grieco (Clay)" (2026-04-21, 37 min 44 sec) · said · https://open.spotify.com/show/2Y9MLzd4itd9lyj8BVbKfR

### Three angles inside each group (as they recur in the titles above)
1. How-to: (a) a method for one task, numbers first ("partendo dai dati"); (b) a tool compared ("Tool AI copywriting", "Alternative ChatGPT"); (c) the order of courses to take ("quali scegliere e in che ordine") · observed · https://learnn.com/blog
2. AI at work: (a) a tool or agent used by a named practitioner (Claude Code, MCP, Skills, Claude Design); (b) the company's adoption plan (90 days, who to train first, how to measure); (c) the legal frame ("AI Act aziende: cosa cambia dal 23 ottobre (guida 2026)", "decreto legislativo 179/2026") · observed · https://learnn.com/blog/formazione-ai-team , https://learnn.com/blog/ai-act-aziende
3. Choose and trust: (a) Learnn against Udemy, LinkedIn Learning, Coursera, MasterClass, YouTube; (b) the founder's own story with revenue and no investors; (c) growth stories of named companies (WeRoad, Lexroom, Clay, Intercom) · observed · https://learnn.com/blog/udemy-vs-learnn , https://lucamastella.substack.com/

### Who publishes, and as what (the observable half of the Founder viewpoints)
- Luca Mastella posts as himself, in the first person, on LinkedIn and on his own Substack, about AI agents and Claude in his own projects, the product, how the company works, and growth playbooks of named companies; he also teaches on Learnn ("Corso Agenti AI per Contenuti", an AI Workflow course) and has his own podcast, "Luca Mastella Podcast" ("Condivido quello che testo ogni giorno su temi come growth, marketing e digital"). Titles: "Founder & CEO @ Learnn | Ex Rocket Internet | Ex Gameloft" in the LinkedIn headline as indexed by search (76K followers), "Founder & Growth @ Learnn" in the profile record read at the scraper, role "Founder & Head of Growth" since 2020-06 with "Learnn è totalmente bootstrap e siamo cresciuti da 0 a 280.000+ utenti e 800 aziende" · said · https://it.linkedin.com/in/lucamastella/en , https://learnn.com/corso/agenti-ai-contenuti , https://open.spotify.com/show/6dU19PIqTRn12AddJTxpSm
- The experts speak under their own name and employer, on the course cards and on `/`: Elena Verna "Growth Advisor di Lovable e Dropbox, ex Notion, Miro e Calendly"; Daniele Francescon "Co-founder Serenis, ex Co-founder NeN e Project Leader a BCG"; Filippo Greco "GTM Engineer e AI Solutions Manager a Yellow Tech"; Giada Franceschini "AI Solutions Architect e Co-founder a Boosha AI"; Gianluca Belloni "Performance Marketing a Serenis, ex Bending Spoons"; Mario Crea "Head of Content a Philip Morris Japan, ex Similarweb"; Alberto De Crescenzo "Brand Manager a Kimberly-Clark"; plus Marta Vannelli, Antonio Civita, Simone Dassereto, Giulia Gasperini, Marco Simone, Lazar Jovanovic · said · https://learnn.com/ , https://learnn.com/formazione-ai
- The blog's articles are signed "Team Learnn" (JSON-LD author `https://learnn.com/#/schema/person/team-learnn`) with the line "Ultimo aggiornamento: 27 ottobre 2026 · A cura del Team Learnn. Fonte: corso AI Adoption di Filippo Greco su Learnn."; no article read is signed by a named person · said · https://learnn.com/blog/formazione-ai-team , https://learnn.com/blog/udemy-vs-learnn
- Roles the company's own record names, from the company evidence file: Founder and CEO, COO and CTO, Front-end Developer, Senior Software Engineer, Back-end Developer, Influencer & Customer Lead, Video & Content Lead; and "Mirko, il responsabile B2B di Learnn" on the demo form of `/aziende` · observed · https://learnn.com/aziende , 05-projects/complete-your-brain/01-research/2026-12-01-learnn-company.md
- Whether the company's LinkedIn school page writes or only reshares: not read.

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

The three angles per group are above. Angles that recur as sections of the company page `/aziende`: the cost of training nobody uses ("Compri formazione che nessuno usa. E lo scopri tardi."); the cost of an in-house AI academy ("tra €80.000 e €280.000"); the adoption system in five parts (assessment, assigned paths, ROI dashboard, usage alerts, onboarding call); the interprofessional funds ("€45-60k Potrebbero essere già accantonati per la tua formazione") · said · https://learnn.com/aziende

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

### What each surface asks the reader to do at the end
- `/` hero: "Inizia gratis" and "Forma il tuo team", under it "Account gratuito · Nessuna carta richiesta"; bottom of page "Inizia il percorso gratis" and "Scopri come funziona"; header "Prova gratis" and "Login" · said · https://learnn.com/
- `/aziende`: "Prenota una demo" and "Calcola il prezzo"; plan cards "Attiva il Team per 3 persone" (self-checkout) and "Parla con noi" (Business); Enterprise "Pianifica una demo o richiedi un progetto personalizzato"; the form: "Lascia i tuoi contatti e Mirko, il responsabile B2B di Learnn, ti scrive con il link per prenotare la demo. 30 minuti per capire se Learnn è il sistema giusto per il tuo team." with the button "Accedi alla demo →" and "Mirko ti scrive entro 24 ore con il link per prenotare la demo" · said · https://learnn.com/aziende
- `/prezzo`: "Inizia gratis" (Free), "Inizia PRO + AI", "Ottieni promo" (Cyber Week), and "14 giorni per provarlo. Disdici con un click se non fa per te." · said · https://learnn.com/prezzo
- `/formazione-ai`: "Inizia su Learnn" and "Forma il tuo team in AI", with "14 giorni di garanzia · Disdici quando vuoi · 280K+ professionisti già iscritti" · said · https://learnn.com/formazione-ai
- Blog article, at the bottom: a block "Il prossimo passo" with a Trustpilot line ("Learnn ha 4,7 su 5 su Trustpilot, con 644 recensioni") and a link "Learnn per Aziende" on the company-training article, "account gratuito" and "Inizia gratis" on the comparison article, "Provalo gratis" and "Learnn AI" on the AI Act article; then "Domande frequenti" and "Corsi correlati" · said · https://learnn.com/blog/formazione-ai-team , https://learnn.com/blog/udemy-vs-learnn , https://learnn.com/blog/ai-act-aziende
- Founder LinkedIn post: a postscript selling the free week: "PS: dal 5 al 12 maggio facciamo la Claude Week a Learnn. 7 giorni di formazione gratuita con 4 live, pillole quotidiane e 15+ skill scaricabili." · said · https://it.linkedin.com/posts/lucamastella_ai-claude-startup-activity-7453351674871431170-ti8X
- Founder Substack, subtitle of "Claude Opus 4.7 + Claude Design: la guida pratica per usarli nel tuo lavoro" (2026-04-22): "PS: abbiamo lanciato la Claude Week - 7 giorni di formazione gratuita" · said · https://lucamastella.substack.com/api/v1/archive?sort=new&limit=20
- Podcast interview, last line of the description: "Trasforma la tua carriera e business su https://learnn.com" · said · https://open.spotify.com/show/2Y9MLzd4itd9lyj8BVbKfR
- One action, many verbs, for individuals (free sign-up): "Inizia gratis", "Prova gratis", "Provalo gratis", "Inizia il percorso gratis", "Genera il tuo percorso" ("Dicci cosa vuoi imparare. Te lo costruiamo su misura in 30 secondi.") · observed · https://learnn.com/ , https://learnn.com/prezzo
- For companies the action is a demo under two verbs, "Prenota una demo" and "Accedi alla demo", beside "Calcola il prezzo"; self-checkout and demo are offered side by side on one page · observed · https://learnn.com/aziende

### What is given away
- The Free plan: "Crea gratis il tuo percorso su misura", "Alcune lezioni di ogni corso, gratis", a shareable profile, a basic Learnn AI and agents, "Nessuna carta di credito richiesta" · said · https://learnn.com/prezzo
- A free personalised path generated by Learnn AI "in 30 secondi" (the lead magnet of `/`, `/prezzo` and the header menu) · said · https://learnn.com/
- The Claude Week: "7 giorni di formazione gratuita con 4 live, pillole quotidiane e 15+ skill scaricabili"; "28.597 professionisti iscritti alla Claude Week" on the last day, per the founder's post · said · https://it.linkedin.com/posts/lucamastella_ai-claude-learnn-activity-7457078265762025473-PxMK
- The refund: "Sul primo acquisto hai 14 giorni dalla data di pagamento per chiedere il rimborso" · said · https://learnn.com/
- For companies, a 30-minute demo and a summary document ("ROI atteso applicato al vostro team, dimostrazione delle feature aziendali, prezzo e modello di pagamento, FAQ tecniche per IT e legale") · said · https://learnn.com/aziende
- Free reading: the blog and the comparison articles without sign-up; the founder's Substack posts are marked for subscribers only · observed · https://learnn.com/blog , https://lucamastella.substack.com/api/v1/archive?sort=new&limit=20

### The rhythm
- Blog: 246 `/blog/` URLs in the sitemap (5,749 URLs in all). The sitemap `lastmod` values cluster on build dates (2026-07: 73, 2026-09: 30, 2026-10: 14, 2026-11: 105, 2026-12: 5, 19 without a date), so they are not publication dates. Dates read in the pages' JSON-LD: the story post published 2023-07-19, modified 2026-07-20; the AI Act article published 2026-08-11, modified 2026-11-26; the company AI-training article published 2026-10-27, modified 2026-11-26. The Udemy comparison prints "Ultimo aggiornamento: 24 settembre 2026". Articles are kept alive and re-dated with an "Ultimo aggiornamento" line · observed · https://learnn.com/sitemap.xml and the three article pages
- Founder's Substack, 20 posts from 2025-07-22 to 2026-10-29: five posts between 2025-07-22 and 2025-08-01, then 1 to 3 a month, with gaps (2025-11-20 to 2025-12-23; 2026-06-18 to 2026-10-29, 19 weeks); a run of company analyses: Lexroom 2026-03-31, Clay interview 2026-04-21, WeRoad 2026-06-01, Intercom 2026-06-18 · observed · https://lucamastella.substack.com/api/v1/archive?sort=new&limit=20
- Learnn Podcast: weekly recaps numbered #238 (2024-12-30), #239 (2025-01-07), #242 (2025-01-27), then one interview on 2026-04-21: a series that stopped, then a one-off · observed · https://open.spotify.com/show/2Y9MLzd4itd9lyj8BVbKfR
- The founder's own show, a different feed: "Luca Mastella Podcast", and guest spots on third-party shows (Made IT episodes #137 and "Startup da 1 MILIARDO senza team", 2025-06-30, 38 min) · reported · https://open.spotify.com/show/6dU19PIqTRn12AddJTxpSm , https://open.spotify.com/episode/1WXE8Q8fMEjnDwmUZZNGLg
- YouTube: the channel page returned only a signed-out 401 shell (see Sources). Search snippets list as popular videos "Come aprire un negozio online su TikTok Shop", "Come crescere su LinkedIn in organico", "Come creare un Piano Editoriale Social in un'ora", and on the live tab "Learnn: Vision 2026 and New AI Agents", "Q&A e analisi progetti", "Presente e futuro dell'apprendimento" · reported · https://www.youtube.com/c/learnn , https://www.youtube.com/c/Learnn/streams
- Newsletter: the company's collaboration page names "Interviste YouTube, articoli Substack e newsletter Learnn" as sponsorable channels (company evidence file, https://learnn.com/collabora); a Facebook post of the company invites to a pre-Black Friday waiting list ("il 9 novembre ricevi per email una promo riservata"). No newsletter sign-up page or name was found on the site or in the footer · said · https://www.facebook.com/justlearnnit/videos/entra-nella-lista-dattesa/1827822498419959/

## Repeats and differences between surfaces

- Same block, word for word on `/`, `/aziende`, `/prezzo`, `/formazione-ai` and `/blog`: the footer ("La più grande Digital Academy in Italia." and the HolonIQ line), the top menu (Categorie, Esplora, Scopri Learnn, Altro), the testimonial "Una grande opportunità di crescita personale e professionale. Lo dico da direttore di quattro aziende. Bravi ragazzi." and the box "Genera il tuo percorso / Dicci cosa vuoi imparare. Te lo costruiamo su misura in 30 secondi." · observed · the five pages
- The stats row "280K professionisti", "1.000+ aziende clienti", Trustpilot appears in the same order on `/`, `/aziende` and `/formazione-ai`; `/formazione-ai` adds "25K Paganti attivi" · observed · same pages
- One paid product under several names: "PRO + AI · 1 anno" (plan card), "Learnn PRO" (`/aziende`), "Piano annuale" (toggle); the company plan as "Team" (card), "Learnn TEAM" and "piano TEAM" (FAQ), "Learnn Team" (comparison table) · observed · https://learnn.com/aziende , https://learnn.com/prezzo
- The founder's title in two wordings, "Founder & CEO" and "Founder & Head of Growth" · see Conflicts.

## Conflicts
- Price per month on the home page: "Formati con i top esperti a soli 16€ al mese" (hero text) against "a soli 13€ al mese" (meta description and og:description) · https://learnn.com/ (raw HTML and Firecrawl metadata, 2026-12-01)
- Trustpilot rating: "4.6" (`/aziende` stats row) against "4.7" (`/`, `/formazione-ai`, `/prezzo`, and "4,7 su 5 ... con 644 recensioni" in the blog) · https://learnn.com/aziende against https://learnn.com/
- Satisfaction of company clients on `/aziende`: "85% delle aziende clienti dichiara un livello di soddisfazione tra 4 e 5 su 5 dopo i primi 6 mesi" (source line "Survey Learnn Team, 2025") against "88% delle aziende clienti dà un voto di 4 o 5 su 5 a Learnn Team dopo i primi mesi di utilizzo" · https://learnn.com/aziende (same page)
- Number of client companies: "1.000 aziende" (`/aziende`, `/`) against "1.200+ aziende" (`/prezzo`) against "800 aziende" (the founder's profile record) · https://learnn.com/aziende , https://learnn.com/prezzo , https://it.linkedin.com/in/lucamastella/en
- Paths: "30+ percorsi" (`/aziende`) against "50+ percorsi" (`/`, `/prezzo`) · https://learnn.com/aziende against https://learnn.com/prezzo
- Founder's title: "Founder & CEO" (`/formazione-ai` course list, LinkedIn headline as indexed by search) against "Founder & Growth" (headline of the profile record) and "Founder & Head of Growth" (role since 2020-06) · https://learnn.com/formazione-ai against https://it.linkedin.com/in/lucamastella/en
- A robots tag: Firecrawl reports `"robots":"noindex"` on `/` and `/aziende`; the raw HTML of both has no robots meta tag and the response headers of `/` carry no `x-robots-tag` (`curl -I`) · https://learnn.com/ (raw HTML and headers, 2026-12-01)
- Brand primary colour: Firecrawl `#8C52FF` (on `/`) against Firecrawl `#FFC93C` (on `/aziende`) against the file's accent token `#7945e3`; `#8c52ff` is in the CSS 4 times, only in the Cyber Week promo bar · see Colours.
- The employer of one teacher: "Filippo Greco Forward Deploy Engineer a fonio.ai" (course card on `/`) against "Filippo Greco, GTM Engineer · Yellow Tech" (`/formazione-ai`, and `/` further up) · https://learnn.com/ against https://learnn.com/formazione-ai
- One first name, two roles: "Mirko, il responsabile B2B di Learnn" (`/aziende`) against "Mirko Pira Back-end Developer" (team page quoted in the company evidence file); same person not confirmed · https://learnn.com/aziende , 05-projects/complete-your-brain/01-research/2026-12-01-learnn-company.md

## Not found
- Ad copy from the Meta and LinkedIn libraries (the narrative evidence file did not exist)
- The posts of the company LinkedIn school page (the scraper refuses it; only two indexed taglines read), and so whether it writes or only reshares
- A dated YouTube video list (the channel page returned a signed-out shell; titles above are search snippets)
- A Learnn newsletter sign-up page, its name and cadence
- A press kit, brand site, Pantone reference or palette names printed by the company
- A favicon link in the raw head of `/`

## Outside the checklist
- Trustpilot quote inside an article: "Simone, che usa Learnn con il suo team, ha scritto: «Usiamo Learnn internamente in agenzia ormai da anni e il team ne è sempre stato molto soddisfatto.»" · said · https://learnn.com/blog/formazione-ai-team · audience
- The AI Act article says "AI Act aziende: cosa cambia dal 23 ottobre (guida 2026)" and cites "decreto legislativo 179/2026": a date and an act to read at the official source, beside the AI Omnibus dates of the run's inputs · said · https://learnn.com/blog/ai-act-aziende · narrative
- The Business plan lists "Fattura adatta ai fondi interprofessionali" and "Registro della formazione per l'AI Act" · said · https://learnn.com/aziende · company (offer)
- Learnn MCP: "Le risposte arrivano dentro Claude e ChatGPT", "12.000+ lezioni" searched by the assistant · said · https://learnn.com/ · company (product)
- Partner perks on `/`: Nibol, Codemotion, 24bottles, WeRoad ("100€ di sconto"), Iubenda, Airalo, Not Just Analytics, Qonto, ActiveCampaign, Yome, Lovable ("300 crediti"), Flask, Avarcard, Fluum, TextYess, JetHR ("2 mesi gratis") · said · https://learnn.com/ · company
- Welfare programmes: "Learnn aderisce ai programmi Eudaimon, Edenred, Randstad, Jointly e DoubleYou" · said · https://learnn.com/prezzo · audience (channel)
- Cost table of the in-house alternative on `/aziende`: LMS "€30 to 80k", content "€50 to 200k", refresh "€5 to 20k" (the page prints a dash between the figures), sources named Appvizer, RaccoonGang, UMU · said · https://learnn.com/aziende · competitors

### The 40
- Yellow Tech · Filippo Greco, "GTM Engineer e AI Solutions Manager a Yellow Tech", teacher · https://learnn.com/
- Serenis · Daniele Francescon "Co-founder Serenis" and Gianluca Belloni "Performance Marketing a Serenis, ex Bending Spoons", teachers; Serenis named among the CEOs in "7 regole per scalare usate dai CEO di WeRoad, Jet HR, Will e Serenis" (founder's Substack, 2026-01-25) · https://learnn.com/ , https://lucamastella.substack.com/api/v1/archive?sort=new&limit=20
- Bending Spoons · Gianluca Belloni "ex Bending Spoons"; "Esperti da Shopify, Canva, Bending Spoons" in the comparison table of `/aziende` · https://learnn.com/aziende
- Satispay · "Insegnano professionisti di Lovable, Shopify, Satispay e molte altre" (hero of `/prezzo`) and "Satispay" in the Udemy comparison article · https://learnn.com/prezzo , https://learnn.com/blog/udemy-vs-learnn
- WeRoad · partner perk "WeRoad 100€ di sconto"; Substack post "Come cresce WeRoad: da un foglio Word a 130 milioni di fatturato e investimento Airbnb" (2026-06-01) · https://learnn.com/ , https://lucamastella.substack.com/api/v1/archive?sort=new&limit=20
- Jet HR · partner perk "JetHR 2 mesi gratis"; named in the Substack post of 2026-01-25 · https://learnn.com/
- Will Media · "Will" named in the same Substack post (spelling "Will"; not confirmed as Will Media) · https://lucamastella.substack.com/api/v1/archive?sort=new&limit=20
- Lexroom · Substack post "Da 0 a €12 milioni ARR in 20 mesi: il playbook completo di Lexroom" (2026-03-31) · https://lucamastella.substack.com/api/v1/archive?sort=new&limit=20
- TextYess · partner perk · https://learnn.com/
- Not seen on the surfaces read in this run: Datapizza, Talent Garden, Fiscozen, Casavo and the other names of the list.
- Seen, not on the list: Clay (podcast guest Davide Grieco, Head of Growth, 2026-04-21), Lovable and Elena Verna (teacher), Boosha AI (Giada Franceschini, co-founder), fonio.ai, Kimberly-Clark, Philip Morris Japan, Gasp! Design, Marketing Espresso, KIDEA, AmagisTech.

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://learnn.com/ | curl | 883,117 | yes |
| https://learnn.com/aziende | curl | 348,178 | yes |
| https://learnn.com/prezzo | curl | 311,473 | yes |
| https://learnn.com/formazione-ai | curl | 782,493 | yes |
| https://learnn.com/blog | curl | 207,670 | yes |
| https://learnn.com/blog/come-lanciare-un-progetto-da-zero-learnn | curl | 336,120 | yes |
| https://learnn.com/blog/formazione-ai-team | curl | 257,087 | yes |
| https://learnn.com/blog/ai-act-aziende | curl | 294,924 | yes |
| https://learnn.com/blog/udemy-vs-learnn | curl | not counted | yes |
| https://learnn.com/sitemap.xml | curl | not counted | yes |
| 10 files `https://learnn.com/_next/static/chunks/*.css` (largest 0pmqy8j1g94io.css, 90,966) | curl | 266 to 90,966 each | yes |
| https://learnn.com/assets/logo.png | curl | PNG 500 x 122 | yes |
| https://lucamastella.substack.com/api/v1/archive?sort=new&limit=20 | curl (JSON) | not counted | yes |
| https://learnn.com/ | Firecrawl scrape, branding | JSON | yes |
| https://learnn.com/aziende | Firecrawl scrape, branding | JSON | yes |
| https://it.linkedin.com/in/lucamastella/en | Firecrawl scrape (profile record) | about 7,500 | yes; only business facts read |
| https://open.spotify.com/show/2Y9MLzd4itd9lyj8BVbKfR | Firecrawl scrape | about 14,000 | yes, 6 episodes |
| https://it.linkedin.com/school/learnn-srl/ | Firecrawl scrape | 0 | no: "Firecrawl can't scrape this site because it is currently not supported" |
| https://www.youtube.com/channel/UCx7TKRx5pbrtNxXVVRtcVZQ/videos | Firecrawl scrape | about 3,000 | no: a 401 error shell with the channel metadata only |
| Searches: founder's posts (2), LinkedIn school page, podcast, YouTube, newsletter | Firecrawl search, 6 queries | excerpts | excerpts only |

Calls: Firecrawl scrape 6 of 8, Firecrawl search 6 of 8, curl about 31 of 30 (ten are the stylesheet chunks; one over), press-kit downloads 0 of 6.
