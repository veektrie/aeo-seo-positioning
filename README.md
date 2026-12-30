# AEO and SEO Positioning: the Strata document system

By Victory Adugbo, Strata (aeostrata.com). This repository is the individual public document for the AEO and SEO positioning skill. The companion `SKILL.md` in this repository is the reusable skill version of the same system.

Version 1.0. 30 December 2026. Owner: Victory Adugbo. Review every 90 days, and immediately when Google, OpenAI, Anthropic or Perplexity changes crawler or AI search guidance.

This document is the free resource. It is ungated, needs no email, and triggers no follow-up sequence. The guide is free. A GTM Teardown is scoped after a fit check. It tells a founder, marketer or engineer exactly which documents to publish, what each one must cover, how to write it, and how to structure it semantically so search engines and large language models can retrieve, understand and cite it accurately.

One disclaimer up front: nobody can guarantee a ranking, an AI Overview placement, or a citation inside ChatGPT, Claude or Perplexity. Anybody selling that guarantee is selling certainty the platforms themselves do not offer. What we can do is remove every avoidable reason to be missed, misunderstood or distrusted.

## 1. The position we take

AEO means answer engine optimisation. GEO means generative engine optimisation. SEO means search engine optimisation. The labels change faster than the underlying work.

Our position is simple:

1. For Google, AEO and GEO are still SEO. Google says its generative AI features are rooted in core Search ranking and quality systems, using retrieval augmented generation and query fan-out. A page must be indexed and eligible to appear with a snippet before it can support an AI Overview or AI Mode answer.
2. For ChatGPT, Claude and Perplexity, the necessary condition is crawler access plus indexable, accurate, clearly structured content. Allow the search crawler. Decide training access separately. Do not confuse the two decisions.
3. The content that earns retrieval is non-commodity content: original evidence, first-hand experience, a named expert, clear sourcing, current dates and a point of view a model cannot produce from common knowledge alone.
4. Structured data, semantic HTML and entity clarity help machines parse and disambiguate. They do not create trust where no proof exists.
5. llms.txt is a low-cost convention for agents and documentation. Google states Search does not use it. OpenAI, Anthropic and Perplexity crawler documents do not present it as a citation lever. Publish it if you will maintain it. Never sell it as the reason you will be cited.
6. We measure what platforms report. We do not promise placement inside answers.

That honesty is the positioning. Strata is a GTM engineering practice. We build signal-based outbound systems for B2B SaaS, fintech and payments teams: ICP and TAM, buying signals, Clay and Apollo enrichment, Smartlead and Instantly sending infrastructure, HubSpot RevOps, and the feedback loop from replies to targeting. AEO and SEO are supporting proof inside that system. They are not a separate software product, not an autonomous content engine, and not a promise of pipeline on their own.

Our proof, stated exactly as it stood on 30 December 2026: 10 named public independent teardowns from public material, 65 private teardowns counted by sector with nine redacted reads open, eight published GTM articles, and five public proof repositories with 368 tests using labelled dummy data. Where a total is not defined by the ledger, quote the ledger, not an invented sum. Strata publishes one Diagnostic price on the website. Every other offering is scoped after a fit check. Prices live on the website pricing page, not in bot copy.

## 2. How retrieval actually works

Think in four gates. A page that fails gate one never reaches gate four.

Gate 1, access. The crawler can fetch the page. Robots rules allow it, the firewall does not challenge it, the page returns HTTP 200, and the main content is present without a login.

Gate 2, index and eligibility. The page is canonical, indexable, snippet eligible, internally linked and listed in the sitemap. The site is included in Search generative AI features in Search Console. Preview controls such as nosnippet and max-snippet are set deliberately, because Google states they can prevent content being used as a direct input for AI Overviews and AI Mode.

Gate 3, understanding. The title, headings, entity names, dates, author and structured data agree with the visible text. The page answers one clear question or covers one clear topic cluster. Related pages link with descriptive anchor text.

Gate 4, selection and citation. The retrieval system judges relevance, quality, freshness and corroboration against competing sources. Original evidence and a unique point of view matter here. So does being the primary source for your own facts: your pricing, your method, your results, your definitions.

Most AEO advice starts at gate four with formatting tricks. We start at gate one and earn gate four.

## 3. The document inventory

Publish these documents. Each row names the owner and cadence. Detail for every item follows in section 4.

