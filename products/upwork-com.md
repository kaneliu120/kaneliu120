# Upwork Jobs & Freelance Demand

**Upwork 兼职职位与自由职业需求表**

Jobs & talent / 招聘 · Source: upwork.com · Full web page: [https://kaneliu120.github.io/datasets/upwork-com/](https://kaneliu120.github.io/datasets/upwork-com/)

Public Upwork job postings for your keyword, or the current public feed, as a CSV with budget, skills and posting date per row, plus proposal count and client country on the first 5 postings of a run.

| | |
|---|---|
| Coverage | Public Upwork job listings, freelancer profiles and Project Catalog services with budgets, skills and rates, one row per entity. |
| Collection modes | Jobs, Freelancers, Project Catalog, Sitemap |
| Row contract | 1 row = 1 entity. Each row is one public Upwork job for your Job search words, or the current public feed if you leave them empty. |
| Output fields | 107 documented; free sample has 44 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/upwork-jobs-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/upwork-jobs-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/upwork-jobs-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/upwork-jobs-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/upwork-com/openapi.json) |
| Apify Store | [Apify Actor upwork-jobs-scraper](https://apify.com/lentic_clockss/upwork-jobs-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/upwork-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Jobs and Talent Data team)](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/upwork-jobs-freelancers-and-services) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-upwork.opendata.best/s/upwork-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source upwork-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/upwork-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/upwork-jobs-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/upwork-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/upwork-com/](https://kaneliu120.github.io/datasets/upwork-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/upwork-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/upwork-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per job posting, read from public Upwork pages without signing in.

You can compare job titles, descriptions, skills, experience levels and posting dates. Disclosed budgets show an hourly range or a fixed price, with empty budgets if not stated. Links take you back to the jobs. By default, the first 5 postings add proposal counts and public client details, such as country, city, spending and payment verification. Company names and time zones appear when the site shows them and can be empty.

### What the file contains

- **Jobs and requirements.** You can read job titles and descriptions and compare skills, experience levels and posting dates, with links to the jobs.
- **Budgets and work type.** You get hourly ranges or fixed-price budgets for each work type, with undisclosed budgets left empty.
- **Proposals and client details.** The first 5 postings add proposal counts, client locations, spending and payment verification, with company names and time zones possibly empty.

### What does Upwork Scraper do?

Upwork Scraper collects public data from `upwork.com` for job research, talent discovery and service comparisons. Each dataset row represents one entity, identified by `rowType`. It does not apply for jobs, send messages or access private account data.

- **Jobs** (`jobs`): keyword search or the current public feed.
- **Freelancers** (`freelancers`): profiles, category listings or keyword search.
- **Project Catalog** (`services`): service listings, with optional keywords.
- **Sitemap** (`sitemap`): published URLs, not full page details.
- **Job detail enrichment**: enabled by default, limited by `maxDetailItems`. It fills the same job row rather than creating another billed row.

### What data can you extract from Upwork?

Availability varies by page. Missing values remain empty or `null`; examples below illustrate formats, not guaranteed values.

#### Job rows (`job`)

| Field | Description | Example |
| --- | --- | --- |
| `jobId` | Upwork job identifier | `1234567890` |
| `title` | Job title | `Python data pipeline` |
| `description` | Public description | `Build a reporting pipeline` |
| `jobUrl` | Link to the job | `https://www.upwork.com/jobs/_~021234567890` |
| `searchKeyword` | Search phrase; `all` for the unfiltered feed | `python developer` |
| `jobType` | Hourly or fixed-price work | `hourly` |
| `hourlyMin` | Minimum hourly budget | `25` |
| `hourlyMax` | Maximum hourly budget | `50` |
| `fixedPrice` | Fixed-price budget, when present | `500` |
| `skills` | Public skill tags | `["Python", "SQL"]` |
| `experienceLevel` | Requested experience | `Intermediate` |
| `proposalsRaw` | Proposal count or range as text | `5 to 10` |
| `proposalsMid` | Numeric interpretation of that count or range | `8` |
| `clientCountry` | Public client country | `Canada` |
| `clientTotalSpent` | Public client spending as text | `10000.0` |
| `paymentVerified` | Public payment-verification flag | `true` |
| `postedAt` | Source posting timestamp | `2026-10-20T12:00:00Z` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00+00:00` |

#### Freelancer rows (`freelancer`)

| Field | Description | Example |
| --- | --- | --- |
| `id` | Profile identifier | `~01example` |
| `profileUrl` | Public profile link | `https://www.upwork.com/freelancers/~01example` |
| `firstName` | Public first name | `Jane` |
| `title` | Professional headline | `Data engineer` |
| `hourlyRate` | Displayed hourly rate | `45` |
| `country` | Public country | `Portugal` |
| `totalEarnings` | Public earnings, when available | `null` |
| `rating` | Public rating, when available | `4.9` |

#### Service rows (`service`)

| Field | Description | Example |
| --- | --- | --- |
| `id` | Service identifier | `1234567890` |
| `url` | Project Catalog link | `https://www.upwork.com/services/product/example-1234567890` |
| `title` | Service title | `A Python reporting dashboard` |
| `priceFrom` | Starting price | `50` |
| `priceTo` | Upper price, when shown | `200` |
| `deliveryDays` | Delivery time in days | `3` |
| `freelancerName` | Public seller name | `Jane Doe` |
| `rating` | Service rating | `4.9` |
| `reviewsCount` | Review count | `12` |

#### Category rows (`service_category`)

Directory results can include categories. These are distinct from service offers; an empty service search currently returns offers, not a category-tree export.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Category identifier | `123` |
| `categoryUrl` | Category link | `https://www.upwork.com/services/development-it` |
| `label` | Category name | `Development & IT` |
| `level` | Category depth, when supplied | `1` |

#### Sitemap rows (`sitemap_url`)

| Field | Description | Example |
| --- | --- | --- |
| `url` | Published Upwork URL | `https://www.upwork.com/freelancers/~01example` |
| `sitemapKind` | URL category | `freelancer` |
| `sitemapShard` | Sitemap containing the URL | `https://www.upwork.com/sitemaps/freelancers-1.xml` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00+00:00` |

### How to scrape Upwork

1. Open Upwork Scraper in Apify Console.
2. Choose `collectionSurface` and fill the relevant keyword or URL field.
3. Set `maxItems` to `3` for a small first run.
4. Click **Start**, then inspect the dataset when the run finishes.
5. Download rows or read them through the API.

An empty JSON input `{}` searches for the form's prefilled `python developer` phrase, with a limit of 3 rows. This is an example run, not a free run: normal pricing applies. Sending `keywords: []` deliberately selects the unfiltered feed instead. Non-job selections do not substitute the example.

#### Jobs

Leave `collectionSurface` as `jobs`. Enter up to 10 English phrases or clear `keywords` for the public feed. `scrapeDetails` enriches up to `maxDetailItems` jobs with available client and proposal information.

#### Freelancers

Set `collectionSurface` to `freelancers`. Supply `profileUrls` for specific profiles, `categoryUrls` for category listings, or `keywords` for talent search. Profile URLs take precedence over category URLs, which take precedence over keywords. A profile URL alone does **not** switch the surface automatically.

#### Project Catalog

Set `collectionSurface` to `services`. Enter keywords for specific services, or send an empty keyword list for unfiltered service listings. Clear the form's example keyword if you do not want it used.

#### Sitemap

Set `collectionSurface` to `sitemap`. No keyword is needed. Use `maxItems` to limit URL rows; sitemap membership does not guarantee that a page is still accessible.

### What you can do with it

- Filter by hourly or fixed-price work before comparing budgets.
- Sort by posting date to find the newest jobs.
- Compare hourly ranges with proposal counts on rows that contain both.

### Why use this Upwork scraper?

- **Pay per delivered row.** Only rows written to the dataset incur a row charge; the start fee is separate.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Inspect failures.** Input reports and error records distinguish invalid input from unavailable data.
- **Compare public data.** Budgets, skills and client details support research without inventing missing values.
- **Use several inputs.** Collect multiple keywords or freelancer URLs in one run.
- **No proxy setup.** You do not need to set up proxies or supply an Upwork login.

## 中文说明

每条是按“职位搜索词”找到的一个 Upwork 公开职位；留空则获取当前公开职位列表。选择“排序方式”，比较预算、技能和发布日期，前 5 个职位还含投标数和客户信息。

你会得到一份文件，每条是一则招聘信息，来自无需登录即可查看的 Upwork 公开页面。

你可以比较职位名称、介绍、技能、经验级别和发布日期。公开预算显示为时薪范围或固定价格，未说明预算时留空；链接可返回职位页面。默认前 5 个职位会补充投标数和公开客户信息，例如国家、城市、消费金额及付款认证。公司名称和时区仅在网站显示时出现，也可能留空。

- **职位与要求**：可阅读职位名称和介绍，比较技能、经验级别及发布日期，并查看职位链接。
- **预算与工作类型**：包含各类工作的时薪范围或固定价格预算，未公开的预算会留空。
- **投标与客户信息**：前 5 个职位补充投标数、客户位置、消费金额和付款认证，公司名称及时区可能留空。

**用法**

- 先筛选按小时或固定价格计费的工作，再比较预算。
- 按发布日期排序，查找最新职位。
- 在两项信息都有的记录中，比较时薪范围和投标数。

**限制**

- “职位搜索词”留空则获取当前公开职位列表，无需登录。
- 表单没有仅按小时、仅固定价格或介绍详细程度选项，请在下载后按工作类型筛选。
- 默认仅为前 5 个职位补充投标数和公开客户信息，未公开预算仍会留空。
- 不含客户邮箱、私信或代投标；可订购 1 到 100,000 条，搜索范围较窄时可能返回更少。

## Input parameters

All 15 parameters of the Apify Actor `lentic_clockss/upwork-jobs-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `keywords` | Search keywords | array | — | Enter up to 10 search phrases for jobs, freelancer search or Project Catalog services. An empty list requests unfiltered results; an empty jobs input without any target uses the small prefilled example. |
| `collectionSurface` | Collection surface | string | default `"jobs"`; one of `jobs`, `freelancers`, `services`, `sitemap` | Choose public jobs, freelancer profiles, Project Catalog services or sitemap URLs. Services uses keywords when provided; an empty keyword list returns unfiltered service listings. |
| `maxItems` | Max results per keyword or URL | integer | default `70`; 1–500 | Maximum Dataset rows for each keyword, freelancer profile URL, or freelancer category URL (1–500). Default: 70. Larger requests are collected in parts of at most 70 rows when continuation is available. All row types count together, and the run stops at your maximum total charge. Free Apify plan: 200 rows per run and 10 runs. |
| `profileUrls` | Freelancer profile URLs | array | — | Public Upwork freelancer profile links, used only when collectionSurface is freelancers. These take precedence over categoryUrls and keywords; invalid links stop the run with the expected URL format. |
| `categoryUrls` | Freelancer category URLs | array | — | Upwork freelancer category links, such as https://www.upwork.com/hire/python-developers/. Used only for freelancers when no profileUrls are supplied; takes precedence over keywords. |
| `sort` | Sort order | string | default `"recency"`; one of `recency`, `relevance`, `relevance+desc`, `client_total_charge+desc`, `client_rating+desc` | Use recency for newest jobs or relevance for best matches. The other listed options are retained for compatibility but are not supported by current collection. |
| `scrapeDetails` | Enrich from job detail pages | boolean | default `true` | Enrich a limited number of job rows with public client, proposal and budget details. Enabled by default; enrichment does not create extra billed rows. |
| `maxDetailItems` | Maximum detail pages | integer | default `5`; 0–50 | Maximum number of jobs to enrich when scrapeDetails is enabled, from 0 to 50. Missing public values remain empty. |
| `maxPagesPerKeyword` | Pages per keyword | integer | default `1`; 1–10 | Page setting retained for compatibility, from 1 to 10. Current collection follows the row limit rather than this setting; use maxItems to bound results. |
| `maxShards` | Sitemap file limit (legacy) | integer | default `0`; 0–500 | Legacy sitemap setting, from 0 to 500, where 0 means no requested limit. Current collection does not enforce this setting; use maxItems to limit URL rows. |
| `maxUrlsPerShard` | URLs per sitemap file (legacy) | integer | default `0`; 0–10000 | Legacy sitemap setting, from 0 to 10000, where 0 means no requested limit. Current collection does not enforce this setting; use maxItems to limit URL rows. |
| `timeoutSecs` | Request timeout | integer | default `90`; 30–180 | Timeout for an individual request, from 30 to 180 seconds. This is separate from the Actor run timeout in run options. |
| `debug` | Developer diagnostics | boolean | default `false` | Leave disabled. Used only by the developer for testing. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keywords": [
    "python developer"
  ],
  "maxItems": 3
}
```

**Example input**

```json
{
  "collectionSurface": "freelancers",
  "keywords": [
    "python developer"
  ],
  "maxItems": 3
}
```

**Example input**

```json
{
  "collectionSurface": "services",
  "keywords": [
    "dashboard"
  ],
  "maxItems": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  |  |
| `id` | string \| null |  | Identifier of the entity in this row. Its format depends on rowType; sitemap rows use the URL itself. |
| `jobId` | string \| null |  |  |
| `title` | string \| null |  |  |
| `description` | string \| null |  |  |
| `jobUrl` | string \| null |  |  |
| `searchKeyword` | string \| null |  |  |
| `companyName` | string \| null |  |  |
| `tags` | array \| null |  |  |
| `location` | string \| null |  |  |
| `salary` | string \| null |  |  |
| `jobType` | string \| null |  |  |
| `hourlyMin` | number \| null |  |  |
| `hourlyMax` | number \| null |  |  |
| `fixedPrice` | number \| null |  |  |
| `proposalsRaw` | string \| null |  |  |
| `proposalsMid` | integer \| null |  |  |
| `experienceLevel` | string \| null |  |  |
| `skills` | array \| null |  |  |
| `duration` | string \| null |  |  |
| `postedAt` | string \| null |  |  |
| `clientCountry` | string \| null |  |  |
| `clientCity` | string \| null |  |  |
| `clientTotalSpent` | string \| null |  |  |
| `clientTotalAssignments` | integer \| number \| null |  |  |
| `clientCompanyName` | string \| null |  |  |
| `clientHireRate` | string \| null |  |  |
| `paymentVerified` | boolean \| null |  |  |
| `source` | string \| null |  | Source label: upwork for general results, profileBrowse for profile listings, talentSearch for talent results, or upwork-sitemap for sitemap URLs. |
| `searchUrl` | string \| null |  |  |
| `page` | integer \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `profileId` | string \| null |  |  |
| `profileUrl` | string \| null |  |  |
| `firstName` | string \| null |  |  |
| `country` | string \| null |  |  |
| `categoryUrl` | string \| null |  |  |
| `url` | string \| null |  |  |
| `hourlyRate` | string \| number \| null |  |  |
| `totalEarnings` | string \| number \| null |  |  |
| `rating` | number \| null |  |  |
| `collectionSurface` | string \| null |  |  |
| `phones` | array \| null | Phones | Public client phone numbers. These are not available on public job pages, so the list is empty; Upwork platform contact numbers are not substituted. |
| `emails` | array \| null | Emails | Public client email addresses. These are not available on public job pages, so the list is empty; Upwork platform email addresses are not substituted. |
| `address` | object \| null | Address | Public client location when available from job details. Country or locality may be present; street, unit and full address remain empty when not published. |
| `geo` | object \| null | Geo | Client latitude and longitude. These are not available on public Upwork job pages. |
| `person` | object \| null | Person | Public hiring-client name and role, when available. Public job pages do not supply these details; platform staff names are not substituted. |
| `org` | object \| null | Organization | Public client company name and identifier, when available. Upwork platform information is not used as the client company. |
| `web` | object \| null | Web | Public client website and social links. Public job pages do not supply these details. |
| `leadSource` | string \| null | Lead source | Where public client information was found, such as search or detail. |
| `leadReveal` | string \| null | Lead reveal | Availability of public client information, such as visible or absent. |
| `leadAbsences` | object \| null | Lead absences | Reasons why individual contact fields are empty or unavailable. Each value is an English code with a note, such as not_verified (no phone in this row's data; Upwork's own company phone is never written). |
| `label` | string \| null |  |  |
| `level` | integer \| null |  |  |
| `priceFrom` | number \| null |  |  |
| `priceTo` | number \| null |  |  |
| `deliveryDays` | integer \| null |  |  |
| `reviewsCount` | integer \| null |  |  |
| `tier` | string \| null |  |  |
| `freelancerName` | string \| null |  |  |
| `freelancerUrl` | string \| null |  |  |
| `totalApplicants` | integer \| null |  |  |
| `sitemapKind` | string \| null |  |  |
| `sitemapShard` | string \| null |  |  |
| `matchedKeywords` | array \| null |  | Search phrases that produced this row. searchKeyword contains the current phrase. |
| `buyerScore` | number \| null |  | Public client rating, when available. |
| `buyerCountry` | string \| null |  | Public client country; the same location may also appear in clientCountry. |
| `buyerCity` | string \| null |  | Public client city; the same location may also appear in clientCity. |
| `buyerTimezone` | string \| null |  | Public client timezone, when available. |
| `totalHired` | integer \| null |  | Number of people hired for the job, when published. |
| `totalInvitedToInterview` | integer \| null |  | Number of interview invitations for the job, when published. |
| `numberOfPositionsToHire` | integer \| null |  | Number of positions the client plans to fill, when published. |
| `professionalHeadline` | string \| null |  | Freelancer headline (mirrors title). |
| `overview` | string \| null |  | Freelancer bio/description text. |
| `city` | string \| null |  | Freelancer city. |
| `state` | string \| null |  | Public freelancer state or region. |
| `countryCodeIso2` | string \| null |  | ISO-3166 alpha-2 country code. |
| `memberSince` | string \| null |  | Freelancer membership start date, when published. |
| `englishLevel` | string \| null |  | Publicly listed English proficiency. |
| `hourlyRateUsd` | number \| null |  | Freelancer hourly rate in US dollars, when available. |
| `averageRecentCharge` | number \| null |  | Public recent average charge per job, when available. |
| `averageRecentEarnings` | number \| null |  | Public recent average earnings, when available. |
| `topRated` | boolean \| null |  | Top Rated badge. |
| `topRatedPlus` | boolean \| null |  | Top Rated Plus badge. |
| `jobSuccess` | number \| null |  | Job Success score (0-100). |
| `totalJobs` | integer \| null |  | Total jobs worked. |
| `hoursWorked` | number \| null |  | Total hours billed. |
| `badges` | array \| null |  | Skill / award badges. |
| `certificates` | array \| null |  | Publicly listed freelancer certificates. |
| `agency` | boolean \| null |  | Whether freelancer belongs to an agency. |
| `agencyName` | string \| null |  | Agency display name. |
| `social` | array \| null |  | Social profile URLs. |
| `website` | string \| null |  | Public freelancer website, when available. |
| `portfolio` | array \| null |  | Public portfolio links, when available. |
| `videoUrl` | string \| null |  | Public freelancer introduction video link, when available. |
| `lastName` | string \| null |  | Public freelancer last name, when available. |
| `totalFeedback` | integer \| null |  | Public feedback count, when available. |
| `browseCategoryUrl` | string \| null |  | Freelancer category page associated with this profile result. |
| `freelancerCipher` | string \| null |  | Upwork identifier of the service seller, when available. |
| `coverImageUrl` | string \| null |  | Service card cover image URL. |
| `price` | number \| null |  | Displayed service price when supplied as a single amount. Other results may provide priceFrom and priceTo instead. |
| `category` | string \| null |  | Public service category label, when available. |
| `sellerName` | string \| null |  | Public service seller display name, when available. |
| `serviceUrl` | string \| null |  | Public service link, when available. |
| `ontologyId` | string \| null |  | Upwork category classification identifier, when available. |
| `seoTitle` | string \| null |  | Public category search title, when available. |
| `conceptId` | string \| null |  | Upwork category identifier, when available. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/upwork-jobs-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `rowType` | job | job | job |
| `id` | ~022126107153247329137 | ~022126105977682779728 | ~022126048112010383162 |
| `jobId` | 2126107153247329137 | 2126105977682779728 | 2126048112010383162 |
| `title` | End-to-End Automated AI System for YouTube Trend Analysis, Short/Long Video Cre… | Join Opsentra: Freelance AI Automation & Software Team (Remote, Per Project) | Schwab Trader API developer for automated options spread trading bot (Python) |
| `description` | Project Description: I am looking for a developer or engineering team with stro… | Opsentra is a new AI automation and software company in the UAE. We help busine… | I'm looking for an experienced developer to build a private trading bot for my … |
| `jobUrl` | https://www.upwork.com/jobs/_~022126107153247329137 | https://www.upwork.com/jobs/_~022126105977682779728 | https://www.upwork.com/jobs/_~022126048112010383162 |
| `searchKeyword` | python automation | python automation | python automation |
| `searchUrl` | https://www.upwork.com/nx/search/jobs/?q=python+automation&sort=recency&per_pag… | https://www.upwork.com/nx/search/jobs/?q=python+automation&sort=recency&per_pag… | https://www.upwork.com/nx/search/jobs/?q=python+automation&sort=recency&per_pag… |
| `page` | 1 | 1 | 1 |
| `scrapedAt` | 2026-11-27T01:13:46.116489+00:00 | 2026-11-27T01:13:46.116489+00:00 | 2026-11-27T01:13:46.116489+00:00 |
| `source` | upwork | upwork | upwork |
| `jobType` | hourly | hourly | fixed |
| `hourlyMin` | 20 |  |  |
| `hourlyMax` | 38 |  |  |
| `fixedPrice` |  |  | 4000 |
| `skills` | ["Python","Video Editing","Graphic Design","Machine Learning","Video Production… | ["Automation","API"] | ["Trading Automation","API Integration","Robotic Process Automation","AI Builde… |
| `postedAt` | 2026-11-27T00:14:03.287Z | 2026-11-27T00:09:15.991Z | 2026-11-26T22:44:09.154Z |
| `duration` | 1 to 3 months | 1 to 3 months | 1 to 3 months |
| `experienceLevel` | ExpertLevel | IntermediateLevel | ExpertLevel |
| `proposalsRaw` | 14 | 23 | 26 |
| `proposalsMid` | 14 | 23 | 26 |
| `clientCountry` | Ecuador | United Arab Emirates | United States |
| `clientCity` |  |  | Monroe |
| `clientTotalSpent` |  |  | 3167.29 |
| `clientHireRate` | 0 | 0 | 14 |
| `clientTotalAssignments` | 0 |  | 14 |
| `clientCompanyName` |  |  |  |
| `paymentVerified` | false | true | true |
| `totalApplicants` | 14 | 23 | 26 |
| `totalHired` | 0 | 0 | 0 |
| `totalInvitedToInterview` | 0 | 6 | 3 |
| `numberOfPositionsToHire` | 1 | 1 | 1 |
| `buyerScore` | 0 |  | 4.91 |
| `buyerCountry` | Ecuador | United Arab Emirates | United States |
| `buyerCity` |  |  | Monroe |
| `buyerTimezone` |  |  |  |
| `matchedKeywords` | ["python automation"] | ["python automation"] | ["python automation"] |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":"Monroe","region":null,"postalCode":null,… |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":null,"id":null} | {"name":null,"id":null} | {"name":null,"id":null} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_verified (no client phone on Upwork search or job pages; Apply i… | {"phones":"not_verified (no client phone on Upwork search or job pages; Apply i… | {"phones":"not_verified (no client phone on Upwork search or job pages; Apply i… |

Budgets stay empty when undisclosed; proposal and client details are added only to the first 5 postings by default.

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
Use the OpenData MCP server to collect Upwork Jobs & Freelance Demand data. Request: Job search words: python automation; Order of results: Newest first. Return up to 20 rows (one row per entity) as a table with these columns: id, jobId, title, description, jobUrl, searchKeyword, searchUrl, source, jobType, hourlyMin. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Upwork Jobs & Freelance Demand (44 columns, one row per entity). Filter by hourly or fixed-price work before comparing budgets. Sort by posting date to find the newest jobs. Compare hourly ranges with proposal counts on rows that contain both. Use only the values in the file and point out empty columns instead of guessing. Note: Budgets stay empty when undisclosed; proposal and client details are added only to the first 5 postings by default.
```

## n8n, Clay and Make

All three run `lentic_clockss/upwork-jobs-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~upwork-jobs-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keywords": ["python developer"], "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/upwork-jobs-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/upwork-jobs-scraper",
  "input": {
    "keywords": [
      "{{Search keywords}}"
    ],
    "maxItems": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.002 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Upwork?

The Actor uses pay-per-event pricing. Every row type has the same price. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.002 | $2.00 |
| Starter | $0.005 | $0.0018 | $1.80 |
| Scale | $0.005 | $0.0016 | $1.60 |
| Business | $0.005 | $0.0014 | $1.40 |
| Platinum | $0.005 | $0.0014 | $1.40 |
| Diamond | $0.005 | $0.0014 | $1.40 |

The start event is charged per GB of allocated memory, with a minimum of one event. At the default **512 MB**, a normal run start costs **$0.005**.

- `maxItems` applies to each keyword or URL input, defaults to 70, and accepts up to 500. Larger requests are collected in parts of at most 70 rows when more results are available.
- All row types share the per-input limit. An unfiltered search counts as one input.
- Free Apify plan users have a limit of 200 rows per run and 10 runs of this Actor.
- Set **Maximum cost per run** to cap the whole run (`maxTotalChargeUsd` in the API).
- The Apify Free plan includes **$5.00** in monthly usage credit (about **2,499 rows** at `$0.002` per row across Free-plan runs capped at 200 rows per run).

Example: three keywords returning 50 rows each produce 150 billed rows. At 512 MB, the normal start plus rows cost `150 × $0.002 + $0.005 = $0.305` on the Free plan. A row limit is a ceiling, not a promise that enough matches exist.

### Limitations

- An empty Job search words entry uses the current public feed, without signing in.
- Hourly-only, fixed-price-only and description-depth options are not on the form; filter by work type after download.
- Proposal and public client details are added only to the first 5 postings by default, and undisclosed budgets remain empty.
- Client emails, private messages and bidding are excluded; you can order 1 to 100,000 rows, but narrow searches may return fewer.

- Public Upwork data only; no applications, private messages or private proposals.
- No country filter, historical archive or automatic translation is exposed in the input form.
- Page changes, removed listings and unavailable fields can reduce results.
- `relevance+desc`, `client_total_charge+desc` and `client_rating+desc` remain in the form for compatibility but are rejected during collection. Use `recency` or `relevance`.
- Sitemap URLs are discovery records, not enriched jobs or profiles.
- `maxPagesPerKeyword`, `maxShards` and `maxUrlsPerShard` should not be used as hard limits for current collection. Use `maxItems` and the run cost cap.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Upwork jobs file?**

Each row describes a job with its title, skills, experience level, posting date and page link. You can compare hourly ranges or fixed-price budgets, which stay empty if undisclosed. By default, the first 5 postings add proposal counts and public client details, including location, spending and payment verification. Company names and time zones can be empty. The sample on this page shows the exact column names.

**What do I enter to order Upwork jobs, and can I leave the keyword empty?**

Enter a keyword such as python automation in the Job search words box, or leave it empty to get the current public feed of all postings. Choose the Order of results: Newest first or Best match. There is no hourly or fixed-price filter; filter by job type in the file to keep hourly or fixed-price jobs. Then set the row maximum.

**What Upwork data is included, and what is not?**

Public job postings only, with no login. By default, the first 5 postings add proposal counts and public client details, including country, city, spending and payment verification. Company names and time zones appear when the site shows them and can be empty. Client emails and private messages are excluded. Search results change, and narrow searches can return fewer rows. No proposals or bids are sent for you. An order can ask for 1 to 100,000 rows.

**How can I compare Upwork hourly rates with proposal counts for a skill?**

Order your skill keyword, for example python automation, with Order of results set to Newest first. Compare disclosed hourly ranges with proposal counts on the first 5 postings of each run, which have added details. Filter by hourly jobs to keep the comparison consistent, since fixed-price jobs have no hourly range.

**When will my Upwork jobs file be delivered?**

Most Upwork orders arrive within 24–48 hours of payment and at the latest within 72 hours. Job postings are read after you order, so the file shows the postings and proposal counts of that moment. If your keyword gives fewer jobs than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. Download the CSV from your order page.

**Is it legal to scrape Upwork?**

This Actor collects public data. Public availability is not permission for every use: you are responsible for complying with Upwork's terms and applicable data-protection law. Processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input with maxItems . Actual delivery depends on available matches, source limits, your cost cap and Free-plan limits. Sitemap rows count just like job or profile rows.

**Why are some fields empty?**

Upwork does not expose every field publicly. Detail enrichment is limited to selected jobs, and some values remain unavailable even on detail pages. Empty values are not inferred.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 each reason is an English code with a note. Earlier runs returned "\u672c\u7ad9\u65e0" with a note in "\uff08" parentheses for every missing contact field. Rows Now job not_verified , with a note about the client, such as not_verified (no client phone on Upwork search or job pages; Apply is behind the login wall; Upwork's own company phone is never written) job from search results only, field org not_on_list_page freelancer , service , service_category , sitemap_url not_verified , with a note about the row's own data instead of a client, such as not_verified (no phone in this row's data; Upwork's own company phone is never written) A service row whose person names the seller no longer has a person reason; no other reason was removed. On job rows read with details, an empty org has not_verified ; sampled detail pages showed no client company name.

**Do I need an Upwork account?**

No Upwork login is required. Private proposals, messages and account-only data are outside the scope.

**How do I collect jobs without keywords?**

Send keywords: [] or clear the Console keyword list. Omitting all target fields starts the small example instead.

## Related jobs & talent sources

- [Bayt Job Postings | Company, City & Salary Text](bayt-com.md)
- [Fiverr Gigs & Service Pricing](fiverr-com.md)
- [Freelancer.com Projects & Bid Activity](freelancer-com.md)
- [Glassdoor jobs | US UK DE IN](glassdoor-com.md)
- [Indeed Jobs & Salary Research | 60+ Country Sites](indeed-com.md)
- [LinkedIn Jobs & Hiring Signals | 45+ Markets](linkedin-com.md)
- [SEEK Job Listings | Salary Labels, Companies & Dates](seek-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
