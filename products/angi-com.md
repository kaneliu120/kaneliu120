# Angi Contractors | Ratings, Review Counts & Award Flags

**Angi 家居服务商｜评分、评价数与获奖标记**

Local business / 本地商家 · Source: angi.com · Full web page: [https://kaneliu120.github.io/datasets/angi-com/](https://kaneliu120.github.io/datasets/angi-com/)

The home-service contractors Angi shows for your trade and US city or ZIP code, delivered as a CSV file with ratings, review counts and award flags.

| | |
|---|---|
| Coverage | Angi contractor listings, ratings, reviews and home project cost guides across US and international markets, one row per entity. |
| Collection modes | US contractor search, Project cost guide, Profiles, company pages and international modes |
| Markets (8) | United States (angi.com), Canada (HomeStars), United Kingdom (MyBuilder), Germany (MyHammer), Austria (MyHammer), France (Travaux), Netherlands (Werkspot), Italy (Instapro) |
| Row contract | 1 row = 1 entity. Each row is one contractor from public Angi search results, with trade details and ratings to compare. |
| Output fields | 58 documented; free sample has 35 columns, collected 2026-11-27 |
| Order size | 1–20,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/angi-contractors) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/angi-contractors?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/angi-contractors) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/angi-contractors.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/angi-com/openapi.json) |
| Apify Store | [Apify Actor angi-scraper](https://apify.com/lentic_clockss/angi-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/angi-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Local and Home Services Data team)](https://rapidapi.com/opendata-best-local-and-home-services-data/api/angi-us-contractors-and-cost-guides) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-angi-com.opendata.best/s/angi-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source angi-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/angi-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/angi-contractors.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/angi-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/angi-com/](https://kaneliu120.github.io/datasets/angi-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/angi-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/angi-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per contractor, read from public Angi search results in the United States. You can compare companies offering your chosen trade in a city or ZIP code.

You can see what each company does and read its description and business highlights when provided. Ratings and review counts help you compare reputation. The file marks Super Service Award holders. Other award details appear when the site shows them and can be empty. Location details and the ZIP searched help you group contractors by area. Profile links let you review companies, and contact notes explain whether phone details are visible, hidden behind sign-in or absent.

### What the file contains

- **Companies and services.** You can see contractor names and trades, with descriptions and business highlights when provided.
- **Ratings and awards.** You get ratings, review counts and a mark for Super Service Award holders; other award details appear if listed and can be empty.
- **Locations and profile links.** You get the ZIP searched and profile links, plus city, state and street address if published.
- **Contact availability.** Phone numbers are usually empty because Angi hides them from guests, and the file explains whether contacts are visible, hidden or absent.

### What does Angi Scraper do?

Angi Scraper reads public information from Angi.com, formerly Angie's List. Available fields depend on the page; a mode does not guarantee the source will make that page accessible.

- **US listings:** `search` (default, fast) takes a trade name plus a location; `nearme` lists a service by ZIP.
- **Cost guides:** `cost-guide` returns project price ranges for a task and ZIP.
- **Profiles and company pages:** `detail`, `contact` and `about` return available public information. US profile reviews become separate rows when present.
- **International pages:** `intl-list` and `intl-detail` cover HomeStars (`ca`), MyBuilder (`uk`), MyHammer (`de`, `at`), Travaux (`fr`), Werkspot (`nl`) and Instapro (`it`); `homestars` is a Canadian profile mode.
- **Reference rows:** `catalog` returns public metadata; `sitemap` lists URLs without fetching the profiles.
- **Optional detail enrichment:** `enrichDetails` is off by default; direct profile collection can include review rows without it.

### What data can you extract from Angi?

Fields vary by `kind`; the tables show the useful ones.

#### Contractor rows: `search`, `nearme`, `detail`, `intl-list`, `intl-detail`

| Field | Description | Example |
| --- | --- | --- |
| `kind` | Collection type | `search` |
| `name` | Business display name | `Example Plumbing` |
| `url` | Canonical profile link | `https://www.angi.com/companylist/us/ny/new-york/example-reviews-12345.htm` |
| `address` | Published street, locality, region, postal code and country | `{"locality":"New York"}` |
| `phones` | Phone entries; empty for US contractors unless `wantsPhone` discloses a shared call-tracking number | `[]` |
| `phoneSource` | Phone provenance; `shared_tracking` means an Angi call-tracking number, not the contractor's direct line | `shared_tracking` |
| `phoneIsDirect` | Whether the number dials the business directly; `false` for tracking numbers | `false` |
| `description` | Business self-description | `Licensed plumbing contractor` |
| `grade` | Angi letter grade | `A` |
| `gpa` | Angi numeric grade | `3.79` |
| `businessHighlights` | Public badges (e.g. Family Owned, Emergency Services) | `[{"name":"EmergencyServices"}]` |
| `logo` | Business logo object when published | `{"url":"https://..."}` |
| `rating` | Rating on the source's scale | `4.8` |
| `reviewCount` | Published review total | `42` |
| `reviewsId` | Number from a US profile URL | `12345` |
| `serviceProviderId` | US search identifier, distinct from `reviewsId` | `67890` |
| `ratingRaw` | Original international profile rating | `8` |
| `ratingScale` | Explicit international rating scale | `{"bestRating":10,"worstRating":1}` |
| `leadAbsences` | Reasons contact fields are missing | `{}` |
| `servicesOffered` | Services listed on a US profile | `["Drain cleaning"]` |
| `amenities` | Features listed on a US profile | `["Free estimates"]` |
| `ssa` | Super Service Award flag | `true` |

Join US rows by canonical profile URL or `reviewsId`, not `serviceProviderId`. An international rating without a confirmed scale can have `rating: null` while retaining `ratingRaw`.

Set `wantsPhone` to request the US gateway contact block: full-page requests attach a `phones` entry with `phoneSource: "shared_tracking"` and `phoneIsDirect: false`; smaller requests leave `phones` empty.

`intl-catalog` with an international `market` (`ca`, `uk`, `fr`, `nl`, `de`) lists service categories (`entityType: "service"`); `intl-service-pro` lists ServicePro merchants (`entityType: "servicePro"`), with `serviceProSlug` for one merchant or omitted for the directory.

#### Review rows: `kind=review`

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Identifies a separately billed review row | `review` |
| `parentId` | Contractor identifier | `12345` |
| `parentUrl` | Contractor profile link | Same as the parent row |
| `reviewerName` | Published author name | `Jane Doe` |
| `rating` | Individual review rating | `5` |
| `dateLabel` | Date as displayed | `September 2026` |
| `text` | Review text | `Example review text.` |
| `verified` | Source verification flag | `true` |
| `projectCost` | Published project cost | `$500` |
| `cost` | Cost reported in the review | `$500` |
| `dateReviewed` | Review date | `2026-09-01` |
| `jobLabel` | Job the review covers | `Drain cleaning` |
| `recommends` | Whether the reviewer recommends the business | `true` |

#### Cost guide rows: `searchType=cost-guide`

| Field | Description | Example |
| --- | --- | --- |
| `localCost` | Price range for the requested ZIP | `{"low":300,"high":900}` |
| `regionCost` | Price range for the surrounding region | `{"low":280,"high":950}` |
| `nationalCost` | National price range | `{"low":250,"high":1000}` |

#### Company rows: `contact`, `about`

| Field | Description | Example |
| --- | --- | --- |
| `name` | Company, not a contractor | `Angi Inc` |
| `address` | Published company address | `{"locality":"Indianapolis"}` |
| `phones` | Company contact numbers when shown | `[{"value":"+1 555 0100"}]` |
| `web` | Company website and social links | `{"website":"https://www.angi.com/"}` |

#### Catalog rows: `categories`, `algolia-tasks`, `xm-categories`, `costguide-categories`, `businessHighlights`, `featureflags`, `platformConfig`

| Field | Description | Example |
| --- | --- | --- |
| `kind` | Metadata category | `categories` |
| `name` | Entry name, when supplied | `Plumbing` |
| `raw` | Category or business-highlight entry | Source object |
| `data` | Feature or platform settings | Source object |

#### Sitemap rows: `sitemap-category`, `sitemap-pro`

The 72 provider shards (`pro-pool`) list about 1.42M profile URLs. `nearme-sitemap`, `statecat-sitemap`, `topic-sitemap`, `article-sitemap` and `leaf-index` list the other URL groups.

| Field | Description | Example |
| --- | --- | --- |
| `url` | Listed category or profile URL | `https://www.angi.com/nearme/plumbing/` |
| `enumerated` | URL entry, not fetched profile content | `true` |
| `permalinkId` | Profile number extracted from the URL | `12345` |
| `seed` | Suggested input for a later run | `{"searchType":"detail","detailUrls":["https://www.angi.com/companylist/us/ny/new-york/example-reviews-12345.htm"]}` |

### How to scrape Angi

1. Open Angi Scraper in Apify Console.
2. Choose a `searchType` and fill the corresponding target below.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows.

Empty input, or only platform defaults, starts an example with `search`, `hvac`, ZIP `10001` and at most 3 rows; it is a paid run under the same event prices. `INPUT_REPORT` marks it with `exampleRun: true`.

`searchType` defaults to `search`. `detailUrls` takes priority and each supported URL determines its page type.

#### US contractor search

Use `search` with a trade in `category` or `query`, plus a place: `location` (such as `Austin, TX` or `78701`), `postalCode`, or `zipCodes` for several ZIPs. More than 250 trades (`hvac`, `roofing`, `plumbing`, `electrical`, `landscaping`) resolve to a category automatically, so `categoryId` is optional. Street merging from near-me pages is off by default (`mergeNearmeStreets`).

```json
{"searchType":"search","category":"roofing","location":"Austin, TX","maxResults":3}
```

```json
{"searchType":"search","query":"plumber","zipCodes":["78701","78702"],"maxResults":6}
```

#### Project cost guide

Use `cost-guide` with the project in `query` and a ZIP. Rows carry `localCost`, `regionCost` and `nationalCost` ranges.

```json
{"searchType":"cost-guide","query":"roof replacement","postalCode":"78701","maxResults":3}
```

#### Profiles, company pages and international modes

- **US profiles (`detail`):** Pass `detailUrls`; the contractor row comes first, followed by review rows within `maxResults`.
- **Company pages (`contact`, `about`):** No target URL is needed.
- **International (`intl-list`, `intl-detail`, `homestars`):** Set a non-US `market` plus `city` (e.g. `toronto` or `paris-01`) or `detailUrls`.
- **International catalogs & directory (`intl-catalog`, `intl-service-pro`):** Paginates across all 878 services and directory entries with `locality` for `ca`, `uk`, `fr`, `nl` and `de`.
- **Catalogs & sitemaps (`catalog`, `sitemap`):** Choose `catalogKind` (for example `categories`, `xm-categories`, `costguide-categories`, sitemap kinds, or `pro-pool` with `sitemapShard` `1`–`72`).

### What you can do with it

- Sort by the number of reviews to compare established firms.
- Filter for Super Service Award holders to compare award-winning firms.
- Count contractors by the ZIP searched to compare local supply.

### Why use this Angi scraper?

- **Pay for delivered rows.** Zero-row pages do not incur row charges; the start fee still applies.
- **Keep delivered data.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand missing fields.** Contact restrictions are recorded in `leadAbsences` instead of invented phone numbers.
- **Process several URLs.** `detailUrls` accepts multiple supported pages in one run.
- **No proxy setup.** No external proxies or Angi login are needed.

## 中文说明

每条是 Angi 公开搜索结果中的一家服务商，含工种详情和评分，便于比较。填写“工种或服务”和“美国城市和州，或邮编”，也可列出最多 20 个邮编。

你会得到一份文件，每条对应一家服务商，来自美国 Angi 的公开搜索结果。你可以比较某个城市或邮编内提供所选工种服务的公司。

你可以了解每家公司的业务，并在有提供时查看简介和业务亮点。评分和评价数便于比较口碑，文件也会标记 Super Service Award 获奖商家。其他奖项详情仅在网站展示时提供，也可能为空。地点详情和搜索用的邮编便于按地区分组。主页链接让你进一步查看公司，联系方式说明则会标明电话是可见、需登录才能查看，还是未提供。

- **公司与服务**：你可以查看服务商名称和工种，并在有提供时查看简介和业务亮点。
- **评分与奖项**：你会得到评分、评价数及 Super Service Award 获奖标记；其他奖项详情仅在列出时提供，也可能为空。
- **地点与主页链接**：你会得到搜索用的邮编和主页链接，以及公开发布的城市、州和街道地址。
- **联系方式是否可见**：Angi 对访客隐藏电话，因此电话通常为空；文件会说明联系方式是可见、被隐藏还是未提供。

**用法**

- 按评价数排序，比较经营成熟的公司。
- 筛选 Super Service Award 获奖商家，比较获奖公司。
- 按搜索用的邮编统计服务商数量，比较当地的服务供给。

**限制**

- 仅覆盖美国服务商搜索，不含其他国家、Angi 类目目录、费用指南或报价请求；不会在 Angi 上提交任何内容。
- 按城市搜索会使用一个中心邮编；可列出最多 20 个邮编以覆盖更广地区，列出邮编后不再使用城市。
- 每个订单可选 1 至 20,000 条，但一个邮编只返回 Angi 为它列出的服务商。

## Input parameters

All 24 parameters of the Apify Actor `lentic_clockss/angi-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchType` | Search type | string | default `"search"`; one of `search`, `cost-guide`, `nearme`, `detail`, `intl-catalog`, `intl-service-pro`, `intl-list`, `intl-detail`, `homestars`, `catalog`, `sitemap`, `contact`, `about` | Choose US contractor search (fast), project cost guides, near-me listings, supported profiles, company pages, catalogs or sitemaps. Map, city hub, quote request and other Angi country-domain modes are not available. |
| `detailUrls` | Detail URLs | array | — | Supported Angi or international marketplace page URLs, including profiles and company pages. URLs take priority over search settings; a US profile can produce a contractor row plus separate review rows within the row limit. |
| `slice` | Built-in service or city choice | string | — | Built-in service or city choice such as us/plumbing or ca/toronto; a bare name uses the selected market. It replaces the US category or international city, but does not change searchType. |
| `category` | Near-me service category | string | — | Service slug or trade name, such as hvac, roofing or plumbing. For US search, 250+ trades resolve to the right categoryId automatically when categoryId is omitted. |
| `categoryId` | US search category ID | integer | — | Optional numeric category for US search. 250+ US service categories (such as hvac, roofing, plumbing, electrical, landscaping) resolve automatically from category or query when categoryId is omitted. |
| `postalCode` | US postal code | string | — | US ZIP or ZIP+4; an explicit ZIP takes priority over city and region. 10001 is used only when no postalCode, zipCodes, location or city is provided. |
| `zipCodes` | Multiple US ZIP codes | array | — | Optional list of 5-digit US ZIP codes to search across within maxResults (e.g. ['78701', '78702']). |
| `location` | US location (City, State or ZIP) | string | — | Convenience location such as 'Austin, TX' or '78701' when postalCode is empty. |
| `city` | City / international city slug | string | — | US city used with optional region when postalCode is omitted or empty, or the source site city slug for intl-list. An explicit postalCode takes priority for US searches. |
| `region` | US state / region | string | — | US state code or name, such as WA, used with city when postalCode is empty. A region without a city or ZIP is not accepted. |
| `query` | Search query | string | — | Trade or task text. For US search it resolves the service category when category is empty; for cost-guide it is the project (e.g. roof replacement); for catalog it selects entries. |
| `serviceProSlug` | ServicePro slug | string | — | Single merchant slug for searchType=intl-service-pro (e.g. 217845-new-canadian-drain-plumbing-ltd). Leave empty to enumerate the market's ServicePro directory instead of fetching one merchant. |
| `market` | Market | string | default `"us"`; one of `us`, `ca`, `uk`, `de`, `at`, `fr`, `nl`, `it` | Select the marketplace: Angi in the US; HomeStars in Canada; MyBuilder in the UK; MyHammer in Germany or Austria; Travaux in France; Werkspot in the Netherlands; Instapro in Italy. |
| `maxResults` | Max results per search or detail URL | integer | default `70`; 1–70 | Maximum rows for each category/ZIP search or detail URL, from 1 to 70. Default 70; contractor and review rows share this allowance. The whole run also stops at your maximum total charge. Free Apify plan users have developer-set limits of 200 rows per run and 10 runs of this Actor. |
| `maxPages` | Max pages | integer | 1–10 | No longer used. Delivered rows follow maxResults only. |
| `wantsPhone` | Request phone disclosure | boolean | default `false` | For US search, ask the gateway for its contact field block. On requests large enough to cover a full result page the gateway returns a shared call-tracking number per business (not a direct line). Off by default; only applies to US category search. |
| `ssaFilter` | Super Service Award filter | boolean | default `false` | Limit US category search to businesses with the Super Service Award. This filter does not apply to other modes. |
| `enrichDetails` | Enrich details | boolean | default `false` | Add available public profile fields to listing rows. Off by default; inaccessible profiles can leave the original listing unchanged. |
| `mergeNearmeStreets` | Merge nearme streets onto search | boolean | default `false` | Off by default so US search runs on the fast JSON path. Enable to overlay published street addresses from matching near-me pages. |
| `catalogKind` | Catalog kind | string | one of `categories`, `algolia-tasks`, `xm-categories`, `costguide-categories`, `businessHighlights`, `featureflags`, `platformConfig`, `category-sitemap`, `nearme-sitemap`, `pro-pool`, `statecat-sitemap`, `topic-sitemap`, `article-sitemap`, `leaf-index` | For catalog, select categories, algolia-tasks, xm-categories, costguide-categories, businessHighlights, featureflags or platformConfig. For sitemap, select category-sitemap, nearme-sitemap, pro-pool, statecat-sitemap, topic-sitemap, article-sitemap or leaf-index; pro-pool returns profile URLs, not profile content. |
| `sitemapShard` | Sitemap shard | integer | 1–72 | Provider sitemap part from 1 to 72, used with searchType=sitemap and catalogKind=pro-pool. The first part is used when omitted. |
| `harvestSeeds` | Save discovered service and city choices | boolean | default `false` | Save service slugs, cities and category IDs discovered during the run for later reuse. Off by default; this does not guarantee additional output rows. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Additional input examples**

```json
{
  "searchType": "nearme",
  "category": "hvac",
  "postalCode": "75201",
  "maxResults": 3
}
```

**Additional input examples**

```json
{
  "searchType": "detail",
  "detailUrls": [
    "https://www.angi.com/companylist/us/ny/new-york/example-reviews-12345.htm"
  ],
  "maxResults": 3
}
```

**Additional input examples**

```json
{
  "searchType": "intl-service-pro",
  "market": "ca",
  "serviceProSlug": "217845-new-canadian-drain-plumbing-ltd",
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `kind` | string \| null |  | Row category: search, nearme, detail, review, intl-list, intl-detail, intl-city, city-hub, service and servicePro (international category/service taxonomy and service-professional rows), catalog-row, category-id, nearme-slug, contact, about, sitemap-category or sitemap-pro. |
| `rowType` | string \| null |  | Billing row type, same as kind on every row (set to review on separately delivered review rows, service/servicePro on the international category/service taxonomy, servicePro on international service-professional rows, sitemap-category/sitemap-pro on sitemap seeds). Every delivered row is one billing unit. |
| `id` | string \| null |  | Entity identifier whose meaning depends on kind. Use the canonical profile URL or reviewsId to join US contractors across modes, rather than assuming all IDs match. |
| `name` | string \| null |  | Published display name: a business, company, catalog entry or review author. Empty when the source does not provide a name. |
| `url` | string \| null |  | Canonical entity URL, or the listed URL for catalog and sitemap rows. Review rows use the parent contractor profile URL. |
| `category` | string \| null |  | Service slug on US search and near-me rows, such as plumbing or hvac. |
| `categoryId` | integer \| null |  | Numeric US search category, such as 107 for plumbing. |
| `postalCodeQuery` | string \| null |  | Requested ZIP used for US search. This is the search area, not necessarily the contractor postal code. |
| `market` | string \| null |  | International marketplace code: ca, uk, de, at, fr, nl or it. |
| `city` | string \| null |  | Source city slug on international list rows, or the city segment of a provider sitemap URL. |
| `country` | string \| null |  | Country code when supplied by the source or supported profile URL. Review rows can inherit the parent country. |
| `state` | string \| null |  | US state segment from a provider sitemap URL. |
| `slug` | string \| null |  | Category or provider URL slug, depending on the row kind. |
| `permalinkId` | string \| null |  | Profile number extracted from a provider sitemap URL. It is distinct from serviceProviderId. |
| `enumerated` | boolean \| null |  | True for sitemap URL-index rows. The listed profile content has not been collected. |
| `serviceProviderId` | string \| null |  | US search provider identifier. It is not the same as reviewsId. |
| `reviewsId` | string \| null |  | Numeric reviews-ID part of a US profile URL. Use it or the canonical profile URL to join US contractor rows across modes. |
| `rating` | number \| null |  | Rating on the source scale, or an individual rating on review rows. International profile ratings without a confirmed scale can be empty; see ratingRaw and ratingScale. |
| `ratingRaw` | number \| null |  | Original numeric rating from an international profile, retained even when the scale cannot be confirmed. |
| `ratingScale` | object \| null |  | Source rating bounds on international rows, with bestRating and worstRating when known. |
| `ratingLabel` | string \| null |  | Individual review rating as displayed on the source. |
| `reviewCount` | integer \| null |  | Published aggregate review count for the contractor. |
| `reviewSource` | string \| null |  | Source marker identifying the review data on a US detail row. |
| `reviewerName` | string \| null |  | Published review author name, when present. |
| `dateLabel` | string \| null |  | Review date as displayed on the source. |
| `text` | string \| null |  | Published review text. |
| `verified` | boolean \| null |  | Whether the source marks the review as verified. |
| `projectCost` | number \| string \| null |  | Project cost reported in the review, including any formatted currency text. |
| `parentId` | string \| null |  | Contractor identifier linked to a review row. |
| `parentUrl` | string \| null |  | Contractor profile URL linked to a review row. |
| `people` | array \| null |  | Publicly named owners or other people on US detail pages. Each entry contains name and role. |
| `publicProfilePresent` | boolean \| null |  | Whether the international page contains a public profile. False can mean the profile details are restricted. |
| `ssa` | boolean \| null |  | Super Service Award flag on US search rows. |
| `leadSemanticsGated` | boolean \| null |  | True when a US search row has restricted contact information. |
| `mergedNearmeStreet` | boolean \| null |  | True when a matching near-me street address was added to a US search row. |
| `phones` | array |  | Public phone entries containing value, type and e164. US contractor phones are usually empty; company contact pages can contain headquarters numbers. |
| `emails` | array |  | Published email entries when available. Usually empty; general platform addresses are excluded. |
| `address` | object |  | Published street, locality, region, postalCode, country and full address. US search cards may lack a street unless a matching near-me listing supplies it; requested locations are not substituted for source addresses. |
| `geo` | object \| null |  | Latitude and longitude container. Coordinates are not currently extracted, so lat and lng remain empty. |
| `person` | object |  | Public contact person with name and role, when available. Additional names on US detail pages can appear in people. |
| `org` | object |  | Business or company identity with name and id when available. Review rows carry the parent contractor identity. |
| `web` | object \| null |  | Published business website and social links when available. |
| `leadSource` | string \| null |  | Source category for contact information: search, detail or contact. Not set on catalog or sitemap rows. |
| `leadReveal` | string \| null |  | Contact-field availability: visible, gated or absent. Gated means the source restricts access to those fields. |
| `leadAbsences` | object |  | Reasons why contact or gateway card fields are missing. Each value is an English code with a note, such as gated (no Show phone button; Request quote is a submit, not a reveal), or Not on source: for a key the source sends empty. |
| `addressCheck` | object \| null |  | Reference comparison of a published address, with status and suggested matches when available. It never overwrites the source address. |
| `scrapedAt` | string \| null |  | ISO timestamp when the row was collected. |
| `sourceUrl` | string \| null |  | Page URL associated with collection of the row. It may differ from the canonical entity url. |
| `type` | string \| null |  | Source type identifier on businessHighlights catalog rows. |
| `iconUrl` | string \| null |  | Icon URL on businessHighlights catalog rows. |
| `raw` | object \| null |  | Original category or business-highlight entry. |
| `data` | object \| null |  | Original feature-flag or platform-settings entry. |
| `seed` | object \| null |  | Suggested input for collecting a catalog or sitemap entry in a later run. Its verified flag reflects prior validation, not a guarantee that the page is currently accessible. |
| `servicesOffered` | array \| null |  | Services a US contractor lists on its profile, when published. |
| `amenities` | array \| null |  | Amenities or features a US contractor lists on its profile, when published. |
| `localCost` | object \| null |  | Project cost range for the requested ZIP on cost-guide rows. |
| `regionCost` | object \| null |  | Project cost range for the surrounding region on cost-guide rows. |
| `nationalCost` | object \| null |  | National project cost range on cost-guide rows. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/angi-contractors.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | 6579521 | 11627805 | 26949934 |
| `serviceProviderId` | 6579521 | 11627805 | 26949934 |
| `reviewsId` | 6579521 | 8706520 | 10810134 |
| `kind` | search | search | search |
| `name` | Good News Roofing | QRS Quality Roofing Systems | Local Building Group |
| `url` | https://www.angi.com/companylist/us/tx/kyle/good-news-roofing-reviews-6579521.h… | https://www.angi.com/companylist/us/ok/sand-springs/qrs-quality-roofing-systems… | https://www.angi.com/companylist/us/tx/austin/local-building-group-reviews-1081… |
| `category` | roofing | roofing | roofing |
| `categoryId` | 112 | 112 | 112 |
| `postalCodeQuery` | 78767 | 78767 | 78767 |
| `rating` | 4.92 | 4.85 | 5 |
| `reviewCount` | 112 | 17 | 5 |
| `ssa` | false | false | false |
| `scrapedAt` | 2026-11-27T01:14:03.200208+00:00 | 2026-11-27T01:14:03.200208+00:00 | 2026-11-27T01:14:03.200208+00:00 |
| `sourceUrl` | https://www.angi.com/gateway/search/v5/search/serviceProvider/category/bucket?c… | https://www.angi.com/gateway/search/v5/search/serviceProvider/category/bucket?c… | https://www.angi.com/gateway/search/v5/search/serviceProvider/category/bucket?c… |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":"Good News Roofing","id":"6579521"} | {"name":"QRS Quality Roofing Systems","id":"11627805"} | {"name":"Local Building Group","id":"26949934"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | gated | gated | gated |
| `leadAbsences` | {"phones":"gated (no Show phone button; Request quote is a submit, not a reveal… | {"phones":"gated (no Show phone button; Request quote is a submit, not a reveal… | {"phones":"gated (no Show phone button; Request quote is a submit, not a reveal… |
| `description` | Call (hidden in sample). San Antonio and Austin Offices. We are full roof repla… | Quality Roofing Systems is a licensed and accredited contractor for residential… | Founded in 2022 and based in Austin, Texas, The Local Building Group draws on o… |
| `eligibleForRaq` | true | true | true |
| `advertisingDetails` | {"isAdvertiser":false,"hasTreatment":false,"treatmentTypes":[]} | {"isAdvertiser":false,"hasTreatment":false,"treatmentTypes":[]} | {"isAdvertiser":false,"hasTreatment":false,"treatmentTypes":[]} |
| `hasCoupons` | false | false | false |
| `awards` | [] | [] | [] |
| `nearmeCardDetails` | {"logo":{"url":"https://media-content-angieslist.s3.amazonaws.com/16da79ec-a1c4… | {"logo":{"url":"https://media-content-angieslist.s3.amazonaws.com/tampa/4541495… | {"logo":{"url":"https://media-content-angieslist.s3.amazonaws.com/dad7268a-3922… |
| `businessHighlights` | [] | [] | ["FamilyOwned"] |
| `gpa` | 3.92 | 3.85 | 4 |
| `grade` | A | A | A |
| `logo` | {"url":"https://media-content-angieslist.s3.amazonaws.com/16da79ec-a1c4-4235-8f… | {"url":"https://media-content-angieslist.s3.amazonaws.com/tampa/45414953/servic… | {"url":"https://media-content-angieslist.s3.amazonaws.com/dad7268a-3922-47ca-88… |
| `quality` | {"missingFields":{"awards":"not_present","businessHighlights":"not_present"},"e… | {"missingFields":{"awards":"not_present","businessHighlights":"not_present"},"e… | {"missingFields":{"awards":"not_present"},"evidence":{"awards":"gateway card JS… |
| `contactInfoPresent` | false | false | false |
| `searchLocationInfo` | {"postalCode":"78767","cityName":"Austin","stateAbbreviation":"TX"} | {"postalCode":"78767","cityName":"Austin","stateAbbreviation":"TX"} | {"postalCode":"78767","cityName":"Austin","stateAbbreviation":"TX"} |
| `rowType` | search | search | search |

Phones are usually empty: Angi does not show contractor phones to guests.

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
Use the OpenData MCP server to collect Angi Contractors data. Request: Trade or service: roofing; US city and state, or a ZIP code: Austin, TX. Return up to 20 rows (one row per entity) as a table with these columns: id, serviceProviderId, reviewsId, kind, name, url, category, categoryId, postalCodeQuery, rating. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Angi Contractors (35 columns, one row per entity). Sort by the number of reviews to compare established firms. Filter for Super Service Award holders to compare award-winning firms. Count contractors by the ZIP searched to compare local supply. Use only the values in the file and point out empty columns instead of guessing. Note: Phones are usually empty: Angi does not show contractor phones to guests.
```

## n8n, Clay and Make

All three run `lentic_clockss/angi-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~angi-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchType": "nearme", "category": "hvac", "postalCode": "75201", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/angi-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/angi-scraper",
  "input": {
    "searchType": "nearme",
    "category": "hvac",
    "postalCode": "75201",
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
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Angi?

Pricing is pay-per-event: **$0.005** per run start at the default **512 MB** (1 event per GB, minimum 1) plus per-row prices below. Platform usage is included.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

`maxResults` applies to each category/ZIP search or detail URL. Its default and maximum are 70. Contractor and review rows share that allowance. Free Apify plan users have developer-set limits of 200 rows per run and 10 runs of this Actor. The whole run is also limited by **Maximum cost per run** (`maxTotalChargeUsd`).

Example: one input delivering 5 rows at 512 MB on the Free plan costs `5 × $0.003 + $0.005 = $0.020`. Zero-row runs have no row charge but still have the start fee.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Only US contractor search is covered, not other countries, Angi catalogs, cost guides or quote requests; nothing is submitted on Angi.
- A city uses one central ZIP code; list up to 20 ZIP codes for a wider area, and the city is not used when ZIP codes are listed.
- You can order 1 to 20,000 rows, but one ZIP returns only the contractors Angi lists for it.

- No guaranteed complete city, country, category or review coverage.
- No guaranteed phone, email or street address for each contractor.
- Other Angi country domains are not supported; use the named international marketplaces.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Angi contractors file?**

Each row describes a contractor and their trade, with ratings, review counts and a mark for Super Service Award holders. You get location details, the ZIP searched and a link to the public profile. Descriptions and business highlights appear if listed. Other award details can be empty. Phone numbers are usually empty, with notes explaining whether contacts are visible, hidden behind sign-in or absent. The sample on this page shows the exact column names.

**How do I search Angi by trade and ZIP code?**

Enter the trade in Trade or service, for example roofing, plumbing, hvac, electrical or landscaping; more than 250 trades are recognized. Add a US city and state or a ZIP code, such as Austin, TX, or list up to 20 ZIP codes one per line to cover more of a city; when ZIP codes are listed, the city is not used. Tick Super Service Award businesses only to keep the award holders.

**Does the Angi file include contractor phone numbers?**

Usually not. Angi hides contractor phones from guests, so the column stays empty rather than being filled with a guess; this is a business directory, not a phone list. Only US contractor search is covered; cost guides and quote requests are not, and nothing is submitted on Angi. One ZIP returns only the contractors Angi lists for it. Orders run from 1 to 20,000 rows.

**How can I map roofing contractors across Austin ZIP codes with Angi?**

Order roofing with several Austin ZIP codes, such as 78701 and 78702, in the ZIP code list; when ZIP codes are given, the city is not used. Each row keeps the ZIP searched, so you can count contractors per ZIP and see where the trade is dense or thin. Sort by number of reviews or filter for Super Service Award holders to shortlist established, award-holding firms for sales outreach.

**How long does an Angi contractors order take to arrive?**

Most orders arrive within 24–48 hours of payment and at the latest within 72 hours. The contractor listings are read from Angi after you order, so ratings and review counts are those of that day. If your ZIP codes return fewer contractors than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Angi?**

This Actor reads public data only. You are responsible for complying with the site's terms and applicable data-protection law; processing personal data requires a lawful basis. This is an unofficial tool, not an Angi product.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–70 rows per input. Source availability, the Free plan limits and your maximum cost can reduce delivery.

**Why are some fields empty?**

The source may omit them or restrict them to signed-in users. leadAbsences explains missing contact fields; the requested ZIP is never substituted for a contractor's own address.

**Why do `leadAbsences` reasons look different from earlier runs?**

Reasons use English codes: gated for restricted phones, not_on_list_page for profile-only fields, not_extracted for unparsed names, not_collected for unrequested fields, Not on source: gateway card JSON is empty for empty source keys, and not_verified otherwise.

**Can I get every contractor's phone number?**

No. US guest contractor pages usually hide phones; Angi Inc company contacts and HomeStars profiles may publish them.

**Can I search a whole city?**

A US city resolves to one representative ZIP, not every ZIP in that city; pass zipCodes to cover several areas.

## Related local business sources

- [AlloVoisins Providers | Ratings, SIRET & Registry Data](allovoisins-com.md)
- [Care.com Caregivers & Care Businesses | Ratings & Cities](care-com.md)
- [Google Maps US Businesses | Phones, Websites & Ratings](google-maps-scraper.md)
- [HomeStars Contractors | Ratings, Phones & Websites](homestars-com.md)
- [Jiffy Home-Service Pros | Ranks, Ratings & Contacts](jiffyondemand-com.md)
- [TaskRabbit Featured Taskers | Ratings, Tasks & Badges](taskrabbit-com.md)
- [US Building Permits & Licenses | Cost, Contractor & Status](us-permits-licenses.md)
- [Yelp Business Leads | Ratings, Phones & Addresses by City](yelp-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