| # | Document | Primary audience | Owner | Cadence |
|---|---|---|---|---|
| 1 | Homepage entity statement | Humans, Google, AI crawlers | Founder | On positioning change |
| 2 | About and entity page | Humans, entity systems | Founder | Quarterly |
| 3 | Author and expert profiles | Humans, E-E-A-T checks | Author | Quarterly |
| 4 | Service and offering pages | Buyers, retrieval systems | Founder | On offer change |
| 5 | Method or how it works page | Buyers, comparison queries | Founder | Quarterly |
| 6 | Proof index: teardowns, repos, articles | Buyers, citation checks | Operator | Every 3 days for counts |
| 7 | Named teardown pages | Founders in that market | Operator | Per teardown |
| 8 | Redacted private teardown reads | Founders, sector queries | Operator | Per release |
| 9 | Articles and research notes | Practitioners, AI answers | Author | Weekly to monthly |
| 10 | Glossary and definition pages | Definition queries | Operator | Monthly |
| 11 | Comparison and alternatives pages | Evaluation queries | Founder | Quarterly |
| 12 | FAQ page and page-level FAQs | Direct questions | Operator | Monthly |
| 13 | Pricing and engagement page | Buyers, price queries | Founder | On price change |
| 14 | Contact and intake page | Buyers | Operator | Quarterly |
| 15 | Terms, privacy and policies | Trust checks | Founder | On legal change |
| 16 | robots.txt | Crawlers | Engineer | On access decision |
| 17 | sitemap.xml and sitemap index | Search engines | Engineer | Automatic on publish |
| 18 | llms.txt | Agents, documentation tools | Operator | Monthly |
| 19 | llms-full.txt, optional | Agents needing full text | Operator | Monthly, only if maintained |
| 20 | Markdown versions of key pages, optional | Agents | Engineer | Automatic on publish |
| 21 | Schema JSON-LD per page type | Search engines, entity systems | Engineer | On template change |
| 22 | Metadata: title, description, canonical, Open Graph | Search and social surfaces | Operator | Per page |
| 23 | Image and video assets with alt text and transcripts | Humans, media search | Operator | Per asset |
| 24 | Internal linking map | Crawlers, readers | Operator | Monthly |
| 25 | IndexNow key file and ping log | Bing and participating engines | Engineer | Automatic on publish |
| 26 | Measurement log: Search Console, referrals, citations | Internal | Operator | Weekly |

## 4. What each document must cover

### 4.1 Homepage entity statement

Purpose: one page that states who you are, who you serve, what you do and what proof exists, in language a retrieval system can quote without distortion.

Cover: legal or trading name, one-sentence definition, market served, core system or offer, entry point, proof figures with dates, primary call to action, links to About, Services, Proof and Articles.

Writing style: definition first. "Strata is a GTM engineering practice. We build signal-based outbound systems for B2B SaaS, fintech and payments teams." Then the mechanism: target, enrich, send, record, learn. Then proof. Then the call to action. No slogan without a definition under it. No claim without a number, a date or a link.

Semantic structure: one H1 carrying the outcome, H2 sections for who it is for, how it works, proof and next step. Organization schema matching visible text. Canonical URL. Descriptive title and meta description.

Do not: rotate three different definitions across homepage, llms.txt and social bios. Pick one entity sentence and reuse it verbatim everywhere. Consistency is what lets a model repeat you correctly.

### 4.2 About and entity page

Purpose: disambiguation. This page answers "who is this company, who runs it, where is it based, what does it not do."

Cover: founding context, sole principal or team stated honestly, managing entity where relevant, location and markets served, positioning boundaries, official profiles, contact route, press or speaking proof where real.

Writing style: factual, third person or first person consistently. Name the person. Name the real principal and role. Do not invent a team, credentials or headcount.

Semantic structure: AboutPage schema, Organization schema with name, url, logo and sameAs links to real official profiles only. Address markup only where a real public address exists.

Do not: stack sameAs links to profiles you do not control, create a Wikidata entry to manufacture entity status, or claim a knowledge panel is coming. Google says panels are automatic and depend on enough information across the open web.

### 4.3 Author and expert profiles

Purpose: E-E-A-T evidence. Experience, expertise, authoritativeness and trustworthiness, with trust first. Google is explicit that E-E-A-T is not a specific ranking factor and there is no E-E-A-T score. The profile labels proof that already exists.

Cover: real name, role, verifiable credentials, first-hand work, published articles, speaking engagements with dates, official profiles, contact route.

Writing style: specific over impressive. "Top 4% of 3,392 GTM engineers assessed, #137 overall, Grade A" beats "world-class GTM expert." Dates on every claim.

Semantic structure: ProfilePage and Person schema matching visible text, bylines on every article linking to the profile.

Do not: fabricate authors, credentials, headshots or review badges. Google treats deceptive authorship as a low-quality signal.

### 4.4 Service and offering pages

Purpose: one page per offering, answering what it is, who it fits, what happens, what it costs or how pricing works, and what happens next.

Cover for Strata: GTM Teardown as entry point, GTM Architecture Plan, Diagnostic, Build, and Fractional GTM Engineering. Each page states fit and non-fit. Pre-product teams, teams with no sales capacity, and buyers wanting guaranteed meetings are not a fit, and saying so improves retrieval accuracy as much as conversion.

Writing style: buyer language first, mechanism second, proof third, boundary fourth, call to action last. Price exactly as published. Scoped where scoped. Never publish an internal price the website does not carry.

Semantic structure: Service schema where it matches visible content, Offer only where price and availability on the page match the markup, FAQ section for real buyer questions, breadcrumb trail.

