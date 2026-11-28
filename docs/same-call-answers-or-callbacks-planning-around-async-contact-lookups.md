# Same-call answers or callbacks: planning around async contact lookups

When you call a contact data API, two things can happen. The answer comes back in the same call, or you get an acknowledgement and the answer arrives later. That difference sounds small and turns out to shape your code, your queues and your error handling. Lusha and RocketReach take opposite approaches, and the comparison page spells out the consequences.

## The synchronous route

Lusha's V3 search, enrich, signal and score endpoints take 1 to 100 records per call and return results in the same call. The page lists this as the reason to pick Lusha if you enrich in batches. Your code is a simple loop: send up to 100 records, read the response, write the rows.

Lusha's rate limit is 25 requests a second per account on all endpoints by default, with the usage endpoint at 5 a minute. Hourly and daily quotas vary by plan and come back in response headers. Its key goes in a header named api_key, lowercase, exactly, and keys are managed in the API dashboard by admins and managers; extra keys are an upgrade.

## The asynchronous route

RocketReach person lookups are async. A bulk lookup takes 1 to 100 people per batch (10 to 100 on Universal), with results sent to a webhook, and up to 100 bulk jobs a day on self-serve plans. Webhooks set up in API settings receive person and bulk lookup results, with an optional HMAC-SHA256 signature, and the page says a webhook saves polling.

RocketReach's global limit is 10 requests a second, plus per-plan caps on person lookups: Essentials 15 a minute and 5,000 a month, Pro 50 a minute and 20,000 a month, Ultimate 100 a minute and 50,000 a month. Its key goes in the Api-Key header.

## What changes in your design

- **State.** With async results you need somewhere to remember which request each callback answers.
- **Failures.** A missing callback needs a timeout and a retry rule, which a synchronous call does not.
- **Throughput.** Same-call batching keeps the loop short, while webhooks keep the sender free to start the next batch.
- **Testing.** A synchronous call can be tested from a terminal. A webhook needs a reachable address.

## How each one charges

Lusha bills per data point: 1 credit per verified email, 5 credits per phone number, and search costs 1 credit per 1 to 25 results. If the data waterfall is on, Lusha's docs disagree on the price, since its Data Waterfall page lists flat per-field rates while its changelog says each field is charged at that provider's own rate. Plans run from a Free plan with 40 credits a month to Pro at $52.45 a month billed yearly, with the API, webhooks and signals. Annual plans grant credits upfront and reset unused credits at year end, and monthly Pro and Premium roll credits over up to 2 times the monthly amount. Signup asks for a phone number.

RocketReach sells "unlimited" emails under a yearly export allowance. Essentials is $399 a year, Pro $899, and API lookups use exports; a lookup with no verified email or phone is refunded. "Unlimited" sits under a fair-use cap of 10,000 lookups a month.

## What data comes back

Lusha returns work and personal emails, mobile and direct phones, title, seniority, department, previous jobs, firmographics, technographics, funding, intent topics and signals, and most data points refresh weekly. RocketReach returns professional emails graded A to F, personal emails, mobile and direct phones, job history, education, skills, social links, and NPI and licence data for US healthcare.

## Compliance and agents

Lusha lists SOC 2 Type II, ISO 27001, 27701, 27017 and 31700, and says requests it cannot fulfil for legal reasons return HTTP 451. RocketReach lists SOC 2 Type II and ISO 27001, per its security page. Lusha's MCP server at `mcp.lusha.com` has 50 tools. RocketReach's has 9 tools, and person and company search use no credits while lookups use lookup and export credits.

## The choice

Pick Lusha to pay per data point and enrich in batches of up to 100 returned in the same call. Pick RocketReach for "unlimited" verified emails under a fixed yearly price from $399 a year, and for personal emails as well as work emails.

All fifteen points are in the [Lusha vs RocketReach comparison of synchronous and async contact lookups](https://www.onegtmlab.dev/tool-directory/compare/lusha-vs-rocketreach), verified on 25 Oct 2026.

Jainendra Ojha, Founder and CEO, OneGTMLab
