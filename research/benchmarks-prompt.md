# Benchmarks research prompt

Prompt for ChatGPT Deep research (High effort), written by Claude Code, used to find industry benchmarks for the metrics and
thresholds in [decisions.md](../decisions.md), section 6.

```
I need industry benchmarks to set expected values and kill thresholds for a new website, before it is built.

Context
- An educational microsite that explains what a "data product" is, in the data mesh sense: data owned by the team that creates it and served to other teams as a product, with documentation, quality guarantees and a named owner.
- It is run by a B2B company that sells software and services for data products to large enterprises. The microsite is a separate website from the company's main product site.
- Primary audience: managers at large companies who have problems with their data and either decide on purchases or can start a buying process. Secondary audience: developers and data practitioners who have heard the term.
- Funnel: visitor lands on the microsite's landing page, engages with an interactive element (a small game or quiz), opens other pages on the microsite, clicks through to the separate product site, requests a demo, and months later, through sales, buys a licence.
- Sales motion: enterprise and sales-led. There is no self-serve purchase; the web conversion is a demo request.

What I need, per metric
For each metric below, find published benchmarks and give a range (median and, where available, 25th and 75th percentile), plus the source.
1. Landing page engagement for B2B or B2B SaaS content and educational pages: bounce rate or GA4 engagement rate, average engagement time, and scroll depth (share of visitors reaching 25, 50, 75 and 100 percent of the page).
2. Interactive content on B2B sites (quizzes, assessments, calculators, games): share of visitors who start the interaction, completion rate, and its effect on click-through compared with static content.
3. Click-through from a landing page to other pages on the same site: pages per session and share of visitors who view a second page.
4. Click-through from a separate content or educational site (microsite, community site, educational hub) to the vendor's main product site. If there is data comparing separate microsites with content hosted on the main domain, include it.
5. Demo request conversion rate for B2B SaaS: site-wide visitor-to-demo, and specifically from content, educational or top-of-funnel traffic. Prefer data for data infrastructure, data quality, analytics or developer tools sold to enterprises.
6. Demo-to-closed-won rate and typical sales cycle length for enterprise B2B software in that category. If the data is split by annual contract value, show the enterprise segment.
7. Overall visitor-to-customer rate for top-of-funnel content traffic in enterprise B2B SaaS.

Source rules
- Prefer data from 2023 to 2026, and state the year of each number.
- Prefer primary data with a stated sample size or methodology: aggregated benchmarks from analytics vendors, industry reports, published studies. Mark numbers from vendor marketing pages or blog posts without methodology as low confidence.
- Note differences in metric definitions (for example, Universal Analytics bounce rate vs GA4 engagement rate) and do not mix them in one range.
- If you can't find reliable data for a metric, say so explicitly. Do not estimate a number and present it as a benchmark.
- Link every source.

Output
1. One table per metric with these columns: metric definition, benchmark range, segment the data covers, year, sample size or methodology, source link, confidence (high, medium or low).
2. A short note on how much these numbers should be adjusted for a separate educational microsite (one extra click and one extra site between the content and the demo form) compared with content on the main product site, with whatever evidence exists.
3. A proposed set of thresholds for this microsite, per funnel step: expected value, "better than expected", and kill threshold (the value below which the page should be reworked or shut down). Show which benchmark each threshold comes from and how you adjusted it.
```