Do not: create a page for every keyword variation of the same offer. Google warns that mass fan-out pages built to manipulate generative answers can violate scaled content abuse policy.

### 4.5 Method page

Purpose: the page a model cites when asked how you work. Name the system, the stages, the inputs, the outputs and the handover.

Cover: target, enrich, send, record, learn. Tools named honestly: Clay, Apollo, LinkedIn Sales Navigator, Smartlead, Instantly, HubSpot, n8n, Zapier, REST APIs, Python, JavaScript, GA4 and Microsoft Clarity. Client ownership: data, domains, mailboxes, sequencer and CRM accounts stay with the client, documented for handover. You keep the keys.

Writing style: operational rules, not adjectives. Each stage gets an input, an action, an output and a failure mode. That structure is quotable because it is checkable.

### 4.6 Proof index

Purpose: one canonical ledger for every proof figure used anywhere else. Homepage, llms.txt, bot copy and captions pull from this page, never from memory.

Cover: named teardowns with links, private count by sector, redacted reads open, articles published, public repositories and test counts, ranking proof with source and date, last updated date.

Writing style: ledger style. Figure, definition, date, link. If the headline figure and the ledger differ, flag the difference on the page owner checklist before publishing either.

Cadence: Strata updates teardown figures every three days. Private figures count sector rows only, with no company names. Named publication needs public material only, labelled independent, or client consent.

### 4.7 Named teardown pages

Purpose: show the diagnostic method on a real company from public material.

Cover: company, sector, date, bottleneck in one sentence, evidence with sources, counter-reading, first move, what would change the diagnosis. Label independent clearly. A teardown is not a paid engagement, not client work and not advice the company commissioned.

Writing style: one bottleneck, evidence labelled verified, self-reported, supplied, arithmetic or hypothesis. Honest numbers only. Dummy figures labelled dummy.

### 4.8 Redacted private teardown reads

Purpose: publish the method and sector pattern without naming the company.

Cover: sector, company stage in ranges, bottleneck, evidence pattern, first move. Remove name, logo and identifying metrics. Check the page cannot be reverse-searched to one company through a unique figure. Redacted private detail pages are noindex and excluded from the sitemap. Sector summary rows on the proof index are indexable.

### 4.9 Articles and research notes

Purpose: the non-commodity content layer. This is where original evidence lives.

Cover: one premise, one worked example, sparse evidence, concrete operational rules, one grounded takeaway. Author byline, publication date, update date only when the content genuinely changed, sources linked inline.

Writing style: Victory voice. First person, premise first, short to medium sentences, contractions, one disclaimer up front where a claim needs it, no sign-off block, no em dashes anywhere. Numbering restarts at 1 per thought. Tables are fine on the website. For LinkedIn republication, convert tables to numbered or bullet rows preserving every cell, because LinkedIn breaks tables.

Semantic structure: Article or BlogPosting schema, descriptive H2 and H3 headings that match the questions readers ask, internal links to the relevant service, glossary and proof pages.

Do not: rewrite commodity content a model could generate, chase every long-tail phrasing, or change dates to appear fresh.

### 4.10 Glossary and definition pages

Purpose: own the definitions in your market. Signal-based outbound, buying signal, ICP, TAM, enrichment waterfall, deliverability, teardown, AEO, GEO.

Cover per term: one-sentence definition first, then how it works, then an example, then what it is not, then links to the service and article that use it.

Writing style: definition in the first 40 words, plain language, no circular definitions. A model quoting your definition should not need the rest of the page.

Semantic structure: DefinedTerm schema is optional clarity markup, not a ranking lever. One term per page only where search demand or internal linking justifies it. A single glossary page with anchored terms is acceptable and often better maintained.

### 4.11 Comparison and alternatives pages

Purpose: answer evaluation queries honestly. Signal-based outbound versus volume outbound. Build in-house versus fractional GTM engineering. Clay versus Apollo for enrichment, where you have real operating experience.

Cover: criteria table, where each option wins, where it loses, cost structure, switching cost, recommendation by situation.

Writing style: concede the other side's real strengths. Comparison pages that read as rigged get distrusted by readers and models alike.

Do not: invent competitor pricing, features or results. Date every competitor fact and link the source.

### 4.12 FAQ

Purpose: direct answers to real buyer questions, on the FAQ page and inside service pages.

Cover: fit, pricing logic, timeline honesty, ownership, data handling, what happens after a teardown, what you do not guarantee.

Writing style: question as a buyer would ask it, answer in the first sentence, detail after. Two to five sentences per answer. FAQ schema only where the questions and answers are visible on the page, word for word in substance.

Do not: write FAQ schema for invisible content, or generate fifty fan-out questions nobody asked.

### 4.13 Pricing and engagement page

Purpose: be the primary source for your own commercial facts.

Cover: published prices, scoped items and how scoping works, engagement stages, payment structure at the level you publish publicly, what is never promised.

For Strata: the Diagnostic is the only offering with a published number, stated on the website. Teardown, Architecture Plan, Build and Fractional are scoped after a fit check. Do not quote any other price. That sentence belongs in llms.txt as well, because models repeat prices confidently and wrongly when sources conflict.

