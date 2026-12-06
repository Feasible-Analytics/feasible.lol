---
title: "Changelog"
seotitle: "Changelog - what's shipped in Feasible"
description: "What changed in Feasible, newest first and grouped by month: what you can do now that you couldn't before."
lede: "What's changed, newest first. Each entry names the release, for anyone self-hosting."
updated: 2026-12-05
---

## December 2026

### December 5 - goals load on very busy sites

Goals now load on very busy sites. Over 28 days or 12 months, a site with tens of millions of events
showed an error in the Goals panel instead of its goals.

Event goals are now counted from the daily summaries in one pass, and twelve-month totals come from
whole days instead of every raw event. Goals are counted the same way. They just arrive in a few
seconds now.

[The change on GitHub](https://github.com/Feasible-Analytics/app.feasible.lol/pull/376) · v0.0.84

### December 4 - revenue says what imported history leaves out

Imported history comes in as daily counts with no amounts. So when your range reaches back into an
import, a revenue goal's conversions include the imported purchases, but its revenue can only add up
the purchases Feasible collected itself. Nothing said so.

Now the Goals card says it under the total: "Leaves out 6,152 imported conversions: imports carry no
revenue". The Stats API and the MCP tools return the count as `meta.imported_without_revenue`, with
an `imported_revenue` warning on each revenue metric. The totals haven't changed, and a range with
no imported days looks exactly as before.

[The change on GitHub](https://github.com/Feasible-Analytics/app.feasible.lol/pull/375) · v0.0.83

### December 4 - revenue in another currency is shown, not dropped

A revenue goal adds up its money in the goal's currency. Revenue that came in a different currency
only counted when an exchange rate was stored, and none is stored by default. Those purchases still
counted as conversions, but their money was left out of the goal's revenue, and nothing said so.

Now the Goals card shows that money under the total, in its own currency: "€50.00 not counted: no
exchange rate into USD". The Stats API and the MCP tools return the same amounts as
`meta.unconverted_revenue`, and their missing-rate warning now gives the amounts too. Revenue in one
currency, and revenue with a stored rate, add up exactly as before.

Thanks to @arhuman (KwalitAI) for the report.

[The change on GitHub](https://github.com/Feasible-Analytics/app.feasible.lol/pull/374) · v0.0.82

### December 4 - wrong passwords in settings are limited

Settings now limit wrong password attempts when you confirm a change. Changing your password,
deleting the account, turning off two-factor and making new recovery codes all ask for your current
password. Wrong tries there now get the same limit as the sign-in form, 10 in 15 minutes, shared
across those four forms. There's nothing for you to do.

Thanks to @arhuman (KwalitAI) for the report.

[The change on GitHub](https://github.com/Feasible-Analytics/app.feasible.lol/pull/373) · v0.0.81

### December 2 - your MCP address opens a page in a browser

Open your MCP address in a browser and you get a short page that says what it's for, with the
address to copy and a link to the setup steps. It used to show raw JSON. A self-hosted install shows
its own address. AI assistants connect exactly as before.

[Set up the MCP server](/docs/mcp/) · v0.0.80

## November 2026

### November 29 - a self-hosted install sends mail as you

A self-hosted install that didn't set `FEASIBLE_APP_MAIL_FROM` sent its password resets and reports
from our address, hello@feasible.lol. Your mail server can't vouch for our domain, so those messages
failed SPF and DKIM checks and landed in spam or bounced. Now they go out from
`FEASIBLE_OPERATOR_EMAIL`, the support address a production install already has to set, with
"Feasible" as the sender's name. If your relay sends as a different address, set
`FEASIBLE_APP_MAIL_FROM` and it still wins.

If you copied `FEASIBLE_APP_MAIL_FROM=feasible.lol <hello@feasible.lol>` from an older `.env.sample`,
delete that line. The hosted service sends exactly as before.

[Email settings](/docs/self-hosting/#email) · v0.0.79

### November 26 - a referrer Feasible knows decides the channel

A click from a site Feasible knows (X, the Gmail app, a search engine, an AI chat) that carried a
`utm_source` Feasible didn't recognize landed in Referral. The tag threw the referrer away. Now the
referrer decides the channel, and the tag still names the source. A `t.co` click with a made-up tag
lands in Organic Social, and a Gmail app click lands in Email. A tag Feasible does recognize, like
`newsletter`, `chatgpt` or `facebook`, still decides the channel, as before.

`utm_source=gemini` counts as AI Assistants now, next to `chatgpt`, `claude` and `perplexity`. So do
links from Duck.ai, Meta AI, Grok and DeepSeek.

Visits from before the fix keep the channel they were given.

[What's in referral traffic?](/blog/what-is-referral-traffic/) · v0.0.78

### November 20 to 24 - smaller things

- Google's URL Inspection tool, GoogleOther, Read Aloud and about a dozen other Google fetchers load
  pages in a real Chrome, so they were counted as visitors. Each **Request indexing** in Search
  Console showed up as two direct visitors from Mountain View. They're counted as automated now.
  Events from before the fix keep their classification. More in
  [Half the pageviews on our site last month weren't people](/blog/how-much-website-traffic-is-bots/).
  v0.0.69.
- After resending an event that had failed earlier, the tracker put "e is not a function" on the
  page and into the site's error tracker. It doesn't now. No data was lost. v0.0.70.
- The dashboard printed every date range a day too long. Last month read Oct 1 – Nov 1, and Today
  read as two days. Now Last month reads Oct 1 – Oct 31 and Today reads as one day. Only the label
  was wrong. The numbers always covered the right days. v0.0.73.

### November 22 - assistants can total revenue in one currency

If your site takes money in more than one currency, an assistant asked "which sources made me the
most money this week?" got a refusal it couldn't act on. The query said to name a currency, and the
`query_stats` and `compare_periods` tools had no way to name one. Now both take `currency`, the
refusal says exactly what to add (`"currency": "EUR"`), and the assistant can ask again by itself.

Every revenue answer, from the tools and from the [Stats API](/docs/api/#currency), now says what
unit it's in under `meta.metric_units`: whole hundredths of the currency, so 845000 is 8,450.00. And
a comparison's earlier period is totalled in the same currency as the current one. Before, a week
of dollars against a week of euros showed up as a change in revenue.

Nothing is converted between currencies. Each one is totalled on its own.

[How currencies work](/docs/goals-funnels/#revenue) · v0.0.71 and v0.0.72

### November 19 - imported history uses the same names as new visits

History you imported from Google Analytics 4 or a Plausible export kept that tool's spelling of
things, and new visits use ours. So any date range that covered both showed two rows for one thing:
"Macintosh" and "macOS", "Edge" and "Microsoft Edge", "(direct)" and Direct / None.

Now every import, CSV uploads included, stores the names live collection uses. Imported days and new
days fold into one row. The same goes for sources (`X (Twitter)` is `X`, `Youtube` is
`YouTube`), country codes, hostnames and page paths. Versions are cut the way live collection cuts
them, so Chrome `140.0` is `140`. Placeholders like `(not set)` are stored empty, as live collection
stores them.

Imports already on the hosted service were updated on November 19. There's nothing to do.

If you run Feasible yourself and imported history before v0.0.68, upgrade, run `feasible db backup`,
then run `feasible imports rename`. Add `--dry-run` first to see what it would change. It only
rewrites imported rows, never collected events, and a second run finds nothing to do.

Three things it doesn't cover. Region and city from a Plausible export stay as the export wrote
them, ISO region codes like `US-OR` and numeric city ids, because matching them to names needs lookup
tables Feasible doesn't ship. The GA4 import reports iPads as iOS with nothing on the row to tell
them apart, so they stay iOS where new visits say iPadOS. And GA4's `Unassigned` channel stays as
one extra row, because live collection has no such channel.

[What imported history becomes](/docs/import-export/#what-imported-history-becomes) · v0.0.68

### November 18 - claude.ai asks you to sign in, then lists every tool

Adding `https://app.feasible.lol/mcp` to claude.ai as a custom connector now works the way
[the setup steps](/docs/mcp/#claude-on-desktop-web-and-mobile) say. claude.ai picks **Sign in now**
and **Register automatically** by itself, both marked Detected, opens app.feasible.lol, and lists
every Feasible tool once you click **Allow access**.

Until today it never got that far. claude.ai checks a new connector with one request that carries no
sign-in, our server answered it, and claude.ai decided no sign-in was needed. It showed "Connected"
and "This connector has no tools available", and the sign-in page never opened. Now every request
without a sign-in is asked for one, that first check included.

If you added Feasible to claude.ai before November 18 and it shows no tools, remove the connector
and add it again. ChatGPT and Claude Code connect the same way they did before.

[Connect your assistant](/docs/mcp/) · v0.0.65

### November 18 - Allow in the health panel lets the hostname in

Clicking **Allow** beside a hostname in a site's health panel said the hostname was allowed, but its
events were still refused. Now it adds the hostname to the site's
[allowed hostnames](/docs/shields/#allowed-hostnames), the same list the Shields page edits, and its
events count from then on. A hostname allowed on the Shields page always counted. v0.0.67.

### November 16 and 17 - smaller things

- An office, a campus or a phone carrier can put many people behind one address. Sign-up used to
  allow 10 from one address in 15 minutes, and now allows 30. v0.0.56.
- An account with no picture from a Google sign-in gets its Gravatar. Our server fetches it once and
  serves it from app.feasible.lol, so no browser talks to Gravatar. It's off by default when you run
  Feasible yourself (`FEASIBLE_APP_GRAVATAR`). v0.0.58 and v0.0.59.
- The dashboard's footer shows the release you're running, linked to its GitHub release. Handy when
  you're self-hosting. v0.0.60.

### November 16 - "Check my installation" finds the snippet

The check told sites that were installed correctly that they had no snippet. It looked for
app.feasible.lol, but the snippet loads the script from cdn.feasible.lol, and it missed tags where a
minifier had dropped the quotes. Now it accepts both hosts, unquoted attributes and proxied
installs. If it can't see the snippet in the page's HTML but visits arrived in the last 24 hours, it
passes with "Visits are arriving". That covers tag managers. v0.0.57.

### November 15 - events from your server count the real visitor

If you serve the script from your own domain, or send events from your server, each event now
counts at the visitor you forward in `X-Forwarded-For`, including when your requests pass through
the CDN in front of our servers. Until today the hosted service counted them
at your server instead: no location, every visitor merged into one, and usually filed as
`datacenter_ip`.

The health panel's warning for a proxy that isn't forwarding the visitor now works on the hosted
service too. It looks for requests from a hosting provider's address that name no visitor.

[Proxying](/docs/proxying/) · [Sending events from your server](/docs/api/#sending-events) ·
v0.0.53 to v0.0.55

### November 15 - help getting the snippet on

New accounts get a welcome email within five minutes of verifying their address. If none of their
sites has counted an event yet, install help follows on day 1, day 3 and day 7, and stops as soon as
data arrives. Each email has a link to stop them. Hosted service only.

### November 15 - no cookie to remember where you came from

app.feasible.lol used to give visitors who hadn't signed up a 30-day cookie to remember where they
came from. It's gone. When you sign up, the link to the form carries that instead: the referring
site's domain, the campaign tags and the first page you landed on. Nothing else is kept, and no
cookie is set. v0.0.51.

### November 15 - the billing page after you've paid

Once you're paying, the billing page no longer shows Monthly and Yearly buttons that led to an error
page. Your plan, card and invoices are under **Manage card, invoices and plan**.

### November 11 - yearly billing matches the published price

The yearly plan now bills $99 before tax, the price on [our pricing page](/pricing/). Monthly is
still $9.99.

## October 2026

### October 20 - crawlers that use a new address for every page

Some crawlers load each page from a different address, so every page looked like a new visitor. A
burst of unread, direct visits from one device and place, each on a different page, is now marked as
automated and left out of your reports. v0.0.43.

## September 2026

### September 18 - the tracker loads from a cache near your visitors

The snippet the app hands out now loads the tracker from `cdn.feasible.lol`, a cache close to your
visitors, rather than from our server in Montreal. Measured from one machine, the first byte came
back in 83 ms instead of 311 ms. That matters most for visitors who leave within a second, who were
often gone before the script arrived. It's still one URL, and snippets that point at
`app.feasible.lol` keep working. Hosted service only.

### September 14 - closer counts

- Pages that Chrome and Edge prerender are counted when the visitor opens them. Many weren't counted
  at all before, which is why Edge read low.
- A visit that loads three pages and never reports reading any of them is marked as automated. If it
  reports reading a page later, it goes back to being a person.
- The outdated-browser check now covers Macs too.

v0.0.37 to v0.0.39.

### September 13 - see why traffic was marked as automated

- In the [Stats API](/docs/api/#dimensions) and the assistant connection, `event:bot_reason` breaks
  automated traffic down by the rule that caught it.
- Browsers, operating systems and cities have icons beside their names, like sources and countries
  already did.
- A page can't show more visitors than pageviews any more. A reading report whose pageview went
  missing no longer counts as a visit to that page.

v0.0.36.

### September 12 - fixes from a side-by-side audit

- Visits, visitors, bounce rate and duration in one row now always describe the same visits, even
  over a window as short as an hour.
- A script posting form submissions without loading a page is marked as automated. Someone retrying
  a form on a page they're still reading isn't.
- Browsers inside Facebook, Instagram, LinkedIn, X, TikTok and other apps show as Mobile App
  rather than as Chrome or Safari, and Edge is now named Microsoft Edge.

v0.0.35.

### September 11 - filters that stay in sight, and two more campaign tags

- Filters sit in the top bar, so you can see and remove them anywhere on the dashboard.
- Filtering by a built-in goal opens its detail: which links were clicked, which files were
  downloaded, which pages had form submissions and which pages returned a 404.
- `utm_content` and `utm_term` are full dimensions, so you can break down and filter by them like
  the other three. What was already collected carried across.

v0.0.33 and v0.0.34.

### September 10 - search terms, GA4 history and graph intervals

- Connect Google Search Console and a card shows the searches people used to find your site, with
  landing pages, countries and devices. [How](/docs/import-export/#google-search-console)
- Import your GA4 history. Pick a property and a date range, and the import runs in the background.
  [How](/docs/import-export/#google-analytics-4)
- Choose how wide the graph's buckets are from the view menu, such as months across a year.
- Scripted traffic that fires events on two pages without ever loading one is marked as automated.
- Page paths keep their trailing slash, so `/releases/` is stored as `/releases/`, and the **Merge
  trailing slashes** setting now does what it says.
- The reading-time ping no longer shows up as a row when you break down by event name.

v0.0.28 to v0.0.32.

### September 9 - forms that submit with JavaScript

Forms handled by the page's own JavaScript are counted now. Most modern forms call `preventDefault`
and post with `fetch`, and the tracker used to skip those, so they never produced a
`Form: Submission`. v0.0.27.

### September 9 - connect an assistant with a sign-in

Connecting an AI assistant used to mean making an API key, copying it, and pasting it into a form.
Now you paste `https://app.feasible.lol/mcp` into Claude, ChatGPT, Cursor or VS Code, sign in, and
click Allow.

The connection shows up as a key in team settings, and revoking it there disconnects the assistant.
Sending an API key in a header still works. Self-hosters get it in v0.0.26.

[Set up your assistant](/docs/mcp/)

### Launch

Feasible is live. The whole product shipped at once: the one-page dashboard, goals,
funnels, custom properties, teams and roles, shared dashboards, email reports and
alerts, the ingestion health panel, the API, webhooks, the MCP server, CSV import,
raw data export, and self-hosting with every feature in it.

[What's in the plan](/pricing/) · [Why we built it](/why-feasible/)

---

Every release binary and its notes go to
[GitHub releases](https://github.com/Feasible-Analytics/app.feasible.lol/releases).
Self-hosters can watch that repository to know when to run `feasible db migrate`.
