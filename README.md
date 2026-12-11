# Windsor.ai vs Supermetrics pricing: which is cheaper for one client, for 20 clients on 5 platforms, or for a team that needs BigQuery? (All plans, real annual costs, and the limits the price pages leave out)

Windsor.ai's cheapest paid plan is **$19 per month billed yearly** ($23 month to month). Supermetrics' cheapest is **$44 per month billed yearly** ($59 month to month). What that $19 buys is 3 data sources, 75 accounts in total and unlimited users; the $44 buys 2 data sources, 2 accounts per source and one user.

So Windsor is cheaper at the door. The number that decides your actual bill, though, is the billing unit. Windsor charges by data sources plus one shared pool of accounts that every source draws from. Supermetrics charges by sources, accounts *per source*, destinations and users, each with its own cap and its own add-on price. Once you pass a handful of accounts, those two models stop being comparable at the plan level.

> **Quick pick.** Most single-brand marketers and small agencies should look at **Windsor.ai Basic at $19/month billed yearly** (3 sources, 75 accounts, unlimited users). Agencies running 5+ platforms and 76–200 ad accounts should price **Plus at $249/month billed yearly**. If you need a warehouse, a Data API or an AI dashboard builder on Supermetrics, none of its self-serve plans include them, and the comparison moves to an Enterprise quote on both sides.
> 👉 [See every Windsor.ai plan and the current price](https://windsor.ai/pricing/?fpr=li-353182)

## All Windsor.ai plans and prices (checked November 2026)

| Plan | Sources / accounts / users | Refresh | Price (monthly / yearly, per month) | Buy |
| --- | --- | --- | --- | --- |
| Forever Free | 1 / 1 / 1 | Not stated | $0 | [Start free](https://windsor.ai/?fpr=li-353182) |
| Basic | 3 / 75 total / unlimited | Daily | $23 / $19 | [Check Basic](https://windsor.ai/?fpr=li-353182) |
| Standard | 7 / 75 total / unlimited | Daily and hourly | $118 / $99 | [Check Standard](https://windsor.ai/?fpr=li-353182) |
| Plus | 10 / 200 total / unlimited | Daily and hourly | $299 / $249 | [Check Plus](https://windsor.ai/?fpr=li-353182) |
| Professional | 14 / 500 total / unlimited | Down to 15 minutes | $598 / $499 | [Check Professional](https://windsor.ai/?fpr=li-353182) |
| Enterprise | Up to 200 / up to 50,000 / unlimited | Down to 15 minutes | Quote | [Request a quote](https://windsor.ai/?fpr=li-353182) |

Three details sit outside the table. The free plan keeps **30 days of history**, so it works for testing one client, not for trend analysis. Basic and the free plan are capped at 5 destination tasks (a destination task is one scheduled sync to one place); unlimited destinations start at Standard. Enterprise adds white-labeling, so the authorization links your clients receive carry your agency's brand, plus SSO, custom connector development and payment by invoice.

## All Supermetrics plans and prices (same check date, USD)

| Plan | Sources | Accounts | Users | Price (monthly / yearly, per month) |
| --- | --- | --- | --- | --- |
| Starter | 2 | 2 per source | 1 | $59 / $44 |
| Growth | 7 | 7 per source | 2 | $222 / $177 |
| Enterprise | All, including 39 premium connectors | Custom | Custom | Quote |

The European price list quotes Starter at €39/month and Growth at €159/month, which is a currency and region difference rather than a discount, so don't mix the two figures in one budget.

Starter and Growth each include **one core destination** chosen at checkout: an AI chat, Looker Studio, Sheets, Excel or Power BI. Extra destinations, extra sources, extra accounts and extra users are paid add-ons with ceilings. Accounts can be added at roughly €10 each up to 20 per source; the 21st account on any single source requires an Enterprise quote. Warehouses, the Data API and Supermetrics Studio are Enterprise-only. There is no free plan, only a 14-day trial that doesn't ask for a card. Supermetrics also meters AI credits, so heavy AI use has a cost dimension Windsor doesn't have.

## What the first year actually costs

Windsor Basic on annual billing is **$228 for the year**; paying monthly instead costs $276, so the annual discount is worth $48.

Supermetrics Starter on annual billing is **$528 for the year**; monthly billing comes to $708 at the current $59 rate. That's $300 more than Windsor Basic in year one for 2 sources and 2 accounts per source against 3 sources and 75 shared accounts.

Windsor Standard at $99/month yearly runs **$1,188 per year** ($1,416 if you pay monthly). That's the first tier with hourly refresh and unlimited destination tasks, and it's still below Supermetrics Growth's annual $2,124.

👉 [Start with Basic at $19/month billed yearly](https://windsor.ai/?fpr=li-353182)

## The agency case: 20 clients, 5 ad platforms, 100 ad accounts

This is where the two pricing models separate, and where most comparisons stop at "Windsor is cheaper" without doing the arithmetic.

Take 20 clients, each with accounts on 5 platforms. That's 5 data sources and 100 ad accounts.

On Windsor, Basic and Standard both stop at 75 accounts, so you land on **Plus at $249/month billed yearly, or $2,988 per year**. That covers 200 accounts, which leaves room for about 40 clients at the same density, and it includes warehouse destinations if you want BigQuery in the loop.

On Supermetrics, 5 sources and 100 accounts means **Growth at €159/month plus extra ad accounts at €10 each**, capped at 20 per source. Supermetrics doesn't publish whether the extra-account fee is charged per source or once across the subscription, so the total lands somewhere between roughly **€290 and €810 per month**, more if you add a second destination or a third user. Client 21 on the same source needs an Enterprise quote regardless of budget.

The gap isn't a rounding error. At the low end of that range Supermetrics costs about the same as Windsor Plus; at the high end it costs two to three times more, for a plan whose headline configuration is 7 sources and 7 accounts per source.

## What Windsor's lower price does not include

The free plan is a test slot, not a working setup: 1 source, 1 account, 1 user, 5 destination tasks, 30 days of history. Cross-source questions through the AI assistant need a paid plan.

Annual Windsor plans are **not refundable**. You can downgrade whenever you like, but a yearly payment is not coming back, which is why the 30-day trial exists.

There's no native AI workspace. Windsor has no equivalent of Supermetrics Studio, where AI builds dashboards inside the vendor's own product. You use Windsor through Claude, ChatGPT, Cursor, Gemini CLI, Grok or Windsurf instead.

On the security paperwork, both vendors hold SOC 2 Type II and host data in the EU. Only Supermetrics lists ISO 27001, so if your client contracts name that standard, Windsor needs a conversation before it needs a purchase order.

## What Supermetrics' price buys that Windsor's doesn't

Write access on Supermetrics is governed at the ad-account level: an owner or admin enables it per account, approvals can be required, budget guardrails can be set, and every change lands in a changelog. Campaign Management covers seven ad platforms. Windsor's chat confirmations are simpler by comparison, one prompt at a time.

Business Context, available on every Supermetrics plan, stores reporting rules such as a fixed reporting currency and reapplies them in each AI conversation. That's a small feature that saves real time across recurring client reports.

Enterprise brings the warehouse loading, the Data API and Studio. The catch is that all three sit behind a quote, so Growth's $177/month is not the price of "Supermetrics with BigQuery."

## MCP and AI write access: where the documentation needs checking

Windsor's MCP ships on **every plan including the free one**, with 18 tools covering data retrieval, field lists and action execution. It connects over OAuth 2.0 or an API key, and the client list runs from Claude and ChatGPT to Cursor, Gemini CLI, Grok and Windsurf. Write support covers 20 Meta actions (pause and enable, set budgets, create and duplicate ad sets, boost posts), each requiring confirmation, new objects starting paused, no delete action, and a global switch to turn writes off. Since May 2026 it can create and edit campaigns on Google Ads and Meta and change budgets on LinkedIn, TikTok and Microsoft Ads. Ignore any comparison page still calling Windsor read-only.

Supermetrics' MCP page states access two different ways: "with any subscription" and "included in plans that include Data API access." The Data API is Enterprise-only. Those two statements can't both be true, and the disagreement is on Supermetrics' own site, so confirm which applies to the plan you're buying before you rely on it.

One data point on speed, with the caveat attached: Windsor ran a test on 27 October 2026 with three prompts through Claude on both connectors, three runs each. Windsor answered in about a minute with 2 tool calls per prompt; Supermetrics took 3 to 4 tool calls per prompt, with its first answer inside a minute in a separate test. Both tools returned correct answers. This was a vendor-run test published on Windsor's own blog, so treat it as a directional signal, not a benchmark.

👉 [Connect Windsor MCP on any plan, including the free one](https://windsor.ai/?fpr=li-353182)

## Reviews: identical G2 score, very different sample sizes

Both sit at **4.4 on G2**, but Windsor's score comes from about 90 reviews and Supermetrics' from more than 800. On G2's sub-scores Windsor leads on quality of support (8.9 vs 7.8), ease of admin (8.6 vs 8.0), product direction (9.2 vs 7.9) and "good partner" (9.2 vs 8.2); ease of use and ease of setup are level.

Trustpilot is harsher on both: Windsor around 3.6–3.8 from roughly 94 reviews, Supermetrics 1.5 from 32 reviews with 84% of them one star. The complaint themes differ. Supermetrics reviewers describe 12-month contracts that auto-renew, price increases after repackaging, a 60-day renewal notice window, and no way to reduce seats mid-term. Windsor reviewers describe renewal charges and the no-refund policy on annual plans.

G2 also reports time to go live: about one month for Windsor across 16 responses, about two months for Supermetrics across 182.

## Which one to buy

- **Testing one client or one brand:** Windsor Forever Free, then Basic at $19/month yearly once you need a second or third source. Three sources and 75 accounts cover most single-brand stacks, and $228 a year is the smallest real commitment in this comparison.
- **Agency with 3–10 platforms and under 76 accounts:** Windsor Standard at $99/month yearly. Hourly refresh and unlimited destination tasks are the two things you'll miss on Basic.
- **Agency past 75 accounts:** Windsor Plus at $249/month yearly. On Supermetrics this is the point where you're stacking per-account add-ons toward a €290–€810 monthly bill and approaching the 20-per-source ceiling.
- **Team that needs data in BigQuery or Snowflake, a Data API, or a vendor-built dashboard tool:** Supermetrics Enterprise, quoted. Budget for it as an Enterprise purchase, not as Growth plus extras.
- **Team whose security review requires ISO 27001, or that needs per-account write approval with a change log:** Supermetrics, and confirm the MCP access question in writing first.

Two things to settle before you enter a card number. First, whether your reporting actually needs a warehouse destination, since that single requirement moves Supermetrics from a $177/month plan to a quote. Second, whether you can live with a non-refundable annual payment, because Windsor's discount is real but one-way.

👉 [Compare the Windsor.ai plans on the pricing page before you commit](https://windsor.ai/pricing/?fpr=li-353182)
