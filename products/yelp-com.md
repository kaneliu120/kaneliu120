# Yelp Business Leads | Ratings, Phones & Addresses by City

**Yelp 本地商户获客名单｜评分、电话、地址按城市导出**

Local business / 本地商家 · Source: yelp.com · Full web page: [https://kaneliu120.github.io/datasets/yelp-com/](https://kaneliu120.github.io/datasets/yelp-com/)

The businesses one Yelp search shows for your business type and city, such as plumbers in Denver, delivered as a CSV file with ratings, phones and addresses.

| | |
|---|---|
| Coverage | Yelp local business listings, phones, ratings, addresses, websites and optional reviews across 27 markets, one row per entity. |
| Collection modes | Search, Business pages, About, Privacy, Support, Press, Investor relations |
| Markets (27) | United States, United Kingdom, Canada, Ireland, Australia, Germany, France, Italy, Spain, Netherlands, Belgium, Switzerland, Austria, Sweden, Norway, Denmark, Finland, Poland, Czechia, Japan, Singapore, Hong Kong, Taiwan, Turkey, Brazil, Chile, Mexico |
| Row contract | 1 row = 1 entity. Each row is one Yelp business matching your Business type or keyword and City or neighborhood, such as plumbers in Denver, CO. |
| Output fields | 29 documented; free sample has 9 columns |
| Order size | 1–200 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/yelp-businesses) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/yelp-businesses?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/yelp-businesses) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/yelp-businesses.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/yelp-com/openapi.json) |
| Apify Store | [Apify Actor yelp-scraper](https://apify.com/lentic_clockss/yelp-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/yelp-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Local and Home Services Data team)](https://rapidapi.com/opendata-best-local-and-home-services-data/api/yelp-local-businesses-and-reviews-data) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source yelp-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/yelp-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/yelp-businesses.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/yelp-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/yelp-com/](https://kaneliu120.github.io/datasets/yelp-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/yelp-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/yelp-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per business, read from public Yelp search and business pages for your chosen business type and place.

Business names and categories help you compare local services. Ratings and review counts show customer feedback. Street addresses, city and postal details help you locate businesses. Public phone numbers, websites and Yelp links let you review and contact them. Contact details can be empty, and merchant emails are usually absent. Each row includes reasons for missing contact details.

### What the file contains

- **Businesses and categories.** You can see business names and categories, with listing references and Yelp links to identify the same places later.
- **Ratings and reviews.** You can compare ratings and review counts without individual customer review rows.
- **Addresses and public contacts.** You get addresses, phones and websites when Yelp publishes them, with merchant emails usually absent and notes explaining empty contact details.

### What does Yelp Scraper do?

Yelp Scraper turns business information from Yelp into rows for spreadsheets, customer databases and comparison reports. It is an unofficial tool, not a Yelp product or the official Yelp API. It does not require your Yelp login.

- **Search:** use `findDesc` and `findLoc` for a trade, business name or keyword in a location.
- **Business pages:** use `bizSlug` or business URLs in `startUrls`.
- **Company information:** choose `about`, `privacy`, `support`, `press` or `ir` for Yelp's own public information, not individual merchants.
- **Reviews:** `includeReviews` is off by default. Each review is a separate row, billed at the same price as a business row, within the same row allowance.

The `market` form accepts country-site choices including the US, Canada, UK, Australia, Germany, France, Ireland, Italy and Spain. A listed market does not guarantee every page or field is available; try a small search for your location first.

### What data can you extract from Yelp?

Fields depend on the source and mode. The following are useful examples, not a promise that every row contains every field.

#### Business rows

| Field | Description | Example |
| --- | --- | --- |
| `id` | Row identifier | `example-business-id` |
| `listingId` | Business identifier | `example-business-id` |
| `bizSlug` | Business page slug | `example-pizza-new-york` |
| `name` | Business name | `Example Pizza` |
| `url` | Yelp page URL | `https://www.yelp.com/biz/example-pizza-new-york` |
| `rating` | Overall rating | `4.5` |
| `reviewCount` | Number of reviews shown | `42` |
| `categories` | Business categories | `["Pizza"]` |
| `phones` | Phone entries, with normalized numbers when available | `[{"value":"+1 555 0100"}]` |
| `address` | Street, locality, region, postal code and country | `{"locality":"New York","country":"US"}` |
| `website` | Business website, when returned | `https://example.com` |
| `web` | Website and related links, when returned | `{"website":"https://example.com"}` |
| `hours` | Opening hours, when available | `[]` |
| `geo` | Latitude and longitude | `{"lat":40.7,"lng":-74.0}` |
| `priceRange` | Price label shown by Yelp | `$$` |
| `isClosed` | Whether the business is marked closed | `false` |
| `leadAbsences` | Reasons some contact fields are missing, when supplied | `{}` |

#### Review rows

Reviews are separate from business rows; do not count `reviewCount` as the number of review rows delivered.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Identifies a review row | `review` |
| `id` | Unique row identifier | `example-review-id` |
| `parentListingId` | Links to the business | `example-business-id` |
| `bizSlug` | Business slug | `example-pizza-new-york` |
| `url` | Business page URL | `https://www.yelp.com/biz/example-pizza-new-york` |
| `reviewAuthor` | Display name, when available | `Jane Doe` |
| `reviewRating` | Rating given by the reviewer | `5` |
| `reviewText` | Available review text | `Example review text.` |

#### Company information rows

These describe Yelp itself. They use the same contact-field structure, but are not merchant leads.

| Field | Description | Example |
| --- | --- | --- |
| `listingId` | Company-page identifier | `yelp-about` |
| `name` | Company or department | `Yelp` |
| `url` | Public company page | `https://www.yelp.com/about` |
| `emails` | Published contact email entries, when available | `[{"value":"name@example.com","type":"email"}]` |
| `org` | Organization details | `{"name":"Yelp"}` |

### How to scrape Yelp

1. Open Yelp Scraper in Apify Console.
2. Enter a keyword in `findDesc` and a city in `findLoc`, or use a business target below.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download rows, or read them through the API.

An empty input `{}` starts the form's example search: `pizza` in `New York, NY`, limited to 3 rows. Normal charges apply; this is not a free preview.

With `searchType` set to `auto`, one target field selects a mode: a keyword or location selects search, a business slug selects detail, and URLs select search processing (which recognizes business pages).

#### Search

Fill both `findDesc` and `findLoc`. If only one is supplied, the missing keyword becomes `ramen` or the missing location becomes `Chicago, IL`. Location-only input therefore does not mean all businesses in that location.

#### Business pages

Use `bizSlug` for one business or `startUrls` for several `/biz/` URLs. A full Yelp business URL also works in `bizSlug`. Keep `enrichDetails` enabled for additional business information.

#### About

Use `searchType: "about"` for Yelp's public company overview. No business target is needed.

#### Privacy

Use `searchType: "privacy"` for published privacy contact information. It does not access private account data.

#### Support

Use `searchType: "support"` for public support information. It does not read or submit tickets.

#### Press

Use `searchType: "press"` for public press contact information, not a paginated news archive.

#### Investor relations

Use `searchType: "ir"` for public investor-relations information. It is not a financial-report extraction mode.

### What you can do with it

- Sort by review count to see businesses with more customer feedback.
- Filter out empty phone numbers to build a public business call list.
- Compare ratings for matching listing references across repeat orders.

### Why use this Yelp scraper?

- **Row-based billing:** result charges apply to delivered rows, not unsuccessful page attempts. The start fee is separate.
- **Reusable output:** business identifiers and URLs help match rows across reports.
- **Partial delivery:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Visible errors:** input errors identify what to correct; `ERROR_SUMMARY` records failures.
- **Missing contact details stay empty:** do not treat a blank phone or email as a verified absence from every source.
- **Several inputs:** use `startUrls` for multiple business pages, each with its own allowance.
- **No proxy configuration:** no proxies to set up.

## 中文说明

每条是一家匹配你所填“商家类型或关键词”和“城市或街区”的 Yelp 商户，例如 Denver, CO 的 plumbers。你可以比较顾客反馈和位置，并在可获得时查看公开联系方式。

你会得到一份文件，每条记录对应一家商户，内容来自你所选商家类型和地点的 Yelp 公开搜索页面及商户页面。

商户名称和类别便于比较当地提供的服务，评分和评价数说明顾客反馈。街道地址、城市和邮政信息帮助你确定商户位置，公开电话号码、网站和 Yelp 链接方便查看和联系商户。联系方式可能为空，商户邮箱通常没有。每条记录都会说明缺少联系方式的原因。

- **商户与类别**：你可以查看商户名称和类别，以及商户参考信息和 Yelp 链接，方便日后识别同一场所。
- **评分与评价**：你可以比较评分和评价数，但不包含逐条顾客评价记录。
- **地址与公开联系方式**：Yelp 公布时会提供地址、电话和网站，商户邮箱通常没有，并附说明解释联系方式为何为空。

**用法**

- 按评价数排序，查看顾客反馈较多的商户。
- 排除电话号码为空的记录，建立商户公开电话名单。
- 对照多次订单中相同的商户参考信息，比较评分。

**限制**

- 结果采用 Yelp 自己的顺序，没有国家选择或排序选项；请自行给下载的文件排序。
- 联系方式可能为空，商户邮箱通常没有。
- 不包含按类别浏览、电话反查、逐条评价、照片集和需登录才能查看的页面。
- 一个订单最多包含 200 条商户记录。

## Input parameters

All 28 parameters of the Apify Actor `lentic_clockss/yelp-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchType` | Search type | string | default `"auto"`; one of `auto`, `search`, `category`, `detail`, `phone`, `about`, `privacy`, `support`, `press`, `ir`, `contact`, `photos`, `map` | Choose search, category, business details or a public Yelp company page. Auto infers a mode from your targets; select category explicitly when combining a category alias with a location. |
| `findDesc` | Search query | string | — | Keyword or business name, such as pizza or plumbers. When a search has a location but no keyword, the Actor uses ramen. |
| `findLoc` | Location | string | — | City, neighborhood or address, such as New York, NY. When a search has a keyword but no location, the Actor uses Chicago, IL. |
| `startUrls` | Start URLs | array | — | Yelp search or business page URLs. Each URL has its own maxResults allowance; search URL filters may not be reproduced exactly, so also specify the keyword and location. |
| `bizSlug` | Business slug | string | — | Business slug, such as joes-pizza-new-york, or a full Yelp business page URL. This target selects business details in Auto mode. |
| `cflt` | Category alias | string | — | Category alias such as restaurants, dentists or hotels; beauty maps to beautysvc. Category mode may use the fallback keyword ramen even when another keyword is supplied; use a keyword search for more predictable matching. |
| `maxResults` | Max rows per input | integer | default `70`; 1–200 | Maximum rows per URL, or per single search, detail or company input: default 70, maximum 200. Business and review rows share the allowance; the whole run is also limited by your maximum charge and the Free plan cap of 200 rows. |
| `market` | Market / host | string | default `"us"`; one of `us`, `uk`, `ca`, `ie`, `au`, `de`, `fr`, `it`, `es`, `nl`, `be`, `ch`, `at`, `se`, `no`, `dk`, `fi`, `pl`, `cz`, `jp`, `sg`, `hk`, `tw`, `tr`, `br` … | Country-site choice for the requested Yelp pages; United States is the default. Availability of businesses, pages and individual fields varies by location. |
| `sortBy` | Sort | string | default `"recommended"`; one of `recommended`, `rating`, `review_count` | Requested result order: recommended, highest rated or most reviewed. The returned ordering may vary. |
| `start` | Start offset | integer | default `0`; 0–990 | Initial search offset; 0 starts at the beginning. The number of results available still depends on the search and page allowance. |
| `maxPages` | Max search pages | integer | 1–20 | Optional upper bound, from 1 to 20; by default pages follow maxResults. Collection may stop earlier when the row allowance is reached or no new businesses are found. |
| `enrichDetails` | Enrich rows with detail data | boolean | default `true` | Add available business details such as opening hours and other business information. Enabled by default; missing details do not guarantee that the business row will be discarded. |
| `includeReviews` | Emit guest review rows | boolean | default `false` | Add available reviews as separate, equally priced rows. Disabled by default; business and review rows share maxResults for each input. |
| `reviewTerm` | Review keyword filter (not available) | string | — | Not available in this Actor. Changing this field currently does not filter review text. |
| `reviewLimit` | Reviews per business (not available) | integer | default `20`; 1–100 | Not available in this Actor. Changing this field currently does not change the review allowance; use maxResults to limit all rows. |
| `reviewOffset` | Review pagination offset (not available) | integer | default `0`; 0–… | Not available in this Actor. Changing this field currently does not select a review offset. |
| `includePhotos` | Emit photo URLs on each business row (not available) | boolean | default `false` | Not available in this Actor. Changing this field currently does not request additional photos. |
| `photoLimit` | Photo URLs per business (not available) | integer | default `10`; 1–50 | Not available in this Actor. Changing this field currently does not change the number of photos. |
| `includePresentation` | Include presentation layout (not available) | boolean | default `false` | Not available in this Actor. Changing this field currently does not request page layout information. |
| `includeMobileSubsurfaces` | Include extra business sections | boolean | default `false` | Adds extra per-business sections (offers, services, pricing, posts, portfolio, claim info, sponsored, call-to-action) under a mobile field on each business row. Off by default. |
| `mobileSubsurfaces` | Extra business sections to include | array | default `[]` | Which extra sections to add when Include extra business sections is on. Leave empty for all. Allowed: offer_campaigns, service_offering, pricing, posts, business_portfolio, claim_info, sponsored_gems, objective_cta. |
| `communityQuestionsFirst` | Community Q&A page size (not available) | integer | default `5`; 1–20 | Not available in this Actor. Changing this field currently does not change the number of community questions. |
| `registerDevice` | Developer test setting | boolean | default `false` | Leave unchanged. Used only by the developer for testing. |
| `phoneNumber` | Phone for searchType=phone | string | — | Phone reverse lookup is not available in this Actor. Use a keyword, business slug or business URL instead. |
| `phoneCountry` | Phone country | string | default `"US"` | Phone reverse lookup is not available in this Actor. This setting does not enable it. |
| `provider` | Collection option | string | default `"app_api"`; one of `app_api`, `patchright-base`, `camoufox`, `patchright`, `brightdata_browser`, `cloakbrowser_base` | Leave unchanged. Used only by the developer for testing. |
| `workerBaseUrl` | Developer test URL | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "findDesc": "pizza",
  "findLoc": "New York, NY",
  "maxResults": 3
}
```

**Example input**

```json
{
  "bizSlug": "joes-pizza-new-york",
  "includeReviews": true,
  "maxResults": 3
}
```

**Example input**

```json
{
  "startUrls": [
    "https://www.yelp.com/biz/joes-pizza-new-york"
  ],
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string |  | Source business or company name; review rows carry the parent business name. |
| `type` | string |  |  |
| `country` | string \| null |  |  |
| `detailError` | string \| null |  | Reason business details could not be collected; the row may contain search fields only. |
| `authority` | string |  |  |
| `id` | string |  |  |
| `rowType` | string \| null |  | business, company or review; one entity per row. |
| `listingId` | string \| null |  |  |
| `parentListingId` | string \| null |  |  |
| `bizSlug` | string \| null |  |  |
| `encid` | string \| null |  |  |
| `url` | string |  |  |
| `rating` | number \| null |  |  |
| `reviewCount` | number \| null |  |  |
| `categories` | array |  |  |
| `hours` | array |  |  |
| `reviews` | array |  |  |
| `reviewAuthor` | string \| null |  |  |
| `reviewRating` | number \| null |  |  |
| `reviewText` | string \| null |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/yelp-businesses.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `listingId` | EXAMPLE-biz-1001 | EXAMPLE-biz-1002 |
| `name` | Example Plumbing Co | Sample Slice Pizzeria |
| `categories` | Plumbing; Water Heater Installation/Repair | Pizza; Italian |
| `rating` | 4.8 | 4.5 |
| `reviewCount` | 212 | 1046 |
| `address` | 100 Example St, Denver, CO 80202, US | 200 Sample Ave, Brooklyn, NY 11201, US |
| `web` | https://exampleplumbing.example |  |
| `url` | https://www.yelp.com/biz/example-plumbing-co-denver | https://www.yelp.com/biz/sample-slice-pizzeria-brooklyn |
| `bizSlug` | example-plumbing-co-denver | sample-slice-pizzeria-brooklyn |

Contacts are included only when Yelp shows them; emails are usually absent, websites can be empty, and individual reviews are excluded.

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
Use the OpenData MCP server to collect Yelp Business Leads data. Request: Business type or keyword: plumbers, City or neighborhood: Denver, CO. Return up to 20 rows (one row per entity) as a table with these columns: listingId, name, categories, rating, reviewCount, phones, address, web, url, bizSlug. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Yelp Business Leads (9 columns, one row per entity). Sort by review count to see businesses with more customer feedback. Filter out empty phone numbers to build a public business call list. Compare ratings for matching listing references across repeat orders. Use only the values in the file and point out empty columns instead of guessing. Note: Contacts are included only when Yelp shows them; emails are usually absent, websites can be empty, and individual reviews are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/yelp-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~yelp-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"findDesc": "pizza", "findLoc": "New York, NY", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/yelp-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/yelp-scraper",
  "input": {
    "findDesc": "{{Search query}}",
    "findLoc": "New York, NY",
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

### How much does it cost to scrape Yelp?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

Start billing is one event per GB of allocated memory, with a minimum of one event. The default 1024 MB uses one $0.005 start event. Review and company rows cost the same as business rows.

- `maxResults` applies to each URL, or to the single search, detail or company input when there is no URL list. Its default and maximum are 50, not 70.
- Business and review rows share that allowance. Requesting 3 rows does not mean 3 businesses plus extra reviews.
- Free Apify plan runs are capped at 200 rows for the whole run. The Actor also allows 10 runs for free-plan users.
- Set **Maximum cost per run** in the run options (`maxTotalChargeUsd` in the API) to limit total charges. A row allowance is a maximum, not a promise of that many matches.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row).

Example: one run delivering 3 rows at the default 1024 MB costs `3 × $0.003 + $0.005 = $0.014` on the Free plan. A run delivering zero rows has no row charges, but its start fee still applies.

### Limitations

- Results use Yelp’s own order, with no country selector or sort choice; sort the downloaded file yourself.
- Contact details can be empty, and merchant email addresses are usually absent.
- Category browsing, phone reverse lookup, individual reviews, photo collections and login-only pages are excluded.
- One order holds up to 200 business rows.

- No guarantee of exhaustive businesses, reviews, market coverage or a fixed order of results.
- Category browsing is not available; use a keyword search with `findDesc` instead.
- Sorting requests may not be applied consistently. Search URL parameters may not be reproduced exactly; specify `findDesc` and `findLoc` explicitly.
- Phone reverse lookup, contact submission, dedicated photo mode and map mode are not supported as usable Actor features.
- City shortcuts such as `/sf` are not supported search targets. Use a Yelp `/search` or `/biz/` URL.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Yelp business file?**

Each row describes a business with its name and categories. You can compare ratings and review counts and review its street address, city and postal details. Public phones, websites and Yelp links help you contact and review businesses. Merchant emails are usually absent, and missing-contact notes explain empty details. Individual reviews are not included.

**How do I search Yelp by business type and city?**

Two entries are required: Business type or keyword, such as plumbers, pizza or dentists, and City or neighborhood, such as Denver, CO. There is no separate country choice; the businesses come from the place you enter. Results come in Yelp's own order, so sort the file by rating or review count if you need another order.

**Will every Yelp business have a phone, website and email?**

No. Phone, website and address are filled where Yelp shows them, and merchant emails are usually absent; notes explain missing contact details. One order holds up to 200 rows. Category browsing, phone reverse lookup, photos and anything behind a Yelp login are not included.

**How do I build a call list of plumbers in Denver from Yelp?**

Order plumbers in Denver, CO, then sort the file by rating so the highest rated come first. Filter the file to rows with a phone, then sort by review count to see businesses with more reviews. Keep the listing reference so the same businesses can be found again in a later order, for example when you benchmark competitors by rating.

**How long does it take to get a Yelp business list?**

Most Yelp orders arrive within 24–48 hours of payment and at the latest within 72 hours. The search and business pages are read after you order, so ratings and review counts are those Yelp shows then. If the search lists fewer businesses than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. Download the CSV from your order page.

**Is it legal to scrape Yelp?**

Public availability does not grant unrestricted reuse. You are responsible for Yelp's terms and applicable data-protection law. Processing personal data requires a lawful basis. Get qualified advice if you are unsure about your use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Up to 50 rows per input, subject to available matches, maxPages , the total charge limit and the Free plan's 200-row run cap. A single business URL normally yields one business, plus reviews if requested and available.

**Why are some fields empty?**

Yelp may not supply a phone, website, address or hours, or detail retrieval may fail. Merchant emails are often absent. leadAbsences sometimes explains missing contact fields. Review rows and business rows without detail enrichment can return top-level country as null ; earlier runs filled it from market .

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs returned Chinese-language labels. If you filter on the old labels, switch to the new codes. Rows Earlier label contains (JSON-escaped) New value Business rows with leadSource null (the usual search and business-page rows) no label: {} {} , unchanged Business rows with leadSource search "\u5217\u8868\u65e0\u7ebf\u7d22" or "\u672c\u7ad9\u65e0" not_on_list_page ( ) Business rows with leadSource detail "\u672c\u7ad9\u65e0" , "\u672a\u9a8c\u8bc1" or "\u670d\u52a1\u533a\u5546\u5bb6\u65e0\u8857\u9053\u95e8\u724c" not_verified ( ) Company information rows "\u672c\u7ad9\u65e0" , "\u65e0\u7ebf\u7d22" , "\u672a\u89e3\u6790\u5230" , "\u672a\u63d0\u4f9b" or "\u4e0d\u516c\u5e03" not_verified ( ) example: not_verified (phones are not parsed from the Privacy page; support phones are on yelp-support.com) . not_verified means the Actor did not read that field from the page, not that the contact does not exist.

**Can I scrape Yelp reviews?**

Set includeReviews to true and leave room for review rows in maxResults . This is not a complete review archive.

**Does this replace the official Yelp API?**

No. It is an independent Actor with its own input and row formats, not an official Yelp API subscription or partner product.

## Related local business sources

- [AlloVoisins Providers | Ratings, SIRET & Registry Data](allovoisins-com.md)
- [Angi Contractors | Ratings, Review Counts & Award Flags](angi-com.md)
- [Care.com Caregivers & Care Businesses | Ratings & Cities](care-com.md)
- [Google Maps US Businesses | Phones, Websites & Ratings](google-maps-scraper.md)
- [HomeStars Contractors | Ratings, Phones & Websites](homestars-com.md)
- [Jiffy Home-Service Pros | Ranks, Ratings & Contacts](jiffyondemand-com.md)
- [TaskRabbit Featured Taskers | Ratings, Tasks & Badges](taskrabbit-com.md)
- [US Building Permits & Licenses | Cost, Contractor & Status](us-permits-licenses.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