### 4.14 Contact and intake

Purpose: one clear route in, with qualification built in.

Cover: who should apply, company email requirement where it applies, what happens after submission, response expectations you can keep, alternative routes such as the Telegram bot.

Strata intake is seven questions, company email only, teardown first, no prices in the bot, no turnaround promise. The website form and bot must describe the same process.

### 4.15 Terms, privacy and policies

Purpose: trust and legal clarity. Current, detailed, collapsible where long, limiting exposure while selling well.

Cover: entity, services, payment, liability, data handling, cookies and analytics consent, contact for legal notices. Counsel review before client use. Policy pages are rarely cited by models, but stale or missing policies damage trust checks by humans.


### 4.16 robots.txt

Purpose: crawl access preferences by user-agent token. It is an IETF standard, RFC 9309. It controls crawling, not indexing and not ranking. A disallowed page can still be indexed from links. To keep a page out of Google, use noindex or access control.

The three decisions, per vendor: appear in search answers, allow user-triggered fetching, allow model training. Separate tokens, separate choices.

| Vendor | Search token, allow to appear | User fetch token | Training token, decide separately |
|---|---|---|---|
| Google | Googlebot | Not applicable. GoogleOther is a generic non-Search crawler, not a user fetcher | Google-Extended, a product token recorded during crawls, controlling non-Search training and grounding |
| OpenAI | OAI-SearchBot | ChatGPT-User | GPTBot |
| Anthropic | Claude-SearchBot | Claude-User | ClaudeBot |
| Perplexity | PerplexityBot | Perplexity-User | No training token documented. PerplexityBot is not used for foundation models per Perplexity |

Rules that prevent the common failures:

1. Blocking GPTBot does not remove you from ChatGPT search. OAI-SearchBot controls that.
2. Blocking Google-Extended does not remove you from AI Overviews or AI Mode. It controls training and grounding outside Search. The Search generative AI control in Search Console is the separate switch.
3. ChatGPT-User and Perplexity-User are user-initiated fetchers. Both vendors say robots rules may not apply. A disallow line is not a reliable block.
4. A specific user-agent group replaces the wildcard group for that crawler. A careless specific group silently drops your wildcard protections.
5. Robots rules do nothing if the CDN or firewall challenges the crawler. Allow the published IP ranges: OpenAI, Anthropic and Perplexity each publish JSON range files. Recheck them quarterly.
6. Never put private URLs in robots.txt expecting secrecy. The file is public.
7. Put the Sitemap line in robots.txt. Multiple sitemap lines are allowed.

Example policy for a business that wants AI search visibility and has made a deliberate training choice. Adapt the training lines to your decision, do not copy blindly:

```text
User-agent: Googlebot
Allow: /
Disallow: /admin/
Disallow: /private/

User-agent: OAI-SearchBot
Allow: /
Disallow: /admin/
Disallow: /private/

User-agent: Claude-SearchBot
Allow: /
Disallow: /admin/
Disallow: /private/

User-agent: Claude-User
Allow: /
Disallow: /admin/
Disallow: /private/

User-agent: PerplexityBot
Allow: /
Disallow: /admin/
Disallow: /private/

User-agent: *
Allow: /
Disallow: /admin/
Disallow: /private/

Sitemap: https://aeostrata.com/sitemap.xml
```

Warning: repeat every disallow inside every specific group. A specific group replaces the wildcard group, so a disallow left only in the wildcard does not protect those paths from named crawlers. Second warning: with a wildcard Allow, omitting GPTBot and ClaudeBot groups allows training crawls. Silence is permission here, not neutrality. To refuse training, add explicit groups: User-agent GPTBot, Disallow: / and User-agent ClaudeBot, Disallow: /, plus the Google-Extended decision. To allow training, record that decision with a date and owner. Anthropic also recognises a machine-readable no AI training preference signal based on the IETF aipref draft from 30 October 2026, rolling out over time, with explicit ClaudeBot rules taking priority. OpenAI also documents OAI-AdsBot for ad landing page validation, out of scope here. Disallowing OAI-SearchBot still permits navigational links in ChatGPT answers, and allowing both OAI-SearchBot and GPTBot may let one crawl serve both purposes.

Training tokens GPTBot, ClaudeBot and Google-Extended get their own groups after a recorded decision. Record which one you made and why.

### 4.17 sitemap.xml

Purpose: discovery hint listing canonical, indexable URLs. Submitting a sitemap does not guarantee crawling, indexing, ranking or citation.

Cover: every canonical page you want indexed, honest lastmod dates, sitemap index when you pass 50,000 URLs or 50 MB uncompressed. Absolute URLs, UTF-8.

Exclude: redirected, noindexed, duplicate, parameter and error URLs. A sitemap that lists junk teaches crawlers to distrust it.

Submit through Search Console and the robots.txt Sitemap line. Regenerate automatically on publish. Check Search Console coverage monthly.

### 4.18 llms.txt

