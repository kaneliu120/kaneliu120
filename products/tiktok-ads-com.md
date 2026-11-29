# TikTok Ad Creative Intelligence & Commercial Library

**TikTok 广告素材情报表｜商业内容库**

Social media & ads / 社媒与广告 · Source: pages and data you supply · Full web page: [https://kaneliu120.github.io/datasets/tiktok-ads-com/](https://kaneliu120.github.io/datasets/tiktok-ads-com/)

A spreadsheet of ads from TikTok's public Commercial Content Library for a keyword or advertiser in one country, one row per ad.

| | |
|---|---|
| Coverage | Extract TikTok ads, targeting, brand-disclosed posts, Top Ads metrics, suggestions and country reports. Search the EU/EEA, UK and Swiss library or selected Top Ads markets. Pay per delivered row plus a start fee. |
| Collection modes | Ads and direct IDs, Commercial posts, Combined ads and posts, Top Ads, Suggestions, Country reports |
| Markets (55) | Austria, Belgium, Bulgaria, Croatia, Cyprus, Czechia, Denmark, Estonia, Finland, France, Germany, Greece, Hungary, Iceland, Ireland, Italy, Latvia, Liechtenstein, Lithuania, Luxembourg, Malta, Netherlands, Norway, Poland, Portugal, Romania, Slovakia, Slovenia, Spain, Sweden, Switzerland, United Kingdom, United States, Canada, Mexico, Brazil, Argentina, Chile, Japan, South Korea, India, Indonesia, Vietnam, Thailand, Philippines, Malaysia, Singapore, Australia, New Zealand, United Arab Emirates, Saudi Arabia, Egypt, Türkiye, Nigeria, South Africa |
| Row contract | 1 row = 1 entity. Each row is one public TikTok ad matching your Keyword or brand and Country the ads were shown in. |
| Output fields | 60 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/tiktok-ads-intelligence) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/tiktok-ads-intelligence?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/tiktok-ads-intelligence) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/tiktok-ads-intelligence.csv) |
| Apify Store | [Apify Actor tiktok-ads-top-ads-actor](https://apify.com/lentic_clockss/tiktok-ads-top-ads-actor) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source tiktok-ads-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/tiktok-ads-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/tiktok-ads-intelligence.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/tiktok-ads-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/tiktok-ads-com/](https://kaneliu120.github.io/datasets/tiktok-ads-com/) |

## Overview

You get a file with one row per public ad, read from TikTok’s Commercial Content Library for your keyword or brand and chosen country.

You can compare advertiser names, ad titles and ad types. Start and end dates show when ads ran. Disclosed impression ranges describe how often ads were shown, rather than giving exact counts or spending. Country details and landing-page links help you compare ads and review their destinations.

Coverage includes the 32 selectable countries: EU and EEA members, Switzerland and the United Kingdom.

### What the file contains

- **Advertisers and ads.** You can see advertiser names, ad titles and ad types, with advertiser and payer names as publicly displayed.
- **Run dates and reach.** You can compare ad start and end dates and disclosed impression ranges rather than exact spending.
- **Countries and destination links.** You get the country where ads were shown, your search words and links to the ads’ landing pages.

### What does TikTok Ads Scraper do?

The Actor collects public advertising data from TikTok's Commercial Content Library at `library.tiktok.com` and Creative Center Top Ads. Library searches cover the EU/EEA, the UK and Switzerland. Top Ads is a separate ranking with additional markets, not a worldwide ad archive.

- **Ads:** keyword or advertiser searches and direct ad IDs; `rowType` is `ad`.
- **Commercial posts:** brand-disclosed posts; `rowType` is `other_commercial`.
- **Combined search:** ads and creator posts share one search allowance.
- **Top Ads:** ranked creatives; `rowType` is `top_ad`.
- **Suggestions:** advertiser names or keywords; `rowType` is `suggestion`.
- **Reports:** country-level metrics; `rowType` is `report`.

Each delivered row is billed. `includeDetails` is on by default and enriches existing ad rows rather than adding another charge.

### What data can you extract from TikTok?

Available fields depend on the content type and whether details were returned. Examples below illustrate the format, not a promised result.

#### Ads: `ad`

| Field | Description | Example |
| --- | --- | --- |
| `id`, `adId` | Library ad identifier | `1877939373541554` |
| `country` | Market searched | `FR` |
| `adTitle` | Caption, not advertiser name | `Discover our spring collection` |
| `adType` | Creative format | `VIDEO` |
| `adVideoUrl`, `adVideoCover` | Video and cover URLs | `https://example.com/ad.mp4` |
| `adImageUrls` | Image or carousel URLs | `[]` |
| `adStartDate`, `adEndDate` | First and last days shown | `2026-10-01` |
| `adImpressions` | Published reach range | `100K-200K` |
| `advertiserName` | Advertiser label | `Example Brand` |
| `advertiserId` | Business identifier, when available | `123456789` |
| `advertiserLocation`, `advertiserPaidForBy` | Registration country and sponsor | `France` |
| `landingPageUrl`, `callToAction` | Destination and button text | `Shop now` |
| `advertisingObjective` | Published campaign objective | `Conversions` |
| `adEstimatedAudience` | Target-audience range | `1M-2M` |
| `targetingByLocation` | Targeted regions | `["France"]` |
| `targetingByAge`, `targetingByGender` | Targeted ages and genders | `["18-24"]` |
| `targetingLanguages` | Targeted languages | `["French"]` |
| `impressionsByRegion` | Regional reach and demographic breakdowns | `[]` |
| `targetingDetails` | Other disclosed targeting | `null` |
| `status`, `detailFetched` | Availability and detail-read status | `active`, `true` |

#### Creator posts: `other_commercial`

Posts also carry `id`, `country`, `adTitle` and media fields.

| Field | Description | Example |
| --- | --- | --- |
| `creatorUsername` | Exact creator handle | `creator.username` |
| `brandNames` | Disclosed brands | `["Example Brand"]` |
| `contentLabel` | Source's commercial-content label | `Paid partnership` |
| `postedAt` | Publication time | `2026-10-01T12:00:00+00:00` |
| `videoViews`, `contentViews` | Published view counts | `12500` |

#### Ranked creatives: `top_ad`

Top Ads also carry `id`, `adTitle`, `country`, media and landing-page fields when available.

| Field | Description | Example |
| --- | --- | --- |
| `brandName` | Published brand label | `Example Brand` |
| `industryKey`, `objectiveKey` | Industry and objective codes | `21101000000` |
| `ctr` | Source's click-through metric | `0.12` |
| `cost` | Source's cost metric, not Actor pricing | `2` |
| `likes`, `comments`, `shares` | Creative engagement metrics | `120` |
| `keywordList` | Creative keywords | `["shoes"]` |
| `videoDuration` | Source's duration value | `15` |

#### Search suggestions: `suggestion`

| Field | Description | Example |
| --- | --- | --- |
| `id` | Suggestion identifier | `suggestion:ad_keyword:shoes` |
| `kind` | `adv_name` or `ad_keyword` | `ad_keyword` |
| `value` | Suggested text | `shoes` |
| `suggestionIds` | Associated identifiers, if supplied | `123456789` |

#### Country reports: `report`

| Field | Description | Example |
| --- | --- | --- |
| `id` | Metric identifier | `report:total_ads` |
| `country` | Market requested | `FR` |
| `metric` | Metric name supplied by TikTok | `total_ads` |
| `value` | Number, object or list supplied for that metric | `1234` |

Report metric names are source-defined, not a fixed catalog. Lists are capped at 50 entries. Large breakdowns can be trimmed, with `rowTruncated` marking affected rows.

### How to scrape TikTok

1. Open TikTok Ads Scraper in Apify Console.
2. Choose `contentType`, a supported `country`, and the target described below.
3. Set `maxItems` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download rows, or read them through the API.

An empty input runs the form's example: `shopify` in France, with details enabled and at most 3 rows. Normal pricing applies. Filling `query`, `advertiserName` or `adIds` is enough for an ad search; a creator username alone does not switch to commercial posts.

#### Ads and direct IDs

Use `query` or `advertiserName` for `ads`. Advertiser name takes precedence over keyword. `adIds` reads specific Library ads and replaces text searches; IDs cannot be combined with `other_commercial`.

#### Commercial posts

Select `other_commercial` and enter `creatorUsername`. A username, `@username` or profile link is accepted. Clear the keyword and username to request the newest posts in the chosen country.

#### Combined ads and posts

Select `both`, enter an ad keyword or advertiser and a creator username. The two row types share `maxItems`; it is not a separate allowance for each type.

#### Top Ads

Select `top_ads`, a market such as `US`, and a 7- or 30-day `period`. A keyword is optional and filters the ranking; it is not a comprehensive keyword search across all TikTok ads.

#### Suggestions

Select `suggestion` and supply `query` or `advertiserName`. Results are suggested text, not ad details.

#### Country reports

Select `reports` and a Library country. Search terms are not used. Each returned metric is one row.

### What you can do with it

- Sort by ad start date to compare when campaigns began.
- Filter by advertiser to compare its ads in one country.
- Compare disclosed impression ranges for similar ad types.

### Why use this TikTok scraper?

- **Pay per delivered row.** Detail enrichment does not create another billed row.
- **Keep partial answers.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue. Rows already written remain available after a stop.
- **Distinguish empty results from failures.** A completed search with no matches can succeed with zero rows; an incomplete search with no rows fails with a reason.
- **Keep missing values honest.** Undisclosed fields stay empty rather than being inferred.
- **Read multiple known ads.** Submit several `adIds` in one run.
- **Avoid setup work.** No TikTok login is required. You do not need to set up proxies.

## 中文说明

每条是一则与你填写的“关键词或品牌”和“广告投放国家”匹配的 TikTok 公开广告。可选择过去的日期范围，比较广告主、广告类型和已披露的展示量区间。

你会得到一份文件，每条对应一则公开广告，内容来自 TikTok 商业内容库，按你的关键词或品牌及所选国家查询。

你可以比较广告主名称、广告标题和广告类型。开始及结束日期说明投放时间，已披露的展示量区间说明广告展示频次，而非精确次数或花费。国家详情和落地页链接便于比较广告，并查看其指向的页面。

覆盖 32 个可选国家，包括欧盟与欧洲经济区成员国、瑞士和英国。

- **广告主与广告**：你可以查看广告主名称、广告标题和类型，广告主及付款方名称按公开展示的内容提供。
- **投放日期与展示量**：你可以比较广告开始及结束日期和已披露的展示量区间，而不是精确花费。
- **国家与目标页面链接**：你会得到广告展示的国家、你的搜索词，以及广告落地页链接。

**用法**

- 按广告开始日期排序，比较广告活动的启动时间。
- 按广告主筛选，比较其在一个国家的广告。
- 比较相似广告类型已披露的展示量区间。

**限制**

- 仅覆盖 32 个可选欧洲国家，不含美国或其他非欧洲市场，未来日期会被拒绝。
- 日期范围留空时使用最近 30 天；表单没有行业、营销目标、素材格式或语言筛选。
- 不含精确花费、私人 Ads Manager 访问、自定义受众、像素信息、电话号码和邮箱。
- 每个订单可选 1 至 100,000 条，无需 TikTok 账户。

## Input parameters

All 15 parameters of the Apify Actor `lentic_clockss/tiktok-ads-top-ads-actor` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `query` | Search keyword | string | — | Keyword, brand or product for Library ads, or a seed for suggestions. In Top Ads, an optional term filters the ranking rather than searching every TikTok ad; empty default input runs the shopify example in France with at most 3 rows. |
| `advertiserName` | Advertiser name | string | — | Advertiser to search for. The Library has one search box: when both are given, the advertiser name is searched and the keyword is not. |
| `adIds` | Ad IDs | array | — | Enter numeric Library ad IDs or Library detail links; each ID is a separate input. IDs replace text searches and read ads directly, but cannot be used with other commercial content. |
| `creatorUsername` | Creator username (commercial posts) | string | — | For other commercial content, enter the exact creator username, @username or profile link. Clear the ad search terms and leave this empty to request the newest posts in the selected country. |
| `country` | Country | string | default `"FR"`; one of `AT`, `BE`, `BG`, `HR`, `CY`, `CZ`, `DK`, `EE`, `FI`, `FR`, `DE`, `GR`, `HU`, `IS`, `IE`, `IT`, `LV`, `LI`, `LT`, `LU`, `MT`, `NL`, `NO`, `PL`, `PT` … | Choose a market from the list. Library ads, commercial posts, suggestions and reports cover the EU/EEA, UK and Switzerland; Top Ads also supports the additional listed markets. |
| `contentType` | Content | string | default `"ads"`; one of `ads`, `other_commercial`, `both`, `top_ads`, `suggestion`, `reports` | Choose ads, brand-disclosed creator posts, both, Top Ads rankings, search suggestions or country reports. Combined searches need an ad keyword or advertiser and a creator username; direct ad IDs select ads. |
| `period` | Top Ads period (days) | string | default `"7"`; one of `7`, `30` | Top Ads ranking window: 7 or 30 days. This setting does not change Library date filters. |
| `industryKey` | Top Ads industry | string | — | Optional Top Ads industry ID, such as 21101000000 or label_21101000000. Ignored for other content types. |
| `objective` | Top Ads campaign objective | string | — | Optional Top Ads campaign objective ID or label, such as 3 or campaign_objective_conversion. Ignored for other content types. |
| `patternLabel` | Top Ads pattern label | string | — | Optional Top Ads pattern-label ID. Ignored for other content types. |
| `startDate` | Shown from | string | — | Only ads shown on or after this day (YYYY-MM-DD). Empty: the 30 days before the end date. |
| `endDate` | Shown until | string | — | Only ads shown on or before this day (YYYY-MM-DD). Empty: today. |
| `includeDetails` | Read ad details | boolean | default `true` | Add available targeting, advertiser identity and landing-page fields to Library ad rows, or creative metrics to Top Ads rows. Details are enabled by default; failed detail reads retain list fields with detailFetched=false, without an extra row charge. |
| `maxItems` | Max results per input | integer | default `70`; 1–500 | Maximum delivered and billed rows per input, from 1 to 500; the default is 70 and the example uses 3. A combined ads-and-posts search shares this allowance; spending limits and any free-plan allowance also limit the whole run. |
| `cursor` | Continue from cursor | string | — | To get the next results of the same search, paste RUN_SUMMARY.nextCursor from an earlier run that stopped at its time limit and keep every other field the same. The site's own continuation object is pasted as JSON text. |

### Example input

**Example input**

```json
{
  "query": "shopify",
  "country": "FR",
  "includeDetails": false,
  "maxItems": 3
}
```

**Example input**

```json
{
  "adIds": [
    "1877939373541554"
  ],
  "country": "FR",
  "maxItems": 1
}
```

**Example input**

```json
{
  "contentType": "other_commercial",
  "creatorUsername": "creator.username",
  "country": "FR",
  "maxItems": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string | Row type | Row kind: ad, other_commercial, top_ad, suggestion or report. Each delivered row is one billed result. |
| `id` | string | ID | Identifier of the ad, post, ranked creative, suggestion or report metric. Together with rowType, it identifies the row. |
| `adId` | string \| null | Ad ID | Same as id. For an ad: https://library.tiktok.com/ads/detail/?ad_id= . |
| `country` | string \| null | Country | Market searched (ISO code). |
| `contentType` | string \| null | Content | Content category: ads, other_commercial, top_ads, suggestion or reports. |
| `dataSource` | string \| null | Source | Source label: ads_library_live, occ_live, top_ads_live, suggestion_live or reports_live. |
| `query` | string \| null | Search keyword | Keyword of the request. |
| `searchTerm` | string \| null | Searched text | Text actually searched: for ads the advertiser name, else the keyword; for posts the creator username (empty for the newest posts). |
| `advertiserSearchTerm` | string \| null | Advertiser searched | Advertiser name of the request. |
| `scrapedAt` | string \| null | Scraped at | When the row was read (ISO 8601). |
| `adTitle` | string \| null | Caption | Caption or text of the ad or post (not the advertiser name). |
| `status` | string \| null | Status | active, or unavailable when TikTok removed the ad. |
| `adType` | string \| null | Format | VIDEO, IMAGE, CAROUSEL, LIVE or SPARK; unknown codes are kept as sent. |
| `adSubject` | string \| integer \| null | Subject | Subject code the Library gives the ad. |
| `adVideoUrl` | string \| null | Video URL | Video file of the ad (signed URL, expires). |
| `adVideoCover` | string \| null | Video cover | Cover image of the video. |
| `adImageUrls` | array \| null | Image URLs | Images of an image or carousel ad (at most 50). |
| `adStartDate` | string \| null | First shown | First day shown (YYYY-MM-DD); for posts, the day posted. |
| `adEndDate` | string \| null | Last shown | Last day shown (YYYY-MM-DD). |
| `adImpressions` | string \| number \| null | Reach | Unique users reached, as the Library's range (for example 100K-200K); views for posts. |
| `advertiserName` | string \| null | Advertiser | Advertiser name; for posts, the creator's username. |
| `advertiserId` | string \| null | Advertiser ID | Advertiser business ID (detail). |
| `advertiserLocation` | string \| null | Advertiser country | Country where the advertiser is registered (detail). |
| `advertiserPaidForBy` | string \| null | Paid for by | Who paid for the ad (detail). |
| `advertiserTtUserId` | string \| null | Advertiser TikTok account | Advertiser's TikTok account when the Library names one (detail). |
| `landingPageUrl` | string \| null | Landing page | Where the ad sends people (detail). |
| `callToAction` | string \| null | Call to action | Button text of the ad (detail). |
| `advertisingObjective` | string \| null | Objective | Advertising objective (detail). |
| `auditStatus` | string \| null | Audit status | Library audit status code. |
| `sorAuditStatus` | string \| null | SoR audit status | Statement-of-reasons audit status code. |
| `rejectionInfo` | — | Removal reason | Why TikTok removed the ad, as the Library states it. |
| `adTotalRegions` | integer \| string \| null | Regions | Number of regions the ad was shown in (detail). |
| `adEstimatedAudience` | string \| number \| null | Target audience size | Estimated target audience range (detail). |
| `targetingByLocation` | array \| null | Targeted locations | Regions targeted (detail, at most 50). |
| `targetingByAge` | array \| null | Targeted ages | Age ranges targeted (detail). |
| `targetingByGender` | array \| null | Targeted genders | FEMALE, MALE, UNKNOWN (detail). |
| `targetingLanguages` | array \| null | Targeted languages | Languages targeted (detail). |
| `impressionsByRegion` | array \| null | Reach by region | Per region: {region, impressions, breakdowns[{age, gender, impressions}]} (detail, at most 50 regions). |
| `targetingDetails` | object \| null | Other targeting | Audience, interests, interactions, devices, spending power, when the Library shows them (detail). |
| `detailFetched` | boolean \| null | Details read | True when details were read for an ad or ranked creative. False also applies to posts, suggestions and reports, which do not receive ad-detail enrichment. |
| `creatorUsername` | string \| null | Creator | Creator username of a commercial post. |
| `brandNames` | array \| null | Brands | Brands the post discloses. |
| `contentLabel` | string \| null | Label | Commercial content label of the post. |
| `postedAt` | string \| null | Posted at | When the post was published (ISO 8601). |
| `videoViews` | string \| number \| null | Video views | Video views of the post. |
| `contentViews` | string \| number \| null | Views | Content views of the post. |
| `adImageUrlsCount` | integer \| null | Image count | Total images when more than 50. |
| `targetingByLocationCount` | integer \| null | Location count | Total targeted locations when more than 50. |
| `impressionsByRegionCount` | integer \| null | Region count | Total regions with reach when more than 50. |
| `rowTruncated` | boolean \| null | Row trimmed | true when breakdowns were dropped to keep the row under 200 KB. |
| `phones` | array | Phones | Always []: the Library shows no advertiser phone (see leadAbsences). |
| `emails` | array | Emails | Always []: the Library shows no advertiser email (see leadAbsences). |
| `address` | object \| null | Address | {street, unit, locality, region, postalCode, country, full}; only country, from the advertiser's registration (detail). |
| `geo` | object \| null | Geo | Always null: no coordinates. |
| `person` | object \| null | Person | Always null: the Library names no contact person. |
| `org` | object \| null | Organization | {name, id}: advertiser name and business ID. |
| `web` | object \| null | Web | {website, socials}: empty; a landing page is not the advertiser's own site. |
| `leadSource` | string \| null | Lead source | search, detail or entity: where the lead fields came from. |
| `leadReveal` | string \| null | Lead reveal | visible or absent. |
| `leadAbsences` | object \| null | Lead absences | Why each missing lead field is empty. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/tiktok-ads-intelligence.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `query` | ceramic kettle | proofing basket |
| `advertiserName` | Spring sale on ceramic mugs | Free shipping on starter kits |
| `adId` | 10481234 | 20489901 |
| `adTitle` | Spring sale on ceramic mugs | Free shipping on starter kits |
| `adType` | example | example |
| `adStartDate` | 2026-03-12T14:00:00Z | 2026-04-02T09:30:00Z |
| `adEndDate` | 2026-03-12T14:00:00Z | 2026-04-02T09:30:00Z |
| `adImpressions` | example | example |
| `country` | United States | United States |
| `contentType` | example | example |

Impression figures are disclosed ranges rather than exact counts or spending; advertiser contacts are excluded.

## Use it from Claude and Gemini

Not on the OpenData MCP server yet; Claude and Gemini can run `lentic_clockss/tiktok-ads-top-ads-actor` through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp).

**Prompt to collect data**

```text
Use the OpenData MCP server to collect TikTok Ad Creative Intelligence & Commercial Library data. Request: Keyword or brand: nike; Country the ads were shown in: France. Return up to 20 rows (one row per entity) as a table with these columns: advertiserName, adId, adTitle, adType, adStartDate, adEndDate, adImpressions, country, contentType. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of TikTok Ad Creative Intelligence & Commercial Library (10 columns, one row per entity). Sort by ad start date to compare when campaigns began. Filter by advertiser to compare its ads in one country. Compare disclosed impression ranges for similar ad types. Use only the values in the file and point out empty columns instead of guessing. Note: Impression figures are disclosed ranges rather than exact counts or spending; advertiser contacts are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/tiktok-ads-top-ads-actor` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~tiktok-ads-top-ads-actor/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "shopify", "country": "FR", "includeDetails": false, "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/tiktok-ads-top-ads-actor` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/tiktok-ads-top-ads-actor",
  "input": {
    "query": "{{Search keyword}}",
    "country": "FR",
    "includeDetails": false,
    "maxItems": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.0015 per delivered row (Free plan) plus a $0.005 start event per GB of memory.

### How much does it cost to scrape TikTok?

Pricing is pay-per-event. At the default 512 MB memory, the run start costs $0.005: start events have a one-event minimum, with one event per GB. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.0015 | $1.50 |
| Starter | $0.005 | $0.00135 | $1.35 |
| Scale | $0.005 | $0.0012 | $1.20 |
| Business | $0.005 | $0.00105 | $1.05 |
| Platinum | $0.005 | $0.00105 | $1.05 |
| Diamond | $0.005 | $0.00105 | $1.05 |

`maxItems` defaults to 70 per input. A keyword, advertiser, creator or combined search is one input; each direct ad ID is a separate input. Larger searches continue through available results, up to the requested limit. The allowance is a ceiling, not a guarantee of that many matches.

Free-plan access has a 10-run trial and a separate total-row allowance. Check `RUN_SUMMARY.freeTierMaxResults` for the allowance reported for the run. The whole run is also bounded by **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: one search delivering 10 rows costs `10 × $0.0015 + $0.005 = $0.020` at 512 MB. Suggestions and reports use the same row charge. A run with no delivered rows has no row charge, but the start fee still applies.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **3,333 rows** at `$0.0015` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Only the 32 selectable European countries are covered, not the United States or other non-European markets, and future dates are rejected.
- An empty date window uses the last 30 days; industry, objective, creative format and language are not form filters.
- Exact spending, private Ads Manager access, custom audiences, pixel information, phone numbers and emails are excluded.
- You can order 1 to 100,000 rows, without a TikTok account.

- Library coverage is regional; Top Ads is a selected ranking, not every campaign.
- Top Ads keyword filtering may stop before examining the entire ranking. Library searches offer no sorting input.
- Detail availability and targeting coverage are not guaranteed. Video URLs can expire.
- Phone numbers and emails remain empty. A landing page is not treated as a verified advertiser website.
- Nested lists are limited to 50 entries; long text and large breakdowns can be shortened.
- Date filters apply to Library searches; Top Ads uses `period` instead.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the TikTok ads file?**

Each row describes an ad with its advertiser, title and ad type. You can compare start and end dates to see when it ran. Disclosed impression ranges describe how often it was shown, usually as a band rather than an exact count. The country and landing-page link help you review where the ad appeared and where it leads.

**How do I search TikTok ads for a brand and country?**

Enter a search keyword or an advertiser brand name and the country the ads were shown in, one of the EU and EEA countries, Switzerland or the United Kingdom, for example skincare in Germany, then choose the row count. You can also limit the ads to a date window with Ads shown from and Ads shown until; the last 30 days are used when you leave it empty.

**Does the TikTok ads export include ad spend?**

No. Public transparency pages report ranges of ad views and ad content, not spending. Private Ads Manager accounts, custom audiences and website-visitor tracking details are not accessed; advertiser and payer names are shown as published, without phone numbers or emails. Only the public TikTok Commercial Content Library is read, without a TikTok account. An order can ask for 1 to 100,000 rows.

**Can I benchmark TikTok ads in one product category?**

Yes. Order a category keyword in a country, such as skincare in France, and compare advertisers, ad types and disclosed impression ranges. For brand monitoring, enter a competitor’s brand name instead and compare the ads returned for that search.

**When is a TikTok ads order delivered?**

The ads are collected from public TikTok pages after your payment, so the file shows the ads listed at that time. Most orders arrive within 24–48 hours and every order within 72 hours of payment; the file is downloaded from the order page. If the search finds fewer ads than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape TikTok?**

The Actor reads public content. You are responsible for TikTok's terms and applicable data-protection law. Processing personal data requires a lawful basis; public visibility alone does not authorize every use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxItems accepts 1–500 per input. Available matches, the run's spending limit and any free-plan allowance can reduce delivery. A direct ad ID identifies one ad, not hundreds of additional ads.

**Why are some fields empty?**

TikTok may omit them, details may be disabled, or the detail read may fail. detailFetched: false means those rows retain search-card data. Top Ads labels do not guarantee verified advertiser identity.

**Which countries are covered?**

Library modes cover the 27 EU countries, Iceland, Liechtenstein, Norway, Switzerland and the UK. Top Ads adds markets such as the US, Canada, Japan and Brazil. Select a country offered in the input form; availability varies.

**Why does a keyword not find creator posts?**

Commercial posts use exact creator usernames, not keyword search. Select other_commercial and fill creatorUsername , or clear both the username and ad search terms for newest posts.

**How do I continue an earlier search?**

When RUN_SUMMARY.nextCursor is non-null, paste it into cursor and keep the same search settings. A cursor is not guaranteed: completed searches have none, and a charge-limited delivery can withhold it to avoid skipping undelivered rows. From 2026-11-23 cursor is a text field: paste nextCursor as it is; the site's own continuation object is pasted as JSON text.

## Related social media & ads sources

- [Douban Films, Books & Music | Ratings, Genres & Synopses](douban-com.md)
- [Facebook Ad Library Public Ads Database](facebook-com.md)
- [Google Ads Transparency Creatives | Headlines & Formats](google-ads-transparency-vn.md)
- [Hacker News feed | Ask, Show, Jobs](hackernews-com.md)
- [IMDb Film & TV Titles | Ratings, Votes, Genres & Cast](imdb-com.md)
- [Nextdoor Local Businesses | Phones, Addresses & Categories](nextdoor-com.md)
- [Public Telegram Channel Posts | Views, Forwards & Reactions](telegram-com.md)
- [Reddit posts | subreddit and score](reddit-com.md)
- [TikTok Hashtag Videos | Plays, Likes & Sound Titles](tiktok-com.md)
- [YouTube Shorts | Views, Channels & Video Links](youtube-shorts-scraper.md)
- [YouTube Videos | Views, Length & Channels](youtube-research-scraper.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
