# Realtor.com Agents | Directory Profiles & Office Phone

**Realtor.com 经纪人表｜档案信息与办公电话**

Real estate / 房产 · Source: realtor.com/realestateagents · Full web page: [https://kaneliu120.github.io/datasets/realtor-com-agents/](https://kaneliu120.github.io/datasets/realtor-com-agents/)

A spreadsheet of public Realtor.com real estate agent directory profiles for the US city and state you name, one row per agent rather than per property listing.

| | |
|---|---|
| Coverage | US real estate agent profiles, brokerages, ratings, specialties and contact details from Realtor.com, one row per entity. |
| Collection modes | City or ZIP search, Narrowing the search |
| Row contract | 1 row = 1 entity. Each row is one public Realtor.com agent profile for the US city and state or ZIP code you enter. |
| Output fields | 75 documented; free sample has 9 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/realtor-agents) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/realtor-agents?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/realtor-agents) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/realtor-agents.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/realtor-com-agents/openapi.json) |
| Apify Store | [Apify Actor realtor-com-agents-scraper](https://apify.com/lentic_clockss/realtor-com-agents-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/realtor-com-agents/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/realtor-com-real-estate-agents-directory) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-realtor-com-agents.opendata.best/s/realtor-com-agents/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source realtor-com-agents)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/realtor-com-agents/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/realtor-agents.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/realtor-com-agents.md) |
| Web page | [https://kaneliu120.github.io/datasets/realtor-com-agents/](https://kaneliu120.github.io/datasets/realtor-com-agents/) |

MCP endpoint for this source: `https://ai.opendata.best/s/realtor-com-agents/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/realtor-com-agents/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per agent, read from the public Realtor.com agent directory for your chosen US city and state or ZIP code.

You can see an agent’s name, office and broker, with published office or agent phone numbers. Ratings and review counts help you compare feedback. For-sale and recently sold counts show listing activity. License details and the Realtor designation add professional context. Profile links, websites and social links help you review agents, and some profiles include public email addresses.

### What the file contains

- **Agent and brokerage.** You can see each agent’s name, office and broker, along with their license details and Realtor designation.
- **Reviews and listing activity.** You can compare ratings and review counts alongside counts of for-sale and recently sold listings.
- **Public contacts and links.** You get profile links, published phones, websites and social links, plus public emails for some agents, with unlisted numbers left empty.

### What does Realtor.com Scraper do?

This Actor searches the Realtor.com agent directory. Each row is one agent, with `rowType` set to `agent` and `id` equal to `agentId`. Use the results for brokerage research, market comparisons, or a CRM import, subject to applicable data-use rules. It collects agent profiles, not property listings.

- **Location search:** enter one `location` as a city and two-letter state or ZIP code. These are two forms of the same search mode.
- **Filtered search:** add `agentName`, `isRealtor`, `minPrice`, or `maxPrice` to narrow that location search.
- **Profile details:** `enrichProfiles` is on by default. It adds available contact, office, license, MLS, and specialization fields to the same agent row, without creating another billed row.
- **Featured agent email:** with `includeFeaturedEmail` (on by default) and `enrichProfiles`, a row whose agent is the area's featured agent gets that agent's public email.

### What data can you extract from Realtor.com?

Availability varies by profile; an absent field does not mean the agent lacks it.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity represented by the row. | `agent` |
| `agentId` | Source identifier; also used as the row's `id`. | `example-agent-id` |
| `name` | Agent's displayed name. | `Jane Doe` |
| `profileUrl` | Link to the agent profile. | `https://www.realtor.com/realestateagents/example-agent-id` |
| `phone` | First agent phone, or an office phone if needed. | `+1 555 0100` |
| `phones` | Agent phone numbers with their source labels. | `[{"type":"Office","value":"+1 555 0100"}]` |
| `officePhones` | Phone numbers for the office. | `[{"type":"Office","value":"+1 555 0101"}]` |
| `officeName` | Real estate office name. | `Example Realty` |
| `brokerName` | Property broker or brokerage name. | `Example Brokerage` |
| `address` | Office address, including suite when provided. | `{"street":"123 Example Street","unit":null,"locality":"Austin","region":"TX","postalCode":"78701","country":"US","full":"123 Example Street, Austin, TX 78701"}` |
| `website` | Agent's personal website. | `https://example.com` |
| `socialMedia` | Social profile links keyed by platform. | `{"linkedin":"https://example.com/profile"}` |
| `averageRating` | Source's average rating. | `4.8` |
| `reviewsCount` | Aggregate number of reviews, not review text. | `12` |
| `forSaleCount` | Count of current listings shown for the agent. | `6` |
| `recentlySoldCount` | Count of recently sold listings shown. | `20` |
| `forSaleMin` | Lowest current listing price shown. | `250000` |
| `forSaleMax` | Highest current listing price shown. | `750000` |
| `languages` | Languages listed on the profile. | `["English","Spanish"]` |
| `servedAreas` | Areas served, with name and state code. | `[{"name":"Austin","stateCode":"TX"}]` |
| `specializations` | Listed areas of practice. | `["Buyer's Agent"]` |
| `licenseNumber` | License number when provided. | `EXAMPLE-LICENSE` |
| `licenseState` | State associated with the license. | `TX` |
| `mls` | MLS membership entries supplied by the profile. | `[]` |
| `bio` | Agent's profile biography. | `Example agent biography.` |
| `enriched` | Whether additional profile details were obtained. | `true` |
| `leadSource` | Whether contact fields came from search or profile details. | `detail` |
| `emails` | Public email of a matched featured agent; otherwise an empty list. | `[{"type":"agent","value":"jane@example.com"}]` |
| `leadAbsences` | Reasons for unavailable contact fields. | `{"emails":"gated","geo":"not_verified"}` |
| `lastUpdatedTimestamp` | When the matched featured agent profile was last updated; `null` otherwise. | `2026-11-20T15:04:05Z` |
| `searchLocation` | Location used for this search. | `Austin, TX` |
| `scrapedAt` | Collection timestamp. | `2026-10-24T00:00:00+00:00` |

`source` is `realtor.com`. `geo` is always `null`. `emails` is filled only when the area's featured agent matches the row by agent ID or full name; other rows keep an empty list, and `leadAbsences` gives the contact-form reason code. These are output values, not instructions to provide credentials.

### How to scrape Realtor.com

1. Open Realtor.com Agents Scraper in Apify Console.
2. Enter `location`, such as `Austin, TX` or `78701`.
3. Set `maxResults` to `3` for a small first run. Keep profile enrichment enabled if you need contact fields.
4. Click **Start** and check the run status.
5. Open the dataset and download it, or read its rows through the API.

An empty input starts an example search for `Austin, TX`, limited to 3 rows, at normal prices. There is no mode selector to fill in.

#### City or ZIP search

Use a city with its two-letter state, such as `Austin, TX`, or a ZIP such as `78701` (ZIP+4 also works). A state alone, such as `Maryland`, is not accepted. One location per run.

#### Narrowing the search

An `agentName` value narrows the chosen location; it does not replace it. `isRealtor` keeps agents marked as members by the site. Price filters concern listing prices used in the agent search, not commissions or service fees. Set `enrichProfiles` to `false` when search-level fields are enough.

### What you can do with it

- Sort by recently sold listing count to compare agent activity.
- Filter out empty phone numbers to keep profiles with public contacts.
- Compare ratings and review counts before choosing agents to contact.

### Why use this Realtor.com scraper?

- **Row-based pricing:** apart from the start fee, charges apply to agent rows delivered to the dataset.
- **Details stay together:** enrichment fills the same agent row, so it does not add a second row charge.
- **Useful partial profiles:** if enrichment fails for an agent, available search data can still be delivered with `enriched` set to `false`.
- **Visible limits:** the row allowance, free-plan limits, and maximum run cost bound the request.
- **Saved rows remain available:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是你填写的美国城市和州或邮编内的一份 Realtor.com 公开经纪人档案。可通过“经纪人姓名”和“仅 Realtor 会员”缩小范围，比较经纪人、房源活动和公开联系方式。

你会得到一份文件，每条对应一位经纪人，内容来自所选美国城市和州或邮编的 Realtor.com 公开经纪人名录。

你可以查看经纪人姓名、门店和经纪公司，以及公开发布的办公或经纪人电话。评分和评价数便于比较反馈，在售和近期成交数量反映房源活动。执照详情和 Realtor 资格提供专业背景参考。档案链接、网站和社交链接便于进一步查看经纪人，部分档案还包含公开邮箱地址。

- **经纪人与经纪公司**：你可以查看每位经纪人的姓名、门店和经纪公司，以及执照详情和 Realtor 资格。
- **评价与房源活动**：你可以比较评分、评价数，以及在售和近期成交房源的数量。
- **公开联系方式与链接**：你会得到档案链接、公开电话、网站和社交链接，以及部分经纪人的公开邮箱，未列出的号码保持为空。

**用法**

- 按近期成交房源数排序，比较经纪人的活跃程度。
- 筛除空白电话号码，保留有公开联系方式的档案。
- 联系经纪人前，先比较评分和评价数量。

**限制**

- 填写美国城市及其两个字母的州代码，或 5 位邮编；只填城市或州会被拒绝。
- 表单没有仅限有电话的筛选项，下载后可删除未公开电话号码的档案。
- 每条介绍一位经纪人，而非一处房产；不含私人号码，文件不得用于自动语音外呼或群发垃圾信息。
- 每个订单可选 1 至 100,000 条，200、1,000 和 5,000 为预设条数。

## Input parameters

All 10 parameters of the Apify Actor `lentic_clockss/realtor-com-agents-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `location` | Location | string | — | Enter one US city and two-letter state, such as Austin, TX, or a ZIP code such as 78701; state-only values are not supported. Leaving all target fields empty starts the Austin example with up to 3 rows, at normal run prices. |
| `agentName` | Agent name filter | string | default `""` | Optional agent name or surname to narrow the location search, such as Jane Doe. Spaces in the name are treated as hyphens for the search. |
| `maxResults` | Max results per location | integer | default `70`; 1–500 | Maximum agent rows for one location: 1–500, default 70; larger requests are collected in parts of 70, and enrichment stays in the same row. Your maximum run cost can stop delivery earlier; Free plan users are limited to 200 rows per run and 10 runs of this Actor. |
| `isRealtor` | Realtor.com member only | boolean | default `false` | When enabled, restricts results to agents Realtor.com marks as members (is_realtor). |
| `minPrice` | Min price ($) | integer | 0–… | Optional minimum listing price filter for agent search. If min is above max, the two are swapped. |
| `maxPrice` | Max price ($) | integer | 0–… | Optional maximum listing price filter for agent search. If min is above max, the two are swapped. |
| `enrichProfiles` | Enrich profiles | boolean | default `true` | Add available profile details, including phones, office information, MLS memberships, and specializations. Details stay in the same agent row without another row charge. |
| `includeFeaturedEmail` | Include featured agent email | boolean | default `true` | When profile enrichment is on, also look up the featured agent for the searched area. If that featured agent is the same agent as a row, the public email shown for the featured agent is added to that row's emails. Other rows keep an empty emails list. No extra row charge. |
| `workerBaseUrl` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "location": "Austin, TX",
  "maxResults": 3,
  "enrichProfiles": true
}
```

**Example input**

```json
{
  "location": "78701",
  "agentName": "Jane Doe",
  "minPrice": 250000,
  "maxPrice": 750000,
  "maxResults": 3,
  "enrichProfiles": false
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string | Row type |  |
| `id` | string | Stable row ID |  |
| `agentId` | string | Agent ID |  |
| `fulfillmentId` | string \| null | Fulfillment ID |  |
| `name` | string | Name |  |
| `profileUrl` | string | Profile URL |  |
| `bio` | string \| null | Bio |  |
| `website` | string \| null | Personal website |  |
| `phone` | string \| null | Primary phone |  |
| `phones` | array \| null | Phones |  |
| `phonesCount` | integer \| null | Phones count |  |
| `avatarUrl` | string \| null | Avatar |  |
| `brokerName` | string \| null | Broker |  |
| `brokerFulfillmentId` | string \| null | Broker fulfillment ID |  |
| `officeName` | string \| null | Office |  |
| `officeWebsite` | string \| null | Office website |  |
| `officePhones` | array \| null | Office phones |  |
| `officePhonesCount` | integer \| null | Office phones count |  |
| `officeCity` | string \| null | Office city |  |
| `officeState` | string \| null | Office state |  |
| `officeZip` | string \| null | Office ZIP |  |
| `servedAreas` | array \| null | Served areas |  |
| `servedAreasCount` | integer \| null | Served areas count |  |
| `languages` | array \| null | Languages |  |
| `languagesCount` | integer \| null | Languages count |  |
| `designations` | array \| null | Designations |  |
| `designationsCount` | integer \| null | Designations count |  |
| `specializations` | array \| null | Specializations |  |
| `specializationsCount` | integer \| null | Specializations count |  |
| `socialMedia` | object \| null | Social media links |  |
| `averageRating` | number \| null | Average rating |  |
| `recommendationsCount` | integer \| null | Recommendations |  |
| `reviewsCount` | integer \| null | Reviews |  |
| `forSaleCount` | integer \| null | For-sale count |  |
| `forSaleMin` | integer \| null | For-sale min |  |
| `forSaleMax` | integer \| null | For-sale max |  |
| `forSaleLastListingDate` | string \| null | For-sale last listing |  |
| `recentlySoldCount` | integer \| null | Recently sold count |  |
| `recentlySoldMin` | integer \| null | Recently sold min |  |
| `recentlySoldMax` | integer \| null | Recently sold max |  |
| `recentlySoldLastSoldDate` | string \| null | Recently sold last date |  |
| `recentlySoldListings` | array \| null | Recently sold listings |  |
| `recentlySoldListingsCount` | integer \| null | Recently sold listings count |  |
| `combinedAnnualMin` | integer \| null | Combined annual min |  |
| `combinedAnnualMax` | integer \| null | Combined annual max |  |
| `experienceYearsLabel` | string \| null | Experience label |  |
| `firstYear` | string \| null | First licensed year |  |
| `isRealtor` | boolean \| null | Realtor member |  |
| `isPaid` | boolean \| null | Paid placement |  |
| `displayRatings` | boolean \| null | Display ratings |  |
| `hasRps` | boolean \| null | Has RPS |  |
| `sortingWeight` | number \| null | Sorting weight |  |
| `licenseNumber` | string \| null | License number |  |
| `licenseState` | string \| null | License state |  |
| `intentType` | array \| null | Intent type |  |
| `mls` | array \| null | MLS memberships |  |
| `mlsCount` | integer \| null | MLS count |  |
| `questionsAndAnswers` | array \| null | Q&A |  |
| `services` | object \| null | Services |  |
| `aboutVideo` | object \| null | About video | Profile video as {id, url, source} |
| `searchLocation` | string | Search location |  |
| `resolvedLocation` | object \| null | Resolved location |  |
| `enriched` | boolean | Enriched |  |
| `source` | string | Source |  |
| `lastUpdatedTimestamp` | string \| null | Featured agent profile last updated |  |
| `scrapedAt` | string | Scraped at |  |
| `address` | object \| null | Office address (lead) |  |
| `emails` | array \| null | Email addresses (featured agent match only) |  |
| `geo` | object \| null | Coordinates (not provided) |  |
| `person` | object \| null | Agent contact person |  |
| `org` | object \| null | Office / brokerage (lead) |  |
| `web` | object \| null | Website & socials (lead) |  |
| `leadSource` | string \| null | Lead source (detail/search) |  |
| `leadReveal` | string \| null | Contact visibility |  |
| `leadAbsences` | object \| null | Reasons contact fields are unavailable |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/realtor-agents.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `name` | Alex Example | Jordan Sample |
| `officeName` | Example Realty | Sample Homes |
| `brokerName` | Alex Example | Jordan Sample |
| `averageRating` | 4.5 | 4.5 |
| `reviewsCount` | 128 | 128 |
| `forSaleCount` | 87 | 87 |
| `recentlySoldCount` | 87 | 87 |
| `isRealtor` | example | example |
| `licenseNumber` | example | example |

Only published contact details are included; unlisted phone numbers stay empty, and some agents have no public email.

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
Use the OpenData MCP server to collect Realtor.com Agents data. Request: US city and state, or ZIP code: Austin, TX. Return up to 20 rows (one row per entity) as a table with these columns: name, phone, officeName, brokerName, averageRating, reviewsCount, forSaleCount, recentlySoldCount, isRealtor, licenseNumber. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Realtor.com Agents (9 columns, one row per entity). Sort by recently sold listing count to compare agent activity. Filter out empty phone numbers to keep profiles with public contacts. Compare ratings and review counts before choosing agents to contact. Use only the values in the file and point out empty columns instead of guessing. Note: Only published contact details are included; unlisted phone numbers stay empty, and some agents have no public email.
```

## n8n, Clay and Make

All three run `lentic_clockss/realtor-com-agents-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~realtor-com-agents-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "Austin, TX", "maxResults": 3, "enrichProfiles": true}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/realtor-com-agents-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/realtor-com-agents-scraper",
  "input": {
    "location": "{{Location}}",
    "maxResults": 3,
    "enrichProfiles": true
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Realtor.com?

The Actor uses pay-per-event pricing. Platform usage is included in these prices. The start event costs $0.005 per allocated GB, with a minimum of one event. At the default 512 MB, one start costs $0.005.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.0030 | $3.00 |
| Starter | $0.005 | $0.0030 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.0020 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

- `maxResults` applies to the single location input. Its default is 70; larger requests are collected in parts of 70, up to the input maximum of 500.
- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. These are limits set by the Actor developer.
- The whole run stops at the **Maximum cost per run** you set in run options, named `maxTotalChargeUsd` in the API. A budget or limited source matches can produce fewer rows than requested.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: 10 delivered agent rows on the Free plan, with the default 512 MB, cost $0.005 + 10 × $0.003 = **$0.035**. An example run delivering 3 rows costs **$0.014** under the same settings. Enrichment does not change the row price.

### Limitations

- Enter a US city with its two-letter state code or a 5-digit ZIP code; a bare city or state is rejected.
- There is no phone-only form filter, so remove profiles without published phone numbers after download.
- Rows describe individual agents, not properties; private numbers are excluded, and the file is not for robocalling or bulk spam.
- You can order 1 to 100,000 rows, with 200, 1,000 and 5,000 as presets.

- US agent-directory searches only; no international markets or property-listing collection.
- One location per run. Direct profile URLs and agent IDs are not supported target inputs for this Actor.
- No contact-form submission, coordinates, or individual review text; emails only for a matched featured agent.
- Enrichment is optional and does not guarantee complete phone, address, license, or MLS data.
- Phones, office phones, served areas, languages, designations, specializations, MLS entries, and recently sold listing summaries are limited to 50 entries each within a row; companion count fields describe the source lists.
- Listing statistics describe what the source shows, not a verified transaction history. Results and profile details can change between runs.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Realtor.com agents file?**

Each row describes one agent, with their office and broker. You can compare ratings, review counts and counts of for-sale and recently sold listings. License details and the Realtor designation describe their professional status. Profile links and published office or agent phone numbers help you reach them. Unlisted numbers stay empty.

**How do I order Realtor.com agents for one US city?**

Enter the US city and state, for example Austin, TX, and the number of profiles you want. The form takes a US city with its two-letter state code or a 5-digit ZIP code such as 78701, and if you like an agent name. You can tick Realtor members only; to keep only profiles with a phone, filter the phone column in the file.

**Which phone numbers does the Realtor.com agents file hold, and does it list properties?**

Rows carry each agent's public profile: name, the phone numbers the agent publishes on Realtor.com, website, social links and license number, and for some agents an email; numbers an agent does not publish are not included. The file holds agent directory profiles, not property listings, which are sold as the Realtor listings table. You can order any whole number of rows from 1 to 100,000, with 200, 1,000 and 5,000 as presets.

**How can I find the most active Realtor.com agents in Austin?**

Order Austin, TX, for example 50 rows, and keep only profiles with a public office phone by filtering the phone column. After download, sort by for-sale or recently sold listing counts to see which agents hold the most listings and sales, and check ratings and review counts before you call. The file is meant for individual professional contact, not robocalling or bulk messages.

**When will my Realtor.com agent list be delivered?**

Agent profiles for your city are collected from the Realtor.com directory after payment. Most orders arrive within 24–48 hours of paying and all within 72 hours; download the CSV from the order page. If the city yields fewer profiles than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Realtor.com?**

The Actor collects publicly available agent data. You are responsible for checking the site's terms and applicable data-protection law for your use. Public professional contact details can still be personal data and require a lawful basis for processing. Availability does not grant permission for unsolicited outreach.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**What does "New runs are paused until the live proxy configuration is confirmed." mean?**

The Actor is briefly not accepting new runs. A run with this message collects no rows; start it again later. Before 13 November 2026 the message was in Chinese.

**How many results can I get?**

Request 1–500 rows for one location, subject to matching profiles and your maximum run cost. The default allowance is 70. Free-plan runs are capped at 200 rows, and the Actor allows 10 free-plan runs. Requesting 500 does not guarantee 500 matching agents.

**Why are some fields empty?**

Profiles do not all provide the same information. Some details require enrichProfiles to be enabled, and enrichment can fail for individual agents. Check enriched and leadSource . Coordinates are never supplied, and only a matched featured agent's row has an email.

**Why do `leadAbsences` reasons look different from earlier runs?**

From 13 November 2026, reasons on Realtor.com rows are English codes. Earlier runs returned Chinese-language text with the same meaning: Field Earlier value (JSON-escaped) New value emails "\u95f8\u95e8\u9501" gated geo "\u672a\u9a8c\u8bc1" not_verified

**Can I search by ZIP instead of city?**

Yes. Set location to a ZIP such as 78701 , or use City, ST . Do not send a state name alone or an array of locations.

## Related real estate sources

- [99.co Singapore Property Listings | Prices, Area & Type](ninetynine-co-sg.md)
- [Apartments.com Rentals | US & Canada Apartments & Houses](apartments-com.md)
- [Bayut Listings | UAE, Saudi Arabia, Egypt & Gulf Property](bayut-com.md)
- [Booli Sweden Homes | List Prices, Sold Prices & Agencies](booli-se.md)
- [Craigslist Housing | City Site Rentals & For-Sale Posts](craigslist-com.md)
- [Daft.ie Irish Listings | Ireland Residential Sale & Rent](daft-ie.md)
- [Dot Property Listings | Price, Beds & Indoor Area](dotproperty-com.md)
- [FINN.no Norway Property Listings | Sale & Rent](finn-no.md)
- [Funda Netherlands Listings | Koop & Huur Home Prices](funda-nl.md)
- [Hepsiemlak Turkey Property Listings | Sale & Rent](hepsiemlak-com.md)
- [Idealista Listings | Spain, Italy & Portugal Real Estate](idealista-com.md)
- [Immobiliare.it Listings | Italy Real Estate & Energy Class](immobiliare-it.md)
- [ImmoScout24 & Fotocasa Listings | Prices, Rooms & Area](immobilienscout24-com.md)
- [Metrocuadrado Colombia Listings | Prices, Area & Estrato](metrocuadrado-com.md)
- [Naver Land Listings | South Korea Real Estate & Jeonse](naver-com.md)
- [OpenSooq Listings | 20 MENA Markets Real Estate Classifieds](opensooq-com.md)
- [Otodom Poland Property Listings | Sale & Rent](otodom-pl.md)
- [Properati Colombia Sale & Rent Listings | Prices & Area](properati-com-co.md)
- [Property Finder Listings | Gulf Real Estate & Agent Contacts](propertyfinder-ae.md)
- [PropertyGuru Listings | Singapore & Malaysia Real Estate](propertyguru-com.md)
- [realestate.com.au Listings | AU Sale, Rent & Sold Properties](ealestate-com-au.md)
- [Realtor.ca Canadian Listings | MLS Residential Sale & Rent](realtor-ca.md)
- [Realtor.com US Listings | Sale & Rent Prices, Beds & MLS](realtor-com.md)
- [Rightmove UK Listings | UK Residential Sale & Rent](rightmove-com.md)
- [SeLoger France Property Listings | Prices, Rooms & DPE](seloger-com.md)
- [SUUMO Japan Property Listings | Rent & Sale Homes](suumo-com.md)
- [Zillow US Home Listings | Prices, Comps & Zestimates](zillow-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
