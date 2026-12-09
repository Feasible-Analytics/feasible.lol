---
# Created: 2026-12-09
# Copyright (c) 2026 Cloudmanic Labs, LLC. All rights reserved.
title: "Matomo alternatives, compared"
seotitle: "Matomo alternatives: eight tools and what each costs"
description: "Eight Matomo alternatives with their published prices at 100k and 1M a month, next to Matomo's own, plus licenses and limits. We make one of them."
lede: "Eight tools that count your traffic, what each one costs next to Matomo, and how to turn your pageviews into Matomo hits."
kicker: "ROUNDUP"
weight: 30
wide: true
lastmod: 2026-12-09
checked: 2026-12-09
faq:
  - q: "What are some open source alternatives to Matomo?"
    a: "Umami (MIT), Plausible Community Edition (AGPL-3.0), GoatCounter (a modified EUPL-1.2) and Feasible (AGPL-3.0), which we make. All four are free to run on your own server. Umami's license is the most permissive of them, and Feasible's self-hosted build has every feature the hosted one does."
  - q: "How much is Matomo?"
    a: "Matomo Cloud starts at $26 a month for 50,000 hits and costs $204 a month, or $2,040 a year, for a million. Matomo On-Premise is free to download, and its premium plugin bundles start at $3,300 a year. Prices from Matomo's pricing page on December 9, 2026."
  - q: "Is Matomo free?"
    a: "The On-Premise core is, under GPL-3.0, if you run it on your own server. Funnels, heatmaps, session recording, form analytics and A/B testing are paid bundles or plugins there. Matomo Cloud is paid, with a free trial that doesn't need a card."
  - q: "How many hits will my site use in Matomo?"
    a: "Matomo's own FAQ says its users average 110 to 120 hits for every 100 pageviews. Our site came in at 111 per 100 between September 1 and December 8, 2026. Every event, download, outbound click and site search adds one."
  - q: "What's the best alternative to Matomo?"
    a: "It depends on what you use Matomo for. For an MIT license, Umami. For EU hosting, Plausible. For a free personal site, GoatCounter. For the most reports at no cost, Google Analytics 4, which comes with a consent banner. For unlimited sites and users on one $99 price, Feasible, which we make. If you rely on heatmaps or session recording, stay on Matomo."
---

{{< callout title="A word about us before the table" >}}
We make Feasible, which is on this list. Every price below is the vendor's own
published figure, linked, and read on December 9, 2026. Where another tool, or
Matomo itself, is the better answer, we say so.
{{< /callout >}}

The Matomo alternatives worth a look are Plausible, Umami, Pirsch, Fathom, Simple Analytics, GoatCounter and Google Analytics 4, plus Feasible, which we make. At a million a month, every published price among them is lower than Matomo Cloud's $2,040 a year. Four of them are open source.

Matomo has earned its place. It's been shipping since 2007, and it does more than anything else here: heatmaps, session recording, A/B testing, roll-up reports, a tag manager, and an on-premise install you own outright.

If what you open each morning is traffic, sources, pages and goals, Matomo Cloud still charges you for the rest. And it charges by the hit.

## How much Matomo costs

Matomo Cloud is priced by hits a month. Its pricing page shows one tier at a time, so here's the whole ladder in the US dollars it shows US visitors:

| Hits a month | Billed monthly | Billed yearly |
|---|---:|---:|
| 50,000 | $26 a month | $260 a year |
| 100,000 | $42 | $420 |
| 300,000 | $85 | $850 |
| 600,000 | $139 | $1,390 |
| 1,000,000 | $204 | $2,040 |
| 2,000,000 | $399 | $3,990 |
| 5,000,000 | $975 | $9,750 |