Purpose: a curated Markdown map for agents, proposed by Jeremy Howard of Answer.AI on 3 September 2024. Current version read for this guide: v2.1, modified 28 November 2026. It is a community proposal, not an IETF or W3C standard.

Status, stated plainly: Google Search does not use llms.txt, including for AI Overviews. Google states Search does not use it. Any no-harm claim beyond that is inference, labelled as such. OpenAI, Anthropic and Perplexity crawler documentation does not mention it as a citation input. Its proven use is developer documentation and coding agents. For a business site it is a cheap, maintainable summary that some agents may read. That is the whole claim.

Format per v2.1: H1 with site name, the only required section. Blockquote summary with the key facts. Optional Base URL line. Optional detail paragraphs. H2 sections with Markdown link lists and short notes, linking to Markdown versions where available and canonical pages otherwise. Discovery through rel describedby. Subpath files cover pages under that path. The old Optional section convention was dropped in v2.1. Guides still teaching it are out of date.

What ours must cover: entity sentence verbatim from the homepage, who we serve, five offerings, the one published price and the do-not-quote rule, proof ledger figures with date, method stages, article index, teardown index, bot and contact routes, and explicit boundaries: teardowns are independent, no guaranteed meetings, no other prices.

Writing style: facts only, no marketing adjectives, every figure dated, every claim linked to the canonical page. If llms.txt and the website disagree, the website wins and llms.txt is wrong until fixed. Update monthly and on any positioning, price or proof change.

### 4.19 llms-full.txt, optional

Purpose: full text of key pages in one Markdown file for agents. It is a convention, not part of the v2.1 proposal.

Publish only if generated automatically from the same source as the website. A hand-maintained llms-full.txt goes stale and then actively misinforms. If you cannot automate it, skip it. A missing file costs nothing. A wrong file costs accuracy.

### 4.20 Markdown versions of key pages, optional

The llms.txt proposal recommends clean Markdown versions of important pages, discoverable through rel alternate type text/markdown. Same rule as llms-full.txt: generate from source or do not publish. Google does not need Markdown versions. Some agents prefer them.

### 4.21 Schema JSON-LD

Purpose: machine-readable labels for facts already visible on the page. JSON-LD is Google's recommended format. Structured data supports rich-result eligibility and entity clarity. It is not required for generative AI search and there is no special AEO schema.

Use, matched to visible content:

| Page | Schema types |
|---|---|
| Homepage, About | Organization, WebSite |
| Author profile | ProfilePage, Person |
| Article | Article or BlogPosting, BreadcrumbList |
| Service | Service, Offer only where price matches page |
| FAQ section | FAQPage, visible questions only |
| Glossary | DefinedTerm, optional |
| Teardown | Article, about the company analysed, labelled independent in visible text |
| Contact | ContactPage, Organization contactPoint where real |

Rules: required properties present, no invisible or misleading markup, no fake reviews, no impersonation, sameAs only to real official profiles, validate before deploy and after template changes. Eligibility is not a guarantee of display. Violations can cost rich-result eligibility.

Do not: add every schema type to every page so AI understands you. Irrelevant markup is a quality risk with no primary-source support.

### 4.22 Metadata

Per page: unique title with the topic and brand, meta description written as an answer summary, canonical URL pointing to the preferred version, Open Graph title, description and image for social surfaces, robots meta only where a deliberate noindex or preview decision exists.

Writing style: title states the topic plainly. Description states the answer or offer in one or two sentences with a concrete detail. No keyword stuffing, no duplicated descriptions across service pages.

Preview controls are AI visibility controls. nosnippet, data-nosnippet, max-snippet and noindex limit how content appears in AI formats. Set them deliberately and record why.

### 4.23 Images, video, alt text and transcripts

Purpose: media surfaces in search and generative answers, plus accessibility.

Cover: descriptive file names, alt text describing the image content and function, captions where the image carries evidence, transcripts for video and audio, poster frames, relevant high-quality media on key pages.

Writing style for alt text: describe what a reader who cannot see the image needs to know. "Diagram of the five-stage Strata system: target, enrich, send, record, learn" works. "SEO image 1" and keyword lists do not. Decorative images get empty alt text.

Do not: put essential text only inside an image. If the figure matters, the number also appears in body text where crawlers and models can read it.

### 4.24 Internal linking map

Purpose: discovery, hierarchy and topical relationships. A page with no internal links is a page you are hiding.

Rules: every indexable page reachable within three clicks of the homepage. Service pages link to method, proof, FAQ and intake. Articles link to the service they support, the glossary terms they use and one proof page. Teardowns link to the teardown index and the intake. Anchor text describes the destination. "Signal-based outbound method" beats "click here" every time.

Maintain a simple map: page, parent, children, target query or question, last reviewed date. Review monthly for orphans, broken links and cannibalising pages targeting the same question.

### 4.25 IndexNow

Purpose: notify participating engines that a URL changed. Participants in the registry checked 30 December 2026: Bing, Yandex, Seznam, Naver, Yep, Internet Archive and Amazonbot. Google is not a participant. IndexNow does not reach Google Search or AI Overviews.

