# TaskRabbit Featured Taskers | Ratings, Tasks & Badges

**TaskRabbit 推荐 Tasker｜评分、任务数与徽章**

Local business / 本地商家 · Source: taskrabbit.com · Full web page: [https://kaneliu120.github.io/datasets/taskrabbit-com/](https://kaneliu120.github.io/datasets/taskrabbit-com/)

The Taskers TaskRabbit features for one service in one city, such as help-moving in Chicago, delivered as a CSV file with ratings and task counts.

| | |
|---|---|
| Coverage | TaskRabbit featured Taskers, profiles, service catalogs and company data across US, UK, Canada and European markets, one row per entity. |
| Collection modes | Featured Taskers, Profiles, Services, Locations, City pages, Service groups, Service landing pages, Crawl, Careers, Company, press, privacy and terms, About |
| Markets (9) | United States, United Kingdom, Canada (English), Canada (French), France, Germany, Spain, Italy, Portugal |
| Row contract | 1 row = 1 entity. Each row is one featured Tasker, a person offering the service on your chosen public TaskRabbit city-service page. |
| Output fields | 22 documented; free sample has 10 columns |
| Order size | 1–200 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/taskrabbit-taskers) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/taskrabbit-taskers?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/taskrabbit-taskers) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/taskrabbit-taskers.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/taskrabbit-com/openapi.json) |
| Apify Store | [Apify Actor taskrabbit-scraper](https://apify.com/lentic_clockss/taskrabbit-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/taskrabbit-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Local and Home Services Data team)](https://rapidapi.com/opendata-best-local-and-home-services-data/api/taskrabbit-taskers-and-services-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-taskrabbit-com.opendata.best/s/taskrabbit-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source taskrabbit-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/taskrabbit-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/taskrabbit-taskers.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/taskrabbit-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/taskrabbit-com/](https://kaneliu120.github.io/datasets/taskrabbit-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/taskrabbit-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/taskrabbit-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per featured Tasker, read from a public TaskRabbit city-service page. A Tasker is a person offering the service you choose.

You can read their displayed name and short biography, view their photo link and compare average ratings and review counts. Completed-task counts and Elite badges help you compare experience. The city, service and country site identify where they are featured. Each page link leads to the city-service page.

Coverage includes United States, United Kingdom, Canada, France, Germany, Spain, Italy and Portugal.

### What the file contains

- **Taskers and their experience.** You can read displayed names and biographies, open photo links and compare completed-task counts.
- **Ratings and recognition.** You can compare average ratings, review counts and Elite badges across featured Taskers.
- **City and service pages.** You get the city, service and country site, with links to the city-service pages where Taskers are featured.

### What does TaskRabbit Scraper do?

TaskRabbit Scraper collects public information from TaskRabbit.com and its country sites. It supports the United States, United Kingdom, Canada, France, Germany, Spain, Italy and Portugal. French Canadian catalogs use `market: "ca-fr"`; featured Taskers there may be unavailable.

- **Featured Taskers:** select a city and service, or supply page URLs in `detailUrls`.
- **Profiles:** supply `profileSlug` for a Tasker row followed by available category and review rows.
- **Catalogs:** collect cities, services, service groups or city-service combinations.
- **Company pages:** collect company contacts, careers listings or leadership.
- **Optional enrichment:** `enrichDetails` is off by default. With city/service inputs in `featured` mode, it adds profile details and available category/review rows; `featured` and `crawl` can also add a company row if space remains. Featured pages supplied through `detailUrls` do not receive this enrichment. Each extra row is billed at the same price.

This is an unofficial tool, not affiliated with TaskRabbit. It does not book services or log in.

### What data can you extract from TaskRabbit?

Each row represents one entity. Fields vary by `kind`; the examples below are illustrative.

#### Common fields

| Field | Description | Example |
| --- | --- | --- |
| `id` | Entity identifier | `example-id` |
| `kind` | Row type | `tasker` |
| `name` | Name or title | `Jane Doe` |
| `url` | Entity or source page | `https://www.taskrabbit.com/locations/chicago/help-moving` |
| `market` | Selected country site | `us` |

#### Taskers: `kind: "tasker"`

| Field | Description | Example |
| --- | --- | --- |
| `taskerId` | Tasker identifier | `example-tasker-id` |
| `averageRating` | Featured-card rating | `4.9` |
| `reviewsCount` | Featured-card review count | `42` |
| `tasksCount` | Reported task count | `65` |
| `elite` | Elite badge indicator | `false` |

#### Tasker categories: `kind: "tasker-category"`

| Field | Description | Example |
| --- | --- | --- |
| `taskerId` | Parent Tasker identifier | `example-tasker-id` |
| `categoryId` | Service category identifier | `123` |
| `rabbitHourlyRateCents` | Reported Tasker hourly rate in cents | `4500` |
| `formattedRate` | Source-formatted price, when present | `$45` |

#### Reviews: `kind: "review"`

| Field | Description | Example |
| --- | --- | --- |
| `taskerId` | Parent Tasker identifier | `example-tasker-id` |
| `displayRating` | Displayed review rating | `5` |
| `message` | Review text | `Example review text` |

#### Cities: `kind: "city"`

| Field | Description | Example |
| --- | --- | --- |
| `slug` | City URL segment | `chicago` |
| `regionName` | Region heading in the catalog | `Illinois` |

#### Services: `kind: "service"`

| Field | Description | Example |
| --- | --- | --- |
| `slug` | Service URL segment | `help-moving` |
| `groupSlug` | Service group, when present | `moving` |

#### City-service entries: `kind: "city-service"`

| Field | Description | Example |
| --- | --- | --- |
| `citySlug` | City URL segment | `chicago` |
| `serviceSlug` | Service URL segment | `help-moving` |

#### Jobs: `kind: "job"`

| Field | Description | Example |
| --- | --- | --- |
| `department` | Careers department | `Engineering` |
| `locationText` | Location as published | `Remote` |

#### Leadership: `kind: "leader"`

| Field | Description | Example |
| --- | --- | --- |
| `person.name` | Listed leader | `Jane Doe` |
| `person.role` | Role found in the biography | `Chief Executive Officer` |
| `bio` | Biography excerpt | `Example biography text` |

#### Company: `kind: "company"`

| Field | Description | Example |
| --- | --- | --- |
| `phones` | Published company numbers, not Tasker phones | `[{"value":"+1 555 0100","type":"copyright-dmca"}]` |
| `emails` | Published company email addresses | `[{"value":"name@example.com","type":"press"}]` |
| `address.full` | Published company mailing address | `Example company mailing address` |
| `leadAbsences` | Explanations for missing contact fields | `{}` |

### How to scrape TaskRabbit

1. Open TaskRabbit Scraper in Apify Console. A free Apify account is enough to try it.
2. Fill a target such as `citySlug`, or choose an explicit `searchType` below.
3. Set `maxResults` to `5` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read its rows through the API.

An empty input `{}` starts the Chicago `help-moving` example with at most 3 rows. It still follows the event prices below. With `searchType: "auto"`, filling a target selects its mode automatically. For a different mode, clear unused example fields first.

#### Featured Taskers

Use `citySlug` and `serviceSlug`, or a featured-page URL in `detailUrls`. Explicit `searchType: "featured"` without slugs uses the market's default city and service.

#### Profiles

Use `profileSlug` from an existing public profile. The Tasker comes first, followed by available category and review rows within `maxResults`. These child rows do not require `enrichDetails` in profile mode.

#### Services

Choose `searchType: "services"` for the country's service catalog. No target is required.

#### Locations

Choose `searchType: "locations"` for the city catalog. No target is required.

#### City pages

Choose `searchType: "city"` and `citySlug` for that city's service links. An omitted city uses the market default.

#### Service groups

Fill `groupSlug` for services within a group, such as `moving` in the US.

#### Service landing pages

Fill both `groupSlug` and `serviceSlug` for cities listed for that service.

#### Crawl

Choose `searchType: "crawl"` to collect featured Taskers across city-service pages. `citySlug` and `serviceSlug` can narrow the crawl; `maxPages` limits featured pages.

#### Careers

Choose `searchType: "careers"` for published jobs, departments and location text.

#### Company, press, privacy and terms

`searchType: "company"` returns one combined company-contact row from the press, privacy, terms and contact pages; missing pages leave fields empty. `press`, `privacy` and `terms` return the same combined row emphasizing that page's contacts without restricting collection to it.

#### About

Choose `searchType: "about"` for listed leaders and their biographies.

### What you can do with it

- Sort by completed-task count to find the busiest featured Taskers.
- Filter by the Elite badge to compare badge holders.
- Compare average ratings alongside review counts.

### Why use this TaskRabbit scraper?

- **Pay per row.** Row charges apply to dataset rows, not pages attempted.
- **Partial results.** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Readable input errors.** Validation messages name the field and correction.
- **Missing contacts stay missing.** Featured cards do not become invented phone or email leads.
- **Several inputs.** `detailUrls` accepts multiple pages, each with its own row limit.
- **No setup.** You do not need a TaskRabbit account, cookies or to set up proxies.

## 中文说明

每条是你所选 TaskRabbit 公开城市服务页上的一位推荐 Tasker，也就是提供该服务的人。按页面网址填写城市和服务，并选择“TaskRabbit 国家站”，比较经验和评分。

你会得到一份文件，每条是一位推荐 Tasker，来自 TaskRabbit 公开城市服务页。Tasker 就是提供你所选服务的人。

你可以阅读其显示名称和简短简介，查看照片链接，比较平均评分和评价数。已完成任务数和 Elite 徽章便于比较经验。城市、服务和国家站说明其在哪个页面获推荐。每个页面链接都指向城市服务页。

覆盖美国、英国、加拿大、法国、德国、西班牙、意大利和葡萄牙。

- **Tasker 与经验**：你可以阅读显示名称和简介、打开照片链接，并比较已完成任务数。
- **评分与认可**：你可以比较推荐 Tasker 的平均评分、评价数和 Elite 徽章。
- **城市与服务页面**：你会得到城市、服务和国家站，以及推荐这些 Tasker 的城市服务页链接。

**用法**

- 按已完成任务数排序，查找完成任务最多的推荐 Tasker。
- 按 Elite 徽章筛选，比较获徽章的人选。
- 结合评价数，比较平均评分。

**限制**

- 每个页面只展示推荐人选，不是该城市全部 Tasker，一个订单最多 200 条。
- 国家留空时使用“美国”；不支持加拿大法语页面和澳大利亚。
- 不包含电话、邮箱、街道地址，也不另列类别或评价记录。
- 不支持代预约、关键词搜索或邮编搜索。

## Input parameters

All 12 parameters of the Apify Actor `lentic_clockss/taskrabbit-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchType` | Search type | string | default `"auto"`; one of `auto`, `featured`, `profile`, `services`, `locations`, `city`, `group`, `service`, `crawl`, `careers`, `company`, `press`, `about`, `privacy`, `terms`, `search`, `near-me`, `book`, `contact`, `map`, `login` | Use auto to select a mode from your target fields, or choose a supported mode explicitly. Company, press, privacy and terms return the same combined company-contact row; options marked not available cannot collect results. |
| `citySlug` | City slug | string | — | City URL segment, such as chicago; explicit featured or city mode uses the market's default city when empty. In crawl mode, leave empty to use the city catalog. |
| `serviceSlug` | Service slug | string | — | Local service URL segment, such as help-moving in the US or assemble-furniture in the UK. Explicit featured mode uses the market's default service when empty. |
| `profileSlug` | Profile slug | string | — | Slug from an existing public /profile/{slug} page; required for profile mode. Returns a Tasker row plus available category and review rows within the row limit. |
| `groupSlug` | Group slug | string | — | Service group URL segment for group or service mode, such as moving in the US. Add serviceSlug to collect cities for one service. |
| `detailUrls` | Detail URLs | array | — | List of public TaskRabbit page URLs for featured Taskers, profiles, catalogs or company pages; each URL has its own row limit. Use the supported country sites and avoid booking, hiring, search and login pages. |
| `market` | Market | string | default `"us"`; one of `us`, `uk`, `ca`, `ca-fr`, `fr`, `de`, `es`, `it`, `pt` | Country site to collect: us, uk, ca, ca-fr, fr, de, es, it or pt. Use local service slugs; ca-fr supports French Canadian catalogs but featured panels may be empty. |
| `maxResults` | Max results per URL or target | integer | default `70`; 1–200 | Maximum rows delivered and charged per detailUrls URL, or per selected target without URLs; default 70, up to 200 rows per input. Above 70, the control plane uses nextCursor to continue if the source has more rows, within your maximum charge; Free plan users have 200 rows per run and 10 runs. |
| `enrichDetails` | Add profile details and extra rows | boolean | default `false` | For featured city/service inputs, add profile details and category/review rows; featured and crawl can also add a company row if space remains, but featured detailUrls do not receive this enrichment. Off by default; extra rows have the same price and share maxResults. |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Maximum featured city-service pages to collect in crawl mode, from 1 to 50. This is a page budget, not a row limit. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "citySlug": "chicago",
  "serviceSlug": "help-moving",
  "maxResults": 5
}
```

**Example input**

```json
{
  "profileSlug": "jane-doe",
  "maxResults": 5
}
```

**Example input**

```json
{
  "searchType": "services",
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string |  |  |
| `type` | string |  |  |
| `status` | string |  |  |
| `country` | string |  |  |
| `authority` | string |  |  |
| `id` | string \| null |  |  |
| `url` | string \| null |  |  |
| `kind` | string \| null |  |  |
| `slug` | string \| null |  |  |
| `taskerId` | string \| null |  |  |
| `averageRating` | number \| null |  |  |
| `reviewsCount` | integer \| null |  |  |
| `tasksCount` | integer \| null |  |  |
| `elite` | boolean \| null |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object |  |  |
| `person` | object |  |  |
| `org` | object |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/taskrabbit-taskers.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `taskerId` | EXAMPLE-T-1001 | EXAMPLE-T-1002 |
| `name` | Jordan E. | Sam P. |
| `averageRating` | 4.9 | 4.7 |
| `reviewsCount` | 312 | 88 |
| `tasksCount` | 540 | 121 |
| `elite` | true | false |
| `citySlug` | chicago | chicago |
| `serviceSlug` | help-moving | help-moving |
| `market` | us | us |
| `url` | https://www.taskrabbit.com/locations/chicago/help-moving | https://www.taskrabbit.com/locations/chicago/help-moving |

Rows have names, biographies and photo links, without phones, emails, addresses or separate category or review rows; links lead to city-service pages.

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
Use the OpenData MCP server to collect TaskRabbit Featured Taskers data. Request: City: chicago; Service: help-moving; TaskRabbit country site: United States. Return up to 20 rows (one row per entity) as a table with these columns: taskerId, name, averageRating, reviewsCount, tasksCount, elite, citySlug, serviceSlug, market, url. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of TaskRabbit Featured Taskers (10 columns, one row per entity). Sort by completed-task count to find the busiest featured Taskers. Filter by the Elite badge to compare badge holders. Compare average ratings alongside review counts. Use only the values in the file and point out empty columns instead of guessing. Note: Rows have names, biographies and photo links, without phones, emails, addresses or separate category or review rows; links lead to city-service pages.
```

## n8n, Clay and Make

All three run `lentic_clockss/taskrabbit-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~taskrabbit-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"citySlug": "chicago", "serviceSlug": "help-moving", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/taskrabbit-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/taskrabbit-scraper",
  "input": {
    "citySlug": "{{City slug}}",
    "serviceSlug": "help-moving",
    "maxResults": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape TaskRabbit?

Pay-per-event pricing has a $0.005 start event plus a price per delivered row. Start events are counted per GB of allocated memory, with a minimum of one; the default 512 MB uses one. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

- Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor.
- Set **Maximum cost per run** in the run options (`maxTotalChargeUsd` in the API) to cap the whole run.
- Taskers, categories, reviews, catalog entries, jobs, leaders and company rows use the same row price. Empty runs have no row charges, but still incur the start fee.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: three URLs delivering five rows each cost `15 × $0.003 + $0.005 = $0.050` on the Free plan at default memory.

### Limitations

- Each page shows a featured selection, not every Tasker in a city, and one order holds up to 200 rows.
- United States is used when the country is empty; French-Canadian pages and Australia are not supported.
- Phones, emails, street addresses and separate category or review rows are excluded.
- Bookings and keyword or postcode searches are not supported.

- Australia is not supported. French Canadian featured panels may be empty even when catalogs exist.
- Featured pages are not full Tasker search results and have no ordinary page-by-page pagination.
- Profile category and review rows depend on what the profile returns; this is not a full review-history export.
- A missing page or changed page format can produce fewer rows or a failed run.
- `crawl` enrichment adds company information, not individual profile enrichment.
- Personal contact details are not promised. Published company legal contacts must not be treated as Tasker leads.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the TaskRabbit Taskers file?**

Each row describes one featured Tasker, with their displayed name, short biography and photo link. You can compare average ratings, review counts, completed-task counts and Elite badges. City, service and country site details show where they are featured. Links lead to the city-service page. Service categories and reviews are not added as separate rows.

**How do I enter the city and service for a TaskRabbit order?**

Enter chicago in City as written in the TaskRabbit page address and help-moving in Service as written in the TaskRabbit page address; UK furniture assembly is assemble-furniture. Choose the TaskRabbit country site if it is not the United States: United Kingdom, Canada, France, Germany, Spain, Italy or Portugal. Each order gives one row per featured Tasker on that city and service page.

**Why does a TaskRabbit order return fewer Taskers than I asked for?**

A city-service page shows a featured selection of Taskers, not every Tasker in the city, so one page can give fewer rows; order more cities or services to get more. One order holds up to 200 rows. Rows name each Tasker as the featured page does, with bio and photo link; phones, emails and street addresses are not included. Australia, booking, and keyword or postcode search are not supported.

**How can I compare TaskRabbit movers across cities?**

Order help-moving for chicago, then the same service for other cities, such as new-york-city, or manchester on the United Kingdom site. Line up average ratings and completed-task counts per city, filter by the Elite badge to see badge holders, and sort by completed-task count to find the busiest Taskers. This shows how a local gig market differs from city to city.

**When will my TaskRabbit Taskers file arrive?**

Most TaskRabbit orders arrive within 24–48 hours of payment and at the latest within 72 hours. The featured Taskers are read after you order, so the file shows who was featured then. If the page features fewer Taskers than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. Download the CSV from your order page.

**Is it legal to scrape TaskRabbit?**

This Actor reads public information. You are responsible for reviewing TaskRabbit's terms and applicable data-protection law. Processing personal data requires a lawful basis; public visibility alone does not grant unrestricted reuse.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Up to 200 rows per input, subject to source availability and your spending cap. Free-plan runs stop at 200 rows overall.

**Why are some fields empty?**

Different pages expose different fields. Featured cards lack personal phone, email and street-address data. Check leadAbsences for contact explanations. Company copyright numbers are not Tasker or customer-service numbers.

**Why did `leadAbsences` values change?**

From 13 November 2026, 07:08 UTC, values are English codes with a bracketed note. A featured card's profile changed from "\u672c\u7ad9\u65e0\uff08/profile \u4e0e /taskers/{id} 404\uff09" to "not_on_list_page (featured tasker card has no profile URL)" . profileSlug and enriched Tasker rows drop profile . Leadership rows drop person ; its note is now split across phones , emails and address.street . RUN_SUMMARY.diagnostics.rowQuality no longer flags these values as invalid.

**Do I need a TaskRabbit account?**

No. You need an Apify account to run the Actor, but no TaskRabbit login or API key.

**Can I search by keyword, postcode or booking availability?**

No. Keyword search, near-me forms, booking, hiring, map search, contact forms and login are outside scope, even where legacy choices remain in the input form.

## Related local business sources

- [AlloVoisins Providers | Ratings, SIRET & Registry Data](allovoisins-com.md)
- [Angi Contractors | Ratings, Review Counts & Award Flags](angi-com.md)
- [Care.com Caregivers & Care Businesses | Ratings & Cities](care-com.md)
- [Google Maps US Businesses | Phones, Websites & Ratings](google-maps-scraper.md)
- [HomeStars Contractors | Ratings, Phones & Websites](homestars-com.md)
- [Jiffy Home-Service Pros | Ranks, Ratings & Contacts](jiffyondemand-com.md)
- [US Building Permits & Licenses | Cost, Contractor & Status](us-permits-licenses.md)
- [Yelp Business Leads | Ratings, Phones & Addresses by City](yelp-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