From [matomo.org/pricing](https://matomo.org/pricing/), read December 9, 2026, before tax. Past 10 million hits, Matomo quotes a price.

Every Cloud tier includes 30 websites, 30 team members and all of Matomo's features. Data is stored in Europe, raw data is kept 24 months and reports forever, and the trial doesn't need a card. Go over your tier and the extra hits are billed at the tier's own rate: on the 100,000 plan, $4.20 a month for every 10,000 more.

**On-Premise is the version you run yourself.** The core is free under GPL-3.0. The premium features come in bundles, each one including the one above it:

| Bundle | A year | Users, hits a month | What it adds |
|---|---:|---|---|
| Community | Free | unlimited | the GPL-3.0 core |
| Team | $3,300 | 4, up to 5 million | funnels, heatmaps and session recording, form analytics, custom reports, users flow |
| Business | $17,400 | 20, up to 30 million | cohorts, multi-channel attribution, roll-up reporting, white label |
| Enterprise | $40,800 | 50, up to 100 million | A/B testing, SSO, crash analytics |

Billed month to month, those three are $330, $1,740 and $4,080. You also bring the server and keep the archiving job running, which [Feasible vs Matomo](/compare/matomo/#self-hosting) covers from Matomo's own docs.

## How many hits your pageviews make

A hit is each interaction Matomo's tracker records: a pageview, an event, a download, an outbound click, a site search. [Matomo's FAQ](https://matomo.org/faq/general/what-is-a-hit/) says its users average 110 to 120 hits for every 100 pageviews.

We checked that against our own site. From September 1 to December 8, 2026, feasible.lol recorded 1,228 pageviews, 89 clicks on outbound links and 51 other custom events. Counted Matomo's way, that's 1,368 hits, or 111 for every 100 pageviews. A marketing site like ours, with no file downloads and no site search to track, sits at the low end of the range. A docs site with both will run higher.

So add 10 to 20% to your pageviews and read that row. At 100,000 pageviews you send 110,000 to 120,000 hits, which is past the 100,000 tier: $42 a month plus $4.20 to $8.40 in overage.

One thing in Matomo's favor before you hold that against it. The other tools count events too. Plausible, Fathom, Pirsch, Simple Analytics, Umami and Feasible all bill a custom event the same as a pageview, and Feasible's tracker records outbound clicks and downloads as custom events by default. Our own meter read the same 1,368.

Your Matomo hit count is a fair starting point for what the tools below would count, a little lower if site searches are part of it. Umami adds every stored event property on top, and Pirsch adds a tenth of its session-extension events. What changes when you move is the price of each one.

## The Matomo alternatives, side by side

Annual USD, on yearly billing where it's offered, from each vendor's pricing page on December 9, 2026. Matomo Cloud is in the table so you can read across. **Check the "counts" column before comparing two prices.**

| Tool | 100k a month | 1M a month | Counts | Sites | Team | License |
|---|---|---|---|---|---|---|
| **Feasible** | **$99** | **$99** | pageviews + events | unlimited | unlimited | AGPL-3.0 |
| [Matomo Cloud](https://matomo.org/pricing/) | $420 | $2,040 | **hits** | 30 | 30 | GPL-3.0 (On-Premise) |
| [Umami Cloud Pro](https://umami.is/pricing) | $240 | $240 | events, each property counted | 20 | 10 | MIT |
| [Pirsch Standard](https://pirsch.io/pricing) | $120 | $540 | pageviews + events + 10% of session extensions | 50 | unlimited | closed |
| [Fathom](https://usefathom.com/pricing) | $150 | $600 | pageviews + events | 50; 75 at 1M | unlimited | closed |
| [Simple Analytics](https://www.simpleanalytics.com/pricing) | $200 | $600 | datapoints: pageviews + events | not stated | 1, then $20 a month each | closed |
| [Plausible Starter](https://plausible.io/#pricing) | $190 | $690 | pageviews + events | 1 | owner only | AGPL-3.0 (CE) |
| [Plausible Business](https://plausible.io/#pricing) | $390 | $1,390 | pageviews + events | 10 | 10 | AGPL-3.0 (CE) |
| [GoatCounter](https://www.goatcounter.com/) | $0 | not published | pageviews | - | - | EUPL-1.2 (modified) |
| Google Analytics 4 | $0 | $0 | events | unlimited | unlimited | closed |

Umami bills monthly only, so its figure is twelve months at $20. Plausible's Growth plan, $1,040 at a million, sits between Starter and Business, and Business is its first plan with funnels, custom properties and the Stats API. Licenses were read from each project's own `LICENSE` file the same day. For every vendor from 10,000 to 10 million a month, see [the full price ladder](/compare/pricing/).

## What each one is good for

### Plausible

A mature, carefully made product that's "made and hosted in the EU", in its own words. If Matomo Cloud's European hosting is why you picked it, Plausible keeps that. Starter is $690 a year at a million pageviews, and Business is $1,390. The self-hosted Community Edition is AGPL-3.0 and released twice a year, without funnels, user journeys, ecommerce revenue goals, SSO or the Sites API. [Plausible alternatives](/alternatives/plausible/) goes further into its plans.

### Umami

**MIT licensed, which is more permissive than Matomo's GPL-3.0 or our AGPL-3.0.** Self-hosted, it's free. Cloud Pro is $20 a month, billed monthly only, for a million events across 20 sites and 10 team members, with two years of history. Each stored event property counts as an event, so a custom event with three properties bills as four. The free Hobby plan covers one site and 100,000 events, kept six months.

### Pirsch

Of the smaller tools, Pirsch has the most of Matomo's extras. Standard is $540 a year at a million, with 50 sites, unlimited members and unlimited retention. Plus, $1,590 at a million, adds funnels, A/B testing, segmentation and unlimited sites, and Enterprise offers an on-premise install. The product is closed source.

### Fathom

EU data isolation, unlimited team members and unlimited retention on every plan. $150 a year at 100,000 pageviews and $600 at a million, with 75 sites at that tier. Closed source, and the trial is seven days with a card.

### Simple Analytics

$200 a year to 100,000 datapoints and $600 to a million, self-serve up to 2.5 million. One user is included and each extra is $20 a month. The free plan covers five sites and one user, with a month of history and a badge on your site. Closed source.

### GoatCounter

Free for what its author calls "reasonable public usage", with donations through GitHub Sponsors, and self-hostable under a modified EUPL-1.2. There's no published limit; sites sending millions of pageviews are asked to get in touch. It's a good fit for a personal site or a small project.

### Google Analytics 4

Free, and the deepest tool here after Matomo. The cost is a consent banner, reports that can be thresholded or sampled, and your visitors' behavior going to an advertising company. Event-level data is kept 2 or 14 months, and only 2 on large properties, per [Google's own help page](https://support.google.com/analytics/answer/11202874). [Google Analytics alternatives](/alternatives/google-analytics/) is the page for leaving it.

### Feasible - us

$99 a year or $9.99 a month, for up to a million pageviews and custom events. Unlimited sites, team members, goals, funnels and custom properties, and unlimited data retention. No cookies, and visitor IP addresses are never written to disk.

Self-hosted, it's one Go binary on SQLite under AGPL-3.0, with every feature the hosted service has. No PHP, no MySQL, no archiving job. Hosted, it runs on our server in Montreal and starts with a 30-day trial. [Here's what the plan includes](/pricing/).

## Open source alternatives to Matomo

Four tools above are open source and free to run on your own server:

- **Umami**, MIT. The most permissive license of the four.
- **Plausible Community Edition**, AGPL-3.0, released twice a year without the features listed above.
- **GoatCounter**, a modified EUPL-1.2.
- **Feasible**, AGPL-3.0-or-later. The self-hosted build is the one we host, with nothing held back.

Matomo's own core is GPL-3.0, and its premium plugins are sold under a separate license. [Open source web analytics](/open-source-web-analytics/) has the longer table, and [the self-hosting docs](/docs/self-hosting/) show what running Feasible takes.

## Which to pick

- **You use heatmaps, session recording or Matomo's on-premise plugins.** Stay on Matomo. If it's A/B testing alone, Pirsch Plus has it for less.
- **You want an MIT license.** Umami.
- **Your data has to be hosted in the EU.** Plausible, or stay on Matomo Cloud, which is in Europe too.
- **You run a personal site.** GoatCounter, free.
- **You want the most reports for $0 and can live with a consent banner.** Google Analytics 4.
- **You open traffic, sources, pages, goals and funnels, and want one price for every site.** That's us. $99 a year, and the self-hosted build is free.

The head-to-head, with a worked example for a docs site, is [Feasible vs Matomo](/compare/matomo/).
