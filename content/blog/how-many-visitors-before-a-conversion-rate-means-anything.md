---
# Created: 2026-12-01
# Copyright (c) 2026 Cloudmanic Labs, LLC. All rights reserved.
title: "How many visitors before a conversion rate means anything?"
seotitle: "How many visitors before a conversion rate means anything?"
slug: "how-many-visitors-before-a-conversion-rate-means-anything"
description: "5 sign-ups from 56 visitors is 9%. It's also anything from 4% to 19%. How wide a conversion rate is on a small site, and what it takes to narrow it."
lede: "5 out of 56 is 9%. It's also anything from 4% to 19%."
date: 2026-12-01
checked: 2026-12-01
image: "/images/og/how-many-visitors-before-a-conversion-rate-means-anything.png"
---

On November 30 our dashboard said visitors from search engines were up 71% on the 28 days before. That's 12 visitors instead of 7. We didn't celebrate.

Two people on Reddit ran into the same problem this week. One had launched and got 56 visitors, 5 of whom made it to the login page. They'd changed the sign-up flow and planned to compare next week against this one. The other had spent €241 on ads, watched 13 people start a checkout, sold nothing, and asked whether that was bad luck.

Both were reading a percentage off numbers too small to hold one. On a few dozen visitors, a conversion rate isn't a number. It's a range, and the range is wide.

## 5 out of 56 is anywhere from 4% to 19%

5 of 56 is 8.9%. But that week's visitors are one draw. Run the same week again with different people and you could easily get 3, or 8.

The usual way to put a range on a rate like this is a Wilson score interval. For 5 of 56, the 95% range runs from 3.9% to 19.3%. A page that converts 4% of its visitors and a page that converts 19% could both have produced that week.

Here's how the range narrows as the counts grow.

| Visitors | Converted | Rate | 95% range |
|---|---|---|---|
| 20 | 1 | 5% | 0.9% to 23.6% |
| 56 | 5 | 8.9% | 3.9% to 19.3% |
| 100 | 3 | 3% | 1.0% to 8.5% |
| 200 | 6 | 3% | 1.4% to 6.4% |
| 1,000 | 30 | 3% | 2.1% to 4.3% |
| 10,000 | 300 | 3% | 2.7% to 3.4% |

The width falls with the square root of the visitors, and that's slow. Ten times the traffic buys a range about a third as wide.

For the low rates most sites have, the number that sets the width is the conversions, not the visitors. At 6 conversions the range is wider than the rate itself. At 30 it's still about a point either side of 3%.

To work one out for yourself, search for a Wilson interval calculator. Once you have 30 or so conversions, rate ± 2 × √(rate × (1 - rate) ÷ visitors) gets close. Below that, the rough formula gets the low end wrong, and for 1 in 20 it goes below zero.

## Zero is a result too

Zero has its own shortcut, the rule of three. With no conversions from some number of visitors, the true rate could still be as high as about 3 divided by that number. No sign-ups from 100 visitors means the rate is probably under 3%. It doesn't mean it's zero.

But a zero can also be loud, when the step it's measuring usually works. Say 30% of started checkouts normally finish. The chance that 13 in a row don't is 0.7 to the 13th power: about 1%. Even if only 20% normally finish, it's under 6%.

So 13 checkouts and no orders almost certainly isn't luck. Something in the checkout is stopping people. In that store's case, the owner went through it on a US VPN and found shipping showing up for the first time at checkout: $12.99 on a $27.99 shirt.

The same small count can mean nothing or a lot, depending on what you expected. No sign-ups from 13 visitors tells you nothing. No orders from 13 checkouts tells you where to look.

## Comparing two weeks takes far more

Reading one small rate is hard. Comparing two is harder, because each one carries its own range.

Our 12 against 7 is a good example. If nothing had changed at all, a split at least that lopsided would still come up about one time in three. +71% is what the dashboard showed. It's also what chance hands you a third of the time.

To tell a real change from noise, you need enough visitors on both sides. These are the standard figures for 95% confidence and an 80% chance of spotting the change if it's real:

| The change | Visitors needed in each period |
|---|---|
| 3% to 4% | about 5,300 |
| 3% to 6% | about 750 |
| 5% to 10% | about 430 |

A small site can only see big changes. That's less bad than it sounds. At 56 visitors a week, a tweak that takes 3% to 4% is invisible, but it also isn't worth much yet. The changes you can see are the ones that double something, and those are the ones worth making.

There's a second problem with comparing launch week to the week after: they aren't the same visitors. Launch week brings people from wherever you launched. The week after brings whoever's left. Compare the two and you're measuring the audience as much as the page.

## What to do on a small site

**Count the steps, not just the end.** If 5 people reached the login page, more opened the page before it, and more again arrived at all. Earlier steps have bigger counts, so their rates settle sooner. A [funnel](/docs/goals-funnels/#funnels) shows where people stop, and a big drop at one step shows up long before the final rate means anything.

**Read the people.** Five conversions is few enough to look at each one: where they came from, which pages they read first, how long it took. That tells you more than the percentage will for months.

**Wait for a count, not a date.** A week is a unit of time, not of evidence. Decide before you start that you'll judge the new sign-up flow at, say, 20 sign-ups, and don't call it at 3.

**Write the count next to the rate.** Feasible's goal report shows converted visitors beside every conversion rate. Wherever you read yours, keep them together. Write 5 of 56, not 9%.

The count is what tells you how much to believe the rate.
