# Webshare free trial: is there one, do you need a credit card, and can the free plan test residential proxies? (full plan and price table)

Webshare has no free trial in the usual sense. What it has instead is a permanent free plan: 10 shared datacenter proxies, 1GB of bandwidth per month, no credit card, no expiry date. The part most "free trial" searches miss is that this free layer covers datacenter IPs only, so if you came to test rotating residential proxies, it tells you nothing about the product you actually want to buy.

Below is what the free layer does and doesn't prove, the 48-hour refund window that functions as a paid trial, every plan and price on the current pricing page, and the limits that only show up in the help center.

## What you actually get for free

Ten shared datacenter proxies, 1GB a month, $0, no card, no end date. Both HTTP and SOCKS5 work, and the official help center says these proxies "never expire" and that Webshare will not charge for them.

Two details matter more than the headline number. The 1GB is for the whole free plan, not per proxy; Webshare uses the same wording on its 250GB paid plans, where the allowance covers the plan rather than each IP. And the proxies are shared with other users, which the help center admits can get them blocked by some sites.

A third-party review published in May 2026 ran 15 requests through the free proxies and got HTTP 200 on all 15, including requests to Google, with no CAPTCHAs or blocks. Average response times were 1.25s from a UK proxy (1.05s against Google), 1.91s from a US proxy and 2.80s from a Japanese one.

That result tells you the free tier is good for: confirming authentication works with your stack, checking IP authorization, exporting a proxy list, exercising the API, filtering by country within the datacenter pool, and scraping easy public pages. It does not tell you anything about residential success rates, 195-country targeting, concurrency under load, or targets that require ID verification.

👉 [See all Webshare plans and per-GB pricing](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8)

## Quick pick: where most readers should start

> **Testing the waters, or need a few IPs for light checks?** Stay on the free plan. 10 proxies, 1GB a month, no card.
> **Running daily scrapes on ordinary sites?** Shared datacenter at $2.99/month for 100 proxies with 250GB is the cheapest sane starting point.
> **Need home IPs for price monitoring, ad verification or SERP checks?** The free plan can't help. Rotating residential starts at $3.50 for 1GB, and the 48-hour refund window is your only no-risk test.