Use: host the key file, ping on publish, update and delete, one endpoint is enough because submissions are shared, log responses. A 200 or 202 means receipt, not indexing. It complements the sitemap. It never replaces it.

Classification: proven, narrow and useful where Bing visibility matters. False if sold as a Google or general AI tactic.

### 4.26 Measurement log

Purpose: prove what changed. Weekly log with date, change made, pages affected, Search Console impressions and clicks, generative AI performance where Search Console reports it, referral traffic from ChatGPT, Claude and Perplexity, branded search volume, citation spot checks with the exact prompt and date.

Citation checks: fixed prompt set, same wording each month, record whether you are cited, linked, mentioned without a link, or absent, and which competitor was cited instead. One check is an anecdote. A dated series is evidence.

## 5. Semantic writing style: how every page is written

This is the style layer that makes content retrievable without writing for robots.

1. Definition first. The first paragraph answers what this is and who it is for. A reader, or a model, should be able to quote it alone.
2. One page, one job. One primary question or topic cluster per page. Related questions get sections or linked pages, not a diluted page trying to rank for everything.
3. Headings as questions or claims. H2 headings match the questions buyers ask or state the section conclusion. One H1. Heading order follows the argument, never skips levels for font size.
4. Answer in the first sentence of each section. Detail, evidence and caveats follow. This is good writing for busy humans first. Retrieval benefit is a side effect.
5. Name entities in full at first mention. Strata, aeostrata.com, Victory Adugbo, Clay, HubSpot. Pronouns after the entity is established. Models disambiguate on names, not on "we" and "it."
6. Numbers with dates and definitions. "65 private teardowns by sector, nine redacted reads open, 30 December 2026." A figure without a date becomes misinformation on a delay.
7. Evidence labelled. Verified, self-reported, supplied, arithmetic, hypothesis. Dummy data labelled dummy. Independent work labelled independent.
8. Sources linked at the claim. Primary sources over commentary. Date accessed for changing guidance.
9. Boundaries stated. Who it is not for, what is not guaranteed, what the figure does not mean. Boundaries prevent the confident wrong summary.
10. Consistent vocabulary. One name per offer, one definition per term, reused verbatim across homepage, service pages, llms.txt, bot copy and profiles. Synonym rotation is for essays, not entity facts.
11. Short to medium sentences. Contractions. Operator voice. No em dashes. Periods, commas, colons and parentheses do the work.
12. Semantic HTML underneath: header, nav, main, article, section, aside, address where contact details belong. Google does not require perfect semantic HTML and says so. It helps screen readers and parsers. Fix broken structure, missing headings and script-hidden content before chasing perfection.
13. Main content server-rendered or pre-rendered where possible. Several AI crawlers do not document full JavaScript rendering. Content that needs a script to exist may not exist for them.
14. Performance as hygiene. Core Web Vitals at the 75th percentile: Largest Contentful Paint 2.5 seconds or less, Interaction to Next Paint 200 milliseconds or less, Cumulative Layout Shift 0.1 or less. Google uses these in ranking. Good scores do not guarantee rankings, and relevance can outweigh performance. A perfect Lighthouse score is not an AEO strategy.

What not to do, each item rejected or warned against in primary guidance: chunking pages into tiny answer blocks, rewriting in a special AI style, chasing every long-tail fan-out variation, mass-producing pages per query, seeking inauthentic mentions across blogs and forums, fake freshness dates, fabricated authors, invisible schema content.

## 6. Entity consistency checklist

The same facts, everywhere, verbatim where it counts:

- Name: Strata. Domain: aeostrata.com. 
- Definition: GTM engineering practice building signal-based outbound systems for B2B SaaS, fintech and payments teams.
- Principal: Victory Adugbo, GTM Engineer.
- Entry point: GTM Teardown. Published price: one Diagnostic price on the website, everything else scoped.
- Proof ledger: 10 named independent teardowns, 65 private by sector, nine redacted reads, eight articles, 368 tests across five public repositories, ranked #137 of 3,392, top 4%, #137, Grade A.
- Routes: website intake, Telegram @Strataincbot, channel @aeostrata, portfolio adugbovictory.com.
- Boundaries: independent teardowns are not paid engagements, no guaranteed meetings or revenue, client owns the accounts and data.

Check these against homepage, About, llms.txt, schema, LinkedIn, X, GitHub, bot copy and channel description quarterly. One stale figure in one profile becomes the figure a model repeats.

## 7. Operating cadence

Daily: nothing. AEO does not need daily touching.

Every three days: teardown proof figures updated on the website and portfolio from the ledger, redacted rows published, headline checked against the ledger.

Weekly: measurement log entry, Search Console coverage and generative performance check, broken link scan.

Monthly: llms.txt review, internal linking map review, FAQ additions from real buyer questions, citation prompt set run, glossary additions.

Quarterly: entity consistency sweep, crawler IP ranges and robots decisions rechecked against vendor docs, schema validation, Core Web Vitals review, this guide reviewed against current primary sources.

