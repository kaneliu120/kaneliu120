# HomeStars Contractors | Ratings, Phones & Websites

**HomeStars 服务商｜评分、电话与网站**

Local business / 本地商家 · Source: homestars.com · Full web page: [https://kaneliu120.github.io/datasets/homestars-com/](https://kaneliu120.github.io/datasets/homestars-com/)

The contractors HomeStars lists for one Canadian city, across all trades, delivered as a CSV file with the phones and websites their public profiles show.

| | |
|---|---|
| Coverage | Canadian home improvement contractors, ratings, available phone numbers and reviews from HomeStars.com, one row per entity. |
| Collection modes | City directory, Trade in a city, National trade, Contractor profile, Directory discovery, Company pages |
| Row contract | 1 row = 1 entity. Each row is one HomeStars contractor listed for the Canadian City you choose. |
| Output fields | 36 documented; free sample has 10 columns |
| Order size | 1–200 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/homestars-contractors) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/homestars-contractors?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/homestars-contractors) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/homestars-contractors.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/homestars-com/openapi.json) |
| Apify Store | [Apify Actor homestars-scraper](https://apify.com/lentic_clockss/homestars-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/homestars-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Local and Home Services Data team)](https://rapidapi.com/opendata-best-local-and-home-services-data/api/homestars-canada-contractors-directory) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-homestars-com.opendata.best/s/homestars-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source homestars-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/homestars-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/homestars-contractors.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/homestars-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/homestars-com/](https://kaneliu120.github.io/datasets/homestars-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/homestars-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/homestars-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per contractor, read from public HomeStars directory and profile pages in Canada.

You can see company names, listed trades and profile links, with reference numbers and the profile’s listing level. You can compare the contractor’s locality and province with the towns they say they serve. You can compare ratings and review counts, with phones and websites included only if public; emails stay empty on directory orders.

Coverage is all listed trades in one Canadian city from the City list.

### What the file contains

- **Contractors and trades.** You can see company names, listed trades and profile links, with reference numbers and the profile’s listing level.
- **Locations and service areas.** You can compare the contractor’s locality and province with the towns they say they serve.
- **Ratings and contacts.** You can compare ratings and review counts, with phones and websites included only if public; emails stay empty on directory orders.

### What does HomeStars Scraper do?

HomeStars Scraper collects public information from `www.homestars.com` in Canada, for contractor lists, local service comparison, or customer feedback. It does not submit contact forms or quote requests.

- **Contractors:** `city-list`, `trade-city`, `national-trade`, and `profile` return business rows.
- **Directory discovery:** `all-cities` and `all-trades` return directory entries, not contractors.
- **Company pages:** `privacy`, `about`, and `home` return HomeStars company information, not merchant contacts.
- **Reviews:** `includeReviews` is off by default. Each review is a separate `rowType=review` row, billed the same and sharing the contractor's row allowance.

### What data can you extract from HomeStars?

Fields depend on the page and what HomeStars publishes. Each heading names the rows' `rowType`.

#### Contractor directory rows: `rowType=list`

| Field | Description |
| --- | --- |
| `id` | Exact profile slug |
| `entityId` | Typed identity across contractor row types |
| `serviceProId` | Separate numeric contractor identifier, when available |
| `name` | Business name |
| `url` | HomeStars profile address |
| `rating` | Rating |
| `reviewCount` | Review count |
| `phones` | Available public phone objects |
| `web.website` | Public business website |
| `address.locality` | City or locality |
| `listingTier` | Listing category, when available |

#### Contractor profile rows: `rowType=profile`

Profiles also carry the identity and rating fields above.

| Field | Description |
| --- | --- |
| `id` | Exact profile slug |
| `name` | Business name |
| `phones` | Available public phones |
| `emails` | Public emails, often empty |
| `address.locality` | Business locality |
| `web.website` | Public business website |
| `professions` | Trade information |
| `workArea.localities` | Listed service areas |
| `leadAbsences` | Reasons contact fields are absent |

#### Review rows: `rowType=review`

| Field | Description |
| --- | --- |
| `reviewId` | Review identifier |
| `parentId` | Contractor's profile slug |
| `parentName` | Contractor's name |
| `parentUrl` | Contractor's profile |
| `rating` | Review rating |
| `text` | Review body |
| `reviewer` | Reviewer; absent when anonymous |
| `reply` | Contractor reply, when present |
| `createdAt` | Review timestamp |

#### City rows: `rowType=city`

| Field | Description |
| --- | --- |
| `name` | City name |
| `slug` | Directory city slug |
| `url` | City directory |

#### Trade rows: `rowType=trade`

| Field | Description |
| --- | --- |
| `name` | Trade name |
| `cluster` | Directory category |
| `trade` | Trade slug |
| `url` | Trade directory |

#### Privacy-page rows: `rowType=privacy`

| Field | Description |
| --- | --- |
| `name` | Platform company |
| `emails` | Company contact |
| `address.street` | Company street |

#### About-page rows: `rowType=about`

| Field | Description |
| --- | --- |
| `name` | Platform name |
| `phones` | No merchant phone from this page |

#### Homepage rows: `rowType=home`

| Field | Description |
| --- | --- |
| `name` | Platform company |
| `phones` | Platform support phone, not a contractor (type `support`) |

### How to scrape HomeStars

1. Open HomeStars Scraper in Apify Console.
2. Enter a city such as `edmonton`, or choose another search type below.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read its rows through the API.

Empty input `{}` starts the form's example: up to 3 contractors from `calgary-alberta`, billed normally. A city alone uses `city-list`. Supported `detailUrls` identify their page type automatically; a `profileSlug` alone does not select profile mode, so also set `searchType` to `profile`.

#### City directory

Use `city-list` and `city`. Copy the slug from a directory URL; `calgary-alberta` is not interchangeable with the bare `calgary` hub.

#### Trade in a city

Use `trade-city`, `city`, `cluster` and `trade`; for electricians, `electricity` and `electrician`.

#### National trade

Use `national-trade` with `cluster` and `trade`. No city is required; row and page limits apply.

#### Contractor profile

Use `profile` with `profileSlug`, or put profile URLs in `detailUrls`. Keep the exact slug, numeric prefix included.

#### Directory discovery

Use `all-cities` for city entries, not their contractors. Use `all-trades` for trade entries with directory links; their `cluster`/`trade` values feed contractor runs.

#### Company pages

Use `privacy` for HomeStars company contacts, not contractor emails. Use `about` for a HomeStars company row (no merchant contacts). Use `home` for platform contact information.

### What you can do with it

- Filter by trade to find electricians, plumbers or roofers.
- Filter for rows with a public phone number to build a call list.
- Compare ratings and review counts for contractors serving the same area.

### Why use this HomeStars scraper?

- **Pay per delivered row.** Attempts that produce no dataset rows incur no row charge; the start fee still applies.
- **Keep partial results.** Rows returned before a collection stop or deadline are delivered when available; rows already in the dataset remain there.
- **Inspect failures.** Input errors identify the field; `ERROR_SUMMARY` and `RUN_SUMMARY` provide run details.
- **Keep missing information visible.** Unavailable contact fields stay empty rather than guessed contacts.
- **Use several inputs.** Supply several supported URLs in `detailUrls` instead of starting a separate run for each.
- **Avoid setup.** You do not need to set up proxies or supply a HomeStars account.

## 中文说明

每条是 HomeStars 在你所选加拿大“城市”列出的一家服务商。文件涵盖该城市列出的全部工种，方便比较服务、顾客反馈和公开联系方式。

你会得到一份文件，每条是一家服务商，来自加拿大 HomeStars 的公开目录页和主页。

你可以查看公司名称、所列工种、主页链接、参考编号和主页的刊登等级。你可以对照服务商所在地区和省份，以及其声称服务的城镇。还可比较评分和评价数；电话和网站仅在公开时提供，目录订单中的邮箱保持为空。

覆盖“城市”列表中所选的一座加拿大城市，包含该城市列出的全部工种。

- **服务商与工种**：你可以查看公司名称、所列工种和主页链接，以及参考编号和主页的刊登等级。
- **所在地与服务区域**：你可以对照服务商所在地区和省份，以及其声称服务的城镇。
- **评分与联系方式**：你可以比较评分和评价数，电话和网站仅在公开时提供；目录订单中的邮箱保持为空。

**用法**

- 按工种筛选，查找电工、水管工或屋顶工。
- 筛选有公开电话号码的记录，建立电话名单。
- 比较服务同一区域的服务商的评分和评价数。

**限制**

- 每个订单覆盖“城市”中所选城市的全部已列工种，最多 200 条。
- 不支持按单一工种下单、关键词搜索和地图搜索，不包含逐条客户评价正文。
- 未公开的电话和网站保持为空，目录订单中的邮箱保持为空。
- 不提交报价请求或联系表单，也不通过 Get in touch 发送任何内容。

## Input parameters

All 13 parameters of the Apify Actor `lentic_clockss/homestars-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchType` | Search type | string | default `"city-list"`; one of `city-list`, `trade-city`, `national-trade`, `profile`, `all-cities`, `all-trades`, `privacy`, `about`, `home`, `search`, `map`, `login`, `quote`, `contact` | What to collect. Fill the matching field below: a city slug for city lists, trade plus city for trade lists, a profile slug or profile URLs for profiles. The last five types are not available on HomeStars and return an explanation instead of rows. |
| `city` | City slug | string | — | City slug exactly as in the HomeStars address, such as calgary-alberta or edmonton (from www.homestars.com/find-professionals/ ). A bare calgary is a hub page with no contractors. |
| `detailUrls` | Detail URLs | array | — | www.homestars.com addresses of city lists, trade lists, profiles or the privacy page. Each address is its own input with its own Max results. Other sites are not accepted. |
| `profileSlug` | Profile slug | string | — | Profile slug exactly as in the HomeStars address, such as deo-tech or 2592882-a-action-furnace-inc (from www.homestars.com/profile/ ). Used when Search type is Contractor profile. |
| `cluster` | Content cluster | string | default `"electricity"` | First part of a trade address, such as electricity, heating or roofing (www.homestars.com/ / -pros). |
| `trade` | Trade slug | string | default `"electrician"` | Trade slug without -pros, such as electrician (www.homestars.com/electricity/electrician-pros). |
| `market` | Market | string | default `"ca"`; one of `ca` | Only Canada (www.homestars.com) is available. |
| `maxResults` | Max results | integer | default `70`; 1–200 | Maximum rows for each city, trade list or profile address. Contractor rows and review rows (Include reviews) share this limit. The whole run is still capped by the free-plan quota or your maximum charge limit. |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Directory pages to read per input (up to 50). |
| `enrichDetails` | Enrich details | boolean | default `true` | Include available public profile phones and websites in contractor directory rows. Enabled by default; these contact fields are empty on directory cards alone. |
| `includeReviews` | Include reviews | boolean | default `false` | Add each available review as a separate billed row linked to its contractor by parentId. Off by default; reviews share maxResults with contractor rows, so enabling this can yield fewer contractors. |
| `cursor` | Continue from cursor | string | — | Continue an earlier run that stopped at its time limit: paste RUN_SUMMARY.nextCursor as-is, with the same Search type and the same single input. The site's own continuation object is pasted as JSON text. Leave empty to start fresh. |
| `workerBaseUrl` | Developer testing setting | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**City directory input**

```json
{
  "searchType": "city-list",
  "city": "edmonton",
  "maxResults": 3
}
```

**Trade-city input**

```json
{
  "searchType": "trade-city",
  "city": "calgary-alberta",
  "cluster": "electricity",
  "trade": "electrician",
  "maxResults": 3
}
```

**National-trade input**

```json
{
  "searchType": "national-trade",
  "cluster": "electricity",
  "trade": "electrician",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string \| null |  | Contractor / page name. Review rows leave it unset; their contractor is parentName and org. |
| `type` | string |  |  |
| `status` | string |  |  |
| `country` | string |  |  |
| `authority` | string |  |  |
| `rowType` | string |  | Row type: list, profile, city, trade, privacy, about, home, review. Same value as kind and type. |
| `entityId` | string |  | Stable typed key: servicePro:{id}, review:{reviewId}, trade:{trade}, city:{slug}, page:{privacy\|about\|home}. |
| `id` | string \| null |  | Row id. Contractors: the site's /profile/ slug, with or without a numeric prefix (same as slug); reviews: {parentId}-rev-{reviewId}; trades: {cluster}/{trade} or trade slug. |
| `serviceProId` | integer \| null |  | Numeric HomeStars ServicePro node id on list/profile rows; null when the source page did not expose it. |
| `professionId` | integer \| string \| null |  |  |
| `reviewId` | string \| null |  |  |
| `parentId` | string \| null |  | Review rows: id of the contractor row the review belongs to. |
| `parentName` | string \| null |  |  |
| `parentUrl` | string \| null |  |  |
| `text` | string \| null |  | Review rows: review body (HomeStars clientExperience). |
| `rating` | number \| string \| null |  | Contractor rating on list/profile rows; star rating on review rows. |
| `reviewer` | — |  | Review rows: reviewer as published (name / object), null when anonymous. |
| `reply` | — |  | Review rows: contractor reply, when present. |
| `createdAt` | string \| null |  | Review rows: review timestamp. |
| `url` | string \| null |  |  |
| `kind` | string \| null |  |  |
| `slug` | string \| null |  |  |
| `listingTier` | string \| null |  |  |
| `professions` | array |  |  |
| `workArea` | object |  |  |
| `reviewCount` | integer \| null |  |  |
| `cluster` | string \| null |  |  |
| `trade` | string \| null |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object |  |  |
| `person` | object |  |  |
| `org` | object |  | Contractor rows: the contractor itself. Review rows: the parent contractor ({id, name, url} = parentId / parentName / parentUrl). |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/homestars-contractors.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `id` | example-electric-ltd | 2048990-sample-renovations-inc |
| `serviceProId` | 10481234 | 20489901 |
| `name` | Example Electric Ltd | Sample Renovations Inc |
| `rating` | 4.8 | 4.6 |
| `reviewCount` | 96 | 41 |
| `web` | https://exampleelectric.example | https://samplerenos.example |
| `address` | Calgary, Alberta, CA | Edmonton, Alberta, CA |
| `professions` | Electrician | General Contractor; Kitchen Renovation |
| `workArea` | Calgary; Airdrie | Edmonton; St. Albert |
| `url` | https://www.homestars.com/profile/example-electric-ltd | https://www.homestars.com/profile/2048990-sample-renovations-inc |

Phones and websites appear only where a public profile lists them; emails stay empty and customer review text rows are not included.

## Use it from Claude and Gemini

Setup guides: [Claude](https://shop.opendata.best/pages/ai#ai-client-claude) · [Gemini](https://shop.opendata.best/pages/ai#ai-client-gemini). MCP price: $0.005 per delivered row.

**Claude (web and desktop)**

1. Open Customize > Connectors in Claude (web or desktop), choose + Add, then Add custom connector.
2. Name it OpenData and paste the server URL https://ai.opendata.best/mcp.
3. Sign in with OAuth, or set Authentication to No sign in and add the header Authorization with the value Bearer odk_YOUR_KEY.
4. In a chat, turn the connector on from the + menu under Connectors.

**Claude Code**

```bash
claude mcp add --transport http opendata https://ai.opendata.best/mcp
# then run /mcp in Claude Code and choose Authenticate

# or with an API key
claude mcp add --transport http opendata https://ai.opendata.best/mcp --header "Authorization: Bearer odk_YOUR_KEY"
```

**Gemini CLI**

```bash
gemini mcp add --transport http opendata https://ai.opendata.best/mcp
# then run /mcp auth opendata in Gemini CLI and approve access

# or with an API key
gemini mcp add --transport http --header "Authorization: Bearer odk_YOUR_KEY" opendata https://ai.opendata.best/mcp
```

`~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "opendata": {
      "httpUrl": "https://ai.opendata.best/mcp",
      "headers": {
        "Authorization": "Bearer odk_YOUR_KEY"
      }
    }
  }
}
```

**Prompt to collect data**

```text
Use the OpenData MCP server to collect HomeStars Contractors data. Request: City: Calgary, Alberta (all listed trades in the city). Return up to 20 rows (one row per entity) as a table with these columns: id, serviceProId, name, rating, reviewCount, phones, web, address, professions, workArea. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of HomeStars Contractors (10 columns, one row per entity). Filter by trade to find electricians, plumbers or roofers. Filter for rows with a public phone number to build a call list. Compare ratings and review counts for contractors serving the same area. Use only the values in the file and point out empty columns instead of guessing. Note: Phones and websites appear only where a public profile lists them; emails stay empty and customer review text rows are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/homestars-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~homestars-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchType": "city-list", "city": "edmonton", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/homestars-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/homestars-scraper",
  "input": {
    "searchType": "city-list",
    "city": "{{City slug}}",
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape HomeStars?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

Start billing is one event per GB of memory, minimum one; the default **512 MB** incurs one $0.005 start event. Every delivered row type costs the same, including reviews and directory entries.

`maxResults` applies to each input, defaults to 70, and supports up to 200. Several URLs can produce more than 70 rows in one run. Reviews consume the same allowance, leaving fewer contractor rows. Output may be lower because of availability or `maxPages`.

Free-plan runs are capped at 200 rows across all inputs, with a 10-run allowance. The whole run also stops at your **Maximum cost per run** (`maxTotalChargeUsd`).

Example: one city input delivering 3 rows on the Free plan at 512 MB costs `3 × $0.003 + $0.005 = $0.014`. A run delivering zero rows has no row charge, but the start fee remains.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row, up to 200 rows per run).

