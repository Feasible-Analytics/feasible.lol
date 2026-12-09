---
# Created: 2026-12-09
# Copyright (c) 2026 Cloudmanic Labs, LLC. All rights reserved.
title: "Average engagement time stops the clock when people look away"
seotitle: "Average engagement time in GA4: we timed 9,197 visits twice"
slug: "what-is-average-engagement-time"
description: "Average engagement time is how long your pages had focus, divided by users. We timed the same visits two ways and got 4m 5s and 1m 29s."
lede: "Same visits, two clocks. Start to finish they ran 4m 5s and 4m 33s. The pages had focus for 1m 29s and 2m 6s of that."
date: 2026-12-09
checked: 2026-12-09
image: "/images/og/what-is-average-engagement-time.png"
---

Average engagement time is how long your site was the window people were actually using. Google Analytics 4 adds up the seconds each page had focus in someone's browser and divides by the number of users. A page left sitting in a background tab adds nothing.

That makes it a smaller number than most people expect. We timed four weeks of visits to two of our other sites both ways: once from the first pageview to the last moment we heard from the page, and once counting only the seconds the page had focus. Start to finish, visits averaged 4m 5s on one site and 4m 33s on the other. Worked out GA4's way, average engagement time was 1m 39s and 2m 18s.

Same visits. Two clocks. Here's what each one counts.

## How GA4 works it out, per user and per session

