---
title: "Can you run analytics without consent under GDPR?"
seotitle: "GDPR-compliant analytics without consent: what it takes"
description: "Analytics without consent comes down to two tests: what the script stores on the device, and your lawful basis under GDPR. Both, and what Feasible keeps."
lede: "Two laws decide it. Here's what each one asks, and what one Feasible pageview leaves behind, from the code and a test in three browsers."
kicker: "GDPR"
weight: 30
updated: 2026-12-09
checked: 2026-12-09
faq:
  - q: "Is cookie consent required for analytics?"
    a: "In the EU, usually. The rule covers storing or reading anything on the visitor's device, cookies or not, and only some countries, like France, exempt analytics. The UK has had an exemption for statistics since February 5, 2026, if you tell visitors about it and let them object."
  - q: "Is Google Analytics GDPR compliant?"
    a: "It isn't banned in the EU. Google is certified under the EU-US Data Privacy Framework, which covers the transfers. It sets a `_ga` cookie that lasts two years, so EU sites ask for consent before loading it, and in basic consent mode a visitor who declines isn't counted at all."
  - q: "Do US websites need to follow GDPR?"
    a: "Sometimes. Article 3(2) applies GDPR to a business outside the EU when it offers goods or services to people in the EU, or monitors their behavior there. A US site selling to Europeans is covered. One that only gets some European visitors is a question for your lawyer."
  - q: "Is Feasible GDPR compliant?"
    a: "We call Feasible GDPR-friendly. Compliance belongs to you as the site owner, across your whole site, not to one script on it. We'll tell you exactly what Feasible processes so you and your lawyer can decide."
  - q: "Does Feasible process personal data?"
    a: "Briefly. The visitor's IP address is used in memory for a rough location and the day's visitor hash, then discarded before anything is written. The stored hash is pseudonymous, not anonymous."
  - q: "Where is the data stored?"
    a: "On a server in Montreal, Canada, with backups in the US. The company is in Oregon, and there's no EU region. For EU-only storage, run Feasible yourself on a server in the EU."
---

Often, yes. You can run analytics without asking for consent when the tool
stores or reads nothing on the visitor's device that needs consent, and you have
another lawful basis, usually legitimate interests, for the personal data it
touches.

Those are two tests from two different laws. Cookie banners come from the first.
GDPR is the second. "GDPR-compliant analytics" is the shorthand for a tool that
makes both easy to pass, and no tool can pass them for you.

{{< callout title="Not legal advice" >}}
We make analytics software, not law. This page says what the rules ask and what
Feasible does, from its code. Whether your site needs consent depends on your
country, everything else your site loads, and how you set it up. If the answer
matters, ask your lawyer or your DPO.
{{< /callout >}}

## Test one: what the script does to the device

The rule behind every cookie banner is Article 5(3) of the EU's ePrivacy
Directive, and regulation 6 of PECR in the UK. It isn't only about cookies. It
covers storing information on someone's device or reading information from it,
and it asks for consent unless that's strictly necessary for something the
visitor asked for. Analytics isn't.

So a tool with no cookie still has to answer for what it puts in
`localStorage`, for anything it reads to fingerprint a browser, and, the way
Europe's regulators now read the rule, for the request itself.