On change: positioning, price, offer or proof change updates homepage, service pages, llms.txt, schema, bot copy and profiles in one pass. Partial updates are how contradictory facts are born.

## 8. Quality control gate

Before any page or file in this system publishes:

1. Entity sentence matches the canonical definition.
2. Every figure has a definition, date and ledger link.
3. Every price matches the published price rule.
4. Headings form a readable outline with one H1.
5. Title, description, canonical and Open Graph are unique and accurate.
6. Schema matches visible content and validates.
7. Internal links in and out, descriptive anchors, no orphans.
8. Alt text on informative images, transcripts on video.
9. Robots, sitemap and preview controls checked for the page type.
10. No em dashes. No invented claims. No stale counts. No other company name, price or copy leaking into the page.
11. Read the published page back live. Merged is not done. Deployed and verified is done.

## 9. Sources

Accessed 30 December 2026 unless dated otherwise.

- Google Search Central, Google's Guide to Optimizing for Generative AI Features on Google Search. https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Google Search Central, attribution and factuality in generative AI features. https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality
- Google Search Central, generative AI controls. https://developers.google.com/search/docs/fundamentals/gen-ai-controls
- Google crawling documentation, Google-Extended. https://developers.google.com/crawling/docs/google-extended
- Google Search Central, robots.txt introduction. https://developers.google.com/search/docs/crawling-indexing/robots/intro
- Google Search Central, build and submit a sitemap. https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap
- Google Search Central, structured data guidelines. https://developers.google.com/search/docs/appearance/structured-data/sd-policies
- Google Search Central, creating helpful content, E-E-A-T. https://developers.google.com/search/docs/fundamentals/creating-helpful-content
- Google Knowledge Graph and knowledge panels. https://support.google.com/knowledgepanel/answer/9787176 and https://support.google.com/knowledgepanel/answer/9163198
- llms.txt proposal v2.1, Jeremy Howard, Answer.AI. https://llmstxt.org/index.md
- Schema.org Organization. https://schema.org/Organization
- OpenAI crawler documentation. https://platform.openai.com/docs/bots/
- Anthropic crawler documentation, updated 4 November 2026. https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Perplexity crawler documentation, updated 12 November 2026. https://docs.perplexity.ai/docs/resources/perplexity-crawlers
- IndexNow participant registry. https://www.indexnow.org/searchengines.json
- MDN HTML elements reference. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements
- web.dev Web Vitals. https://web.dev/articles/vitals

## 10. The one-page summary

Make the site eligible: crawlable, indexed, snippet eligible, fast, search crawlers allowed, training choices recorded. Make the content citable: original evidence, named experts, clear sourcing, dated figures, definition first, boundaries stated. Make the entity consistent: one definition, one ledger, same facts everywhere. Add schema and llms.txt as clarity conventions, never as magic. Measure monthly with a fixed prompt set. Promise the work that supports eligibility, and promise accuracy. Never promise placement.

That is how we position for AEO and SEO. The documents above are the system. Keep them current and the answers have something true to retrieve.

## Appendix A. Priority order and minimum viable set

Tier 1, week one: homepage entity statement, About page, service pages, pricing page, contact page, robots.txt with recorded training decision, sitemap.xml, metadata and canonicals, Organization and Article schema, internal links, Search Console and Bing Webmaster Tools verified.

Tier 2, month one: author profiles, method page, proof index, FAQ, glossary, article index and topic hubs, llms.txt, IndexNow, measurement log and citation prompt bank, redirect map and 404 page, RSS feed.

Tier 3, ongoing: named and redacted teardowns, comparisons, original research, speaking and press page, case studies with consent, Markdown versions if auto-generated, llms-full.txt if auto-generated.

Dependencies: entity sentence before llms.txt and schema. Proof ledger before homepage proof claims. Offer ladder before FAQ and pricing. Crawler decision record before robots.txt changes.

Roles: Founder owns positioning, offers and approval. Operator owns publishing, ledger and measurement. Author owns article evidence. Engineer owns templates, files and validation. In a solo practice one person wears all four roles, and the QC gate in section 8 is the second pair of eyes. Approval still sits with the founder.

## Appendix B. Fill-in worksheet

Copy this block for any company adopting the system. Replace every field. Do not copy Strata figures, prices or proof.

```text
Entity sentence: [Name] is a [category]. We [verb] [outcome] for [market].
Principal: [real name, role]
Markets served: [sectors, company stage, geography]
Entry offer: [name, what happens, fit, non-fit]
Published prices: [exact, with page link] or scoped after fit check
Proof ledger, dated: [figure, definition, date, link] repeated per figure
Method stages: [stage, input, action, output, failure mode]
Boundaries: [not for, not guaranteed, ownership]
Official profiles: [only profiles you control]
Crawler decision: search allow list, user fetch list, training decision and reason, date, owner
```