### Limitations

- Each order covers all listed trades in one city from City and holds up to 200 rows.
- Single-trade ordering, keyword search, map search and individual customer review text are not included.
- Unpublished phones and websites stay empty, and emails stay empty on directory orders.
- No quote requests or contact forms are submitted, and nothing is sent through Get in touch.

- Only Canadian `www.homestars.com` pages are supported; other country sites are outside scope.
- A high row limit does not guarantee full city or national coverage. `maxPages` defaults to one.
- Reviews are optional and not guaranteed complete.
- Use the exact profile slug for `id` and URLs. Its numeric prefix is not necessarily `serviceProId`; use `serviceProId` to reconcile older exports.
- Resume a cursor only with its original mode and single input; never invent a `nextCursor` or reuse it across cities.
- Contact availability and source-page changes can cause empty fields, partial results, or failed runs.

## FAQ

**What information is in the HomeStars contractors file?**

Each row describes one contractor, with its company name, listed trades and profile link. You can compare ratings and review counts, plus the locality, province and towns served. Public profiles can provide phone numbers and websites, but these stay empty if not listed. Emails stay empty on directory orders.

**Which cities can I pick for a HomeStars order, and can I pick a trade?**

Pick the city from the City list, for example Calgary, Alberta, Edmonton or Ottawa; the list holds the Canadian cities of the HomeStars directory. The file holds the contractors HomeStars lists there across all trades; there is no trade choice, but the file lists each contractor’s trades, so you can filter afterwards.

