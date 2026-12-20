# Is MilesWeb Reliable? Uptime Numbers, Renewal Pricing, Backup Exclusions, and Who Should Skip It

MilesWeb promises a 99.9% uptime SLA. Independent monitoring on a Premium plan has recorded 99.97% across 12 months, while a reviewer running checks every 30 seconds logged 97.87% over the past 365 days. Both figures are real; they come from different plans, different monitoring setups and different years.

The second fact that decides most purchases: shared hosting is served only from Indian data centers, even though MilesWeb advertises six locations across other product lines.

Put together, an India-facing blog or local business site on a modest budget can work well here. A site whose visitors sit in North America or Europe, or one that loses sales during a two-hour outage, is a poor match. The rest of this article lays out the evidence behind both conclusions, plus the billing and backup clauses that most reviews skip.

> **The plan most readers end up on:** Premium, ₹99/mo on a three-year term, with 25 websites, 50 GB NVMe storage and 50 email accounts. A 30-day money-back guarantee covers shared, WordPress and cloud plans; dedicated servers are excluded.
> 👉 [See current MilesWeb plan prices and what the 30-day refund covers](https://my.milesweb.com/aff.php?aff=8575)

## MilesWeb's shared plans, side by side

MilesWeb has operated since 2012 and reports 75,000+ customers and over a million hosted websites. Its shared lineup has four tiers. The configuration data below comes from reviews that published full spec tables; the prices are the three-year term rates those reviewers recorded, and the cheapest headline number almost always requires the longest prepayment.

| Plan | Websites | NVMe storage | Monthly visits | Price (3-yr term) | Buy |
| --- | --- | --- | --- | --- | --- |
| Starter | 1 | 10 GB | 10,000 | ₹69/mo | [Check Starter pricing](https://my.milesweb.com/aff.php?aff=8575) |
| Premium | 25 | 50 GB | 30,000 | ₹99/mo | [Check Premium pricing](https://my.milesweb.com/aff.php?aff=8575) |
| Unlimited | Unlimited | 75 GB | 125,000 | ₹149/mo | [Check Unlimited pricing](https://my.milesweb.com/aff.php?aff=8575) |
| Cloud Startup | Unlimited | 100 GB | 225,000 | ₹299/mo | [Check Cloud Startup pricing](https://my.milesweb.com/aff.php?aff=8575) |

The rest of the spec sheet matters as much as storage:

- **Starter:** 1 email account, 20 PHP workers, 300,000 inodes, 40 AI builder credits, no Node.js support.
- **Premium:** 50 email accounts, 40 PHP workers, 500,000 inodes, AI blog generator included.
- **Unlimited:** unlimited email accounts, 100 PHP workers, 700,000 inodes, one Node.js app.
- **Cloud Startup:** unlimited email accounts, 100 PHP workers, 3 million inodes, three Node.js apps.

Two things to check before paying. MilesWeb's regional sites use different tier names for shared hosting, so a plan called Standard or Ultimate on one storefront may not map cleanly onto Starter or Unlimited on another. And the rupee figures above are the rates independent testers published, not a quote for your country or currency. The checkout page is the only place where the number, the billing term and the renewal rate are all visible at once.

Beyond shared hosting, MilesWeb sells dedicated servers and Windows cloud plans:

| Product | Spec | Price | Note |
| --- | --- | --- | --- |
| DS 6C dedicated | 6 cores, 32 GB DDR4, 480 GB NVMe, 5 TB bandwidth, AMD EPYC 7C13 | ₹4,999/mo | Non-refundable under the billing policy |
| Windows Standard Cloud | Windows cloud instance | $9.99/mo | Renews at the same rate |

Every plan runs LiteSpeed with LSCache, Cloudflare CDN integration, free Let's Encrypt SSL, a web application firewall, malware scanning and a one-click WordPress installer.

## Uptime: 99.97% and 97.87% are both true

The official commitment is a 99.9% uptime SLA with service credits when a month falls short. 99.9% sounds airtight until you convert it: a 30-day month allows roughly 43 minutes of downtime. Credits also normally have to be claimed through support, and standard SLA language excludes scheduled maintenance and events outside the host's control.

Independent results scatter widely around that line:

- **99.97%** over 12 months on a Premium plan, above the official SLA.
- **99.94%** on another tester's live account over a measured period.
- **99.28%** in the worst month one monitoring setup recorded, below the industry standard.
- **97.87%** over the last 365 days, from a reviewer who has monitored accounts with BetterUptime since 2023 and recorded 99.95% that year, 99.97% in 2024, then 96.75% in 2025.

The last line is the most specific negative evidence available, and it comes from a single account on a single monitoring stack, not a fleet-wide audit. None of these figures describes every customer. What they do show is a service whose reliability moves with plan, server and period, so a review quoting one number as "MilesWeb's uptime" is telling you about that reviewer's account only.

Complaints follow the same pattern. Long-term customers have reported sites going down for hours at a stretch and repeated chat sessions to fix it. A business administrator on G2 described a production server being suspended without warning or email, with sales lost during the outage. Small sites and freshly migrated projects more often report stable environments. Shared hosting means shared neighbors, and one account hitting its limits can affect the experience of others on the same machine.

If you need a number you can put in a contract, ask support what the credit schedule looks like and how to claim it before you buy, then decide whether the pricing still works.
👉 [Compare MilesWeb's plans before committing to a term](https://my.milesweb.com/aff.php?aff=8575)

## Speed depends on where your visitors are

Test results from Indian locations land around **1.21 to 1.24 seconds**. The same sites tested from the United States load in roughly **4.01 to 4.27 seconds**. That gap is distance, and it is the single most predictable thing about MilesWeb's performance.

MilesWeb lists six data centers: India, the US, UK, Canada, Australia and Singapore. Shared hosting is the exception. Reviews that dug into the setup found Indian servers only on shared plans, which is why the US numbers stay near four seconds no matter how much caching you enable.

Cloudflare CDN helps with static files like images, CSS and JavaScript. It does not move your database or your server-side rendering closer to the visitor. A cached homepage can feel fast from Chicago while a logged-in user, a search query or a checkout page still waits on a server in Mumbai.

One load test with 20 virtual users found the entry-level shared plan degrading after about **4 concurrent real visitors**. A traffic spike is not the moment to discover that. If you expect a product launch or a seasonal rush, either buy a higher tier with more PHP workers or plan to upgrade before the spike, not during it.

The decision rule is short. Audience in India or South Asia, ordinary traffic, static or lightly dynamic pages: fine. Audience mostly in the US, UK or spread across continents: expect four-second loads unless you move to a VPS or cloud plan in a closer region.

## Support is genuinely fast; the review scores need a caveat

Live chat answers in under 10 seconds according to two independent tests, and support runs 24/7 without a bot gate before a human. Email and ticket responses are less consistent across reviews: one tester recorded replies within a minute, another described ticket turnaround in the range of several hours with limited depth on complex technical problems. Everyday help, migrations and billing questions get handled quickly. Debugging a tricky PHP or DNS issue may take escalation.

The ratings need to be read carefully.

- **Trustpilot:** a historical score of 4.9/5 from more than 13,000 verified reviews, cited by multiple reviewers. As of the most recent checks, the Trustpilot profile displays a warning that some reviews were removed for guideline violations and that the score is unavailable. That does not make every positive review fake, but it does mean the 4.9 cannot be quoted as a current figure.
- **G2:** 4.8/5 from 186 reviews.
- **HostAdvice:** 4.5/5 from 1,549 reviews.

Smaller review pools, more consistent numbers. Treat the aggregate sentiment as "many satisfied customers, some very unhappy ones" and weight the operational evidence in the uptime section more heavily than any star rating.

## The clauses that matter more than the feature list

This is where the decision usually turns, and where marketing pages and reviews tend to stop at "daily backups included."

**Backups exclude email and media files.** The terms (Section 16.3) reportedly exclude all email databases and media files from the automated daily archives. Backup retention is seven days, manual backups can be created, and selective restoration is available. One customer who lost business files after a server compromise was told recovery wasn't possible without an additional premium backup plan. If your site is mostly a gallery, a portfolio, a podcast archive or an email-dependent business, budget for separate storage or the paid backup add-on from day one.

**Outbound email is capped at 100 messages per hour** on shared accounts, with a 50 MB attachment limit across the board. One user had a 27 MB attachment bounce. Newsletters sent through the hosting account will hit this wall; use a dedicated email service for anything beyond transactional mail.

**Blacklisting carries a $250 fine**, rising to **$750** on a second offense (Section 3.4), with immediate suspension for any email activity that gets the server IP listed. A compromised WordPress plugin that starts sending spam can cost more than the hosting plan in a single afternoon.

**cPanel and Plesk price changes pass through immediately** (Billing Policy 21.3). Reseller and VPS customers have reported mid-contract invoices covering licensing increases, with server deactivation threatened for non-payment. The exception reviewers noted is the Windows Standard Cloud plan, which holds a flat $9.99 renewal.

**Dedicated servers are non-refundable** (Billing Policy 21.2), despite a 7-day refund mention on the product page. The policy document wins.

**The acceptable usage policy bans** game servers, proxy servers, escrow services and MLM projects.

**Staging is inconsistent across the lineup.** One reviewer found no staging environment and no temporary preview URLs on shared hosting, meaning previews require a live domain. Another describes staging as a feature of the WordPress-optimized plans. Those are likely different products, so confirm staging on the exact plan you're buying rather than assuming it.

If none of those limits touch how you use the site, the value holds up. If any of them do, the cheap headline price is misleading for your case.
👉 [Review MilesWeb's plans against the backup and email limits](https://my.milesweb.com/aff.php?aff=8575)

## Will the renewal price jump?

Reviewers disagree, and the disagreement is worth understanding instead of averaging.

One angle: promotional pricing is acquisition pricing, and renewal roughly doubles it. A reviewer citing the US storefront shows Starter moving from $0.99 to $1.99 per month and Premium from $1.89 to $3.49.

Another angle: 36-month plans renew at exactly the same rate, which those reviewers treat as MilesWeb's main difference from larger competitors.

A third: ₹69/mo renews at ₹69/mo, full stop.

The resolution sits in how renewals are quoted. MilesWeb's own renewal-pricing pages list a different renewal rate for each billing term, with monthly renewal costing considerably more per month than renewing on a 36-month term. So "renewal doubles" and "renewal never changes" can both be accurate descriptions of the same plan depending on which term the customer renews on and which promotional rate they started from. Short-term and promotional signups see the increase. Long-term renewals see little or none.

Three practical consequences. The 36-month prepay genuinely locks the rate, and it also locks your money for three years with a host whose recent uptime data has been uneven. A monthly or annual term costs more per month but keeps you mobile. Whichever you pick, screenshot the renewal price at checkout; that is the only figure the billing system will honor later.

The refund terms are clearer than the renewal terms: 30 days on shared, WordPress and cloud plans, and no refund at all on dedicated servers.

## Which setup fits which site

Match the plan to the site, not the other way around.

- **Personal blog or local business site with an Indian audience:** Starter, or Premium if you want more than one site or need a proper mailbox. Nothing above this is worth the money at low traffic.
- **Freelancer or small agency hosting client sites:** Premium at 25 websites or Unlimited at 125,000 monthly visits. Check PHP workers and inodes per site before you consolidate clients onto one account.
- **Site needing Node.js, Python or Django:** Unlimited, the first tier that supports developer scripts.
- **Modest WooCommerce store:** Premium or above, and verify PHP workers, database headroom and backup coverage for product images before launch. Test checkout while logged in, not just the cached homepage.
- **Anything that cannot tolerate a multi-hour outage:** not shared hosting here, and probably not this provider. The 97.87% trailing-year figure and the unannounced suspension complaints rule it out for revenue-critical infrastructure.
- **Dedicated server buyer:** DS 6C at ₹4,999/mo is a lot of machine for the money, and the purchase is final. Test the workload during the refund-free window you don't have.

Two things to confirm on the checkout page before you pay: the renewal rate for the term you selected, and whether the backup add-on is needed for your media and email. Both change the real three-year cost far more than the entry discount does.

👉 [Start with current MilesWeb pricing and the 30-day money-back guarantee](https://my.milesweb.com/aff.php?aff=8575)
