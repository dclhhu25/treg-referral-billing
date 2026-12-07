# treg referral code: what the $1 signup credit and the referral bonus actually pay for, how to enter the code, and what $5 buys (full billing table)

If you want a treg referral code that works, use this invite link: 👉 [Create a treg account through the invite link](https://go.treg.to/frvps). A new verified account starts with **$1.00** of call credit, once, with no card saved.

The referral bonus is a second, conditional thing. treg's terms say both sides *may* receive promotional balance **once the invited team adds funds**. It's marketing credit: it pays for calls through treg and can never be cashed out, refunded, or moved to another team. Public reviews record the amount as **$5 to each side**; the terms themselves don't state a number, so the figure that counts is the one your account shows before you pay.

Below: every billing item treg actually charges for, the referral rules that can void a reward, where a code goes and where it doesn't, and what $1 or $5 buys at real catalog prices.

> **Short version**
> - **Try it on the free $1 first.** Cheap SEO and SERP calls run at fractions of a cent, so a dollar covers thousands of them.
> - **Top up only if the $1 proves useful.** That top-up is also what triggers the referral credit on both sides.
> - **Check the displayed amount before paying.** The reward has a holding period and a cap that treg doesn't publish in the terms.
>
> 👉 [Start with the $1 credit through this link](https://go.treg.to/frvps)

## No plans, no seats: the full billing table

treg doesn't sell tiers. There is no subscription, no per-seat price, and no monthly minimum. You prepay a balance by card, and each catalog call served on treg's own provider accounts is metered against it at the provider's own rate, shown before you call. Zero markup, and that promise sits in the terms rather than only on the pricing page.

That's why the table below lists billing items instead of packages. Every row is a thing you can be charged for, or a thing that's free.

| Billing item | Price | When it applies | Can you get it back? | Entry |
| --- | --- | --- | --- | --- |
| Signup credit | **$1.00**, once per verified identity | New verified account, one team only | No. Call credit only, never cash | [Claim the $1 credit](https://go.treg.to/frvps) |
| Catalog call on treg's provider key | Provider's own rate, 0% markup | You call an endpoint nobody on your team holds a key for | n/a, metered | [Open an account](https://go.treg.to/frvps) |
| Your own key, registered tool, connected account | **$0** | Your key always wins, so the call isn't metered | n/a | [Register your keys](https://go.treg.to/frvps) |
| Repeat answer from the team archive | **10%** of the price (free on your own key) | Your team already paid for that answer once | n/a | [See how metering works](https://go.treg.to/frvps) |
| Friend referral credit | Recorded at **$5** per side by third-party reviews; terms only say "may receive" | After the invited team adds funds, following a short hold | No. Never redeemable, refundable, or transferable | [Use the invite link](https://go.treg.to/frvps) |
| Affiliate commission | **20%** of paid top-ups for 6 months after a team's first payment | Approved partners only; 30-day hold, $100 payout floor | Paid in cash through the partner portal | [Apply from your account](https://go.treg.to/frvps) |
| Self-hosting the open-source engine | $0 for the software, your own infra costs | Apache-2.0, with a no-competing-hosted-registry clause | n/a | [Get the hosted service instead](https://go.treg.to/frvps) |

One row deserves a note: the minimum top-up isn't published, because the top-up screen sits behind sign-in. The open-source code defaults to a **$10 minimum and a $2,000 maximum** per top-up, suggests $10/$50/$100/$200, and adds 5% to 15% bonus credit on top-ups of $50 or more (as promotional credit, never refunded). The hosted service's own settings aren't public, so read the number on the billing screen before you commit.

## How the referral reward is triggered, and what voids it

The trigger is funding, not signup. Someone opens your referral link, creates a team, and adds money. Until that payment lands, the referral produces nothing on either side. A referral directory that checked the terms in November 2026 puts it bluntly: signing up alone does not guarantee a reward.

What the terms do say, in §08:

- Both parties "may receive promotional balance once their team adds funds." The wording is conditional, which is why the $5 figure circulates as a review observation rather than a published rate.
- The credit is a **marketing credit, not money**. Spend it on calls. It can't be withdrawn, refunded, or handed to another team, and there's a short holding period before it lands.
- There's a **cap on how many referrals one person can be rewarded for**, shown inside the account rather than in the public terms. treg can also change the rewards or end the programme, though balance you've already earned stays yours.
- Rewards can be withheld or reversed, and the account behind them closed, where a referral looks self-dealt or artificial. The four named cases: inviting yourself, signing up more than once, paying with the same card, and the funding payment being reversed.
- The referrer sees your email address, your signup date, and whether your team has added funds. They don't see what you call or how much you spend.

The practical consequence: creating additional teams won't multiply your welcome credit. New verified accounts may get a one-time promotional balance for one team, and that's it. If you want to earn at volume, that's the affiliate programme, not the friend link.

The affiliate side is a different contract. Approval is manual and can be declined or revoked. You earn 20% of every paid top-up a referred team makes during the six months after its first payment, where "paid" means the amount actually paid after discounts and before tax. Promotional credit and referral credit never generate commission, enterprise SSO subscriptions don't either, and payments made without a treg account (an agent paying in stablecoin, for instance) don't count. Attribution goes to the last affiliate link opened, only to new customers, and only to the first team a person creates. A team that arrives through an affiliate link forgoes the friend referral reward. The team you bring gets its own offer: **$5 of bonus credit once its paid top-ups first reach $10**. Commissions are held 30 days and paid in cash once your balance hits **$100**.

Both programmes ban the same things: referring yourself, buying search or social ads on the treg name or close variants, listing your link on coupon, deal or cashback sites, spam, misleading claims, and fake accounts, clicks or signups. Breaking those rules cancels the commissions involved and can end the partnership.

👉 [Sign up through the invite link so the referral is recorded](https://go.treg.to/frvps)

## Where the code goes, and the CLI flag that is something else

This is the part almost nobody explains, and it costs people their referral.

A friend's referral code has exactly one supported entry point: the **link**. You open the invite URL with the reference in the query string, create your team, and the referral is attached. There is no position for a friend's code in `treg org create`.

The CLI flag looks similar and means something different:

- `treg login --ref CODE` is for the **binary CLI only**, and it records an **affiliate partner's** code. It's kept for the first team you create and consumed once you're inside a team. The same value can come from the `TREG_REF` environment variable or be written by `install.sh --ref CODE`.
- `treg org create "NAME" --ref CODE` is optional, also binary CLI only, and credits a new team to an affiliate partner. It falls back to whatever `treg login --ref` saved, then to `TREG_REF`.

Neither flag reproduces a friend referral. If someone hands you a personal invite code, use the link. If you're a partner with a code of your own and you're setting up from a terminal, the flags are how your attribution gets attached.

## What $1 and $5 actually buy

Real receipts beat estimates here, and treg publishes several.

| Run | What it did | Metered cost |
| --- | --- | --- |
| Keyword demand research (Sep 14) | 50 keywords: ideas $0.018, volume $0.09, trend $0.0012 | **$0.11** |
| Verified lead list (Sep 23) | 50 companies in, 27 passed a gate, 20 deliverable leads out | **$2.33** ($0.12 per usable lead) |
| Instagram creator discovery | Creator search plus profiles | **$0.20** ($0.008 per creator) |
| Ads lookup | Google on the shared key, Meta on the team's own Apify key | $0.015, and $0 for Meta |

Single-endpoint prices show the spread even more clearly. SpyFu's domain-competitor endpoint runs about **$0.0002 per row**, so $1 covers roughly 5,000 rows. Serpstat lands near $0.0005 per result, about 2,000 for a dollar. SE Ranking costs about **$0.0179 per call**, which turns the same dollar into roughly 55 calls. Catalog floors sit lower still: X from $0.0001 per success, TikTok from $0.0005, Instagram and YouTube from $0.001, company data from $0.000178, people and contact records from $0.00038.

So the honest answer to "what is $5 worth" depends entirely on what you point it at. Five dollars is about **25,000 SpyFu rows** or about **275 SE Ranking calls**. The credit behaves identically to cash inside treg; it just can't leave.

For a first session, the $1 is enough to run the keyword workflow twice over and still have change, which is the right way to test whether an endpoint returns data you'd actually pay for.

👉 [Run a few real calls against the free $1](https://go.treg.to/frvps)

## When metered calls cost more than a subscription

Per-call billing wins on sporadic, multi-tool work. It loses badly when one tool does most of your volume. Two verified break-even points:

- **Hunter.** treg's live catalog rate is **$0.0245 per successful email find**. A $34/month seat pays for itself at roughly **1,388 finds** in a month. Below that, metering is cheaper.
- **Semrush.** At $139/month, the equivalent is about **1,544 DataForSEO keyword batches** at $0.09 each, with up to roughly 1,000 keywords per batch.

One caution about the marketing: the homepage comparison panel quotes $0.004 per Hunter call and $0.006 per keyword-volume call, and those numbers don't match the live catalog on the day I checked. Hunter's real rate is $0.0245, and Semrush and Crunchbase run bring-your-own-key only inside treg, so those rows compare jobs rather than the same vendor. The panel is a useful illustration of the model. It is not a price list.

Failure handling matters for the math too. On per-success tools, a miss costs nothing; Hunter, Kitt and LeadMagic settled every miss at $0.00 in one published run, while Findymail billed all 27 calls at list rate including 7 misses. Check the billing unit with `treg catalog get` before you build a loop around an endpoint.

## Limits to read before you top up

The hosted service is in **early access**, and the terms say so plainly: no uptime commitment, no support commitment, provided as-is, features can change or be withdrawn. Don't make it your only copy of anything you can't re-fetch.

- **No published refund policy for paid balance.** The only refund-like mechanism is on asynchronous generation jobs (video, image), where the price is reserved at submission and the whole hold is released if the job fails or gets moderated. Promotional credit is never refundable.
- **X is the exception to "your own account is free."** A connection made through treg's own X app is metered per call, because X charges the app owner per use whoever consented. Bring your own X developer app and the calls go back to unmetered.
- **Overflow relays can change the price.** If treg's own account for a provider runs dry, a call may be served through a relay at the relay's real price, flagged in the `X-Treg-Served-Via` response header. Turn it off with `treg org overflow off` if you'd rather fail than pay a different rate.
- **`per_call` endpoints bill your own bad input.** The main docs say provider 4xx and 5xx errors are charged nothing; the integration guide narrows that, and a 4xx caused by your own malformed input does bill on per-call tools. Credential errors and quota errors never bill.
- **Capacity failures are free.** When treg's own provider account is exhausted, metered calls are refused before any reservation with HTTP 503 `provider_capacity_unavailable`, no charge, plus `resets_at` and alternatives in the body. Your own keys are unaffected; treg won't silently switch providers for you.
- **Guardrails exist for a reason.** A `maxCostUsd` ceiling or the `X-Treg-Route-Max-Cost` header rejects an over-budget call upfront with nothing charged, and routed capability calls default to a $1 per-call cap. Balance exhaustion returns HTTP 402 with `balance_micro`, `estimated_cost_micro` and a top-up link, and a daily spend cap bounds a runaway agent.
- **The catalog is large, and the counts vary.** You'll see figures from roughly 2,600 up past 3,700 endpoints depending on when the source was written. Treat it as thousands of endpoints across dozens of providers and check the specific one you need.

Third-party criticism is worth knowing about: a reviewer on Product Hunt pointed out that when several providers can do the same job, the listing doesn't make clear which is cheaper or more reliable, so you end up trying them. Enrich Arena, launched in September 2026, reads like the response to that complaint.

## What to do in your case

- **Just curious whether treg fits your stack?** Create the account, spend the $1 on the workflow closest to your actual job, and stop. No top-up, no card, no referral credit earned.
- **Low-frequency, many tools?** Meter it. A handful of SEO pulls, an enrichment pass, one ads lookup: $0.11 and $2.33 receipts are the normal shape of that spend, and the referral credit is a bonus on top of a top-up you were making anyway.
- **One tool, heavy volume?** Keep the subscription. Past roughly 1,388 Hunter email finds or 1,544 keyword batches a month, a $34 or $139 seat is the cheaper instrument, and treg's value drops to the long tail around it.
- **Bringing a team?** The referral is one per verified identity and one team, the reward lands only after your invitee funds their balance, and self-referrals, duplicate signups or a shared card are the fastest way to lose it.

Two things to confirm on screen before you pay: the reward amount and threshold currently displayed for your team (the terms don't fix a number), and the per-call price of the exact endpoint you plan to hit, via `treg catalog get`.

👉 [Create your account with the invite link and start on the $1 credit](https://go.treg.to/frvps)