**How many HomeStars rows can I order, and are emails included?**

One order holds up to 200 rows. Phones and websites come from public profiles and stay empty where a profile has none; emails stay empty on directory orders. Only Canada is covered. Quote requests, contact forms, keyword search and map search are not supported, and nothing is sent through Get in touch.

**How do I build a call list of electricians in Calgary from HomeStars?**

Order Calgary, Alberta as the city; the file covers all trades, so keep the rows that list electricians as a trade. Filter the file on rows with a phone to get a call list, sort by the number of reviews to see which firms have the most feedback, and compare listed service areas to find who also covers nearby towns such as Airdrie.

**When is a HomeStars contractor file delivered?**

Most HomeStars orders arrive within 24–48 hours of payment and at the latest within 72 hours. Directory and profile pages are read after you order, so ratings, review counts and phones are as the profiles show them then. If the city has fewer contractors than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape HomeStars?**

The Actor collects public data. You are responsible for HomeStars' terms and applicable data-protection law; personal data needs a lawful basis. This third-party tool is not affiliated with HomeStars.

**Why did my run end as ABORTED?**

Check the status message. An automatic-resumption message means the same run restarts when results are ready. A manual abort or another failure is different; inspect the run details before restarting.

**How many results can I get?**

Request 1–200 rows per input; the default is 70. Free-plan runs stop at 200 total rows. Availability, page limits, optional reviews and your maximum charge can reduce delivery.