The EDPB's [Guidelines
2/2023](https://www.edpb.europa.eu/system/files/2024-10/edpb_guidelines_202302_technical_scope_art_53_eprivacydirective_v2_en_0.pdf),
adopted in final form on October 7, 2024, say JavaScript that tells the browser
to send information back "clearly falls within the scope of Article 5(3)".
Taken at its word, that puts every analytics script in scope, cookie or not.
The question then is whether your country has an exemption for analytics.

## Where the device rule makes room for analytics

**The UK, since February 5, 2026.** The Data (Use and Access) Act 2025 added a
Schedule A1 to PECR ([the enacted
text](https://www.legislation.gov.uk/ukpga/2025/18/schedule/12/enacted), [in
force February 5, 2026](https://www.legislation.gov.uk/uksi/2026/82/regulation/2/made)).
Its paragraph 5 allows storage or access whose sole purpose is statistics about
how your service is used, with a view to improving it, as long as:

- what's collected isn't shared, except to help make those improvements,
- visitors get clear and comprehensive information about it, and
- they get a simple, free way to object, and don't.

The ICO counts page traffic, scroll depth, devices, browsers, referrers, bounce
rates and city-level location as statistics. It rules out recordings of
individual visitors, ad measurement, and tracking people by IP address
([ICO guidance](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-the-use-of-storage-and-access-technologies/what-are-the-exceptions/)).

**France.** The CNIL exempts audience measurement from consent when it serves
only the site's publisher, produces anonymous statistics, isn't combined with
other data and doesn't follow people across sites. It still recommends telling
visitors ([CNIL, July 4,
2025](https://www.cnil.fr/fr/cookies-et-autres-traceurs/regles/cookies-solutions-pour-les-outils-de-mesure-daudience)).

**The rest of the EU, not yet.** The European Commission's Digital Omnibus
proposal of November 19, 2025 would widen the exemptions from consent. The
Council agreed its position on October 21, 2026 and Parliament hasn't agreed
one, so on December 9, 2026 it isn't law ([Parliament's
tracker](https://www.europarl.europa.eu/legislative-train/theme-a-new-plan-for-europe-s-sustainable-prosperity-and-competitiveness/file-digital-package)).

## Test two: a lawful basis under GDPR

GDPR doesn't ask what's on the device. It asks whether you process personal
data, and an IP address usually is. The EU's Court of Justice held that a
dynamic IP address can be in [*Breyer*, in
2016](https://curia.europa.eu/jcms/upload/docs/application/pdf/2016-10/cp160112en.pdf),
and every analytics request arrives with one.

So every analytics tool processes personal data, if only for a moment, and you
need one of the six lawful bases in Article 6. Consent is one of them. For
plain audience measurement most sites rely on legitimate interests, Article
6(1)(f), which comes with three jobs:

- **Write down the balance.** Your interest in knowing which pages get read,
  weighed against your visitors' rights. The less the tool collects, the easier
  that balance is to strike.
- **Say it in your privacy notice.** What you measure, with what, and why.
  [Here's a paragraph for Feasible](/help/what-should-my-privacy-policy-say/).
- **Honor objections.** Article 21 lets a visitor object to processing that
  rests on legitimate interests.

That's why "GDPR-compliant" belongs to you, not to a vendor. You're the
controller, across your whole site. A tool can make the balance easy and the
notice short. It can't be compliant on your behalf.

## What one Feasible pageview leaves on the device

We tested it. On December 9, 2026 we used Playwright to load a page of this
site in Chrome 158, Firefox 142 and WebKit 26, the engine under Safari, and
recorded everything Feasible's script stored and sent.

| | Chrome 158 | Firefox 142 | WebKit 26 |
|---|---|---|---|
| Cookies set | 0 | 0 | 0 |
| sessionStorage, IndexedDB, Cache Storage | Empty | Empty | Empty |
| Analytics hosts contacted | 1 | 1 | 1 |
| Pageview request | 202 bytes | 202 bytes | 202 bytes |
| `localStorage` while sending | The pageview | The pageview | The pageview |
| `localStorage` after a reply | `[]` | `[]` | `[]` |

The request has seven fields: the event name, the page address, your site's
domain, the page title, a random ID for that one event, the script version and
the window width. A visit from a link adds the referrer. The browser attaches
its IP address and user agent, as it does to every request.

The one thing the script writes is a send queue. Before each request it saves
the event in `localStorage` under `feasible_outbox`, and when our server
replies it takes the event back out. The key stays behind, holding an empty
list. We blocked one request on purpose in Chrome: the pageview waited in the
queue and went out with the next page view. An event that never gets through is
thrown away after seven days.

That queue holds no visitor ID and nothing that outlasts the send. It's still
storage on the device, which is why it's listed here instead of a claim that
the device rule can't touch Feasible. A second key,
`feasible_ignore`, exists only in a browser where someone switched counting
off. [How Feasible counts without a cookie](/cookieless-analytics/) has the
rest.

## What reaches our server, and what's left after

Here's what the ingest code at release v0.0.84 does with each part of that request.

1. **The IP address is checked** against datacenter ranges for bot filtering,
   and against any addresses you've blocked.
2. **It's looked up for a location** in DB-IP Lite, a file on our own disk.
   Country, region and city come back. No location service sees the address.
3. **It goes into the day's visitor hash**, with the user agent and your site's
   domain.
4. **Then it's gone.** The type that carries an event to the database has no
   field for an IP address, and the health panel's copy of the last request has
   the address blanked before it's written.
5. **The user agent becomes** a browser, an operating system, their versions and
   a device type.
6. **The page address loses its query string**, except seven campaign
   parameters: `ref`, `source` and the five `utm_` tags. A Google or Microsoft
   click ID is noted as present, and its value is never stored.

What's written is about 210 bytes a pageview: path and title, referrer, source
and channel, campaign tags, country, region, city, device, browser, operating
system, language, a screen size bucket, and any custom properties you send.
There's no field for a name, an email address or a user ID, and the
[DPA](/dpa/) forbids sending one. The [technical write-up](/docs/privacy/) has
the full list.

## The visitor hash is pseudonymous, not anonymous

Visitors are counted with a 64-bit SipHash of the user agent, the IP address,
your site's domain and its registrable domain. The key is derived from one
deployment secret and the UTC day number. It's computed in memory, never
stored, and changes at midnight UTC.

Same browser, same network, same site, same day: same number. Tomorrow it's a
different number, and no report joins the two. Your domain is in the hash, so
one person on two sites is two unrelated numbers.

It's still pseudonymous data under GDPR. It started as personal data, and
someone holding both the deployment secret and the database could test guesses
against it. Someone holding only the database can't. We won't call it
anonymous.

## Where it's processed, and under what contract

The script and its requests go through Amazon CloudFront at `cdn.feasible.lol`,
at the edge nearest each visitor. The data is stored on a server in Montreal,
Canada, with backups in the US. Cloudmanic Labs, the company, is in Oregon.
Every company involved, and what it can reach, is on the [sub-processor
list](/legal/subprocessors/).

The [DPA](/dpa/) is part of the terms and needs no signature. It covers
transfers with the EU's standard contractual clauses and the UK Addendum, and
promises breach notice within 72 hours. The [privacy policy](/privacy/) covers
the rest. Data is kept while your account is open and deleted 90 days after a
subscription stops paying.

There's no EU region. If your data has to stay in the EU, [run Feasible
yourself](/open-source-web-analytics/) on a server there. It's the same code.

## What's left for you if you skip the banner

Feasible keeps the list short. It doesn't make it empty.

- **Tell visitors.** GDPR's transparency duty and the UK exemption both ask for
  a line in your privacy notice.
- **Give them a way out.** The UK exemption needs one. A link that sets
  `feasible_ignore` to `true` in that browser stops it being counted, and the
  script already skips any browser that sends Do Not Track.
- **Keep personal data out of what you send.** No emails or user IDs in URLs or
  custom properties.
- **Look at the rest of the page.** Ads, chat widgets and session recording
  bring their own consent questions, and a banner for them is a banner either
  way.

If you keep a banner anyway, set `window.__feasible = { consent: false }` before
the script loads and Feasible sends nothing for that visitor. [The script
options](/docs/script-options/#consent-and-do-not-track) have the details.

## Can you use Google Analytics without consent?

Not in the EU, not with its cookies. GA4 sets a `_ga` cookie that lasts two
years and is "used to distinguish users", in [Google's own
words](https://support.google.com/analytics/answer/11397207). That's storage on
the device, the exact thing the consent rule covers, which is why EU sites
running GA4 ask first.

What happens to the people who say no depends on consent mode. In basic mode,
Google says "when the user doesn't consent, no data is transferred to Google at
all, not even the consent status"
([source](https://support.google.com/analytics/answer/10000067)). They're
missing from your numbers. Advanced mode sends cookieless pings instead, which
still means requests to Google before the visitor agreed to anything.

It isn't banned. Several European regulators ruled against its transfers
between 2021 and 2023, and the EU-US Data Privacy Framework removed that ground
in July 2023. Google LLC is
[certified](https://policies.google.com/privacy/frameworks) under it.

Two more things that have nothing to do with consent, and you'll notice anyway:

- **History is capped.** Event-level data on a standard property can be kept for
  2 or 14 months. A property that becomes "Large" drops to 2 months, and older
  event-level data "is permanently deleted"
  ([source](https://support.google.com/analytics/answer/7667196)).
- **Small rows disappear.** Reports withhold rows when counts are low and
  demographics are involved. In Google's words, "Data thresholds are system
  defined. You can't adjust them."
  ([source](https://support.google.com/analytics/answer/9383630))

If you're leaving, [the migration guide](/migrate/from-google-analytics/) brings
your GA4 history with you, and [the alternatives
page](/alternatives/google-analytics/) lays out the other ways out.
