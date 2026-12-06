# Industry benchmarks and thresholds for an educational B2B "data product" microsite

> ChatGPT Deep research (High effort) output, 6 December 2026, for the prompt in
> [benchmarks-prompt.md](benchmarks-prompt.md). ChatGPT answered in Croatian; this is Claude Code's English translation,
> with values and links unchanged. The original is in [benchmarks-report-hr.md](benchmarks-report-hr.md).

## Summary of findings

The most solid benchmarks exist for **general behaviour on B2B/SaaS websites, conversion on SaaS landing pages and the enterprise sales funnel**. For the specific steps that are key to your concept — scroll at 25/50/75/100%, "microsite → main product site" CTR and "TOFU educational visitor → customer" — quality industry benchmarks practically don't exist. For those metrics, use explicitly labelled **proxies or planning hypotheses**, not "industry averages". [Unbounce – Methodology](https://unbounce.com/conversion-benchmark-report/methodology/); [Interact – Quiz Conversion Rate Report](https://www.tryinteract.com/blog/quiz-conversion-rate-report/?cq_net=g); [HockeyStack – Content Influence](https://www.hockeystack.com/lab-blog-posts/content-influence-in-the-buyer-journey)

The most usable empirical anchor for engagement is Databox's SaaS sample from September 2024: GA4 engagement rate 52.93%, GA4 bounce 48.27% and average session duration 2:34. Databox reports these metrics as separate medians, so bounce and engagement shouldn't be mechanically treated as two ends of the same sample here, even though they are linked by definition in GA4. [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry)

For the commercial part of the funnel, HockeyStack's sample of 31 million unique visitors across 80 B2B SaaS sites gives an average **high-intent form conversion of 1.1% per unique visitor**. Their "MQL" isn't a classic marketing MQL but a demo/pricing/contact hand-raiser. Demo pages alone convert at about 5.5%, but only a small subset of the total audience visits them. [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages)