**Why are some fields empty?**

Public profiles may omit phones, emails, websites or street addresses. leadAbsences explains missing contact fields. Disabling enrichDetails leaves directory contact fields empty.

**Why do `leadAbsences` reasons look different from earlier runs?**

Rows written since 2026-11-13 03:17 UTC give English reasons, not Chinese labels; use the first matching row. Rows Field Earlier label contains (JSON-escaped) New value list phones , emails "\u5217\u8868\u65e0\u7ebf\u7d22" phones : not_on_list_page (card shows only name, city and rating; the Get in touch button is gated and was not clicked) ; emails : not_on_list_page city , trade phones , emails , address.street "\u67a2\u7ebd\u65e0" not_on_index_page ( has no ) profile phones "\u95f8\u95e8\u9501" gated (no public profile was returned for this business, so its phone is not shown) ; if the page data has no public profile at all, not_verified (public profile details were not returned with the profile page, so the phone was not read) and leadReveal absent profile phones "\u672c\u7ad9\u65e0" Not on source: the public profile's phone field is empty if the profile's phone key is known to be empty, else not_verified (public profile gives no usable phone) privacy , about , home address.street "\u516c\u53f8" not_collected (company street is on /privacy-policy and home page JSON-LD) Others Any "\u672c\u7ad9\u65e0" , "\u672a\u9a8c\u8bc1" , "\u65e0\u7ebf\u7d22" or "\u5e73\u53f0" not_verified ( ) In not_on_index_page , is city hub or trade directory hub ; is business card ( phones , emails ) or street number ( address.street ). in not_verified varies by cell. not_verified means no value was read, not that none exists. not_on_list_page and not_on_index_page mean the card or directory entry lacks the field. gated means HomeStars returned no public profile. Earlier runs marked quality.missingFields not_present for phones , emails , address.street and person ; now only an empty profile phone key is marked. Rows since 2026-11-13 10:30 UTC use new wording. leadAbsences.phones : gated (serviceProPublicProfile=null) -> gated (no public profile was returned ...) ; Not on source: serviceProPublicProfile.phone is empty -> Not on source: the public profile's phone field is empty . leadAbsences.person : not_verified (review reply firstName is not a business contact) -> not_verified (the first name on a review reply is not a business contact) . Other detailUrls pages ( /all-cities , /professions , /contact ) now have leadReveal absent , not gated .

**Do I need a HomeStars account?**

No. The Actor reads public information without a HomeStars login or developer key; you need an Apify account to run it.

**Which city and trade names should I enter?**

Copy slugs from supported directory URLs, or discover them with all-cities and all-trades . City slugs can include a province suffix; trades omit -pros .

## Related local business sources

- [AlloVoisins Providers | Ratings, SIRET & Registry Data](allovoisins-com.md)
- [Angi Contractors | Ratings, Review Counts & Award Flags](angi-com.md)
- [Care.com Caregivers & Care Businesses | Ratings & Cities](care-com.md)
- [Google Maps US Businesses | Phones, Websites & Ratings](google-maps-scraper.md)
- [Jiffy Home-Service Pros | Ranks, Ratings & Contacts](jiffyondemand-com.md)
- [TaskRabbit Featured Taskers | Ratings, Tasks & Badges](taskrabbit-com.md)
- [US Building Permits & Licenses | Cost, Contractor & Status](us-permits-licenses.md)
- [Yelp Business Leads | Ratings, Phones & Addresses by City](yelp-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
