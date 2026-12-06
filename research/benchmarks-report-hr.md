# Industrijski benchmarkovi i pragovi za edukativni B2B “data product” microsite

## Sažetak nalaza

Najčvršći benchmarkovi postoje za **opće ponašanje na B2B/SaaS webovima, conversion na SaaS landing pageovima i enterprise prodajni funnel**. Za specifične korake koji su ključni baš za tvoj koncept — scroll na 25/50/75/100%, “microsite → glavni product site” CTR i “TOFU edukativni posjetitelj → customer” — kvalitetni industrijski benchmarkovi praktički ne postoje. Za te metrike treba koristiti eksplicitno označene **proxyje ili planning hypotheses**, ne “industry averages”. [Unbounce – Methodology](https://unbounce.com/conversion-benchmark-report/methodology/); [Interact – Quiz Conversion Rate Report](https://www.tryinteract.com/blog/quiz-conversion-rate-report/?cq_net=g); [HockeyStack – Content Influence](https://www.hockeystack.com/lab-blog-posts/content-influence-in-the-buyer-journey)

Najupotrebljiviji empirijski anchor za engagement je Databoxov SaaS uzorak iz rujna 2024.: GA4 engagement rate 52,93%, GA4 bounce 48,27% i prosječno trajanje sesije 2:34. Databox te metrike izvještava kao zasebne medijane; zato bounce i engagement ovdje ne treba mehanički tretirati kao dva kraja istog uzorka, iako su u GA4 definicijski povezani. [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry)

Za komercijalni dio funnela, HockeyStackov uzorak od 31 milijun unique posjetitelja na 80 B2B SaaS stranica daje prosječni **high-intent form conversion od 1,1% po unique visitoru**. Njihov “MQL” nije klasični marketing MQL nego demo/pricing/contact hand-raiser. Demo stranice same konvertiraju oko 5,5%, ali ih posjeti samo mali podskup ukupne publike. [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages)

Za enterprise prodaju benchmarkovi se jako mijenjaju ovisno o definiciji početka funnela. Bridge Group za 2024. nalazi median opportunity win rate od 19% ukupno i 16% za $100k+ ACV, uz sales cycle od 7,7 mjeseci za $100k–250k i 9 mjeseci za $250k+. Noviji Norwest 2025 nalazi prosjek od približno 6,7 mjeseci za $100k–500k ACV i 8,8 mjeseci iznad $500k, dok Revspire 2026 nalazi median 90 dana od opportunity creation do closed-won za $50k+, s p25/p75 od 45/150 dana. Razlika je velikim dijelom posljedica različitih kohorti i definicija. [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Norwest – 2025 B2B Benchmark Report (PDF)](https://8560290.fs1.hubspotusercontent-na1.net/hubfs/8560290/PDFs/Norwest-2025-B2B-Benchmark-Report.pdf#page=15); [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark)

Najvažnija implikacija za “kill” odluke jest da **ne treba ubijati microsite prema customer conversionu u prvih nekoliko mjeseci**. Enterprise kupovni ciklusi traju mjesecima, a Dreamdata je za B2B SaaS 2024. našao prosječno 95 dana samo od SQL-a do closed-won i 62 touchpointa kroz najmanje tri kanala. [Dreamdata – B2B GTM Benchmarks 2024](https://dreamdata.io/blog/b2b-go-to-market-benchmarks-2024)

## Landing-page engagement

### Metrika jedan

| Definicija metrike | Benchmark raspon | Segment | Godina | Uzorak / metodologija | Izvor | Pouzdanost |
|---|---:|---|---:|---|---|---|
| **GA4 engagement rate**: engaged sessions / sessions; engaged session traje >10 s, ima ≥2 page/screen viewa ili key event | **Median 52,93%**; p25/p75 nisu objavljeni | SaaS | 2024 | Databox benchmark podaci, rujan 2024.; industrijski presjek GA4 klijenata | [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry) | **Visoka** za opći SaaS |
| **GA4 bounce rate** | **Median 48,27%**; p25/p75 nisu objavljeni | SaaS | 2024 | Isti Databox benchmark framework, ali metriku treba čitati zasebno od engagement-rate tablice | [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry) | **Visoka** |
| **Average session duration** | **Median 2:34** | SaaS | 2024 | Databox, GA4 | [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry) | **Visoka**, ali nije isto što i GA4 “average engagement time” |
| B2B SaaS bounce/session duration/page depth | Bounce **59%**, duration **2:35**, pages/session **2,62** — prosjeci, ne medijani | B2B SaaS, $5M–$1B ARR; ACV $5k–120k | 2025 | 31M unique posjetitelja, 80 B2B SaaS kompanija | [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) | **Visoka** za B2B SaaS site-wide |
| GA4 engagement time po content formatu | Static landing **0,8–1,5 min**; interactive quiz **3,5–5,5 min**; calculator **4–7 min** | Interactive-content korisnici | 2024–26 | Outgrow navodi analizu 10.000+ aktivnih interactive experiences | [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) | **Srednja/niska**; vendor platform |
| Average scroll rate | Contentsquare mjeri scroll kao kontinuiranu stopu; 2025 benchmark temeljen na 90B sessions / 6.000 sites. Nema pouzdanih B2B p25/p50/p75 milestonea za 25/50/75/100% | Cross-industry | Q4 2024 | 90B sessions, 389B pageviews, 6.000 webova | [Contentsquare – Benchmark Explorer](https://csquad.contentsquare.com/benchmarks-explorer) | **Visoka** za metodologiju; **nije dovoljan** za tražene milestonee |

Za **udio posjetitelja koji dosegnu 25%, 50%, 75% i 100% stranice nisam našao recentan, kvalitetan B2B/SaaS benchmark s objavljenim uzorkom**. To je važan “no benchmark” rezultat, ne rupa koju treba popuniti procjenom. Čak se i scroll metrike bitno mijenjaju s visinom viewporta, duljinom stranice i načinom implementacije mjerenja. Contentsquare ima ogroman uzorak, ali objavljuje aggregate scroll rate, ne traženu milestone distribuciju. [Contentsquare – Benchmark Explorer](https://csquad.contentsquare.com/benchmarks-explorer); [CrispStats – Scroll Depth Tracking](https://crispstats.com/blog/scroll-depth-tracking)

GA4 “average engagement time” i “average session duration” također nisu ista stvar. Za pre-launch target bih zato koristio **engagement rate kao primarni standardizirani KPI**, a engagement time tek nakon što microsite prikupi vlastitu baseline kohortu. [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry); [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/)

## Interakcija i nastavak kroz microsite

### Metrika dva

| Definicija metrike | Benchmark raspon | Segment | Godina | Uzorak / metodologija | Izvor | Pouzdanost |
|---|---:|---|---:|---|---|---|
| **Start rate**: visitor → započinje interactive element | Outgrow: **30–50% “average”; 50–70%+ top performer** | Interactive content, mixed | 2026 | Vendor platform; 10.000+ experiences 2024–26 za industry cuts | [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) | **Srednja/niska** |
| **Quiz start → finish** | **65% prosjek** | Interact quizzes | 2026 | Aggregate platform performance; lifetime platform >100M leads; period-specific N nije objavljen | [Interact – Quiz Conversion Rate Report](https://www.tryinteract.com/blog/quiz-conversion-rate-report/?cq_net=g) | **Srednja** |
| Top-performing quiz start → finish | **70% prosjek** | Top Interact quizzes | 2026 | Quizzes s >10M completions/takes | [Interact – Quiz Length and Conversions](https://help.tryinteract.com/en/articles/10752954-how-many-questions-should-my-quiz-have-to-maximize-conversions) | **Srednja** |
| B2B SaaS interactive completion | **62% median** | B2B SaaS | 2024–26 | Outgrow: 10.000+ experiences; industry medians | [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) | **Srednja** |
| B2B assessment / maturity audit completion | **25–45%** | Dulji B2B assessmenti | 2026 | Outgrow platform benchmark | [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) | **Niska/srednja** |
| Interactive engagement → website conversion | Website form conversion **1,8%** među posjetiteljima koji su koristili interactive demo vs **1,1%** ukupno; oko **+63% relative lift** | B2B SaaS, $30M–500M ARR, ACV $15k–80k | 2025 | 24 kompanije; observational, nije randomizirani eksperiment | [HockeyStack – Interactive Demos](https://www.hockeystack.com/lab-blog-posts/do-interactive-demos-work) | **Srednja** |
| Interactive content vs static content CTR | **Nema kvalitetnog recentnog horizontalnog B2B benchmarka** koji kontrolira traffic source i offer | — | — | — | — | — |

Interactova brojka od 65% je **completion među starterima**, ne među svim landing-page visitorima. Outgrowov start-rate je visitor → start. Ta dva broja stoga ne treba množiti i predstavljati kao jedinstveni empirijski funnel iz iste populacije. [Interact – Quiz Conversion Rate Report](https://www.tryinteract.com/blog/quiz-conversion-rate-report/?cq_net=g); [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/)

HockeyStackov +63% uplift je koristan kao dokaz da interakcija može označavati posjetitelje veće namjere, ali nije dokaz da je interactive experience uzrokovao uplift: ljudi koji sami odluče koristiti demo vjerojatno su već zainteresiraniji. [HockeyStack – Interactive Demos](https://www.hockeystack.com/lab-blog-posts/do-interactive-demos-work)

### Metrika tri

| Definicija metrike | Benchmark raspon | Segment | Godina | Uzorak / metodologija | Izvor | Pouzdanost |
|---|---:|---|---:|---|---|---|
| Pages/session | **2,62 prosjek** | B2B SaaS | 2025 | 31M unique visitors / 80 kompanija | [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) | **Visoka** |
| Pages/session | **1,9 median** | B2B | raniji benchmark, još javno citiran | >800 kompanija | [Databox – Pages per Session](https://databox.com/what-is-pages-per-session-and-how-do-i-improve-it) | **Srednja**, stariji |
| SaaS pages/session, izvedeni percentili | p25 **2,2**; p50 **3,8**; p75 **6,5** | SaaS | 2024 | Secondary derivation iz Contentsquare podataka; nije primarno objavljena SaaS percentile tablica | [ConversionBench – SaaS Engagement](https://conversionbench.com/industry/saas/engagement) | **Srednja/niska** |
| Share visitors koji viewaju drugu stranicu | **Nema čvrstog recentnog primarnog B2B benchmarka** s ovom točno definiranom metrikom | — | — | — | — | — |

Ne bih iz prosječnog pages/session pokušavao rekonstruirati “second-page rate”; to bi upravo napravilo problem koji si naveo u zahtjevu. Contentsquare definira svoj bounce kao posjet s jednom stranicom, ali dostupni B2B/SaaS percentili koje sam našao dolaze kroz sekundarnu derivaciju, pa ih ne bih predstavio kao high-confidence benchmark. [Contentsquare – Benchmark Explorer](https://csquad.contentsquare.com/benchmarks-explorer); [ConversionBench – SaaS Engagement](https://conversionbench.com/industry/saas/engagement)

## Cross-site prijelaz i demo conversion

### Metrika četiri

| Definicija metrike | Benchmark raspon | Segment | Godina | Uzorak / metodologija | Izvor | Pouzdanost |
|---|---:|---|---:|---|---|---|
| Educational microsite → vendor main site CTR | **Nema recentnog pouzdanog industrijskog benchmarka** | B2B | — | Nisam našao primarni multi-company dataset | — | — |
| Vendor navodi cilj | **15–30%** microsite visitors → main site | B2B pain-point microsites | 2026 | Nema objavljenog uzorka/metodologije | [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites) | **Niska** |
| Opći SaaS web clickthrough | **19%** | Software/SaaS | 2012 | MarketingSherpa survey | [MarketingSherpa – Website Optimization Benchmark Report](https://content.marketingsherpa.com/data/public/reports/benchmark-reports/BMR-Website_Optimization_Benchmark_Report.pdf#page=80) | **Niska za današnju upotrebu** |
| Separate domain vs main-domain content | Kvalitetan kvantitativni conversion benchmark **nije pronađen**; postoje SEO case studies/preporuke da odvojeni domain mora sam graditi authority | SEO/multisite | 2022–24 | Case-study / practitioner evidence | [Search Engine Journal – Microsites and Dips in Traffic](https://www.searchenginejournal.com/ask-an-seo-microsites-dips-traffic/453893/); [Search Engine Journal – Multi-Site SEO Case Study](https://www.searchenginejournal.com/how-we-did-it-mastering-multi-site-seo-case-study/528621/) | **Niska/srednja** |

Za ovu metriku nema dovoljno dobrog evidencea da bih 15–30% nazvao benchmarkom. To je najbolji recentni vendor claim koji sam našao, ali nema transparentan sample; koristio bih ga samo kao **slabi proxy za planiranje**, nikad kao kill threshold sam po sebi. [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites)

Što se tiče posebnog domaina, dokaz je jači za **SEO downside** nego za conversion downside: novi domain nema postojeće authority/signale glavnog domaina, a multisite strategije zahtijevaju dodatnu optimizaciju i linking. Nisam našao kontroliranu B2B studiju koja kaže, primjerice, da “extra domain smanjuje demo conversion za X%”. [Search Engine Journal – Microsites and Dips in Traffic](https://www.searchenginejournal.com/ask-an-seo-microsites-dips-traffic/453893/); [Search Engine Journal – Multi-Site SEO Case Study](https://www.searchenginejournal.com/how-we-did-it-mastering-multi-site-seo-case-study/528621/)

### Metrika pet

| Definicija metrike | Benchmark raspon | Segment | Godina | Uzorak / metodologija | Izvor | Pouzdanost |
|---|---:|---|---:|---|---|---|
| Unique website visitor → high-intent form submission | **1,1% average** | B2B SaaS | 2025 | 31M visitors, 80 companies; demo/pricing/contact forms | [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) | **Visoka** |
| Demo-page visitor → demo/contact submission | **5,5% average** | B2B SaaS | 2025 | Isti dataset | [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) | **Visoka** |
| SaaS landing-page conversion, bilo koji goal | **3,8% median**; data/infrastructure **3,3% median** | SaaS / data & infrastructure | 2023–24 | 464M unique visitors, 57M conversions, 41k landing pages | [Unbounce – SaaS Conversion Rates](https://unbounce.com/conversion-benchmark-report/saas-conversion-rate/); [Unbounce – Methodology](https://unbounce.com/conversion-benchmark-report/methodology/) | **Visoka**, ali **nije demo-specific** |
| Form submission → booked demo | oko **30% bez instant scheduling**, **66,7% s schedulingom** | Mostly B2B | 2024 data, report 2025 | ~4M form submissions kroz Chili Piper customer base | [Chili Piper – Demo Form Conversion Rate Benchmark Report](https://www.chilipiper.com/post/form-conversion-rate-benchmark-report) | **Visoka** za taj korak |
| Content-reader → demo request | **Nema čistog benchmarka po posjetitelju** | B2B SaaS content | 2026 | HockeyStack pokazuje consumption patterns, ne standalone visitor→demo rate | [HockeyStack – Content Influence](https://www.hockeystack.com/lab-blog-posts/content-influence-in-the-buyer-journey) | — |

Unbounceovih 3,8%, odnosno 3,3% za data/infrastructure, **ne smije se zvati demo conversionom**: “conversion” u tom datasetu može biti demo, trial, webinar ili gated download. Za enterprise demo planiranje je HockeyStackovih 1,1% whole-site high-intent form submissions puno bliži denominatoru koji trebaš. [Unbounce – SaaS Conversion Rates](https://unbounce.com/conversion-benchmark-report/saas-conversion-rate/); [Unbounce – Methodology](https://unbounce.com/conversion-benchmark-report/methodology/); [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages)

Za TOFU content promet nema dovoljno čistog published benchmarka “content visitor → demo”. HockeyStack 2026 daje koristan ponašajni signal: prije high-intent form submissiona prospekt u prosjeku pročita 4,28 content stranica, a 64% budućih MQL-ova pročita 2–5 komada sadržaja u prethodnih 60 dana. To je **content-assistance evidence**, ne conversion-rate benchmark. [HockeyStack – Content Influence](https://www.hockeystack.com/lab-blog-posts/content-influence-in-the-buyer-journey)

## Enterprise sales i krajnji customer conversion

### Metrika šest

| Definicija metrike | Benchmark raspon | Segment | Godina | Uzorak / metodologija | Izvor | Pouzdanost |
|---|---:|---|---:|---|---|---|
| Opportunity → closed-won | **19% median ukupno; 16% za $100k+ ACV** | SaaS AE teams | 2024 | Bridge Group SaaS AE study | [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35) | **Visoka** |
| Closed-opportunity win rate | **30% za $100k–500k i 30% za $500k+** | B2B SaaS | 2026 | ~40 B2B companies, Oct 2025–Sep 2026; won/(won+lost) | [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark) | **Srednja/visoka** |
| Sales cycle $100k–250k | **7,7 mjeseci** | SaaS | 2024 | Bridge Group | [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35) | **Visoka** |
| Sales cycle $250k+ | **9,0 mjeseci** | SaaS | 2024 | Bridge Group | [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35) | **Visoka** |
| Sales cycle $100k–500k | **6,7 mjeseci average** | B2B | 2025 | Norwest B2B survey | [Norwest – 2025 B2B Benchmark Report (PDF)](https://8560290.fs1.hubspotusercontent-na1.net/hubfs/8560290/PDFs/Norwest-2025-B2B-Benchmark-Report.pdf#page=15) | **Visoka** |
| Sales cycle >$500k | **8,8 mjeseci average** | B2B | 2025 | Norwest | [Norwest – 2025 B2B Benchmark Report (PDF)](https://8560290.fs1.hubspotusercontent-na1.net/hubfs/8560290/PDFs/Norwest-2025-B2B-Benchmark-Report.pdf#page=15) | **Visoka** |
| Opportunity creation → closed-won, >$50k | **p25 45 d / median 90 d / p75 150 d** | B2B SaaS | 2026 | ~40 companies, CRM opportunities | [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark) | **Srednja/visoka** |
| Demo request → closed-won | **Nema dovoljno kvalitetnog enterprise benchmarka s konzistentnom definicijom “demo request”** | — | — | Public sources najčešće počinju na booked demo, SQL ili opportunity | — | — |

Naizgled velika razlika između 90 dana kod Revspirea i 6–9 mjeseci kod Bridge Group/Norwesta nije nužno kontradikcija. Revspire mjeri **opportunity-created → won**, dok neki company-reported sales-cycle benchmarkovi uključuju raniji dio procesa ili koriste drugačiji CRM stage definition. [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark); [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Norwest – 2025 B2B Benchmark Report (PDF)](https://8560290.fs1.hubspotusercontent-na1.net/hubfs/8560290/PDFs/Norwest-2025-B2B-Benchmark-Report.pdf#page=15)

Zato za ovaj microsite ne bih postavljao “demo → sale” KPI bez tri odvojena denominatora: **demo request → booked meeting**, **held/qualified meeting → opportunity**, i **opportunity → closed-won**. Chili Piper daje dobar benchmark samo za prvi od ta tri koraka; Bridge Group i Revspire daju dobar benchmark za zadnji. [Chili Piper – Demo Form Conversion Rate Benchmark Report](https://www.chilipiper.com/post/form-conversion-rate-benchmark-report); [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark)

### Metrika sedam

| Definicija metrike | Benchmark raspon | Segment | Godina | Uzorak / metodologija | Izvor | Pouzdanost |
|---|---:|---|---:|---|---|---|
| Organic visitor → MQL → customer | Google organic: **1,9% visitor→lead**, **13,6% lead→customer**, odnosno **2,6 customers / 1.000 visitors = 0,26%** | Mixed client base / B2B-heavy professional marketing sample | 2025–26 | 221 client websites, >3,8B sessions za traffic-source study | [First Page Sage – Conversion Rate Benchmarks](https://firstpagesage.com/seo-blog/conversion-rate-benchmarks/) | **Srednja** |
| B2B SaaS SEO funnel | SEO visitor→lead **2,1%**, zatim multi-stage SaaS funnel rates | B2B SaaS | 2025 | 50+ B2B SaaS clients kroz desetljeće | [First Page Sage – B2B SaaS Funnel Conversion Benchmarks](https://firstpagesage.com/seo-blog/b2b-saas-funnel-conversion-benchmarks-fc/) | **Srednja/niska** |
| TOFU educational content visitor → customer, enterprise SaaS | **Nema pouzdanog direct benchmarka** | — | — | — | — | — |

First Page Sageovih 0,26% Google-organic visitor→customer je korisna **main-site organic proxy**, ali nije čisti “educational content traffic → customer” benchmark i njihov uzorak dolazi iz vlastite klijentske baze. Za tvoj slučaj očekivao bih da direct microsite visitor→customer bude materijalno niži zbog dodatnog prijelaza na drugi domain i enterprise funnel frikcije, ali veličina tog pada nije empirijski poznata. [First Page Sage – Conversion Rate Benchmarks](https://firstpagesage.com/seo-blog/conversion-rate-benchmarks/)

## Koliko korigirati zbog zasebnog micrositea

Dokaz za točan conversion penalty zasebnog domaina je slab. Zato **ne bih primijenio univerzalni “minus 20%” ili “minus 30%” na sve benchmarkove**. Takva brojka ne postoji u kvalitetnoj literaturi koju sam našao. [Search Engine Journal – Microsites and Dips in Traffic](https://www.searchenginejournal.com/ask-an-seo-microsites-dips-traffic/453893/); [Search Engine Journal – Multi-Site SEO Case Study](https://www.searchenginejournal.com/how-we-did-it-mastering-multi-site-seo-case-study/528621/)

Korekcija ima smisla samo tamo gdje microsite arhitektura izravno dodaje korak. Engagement unutar micrositea — engagement rate, quiz starts, completion, scroll — ne treba kažnjavati zbog drugog domaina. **Microsite → product-site CTR** je zaseban funnel stage koji treba mjeriti zasebno. Tek nakon tog prijelaza treba koristiti product-site demo benchmark. To čuva denominatore i sprječava da se “extra click” sakrije u nekoj proizvoljnoj korekciji. [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages); [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites)

Postoji i mogući SEO trošak: novi domain ne nasljeđuje postojeći authority glavnog product domaina, pa mu je organsko stjecanje publike teže nego da se isti sadržaj nalazi kao `/data-products/` na etabliranom sajtu. Kvalitetniji recentni dokazi tu su uglavnom SEO case studies, ne randomizirani conversion eksperimenti. [Search Engine Journal – Microsites and Dips in Traffic](https://www.searchenginejournal.com/ask-an-seo-microsites-dips-traffic/453893/); [Search Engine Journal – Multi-Site SEO Case Study](https://www.searchenginejournal.com/how-we-did-it-mastering-multi-site-seo-case-study/528621/)

Zato bih microsite analizirao kao **dva sustava spojena outbound linkom**, ne kao jedan site kojemu je conversion benchmark jednostavno snižen: `microsite traffic → microsite engagement → interactive start → interactive finish → internal exploration → product-site click → product-site high-intent form → booked meeting → opportunity → closed-won`.

## Preporučeni pragovi za ovaj microsite

Sljedeći pragovi namjerno razlikuju **empirijski benchmark**, **izvedenu vrijednost** i **planning hypothesis**. “Kill threshold” ovdje znači “rework ili zaustavi distribuciju dok se ne popravi”, ne nužno trajno ugasi cijeli projekt.

| Funnel korak | Expected | Better than expected | Kill / rework threshold | Osnova i prilagodba | Status |
|---|---:|---:|---:|---|---|
| **GA4 engagement rate landing pagea** | **50–55%** | **>60%** | **<40%** | SaaS median 52,93%; bez microsite discounta | **Empirijski anchor** [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry) |
| **Average engaged/content time** | **60–90 s** | **>120 s** | **<45 s** | Interactive/static vendor benchmarki + opći SaaS duration; ne izjednačavati sa session durationom | **Provisional hypothesis** [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/); [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry) |
| **Scroll 25%** | **Ne postavljati industry target prije launch-a** | — | — | Nema pouzdanog B2B milestone benchmarka | **Baseline-first** [Contentsquare – Benchmark Explorer](https://csquad.contentsquare.com/benchmarks-explorer) |
| **Scroll 50/75/100%** | **Ne postavljati kao industry benchmark** | — | — | Isto; nakon 1.000+ sessions postavi vlastite cohort percentiles | **Baseline-first** [Contentsquare – Benchmark Explorer](https://csquad.contentsquare.com/benchmarks-explorer); [CrispStats – Scroll Depth Tracking](https://crispstats.com/blog/scroll-depth-tracking) |
| **Visitor → interactive start** | **30–45%** | **>50%** | **<20%** | Outgrow “average” 30–50%; spušten gornji očekivani rub jer je enterprise educational traffic manje quiz-intent nego campaign traffic | **Provisional, vendor-derived** [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) |
| **Interactive start → completion** | **55–65%** | **>70%** | **<40%** | Interact 65%, Outgrow B2B SaaS 62%; quiz/game, ne dugi maturity assessment | **Srednje jak benchmark** [Interact – Quiz Conversion Rate Report](https://www.tryinteract.com/blog/quiz-conversion-rate-report/?cq_net=g); [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/) |
| **Microsite visitor → druga microsite stranica** | **40–50%** | **>55–60%** | **<30%** | B2B pages/session i bounce proxyji; ne tvrdim da je izvedeno iz mean pages/session | **Provisional hypothesis** [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages); [Databox – Pages per Session](https://databox.com/what-is-pages-per-session-and-how-do-i-improve-it) |
| **Microsite visitor → product-site click** | **10–15%** | **>20%** | **<5%** | 15–30% vendor claim namjerno haircutan zbog slabe metodologije | **Niskopouzdana planning hypothesis** [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites) |
| **Product-site visitor iz micrositea → high-intent form** | **1–2%** | **>2,5%** | **<0,5%** | 1,1% whole-site B2B SaaS benchmark; kvalificiran cross-site click može biti viši, ali to je hipoteza | **Empirical anchor + hypothesis** [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) |
| **Microsite visitor → demo/contact form** | **0,10–0,30%** | **>0,4%** | **<0,05%** | Izvedeno iz 10–15% product click × ~1–2% form conversion; nije industrijski benchmark | **Derived planning range** [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites); [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) |
| **Demo form → booked meeting** | **30–40%** | **>55–60%** | **<20%** | Chili Piper ~30% bez instant scheduling; 66,7% sa schedulerom | **Empirijski benchmark** [Chili Piper – Demo Form Conversion Rate Benchmark Report](https://www.chilipiper.com/post/form-conversion-rate-benchmark-report) |
| **High-intent form → opportunity** | **10–18%** | **>20%** | **<8%** | HockeyStack pricing-form→pipeline 10,31–17,50%; nije demo-only | **Proxy** [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages) |
| **Opportunity → closed-won** | **16–30%** | **>30%** | **<12–15%** | Bridge Group $100k+ 16%; Revspire enterprise-size 30% | **Empirijski range, različite kohorte** [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark) |
| **Microsite visitor → customer** | **~0,002–0,012%** kao order-of-magnitude model | **>0,02%** | **Ne koristiti kao rani kill KPI** | Izvedeno iz cross-site CTR × 1,1% form rate × 10–18% pipeline × 16–30% win; nije benchmark | **Derived planning model** [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages); [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark) |

Ovaj zadnji raspon ilustrira zašto je customer conversion loš rani kill signal. Ako je stvarna stopa primjerice 0,01%, treba ti približno **10.000 microsite visitora za očekivanje jednog customer eventa**, a zatim još moraš čekati mjesecima da cohort sazrije. To je aritmetička posljedica gore navedenih koraka, ne zaseban industrijski benchmark. [HockeyStack – Pricing, Demo and Case Study Pages](https://www.hockeystack.com/lab-blog-posts/state-of-pricing-demo-case-study-pages); [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark)

Za odluke bih koristio tri horizonta. Na **~1.000 landing sessions** već se razumno može suditi o engagement rateu, start rateu, completionu i outbound CTR-u; kod proporcije oko 50%, standardna pogreška na n=1.000 je oko 1,6 postotnih bodova, odnosno približno ±3,1 pp za jednostavni 95% interval. To je statistički izračun, ne industrijski benchmark. Na **50–100 demo requestova** može se početi procjenjivati form→meeting i form→opportunity, ali s još uvijek širokim intervalima. Za closed-won rezultat enterprise kohortu treba pustiti da sazrije najmanje kroz normalni sales-cycle window; s obzirom na 45–150 dana p25–p75 od opportunity creation do win u Revspireu i 6–9 mjeseci u Bridge Group/Norwest enterprise kohortama, ranu “kill” odluku po revenueu prije otprilike 9–12 mjeseci ne bih smatrao statistički ni poslovno pouzdanom. [Revspire – Win Rate and Sales Cycle](https://www.revspire.io/research/b2b-saas-win-rate-sales-cycle-benchmark); [Bridge Group – SaaS AE Metrics (PDF)](https://www.cfodesk.co.il/wp-content/uploads/2023/09/SaaS_AE_Metrics.pdf#page=35); [Norwest – 2025 B2B Benchmark Report (PDF)](https://8560290.fs1.hubspotusercontent-na1.net/hubfs/8560290/PDFs/Norwest-2025-B2B-Benchmark-Report.pdf#page=15)

Najčvršći pre-launch scorecard zato bih sveo na četiri rane metrike: **≥50% GA4 engagement, ≥30% interactive start, ≥55% start→completion i ≥10% microsite→product click**. Prve tri imaju razuman empirijski ili platform benchmark; četvrta je namjerno označena kao hipoteza koju treba zamijeniti vlastitim baselineom čim se skupi dovoljno prometa. Revenue treba tretirati kao kasni validation metric, ne kao početni page-level kill criterion. [Databox – Content Marketing Benchmarks](https://databox.com/content-marketing-benchmarks-by-industry); [Interact – Quiz Conversion Rate Report](https://www.tryinteract.com/blog/quiz-conversion-rate-report/?cq_net=g); [Outgrow – User Engagement Benchmarks](https://outgrow.co/blog/user-engagement-benchmarks/); [Vibeline – Pain Point Microsites](https://vibeline.io/gtm-plays/pain-point-microsites)

## Popis izvora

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
