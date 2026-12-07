# Jiffy Home-Service Pros | Ranks, Ratings & Contacts

**Jiffy 家政服务师傅｜排名、评分与联系方式**

Local business / 本地商家 · Source: jiffyondemand.com · Full web page: [https://kaneliu120.github.io/datasets/jiffyondemand-com/](https://kaneliu120.github.io/datasets/jiffyondemand-com/)

The pros Jiffy ranks for one service in Toronto, Ottawa, Calgary, Edmonton, Vancouver, Montreal, Boston or Chicago, in Jiffy's order, delivered as a CSV file.

| | |
|---|---|
| Coverage | Jiffy On Demand service catalogs, home service professionals, ratings and reviews across Canadian and US cities, one row per entity. |
| Collection modes | Automatic selection (`auto`), City catalog (`catalog`), One service (`service`), One professional (`pro`), Regions (`regions`), Privacy page (`privacy`), About page (`about`), Homepage (`home`), Professional discovery (`sitemap-pros`), Service families (`families`), Cross-city availability (`availability`), Service discovery (`sitemap-services`), Profiles by UID (`profiles`), Reviews (`reviews`), Rankings (`top-pros`), Recent activity (`service-stats`), Rating reference (`metadata`) |
| Markets (2) | Canada cities on jiffyondemand.com, US Boston / Chicago on jiffyondemand.com |
| Row contract | 1 row = 1 entity. Each row is one professional in Jiffy’s ranking for your chosen City and Service. |
| Output fields | 42 documented; free sample has 9 columns |
| Order size | 1–200 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/jiffy-pros) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/jiffy-pros?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/jiffy-pros) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/jiffy-pros.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/jiffyondemand-com/openapi.json) |
| Apify Store | [Apify Actor jiffy-ondemand-scraper](https://apify.com/lentic_clockss/jiffy-ondemand-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/jiffyondemand-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Local and Home Services Data team)](https://rapidapi.com/opendata-best-local-and-home-services-data/api/jiffy-on-demand-home-services-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-jiffyondemand-com.opendata.best/s/jiffyondemand-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source jiffyondemand-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/jiffyondemand-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/jiffy-pros.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/jiffyondemand-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/jiffyondemand-com/](https://kaneliu120.github.io/datasets/jiffyondemand-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/jiffyondemand-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/jiffyondemand-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per professional, read from public Jiffy rankings and profiles in the order Jiffy ranks them.

You can read names and biographies, compare the year each professional started and follow profile links. You can compare Jiffy’s ranking, rating summaries and feedback labels, alongside counts of completed receipts. You get phones and emails only if the public profile displays them, with unpublished details left empty.

Coverage is Toronto, Ottawa, Calgary, Edmonton, Vancouver and Montreal in Canada, plus Boston and Chicago in the United States.

### What the file contains

- **Professionals and experience.** You can read names and biographies, compare the year each professional started and follow profile links.
- **Rankings and feedback.** You can compare Jiffy’s ranking, rating summaries and feedback labels, alongside counts of completed receipts.
- **Public contact details.** You get phones and emails only if the public profile displays them, with unpublished details left empty.

### What does Jiffy On Demand Scraper do?

The Actor collects public data from `jiffyondemand.com`. Supported cities are Toronto, Ottawa, Calgary, Edmonton, Vancouver, Montreal, Boston and Chicago. It does not book services or access private accounts.

- **Services:** city catalogs, individual services, families and cross-city availability.
- **Professionals:** individual profiles, public UID lists, sitemap discovery and service rankings.
- **Reviews:** one professional's reviews, or optional review rows alongside profiles.
- **Reference data:** regions, company pages, service statistics and rating metadata.

`includeReviews` is off by default. Each review is a separate billed row, sharing the limit with professional rows. `includeStats` and `includeGallery` are also off by default; they add attributes to existing rows rather than separate rows.

### What data can you extract from Jiffy On Demand?

`rowType` and `kind` identify the entity. Rows also have `id`, `name` and, when available, `url`. Fields vary by type; these are representative fields, not a promise that every value is present.

#### Service rows (`service`)

| Field | Description | Example |
| --- | --- | --- |
| `slug` | Service identifier used in its URL | `electrical` |
| `regionId` | City identifier | `6` |
| `serviceId` | Service identifier shared across cities | `123` |
| `unitPriceCents` | Published unit price, in cents | `null` |
| `minimumChargeCents` | Published minimum charge, in cents | `null` |
| `currency` | Currency supplied for the service or city | `CAD` |

#### Professional rows (`pro`)

| Field | Description | Example |
| --- | --- | --- |
| `uid` | Public profile UID | `example_uid` |
| `professionalId` | Numeric professional identifier | `123` |
| `name` | Public professional name | `Jane Doe` |
| `phones` | Public phone entries | `[{"value":"+1 555 0100"}]` |
| `emails` | Public email entries | `[{"value":"name@example.com"}]` |
| `bio` | Published biography | `null` |
| `ratingSummary` | Rating summary for ranked professionals | `{}` |
| `leadAbsences` | Reasons contact fields are missing | `{}` |

#### Review rows (`review`)

| Field | Description | Example |
| --- | --- | --- |
| `professionalId` | Professional being reviewed | `123` |
| `rating` | Published rating | `5` |
| `comment` | Published review text | `Example review text` |
| `jobAddress` | Customer job location, not a business address | `{"city":"Toronto"}` |

#### Family rows (`family`)

| Field | Description | Example |
| --- | --- | --- |
| `familyId` | Service family identifier | `1` |
| `serviceIds` | Services belonging to this family | `[123]` |

#### Availability rows (`availability`)

| Field | Description | Example |
| --- | --- | --- |
| `activeRegionIds` | Cities where the service is active | `[1,8]` |
| `countries` | Countries represented by the city entries | `["CA","US"]` |

#### Region rows (`region`)

| Field | Description | Example |
| --- | --- | --- |
| `name` | City name | `Montreal` |
| `province` | Province or state code | `QC` |
| `timeZone` | Published time zone | `America/Toronto` |
| `currency` | Published regional currency | `CAD` |

#### Company rows (`company`)

| Field | Description | Example |
| --- | --- | --- |
| `address` | Company address from its privacy page | `{"locality":"Toronto"}` |
| `emails` | Published company emails | `[{"value":"name@example.com"}]` |

#### About-page rows (`about`)

| Field | Description | Example |
| --- | --- | --- |
| `phones` | Platform contacts, not professional contacts | `[{"value":"+1 555 0100"}]` |
| `emails` | Platform email entries | `[]` |

#### Homepage rows (`home`)

| Field | Description | Example |
| --- | --- | --- |
| `address` | Company address, when available | `{"locality":"Toronto"}` |
| `phones` | Platform contact entries | `[]` |

#### Statistics rows (`service-stats`)

| Field | Description | Example |
| --- | --- | --- |
| `timePeriod` | Source-defined reporting window | `last_30_days` |
| `jobsRequested` | Requests in that window | `12` |

#### Metadata rows (`metadata`)

| Field | Description | Example |
| --- | --- | --- |
| `metadata` | Public rating and subscription reference data | `{}` |

### How to scrape Jiffy On Demand

1. Open Jiffy On Demand Scraper in Apify Console.
2. Fill a target field, such as `region`, or select a `searchType`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows.

Empty input `{}` starts a Montreal catalog example capped at **1 row**, using the form's sample values. Normal event charges still apply. With `searchType: "auto"`, one target selects its mode automatically: `detailUrls`, then `uids`, then `proSlug`, then `serviceSlug`, then `regionId` or `region`. An explicit supported `searchType` is preserved. `market: "us"` alone selects Boston.

#### Automatic selection (`auto`)
Fill one target. For `detailUrls`, each supported link determines the entity collected.

#### City catalog (`catalog`)
Choose `region`. `allRegions: true` includes all eight cities, subject to the row limit.

#### One service (`service`)
Set `serviceSlug` and its city. Availability and prices can differ between cities.

#### One professional (`pro`)
Set a current public `proSlug`. If omitted in explicit `pro` mode, the Actor selects a sitemap profile.

#### Regions (`regions`)
List supported cities and their published regional attributes.

#### Privacy page (`privacy`)
Collect Jiffy Inc. company contact and address information.

#### About page (`about`)
Collect platform contacts, not individual professional contacts.

#### Homepage (`home`)
Collect a company row combining public company contact information.

#### Professional discovery (`sitemap-pros`)
Discover public profiles. Set `filterProsByRegion` to restrict collection to the chosen city.

#### Service families (`families`)
Collect service categories for the selected city.

#### Cross-city availability (`availability`)
Compare service coverage across all eight cities; this mode always includes every supported city.

#### Service discovery (`sitemap-services`)
Collect services referenced by the sitemap and available in the selected city.

#### Profiles by UID (`profiles`)
Provide `uids` from public profiles. Up to 200 identifiers are accepted.

#### Reviews (`reviews`)
Choose one `professionalId`, `proSlug` or UID. `serviceId` optionally filters reviews by service.

#### Rankings (`top-pros`)
Use `serviceSlug` and `region`, or `serviceId` with `regionalServiceId`. Rows retain source ranking order.

#### Recent activity (`service-stats`)
Use `serviceSlug` or `serviceId` for the source's `last_30_days` request count.

#### Rating reference (`metadata`)
Collect public rating and subscription reference data without a target identifier.

### What you can do with it

- Sort by rank to see who Jiffy places first.
- Filter rows with a phone or email to build a contact list.
- Compare starting years to find professionals with longer experience.

### Why use this Jiffy On Demand scraper?

- **Pay per row:** only delivered dataset rows incur row charges.
- **Useful partial results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Clear outcomes:** `RUN_SUMMARY` records counts and warnings; `ERROR_SUMMARY` explains failures.
- **Missing contacts stay empty:** catalog services are not businesses, and public professional pages may omit contact details.
- **Multiple inputs:** `detailUrls` and `uids` accept lists.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是 Jiffy 为你所选“城市”和“服务”排名的一位师傅。从加拿大和美国的 8 座城市中选一座，再填 plumbing 等服务，比较经验和反馈。

你会得到一份文件，每条是一位师傅，来自 Jiffy 公开排名和主页，按 Jiffy 的排名顺序排列。

你可以阅读姓名和简介，比较各位师傅的入行年份，并打开主页链接。还可比较 Jiffy 排名、评分摘要、评价标签和完单收据数。电话和邮箱仅在公开主页显示时提供，未公布的信息保持为空。

覆盖加拿大的多伦多、渥太华、卡尔加里、埃德蒙顿、温哥华和蒙特利尔，以及美国的波士顿和芝加哥。

- **师傅与经验**：你可以阅读姓名和简介，比较各位师傅的入行年份，并打开主页链接。
- **排名与反馈**：你可以比较 Jiffy 排名、评分摘要、评价标签和完单收据数。
- **公开联系方式**：电话和邮箱仅在公开主页显示时提供，未公布的信息保持为空。

**用法**

- 按排名排序，查看 Jiffy 把谁排在前面。
- 筛选带有电话或邮箱的记录，整理出一份联系名单。
- 比较入行年份，寻找从业时间较长的师傅。

**限制**

- 覆盖加拿大的多伦多、渥太华、卡尔加里、埃德蒙顿、温哥华和蒙特利尔，以及美国的波士顿和芝加哥。
- “服务”须按 Jiffy 网址使用全小写、连字符连接的名称，且所选城市必须提供该服务，否则订单会失败。
- 一个订单最多 200 条；如果 Jiffy 为该服务排名的师傅较少，返回条数也可能较少。
- 不包含逐条评价、城市服务清单、工单列表、代预约和私人账户信息。

## Input parameters

All 33 parameters of the Apify Actor `lentic_clockss/jiffy-ondemand-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchType` | Search type | string | default `"auto"`; one of `auto`, `catalog`, `service`, `pro`, `regions`, `privacy`, `about`, `home`, `sitemap-pros`, `families`, `availability`, `sitemap-services`, `profiles`, `reviews`, `top-pros`, `service-stats`, `metadata` | Choose what to collect, or leave auto to select a mode from the target fields you fill. Only public information is supported; booking actions and job listings are excluded. |
| `detailUrls` | Detail URLs | array | — | Supported jiffyondemand.com links, such as /pro/{slug}, /service/{slug} or /privacy_policy. Search and job URLs are not supported. |
| `uids` | Professional UIDs | array | — | Public UIDs for profiles mode, or one UID to select a reviews professional. Up to 200 per run. |
| `proSlug` | Pro slug | string | — | The slug from a current public Jiffy professional URL, such as /pro/{slug}. Use a profile that exists on the site. |
| `serviceSlug` | Service slug | string | — | The slug from a current Jiffy service URL, such as /service/{slug}. The service must be available in the selected city. |
| `region` | Region slug | string | — | One of the eight Jiffy cities. Empty uses Montreal for ca or Boston for us. An explicit city determines its actual market. |
| `regionId` | Region id | integer | 1–8 | Optional numeric 1-8. Overrides region slug when set. |
| `market` | Market | string | default `"ca"`; one of `ca`, `us` | Choose ca for Canada or us for the United States. When no city is supplied, the Actor uses Montreal for ca or Boston for us; an explicit city determines its market. |
| `maxResults` | Max rows per input | integer | default `70`; 1–200 | Maximum rows per detail URL or profile UID, or for one selected catalog, service, professional or review input: default 70, with larger values collected in parts of 70 and professional and review rows counted together. The whole run stops at your maximum total charge; the Free Apify plan allows up to 200 rows per run and 10 runs of this Actor. |
| `professionalId` | Professional ID | integer | 1–… | Numeric ID for reviews. Alternatively use proSlug or a UID. |
| `serviceId` | Service ID | integer | 1–… | Service identifier for statistics, rankings or a reviews filter. |
| `regionalServiceId` | Regional service ID | integer | 1–… | Required with serviceId in top-pros mode. serviceSlug resolves both IDs for your city. |
| `startPage` | Start page | integer | default `1`; 1–100000 | First review, ranking or gallery page to request. To continue collection, use nextPage when returned. |
| `pageSize` | Page size | integer | default `20`; 1–100 | Keep this unchanged when resuming a paginated run. |
| `startOffset` | Start offset | integer | default `0`; 0–… | Ordered sitemap offset, or nextOffset within startPage when resuming reviews/rankings. |
| `maxRequests` | Request budget | integer | default `3000`; 1–5000 | Upper bound on requests to jiffyondemand.com, retries included. If it is reached, the run returns the rows it already has and its status message says where to continue (startOffset). |
| `includeReviews` | Include professional reviews | boolean | default `false` | Add each available review as a separate billed row alongside professional rows. Professional and review rows share maxResults; job locations are not business addresses. |
| `includeStats` | Include service statistics | boolean | default `false` | Add serviceStats with the published jobsRequested count for the last 30 days to service and catalog rows. |
| `maxReviews` | Reviews per professional | integer | default `20`; 1–200 | Maximum added review rows per professional, also limited by the remaining maxResults allowance. In standalone reviews mode, maxResults sets the row limit. |
| `maxGallery` | Gallery images per professional | integer | default `100`; 1–500 | Maximum gallery image URLs per professional when includeGallery and enrichDetails are enabled. |
| `enrichDetails` | Enrich details | boolean | default `true` | Add available public contact details and profile information to professional rows. Catalog rows describe services and do not contain professional contacts. |
| `allRegions` | All eight cities | boolean | default `false` | Include all eight supported cities in catalog or sitemap-services mode. Availability mode already compares every city regardless of this setting. |
| `includeInactive` | Include inactive services | boolean | default `false` | Include services marked inactive in the selected cities. Leave off to collect active services only. |
| `featuredOnly` | Featured services only | boolean | default `false` | Keep only services marked featured by Jiffy. |
| `seasonalOnly` | Seasonal services only | boolean | default `false` | Keep only services marked seasonal by Jiffy. |
| `quotedOnly` | Quoted-price services only | boolean | — | Set true for services requiring a quote or false for services not marked as quoted. Leave unset to avoid this filter. |
| `familySlug` | Service family slug | string | — | Filter service collection by a service family slug or name. |
| `familyId` | Service family id | integer | — | Filter service collection by a numeric service family identifier. |
| `tag` | Service tag | string | — | Filter services by a case-insensitive match against published tags or keywords. |
| `filterProsByRegion` | Filter pros by region | boolean | default `false` | Keep professional profiles whose city matches the selected region. Leave off to allow profiles from other cities. |
| `includeGallery` | Include gallery URLs | boolean | default `false` | Add available gallery image URLs to professional rows when enrichDetails is true. Leave off to skip gallery collection. |
| `maxPages` | Max pages | integer | default `1`; 1–1000 | Requested page limit for reviews, rankings and galleries; catalogs are not paginated. Collection may read additional pages to fill the requested row count. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "region": "montreal",
  "maxResults": 3
}
```

**Example input**

```json
{
  "searchType": "catalog",
  "region": "boston",
  "maxResults": 3
}
```

**Example input**

```json
{
  "searchType": "service",
  "region": "edmonton",
  "serviceSlug": "electrical",
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null |  |  |
| `name` | string \| null |  |  |
| `type` | string \| null |  |  |
| `status` | string \| null |  | Listing status is null because Jiffy does not publish this field. |
| `country` | string \| null |  |  |
| `authority` | string \| null |  |  |
| `id` | string \| null |  |  |
| `url` | string \| null |  |  |
| `kind` | string \| null |  |  |
| `slug` | string \| null |  |  |
| `uid` | string \| null |  |  |
| `regionId` | integer \| null |  |  |
| `serviceId` | integer \| null |  |  |
| `professionalId` | integer \| null |  |  |
| `professionalUid` | string \| null |  |  |
| `professionalName` | string \| null |  |  |
| `professionalUrl` | string \| null |  |  |
| `reviewsFetched` | integer \| null |  |  |
| `bio` | string \| null |  |  |
| `experienceStartYear` | integer \| null |  |  |
| `profilePictureUrl` | string \| null |  |  |
| `receiptsCount` | integer \| null |  |  |
| `uniqueUserCount` | integer \| null |  |  |
| `regionalServiceIds` | array |  |  |
| `ratingSummary` | object |  |  |
| `ratingTags` | array |  |  |
| `reviews` | array |  |  |
| `reviewsMeta` | object |  |  |
| `jobAddress` | object |  | Review job location, never a professional business address. |
| `comment` | string \| null |  |  |
| `approximateCostCents` | integer \| null |  |  |
| `serviceStats` | object \| null |  |  |
| `jobsRequested` | integer \| null |  |  |
| `metadata` | object |  |  |
| `phones` | array |  |  |
| `emails` | array |  |  |
| `address` | object |  |  |
| `person` | object |  |  |
| `org` | object |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/jiffy-pros.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `rank` | 1 | 2 |
| `professionalId` | 10481234 | 20489901 |
| `uid` | EXAMPLE_uid_1001 | EXAMPLE_uid_1002 |
| `name` | Alex Example | Sam Sample |
| `ratingSummary` | 4.9 average, 212 ratings | 4.8 average, 97 ratings |
| `receiptsCount` | 318 | 140 |
| `experienceStartYear` | 2012 | 2018 |
| `regionId` | 1 | 1 |
| `url` | https://jiffyondemand.com/pro/alex-example | https://jiffyondemand.com/pro/sam-sample |

Phones and emails appear only where the public profile shows them; customer review rows and city service lists are not included.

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
Use the OpenData MCP server to collect Jiffy Home-Service Pros data. Request: City: Toronto; Service: plumbing. Return up to 20 rows (one row per entity) as a table with these columns: professionalId, uid, name, ratingSummary, receiptsCount, experienceStartYear, phones, emails, regionId, url. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Jiffy Home-Service Pros (9 columns, one row per entity). Sort by rank to see who Jiffy places first. Filter rows with a phone or email to build a contact list. Compare starting years to find professionals with longer experience. Use only the values in the file and point out empty columns instead of guessing. Note: Phones and emails appear only where the public profile shows them; customer review rows and city service lists are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/jiffy-ondemand-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~jiffy-ondemand-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"region": "montreal", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/jiffy-ondemand-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/jiffy-ondemand-scraper",
  "input": {
    "region": "montreal",
    "maxResults": 3,
    "detailUrls": [
      "{{Detail URLs}}"
    ]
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

### How much does it cost to scrape Jiffy On Demand?

Pricing is pay-per-event. At the default **512 MB** memory, one start event costs **$0.005**. Start billing is one event per GB, with a minimum of one event. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- `maxResults` defaults to 70 per detail URL or profile UID, or for one selected catalog/service/professional/review input. Values above 70 are collected in parts of 70; the accepted maximum is 200 per input.
- Professional and added review rows share that limit.
- Free Apify accounts are limited to **200 rows per run** and **10 runs** of this Actor.
- The whole run stops at **Maximum cost per run**, named `maxTotalChargeUsd` in the API.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: 5 delivered rows on the Free plan at 512 MB cost `5 × $0.003 + $0.005 = $0.020`. A run delivering no rows has no row charge, but still incurs the start fee.

### Limitations

- Coverage is Toronto, Ottawa, Calgary, Edmonton, Vancouver and Montreal in Canada, plus Boston and Chicago in the United States.
- Service must use the lowercase name with dashes from its Jiffy address and be offered in your city, or the order fails.
- An order holds up to 200 rows and may return fewer if Jiffy ranks fewer professionals for the service.
- Individual reviews, city service lists, job listings, bookings and private account details are excluded.

- Coverage is limited to the eight listed cities and public information.
- Keyword search, private accounts, job listings and booking actions are not supported.
- Public contact details, galleries, ratings and prices are not guaranteed for every entity.
- Rankings preserve source order; they are not an independent quality assessment.
- Request limits can reduce delivery. A plain (not graceful) abort stops the run immediately and delivers nothing.
- Statistics use `last_30_days`; arbitrary historical date windows are not supported.

## FAQ

**What information is in the Jiffy pros file?**

Each row describes one professional in Jiffy’s ranking order. You can compare names, biographies and starting years, along with rating summaries, feedback labels and counts of completed receipts. Profile links and public phone numbers or emails help you follow up, with unpublished contacts left empty.

**Which cities and services can I choose for a Jiffy order?**

Pick a city from the City list: Toronto, Ottawa, Calgary, Edmonton, Vancouver, Montreal, Boston or Chicago. Then write the service as it appears in the Jiffy address, for example plumbing or electrical. The service must be offered in that city, otherwise the order fails.

**How many pros does a Jiffy ranking hold, and does every pro have a phone?**

One order holds up to 200 rows. A ranking lists only the pros Jiffy ranks for that service, so a small city or service can return fewer rows. Phones and emails are included only where the public profile shows them; empty stays empty. Only the eight Jiffy cities are covered, and booking, job listings and private account data are not included.

**How can I shortlist experienced plumbers in Toronto on Jiffy?**

Pick Toronto under City and enter plumbing as the Service. Keep the rank order to see who Jiffy places first, compare starting years to find veterans, and read rating summaries and feedback labels before reaching out. Filtering rows with a phone or email gives a contact list for recruiting or partnership outreach.

**How long does a Jiffy pros order take to deliver?**

Most Jiffy orders arrive within 24–48 hours of payment and at the latest within 72 hours. The ranking and profiles are read after you order, so rank and ratings reflect that day. If Jiffy ranks fewer pros for the service than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. The CSV is downloaded from your order page.

**Is it legal to scrape Jiffy On Demand?**

The Actor collects public data. You are responsible for following the site's terms and applicable data-protection laws. Processing personal data requires a lawful basis. This is an unofficial tool, not affiliated with Jiffy Inc.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 200 per input. Actual delivery depends on available data, filters, the charge ceiling and Free-plan limits. One profile without reviews usually needs only one row.

**Why are some fields empty?**

Catalog rows describe services, not professionals, so their phone and email arrays are empty. Professional street addresses are not supplied. Review job locations must not be treated as business addresses. Check leadAbsences for contact-specific explanations.

**Do I need a Jiffy account?**

No. The Actor uses public information and does not require your Jiffy login or cookies.

**Can I scrape jiffy.com or jiffy.ca?**

No. This Actor supports jiffyondemand.com , not similarly named domains.

**How do I continue collecting profiles or reviews?**

Use startOffset for sitemap discovery. For paginated modes, use reported nextPage and nextOffset as startPage and startOffset , keeping pageSize unchanged. Only continue when continuation information is present.

## Related local business sources

- [AlloVoisins Providers | Ratings, SIRET & Registry Data](allovoisins-com.md)
- [Angi Contractors | Ratings, Review Counts & Award Flags](angi-com.md)
- [Care.com Caregivers & Care Businesses | Ratings & Cities](care-com.md)
- [Google Maps US Businesses | Phones, Websites & Ratings](google-maps-scraper.md)
- [HomeStars Contractors | Ratings, Phones & Websites](homestars-com.md)
- [TaskRabbit Featured Taskers | Ratings, Tasks & Badges](taskrabbit-com.md)
- [US Building Permits & Licenses | Cost, Contractor & Status](us-permits-licenses.md)
- [Yelp Business Leads | Ratings, Phones & Addresses by City](yelp-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