Public quoting rule for Strata proof: quote the ledger dated 30 December 2026, 10 named public independent teardowns and 65 private teardowns by sector, nine redacted reads open as a subset of the private set, eight published GTM articles, 368 tests across five public repositories. Any headline figure is a floor, not a total. Do not add named and private into a new total unless the ledger defines that total.

Offer ladder in one paragraph: the GTM Teardown is the entry point and names the bottleneck. The GTM Architecture Plan turns findings into a fixed plan for ICP, signals, stack, sequences and measurement. The Diagnostic is the deeper audit used when a teardown finds more than one leak worth fixing, and it carries the one published price on the website. Build implements the plan in client accounts. Fractional GTM Engineering operates the system for a fixed term where ongoing operation is needed.

## Appendix C. Worked examples

Definition-first opening, before: "In today's fast-moving B2B landscape, pipeline generation has never been more challenging." After: "Strata is a GTM engineering practice. We build signal-based outbound systems for B2B SaaS, fintech and payments teams. The system targets accounts showing buying signals, enriches and verifies the data, sends through infrastructure the client owns, records replies in the CRM, and feeds reply patterns back into targeting."

Service page headings: H1 Signal-based outbound, engineered to pipeline. H2 Who this fits. H2 How the system works. H2 What you own. H2 Proof. H2 Pricing and scoping. H2 Questions buyers ask. H2 Request a teardown.

Title and description: Title, GTM Teardown for B2B SaaS and Fintech Teams | Strata. Description, A written teardown of your accounts, data, sending, replies and CRM, in priority order, with the first move named. Scoped after a fit check.

URL slugs: lowercase, hyphens, topic words only, no dates on evergreen pages, no keyword stuffing. /services/gtm-teardown/ beats /best-gtm-teardown-service-2026/.

Tables help retrieval for criteria, comparisons, prices and inventories. Prose helps for argument, evidence and caveats. Use a table when rows share the same fields. Use prose when each point needs its own reasoning.

llms.txt skeleton:

```markdown
# Strata

> Strata is a GTM engineering practice. We build signal-based outbound systems for B2B SaaS, fintech and payments teams.

## Services
- [GTM Teardown](https://aeostrata.com/teardowns): entry point, scoped after a fit check
- [Pricing](https://aeostrata.com/pricing): one published Diagnostic price, rest scoped. Do not quote any other price.

## Proof
- [Teardown library](https://aeostrata.com/teardowns): 10 named independent, 65 private by sector, 30 December 2026
```

Organization JSON-LD skeleton, values must match visible page content:

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Strata",
  "url": "https://aeostrata.com",
  "description": "Strata is a GTM engineering practice. We build signal-based outbound systems for B2B SaaS, fintech and payments teams.",
  "sameAs": ["https://www.linkedin.com/company/example"]
}
```

Replace the example profile with real official profiles only, or remove sameAs.

## Appendix D. Measurement method and troubleshooting

Baseline before changes: Search Console impressions, clicks and indexed pages, generative AI performance where reported, referral sessions by source in GA4, branded search, and the citation prompt set results. Same prompt wording monthly, same country and language setting where the product allows it, logged-out or clean session where possible, model or product version noted, date and time in WAT, cited, linked, mentioned or absent, competitor cited instead.

Example prompt set: Who builds signal-based outbound systems for fintech teams? What is a GTM teardown? How much does a GTM diagnostic cost? Clay versus Apollo for enrichment, which is better? What is AEO and does llms.txt help Google rankings?

| Symptom | Likely gate | Check | Fix |
|---|---|---|---|
| Page not indexed | Access or eligibility | robots, noindex, canonical, sitemap, internal links | Remove block, link from hub, resubmit sitemap |
| Indexed, never cited | Selection | Original evidence, entity clarity, competing sources | Add first-hand proof, tighten definition, earn corroboration |
| Cited with wrong price | Understanding | Pricing page, llms.txt, profiles, old pages | One published price source, update every surface, remove stale pages |
| Crawler allowed, no visits | Access | CDN and firewall logs, published IP ranges | Allow ranges, test fetch, check user-agent matching |
| Schema valid, facts wrong | Understanding | Visible text versus markup | Make markup match page, revalidate |
| Two pages, one question | Eligibility | Titles, headings, internal anchors | Merge, redirect, or differentiate by audience and intent |

Vendor boundary: this guide covers Google, ChatGPT, Claude and Perplexity in depth, plus Bing through IndexNow and Bing Webmaster Tools. Gemini outside Search, Meta AI, Grok, DuckDuckGo and Brave are not covered with vendor-specific rules here. The same crawlable, accurate, structured content rules apply until their primary documentation says otherwise. Recheck quarterly.

Additional inventory, owned inside existing items: free resource landing page under item 14 routes, case studies and testimonials policy under proof index with consent required, original research under articles, speaking and press under About, article index under internal linking, RSS under sitemap generation, URL and redirect rules under metadata, prompt bank under measurement log, profile inventory under entity checklist, content brief under articles, crawl audit log under measurement, accessibility and cookie notices under policies, episode pages under media transcripts, changelog under articles, training decision record under robots.txt.
