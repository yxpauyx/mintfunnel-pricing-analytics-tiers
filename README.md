# Mintfunnel cost: what's the minimum ad spend, how much is a press release, and which Analytics tier do you actually need? (All four plans in one table)

Mintfunnel publishes three price lists on a single page. Native ads start at **$0.25 per click** or **$1.00 per 1,000 viewable impressions**, with a **$50 minimum** to launch a campaign. Press releases are priced per distribution, from **$99 to $21,999**. Analytics has a free tier and three paid ones at **$99, $299 and $999 per month**, with annual options at $950, $2,870 and $9,590.

Most write-ups stop at those numbers. The decisions that actually change your bill sit elsewhere: the two separate meters inside Analytics, the $10 and $20 add-ons that undercut an upgrade by an order of magnitude, and a set of contract terms that matter more than the sticker price if something goes wrong.

> **Short answer for most readers:** start on Free. Move to **Starter at $99/month ($950/year)** when you need 12 months of history and 5 connected data sources. Pro at $299/month only earns its price if you need webhooks or more than 10,000 tracked conversions a month. 👉 [See all Mintfunnel plans and current prices](https://mintfunnel.co/pricing?ref=6GTQSBJV)

## All four Analytics plans, side by side

| Plan | Tracked / traffic events per month | Data sources & history | Price | Start here |
| --- | --- | --- | --- | --- |
| **Free** | 1,000 / 500 | 1 source, 30 days | $0, no card required | [Open a free account](https://mintfunnel.co/pricing?ref=6GTQSBJV) |
| **Starter** | 10,000 / 20,000 | 5 sources, 12 months | **$99/mo** or **$950/yr** (2 months free) | [Compare Starter and the rest](https://mintfunnel.co/pricing?ref=6GTQSBJV) |
| **Pro** | 50,000 / 10,000,000 | 10 sources, 3 years | **$299/mo** or **$2,870/yr** | [See what Pro adds](https://mintfunnel.co/pricing?ref=6GTQSBJV) |
| **Scale** | 250,000 / 10,000,000 | 25 sources, 3 years | **$999/mo** or **$9,590/yr** | [Check the Scale tier](https://mintfunnel.co/pricing?ref=6GTQSBJV) |

Two details the table can't hold. Starter and Pro both include a 14-day free trial. **Scale has no trial**: it is self-serve and billed immediately, so the first charge lands the moment you select it. And the annual prices are not a different product, just twelve months paid upfront: $950 against $1,188 monthly (**$238 saved**), $2,870 against $3,588 (**$718 saved**), $9,590 against $11,988 (**$2,398 saved**).

Every plan carries the full measurement stack: web analytics, onchain attribution for wallet connects, mints, swaps and purchases, no-code goals, and conversion push-back to Google, Meta, X and TikTok. The tiers differ in four things only: tracked events, traffic events, data sources, and how far back you can look.

## The two meters, and why they decide your bill

Tracked events and traffic events are counted separately, and they appear side by side under Plan usage on the billing page. A **tracked event** is a conversion beacon: a wallet connect, an event you fire yourself with `track()`, or a no-code goal. A **traffic event** is a pageview or visit recorded by the snippet.

The distinction matters because of what never touches the conversion allowance. Pageviews and sessions are metered only as traffic events. SDK loads, heartbeats and engagement pings don't count. Redirect hops don't count. Bot and crawler traffic is filtered before anything is tallied. Most importantly, once a wallet is attributed to your site, Mintfunnel keeps monitoring its onchain activity without consuming tracked events, so one active trader cannot burn through your monthly quota.

Overage behaves differently on each meter, and this is where a cheap plan can quietly earn its keep:

- **Tracked events** get a 20% soft grace period, then ingestion is throttled. You receive warnings well before that point.
- **Traffic events never stop collecting.** Passing the cap triggers a warning and an upgrade prompt, but no pageview is dropped.

Both indicators turn amber as you approach the limit and red at 100%. If a trial lapses without payment, the account falls back to Free rather than locking you out, and the historical data stays in place.

One more inclusion worth knowing if you also advertise: while you are actively spending on Mintfunnel ads or PR, traffic analytics comes attached at Starter's history window. It runs for 30 days after your last ad spend, or 60 days after your most recent paid PR order, whichever is longer. After that you drop to Free's 30-day view. This is a fallback, not a substitute: it does not give you onchain attribution, the higher event allowance, or extra data sources. 👉 [Start free and see both meters on your own traffic](https://app.mintfunnel.co/auth/register?intent=attribution&ref=6GTQSBJV)

## Add-on or upgrade? The $20 versus $200 question

Paid plans can buy capacity without changing tier: **$10 per month per extra data source**, and **$20 per month per extra 5,000 tracked events**.

Set those against the upgrade gap. Moving from Starter to Pro costs $200 more per month. It buys 40,000 additional tracked events, 5 more data sources, three-year history, and webhooks. If events are the only thing you're short on, a $20 bundle is an order of magnitude cheaper than a $200 jump. Same logic for sources: $10 each beats paying $200 to get five of them.

The rule I'd apply: add-ons win when your gap is one-dimensional and temporary, such as a token launch month with a spike in wallet connects. Upgrade when you need a feature that isn't sold separately, and webhooks is the clearest example, since it pushes every attributed conversion into your own systems as it happens. Full-account CSV export and custom contract tracking sit above that on Scale.

A billing detail for annual customers: add-ons on a monthly plan attach to the Analytics subscription, while annual plans use a separate monthly add-on subscription, so Stripe may show two invoices. Removing a data source is refused while it is still connected, so disconnect first.

## What advertising costs

Mintfunnel sells one ad format, a native recommended-content card (image of at least 191×100 pixels plus a headline) placed beside editorial content on crypto media sites. You pay by the click from **$0.25**, or by the thousand viewable impressions from **$1.00**, with bids moving in $0.10 steps. Both models compete in one second-price auction ranked by effective CPM, so you never pay more than your bid. There is **no subscription and no contract**, and campaigns start at **$50**.

A viewable impression has a contract definition: at least 50% of the ad's pixels inside the visible area of an active browser tab for one continuous second, measured by Mintfunnel's own code. Clicks are free on CPM campaigns, and invalid traffic is filtered before billing. Approval takes 4 to 8 business hours, up to 48 at peak. Opening an account needs a name, email and password, with no identity verification; payment goes through Stripe or USDC on Ethereum mainnet, the latter verified manually.

Two things to keep straight. The pricing page estimator defaults to $0.48 per click, a $10.00 CPM and a 2.10% click-through rate, labelled as platform averages, so treat them as a modelling assumption rather than a quote. And targeting is thin: a November 2026 side-by-side review by adbench recorded the campaign form offering country (optional), schedule, daily budget and total budget, with no site or device targeting. The terms also reserve the right to decide which pricing models are available to an account.

## Press release pricing, all seven tiers

| Package | Price per release | Guaranteed pickups | Best for |
| --- | --- | --- | --- |
| On-Demand | **$99** | None (you pick the media) | Testing distribution with no commitment |
| Basic | **$299** | 4+ | A first announcement with a coverage floor |
| Starter | **$1,399** | 9+ | SEO-optimised release plus Telegram support |
| Growth | **$2,899** | Top publication coverage | Named outlets such as Cryptopolitan, BraveNewCoin, CoinCodex and Bitcolumnist |
| Launch | **$6,499** | 75+, 75M+ audience reach | A mainnet or token launch with a dedicated manager |
| Hypergrowth | **$12,999** | 125+, Tier-1 | CoinTelegraph and CoinMarketCap-level coverage, video support |
| Epic | **$21,999** | Highest guaranteed tier | White-glove service and a custom coverage report |

Every order is a one-off charge for a single distribution, with same-day distribution and analytics included. The catch sits in the terms rather than the price card: the price card sells a pickup count, while the contract states that specific outcomes such as placements, clicks or engagement are not guaranteed. The help centre adds that once submitted, a release typically cannot be edited or cancelled. 👉 [Check the PR ladder on the pricing page](https://mintfunnel.co/pricing?ref=6GTQSBJV)

## The contract terms that outlast the price

Four clauses are worth reading before you deposit anything.

**Refunds are described inconsistently.** The help centre's withdrawal policy, last updated in July 2025, says unused deposits can be refunded upon request, and the billing page repeats that line. The terms, re-dated 10 October 2026, never promise a returnable deposit: they refuse refunds once a press release has been distributed, note that payments from exchange wallets may not be refundable, and answer a chargeback filed without contacting support first with permanent account suspension and loss of any refund claim.

**Invalid traffic comes back as balance, not money.** A billing clause added in October 2026 credits reversals to your account balance rather than the original payment method, and disputes must be raised within 30 days.

**Disputes go to arbitration in Delaware.** The terms name the American Arbitration Association, a single neutral arbitrator in Newark, Delaware, and a class-action waiver. A pre-dispute notice must include nine specified items, including device type, operating system, browser and known IP; missing any of them makes the notice procedurally deficient. The liability cap is the greater of twelve months of payments or **$100**, which means a $50 ad account effectively caps at $100.

**Your brand comes with a licence.** Using the platform grants CB Platforms and its affiliates a worldwide, royalty-free, sublicensable, perpetual licence to use your name, logo and trademarks, and to turn campaign performance into case studies.

Public sentiment is not strong. On 16 November 2026, Trustpilot showed **1.8 out of 5 from 57 reviews, 47 of them one-star**. That's a small sample and I wouldn't read it as a verdict on the analytics product, but it's the number you'll find if you look, so it belongs here.

## How it compares with Coinzilla on the money

If you're weighing networks, the entry terms differ sharply. Coinzilla requires **€100 upfront** (about $110 at the ECB rate of 1.1052 on 13 November 2026) and a **€50 daily minimum per campaign**, and it runs advertisers through an identity check via iDenfy. Mintfunnel's floor is $50 with no KYC. Coinzilla's refund clause is one capitalised sentence allowing a refund only when Coinzilla itself ends the agreement for reasons not attributable to the user, and it contracts as Sevio Digital Limited under Irish law with liability capped at fees paid. On the same November 2026 date, its Trustpilot score was 3.0 from 105 reviews.

Layout and inventory claims differ too. Mintfunnel's own pages give three different network sizes: 500+ crypto sites on the homepage, 100+ on the ad-network and publisher pages, and 60+ Web3 media sites in a Coinbound ranking updated in July 2026. Coinzilla doesn't publish a count at all.

## Which tier to buy

Match the tier to the constraint that will actually bind you:

- **Only need onchain attribution and 30 days of history:** Free, indefinitely. No card, no ad spend required.
- **Need 12 months of history, 5 data sources, and a $99 budget:** Starter, and take the annual price at $950 if you're staying past March.
- **Need webhooks to stream conversions into your own warehouse, or expect to pass 10,000 tracked events a month:** Pro at $299, or $2,870 annually.
- **Need custom contract tracking for an unrecognised contract, or full-account CSV export:** Scale at $999. Go in knowing there's no trial and the card is charged on selection.
- **Short on exactly one thing:** buy the $10 data source or the $20 event bundle instead of moving up a tier.

Before you pay, open the billing page and look at both meters for a week. Whichever one is climbing faster tells you whether you need events, traffic headroom, or neither. 👉 [Compare the four Analytics tiers and pick one](https://mintfunnel.co/pricing?ref=6GTQSBJV)