[Google's definition](https://support.google.com/analytics/answer/9143382) is one line of arithmetic:

> Average engagement time = total user engagement durations / number of active users

The seconds come from the GA4 tag. It sends a `user_engagement` event, with an `engagement_time_msec` parameter, when a web page has been [in focus for at least one second](https://support.google.com/analytics/answer/9234069). Focus is the word that matters. Switch to another tab, another app or another window, and the clock stops.

You'll find it under Reports, then Engagement, then [Engagement overview](https://support.google.com/analytics/answer/13391283). When you see "per active user" after the name, it's the same number, because Google's formula already divides by active users.

The same report has a second card, average engagement time per session. It's the same total divided by sessions instead of people. Someone who visits three times in a month counts once in the first figure and three times in the second, so the per-session figure is never the bigger one.

Engagement rate is a different number again: the share of sessions that lasted longer than 10 seconds, had a key event, or had two or more pageviews. We took that one apart, on the same two sites, in [what's a good bounce rate](/blog/what-is-a-good-bounce-rate/).

## The same visits, timed two ways

One site is the website for a notes app, the other for a stock-options tool. Both run Feasible. We read November 10 to December 7, 2026 from Feasible's query API, with bot traffic left out, as the dashboard does.

Feasible keeps both clocks. Its script counts [time on page](/help/how-is-time-on-page-measured/) only while the tab is visible and has focus, which is the rule GA4 uses for engagement time. [Visit duration](/docs/metrics/) is the other clock: the last thing we heard from a visit minus the first.

| | Notes app site | Options tool site |
|---|---|---|
| Visitors | 5,264 | 3,041 |
| Visits | 5,868 | 3,329 |
| Time the pages had focus, in total | 144.9 hours | 116.6 hours |
| Average engagement time per visitor, GA4's formula | 1m 39s | 2m 18s |
| Average engagement time per visit | 1m 29s | 2m 6s |
| Average visit duration, start to finish | 4m 5s | 4m 33s |

Here's the arithmetic. On the notes app site the pages had focus for 521,636 seconds in all. Divided by 5,264 visitors, that's 99 seconds. Divided by 5,868 visits, it's 89. On the options site, 419,659 seconds over 3,041 visitors and 3,329 visits gives 138 and 126.

Visit duration came out 2.75 and 2.17 times the per-visit engagement time. Same people, same pages, same four weeks.

One thing to know before you hold our per-visitor figure up against yours. Feasible doesn't use cookies, so it counts visitors one day at a time. Someone who came back on three different days is three visitors to us. GA4's cookie would count them once, so GA4's formula, fed these same visits, would divide by fewer people and come out higher.

## Where the missing minutes went

Not every visit sent reading time. 17% of the notes app site's visits and 32% of the options site's never reported any. Of those, 96% and 94% were single-page visits that did nothing else, and they averaged 2.7 and 6.6 seconds start to finish. They're close to zero on both clocks. GA4's formula keeps people like that in the divisor with zero seconds, and so did we.

So here are the 7,094 visits that did report, with both clocks running on exactly the same visits:

| Visits that reported reading time | Notes app site | Options tool site |
|---|---|---|
| Visits | 4,844 | 2,250 |
| Average visit duration | 4m 56s | 6m 41s |
| Average time the page had focus | 1m 48s | 3m 7s |
| Share of the visit the page didn't have focus | 64% | 53% |

That's the gap. Visit duration runs from the first pageview to the last thing the page sent us, which is usually the reading time it reports as someone switches away or leaves. Engagement time counts only the stretches in between when the page had focus. Someone who reads for a minute, answers an email for three, then comes back and reads for thirty seconds has a four-and-a-half-minute visit and ninety seconds of engagement.

Phones do it too. On the notes app site, desktop visits had focus for 34% of their length (2m 5s of 6m 11s) and mobile visits for 47% (1m 18s of 2m 45s). On the options site it was 44% on desktop and 52% on mobile. A message comes in, someone switches apps, and they come back later.

Neither clock is wrong. Visit duration tells you how long someone kept you open. Engagement time tells you how long you had them.

## Average session duration used to say 0 seconds

Universal Analytics, the version before GA4, reported a lot of visits as 0 seconds long.

It had no focus timer. [Google's formula](https://support.google.com/analytics/answer/1006253) for a session's length was the first hit on the last page minus the first hit on the first page. Unless your setup sent extra hits while someone was reading, the clock stopped when the last page loaded. A one-page visit, where the first page and the last page are the same page, lasted 0 seconds however long the person read. And the last page of every visit added nothing.

So that number undercounted, because it couldn't see the last page. A start-to-finish timer like our visit duration counts the other way, because it can't tell reading from a page sitting behind another one. Engagement time avoids both. It times every page, the last one included, and only while the page has focus.

GA4 still has a metric called [average session duration](https://support.google.com/analytics/answer/9143382), "the average duration (in seconds) of users' sessions." If you put it, or an old Universal Analytics report, next to engagement time, you're comparing different clocks. Expect them to disagree.

## What's a good average engagement time?

There isn't one number, and a benchmark that doesn't say what kind of page it measured won't tell you much. On our two sites, per visit that reported reading time on the page:

- **Home pages:** 33 seconds on the notes app site, 50 on the options site.
- **The notes app's pricing page:** 43 seconds.
- **Blog posts:** 1m 40s on the notes app site, 3m 14s on the options site.

A home page can do its job in half a minute. A guide that holds people for half a minute hasn't.

For anything people are meant to read, the useful yardstick is how long the page takes to read. Adults read English non-fiction at about [238 words a minute](https://doi.org/10.1016/j.jml.2019.104047), so a 1,200-word post takes about five minutes. If it averages one minute of engagement, the average reader got through about a fifth of it. That's fine if the answer is at the top.

Then compare the page with itself: the same page, the same source, this month against last. If it drops and nothing else changed, go and read the page again. And keep the two clocks apart. Put a visit duration from one tool next to engagement time from another and you'll see a drop that never happened. On our two sites it would have looked like more than half.

## Reading both numbers in Feasible

Visit duration is one of the six tiles on the dashboard. Time on page uses the same focus rule as GA4's engagement time, and you read it through the API or the MCP server, for one page or the whole site. It's an average per visit that reported it, and when some visits didn't, the answer says how many did. Multiply the average by that count for the total focused time, then divide by visitors for GA4's per-user figure.

If you [bring your GA4 history across](/migrate/from-google-analytics/), the import fills visit duration for those months from GA4's engagement time per session, and the months after the switch are timed start to finish. Expect that line to step up on the day you switch. On our two sites, the same visits came to 1m 29s against 4m 5s, and 2m 6s against 4m 33s.
