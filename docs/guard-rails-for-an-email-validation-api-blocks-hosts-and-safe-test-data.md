# Guard Rails for an Email Validation API: Blocks, Hosts and Safe Test Data

An email validation API is usually the last step before addresses reach a sequencer, so a bad afternoon with it can stall a whole campaign. ZeroBounce publishes unusually specific rules about what triggers a block, where your data is processed and how to test for free. Here are the points to set up before you scale a pipeline.

## Know what triggers a temporary block

The [ZeroBounce API review with rate limits, plans and docs links](https://www.onegtmlab.dev/tool-directory/verification/zerobounce) lists several rules that are easy to trip in a script that is only slightly wrong:

- 100 bad requests in one minute, for example a missing email parameter, causes a 1-hour block.
- More than 20 unknown results in a validate batch, more than once in an hour, causes a 1-hour block.
- 200 bad-key calls an hour on the credits endpoint causes a 1-day block.

The lesson is to validate your own inputs before they reach the API. A loop that sends empty strings 100 times is a way to lock yourself out.

## Match your batching to the limits

For real-time validation the limit is 80,000 requests per 10 seconds on standard accounts, and 100,000 on ZeroBounce ONE. Batch validation allows 30 requests per minute on standard, and 40 on ONE, with 100 emails per request. The credits call allows 80,000 an hour and the usage call 800 an hour.

The page flags a contradiction: the in-app batch validator says 5 uses a minute with a 30-minute block, while the docs say 30 requests a minute and a 10-minute block. Build to the stricter number if you are unsure.

## Choose the host on purpose

The default host, api.zerobounce.net, processes data in the EU. If you need US-only processing, use the api-us host and consent to US processing. There is also an EU-only host, and a separate bulk host. The review lists regional processing as one of the reasons to pick the tool, so decide which region your data policy requires before you write the base URL into a config file.

## Test for free with sandbox addresses

Sandbox addresses such as valid@example.com, invalid@example.com and toxic@example.com return fixed results without using credits. Use them in your test suite to prove that your code handles each status, including the sub-status and the do-not-mail flags for toxic and disposable addresses. It costs nothing, and it tells you whether your parser deals with every response shape before real money is involved.

## Understand the cost model

Validating one email costs 1 credit, whether through the API or in bulk. AI scoring, which handles catch-all addresses, costs 1 more credit per email on top of validation. Unknown results and duplicates cost nothing. Email Finder and Domain Search cost 20 credits per successful result, not 1, which makes ZeroBounce a poor choice for primary email discovery.

Pay-as-you-go packs start at 2,000 credits for $39 and run to 1,000,000 for $3,199, which is about $0.0195 down to $0.0032 per credit. The ONE subscriptions start at $79 a month billed annually for 10,000 credits and are cheaper per credit at every tier from 10,000 to 1,000,000. Credits do not expire only while a ZeroBounce ONE subscription is active. The free plan gives 100 validation credits a month for signups with a business or premium domain.

## Read the terms on external use

Under standard terms, the API may not be embedded in a third-party product or platform. That needs prior approval, a minimum commitment and the reseller program. If you build for clients, ask before you design the integration around it.

## One lesson about what "valid" means

The page includes a short note from the directory's authors: ZeroBounce is the last step in their email-finding waterfall, and a valid result confirms the mailbox exists but says nothing about whether it belongs to the person you are looking for. So a validated guess should never replace an address another provider has verified. That is a useful rule for any validation vendor, not just this one.

## Keys and the MCP option

Keys are created in the dashboard, with a master key that cannot be deleted and room for extra keys (the app showed 1 of 5 used), plus an optional IP whitelist and a separate warmup key. Pass the key as a query parameter or form field. For agent use there is an open source MCP server published on npm as @zerobounce/mcp, which runs locally.

Set the guard rails first, then scale the volume.

Jainendra Ojha, Founder and CEO, OneGTMLab