For enterprise sales, benchmarks vary a lot depending on how the start of the funnel is defined. Bridge Group for 2024 finds a median opportunity win rate of 19% overall and 16% for USD 100k+ ACV, with a sales cycle of 7.7 months for USD 100k–250k and 9 months for USD 250k+. The newer Norwest 2025 finds an average of about 6.7 months for USD 100k–500k ACV and 8.8 months above USD 500k, while Revspire 2026 finds a median of 90 days from opportunity creation to closed-won for USD 50k+, with p25/p75 of 45/150 days. The difference is largely a result of different cohorts and definitions. [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Norwest – 2025 B2B Benchmark Report (PDF)](https://8560290.fs1.hubspotusercontent-na1.net/hubfs/8560290/PDFs/Norwest-2025-B2B-Benchmark-Report.pdf#page=15); [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark)

The most important implication for "kill" decisions is that **the microsite shouldn't be killed based on customer conversion in the first few months**. Enterprise buying cycles take months, and Dreamdata found for B2B SaaS in 2024 an average of 95 days just from SQL to closed-won, and 62 touchpoints across at least three channels. [Dreamdata – B2B GTM Benchmarks 2024](https://dreamdata.io/blog/b2b-go-to-market-benchmarks-2024)

## Landing-page engagement

### Metric one

| Metric definition | Benchmark range | Segment | Year | Sample / methodology | Source | Confidence |
|---|---:|---|---:|---|---|---|
| **GA4 engagement rate**: engaged sessions / sessions; an engaged session lasts >10 s, has ≥2 page/screen views or a key event | **Median 52.93%**; p25/p75 not published | SaaS | 2024 | Databox benchmark data, September 2024; industry cross-section of GA4 clients | [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry) | **High** for general SaaS |
| **GA4 bounce rate** | **Median 48.27%**; p25/p75 not published | SaaS | 2024 | Same Databox benchmark framework, but read this metric separately from the engagement-rate table | [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry) | **High** |
| **Average session duration** | **Median 2:34** | SaaS | 2024 | Databox, GA4 | [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry) | **High**, but not the same as GA4 "average engagement time" |
| B2B SaaS bounce/session duration/page depth | Bounce **59%**, duration **2:35**, pages/session **2.62** — averages, not medians | B2B SaaS, USD 5M–1B ARR; ACV USD 5k–120k | 2025 | 31M unique visitors, 80 B2B SaaS companies | [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) | **High** for B2B SaaS site-wide |
| GA4 engagement time by content format | Static landing **0.8–1.5 min**; interactive quiz **3.5–5.5 min**; calculator **4–7 min** | Interactive-content users | 2024–26 | Outgrow cites an analysis of 10,000+ active interactive experiences | [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) | **Medium/low**; vendor platform |
| Average scroll rate | Contentsquare measures scroll as a continuous rate; 2025 benchmark based on 90B sessions / 6,000 sites. No reliable B2B p25/p50/p75 milestones for 25/50/75/100% | Cross-industry | Q4 2024 | 90B sessions, 389B pageviews, 6,000 websites | [Contentsquare – Benchmark Explorer](https://csquad.contentsquare.com/benchmarks-explorer) | **High** for methodology; **not sufficient** for the requested milestones |

For **the share of visitors who reach 25%, 50%, 75% and 100% of the page, I didn't find a recent, quality B2B/SaaS benchmark with a published sample**. That's an important "no benchmark" result, not a gap to be filled with an estimate. Even scroll metrics change significantly with viewport height, page length and how the measurement is implemented. Contentsquare has a huge sample, but it publishes an aggregate scroll rate, not the requested milestone distribution. [Contentsquare – Benchmark Explorer](https://csquad.contentsquare.com/benchmarks-explorer); [CrispStats – Scroll Depth Tracking](https://crispstats.com/blog/scroll-depth-tracking)

GA4 "average engagement time" and "average session duration" also aren't the same thing. For a pre-launch target I would therefore use **engagement rate as the primary standardised KPI**, and engagement time only after the microsite collects its own baseline cohort. [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry); [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/)

## Interaction and continuing through the microsite

### Metric two

| Metric definition | Benchmark range | Segment | Year | Sample / methodology | Source | Confidence |
|---|---:|---|---:|---|---|---|
| **Start rate**: visitor → starts the interactive element | Outgrow: **30–50% "average"; 50–70%+ top performer** | Interactive content, mixed | 2026 | Vendor platform; 10,000+ experiences 2024–26 for industry cuts | [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) | **Medium/low** |
| **Quiz start → finish** | **65% average** | Interact quizzes | 2026 | Aggregate platform performance; lifetime platform >100M leads; period-specific N not published | [Interact – Quiz Conversion Rate Report](https://www.tryinteract.com/blog/quiz-conversion-rate-report/?cq_net=g) | **Medium** |
| Top-performing quiz start → finish | **70% average** | Top Interact quizzes | 2026 | Quizzes with >10M completions/takes | [Interact – Quiz Length and Conversions](https://help.tryinteract.com/en/articles/10752954-how-many-questions-should-my-quiz-have-to-maximize-conversions) | **Medium** |
| B2B SaaS interactive completion | **62% median** | B2B SaaS | 2024–26 | Outgrow: 10,000+ experiences; industry medians | [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) | **Medium** |
| B2B assessment / maturity audit completion | **25–45%** | Longer B2B assessments | 2026 | Outgrow platform benchmark | [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) | **Low/medium** |
| Interactive engagement → website conversion | Website form conversion **1.8%** among visitors who used an interactive demo vs **1.1%** overall; about **+63% relative lift** | B2B SaaS, USD 30M–500M ARR, ACV USD 15k–80k | 2025 | 24 companies; observational, not a randomised experiment | [HockeyStack – Interactive Demos](https://www.hockeystack.com/lab-blog-posts/do-interactive-demos-work) | **Medium** |
| Interactive content vs static content CTR | **No quality recent horizontal B2B benchmark** that controls for traffic source and offer | — | — | — | — | — |

Interact's 65% is **completion among starters**, not among all landing-page visitors. Outgrow's start rate is visitor → start. So these two numbers shouldn't be multiplied and presented as a single empirical funnel from the same population. [Interact – Quiz Conversion Rate Report](https://www.tryinteract.com/blog/quiz-conversion-rate-report/?cq_net=g); [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/)

HockeyStack's +63% uplift is useful as evidence that interaction can mark higher-intent visitors, but it isn't evidence that the interactive experience caused the uplift: people who choose to use a demo are probably already more interested. [HockeyStack – Interactive Demos](https://www.hockeystack.com/lab-blog-posts/do-interactive-demos-work)

### Metric three

| Metric definition | Benchmark range | Segment | Year | Sample / methodology | Source | Confidence |
|---|---:|---|---:|---|---|---|
| Pages/session | **2.62 average** | B2B SaaS | 2025 | 31M unique visitors / 80 companies | [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) | **High** |
| Pages/session | **1.9 median** | B2B | earlier benchmark, still publicly cited | >800 companies | [Databox – Pages per Session](https://databox.com/what-is-pages-per-session-and-how-do-i-improve-it) | **Medium**, older |
| SaaS pages/session, derived percentiles | p25 **2.2**; p50 **3.8**; p75 **6.5** | SaaS | 2024 | Secondary derivation from Contentsquare data; not a primarily published SaaS percentile table | [ConversionBench – SaaS Engagement](https://conversionbench.com/industry/saas/engagement) | **Medium/low** |
| Share of visitors who view a second page | **No solid recent primary B2B benchmark** with exactly this metric definition | — | — | — | — | — |

I wouldn't try to reconstruct a "second-page rate" from average pages/session; that would create exactly the problem you named in the request. Contentsquare defines its bounce as a visit with one page, but the B2B/SaaS percentiles I found come through secondary derivation, so I wouldn't present them as a high-confidence benchmark. [Contentsquare – Benchmark Explorer](https://csquad.contentsquare.com/benchmarks-explorer); [ConversionBench – SaaS Engagement](https://conversionbench.com/industry/saas/engagement)

## Cross-site transition and demo conversion

### Metric four

| Metric definition | Benchmark range | Segment | Year | Sample / methodology | Source | Confidence |
|---|---:|---|---:|---|---|---|
| Educational microsite → vendor main site CTR | **No recent reliable industry benchmark** | B2B | — | I didn't find a primary multi-company dataset | — | — |
| Vendor-stated target | **15–30%** microsite visitors → main site | B2B pain-point microsites | 2026 | No published sample/methodology | [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites) | **Low** |
| General SaaS website clickthrough | **19%** | Software/SaaS | 2012 | MarketingSherpa survey | [MarketingSherpa – Website Optimization Benchmark Report](https://content.marketingsherpa.com/data/public/reports/benchmark-reports/BMR-Website_Optimization_Benchmark_Report.pdf#page=80) | **Low for today's use** |
| Separate domain vs main-domain content | Quality quantitative conversion benchmark **not found**; there are SEO case studies/recommendations that a separate domain has to build authority on its own | SEO/multisite | 2022–24 | Case-study / practitioner evidence | [Search Engine Journal – Microsites and Dips in Traffic](https://www.searchenginejournal.com/ask-an-seo-microsites-dips-traffic/453893/); [Search Engine Journal – Multi-Site SEO Case Study](https://www.searchenginejournal.com/how-we-did-it-mastering-multi-site-seo-case-study/528621/) | **Low/medium** |

For this metric there isn't good enough evidence for me to call 15–30% a benchmark. It's the best recent vendor claim I found, but it has no transparent sample; I would use it only as a **weak proxy for planning**, never as a kill threshold on its own. [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites)

As for a separate domain, the evidence is stronger for an **SEO downside** than for a conversion downside: a new domain doesn't have the existing authority/signals of the main domain, and multisite strategies need extra optimisation and linking. I didn't find a controlled B2B study saying, for example, that "an extra domain reduces demo conversion by X%". [Search Engine Journal – Microsites and Dips in Traffic](https://www.searchenginejournal.com/ask-an-seo-microsites-dips-traffic/453893/); [Search Engine Journal – Multi-Site SEO Case Study](https://www.searchenginejournal.com/how-we-did-it-mastering-multi-site-seo-case-study/528621/)

### Metric five

| Metric definition | Benchmark range | Segment | Year | Sample / methodology | Source | Confidence |
|---|---:|---|---:|---|---|---|
| Unique website visitor → high-intent form submission | **1.1% average** | B2B SaaS | 2025 | 31M visitors, 80 companies; demo/pricing/contact forms | [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) | **High** |
| Demo-page visitor → demo/contact submission | **5.5% average** | B2B SaaS | 2025 | Same dataset | [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) | **High** |
| SaaS landing-page conversion, any goal | **3.8% median**; data/infrastructure **3.3% median** | SaaS / data & infrastructure | 2023–24 | 464M unique visitors, 57M conversions, 41k landing pages | [Unbounce – SaaS Conversion Rates](https://unbounce.com/conversion-benchmark-report/saas-conversion-rate/); [Unbounce – Methodology](https://unbounce.com/conversion-benchmark-report/methodology/) | **High**, but **not demo-specific** |
| Form submission → booked demo | about **30% without instant scheduling**, **66.7% with scheduling** | Mostly B2B | 2024 data, 2025 report | ~4M form submissions across the Chili Piper customer base | [Chili Piper – Demo Form Conversion Rate Benchmark Report](https://www.chilipiper.com/post/form-conversion-rate-benchmark-report) | **High** for that step |
| Content reader → demo request | **No clean per-visitor benchmark** | B2B SaaS content | 2026 | HockeyStack shows consumption patterns, not a standalone visitor→demo rate | [HockeyStack – Content Influence](https://www.hockeystack.com/lab-blog-posts/content-influence-in-the-buyer-journey) | — |

Unbounce's 3.8%, and 3.3% for data/infrastructure, **must not be called demo conversion**: "conversion" in that dataset can be a demo, trial, webinar or gated download. For enterprise demo planning, HockeyStack's 1.1% whole-site high-intent form submissions is much closer to the denominator you need. [Unbounce – SaaS Conversion Rates](https://unbounce.com/conversion-benchmark-report/saas-conversion-rate/); [Unbounce – Methodology](https://unbounce.com/conversion-benchmark-report/methodology/); [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages)

For TOFU content traffic there isn't a clean enough published "content visitor → demo" benchmark. HockeyStack 2026 gives a useful behavioural signal: before a high-intent form submission, a prospect reads 4.28 content pages on average, and 64% of future MQLs read 2–5 pieces of content in the previous 60 days. That's **content-assistance evidence**, not a conversion-rate benchmark. [HockeyStack – Content Influence](https://www.hockeystack.com/lab-blog-posts/content-influence-in-the-buyer-journey)

## Enterprise sales and final customer conversion

### Metric six

| Metric definition | Benchmark range | Segment | Year | Sample / methodology | Source | Confidence |
|---|---:|---|---:|---|---|---|
| Opportunity → closed-won | **19% median overall; 16% for USD 100k+ ACV** | SaaS AE teams | 2024 | Bridge Group SaaS AE study | [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35) | **High** |
| Closed-opportunity win rate | **30% for USD 100k–500k and 30% for USD 500k+** | B2B SaaS | 2026 | ~40 B2B companies, Oct 2025–Sep 2026; won/(won+lost) | [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark) | **Medium/high** |
| Sales cycle USD 100k–250k | **7.7 months** | SaaS | 2024 | Bridge Group | [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35) | **High** |
| Sales cycle USD 250k+ | **9.0 months** | SaaS | 2024 | Bridge Group | [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35) | **High** |
| Sales cycle USD 100k–500k | **6.7 months average** | B2B | 2025 | Norwest B2B survey | [Norwest – 2025 B2B Benchmark Report (PDF)](https://8560290.fs1.hubspotusercontent-na1.net/hubfs/8560290/PDFs/Norwest-2025-B2B-Benchmark-Report.pdf#page=15) | **High** |
| Sales cycle >USD 500k | **8.8 months average** | B2B | 2025 | Norwest | [Norwest – 2025 B2B Benchmark Report (PDF)](https://8560290.fs1.hubspotusercontent-na1.net/hubfs/8560290/PDFs/Norwest-2025-B2B-Benchmark-Report.pdf#page=15) | **High** |
| Opportunity creation → closed-won, >USD 50k | **p25 45 d / median 90 d / p75 150 d** | B2B SaaS | 2026 | ~40 companies, CRM opportunities | [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark) | **Medium/high** |
| Demo request → closed-won | **No good enough enterprise benchmark with a consistent definition of "demo request"** | — | — | Public sources usually start at booked demo, SQL or opportunity | — | — |

The seemingly large difference between Revspire's 90 days and Bridge Group/Norwest's 6–9 months isn't necessarily a contradiction. Revspire measures **opportunity created → won**, while some company-reported sales-cycle benchmarks include an earlier part of the process or use a different CRM stage definition. [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark); [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Norwest – 2025 B2B Benchmark Report (PDF)](https://8560290.fs1.hubspotusercontent-na1.net/hubfs/8560290/PDFs/Norwest-2025-B2B-Benchmark-Report.pdf#page=15)

That's why for this microsite I wouldn't set a "demo → sale" KPI without three separate denominators: **demo request → booked meeting**, **held/qualified meeting → opportunity**, and **opportunity → closed-won**. Chili Piper gives a good benchmark only for the first of those three steps; Bridge Group and Revspire give a good benchmark for the last. [Chili Piper – Demo Form Conversion Rate Benchmark Report](https://www.chilipiper.com/post/form-conversion-rate-benchmark-report); [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark)

### Metric seven

| Metric definition | Benchmark range | Segment | Year | Sample / methodology | Source | Confidence |
|---|---:|---|---:|---|---|---|
| Organic visitor → MQL → customer | Google organic: **1.9% visitor→lead**, **13.6% lead→customer**, i.e. **2.6 customers / 1,000 visitors = 0.26%** | Mixed client base / B2B-heavy professional marketing sample | 2025–26 | 221 client websites, >3.8B sessions for the traffic-source study | [First Page Sage – Conversion Rate Benchmarks](https://firstpagesage.com/seo-blog/conversion-rate-benchmarks/) | **Medium** |
| B2B SaaS SEO funnel | SEO visitor→lead **2.1%**, then multi-stage SaaS funnel rates | B2B SaaS | 2025 | 50+ B2B SaaS clients over a decade | [First Page Sage – B2B SaaS Funnel Conversion Benchmarks](https://firstpagesage.com/seo-blog/b2b-saas-funnel-conversion-benchmarks-fc/) | **Medium/low** |
| TOFU educational content visitor → customer, enterprise SaaS | **No reliable direct benchmark** | — | — | — | — | — |

First Page Sage's 0.26% Google-organic visitor→customer is a useful **main-site organic proxy**, but it isn't a clean "educational content traffic → customer" benchmark, and their sample comes from their own client base. For your case I'd expect the direct microsite visitor→customer rate to be materially lower because of the extra transition to another domain and enterprise funnel friction, but the size of that drop isn't empirically known. [First Page Sage – Conversion Rate Benchmarks](https://firstpagesage.com/seo-blog/conversion-rate-benchmarks/)

## How much to adjust for a separate microsite

The evidence for an exact conversion penalty of a separate domain is weak. So **I wouldn't apply a universal "minus 20%" or "minus 30%" to all benchmarks**. Such a number doesn't exist in the quality literature I found. [Search Engine Journal – Microsites and Dips in Traffic](https://www.searchenginejournal.com/ask-an-seo-microsites-dips-traffic/453893/); [Search Engine Journal – Multi-Site SEO Case Study](https://www.searchenginejournal.com/how-we-did-it-mastering-multi-site-seo-case-study/528621/)

An adjustment only makes sense where the microsite architecture directly adds a step. Engagement within the microsite — engagement rate, quiz starts, completion, scroll — shouldn't be penalised because of the second domain. **Microsite → product-site CTR** is a separate funnel stage that should be measured separately. Only after that transition should the product-site demo benchmark be used. This keeps the denominators intact and prevents the "extra click" from being hidden in some arbitrary adjustment. [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages); [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites)

There's also a possible SEO cost: a new domain doesn't inherit the existing authority of the main product domain, so it's harder for it to gain an organic audience than if the same content sat at `/data-products/` on an established site. The better recent evidence here is mostly SEO case studies, not randomised conversion experiments. [Search Engine Journal – Microsites and Dips in Traffic](https://www.searchenginejournal.com/ask-an-seo-microsites-dips-traffic/453893/); [Search Engine Journal – Multi-Site SEO Case Study](https://www.searchenginejournal.com/how-we-did-it-mastering-multi-site-seo-case-study/528621/)

That's why I would analyse the microsite as **two systems connected by an outbound link**, not as one site whose conversion benchmark is simply lowered: `microsite traffic → microsite engagement → interactive start → interactive finish → internal exploration → product-site click → product-site high-intent form → booked meeting → opportunity → closed-won`.

## Recommended thresholds for this microsite

The following thresholds deliberately distinguish between an **empirical benchmark**, a **derived value** and a **planning hypothesis**. "Kill threshold" here means "rework or stop distribution until it's fixed", not necessarily shut down the whole project for good.

| Funnel step | Expected | Better than expected | Kill / rework threshold | Basis and adjustment | Status |
|---|---:|---:|---:|---|---|
| **GA4 engagement rate of the landing page** | **50–55%** | **>60%** | **<40%** | SaaS median 52.93%; no microsite discount | **Empirical anchor** [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry) |
| **Average engaged/content time** | **60–90 s** | **>120 s** | **<45 s** | Interactive/static vendor benchmarks + general SaaS duration; don't equate with session duration | **Provisional hypothesis** [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/); [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry) |
| **Scroll 25%** | **Don't set an industry target before launch** | — | — | No reliable B2B milestone benchmark | **Baseline-first** [Contentsquare – Benchmark Explorer](https://csquad.contentsquare.com/benchmarks-explorer) |
| **Scroll 50/75/100%** | **Don't set as an industry benchmark** | — | — | Same; after 1,000+ sessions set your own cohort percentiles | **Baseline-first** [Contentsquare – Benchmark Explorer](https://csquad.contentsquare.com/benchmarks-explorer); [CrispStats – Scroll Depth Tracking](https://crispstats.com/blog/scroll-depth-tracking) |
| **Visitor → interactive start** | **30–45%** | **>50%** | **<20%** | Outgrow "average" 30–50%; upper expected edge lowered because enterprise educational traffic has less quiz intent than campaign traffic | **Provisional, vendor-derived** [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) |
| **Interactive start → completion** | **55–65%** | **>70%** | **<40%** | Interact 65%, Outgrow B2B SaaS 62%; quiz/game, not a long maturity assessment | **Moderately strong benchmark** [Interact – Quiz Conversion Rate Report](https://www.tryinteract.com/blog/quiz-conversion-rate-report/?cq_net=g); [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) |
| **Microsite visitor → second microsite page** | **40–50%** | **>55–60%** | **<30%** | B2B pages/session and bounce proxies; I don't claim it's derived from mean pages/session | **Provisional hypothesis** [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages); [Databox – Pages per Session](https://databox.com/what-is-pages-per-session-and-how-do-i-improve-it) |
| **Microsite visitor → product-site click** | **10–15%** | **>20%** | **<5%** | 15–30% vendor claim deliberately cut down because of weak methodology | **Low-confidence planning hypothesis** [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites) |
| **Product-site visitor from the microsite → high-intent form** | **1–2%** | **>2.5%** | **<0.5%** | 1.1% whole-site B2B SaaS benchmark; a qualified cross-site click may be higher, but that's a hypothesis | **Empirical anchor + hypothesis** [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) |
| **Microsite visitor → demo/contact form** | **0.10–0.30%** | **>0.4%** | **<0.05%** | Derived from 10–15% product click × ~1–2% form conversion; not an industry benchmark | **Derived planning range** [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites); [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) |
| **Demo form → booked meeting** | **30–40%** | **>55–60%** | **<20%** | Chili Piper ~30% without instant scheduling; 66.7% with a scheduler | **Empirical benchmark** [Chili Piper – Demo Form Conversion Rate Benchmark Report](https://www.chilipiper.com/post/form-conversion-rate-benchmark-report) |
| **High-intent form → opportunity** | **10–18%** | **>20%** | **<8%** | HockeyStack pricing-form→pipeline 10.31–17.50%; not demo-only | **Proxy** [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) |
| **Opportunity → closed-won** | **16–30%** | **>30%** | **<12–15%** | Bridge Group USD 100k+ 16%; Revspire enterprise-size 30% | **Empirical range, different cohorts** [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark) |
| **Microsite visitor → customer** | **~0.002–0.012%** as an order-of-magnitude model | **>0.02%** | **Don't use as an early kill KPI** | Derived from cross-site CTR × 1.1% form rate × 10–18% pipeline × 16–30% win; not a benchmark | **Derived planning model** [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages); [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark) |

This last range illustrates why customer conversion is a bad early kill signal. If the real rate is, for example, 0.01%, you need roughly **10,000 microsite visitors to expect one customer event**, and then you still have to wait months for the cohort to mature. That's an arithmetic consequence of the steps above, not a separate industry benchmark. [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages); [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark)

For decisions I would use three horizons. At **~1,000 landing sessions** you can already reasonably judge engagement rate, start rate, completion and outbound CTR; for a proportion around 50%, the standard error at n=1,000 is about 1.6 percentage points, or roughly ±3.1 pp for a simple 95% interval. That's a statistical calculation, not an industry benchmark. At **50–100 demo requests** you can start estimating form→meeting and form→opportunity, but still with wide intervals. For a closed-won result, the enterprise cohort needs to mature through at least the normal sales-cycle window; given Revspire's p25–p75 of 45–150 days from opportunity creation to win, and 6–9 months in the Bridge Group/Norwest enterprise cohorts, I wouldn't consider an early revenue-based "kill" decision before roughly 9–12 months statistically or commercially reliable. [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark); [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Norwest – 2025 B2B Benchmark Report (PDF)](https://8560290.fs1.hubspotusercontent-na1.net/hubfs/8560290/PDFs/Norwest-2025-B2B-Benchmark-Report.pdf#page=15)

So I would reduce the most solid pre-launch scorecard to four early metrics: **≥50% GA4 engagement, ≥30% interactive start, ≥55% start→completion and ≥10% microsite→product click**. The first three have a reasonable empirical or platform benchmark; the fourth is deliberately labelled as a hypothesis to be replaced with your own baseline as soon as enough traffic is collected. Revenue should be treated as a late validation metric, not as an initial page-level kill criterion. [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry); [Interact – Quiz Conversion Rate Report](https://www.tryinteract.com/blog/quiz-conversion-rate-report/?cq_net=g); [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/); [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites)

## Sources

1. [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry)
2. [Databox – Pages per Session](https://databox.com/what-is-pages-per-session-and-how-do-i-improve-it)
3. [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages)
4. [HockeyStack – Content Influence](https://www.hockeystack.com/lab-blog-posts/content-influence-in-the-buyer-journey)
5. [HockeyStack – Interactive Demos](https://www.hockeystack.com/lab-blog-posts/do-interactive-demos-work)
6. [Unbounce – SaaS Conversion Rates](https://unbounce.com/conversion-benchmark-report/saas-conversion-rate/)
7. [Unbounce – Methodology](https://unbounce.com/conversion-benchmark-report/methodology/)
8. [Contentsquare – Benchmark Explorer](https://csquad.contentsquare.com/benchmarks-explorer)
9. [CrispStats – Scroll Depth Tracking](https://crispstats.com/blog/scroll-depth-tracking)
10. [ConversionBench – SaaS Engagement](https://conversionbench.com/industry/saas/engagement)
11. [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/)
12. [Interact – Quiz Conversion Rate Report](https://www.tryinteract.com/blog/quiz-conversion-rate-report/?cq_net=g)
13. [Interact – Quiz Length and Conversions](https://help.tryinteract.com/en/articles/10752954-how-many-questions-should-my-quiz-have-to-maximize-conversions)
14. [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites)
15. [MarketingSherpa – Website Optimization Benchmark Report](https://content.marketingsherpa.com/data/public/reports/benchmark-reports/BMR-Website_Optimization_Benchmark_Report.pdf#page=80)
16. [Search Engine Journal – Microsites and Dips in Traffic](https://www.searchenginejournal.com/ask-an-seo-microsites-dips-traffic/453893/)
17. [Search Engine Journal – Multi-Site SEO Case Study](https://www.searchenginejournal.com/how-we-did-it-mastering-multi-site-seo-case-study/528621/)
18. [Chili Piper – Demo Form Conversion Rate Benchmark Report](https://www.chilipiper.com/post/form-conversion-rate-benchmark-report)
19. [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35)
20. [Norwest – 2025 B2B Benchmark Report (PDF)](https://8560290.fs1.hubspotusercontent-na1.net/hubfs/8560290/PDFs/Norwest-2025-B2B-Benchmark-Report.pdf#page=15)
21. [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark)
22. [Dreamdata – B2B GTM Benchmarks 2024](https://dreamdata.io/blog/b2b-go-to-market-benchmarks-2024)
23. [First Page Sage – Conversion Rate Benchmarks](https://firstpagesage.com/seo-blog/conversion-rate-benchmarks/)
24. [First Page Sage – B2B SaaS Funnel Conversion Benchmarks](https://firstpagesage.com/seo-blog/b2b-saas-funnel-conversion-benchmarks-fc/)
