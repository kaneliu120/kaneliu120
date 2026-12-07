# AlloVoisins Providers | Ratings, SIRET & Registry Data

**AlloVoisins 服务者｜评分、SIRET 与企业登记信息**

Local business / 本地商家 · Source: allovoisins.com · Full web page: [https://kaneliu120.github.io/datasets/allovoisins-com/](https://kaneliu120.github.io/datasets/allovoisins-com/)

A sheet of the service providers AlloVoisins lists for one French town and trade, such as plumbing in Lille, delivered as a CSV file that opens in Excel.

| | |
|---|---|
| Coverage | French local service providers, ratings, reviews, GPS coordinates and SIRET registry details from AlloVoisins.com, one row per entity. |
| Collection modes | Markets: Metropolitan France and DOM-TOM/COM (`market`), Providers (`category`, `intent`, `profile`, `crawl`), Public demands (`demand`, `demand_preview`) and rental objects (`askings_objects`), Public metadata (`api`) and reference directories |
| Markets (14) | Metropolitan France (fr), Guadeloupe (gp), Martinique (mq), French Guiana (gf), La Reunion (re), Mayotte (yt), Saint-Pierre and Miquelon (pm), Saint-Barthelemy (bl), Saint-Martin (mf), Wallis and Futuna (wf), French Polynesia (pf), New Caledonia (nc), All French Overseas territories (dom-tom), All French Republic markets (all) |
| Row contract | 1 row = 1 entity. Each row is one public AlloVoisins provider, with service details and ratings to compare. |
| Output fields | 133 documented; free sample has 12 columns |
| Order size | 1–5,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/allovoisins-providers) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/allovoisins-providers?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/allovoisins-providers) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/allovoisins-providers.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/allovoisins-com/openapi.json) |
| Apify Store | [Apify Actor allovoisins-scraper](https://apify.com/lentic_clockss/allovoisins-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/allovoisins-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Local and Home Services Data team)](https://rapidapi.com/opendata-best-local-and-home-services-data/api/allovoisins-france-local-services-data) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-allovoisins-com.opendata.best/s/allovoisins-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source allovoisins-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/allovoisins-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/allovoisins-providers.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/allovoisins-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/allovoisins-com/](https://kaneliu120.github.io/datasets/allovoisins-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/allovoisins-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/allovoisins-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per provider, read from public AlloVoisins pages for one service and French town. You can compare people and businesses offering that service.

You can read what providers do and see their locality, star rating and number of reviews. Badges, profile verification and profile links help you review them. Optional profile details add a street address, approximate map position and SIRET business registration number if published. Optional company registry information adds registration and tax details, business activity, staff size and RGE certification. It can also name company directors.

The file covers public providers in France.

### What the file contains

- **Providers and services.** You can see who offers the service, what they say about their work and their locality, with a profile link.
- **Ratings and profile checks.** You can compare star ratings and review counts, with badges showing provider type and whether the profile is verified.
- **Location and registration.** Optional profile details add a street address, approximate map position and SIRET business registration number if published.
- **Company background.** Optional registry information adds company and tax registration, business activity, staff size and RGE certification, and can name directors.
- **Contact details.** Emails stay empty, and phone numbers appear only when a provider publishes them openly on a profile.

### What does AlloVoisins Scraper do?

AlloVoisins Scraper collects public information from `www.allovoisins.com` across Metropolitan France (including Corsica and all 20 Paris arrondissements) and all 11 French Overseas territories (`GP`, `MQ`, `GF`, `RE`, `YT`, `PM`, `BL`, `MF`, `WF`, `PF`, `NC`). Use it to benchmark local-service providers, analyze public neighbor demands, map rental equipment categories or enrich registered tradespeople with official SIRET corporate data. It does not sign in, message members or post requests. This is an unofficial tool, not affiliated with AlloVoisins.

- **Providers:** city/category lists, service-intent lists, multi-commune crawls and individual `/p/` profiles across all 258 AlloVoisins categories.
- **Public demands:** `demand` collects public `/s/{id}` demand detail pages (title, description, budget, category, commune, coordinates and requester link) or discovers active demands from regional feeds; `demand_preview` collects lightweight feed cards.
- **Directories and rentals:** `askings_objects` returns the 1,248 rental object categories from `/askings/list_objects`; `catalog`, `cities`, `askings`, `rental`, `themes` and `sitemap` cover taxonomy, communes, seasonal themes and sitemaps.
- **Public metadata (`api`):** query `address_search`, `address_reverse` (`latitude` and `longitude`), `objects_or_services`, `service_prediction` (996-category NLP weights), `subscription_context`, `categories`, `mobile_apps_information` and `blog_article`.
- **Optional enrichment and reviews:** `enrichDetails` merges `/p/` profile fields into list cards; `enrichCompanyRegistry` attaches official French corporate registry data when a 14-digit SIRET is published; `includeReviews` emits separate review rows with optional `maxReviewsPerProvider` and `reviewsCutoffDate` filters.

### What data can you extract from AlloVoisins?

Rows carry `kind` and `rowType`, plus territory codes (`market`, `country` and optional `departmentCode`) resolved from the commune or 5-digit postal code (such as `97400` → `RE` / `re`, `97122` → `GP` / `gp`, `97133` → `BL` / `bl`, `97150` → `MF` / `mf`, `75011` → `FR` / `fr`). Missing values remain `null`, empty arrays or absent fields.

#### Providers: `kind=pro`, `rowType=pro`

| Field | Description | Example |
| --- | --- | --- |
| `id` | Provider slug identifier | `example-provider` |
| `name` | Display name | `Jane Doe` |
| `url` | Profile link | `https://www.allovoisins.com/p/example-provider` |
| `averageRating` | Displayed rating (0–5) | `4.9` |
| `reviewsCount` | Displayed review count | `24` |
| `siret` | Published 14-digit registration number | `null` |
| `geo` | Approximate coordinates on profile or `enrichDetails` | `{"lat":50.63,"lng":3.06}` |
| `verifications` | Confirmed verification labels on profile | `["Identité vérifiée"]` |
| `siren` | Official registry SIREN with `enrichCompanyRegistry` | `null` |
| `vatNumber` | Intra-community VAT number | `null` |
| `nafCode` | Official NAF/APE activity code | `null` |
| `employeeBand` | Official employee headcount bracket | `null` |
| `rgeCertified` | RGE environmental certification flag | `null` |
| `companyRegistry` | Creation date, RGE certificates, directors and headquarters | `null` |
| `citySlug` | Requested commune slug | `lille` |
| `categorySlug` | Requested service category slug | `femme-de-menage` |
| `market` | Territory market code | `fr` |
| `country` | ISO 3166-1 alpha-2 territory code | `FR` |
| `address` | Locality and postal code; private street omitted | `{"locality":"Lille","street":null}` |
| `leadAbsences` | English reason codes explaining missing contact fields | `{"emails":"not_on_list_page (search card has no email)"}` |

#### Public demands: `kind=demand`, `rowType=demand`

| Field | Description | Example |
| --- | --- | --- |
| `demandId` | Numeric `/s/{id}` demand identifier | `17557353` |
| `title` | Demand heading | `Location shampouineuse` |
| `description` | Full public request text | `Bonjour, je recherche une shampouineuse pour le week-end.` |
| `demandUrl` | Canonical `/s/{id}` page URL | `https://www.allovoisins.com/s/17557353` |
| `budgetText` | Stated budget label | `15€` |
| `budgetAmount` | Numeric EUR amount when stated | `15.0` |
| `categoryLabel` | Service or rental object label | `Shampouineuse` |
| `locationText` | Displayed commune and neighborhood | `Bonneville` |
| `authorName` | Public requester display name | `Peggy C.` |
| `geo` | Approximate demand coordinates | `{"latitude":46.077,"longitude":6.417}` |
| `isClosed` | Whether the demand is closed | `false` |

#### Reviews: `kind=review`, `rowType=review`

| Field | Description | Example |
| --- | --- | --- |
| `proSlug` | Reviewed provider slug | `example-provider` |
| `author` | Reviewer display name | `Marc L.` |
| `body` | Review text | `Service ponctuel et soigné.` |
| `ratingValue` | Per-review rating (0–5) | `5` |
| `datePublished` | ISO publication date when available | `2026-01-15` |

#### Rental objects index: `kind=askings-object`, `rowType=askings-object`

| Field | Description | Example |
| --- | --- | --- |
| `objectId` | Numeric rental object identifier | `1104` |
| `categoryId` | Parent rental category identifier | `127` |
| `name` | Rental object label | `Location Abri (camping)` |
| `slug` | URL slug tail | `location-Abri-camping` |
| `url` | Canonical `/r/` object landing link | `https://www.allovoisins.com/r/1104/127/0/0/location-Abri-camping` |

#### Directories, sitemaps, themes, metadata and company pages

- **Catalog and communes:** `category-term`, `intent-term`, `rental-object`, `rental-city`, `city` and `commune` (`cityId`, `postalCode`, `pathName`, `landingUrl`).
- **Sitemaps and themes:** `sitemap-map`, `sitemap-url` (`family`, `urlKind`, `lastmod`) and `theme` (`themeId`, `serviceSearches`, `rentalSearches`).
- **Public API metadata:** `api-*` / `api-item` (`resource`, `itemId`, `payload`, `dataSource`).
- **Company pages:** `company` (`org`, `rcs`, `vat`, `capital`), `about` (`founders`), `press` (`person`, `phones`, `emails`), `privacy` (`emails`) and `product` (`childUrls` from `/pros`).

### How to scrape AlloVoisins

1. Open AlloVoisins Scraper in Apify Console.
2. Choose a `market` (`fr` for Metropolitan France, an overseas territory such as `re`, `gp` or `mq`, `dom-tom` for all 11 overseas territories, or `all`) and enter a target such as `citySlug=lille` and `categorySlug=femme-de-menage`.
3. Set `maxResults` to `3` for a quick first test.
4. Click **Start**, wait for completion, and export your dataset in JSON, CSV or Excel.

Empty input `{}` runs a billed 3-row example in Lille (`femme-de-menage`). When `searchType` is `auto`, URLs in `detailUrls` take priority (`/s/{id}` routes to `demand`, `/askings/list_objects` routes to `askings_objects`), followed by `profileSlugs`, `demandIds`, `intentSlug`, `categorySlug` and `citySlug`, or `apiResource` (`api`).

#### Markets: Metropolitan France and DOM-TOM/COM (`market`)

AlloVoisins serves 12 ISO territories of the French Republic plus two aggregate selectors (`14` options total):
- **Metropolitan France:** `fr` (including Corsica `20xxx` and Paris `paris-75` / `paris-1er-arrondissement`..`paris-20e-arrondissement`).
- **French Overseas territories:** `gp` (Guadeloupe), `mq` (Martinique), `gf` (French Guiana), `re` (La Réunion, where `saint-denis` resolves automatically to `saint-denis-2`), `yt` (Mayotte), `pm` (Saint-Pierre and Miquelon), `bl` (Saint-Barthélemy), `mf` (Saint-Martin), `wf` (Wallis and Futuna), `pf` (French Polynesia) and `nc` (New Caledonia).
- **Aggregates:** `dom-tom` (all 11 overseas territories) and `all` (all 12 territories). Foreign country codes such as `be`, `ch`, `mc` or `us` are rejected before collection with `INVALID_INPUT`.

#### Providers (`category`, `intent`, `profile`, `crawl`)

Use `category` with any of the 258 AlloVoisins categories (or aliases like `plombier`, `electricien`, `menage`) and a commune slug, `intent` with a `/v/si/` slug, `crawl` across featured communes of the selected market, or `profile` with `/p/` slugs. Enable `enrichDetails` (and optional `enrichCompanyRegistry`) for full profile details, and `includeReviews` for individual review rows.

#### Public demands (`demand`, `demand_preview`) and rental objects (`askings_objects`)

Pass `/s/{id}` URLs in `detailUrls` or numeric IDs in `demandIds` (or run `searchType="demand"` alone to discover and enrich active regional demands). Use `demand_preview` for feed cards only. Set `searchType="askings_objects"` (with optional `query` substring filter) to browse all 1,248 rental object categories from `/askings/list_objects`.

#### Public metadata (`api`) and reference directories

Select `searchType="api"` and set `apiResource` to `service_prediction`, `address_search`, `address_reverse` (with `latitude` and `longitude`), `objects_or_services` (with `query`), `subscription_context`, `categories`, `mobile_apps_information` or `blog_article`. For large catalog modes (`sitemap`, `askings`, `askings_objects`, `catalog`, `cities`), paginate with `offset` using `RUN_SUMMARY.diagnostics.searchMeta.nextOffset`.

### What you can do with it

- Filter for providers with a SIRET business registration number to keep registered businesses.
- Sort by the number of reviews to compare providers.
- Group by business activity to compare trades when registry information is included.

### Why use this AlloVoisins scraper?

- **Complete French Republic coverage:** scrape Metropolitan France, Corsica, all 20 Paris arrondissements and all 11 DOM-TOM/COM territories with automatic postal-code territory tagging.
- **Fair event-based pricing:** standard list, demand and catalog rows cost less than full profile enrichments, and review rows are priced separately.
- **Safe timeout continuation:** runs approaching their timeout deliver every row collected so far and issue a `nextCursor` valid for 6 hours.
- **Zero setup:** no external network configuration or AlloVoisins account required.

## 中文说明

每条是一位公开的 AlloVoisins 服务者，可比较其服务和评分。选择“服务”和“法国城镇”，还可添加主页详情和法国企业登记信息。

你会得到一份文件，每条是一位服务者，来自某个法国城镇、某项服务的 AlloVoisins 公开页面。你可以比较提供该服务的个人和企业。

你可以了解服务者的工作，查看所在地、星级评分和评价数，并借助身份标签、主页认证情况和主页链接进一步了解。可选主页详情会加入已公开的街道地址、大致地图位置和 SIRET 企业登记号。可选企业登记信息包含登记与税务资料、经营活动、员工规模和 RGE 资质，也可能列出公司董事姓名。

文件覆盖法国的公开服务者。

- **服务者与服务**：你可以看到谁提供该服务、他们对工作的介绍和所在地，并获得主页链接。
- **评分与主页认证**：你可以比较星级评分和评价数，标签会显示服务者类型和主页是否已认证。
- **位置与登记**：可选主页详情会加入已公开的街道地址、大致地图位置和 SIRET 企业登记号。
- **企业背景**：可选登记信息包括企业及税务登记、经营活动、员工规模和 RGE 资质，也可能列出董事姓名。
- **联系方式**：邮箱留空，电话号码仅在服务者于主页公开展示时出现。

**用法**

- 筛选有 SIRET 企业登记号的服务者，保留已登记企业。
- 按评价数排序，比较不同服务者。
- 包含企业登记信息时，按经营活动分组比较不同工种。

**限制**

- 每单覆盖一个法国城镇的一项服务，可订购 1 到 5,000 条；paris 包含全部 20 个区。
- nord-59 等省份代码不会返回任何记录，不包含出租信息和需求预览。
- 企业登记信息需要同时选择主页详情，且服务者已公开 SIRET 企业登记号。

## Input parameters

All 21 parameters of the Apify Actor `lentic_clockss/allovoisins-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchType` | Search type | string | default `"auto"`; one of `auto`, `category`, `intent`, `profile`, `demand`, `demand_preview`, `askings_objects`, `company`, `catalog`, `cities`, `rental`, `sitemap`, `api`, `themes`, `askings`, `about`, `press`, `privacy`, `pros`, `crawl` | Leave Auto selected to choose a mode from your URLs (/p/, /v/, /s/{id}, /askings/list_objects), profile slugs, demand IDs, intent, category or city. Or pick a directory, demand, catalog, metadata or company mode directly. |
| `citySlug` | City slug | string | — | City identifier for category or crawl mode; when omitted, category mode uses the selected market's default city (such as lille for fr, saint-denis-2 for re, fort-de-france for mq, or baie-mahault for gp). Paris (mapped to paris-75) and its 20 arrondissements are supported alongside metropolitan and overseas communes. |
| `categorySlug` | Category slug | string | — | Service identifier for category or crawl mode. All 258 AlloVoisins categories are accepted, including the 156 /v/ service subcategories and common French trade names such as plombier, jardinier, femme-de-menage or bricolage-petits-travaux. The fallback is femme-de-menage. |
| `intentSlug` | Intent slug | string | — | Service intent identifier from a /v/si/ URL, such as entretien-de-jardin. Select intent mode or leave searchType on Auto. |
| `profileSlugs` | Profile slugs | array | — | Profile identifiers copied from real AlloVoisins /p/ URLs. Auto selects profile mode when this is your highest-priority target. |
| `demandIds` | Demand IDs | array | — | Public AlloVoisins demand identifiers from /s/{id} URLs, such as 17557353. Auto selects demand mode when set. |
| `detailUrls` | Detail URLs | array | — | Supported AlloVoisins URLs, including provider profiles (/p/...), service lists (/v/...), public demands (/s/{id}), rental object directory (/askings/list_objects), rentals (/r/...), company pages, sitemaps and public metadata URLs. |
| `maxResults` | Max results per input | integer | default `70`; 1–5000 | Most rows for each profile slug, demand ID or detail URL; modes without a list have one input. Default 70; larger numbers are collected in parts of 70. Provider, review, demand, company and directory row types share the limit. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor. |
| `market` | Market | string | default `"fr"`; one of `fr`, `gp`, `mq`, `gf`, `re`, `yt`, `pm`, `bl`, `mf`, `wf`, `pf`, `nc`, `dom-tom`, `all` | French Republic market: Metropolitan France (fr), any of the 11 French Overseas territories (gp, mq, gf, re, yt, pm, bl, mf, wf, pf, nc), all overseas territories (dom-tom), or all 12 markets combined (all). |
| `enrichDetails` | Enrich details | boolean | default `false` | Fetch full /p/ profile details (SIRET, locality, approximate coordinates, verifications and opening hours) into provider rows. Enriched provider profile rows are billed at the provider-detail event rate. |
| `enrichCompanyRegistry` | Enrich official company registry (SIRET) | boolean | default `false` | When a professional row exposes a 14-digit SIRET (requires Enrich details or Profile mode), attach official French corporate registry data (SIREN, VAT number, NAF code, employee bracket, creation date, RGE certifications, directors and headquarters coordinates). |
| `includeReviews` | Include reviews | boolean | default `false` | Add one separately billed review event row per review after its provider row, sharing the same maxResults limit. Reviews require profile collection or enrichDetails=true on provider lists. |
| `maxReviewsPerProvider` | Max reviews per provider | integer | 1–50 | Optional cap on review rows emitted per provider (1 to 50) when Include reviews is enabled, preventing a single profile from consuming your maxResults budget. |
| `reviewsCutoffDate` | Reviews cutoff date (YYYY-MM-DD) | string | — | Optional earliest review date in YYYY-MM-DD format when Include reviews is enabled. Older reviews are skipped. |
| `apiResource` | API resource | string | one of `address_search`, `address_reverse`, `objects_or_services`, `service_prediction`, `subscription_context`, `categories`, `mobile_apps_information`, `blog_article` | Optional public metadata endpoint for api mode, such as service_prediction (NLP category weights), address_reverse (requires latitude and longitude), objects_or_services (requires query), or categories. |
| `query` | Query | string | — | Optional filter or lookup text for askings_objects (rental object substring) or api mode (objects_or_services, service_prediction, subscription_context, address_search, or blog_article ID/slug). |
| `latitude` | Latitude | number | -90–90 | Decimal latitude (-90 to 90) for apiResource=address_reverse, used together with longitude. |
| `longitude` | Longitude | number | -180–180 | Decimal longitude (-180 to 180) for apiResource=address_reverse, used together with latitude. |
| `offset` | Offset | integer | default `0`; 0–1000000 | Number of rows to skip in list modes. Continue with diagnostics.searchMeta.nextOffset from RUN_SUMMARY until it is null. |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Maximum pages for provider lists or the commune crawl, from 1 to 50. Provider pagination uses /page/{n} and stops on an empty or duplicate page. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "searchType": "category",
  "market": "fr",
  "citySlug": "paris",
  "categorySlug": "plombier",
  "enrichDetails": true,
  "enrichCompanyRegistry": true,
  "maxResults": 3
}
```

**Example input**

```json
{
  "searchType": "category",
  "market": "re",
  "citySlug": "saint-denis",
  "categorySlug": "jardinier",
  "maxResults": 3
}
```

**Example input**

```json
{
  "detailUrls": [
    "https://www.allovoisins.com/s/17557353"
  ],
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string |  | Display name or page title. Review rows use the provider name; directory rows use the entry label. |
| `id` | string \| null |  | Row identifier. Combine it with kind to distinguish providers, reviews, pages and directory entries. |
| `url` | string \| null |  | Link associated with the row. Metadata entries may append an item identifier after #. |
| `kind` | string \| null |  | Entity type, such as pro, review, company, about, press, privacy, product, theme, category-term, rental-object, commune, sitemap-map or an api- prefixed type. |
| `rowType` | string \| null |  | Provider rows use pro and individual reviews use review. Other rows may omit this field; use kind to identify them. |
| `type` | string \| null |  | Source record category when supplied on the row, such as demand or catalog. |
| `slug` | string \| null |  | Source URL identifier for a profile, company page, theme or directory entry. Not every row type has one. |
| `userId` | string \| null |  | Provider identifier shown on a provider card or profile, when available. |
| `siret` | string \| null |  | Published 14-digit business registration number. Available from profile collection or enrichDetails=true when the profile supplies it. |
| `averageRating` | number \| null |  | Rating shown on card or profile (0-5). Pro rows only. |
| `reviewsCount` | integer \| null |  | Total review count shown on card or profile. Pro rows only. |
| `proSlug` | string \| null |  | Review rows only: slug of the provider this review is about. |
| `proUrl` | string \| null |  | Review rows only: profile URL of the provider. |
| `proName` | string \| null |  | Review rows only: provider display name (copied to row.name for preview). |
| `proUserId` | string \| null |  | Review rows only: provider numeric user id when the parent pro row carried one. |
| `author` | string \| null |  | Reviewer display name as published, for example Jane Doe. |
| `authorSlug` | string \| null |  | Review rows only: reviewer profile slug when the review card links to one. |
| `authorProfileUrl` | string \| null |  | Review rows only: reviewer /p/{slug} URL. |
| `body` | string \| null |  | Review rows only: review body text. |
| `ratingValue` | number \| null |  | Review rows only: per-review rating (0-5). |
| `category` | string \| null |  | Review rows only: category label the reviewer tagged the review with. Different from categorySlug (input slug) and categoryId (rental numeric id). |
| `postedOn` | string \| null |  | Review rows only: localized date text as shown on the page ('posté le …'). For machine-readable dates use datePublished. |
| `datePublished` | string \| null |  | Review rows only: ISO datetime from the profile's JSON-LD review block. |
| `reviewIndex` | integer \| null |  | Review rows only: 0-based position on the profile page. |
| `phones` | array |  | Published phone entries with value and type. Provider rows normally contain an empty array; a visible provider phone or published press contact can be included. |
| `emails` | array |  | Published email entries with value and type. Provider rows are empty; company, about, press and privacy pages may supply contacts. |
| `address` | object |  | Available address components. Provider rows contain locality information but no private street address; company pages may include a published address. |
| `geo` | object |  | Approximate coordinates (latitude, longitude) when enrichDetails=true and the profile or registry supplies them. |
| `person` | object |  | Named contact, if available. Provider rows identify the provider; about rows can identify a founder. |
| `org` | object |  | Organization name and identifier when available. Profile identifiers can be SIRET numbers, while company-page identifiers can be registration numbers. |
| `web` | object |  | Website and published social links. Provider social links are included only when associated with the provider, not the platform footer. |
| `leadSource` | string \| null |  | Contact information source: search for list cards, detail for profile or company pages, and contact for press or privacy contacts. |
| `leadReveal` | string \| null |  | Whether contact information is visible, gated or absent. This does not guarantee every contact field is populated. |
| `leadAbsences` | object |  | Field-to-reason map explaining missing contact data. Each reason is an English code with a note, such as not_on_list_page (search card has no email); use leadReveal for stable contact-availability categories. |
| `market` | string \| null |  | French Republic market code (fr, gp, mq, gf, re, yt, pm, bl, mf, wf, pf, nc). |
| `country` | string \| null |  | ISO 3166-1 alpha-2 territory code stamped from the source postal code or commune (FR, GP, MQ, GF, RE, YT, PM, BL, MF, WF, PF, NC). |
| `departmentCode` | string \| null |  | French metropolitan or overseas department prefix (for example 59, 75, 971, 974) when resolved. |
| `authority` | string \| null |  | Source authority domain when supplied on the row. |
| `source` | string |  | Fixed preview value filled by the Actor: allovoisins.com when source is absent. A supplied source value is retained. |
| `sourceUrl` | string \| null |  | Page or public metadata URL associated with the extracted fields. |
| `scrapedAt` | string \| null |  | Time the row was produced, in ISO 8601 format. For saved catalogs, this is not the original source retrieval time. |
| `enriched` | boolean \| null |  | Whether profile details were merged into a provider list row. |
| `tagline` | string \| null |  | Short description of the services offered on the provider card. |
| `avatar` | string \| null |  | Provider image URL, when published. |
| `badge` | string \| null |  | Provider status label, such as a professional or individual account. |
| `score` | integer \| null |  | Numeric provider score supplied by AlloVoisins, when available. |
| `categorySlug` | string \| null |  | Service-category identifier associated with the row. Review category labels and rental categoryId values are separate fields. |
| `citySlug` | string \| null |  | Requested city identifier for provider rows. This differs from the numeric cityId and postalCode. |
| `neighborhood` | string \| null |  | Neighborhood label shown with the provider location. |
| `apeCode` | string \| null |  | Published APE business-activity code from profile details. |
| `legalForm` | string \| null |  | Published legal form of the provider or company. |
| `companyCreated` | string \| null |  | Business creation date as displayed on the profile. |
| `verifications` | array |  | Profile verification labels marked as confirmed. |
| `verificationChecks` | array |  | Profile verification checks, each with a label and verified flag. |
| `verifiedProfile` | boolean \| null |  | Whether the profile displays a verified-profile badge. |
| `matchesCount` | integer \| null |  | Displayed number of connections made by the provider. |
| `responseDelayMinutes` | integer \| null |  | Displayed response delay converted to minutes, when available. |
| `responseDelay` | string \| null |  | Response-delay text as displayed on the profile. |
| `dateInscription` | string \| null |  | Account registration date as displayed on the profile. |
| `description` | string \| null |  | Published description of the provider, theme or metadata entry. |
| `priceRange` | string \| null |  | Published profile price-range text, which may be empty. |
| `servesCuisine` | array |  | Cuisine labels from profile information, usually empty for this marketplace. |
| `compliments` | array |  | Provider compliment labels and counts, or individual review compliment labels. |
| `openingHours` | array |  | Published opening hours, with weekdays and opening and closing times. |
| `jsonLdTelephoneEmpty` | boolean \| null |  | Whether the profile telephone value is empty. |
| `jsonLdStreetEmpty` | boolean \| null |  | Whether the profile street-address value is empty. |
| `rcs` | string \| null |  | Company registration number published in the legal notices. |
| `vat` | string \| null |  | Company VAT number published in the legal notices. |
| `capital` | string \| null |  | Company share capital as displayed in the legal notices. |
| `cnil` | string \| null |  | Published CNIL declaration number, when present. |
| `founders` | array |  | Founders named on the about page, with their roles when available. |
| `childUrls` | array |  | Related professional-service article links from the marketing page, not provider profiles. |
| `termType` | string \| null |  | Directory-entry classification for categories, intents, rentals and communes. |
| `objectId` | integer \| string \| null |  | Rental rows and theme search entries: numeric object id. |
| `categoryId` | integer \| string \| null |  | Rental rows and api categories-item: numeric category id. Distinct from categorySlug (slug) and review.category (label). |
| `cityId` | integer \| string \| null |  | Numeric city id (rental/commune rows and api address_search items). Distinct from citySlug (slug), pathName, postalCode. |
| `postalCode` | string \| null |  | Postal code on city-postal and commune rows. |
| `pathName` | string \| null |  | commune rows only: URL path segment for the commune landing page. |
| `landingUrl` | string \| null |  | commune rows only: canonical landing URL. |
| `slot` | integer \| string \| null |  | Rental rows: positional slot in the /r/ grid. |
| `objectName` | string \| null |  | Theme service/rental search entries: object display name. |
| `momentSearchId` | integer \| string \| null |  | Theme search entries: moment_search_id. |
| `dayDuration` | integer \| null |  | Theme rental search entries: day duration. |
| `budget` | number \| null |  | Theme rental search entries: displayed budget. |
| `family` | string \| null |  | Sitemap rows: sub-map family (categories, objets, toutes-demandes-*, themes-du-moment, hub-services, services-departements, services-villes, profiles, allopro, hub-services-ids, services-ids-villes, other). |
| `familyNumber` | integer \| null |  | Numeric grouping identifier from a sitemap filename, when present. |
| `part` | integer \| null |  | Sitemap-map rows: numeric part suffix; null on index.xml. |
| `isIndex` | boolean \| null |  | Sitemap-map rows: true for the index.xml tail. |
| `lastmod` | string \| null |  | Sitemap rows: value. |
| `urlKind` | string \| null |  | sitemap-url rows: parsed URL classification (profile/category/city/theme/object/demand/other). |
| `submap` | string \| null |  | sitemap-url rows: which sub-map the URL came from. |
| `profileSlug` | string \| null |  | sitemap-url rows: extracted /p/ slug when urlKind=profile. |
| `themeId` | integer \| string \| null |  | theme rows and theme-search entries: numeric theme id; also on sitemap-url rows when urlKind=theme. |
| `themeSlug` | string \| null |  | theme rows: slug tail of /themes-du-moment/{id}/{slug}. |
| `blocks` | array |  | Content blocks associated with a seasonal theme. |
| `pictureUrl` | string \| null |  | Theme image URL. |
| `likesCount` | integer \| null |  | Displayed like count for a theme. |
| `sharesCount` | integer \| null |  | Displayed share count for a theme. |
| `momentCategoryId` | integer \| null |  | Category identifier associated with a theme. |
| `servicesFirst` | boolean \| null |  | Whether the theme presents service searches before rental searches. |
| `serviceSearches` | array |  | Service search presets associated with a theme, limited to 50 entries. |
| `rentalSearches` | array |  | Rental search presets associated with a theme, limited to 50 entries. |
| `relatedThemeIds` | array |  | theme rows: related theme ids. |
| `dataSource` | string \| null |  | Source freshness indicator. Saved reference data uses snapshot; other values can indicate live data or a theme data source. |
| `resource` | string \| null |  | api-* rows: resource name (categories, parent_categories, content, prestations_trends, address_search, moments/*). |
| `itemId` | integer \| string \| null |  | api-*-item rows: source id of the list entry (list index when the entry has no id field). |
| `itemIndex` | integer \| null |  | api-*-item rows: 0-based list position. |
| `nameField` | string \| null |  | Metadata field used as the display label, or index when no named label is present. |
| `payload` | object \| array \| null |  | One metadata entry or resource object. Nested lists are limited to 50 entries. |
| `payloadTruncated` | boolean \| null |  | Whether a nested metadata list was shortened to its size limit. |
| `httpStatus` | integer \| null |  | HTTP response status for a public metadata request, or null for saved reference data. |
| `query` | string \| null |  | Commune lookup text associated with address-search rows. |
| `isBestMatch` | boolean \| null |  | Whether this commune was selected as the closest match to the lookup. |
| `isSameNameCommune` | boolean \| null |  | Whether this commune name matches the lookup text. |
| `siren` | string \| null |  | Nine-digit SIREN from the official French company registry (enrichCompanyRegistry=true). |
| `vatNumber` | string \| null |  | Intra-community VAT number derived from the registry (enrichCompanyRegistry=true). |
| `nafCode` | string \| null |  | NAF/APE activity code from the official company registry (enrichCompanyRegistry=true). |
| `employeeBand` | string \| null |  | Employee headcount bracket from the official company registry (enrichCompanyRegistry=true). |
| `rgeCertified` | boolean \| null |  | Whether the registry lists an RGE (Reconnu Garant de l'Environnement) certification (enrichCompanyRegistry=true). |
| `companyRegistry` | object \| null |  | Official French company registry record: creation date, RGE certifications, directors and headquarters coordinates (enrichCompanyRegistry=true). |
| `demandId` | string \| null |  | Public demand identifier from /s/{id} on demand and demand-preview rows. |
| `title` | string \| null |  | Public demand heading on demand and demand-preview rows. |
| `demandUrl` | string \| null |  | Canonical /s/{id} URL of the public demand. |
| `postedLabel` | string \| null |  | Displayed posting timestamp label on public demand rows. |
| `locationText` | string \| null |  | Displayed commune and neighborhood text on public demand rows. |
| `city` | string \| null |  | Commune name extracted from a public demand or reverse-geocoding row. |
| `budgetText` | string \| null |  | Displayed budget label on public demand rows, such as 15€ or À définir. |
| `budgetAmount` | number \| null |  | Parsed numeric EUR budget on public demand rows when stated. |
| `categoryLabel` | string \| null |  | Displayed service or rental object category label on public demand rows. |
| `authorName` | string \| null |  | Public requester display name on demand rows. |
| `isClosed` | boolean \| null |  | Whether a public /s/{id} demand is marked closed or completed. |
| `demandLoginRequired` | boolean \| null |  | Whether reading the demand detail page requires login (false for public /s/{id} pages). |
| `capturedAt` | string \| null |  | ISO-8601 UTC timestamp recorded when the row was normalized for dataset delivery. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/allovoisins-providers.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `id` | example-plomberie-59 | sample-jardin-lille |
| `name` | Example Plomberie | Sample J. |
| `averageRating` | 4.9 | 4.7 |
| `reviewsCount` | 37 | 12 |
| `badge` | Auto-entrepreneur | Particulier |
| `tagline` | Dépannage plomberie et chauffe-eau | Entretien de jardin et taille de haies |
| `citySlug` | lille | lille |
| `categorySlug` | plombier | jardinier |
| `address` | Lille | Lille |
| `siret` | EXAMPLE00000001 |  |
| `nafCode` | 43.22A |  |
| `url` | https://www.allovoisins.com/p/example-plomberie-59 | https://www.allovoisins.com/p/sample-jardin-lille |

Email columns stay empty, a phone appears only where a profile shows it openly, and SIRET appears only when profile details is ticked and published.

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
Use the OpenData MCP server to collect AlloVoisins Providers data. Request: Service: Plumbing (plomberie), Town in France: lille, Add profile details (SIRET, street, coordinates) ticked. Return up to 20 rows (one row per entity) as a table with these columns: id, name, averageRating, reviewsCount, badge, tagline, citySlug, categorySlug, address, siret. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of AlloVoisins Providers (12 columns, one row per entity). Filter for providers with a SIRET business registration number to keep registered businesses. Sort by the number of reviews to compare providers. Group by business activity to compare trades when registry information is included. Use only the values in the file and point out empty columns instead of guessing. Note: Email columns stay empty, a phone appears only where a profile shows it openly, and SIRET appears only when profile details is ticked and published.
```

## n8n, Clay and Make

All three run `lentic_clockss/allovoisins-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~allovoisins-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchType": "category", "market": "fr", "citySlug": "paris", "categorySlug": "plombier", "enrichDetails": true, "enrichCompanyRegistry": true, "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/allovoisins-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/allovoisins-scraper",
  "input": {
    "searchType": "category",
    "market": "fr",
    "citySlug": "{{City slug}}",
    "categorySlug": "plombier",
    "enrichDetails": true,
    "enrichCompanyRegistry": true,
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape AlloVoisins?

AlloVoisins Scraper uses 4-event pay-per-event pricing with Apify plan volume discounts. Platform compute usage is included. Each `apify-actor-start` event costs `$0.001` across all plans (one event per GB of allocated memory, minimum one event; the default 256 MB allocation costs `$0.001` to start).

| Apify plan | Actor start (`apify-actor-start`) | Standard row (`result-item`) | Enriched profile (`provider-detail`) | Review row (`review`) |
| --- | --- | --- | --- | --- |
| Free | $0.001 | $0.002 ($2.00 / 1k) | $0.003 ($3.00 / 1k) | $0.001 ($1.00 / 1k) |
| Starter | $0.001 | $0.002 ($2.00 / 1k) | $0.003 ($3.00 / 1k) | $0.001 ($1.00 / 1k) |
| Scale | $0.001 | $0.0018 ($1.80 / 1k) | $0.0027 ($2.70 / 1k) | $0.0009 ($0.90 / 1k) |
| Business | $0.001 | $0.0015 ($1.50 / 1k) | $0.0023 ($2.30 / 1k) | $0.0008 ($0.80 / 1k) |
| Platinum | $0.001 | $0.0013 ($1.30 / 1k) | $0.0019 ($1.90 / 1k) | $0.0007 ($0.70 / 1k) |
| Diamond | $0.001 | $0.0011 ($1.10 / 1k) | $0.0016 ($1.60 / 1k) | $0.0006 ($0.60 / 1k) |

- **`result-item`:** unenriched provider list cards, public `/s/{id}` demands, demand previews, rentals, rental objects, categories, communes, public API items and company pages.
- **`provider-detail`:** provider rows enriched from `/p/` profile pages (`profile` mode, `/p/` URLs, or provider lists with `enrichDetails=true`).
- **`review`:** individual customer review rows emitted when `includeReviews=true`.

`maxResults` applies per input (default `70`, collected in parts of `70`), shared across all row types. Free-plan runs are capped at `200` rows per run and `10` runs, and **Maximum cost per run** (`maxTotalChargeUsd`) caps your total spend automatically.

Example on the Free plan: 2 standard rows plus start cost `2 × $0.002 + $0.001 = $0.005`, while 3 enriched `/p/` profiles plus start cost `3 × $0.003 + $0.001 = $0.010`. A valid zero-row run charges no row events (only the start fee).

### Limitations

- One order covers one service and French town, with 1 to 5,000 rows; paris covers all 20 arrondissements.
- Department codes such as nord-59 return no rows, and rentals and demand previews are not included.
- Registry information requires profile details to be selected and a published SIRET business registration number.

- French Republic territories only (`FR` and 11 DOM-TOM/COM territories); foreign country codes are rejected.
- Free-text keyword SERP (`/searches`), interactive map pins, login-gated account endpoints (`municipalities_search`, `cities_around`, `aggregate_ratings`, `partners`) and private member messaging are out of scope.
- Page and profile modes collect up to `200` rows per request (`5,000` in static/API list modes with `offset` pagination).
- Reviews require profile collection (`profile` mode or `enrichDetails=true`) and share the `maxResults` budget.

## FAQ

**What information is in the AlloVoisins providers file?**

Each row describes a provider and their service, locality and profile link. You can compare ratings, review counts and badges showing provider type and verification. Optional profile details add a street address, approximate map position and SIRET business registration number. Optional registry information adds company and tax registration, business activity, staff size and RGE certification.

**How do I choose the city and trade for an AlloVoisins order?**

Two choices are required: Town in France, such as lille, lyon, paris or paris-11e-arrondissement, and Service, picked from 156 AlloVoisins services such as Plumbing (plomberie), Electrician (installation électrique), Gardener (jardinier) or House cleaning (ménage). Then tick the extras you want: profile details and French company registry data. Registry data needs profile details ticked as well.

**Does the AlloVoisins file include phone numbers or emails?**

Usually not. Many providers are private individuals: rows carry their public name, town and rating, and profile details can add a street, approximate map position and SIRET where the provider publishes them. Email columns stay empty, and a phone number appears only where a profile page shows it openly. SIRET and registry data appear only for providers who publish a SIRET, and registry data can name the company's directors. Only France is covered; rentals and demand previews are not included. One order can ask for 1 to 5,000 rows.

**How do I find registered plumbers in Lille on AlloVoisins?**

Order lille with Plumbing (plomberie) and tick profile details and French company registry data. Filter for providers with a SIRET business registration number to keep registered businesses. Compare their business activity, staff size and RGE certification. Sort by number of reviews to put the most-reviewed providers first, ready for B2B outreach.

**When will my AlloVoisins provider list be delivered?**

Most orders arrive within 24–48 hours of payment and at the latest within 72 hours. The provider pages, and registry details when ticked, are read after you order. If the town and service have fewer providers than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. The CSV is downloaded from your order page.

**Is it legal to scrape AlloVoisins?**

This Actor reads public pages without signing in. Review the site's terms of service and comply with GDPR and French data-protection law when processing personal data.

**Which countries and overseas territories are supported?**

Metropolitan France ( fr ) and 11 French Overseas territories ( gp , mq , gf , re , yt , pm , bl , mf , wf , pf , nc ), plus dom-tom and all . Unserved foreign codes ( be , ch ) return INVALID_INPUT .

**Can I scrape public `/s/{id}` demand pages without an account?**

Yes. Pass /s/{id} links in detailUrls , IDs in demandIds , or set searchType="demand" to discover and enrich regional demands.

**How does the 4-event pricing work?**

Standard rows ( result-item ) start at $0.002 on Free, enriched /p/ profiles ( provider-detail ) at $0.003 , and reviews ( review ) at $0.001 , plus $0.001 per start event, with automatic plan discounts down to Diamond.

**Why did my run end as ABORTED?**

Runs that hit their timeout finish as SUCCEEDED with partial rows and nextCursor . ABORTED means the run was stopped externally; use Abort gracefully to retain collected rows and a continuation cursor.

**Why are phone numbers or emails empty on provider rows?**

AlloVoisins gates direct member phone calls and private messaging behind authenticated member flows. The Actor only extracts publicly visible information and records transparent English reason codes in leadAbsences .

**Why did a rural or overseas commune return zero rows?**

Some smaller metropolitan or overseas communes legitimately have zero listed providers for a niche category. Those runs finish SUCCEEDED with emptyReason="NO_MATCH" and zero row charges.

## Related local business sources

- [Angi Contractors | Ratings, Review Counts & Award Flags](angi-com.md)
- [Care.com Caregivers & Care Businesses | Ratings & Cities](care-com.md)
- [Google Maps US Businesses | Phones, Websites & Ratings](google-maps-scraper.md)
- [HomeStars Contractors | Ratings, Phones & Websites](homestars-com.md)
- [Jiffy Home-Service Pros | Ranks, Ratings & Contacts](jiffyondemand-com.md)
- [TaskRabbit Featured Taskers | Ratings, Tasks & Badges](taskrabbit-com.md)
- [US Building Permits & Licenses | Cost, Contractor & Status](us-permits-licenses.md)
- [Yelp Business Leads | Ratings, Phones & Addresses by City](yelp-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