👉 [Start the free plan — 10 proxies, no card required](https://www.webshare.io/?referral_code=ojw9i0sq22m8)

## Every Webshare plan and price

| Plan | What you get | Starting price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Free | 10 shared datacenter proxies, 1GB/month, no card | $0 | No expiry | [Start free](https://www.webshare.io/?referral_code=ojw9i0sq22m8) |
| Shared datacenter | 100 shared IPs, 250GB | $2.99/mo ($0.0299/proxy) | Monthly or yearly | [Pick a proxy count](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Private datacenter | 25 IPs, up to 2 users per IP, 250GB | $18.52/mo ($0.741/proxy) | Monthly | [See private datacenter](https://www.webshare.io/private-datacenter-proxy?referral_code=ojw9i0sq22m8) |
| Dedicated datacenter | 20 IPs you alone use, 250GB | $26.60/mo ($1.33/proxy) | Monthly | [See dedicated datacenter](https://www.webshare.io/dedicated-datacenter-proxy?referral_code=ojw9i0sq22m8) |
| Shared static residential | 20 fixed shared IPs, 250GB | $6.00/mo ($0.30/proxy) | Monthly or yearly | [See static residential](https://www.webshare.io/static-residential-proxy?referral_code=ojw9i0sq22m8) |
| Private static residential | 25 fixed IPs, few users each, 250GB | $23.16/mo ($0.926/proxy) | Monthly | [See private static residential](https://www.webshare.io/private-static-residential-proxy?referral_code=ojw9i0sq22m8) |
| Dedicated static residential | 20 fixed IPs, exclusive, 250GB | $42.00/mo ($2.10/proxy) | Monthly | [See dedicated static residential](https://www.webshare.io/dedicated-static-residential-proxy?referral_code=ojw9i0sq22m8) |
| Rotating residential | Per-GB residential traffic, $3.50/GB at 1GB down to $1.40/GB at 3,000GB | $3.50/mo for 1GB | Monthly or yearly | [Check the residential plan](https://www.webshare.io/residential-proxy?referral_code=ojw9i0sq22m8) |

A few things sit outside that table. Datacenter plans scale by proxy count, and the discounts are real: 1,000 proxies cost $0.0269 each, 5,000 cost $0.0239, and 60,000 drop to $0.0179, which is 40% off the base rate. Unlimited-bandwidth datacenter plans guarantee at least 10TB under the fair usage policy, and past your threshold speeds can fall to 10 Kbps. Add-ons are flat-priced: unlimited IP authorizations cost $5.00/month (one comes with every account), high concurrency adds $1.12/month and the high priority network adds $0.75/month on a 100-proxy shared plan, and the high quality IP option carries a 30% premium that takes 20 dedicated static residential proxies from $42.00 to $54.60.

The advertised "$1.40/GB" residential rate requires the 3,000GB tier at $4,200.00/month. The struck-through $7.00/GB beside each residential tier is a list price nobody pays, not a limited-time promotion.

## The 48-hour refund window is the closest thing to a paid trial

If you want to test residential proxies, this is the only path. Webshare refunds a purchase if you ask within 48 hours, your usage stays under 0.1GB on rotating residential, under 1GB on proxy server or static residential plans, and your plan has fewer than 1,000 proxies.

That 0.1GB ceiling is the constraint worth thinking about. It is enough to confirm the endpoint authenticates, that your geo-targeting parameters resolve to the country, state, city, ZIP or ASN you asked for, and that a handful of target sites return 200. It is not enough to run a real pipeline: a scraping job that pulls a few thousand product pages will burn through 0.1GB before you have a success-rate number worth trusting, and you would then be outside the refund terms.

Treat it as a connectivity and targeting check, not a benchmark. Buy the smallest residential tier, verify the plumbing, and decide before the 48 hours are up.

👉 [Check the $3.50/1GB residential plan](https://www.webshare.io/residential-proxy?referral_code=ojw9i0sq22m8)

## Where the free plan stops being enough

Four thresholds decide it.

**Bandwidth.** 1GB a month is roughly a few thousand text-heavy page loads. Anything involving images, video, or a daily crawl of a large catalog will blow past it. Paid datacenter plans include 250GB.

**IP reputation.** The free proxies are shared datacenter addresses, and the help center says outright that some sites block them. If your target runs serious bot detection, you are testing the block page, not the proxy.

**Pool type.** Free is datacenter only. Rotating residential is a separate product with its own pricing, and datacenter plus static residential cover 50+ countries while rotating residential covers 195. Free-plan country filtering happens inside the smaller datacenter pool.

**Volume of IPs.** Ten proxies is fine for testing one scraper. It is not enough for parallel workers, per-thread IP assignment, or anything where you want distinct IPs per request.

## Yearly billing: 30% or 33%?

Webshare's own sources disagree, and the company hasn't reconciled them. The billing toggle, the help center and the pricing API all say 30% off. The price cards for shared datacenter and shared static residential show closer to 33%, and rotating residential is exactly 30% in both places. Which figure checkout actually charges is not something the public pages settle.

The 12-month arithmetic on current prices:

- 100 shared datacenter proxies: $35.88 on monthly billing, $25.12 on yearly, a $10.76 difference.
- 100 shared static residential proxies: $360.00 monthly, $252.00 yearly, a $108.00 difference.
- 50GB of rotating residential traffic: $1,470.00 monthly, $1,029.00 yearly, a $441.00 difference.

Yearly billing means paying the full 12 months upfront, which interacts badly with the 48-hour refund window if you change your mind in week three. For a first purchase, monthly costs more but keeps your exit open.

## What the pricing page doesn't tell you

- **No mobile and no IPv6.** Neither product exists in the catalog. If your workflow needs mobile carrier IPs or IPv6 endpoints, Webshare is the wrong vendor regardless of price.
- **No scraper API.** Proxies only. You bring your own fetching and parsing layer.
- **KYC can gate residential targets.** Some residential destinations require ID verification to unblock, and the terms allow Webshare to demand full identity verification if it suspects prohibited activity. Banned uses include ticket bots, ad fraud and collecting non-public data.
- **No PayPal, no crypto.** Cards, Google Pay and Apple Pay only. Teams that expense through PayPal or pay in crypto are stuck.
- **The rotating residential connection limit is unpublished.** You will not find it on any product page, so concurrency planning has to be empirical.
- **The static residential pool size contradicts itself.** Webshare's pages state both 100K+ and 60,000.
- **Not all static residential IPs read as residential.** Proxyway's testing, as reported in a 2026 pricing review, found that most US static residential IPs were not classified as residential by detection services. If residential classification is the whole point of buying static residential, test before committing.
- **Oxylabs acquired Webshare in 2022**, which makes it likely that Webshare's residential pool is supplied by Oxylabs infrastructure. Useful context if you are comparing the two on price.

The company's own claims, for what they're worth: 80M+ residential IPs across 195 countries, 500K+ datacenter and ISP IPs, 99.97% uptime on proxy server products, 64,000+ customers and a 4.1/5 Trustpilot score.

## Short comparison: when a different vendor fits better

Three alternatives with verified pricing, purely informational.

**DataImpulse** sells residential traffic at $1/GB pay-as-you-go with no expiry. If your residential volume is small and intermittent, and unused bandwidth rolling over matters to you, that pricing structure beats a monthly subscription.

**Evomi** prices its Core residential plan at $49/month for 100GB, or $0.49/GB. That is cheaper per gigabyte than Webshare's residential ladder at any tier below roughly 1TB.

**Decodo** (formerly Smartproxy) offers a 3-day, 100MB trial that requires card details, with a 3GB minimum subscription at $11.25/month and $4/GB pay-as-you-go. It is a genuine trial, but it is card-gated and its entry price is more than three times Webshare's 1GB tier.

The pattern: Webshare wins on the free tier and on cheap datacenter proxies. It loses on per-GB residential pricing at small volumes, and it has nothing for mobile or IPv6.

## FAQ

**Does Webshare have a free trial?**
No. It has a permanent free plan instead: 10 shared datacenter proxies and 1GB/month, with no time limit. Paid plans have no trial period.

**Do I need a credit card for the free plan?**
No. Sign-up works with an email address or Google sign-in, and no payment details are requested.

**Can I test residential proxies for free?**
No. The free plan is datacenter only. The closest option is buying the smallest rotating residential tier and requesting a refund within 48 hours while usage is under 0.1GB.

**Is the free plan really forever?**
Webshare's help center states the proxies never expire and will not be charged for. The limits are 1GB/month and shared datacenter IPs that some sites block.

**Can I get a refund?**
Within 48 hours of purchase, with under 0.1GB used on rotating residential or under 1GB on proxy server and static plans, and fewer than 1,000 proxies. Webshare's terms add that refunds are granted at its discretion, so keep usage well inside the thresholds.

**Does the free plan expire if I don't use it?**
Nothing in the official documentation sets an inactivity expiry. The bandwidth allowance resets monthly rather than accumulating.

## Which one to pick

Match the plan to the job, not to the discount.

Only need to confirm your code talks to a proxy, or want a handful of IPs for occasional checks? The free plan covers it and costs nothing, permanently.

Scraping ordinary public sites daily, with a few dozen workers? Shared datacenter at $2.99/month for 100 proxies and 250GB. Going higher on proxy count cuts the per-IP rate (1,000 proxies at $0.0269 each), but only if you will actually use them.

Need home IPs for SERP tracking, ad verification or price monitoring? Rotating residential from $3.50/GB, and use the 48-hour window to check targeting before you commit to a larger tier.

Three things to confirm before you pay: whether your card, Google Pay or Apple Pay account is the one you want on the subscription; whether your residential targets may require ID verification; and whether you can absorb a full year's payment upfront if you choose yearly billing. The first-order promotion that third-party deal pages advertise is applied at checkout, and the amount you actually see there is the amount that counts.

👉 [Open the free plan, or move up to 100 datacenter proxies for $2.99/month](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8)
