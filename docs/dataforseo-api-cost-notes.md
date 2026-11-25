# DataForSEO looks cheap per SERP: the queue, the multipliers and the $50 floor

DataForSEO sells SEO and search data by API: search results from Google, Bing and YouTube, keyword volumes, backlinks, on-page crawls, business listings and data on how AI assistants mention brands. It bills pay as you go from a prepaid balance. The headline price is very low, and the real cost depends on three choices you make in the request.

This note follows the [DataForSEO API review](https://www.onegtmlab.dev/tool-directory/research-and-scraping/dataforseo) in the OneGTMLab tool directory. Figures were verified on 25 Oct 2026. Check DataForSEO's own pricing page before you plan around a number.

## The headline price and its catch

A Google organic SERP of 10 results costs $0.0006 on the Standard queue. The same SERP costs $0.0012 on Priority and $0.002 live. That is $0.60 per 1,000 on Standard, which is why DataForSEO is a common pick for bulk pulls.

The catch is the turnaround. The Standard target is about 45 minutes. Priority returns within about a minute. Live answers within a few seconds, at roughly 3.3 times the Standard price. So the cheap price suits batch jobs that can wait, and it does not suit a screen where a person is watching a spinner.

Before you build, decide which of your calls is a batch and which is interactive. Price them separately.

## Multipliers hide in parameters

The per call price on a pricing page is the base. Several request parameters change it:

- Each search operator in a query multiplies the price by 5.
- Asking for more depth adds to the base for each extra 10 results.
- One rectangle option on the maps endpoints doubles the price.
- Including clickstream data on Labs endpoints doubles the price.
- On-page crawls start at $0.00015 a page and rise to $0.0051 a page with browser rendering.

None of these is hidden in the sense of being secret. They sit on the per API pricing pages. They are easy to miss when you only read the overview.

## Other prices worth having in your head

- Google AI Mode results: $0.0012 Standard, $0.0024 Priority, $0.004 live
- Google Ads keyword data: $0.06 Standard, $0.09 live, per task
- Backlinks and content analysis: $0.024 per task plus $0.000036 per row
- Business listings: $0.012 per task plus $0.00036 per item
- ChatGPT scraper results: $0.0012, $0.0024 or $0.004 per result
- LLM mentions: $0.10 per task plus $0.001 per row

## The prepaid wallet

You pay into a balance with a $50 minimum top up, and the balance never expires. When it runs out, requests fail. There is a $1 trial credit on sign up that does not expire. Creating more trial accounts breaks the terms and gets the account suspended, so do not try that route.

Two terms are worth reading. Identical duplicate tasks are billed and not refunded, so a retry loop with no check can cost real money. Refunds are limited to a 30 day window on a first time API credit purchase.

## Auth, limits and storage

Auth is Basic, built from the login and the API password shown on the access page. It is not a Bearer token, and that trips up people who copy a header from another API.

The account limit is 10,000 calls a minute. Standard endpoints accept up to 100 tasks in one POST. There can also be a daily spend cap on the account, and support can raise it. Live results are not stored. Standard results are kept for 30 days.

## Where it fits and where it does not

It fits:

- Bulk SERP pulls on the Standard queue
- Keyword volume and competitor research
- AI visibility checks across several assistants
- Technology lists and local business lists

It does not fit:

- Contact data such as emails and phone numbers
- Person level enrichment
- Anyone who cannot prepay $50

## A note on agents

DataForSEO has an official MCP server at https://mcp.dataforseo.com/v3/mcp. The api_request tool on the remote server can call any paid endpoint. An agent connected to it can spend your balance without per module limits, so gate it the way you would gate the REST API: keep a spend cap and log every task.

## What we did with it

For an AI visibility check we sent 20 questions to the ChatGPT scraper as one task array at $0.0012 each. The charge applied when we posted the tasks, and we collected answers with the free ready and get calls.

## Checklist before you start

1. Split your calls into batch and interactive.
2. Price each on Standard, Priority and live.
3. List the parameters that multiply price in your requests.
4. Add a duplicate check before you post a task.
5. Set a daily cap that matches your balance.

The full price table and rate limits are on the [DataForSEO review page](https://www.onegtmlab.dev/tool-directory/research-and-scraping/dataforseo).

Jainendra Ojha
Founder and CEO, OneGTMLab
