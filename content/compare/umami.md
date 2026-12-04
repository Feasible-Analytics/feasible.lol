---
title: "Feasible vs Umami"
seotitle: "Feasible vs Umami - price, event counting, license"
description: "Umami counts every stored event property toward your limit. Feasible counts pageviews and custom events, for $99 a year against $240."
lede: "Umami's meter counts every stored event property. That's worth knowing before you compare prices."
versus: "Umami"
checked: 2026-09-03
lastmod: 2026-11-20
weight: 60
verdict: |
  If you're paying, want annual billing, more than two years of history, more
  than ten seats, or a limit that doesn't grow every time you attach a property
  to an event, we're the better deal at $99 against $240.
faq:
  - q: "Is Umami's license more permissive than Feasible's?"
    a: >-
      Yes. Umami is MIT-licensed and has been since 2020. Feasible is
      AGPL-3.0-or-later, which adds a network clause MIT doesn't have.
  - q: "How does Umami count events?"
    a: >-
      Their FAQ says usage counts pageviews plus custom events plus custom event
      properties stored, and that "each data property stored counts as one
      event." So one event carrying five properties is six events against your
      limit. Feasible counts that as one: pageviews and custom events count
      here, properties never do.
  - q: "How much does Umami cost per year?"
    a: >-
      Pro is $20 a month, and Umami has no annual billing - their FAQ says
      billing is monthly - so it's $240 a year. Business is $200 a month, or
      $2,400 a year. Feasible is $99 a year, or $9.99 a month.
  - q: "Is the self-hosted Umami build the same as Umami Cloud?"
    a: >-
      Not quite. Their own FAQ says Cloud includes email reports and the
      streaming API that "are not available in the self-hosted version."
      Feasible's self-hosted build is the same build we host, with every feature
      in it.
---

## The price

From [Umami's pricing page](https://umami.is/pricing), read November 20, 2026.

| | Umami | Feasible |
|---|---|---|
| Free | Hobby - 1 site, 100K events/mo, 6 months | 30-day trial, no card |
| Paid | **Pro - $20/mo**, 1M events, 20 sites, 10 seats, 2 years | **$9.99/mo or $99/yr**, unlimited sites and seats, 1M pageviews, unlimited retention |
| Bigger | Business - $200/mo, 10M events | Talk to us |

**Umami has no annual billing.** Their FAQ: "Billing occurs on a monthly basis
and you can cancel at any time." So Pro is $240 a year against our $99, and
Business is $2,400.

Umami is the closest thing to us on price in this whole comparison - 2.4 times,
not 14 or 20.

## What counts as an event

Here's the difference that moves money, and it's in Umami's own words:

> "Usage is measured by counting pageviews to a website plus any custom events
> or custom event properties stored. Each website pageview counts as one event.
> If you save event properties, **each data property stored counts as one
> event**."

Read that last sentence again, because it's the thing nobody checks before they
sign up.

Say you fire a `purchase` event with five properties on it - plan, currency,
amount, coupon, referrer. That's **six events** against your limit. One for the
event, five for the properties.

Work it through on a real shop. 700,000 pageviews a month. 20,000 purchases,
each carrying those five properties. 30,000 signups carrying two.

| | Umami's meter | Feasible's meter |
|---|---:|---:|
| Pageviews | 700,000 | 700,000 |
| Custom events | 50,000 | 50,000 |
| Event properties | 160,000 | 0 |
| **Total against the limit** | **910,000** | **750,000** |

Add a sixth property to your purchase event and Umami's number is 930,000. Ours
doesn't move. Add a seventh and ours still doesn't move, on identical traffic.

We count pageviews and custom events - the same two rows they do. The third row
is the whole difference. Properties are free here, however many you attach, and
so are the engagement pings behind scroll depth and time on page. Describing
your business properly in your analytics shouldn't cost more, and here it
doesn't.

## Side by side

| | Feasible | Umami Cloud |
|---|---|---|
| Paid price | $9.99/mo · **$99/yr** | $20/mo · **$240/yr** (no annual discount) |
| Billing unit | Pageviews + custom events | Events - pageviews + custom events + **each stored property** |
| Sites | Unlimited | 20 on Pro |
| Team members | Unlimited, 5 roles + guests | 10 on Pro |
| Retention | Unlimited | 2 years on Pro, 5 on Business |
| API access | Every plan | Pro and up |
| Data import | Every plan | Pro and up |
| Webhooks | Yes | Not published |
| MCP server | Built in | Not published |
| Dropped-event log with reasons | Yes | No |
| Data location | Montreal, Canada | United States and EU |
| License | AGPL-3.0-or-later | **MIT** |
| Self-hosted = hosted build | Yes | No - see below |
| Trial | 30 days, no card | 14 days |

## Self-hosting

Umami self-hosts on Node.js 18.18 or newer plus PostgreSQL 12.14 or newer. Two
containers. Of everyone in this comparison, Umami is the one whose self-hosting
story we respect most - it's light, it's documented, and it works.

Feasible is one Go binary and one SQLite file. No Node, no Postgres, no
container required. It runs on [a small VPS](/docs/self-hosting/#how-big-a-server). One process instead of two isn't a
revolution, and we're not going to dress it up as one.

The difference that does matter is what's in the build. From
[Umami's own FAQ](https://umami.is/pricing):

> "Cloud also includes additional features like email reports and the streaming
> API that are **not available in the self-hosted version**."

Feasible's self-hosted build is the build we host. Every feature, every release,
no license key, no cut-down edition, and no directory in the repo you're not
allowed to compile. Set `FEASIBLE_APP_HOSTED=false` and everything works - funnels, custom properties, the API, webhooks, MCP, raw export, teams. See
[open source web analytics](/open-source-web-analytics/) for what that does and doesn't promise.

## Knowing when data goes missing

Every analytics tool drops traffic - bots, scrapers, datacenter addresses,
browsers too old to trust, requests from hostnames that aren't yours. Correct
behavior. The question is whether you find out.

Feasible has a health screen per site: the last 24 hours of accepted and dropped
events, each drop labeled with a reason - `bot`, `datacenter_ip`,
`referrer_spam`, `outdated_browser`, `automation`, `hostname_not_allowed`,
`shield_ip`, `rate_limited` and more.

It reports which client address it resolved for your last request and from which
header, and warns you when your reverse proxy isn't forwarding visitor addresses
- the failure that collapses every visitor into one and puts your whole audience
in your datacenter's city. There's a button that sends a real test event through
the public URL, so it exercises the proxy and the headers as a browser
would.

We think that's the most useful thing in the product, and it's the one place
where "we never fail silently" is a feature you can point at rather than a
slogan.

## Where Feasible wins

You want annual billing and $99 instead of $240. You want more than two years of
history. You have more than ten people or more than twenty sites. You attach
properties to your events and would rather that didn't inflate your bill. Or you
want the self-hosted build to be identical to the hosted one, with nothing held
back.

More: [the whole price ladder](/compare/pricing/), or
[what's in Feasible](/features/).
