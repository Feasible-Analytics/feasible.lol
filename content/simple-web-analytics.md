---
title: "Simple web analytics for people who just want the numbers"
seotitle: "Simple web analytics: one page, no menus"
description: "The website numbers you need on one screen. No reports to build. $9.99 a month."
lede: "Six numbers, one graph, and five reports. All on one page."
kicker: "SIMPLE"
weight: 40
faq:
  - q: "What is simple web analytics?"
    a: "Analytics you can read without training. Visitors, pages, sources, countries, and devices are already on one page."
  - q: "Why is Google Analytics 4 so complicated?"
    a: "It's built for analysts. That power helps if analysis is your job. For everyone else, it creates work."
  - q: "What numbers does Feasible show?"
    a: "Fifteen metrics cover traffic, engagement, conversions, and revenue. Click any top metric to graph it."
  - q: "Is there a simple analytics tool that doesn't need a cookie banner?"
    a: "Feasible sets no cookies and stores no identifier, so most sites running it won't need a banner for analytics. That isn't a legal guarantee - check what else your site loads, and check with your own lawyer if you're somewhere strict."
  - q: "How long does it take to set up?"
    a: "One snippet in your head, and data appears within seconds. Goals, funnels and traffic exclusions are optional and take about twenty minutes if you want them."
---

Open the dashboard. Your numbers are there. No report builder. No setup course.

{{< shot src="app/dashboard-light.png" alt="The Feasible dashboard: six stat tiles, a graph, and the first two report cards" caption="The whole product. There's no second screen." >}}

## What went wrong with the tool most people have

GA4 is built for analysts. Its Explorations let you build complex reports.
Feasible starts with the report most site owners need.

GA4 can hide low-count rows with data thresholds
([source](https://support.google.com/analytics/answer/9383630)).

It can sample reports outside BigQuery
([source](https://support.google.com/analytics/answer/13331292)).

Event-level history lasts 2 or 14 months. Large properties drop to 2 months
([source](https://support.google.com/analytics/answer/7667196)).

## The one page, annotated

Six tiles show **visitors**, **visits**, **pageviews**, **views per visit**,
**bounce rate**, and **visit duration**. Click one to graph it.

Under the graph, four cards:

- **Sources** - channels, sources with favicons, and campaign tabs for UTM
  source, medium and campaign.
- **Pages** - pages, entry pages, exit pages.
- **Locations** - a world map, then countries, regions and cities.
- **Devices** - browsers and versions, systems and versions, device type and
  screen size, plus languages.

Then one card for goals, custom properties, funnels, and page paths, and one
for the search terms people typed into Google, once you
[connect Search Console](/docs/import-export/#google-search-console).

Click any row to filter the whole page. The filter stays in the URL, so you can
share it. Click a card title for more rows and breakdowns.

## The fifteen numbers, and what each is for

Visitors, visits, pageviews, events, bounce rate, visit duration, views per
visit, time on page, scroll depth, exit rate, conversion rate, group conversion
rate, total revenue, average revenue, revenue per visitor.

That is the complete list. Revenue is credited to the source that started the
visit, so Stripe doesn't become your best marketing channel.

## What it costs

$9.99 a month or $99 a year. Unlimited sites, teammates, and properties. One
million pageviews and custom events a month. Unlimited data retention. [See the full
price](/pricing/).

## Installing it

One snippet in your `<head>`:

{{< snippet >}}

It's about 3.6 KB gzipped. It automatically counts outbound clicks, downloads,
forms, scroll depth, and single-page-app routes. The health panel tells you when
an event fails and why.

---

Next: [cookieless analytics](/cookieless-analytics/) or [other web analytics
tools](/web-analytics-tools/).
