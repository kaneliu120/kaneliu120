# Google Ads Transparency Creatives | Headlines & Formats

**Google 广告透明度中心素材｜标题与格式**

Social media & ads / 社媒与广告 · Source: pages and data you supply · Full web page: [https://kaneliu120.github.io/datasets/google-ads-transparency-vn/](https://kaneliu120.github.io/datasets/google-ads-transparency-vn/)

A spreadsheet of ad creatives shown in the public Google Ads Transparency Center for a domain or advertiser, in one region or worldwide, one row per creative.

| | |
|---|---|
| Coverage | Collect Google Ads Transparency Center creatives by domain or advertiser across 237 regions. Export ad formats, dates, previews, and available destinations; pay per delivered creative row. |
| Collection modes | Domain search, Advertiser search, Political-advertiser search |
| Row contract | 1 row = 1 entity. Each row is one public ad from the Google Ads Transparency Center. |
| Output fields | 52 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/google-ads-transparency) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/google-ads-transparency?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/google-ads-transparency) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/google-ads-transparency.csv) |
| Apify Store | [Apify Actor google-ads-transparency-center-vn](https://apify.com/lentic_clockss/google-ads-transparency-center-vn) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source google-ads-transparency-vn)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/google-ads-transparency-vn/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/google-ads-transparency.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/google-ads-transparency-vn.md) |
| Web page | [https://kaneliu120.github.io/datasets/google-ads-transparency-vn/](https://kaneliu120.github.io/datasets/google-ads-transparency-vn/) |

## Overview

You get a file with one row per ad, read from public Google Ads Transparency Center pages.

You can see the verified advertiser name, your search and region, with individual names possible for personal ad accounts. You can compare headlines and ad formats, and see the reported range of search result counts and any warnings. You get links to the ad previews and the pages they point to, with details left empty if the Center does not publish them.

Coverage spans 56 selectable countries or All regions worldwide.

### What the file contains

- **Advertisers and your search.** You can see the verified advertiser name, your search and region, with individual names possible for personal ad accounts.
- **Ad text and formats.** You can compare headlines and ad formats, and see the reported range of search result counts and any warnings.
- **Ad previews and destinations.** You get links to the ad previews and the pages they point to, with details left empty if the Center does not publish them.

### What does Google Ads Transparency Center Scraper do?

Google Ads Transparency Center Scraper collects public ad records from `adstransparency.google.com`. Use it to monitor competitors, compare creative formats, or maintain an advertiser's ad inventory. Each paid row represents one creative, not one advertiser or one search page.

- **Domain search:** find ads pointing to a website using `targets[].searchMode: "domain"`.
- **Advertiser search:** supply an advertiser name or `AR` ID with `searchMode: "advertiser"`.
- **Political-advertiser search:** use `searchMode: "political"` with a supported region.
- **Enrichment:** creative details, preview content, and advertiser information are enabled by default for up to eight rows per target.

### What data can you extract from Google Ads Transparency Center?

Creative rows use `rowType: "creative"`. Empty fields mean the value was unavailable or not retrieved; they are not estimates.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Type of paid row | `creative` |
| `id` | Creative identifier used to remove duplicates | `CR11832615049141157889` |
| `creativeId` | Google's creative ID | `CR11832615049141157889` |
| `advertiserId` | Google's advertiser ID | `AR06152299239998226433` |
| `advertiserName` | Advertiser name supplied by Google | `Example Company` |
| `advertiserCountryRaw` | Regulatory country from advertiser lookup | `null` |
| `region` | Collection filter, not an advertiser address | `VN` |
| `searchMode` | Search that produced the row | `domain` |
| `searchValue` | Domain, advertiser name, or ID searched | `tiki.vn` |
| `targetLabel` | Your optional grouping label | `Domain monitoring` |
| `formatLabel` | Creative's own format | `video` |
| `previewUrl` | Link to the creative preview | `null` |
| `previewImageUrl` | Image supplied with the search result | `null` |
| `detailUrl` | Creative's Transparency Center page | `https://adstransparency.google.com/advertiser/AR06152299239998226433/creative/CR11832615049141157889` |
| `firstShown` | First shown date in ISO-8601 format | `2026-08-01T19:48:31+00:00` |
| `lastShown` | Last shown date in ISO-8601 format | `2026-10-13T11:45:09+00:00` |
| `headline` | Ad headline, when present | `null` |
| `description` | Ad text, when present | `null` |
| `destinationUrl` | Final advertiser destination from preview content | `null` |
| `redirectUrl` | Click redirect, separate from the final destination | `null` |
| `videoId` | Video identifier from preview content | `Zk6YniKMwvo` |
| `variantCount` | Number of detail variants, or null if not retrieved | `3` |
| `variants` | Up to 50 variant records | `[]` |
| `resultCountLower` | Lower bound of the query's result-count range | `"700"` |
| `resultCountUpper` | Upper bound of the query's result-count range | `"800"` |
| `org` | Advertiser identity and optional country or D-U-N-S number | `{"name":"Example Company","id":null,"country":null}` |
| `web` | Destination website and related web fields | `{"website":null,"socials":[]}` |
| `leadAbsences` | Reasons contact or destination fields are empty | `{}` |
| `warnings` | Missing enrichment or search warnings | `["enrichment_skipped_budget"]` |
| `scrapedAt` | Time the row was collected | `2026-10-13T12:27:10+00:00` |

`platforms` and `creativeFormats` record the search filters, not a creative's individual placements. Use `formatLabel` for its format. `firstShownRaw` and `lastShownRaw` preserve source timestamps, commonly Unix seconds as strings.

The current output leaves `phones` and `emails` empty, postal `address` fields null, and `geo` and `person` null. It does not infer contacts from advertiser IDs. `org.country` is regulatory information, not a postal address. `leadSource`, `leadReveal`, and `leadAbsences` describe availability. `runId` identifies the delivering run.

### How to scrape Google Ads Transparency Center

1. Open Google Ads Transparency Center Scraper in Apify Console. A free Apify account is enough to try it.
2. Fill `targets` with one domain or advertiser. Leave the other fields at their defaults initially.
3. Set `maxResults` to `5` and review **Maximum cost per run**.
4. Click **Start** and wait for the run to finish.
5. Download the dataset or read it through the API.

An empty input `{}` starts the `shopee.vn` example in `VN`, limited to three billable rows; `INPUT_REPORT` marks it as an example. Filters set with an empty target also apply to the example.

#### Domain search

Set `searchMode` to `domain` and `searchValue` to a domain such as `shopee.vn`. A URL on that domain also works: its scheme, path, and leading `www.` are removed. A bare domain string in `targets` selects this mode automatically.

#### Advertiser search

Set `searchMode` to `advertiser` and provide a name or `AR` ID. Bare `AR` IDs and other non-domain strings are recognized as advertiser targets. Name search selects an exact name match when available; otherwise it selects the first suggestion. Check the returned identity, or use an ID to avoid ambiguity.

#### Political-advertiser search

Set `searchMode` explicitly to `political`, provide the advertiser name or ID, and set `region` to `US`, `GB`, `DE`, `FR`, `CA`, or `AU`. Do not leave the default `VN` for this mode. Preview destination decoding and advertiser-country lookup are skipped for political targets.

### What you can do with it

- Filter by ad format to compare text, image or video ads.
- Count ads by landing page to compare where they send people.
- Compare headlines for ads from the same advertiser.

### Why use this Google Ads Transparency Center scraper?

- **Pay per creative row.** Searches and optional fields do not create extra creative charges.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Several inputs per run.** Mix domains and advertisers; duplicate targets are removed, and creative IDs are deduplicated before delivery.
- **Visible missing data.** Warnings distinguish absent content from skipped or failed enrichment.
- **No proxy setup.** You do not need to set up proxies or supply a Google Ads account.
- **Reusable exports.** Keep IDs and collection dates to compare inventories over time.

## 中文说明

每条是 Google 广告透明度中心的一则公开广告。填写“域名或广告主名称”，选择“地区”或“全部地区”，还可选择“广告格式”和“广告展示所在的 Google 服务”。

你会得到一份文件，每条是一则广告，来自 Google 广告透明度中心的公开页面。

你可以查看已认证的广告主名称、你的搜索内容和地区；个人广告账户可能显示个人姓名。你可以比较广告标题和格式，查看中心报告的搜索结果数量范围和警告。文件提供广告预览链接和广告指向的页面链接，中心未公布的信息保持为空。

覆盖 56 个可选国家，也可选“全部地区”查看全球。

- **广告主与搜索内容**：你可以查看已认证的广告主名称、搜索内容和地区；个人广告账户可能显示个人姓名。
- **广告文字与格式**：你可以比较广告标题和格式，查看中心报告的搜索结果数量范围和警告。
- **广告预览与目标页面**：你会得到广告预览和广告指向的页面链接，中心未公布的信息保持为空。

**用法**

- 按广告格式筛选，比较文字、图片或视频广告。
- 按广告指向的页面统计广告数量，比较访问者被引向哪里。
- 比较同一广告主的不同广告标题。

**限制**

- 覆盖 56 个可选国家的公开广告，也可选“全部地区”查看全球。
- 选择“网站域名”时，只填域名本身，不带 https:// 或路径。
- 不披露投放花费、出价策略和受众定向分组；绝不包含电话号码和邮箱。
- 可订购 1 至 100,000 条；匹配广告较少时返回的条数也会较少。

## Input parameters

All 18 parameters of the Apify Actor `lentic_clockss/google-ads-transparency-center-vn` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `targets` | Targets | array | — | Each target is an object {searchMode, searchValue, targetLabel?}; a plain URL/domain string is also accepted and read as a domain target. |
| `region` | Region | string | default `"VN"` | Choose one of 237 supported two-letter country or territory codes, or anywhere for ordinary searches. Political searches require US, GB, DE, FR, CA, or AU. |
| `maxResults` | Max results per target | integer | 1–1000 | Maximum delivered and billed creative rows per distinct target, subject to your maximum total charge; an explicit page limit can produce max_pages_reached warnings in the run summary. Free-plan users are limited to 200 rows per run and 10 runs of this Actor. |
| `maxCreativesPerTarget` | Max creatives per target | integer | 1–1000 | Optional smaller row limit for each target. The smaller of this value and maxResults applies. |
| `includeCreativeDetails` | Include creative details | boolean | default `false` | Add creative details and variants for up to maxEnrichments rows per target. Requires enrichDetails to be true. |
| `enrichDetails` | Enrich advertiser and creative details | boolean | default `false` | Master switch for includeCreativeDetails, includeVariantContent, and includeAdvertiserLookup; false disables all three. When enabled, their lookups apply to at most maxEnrichments rows per target. |
| `includeVariantContent` | Include variant content | boolean | default `false` | Read available preview text, images, video information, and destination links for up to maxEnrichments rows per target. Requires enrichDetails to be true; political targets skip destination decoding. |
| `includeAdvertiserLookup` | Include advertiser lookup | boolean | default `false` | Add advertiserCountryRaw, org.country, and org.verified when available for enriched rows. Requires enrichDetails to be true; political targets skip this lookup. |
| `maxEnrichments` | Max enriched rows | integer | default `8`; 0–1000 | Maximum rows per target that receive creative details, preview content, and advertiser lookup across the whole collection. Later rows remain billable search rows with enrichment_skipped_budget and null variantCount; increasing maxEnrichments can slow the run. |
| `includeDunsMapping` | Include DUNS mapping | boolean | default `false` | Add a D-U-N-S number to org.duns when a matching advertiser record is available. Political targets also attempt this mapping without enabling this option. |
| `includeRawJson` | Include raw JSON | boolean | default `false` | Keep raw search, creative, and advertiser data on each row. This does not enable additional lookups. |
| `requestTimeoutSecs` | Request timeout seconds | number | default `30`; 1–120 | Maximum seconds to wait for an individual request. This is separate from the overall run timeout. |
| `maxPagesPerTarget` | Max pages per target | integer | 1–50 | Limit search pages per target, with up to 40 creatives per page. If omitted, allow ceil(min(maxResults, maxCreativesPerTarget)/40) + 1 pages, ignoring an unset maxCreativesPerTarget and capped at 50; an explicit limit can cause max_pages_reached in the run summary. |
| `creativeFormats` | Creative formats | array | default `[]` | Choose text, image, and/or video ads. Leave empty to include all three formats. |
| `platforms` | Ad platforms | array | default `[]` | Choose YouTube, Search, Display, Shopping, Maps, and/or Play. Leave empty to include all six platforms. |
| `strictErrors` | Strict errors | boolean | default `false` | Stop on creative, advertiser, or preview lookup errors instead of keeping rows with warnings. |
| `workerBaseUrl` | Developer testing only | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "targets": [
    {
      "searchMode": "domain",
      "searchValue": "shopee.vn"
    }
  ],
  "region": "VN",
  "maxResults": 5
}
```

**Example input**

```json
{
  "targets": [
    {
      "searchMode": "advertiser",
      "searchValue": "Nike"
    }
  ],
  "region": "US",
  "creativeFormats": [
    "video"
  ],
  "platforms": [
    "youtube"
  ],
  "maxResults": 5
}
```

**Example input**

```json
{
  "targets": [
    {
      "searchMode": "political",
      "searchValue": "Biden"
    }
  ],
  "region": "US",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  |  |
| `id` | string |  |  |
| `runId` | string \| null |  | Apify run ID of the Actor run that delivered this row; null only when no run ID is available (local runs). |
| `region` | string |  | Transparency Center collection filter, not an advertiser postal address. |
| `searchMode` | string |  | The search type: domain, advertiser, or political. Political searches return creative rows without spending or impression totals. |
| `searchValue` | string |  |  |
| `targetLabel` | string \| null |  |  |
| `advertiserId` | string \| null |  |  |
| `advertiserName` | string \| null |  |  |
| `advertiserCountryRaw` | string \| null |  | Regulatory advertiser country when the optional advertiser lookup succeeds. |
| `creativeId` | string \| null |  |  |
| `detailUrl` | string |  |  |
| `dedupeKey` | string |  |  |
| `previewUrl` | string \| null |  |  |
| `previewImageUrl` | string \| null |  | Image source from the search result's inline preview (archived image creatives); comes with the search page, so it is filled on every row, enriched or not. null when the search result has no inline image. |
| `formatCode` | integer \| null |  |  |
| `formatLabel` | string \| null |  | Creative format: text, image, video, or unknown(code) for an unrecognized format. |
| `firstShownRaw` | string \| integer \| null |  | Unix epoch seconds as string (source value), e.g. "1785613711"; older payloads may carry an integer or nested {1:sec,2:nanos}. Use firstShown for an ISO date. |
| `lastShownRaw` | string \| integer \| null |  | Unix epoch seconds as string (source value), e.g. "1785613711"; older payloads may carry an integer or nested {1:sec,2:nanos}. Use lastShown for an ISO date. |
| `firstShown` | string \| null |  | ISO-8601 normalized firstShownRaw. |
| `lastShown` | string \| null |  | ISO-8601 normalized lastShownRaw. |
| `resultCountLower` | integer \| string \| null |  | Lower bound of the source's total-results range for the query, as the source gives it (usually a numeric string such as "700"; cast before comparing). Shared across all rows of the search page, not per-creative. |
| `resultCountUpper` | integer \| string \| null |  | Upper bound of the source's total-results range for the query, as the source gives it (usually a numeric string such as "800"; cast before comparing). Shared across all rows of the search page, not per-creative. |
| `variantCount` | integer \| null |  | Number of variants in the creative detail. null = no creative detail for this row: beyond maxEnrichments (warning enrichment_skipped_budget), skipped before the deadline (warning enrichment_skipped_deadline), includeCreativeDetails=false, the detail lookup failed (warning 'creative detail lookup failed ...'), detail lookups were stopped for the rest of the run after rate limiting or blocking (warning enrichment_disabled:...), or the row was rebuilt without enrichment after an error (warning row_enrichment_failed:...). |
| `variants` | array |  |  |
| `headline` | string \| null |  |  |
| `description` | string \| null |  |  |
| `destinationUrl` | string \| null |  | Final advertiser destination when present in available preview content; the destination website is not crawled. |
| `visibleUrl` | string \| null |  |  |
| `redirectUrl` | string \| null |  | Google click transport URL, kept separate from the final destination. |
| `videoId` | string \| null |  |  |
| `channelName` | string \| null |  |  |
| `channelIcon` | string \| null |  |  |
| `scrapedAt` | string |  |  |
| `rawSearchCreativesJson` | object \| array \| string \| number \| boolean \| null |  |  |
| `rawCreativeJson` | object \| array \| string \| number \| boolean \| null |  |  |
| `rawAdvertiserJson` | object \| array \| string \| number \| boolean \| null |  |  |
| `variantParseSource` | string \| null |  |  |
| `warnings` | array |  |  |
| `platforms` | array |  | Search filter applied to this run (request echo; all platforms when no filter was set), not the creative's own platforms. |
| `creativeFormats` | array |  | Search filter applied to this run (request echo; all formats when no filter was set), not the creative's own format — use formatLabel for that. |
| `phones` | array |  | Empty in the current output because advertiser phone numbers are not extracted. |
| `emails` | array |  | Empty in the current output because advertiser contact emails are not extracted. |
| `address` | object |  | Advertiser postal address. unit is the street or door number; regulatory country is not copied here. |
| `geo` | object \| null |  | Null in the current output; advertiser coordinates are not extracted. |
| `person` | object \| null |  | Null in the current output; individual advertiser contacts are not extracted. |
| `org` | object \| null |  | Advertiser identity from Search and optional advertiser lookup data. |
| `web` | object |  | Available advertiser destination fields from creative previews. The socials list is empty in the current output. |
| `leadSource` | string |  | Surface that produced the lead. |
| `leadReveal` | string |  | How the lead was disclosed. |
| `leadAbsences` | object |  | Per-field honest reason for unavailable or unverified lead values. |
| `quality` | object |  | Row-quality declarations: inferredFields lists fields whose value repeats the request (region is the collection filter, not a creative's geo). Reasons for empty lead fields are in leadAbsences; no field is marked not_present. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/google-ads-transparency.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `region` | TX | TX |
| `searchMode` | example | example |
| `searchValue` | example | example |
| `targetLabel` | example | example |
| `advertiserName` | Spring sale on ceramic mugs | Free shipping on starter kits |
| `creativeId` | 10481234 | 20489901 |
| `headline` | Spring sale on ceramic mugs | Free shipping on starter kits |
| `destinationUrl` | https://adstransparency.google.com/?id=10481234 | https://adstransparency.google.com/?id=20489901 |
| `previewUrl` | https://adstransparency.google.com/?id=10481234 | https://adstransparency.google.com/?id=20489901 |
| `formatCode` | example | example |

Details the Transparency Center leaves empty stay empty in the file; phone numbers and emails are never included.

## Use it from Claude and Gemini

Not on the OpenData MCP server yet; Claude and Gemini can run `lentic_clockss/google-ads-transparency-center-vn` through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp).

**Prompt to collect data**

```text
Use the OpenData MCP server to collect Google Ads Transparency Creatives data. Request: Search by: Website domain; Domain or advertiser name: nike.com; Region: United States. Return up to 20 rows (one row per entity) as a table with these columns: region, searchMode, searchValue, targetLabel, advertiserName, creativeId, headline, destinationUrl, previewUrl, formatCode. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Google Ads Transparency Creatives (10 columns, one row per entity). Filter by ad format to compare text, image or video ads. Count ads by landing page to compare where they send people. Compare headlines for ads from the same advertiser. Use only the values in the file and point out empty columns instead of guessing. Note: Details the Transparency Center leaves empty stay empty in the file; phone numbers and emails are never included.
```

## n8n, Clay and Make

All three run `lentic_clockss/google-ads-transparency-center-vn` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~google-ads-transparency-center-vn/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"targets": [{"searchMode": "domain", "searchValue": "shopee.vn"}], "region": "VN", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/google-ads-transparency-center-vn` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/google-ads-transparency-center-vn",
  "input": {
    "targets": [
      "{{Targets}}"
    ],
    "region": "VN",
    "maxResults": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.001 per delivered row (Free plan).

### How much does it cost to scrape Google Ads Transparency Center?

The Actor uses pay-per-event pricing with tiered volume discounts across Apify plans. One `result-item` event is charged for each delivered creative row ($0 start fee). Platform usage is included in these prices.

| Apify plan | Start fee | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0 | $0.001 | $1.00 |
| Starter | $0 | $0.0009 | $0.90 |
| Scale | $0 | $0.0008 | $0.80 |
| Business | $0 | $0.0007 | $0.70 |
| Platinum | $0 | $0.0007 | $0.70 |
| Diamond | $0 | $0.0007 | $0.70 |

Higher Apify plans receive automatic volume discounts down to **$0.70 per 1,000 rows** on Business, Platinum, and Diamond. Example at the default **1024 MB** memory: five delivered rows on the Free plan cost `5 × $0.001 = $0.005` in row charges.

`maxResults` defaults to 70 per distinct target (maximum 1,000) and is a ceiling: `maxCreativesPerTarget`, available ads, deduplication, and page limits can reduce the result. Free-plan runs are capped at 200 rows and 10 runs of this Actor. The run also stops at **Maximum cost per run** (`maxTotalChargeUsd`).

- The Apify Free plan includes **$5.00** in monthly usage credit (about **4,999 rows** at `$0.001` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Coverage is public ads across 56 selectable countries or All regions worldwide.
- For Website domain, enter a bare domain without https:// or a path.
- Spending, bidding strategies and audience targeting groups are not disclosed; phone numbers and emails are never included.
- You can request 1 to 100,000 rows; fewer arrive if fewer ads match.

- Advertiser-name searches do not enumerate every matching advertiser. Check the selected ID.
- The Actor does not crawl advertiser landing pages or extract contacts from those websites.
- A preview image can be available without enrichment; a final destination URL may still be missing.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Google Ads Transparency file?**

Each row describes one ad, with its verified advertiser name, headline and format. You can see your search and region, the reported range of result counts and any warnings. Links open the ad preview and its landing page. Details the Center leaves empty stay empty.

**How do I search Google Ads Transparency by domain and region?**

Under Search by choose Website domain or Advertiser, then enter a bare domain such as example.com, or the advertiser name as the Transparency Center shows it, in Domain or advertiser name. Pick a Region, for example Vietnam, or All regions for worldwide. Ad formats (Text, Image, Video) and Google services where the ads were shown, such as YouTube or Google Search, are optional filters.

**Is Google Ads Transparency data limited to one country?**

No. You can choose from 56 countries under Region, or All regions for worldwide; Vietnam is only an example. The file covers public ads on guest-visible pages. Advertiser spend, bidding strategies and audience targeting segments are not included, and no private phone or email is given. An order can ask for 1 to 100,000 rows.

**Can I list only the YouTube video ads of one advertiser?**

Yes. Choose Advertiser under Search by, enter the advertiser name, pick a Region or All regions, and tick Video under Ad formats and YouTube under Google services where the ads were shown. The rows then show each ad’s headline, landing page and preview link, so you can review a competitor's video ads and where they send traffic. The same order shape works for a domain, such as example.com with Vietnam as the Region.

**When is a Google Ads Transparency order delivered?**

The ads are read from the public Transparency Center pages after your order is paid. Most files arrive within 24–48 hours and the latest delivery time is 72 hours after payment; you download the file from the order page. If fewer ads match than the rows you bought, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Google Ads Transparency Center?**

The Actor collects public transparency data, not private account records. You are responsible for complying with applicable terms and data-protection law, including a lawful basis for processing personal data.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request up to 1,000 creative rows per target, subject to the run's cost and free-plan limits. Search pages contain up to 40 creatives. Automatic pagination allows a spare page for short results; an explicit page cap can produce max_pages_reached warnings in the run summary.

**Why are some fields empty?**

Google may not expose them, enrichment may be disabled, or the row may exceed maxEnrichments . Lookups can also fail or be skipped near a time limit. Check warnings and leadAbsences .

**Does this only collect ads in Vietnam?**

No. VN is the default. Ordinary searches accept 237 mapped country and territory codes plus anywhere , although coverage varies.

**Can I filter by ad format and platform?**

Yes. Set creativeFormats and platforms , or leave them empty for all supported values.

**Does it return spending, impressions, or private campaign data?**

No. Spending, impressions, conversions, and private account targeting settings are not output fields. Political mode does not change that limitation.

## Related social media & ads sources

- [Douban Films, Books & Music | Ratings, Genres & Synopses](douban-com.md)
- [Facebook Ad Library Public Ads Database](facebook-com.md)
- [Hacker News feed | Ask, Show, Jobs](hackernews-com.md)
- [IMDb Film & TV Titles | Ratings, Votes, Genres & Cast](imdb-com.md)
- [Nextdoor Local Businesses | Phones, Addresses & Categories](nextdoor-com.md)
- [Public Telegram Channel Posts | Views, Forwards & Reactions](telegram-com.md)
- [Reddit posts | subreddit and score](reddit-com.md)
- [TikTok Ad Creative Intelligence & Commercial Library](tiktok-ads-com.md)
- [TikTok Hashtag Videos | Plays, Likes & Sound Titles](tiktok-com.md)
- [YouTube Shorts | Views, Channels & Video Links](youtube-shorts-scraper.md)
- [YouTube Videos | Views, Length & Channels](youtube-research-scraper.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
