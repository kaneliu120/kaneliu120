# Xometry Capability Pages | Processes, Materials & Cases

**Xometry 制造能力页面｜工艺、材料与案例**

B2B & suppliers / B2B 与供应商 · Source: xometry.com · Full web page: [https://kaneliu120.github.io/datasets/xometry-com/](https://kaneliu120.github.io/datasets/xometry-com/)

This page sells a reference table of what Xometry publishes about its manufacturing processes, materials and customer case studies, one public page per row, for the section you choose.

| | |
|---|---|
| Coverage | Xometry manufacturing capabilities, materials, finishes and case studies, one row per entity. |
| Collection modes | Auto (select from your target field) (`auto`), Capability pages (`capabilities`), One capability (requires capabilitySlug) (`capability`), Material pages (`materials`), One material (requires materialSlug) (`material`), Finishes (`finishes`), Case studies list (`case_studies`), One case study (requires caseStudyUid) (`case_study`), Page URLs (requires startUrls) (`start_urls`), Catalog overview (`discover`), Industries (`industries`), Resources (`resources`), Sitemap index and sections (`enumerate`), Full-text search (requires query) (`search`), Customer reviews (`reviews`), Global markets (`markets`) |
| Markets (10) | US / North America (.com), Europe (.eu), United Kingdom (.uk), Türkiye (.com.tr), Middle East (.ae), Oceania (.au), Asia-Pacific (.asia), India (.in), Legacy UK (.co.uk), Legacy Germany (.de) |
| Row contract | 1 row = 1 entity. Each row is one public Xometry page from the section you choose under What to collect: Manufacturing processes, Material guides or Customer case studies. |
| Output fields | 89 documented; free sample has 52 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/xometry-capabilities) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/xometry-capabilities?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/xometry-capabilities) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/xometry-capabilities.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/xometry-com/openapi.json) |
| Apify Store | [Apify Actor xometry-scraper](https://apify.com/lentic_clockss/xometry-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/xometry-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/xometry-manufacturing-capabilities-and-materials) |
| API.market | [API.market listing](https://api.market/store/opendata-best/xometry-manufacturing) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-xometry-com.opendata.best/s/xometry-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source xometry-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/xometry-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/xometry-capabilities.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/xometry-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/xometry-com/](https://kaneliu120.github.io/datasets/xometry-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/xometry-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/xometry-manufacturing` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/xometry-com/v1/capabilities` (402 quote, USDC on Base).

## Overview

You get a file with one row per public Xometry page, read from the section you choose. The first row describes the section’s overview page.

Page titles and short summaries help you compare manufacturing processes, materials and customer stories. Page sections, questions and answers, images and certification mentions add detail. Tables are included when the site shows them and can be empty. Page and quote-request links let you review the source. Public Xometry contact details can appear.

Coverage is published pages on www.xometry.com.

### What the file contains

- **Page topics and summaries.** You can see page titles, short summaries and page types to compare processes, materials and customer stories.
- **Published page details.** You get page sections, questions and answers, images and certification mentions; tables are included only when available and can be empty.
- **Page and quote links.** You can open the original pages and their quote-request links, with the labels shown on those links.
- **Publisher contact details.** Public Xometry contact details may appear, but contacts for partner machine shops are not included.

### What does Xometry Scraper do?

Xometry Scraper collects public marketing and reference content from Xometry, not manufacturing quotes or private account data. Use it to compare manufacturing processes, organize material and finish specifications, search localized technical content or monitor published case studies. It is an unofficial tool, not affiliated with Xometry.

- **Lists:** `capabilities`, `materials`, `finishes`, `industries`, `resources` and `case_studies`.
- **Details:** `capability`, `material` or `case_study` selected by slug.
- **URLs:** one or more supported pages through `startUrls`.
- **Discovery:** `discover` catalog overview, `enumerate` sitemap sections and `markets` storefront directory.
- **Search and reviews:** full-text `search` with `query`, and public customer testimonials with `reviews`.
- **Monitoring:** stateful incremental runs via `incrementalMode` and `stateKey`.
- **Child pages:** `crawlChildren` is off by default.

### What data can you extract from Xometry?

Rows share the core fields below. Field availability varies by storefront and page; arrays can be empty and scalar values can be null.

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Kind of page, review, market or index row | `capability` |
| `recordType` | Row classification, normally matching `rowType` | `capability` |
| `id` | Stable row identity | `cnc-machining-service` |
| `uid` | Page or item slug | `cnc-machining-service` |
| `title` | Page or review title | `CNC Machining Services` |
| `url` | Page URL | `https://www.xometry.com/capabilities/cnc-machining-service/` |
| `canonicalUrl` | Preferred URL published by the source | `https://www.xometry.com/capabilities/cnc-machining-service/` |
| `domain` | Storefront hostname | `www.xometry.com` |
| `country` | Country code associated with the request | `US` |
| `lang` | Content language tag when available | `en-us` |
| `contentDepth` | Available public content level | `api_full` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00+00:00` |
| `faq` | Published question-and-answer entries | `[]` |
| `images` | Image URLs | `[]` |
| `leadAbsences` | Reasons contact fields are empty | `{}` |

#### Row-type specifics

| Row type (`rowType`) | Key additional fields |
| --- | --- |
| `capability` | `children`, `tables`, `certifications`, `regionLocations` |
| `material`, `finish`, `finishes`, `industry`, `industries`, `resources` | `tables`, `sections`, `certifications` |
| `content_post`, `case_study` | `category`, `author`, `readTimeMinutes`, `sections` |
| `review` | `reviewText`, `reviewerName`, `reviewerCompany`, `rating` |
| `market` | `countries`, `languages`, `defaultLanguage`, `cms`, `currency` |
| `home`, `contact`, `about` | `phones`, `emails`, `address`, `geo`, `person`, `org`, `web` |
| `capabilities_hub`, `materials_hub`, `finishes_hub`, `industries_hub`, `resources_hub`, `content_hub` | `children`, `materialSlugs` |
| `catalog` | `capabilityCount`, `materialCount`, `caseStudyCount`, `sitemapCounts` |
| `sitemap_index`, `sitemap_section` | `totalPaths`, `sectionCounts`, `sitemapCount`, `seeds` |
| `quoting_gated`, `auth_gated`, `page` | `availability`, `gateType`, `notes` |

### How to scrape Xometry

1. Open Xometry Scraper in Apify Console.
2. Fill one target field (`startUrls`, `capabilitySlug`, `materialSlug`, `caseStudyUid` or `query`) or select a list mode.
3. Set `maxResults` to `3` for a quick test run.
4. Click **Start** and wait for completion.
5. Export the dataset or read it via the Apify API.

Empty input runs an example on `https://www.xometry.com/capabilities/` capped at three rows; standard pricing applies. With `mode` set to `auto`, a filled target selects its mode (`startUrls` > `caseStudyUid` > `capabilitySlug` > `materialSlug` > `query`). Clear prefilled `startUrls` when using a slug, search query or list mode.

#### Modes

- **`capabilities` / `capability`:** list capability pages, or fetch one capability (including nested slugs such as `cnc-machining-service/cnc-turning-service`) via `capabilitySlug`.
- **`materials` / `material`:** list material pages, or fetch one material via `materialSlug`.
- **`finishes` / `industries` / `resources`:** list finish, industry or article pages.
- **`case_studies` / `case_study`:** list case studies, or fetch one case study via `caseStudyUid`.
- **`start_urls`:** collect specific Xometry URLs (`startUrls`), including home, contact and about pages.
- **`search`:** run full-text search using `query` (for example `cnc machining`). Confirmed no-match searches finish cleanly with zero rows.
- **`reviews`:** collect published customer testimonials and case-study quotes.
- **`markets`:** list all eight Xometry storefronts, supported countries, languages, CMS type and default currency.
- **`discover` / `enumerate`:** get a catalog overview or XML sitemap index and section seeds.

#### Storefronts and languages

| Storefront | Country codes |
| --- | --- |
| `www.xometry.com` | `US`, `CA`, `MX` |
| `xometry.eu` | `EU` and 40+ European countries (`DE`, `FR`, `IT`, `ES`, `PL`, `NL`, `PT`, `CZ`, `SE`, `NO`, `FI`, `DK`, `HU`, `AT`, `CH`, `BE`, `IE`, etc.) |
| `xometry.uk` | `GB` (`UK` and `GBR` aliases) |
| `xometry.com.tr` | `TR` |
| `xometry.ae` | `AE`, `SA`, `QA`, `KW`, `BH`, `OM` |
| `xometry.au` | `AU`, `NZ` |
| `xometry.asia` | `CN`, `TW`, `HK`, `MO`, `SG`, `JP`, `KR`, `MY`, `TH`, `VN`, `ID`, `PH` |
| `xometry.in` | `IN` |

Omit `domain` to resolve it automatically from `country`, or set `domain` explicitly. Set `language` to `en`, `de`, `fr`, `it`, `es`, `pl`, `nl`, `pt`, `cs`, `sv`, `no`, `fi`, `da`, `hu`, `tr`, `ar` or `zh-hans`; when omitted, a leading URL locale prefix or the market's default language is used.

#### Stateful incremental runs

Set `incrementalMode` to `newOnly` (new rows only) or `emitChanged` (new and updated rows); `off` is the default. Keep `stateKey` consistent across scheduled runs of the same selection, or omit it to derive one from the input. Snapshots are stored in the `incremental-state` key-value store, compared before delivery, and updated after dataset push (`changeType`: `new`, `changed`, `unchanged`, `expired`). Legacy `incremental: true` remains supported.

### What you can do with it

- Filter page titles to find a process or material.
- Count rows by page type to separate overview and detailed pages.
- Compare page titles and summaries across manufacturing topics.

### Why use this Xometry scraper?

- **Eight global storefronts.** Collect localized content across North America, Europe, the UK, Türkiye, the Middle East, Oceania, Asia-Pacific and India.
- **Pay per delivered row.** Page requests are not billed separately.
- **Multiple targets per run.** Batch URLs in `startUrls` with automatic deduplication.
- **Stateful monitoring and resumable runs.** Track catalog changes with `incrementalMode`, and continue timed-out runs with `cursor`.

## 中文说明

每条是 Xometry 的一个公开页面，来自“要采集的内容”中所选的“加工工艺”“材料指南”或“客户案例”栏目。你可以比较页面主题、摘要和已公布的详情。

你会得到一份文件，每条是所选栏目中的一个 Xometry 公开页面。第一条介绍该栏目的概览页。

页面标题和简短摘要方便比较加工工艺、材料和客户故事。页面各部分、问答、图片和提到的认证提供更多详情。表格仅在网站展示时包含，也可能留空。页面链接和询价链接方便查看原文，也可能出现 Xometry 的公开联系方式。

覆盖范围为 www.xometry.com 上已发布的页面。

- **页面主题与摘要**：可查看页面标题、简短摘要和页面类型，比较工艺、材料和客户故事。
- **已公布的页面详情**：包含页面各部分、问答、图片和提到的认证；表格仅在可获取时包含，也可能留空。
- **页面与询价链接**：可打开原始页面及其询价链接，并查看这些链接显示的文字。
- **发布方联系方式**：可能出现 Xometry 的公开联系方式，但不含合作加工厂的联系人信息。

**用法**

- 筛选页面标题，查找某种工艺或材料。
- 按页面类型统计条数，区分概览页和详情页。
- 比较不同加工主题的页面标题和摘要。

**限制**

- 每单覆盖一整个栏目，从概览页开始；没有关键词输入框，请在下载后筛选标题。
- 这是一份参考文件，不是即时报价；不会上传设计、根据设计文件报价或下生产订单。
- 不含合作加工厂联系方式，也无需 Xometry 账户。
- 最多可订购 100,000 条，但只能提供所选栏目中的页面。

## Input parameters

All 22 parameters of the Apify Actor `lentic_clockss/xometry-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `capabilities`, `capability`, `materials`, `material`, `finishes`, `case_studies`, `case_study`, `start_urls`, `discover`, `industries`, `resources`, `enumerate`, `search`, `reviews`, `markets` | Leave on Auto to select a mode from the target field you fill. List modes can run without a slug or URL. |
| `startUrls` | Start URLs | array | — | Supported Xometry page URLs. Each URL has its own maxResults limit; a hub URL selects its list of pages. |
| `capabilitySlug` | Capability slug | string | — | Capability page identifier, such as cnc-machining-service. Nested paths such as cnc-machining-service/cnc-turning-service are accepted. |
| `materialSlug` | Material slug | string | — | Material page identifier, such as material-cnc-machining-metal. Leave empty when using another target field. |
| `caseStudyUid` | Case study identifier | string | — | Case-study identifier from the page URL, such as sentrilock. Leave empty when using another target field. |
| `maxResults` | Max rows per input | integer | default `70`; 1–5000 | Maximum rows delivered and billed for each URL, slug or selected list mode. Larger requests are collected in smaller parts, subject to availability, your run cost limit and the Free-plan cap of 200 rows per run. |
| `country` | Country / market | string | default `"US"` | Country code selecting the storefront: US/CA/MX, EU or European ISO-2 countries, GB (UK), TR (Türkiye), AE/SA/QA/KW/BH/OM (Middle East), AU/NZ (Oceania), CN/SG/JP and other supported Asia-Pacific countries, or IN (India). An explicit domain overrides this selection. |
| `domain` | Domain | string | one of `www.xometry.com`, `xometry.eu`, `xometry.uk`, `xometry.com.tr`, `xometry.ae`, `xometry.au`, `xometry.asia`, `xometry.in`, `www.xometry.co.uk`, `www.xometry.de` | Optional storefront override. Omit to select from country; legacy .co.uk and .de hosts are accepted but may redirect. Content and language availability vary by market. |
| `crawlChildren` | Include child capability pages | boolean | default `false` | Include child capability pages as separate billed rows within maxResults. Disabled by default. |
| `maxDepth` | Child-page depth limit | integer | default `2`; 0–5 | Requested nesting depth when child-page traversal supports it. Not all modes apply this limit. |
| `enrichDetails` | Include additional details | boolean | default `true` | Request additional page details where available. Some modes include FAQs, images and contact fields regardless of this setting. |
| `usePrismic` | Use standard collection | boolean | default `true` | Keep enabled for standard collection. Disabling this option may change field coverage. |
| `maskContacts` | Mask contact values | boolean | default `false` | Mask phone numbers, email addresses, and named contact fields in the returned rows. |
| `proxyCountry` | Request country hint | string | default `"US"` | Optional two-letter country hint, such as US or GB. It does not select the content market or guarantee regional content. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |
| `query` | Search query | string | — | Full-text search phrase, required for search mode, e.g. cnc machining. Clear startUrls and slug targets to search. |
| `language` | Language | string | — | Language tag: en, de, fr, it, es, pl, nl, pt, cs, sv, no, fi, da, hu, tr, ar, zh-hans. Omit to infer from a URL locale prefix or use the market default. |
| `incrementalMode` | Stateful incremental mode | string | default `"off"`; one of `off`, `newOnly`, `emitChanged` | Compare rows with the saved state for this selection before delivery and billing. |
| `stateKey` | Incremental state key | string | — | Optional stable key for repeated runs of the same selection. Omit to derive a key from the normalized input. |
| `emitUnchanged` | Include unchanged rows | boolean | default `false` | Include unchanged rows in stateful incremental runs. |
| `emitExpired` | Include expired rows | boolean | default `false` | Include rows no longer seen when expiry can be evaluated. Partial scans cannot establish every removal. |

### Example input

**Example input**

```json
{
  "mode": "capabilities",
  "country": "DE",
  "language": "de",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "search",
  "query": "cnc machining",
  "country": "US",
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "reviews",
  "country": "GB",
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Kind of page or index row. Normally matches recordType. |
| `id` | string |  |  |
| `recordType` | string \| null |  | Classification of the returned page or index row. |
| `reviewText` | string \| null |  |  |
| `reviewerName` | string \| null |  |  |
| `reviewerCompany` | string \| null |  |  |
| `rating` | number \| null |  |  |
| `countries` | array \| null |  |  |
| `languages` | array \| null |  |  |
| `defaultLanguage` | string \| null |  |  |
| `cms` | string \| null |  |  |
| `currency` | string \| null |  |  |
| `changeType` | string \| null |  |  |
| `wpId` | integer \| string \| null |  |  |
| `wpType` | string \| null |  |  |
| `uid` | string \| null |  |  |
| `title` | string \| null |  |  |
| `subtitle` | string \| null |  |  |
| `url` | string \| null |  |  |
| `canonicalUrl` | string \| null |  | Preferred page URL published by the source, when available. |
| `domain` | string \| null |  |  |
| `country` | string \| null |  | Country label associated with the request. This label does not guarantee localized content; check the returned URL and page text. |
| `lang` | string \| null |  |  |
| `tags` | array \| null |  |  |
| `contentDepth` | string \| null |  | Depth of content fetched for this row. |
| `source` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `publisher` | object \| null |  | Published organization details. These may describe Xometry headquarters rather than the manufacturer discussed on the page. |
| `prismicType` | string \| null |  | Source content type, such as capability, content_post or standard_landing_page. |
| `prismicId` | string \| null |  |  |
| `prismicFirstPublication` | string \| null |  |  |
| `prismicLastPublication` | string \| null |  | Most recent publication timestamp reported by the source. |
| `imageCount` | integer \| null |  |  |
| `faqCount` | integer \| null |  |  |
| `tableCount` | integer \| null |  |  |
| `sliceCount` | integer \| null |  |  |
| `bodySliceCount` | integer \| null |  |  |
| `sitemapCount` | integer \| null |  |  |
| `totalPaths` | integer \| null |  |  |
| `readTimeMinutes` | integer \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `author` | string \| null |  |  |
| `category` | string \| null |  |  |
| `hubspotFormId` | string \| null |  |  |
| `quoteCta` | string \| null |  |  |
| `ctaLabel` | string \| null |  |  |
| `pageDataUrl` | string \| null |  |  |
| `seedTarget` | string \| null |  |  |
| `gateType` | string \| null |  | Restriction type on a page that requires authentication. |
| `notes` | string \| null |  |  |
| `renderStack` | string \| null |  |  |
| `seoJsonLdError` | boolean \| null |  | True when published structured metadata could not be read. |
| `enrichedFromHtml` | boolean \| null |  |  |
| `lander` | boolean \| null |  | True when the requested page showed a domain parking page instead of content. |
| `detail` | boolean \| null |  | True when a case-study or article row includes detail content. |
| `rowTruncated` | boolean \| null |  | True when a large row was shortened to keep its output size manageable. |
| `children` | array \| null |  |  |
| `materialSlugs` | array \| null |  |  |
| `certifications` | array \| null |  | Published quality and compliance certifications mentioned on the page, such as ISO 9001:2015, AS9100D, ISO 13485 or ITAR. |
| `certificationsCount` | integer \| null |  | Number of extracted certifications on this row. |
| `regionLocations` | array \| null |  | Regional service locations linked from a capability or landing page. |
| `regionLocationsCount` | integer \| null |  | Number of regional service locations on this row. |
| `availability` | string \| null |  | Whether public content is available on the requested page or restricted behind authentication. |
| `unavailableFields` | object \| null |  | Directory fields not published by Xometry's managed marketplace model, marked as not_available. |
| `faq` | array \| null |  |  |
| `tables` | array \| null |  |  |
| `sections` | array \| null |  |  |
| `sectionCounts` | object \| null |  |  |
| `sliceTypes` | array \| null |  |  |
| `ctaLinks` | array \| null |  |  |
| `images` | array \| null |  |  |
| `seeds` | array \| null |  | Suggested page identifiers for later inputs, included in sitemap section rows. |
| `childrenCount` | integer \| null |  |  |
| `materialSlugsCount` | integer \| null |  |  |
| `tablesCount` | integer \| null |  |  |
| `sectionsCount` | integer \| null |  |  |
| `sliceTypesCount` | integer \| null |  |  |
| `ctaLinksCount` | integer \| null |  |  |
| `imagesCount` | integer \| null |  |  |
| `phones` | array \| null |  | Published corporate or office phone numbers (never private supplier-network contacts). Values are masked when maskContacts is enabled. |
| `emails` | array \| null |  | Published corporate contact inboxes (never private supplier-network contacts). Values are masked when maskContacts is enabled. |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  | Named executive or public contact published on corporate pages (article authors are excluded). Masked when maskContacts is enabled. |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/xometry-capabilities.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `recordType` | capabilities_hub | capability | capability |
| `uid` | capabilities | automotive-cnc | energy |
| `title` | Xometry capabilities | Automotive CNC Machining Services | Energy CNC Machining Service |
| `url` | https://www.xometry.com/capabilities/ | https://www.xometry.com/capabilities/cnc-machining-service/automotive-cnc/ | https://www.xometry.com/capabilities/cnc-machining-service/energy/ |
| `domain` | www.xometry.com | www.xometry.com | www.xometry.com |
| `country` | US | US | US |
| `children` | ["automotive-cnc","energy","tungsten-cnc-machining-service"] | [] | [] |
| `contentDepth` | api_full | api_full | api_full |
| `source` | xometry | xometry | xometry |
| `scrapedAt` | 2026-11-27T01:13:47.682353+00:00 | 2026-11-27T01:13:47.682353+00:00 | 2026-11-27T01:13:47.682353+00:00 |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":"6116 Executive Blvd","unit":"Ste. 800","locality":"North Bethesda","… | {"street":"6116 Executive Blvd","unit":"Ste. 800","locality":"North Bethesda","… |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":"Xometry, Inc.","id":null} | {"name":"Xometry","id":null} | {"name":"Xometry","id":null} |
| `web` | {"website":null,"socials":[]} | {"website":"https://www.xometry.com","socials":["https://www.linkedin.com/compa… | {"website":"https://www.xometry.com","socials":["https://www.linkedin.com/compa… |
| `leadSource` | search | detail | detail |
| `leadReveal` | absent | visible | visible |
| `leadAbsences` | {"manufacturerNetwork":"not_verified (the worker reads Xometry's own pages; man… | {"manufacturerNetwork":"not_verified (the worker reads Xometry's own pages; man… | {"manufacturerNetwork":"not_verified (the worker reads Xometry's own pages; man… |
| `childrenCount` | 3 | 0 | 0 |
| `rowType` | capabilities_hub | capability | capability |
| `id` | capabilities | automotive-cnc | energy |
| `availability` | available | available | available |
| `subtitle` |  | Automotive CNC Machined prototypes and production parts in days \| AS9100D \| ISO… | Energy CNC Machined prototypes and production parts in days \| AS9100D \| ISO 900… |
| `canonicalUrl` |  | https://www.xometry.com/capabilities/cnc-machining-service/automotive-cnc/ | https://www.xometry.com/capabilities/cnc-machining-service/energy/ |
| `publisher` |  | {"name":"Xometry","telephone":"(hidden in sample)","email":"(hidden in sample)"… | {"name":"Xometry","telephone":"(hidden in sample)","email":"(hidden in sample)"… |
| `lang` |  | en-us | en-us |
| `tags` |  | ["q4-2026","bkt-cnc-spokes"] | ["q4-2026","bkt-cnc-spokes"] |
| `prismicType` |  | capability | capability |
| `prismicId` |  | avujYRIAACkALIkP | avujYRIAACYALIkR |
| `prismicFirstPublication` |  | 2026-11-17T08:27:56+0000 | 2026-11-17T08:27:55+0000 |
| `prismicLastPublication` |  | 2026-11-23T17:44:22+0000 | 2026-11-18T23:06:55+0000 |
| `faq` |  | [{"question":"Can Machine Shops Scale Automotive Parts From Prototype to Produc… | [{"question":"Can CNC Suppliers Provide Material Test Reports and Heat Lot Trac… |
| `tables` |  | [] | [] |
| `images` |  | ["https://images.prismic.io/xometry-marketing/fbcada55-1485-48da-84dc-5f781d05c… | ["https://images.prismic.io/xometry-marketing/fbcada55-1485-48da-84dc-5f781d05c… |
| `sections` |  | [{"sliceType":"three_simple_cards","heading":"Why Choose Xometry for Automotive… | [{"sliceType":"three_simple_cards","heading":"Why Choose Xometry for Energy CNC… |
| `ctaLinks` |  | ["https://www.xometry.com/login/?destination=%2Fquoting%2Fhome%3FstartNewQuote%… | ["https://www.xometry.com/login/?destination=%2Fquoting%2Fhome%3FstartNewQuote%… |
| `sliceTypes` |  | ["instant_quote_hero","rich_text","full_width_cta","navigation_title","navigati… | ["instant_quote_hero","rich_text","full_width_cta","navigation_title","navigati… |
| `sliceCount` |  | 15 | 15 |
| `quoteCta` |  | https://www.xometry.com/login/?destination=%2Fquoting%2Fhome%3FstartNewQuote%3D… | https://www.xometry.com/login/?destination=%2Fquoting%2Fhome%3FstartNewQuote%3D… |
| `ctaLabel` |  | Start a New Automotive CNC Machining Project | Start a New Energy CNC Machining Project |
| `faqCount` |  | 5 | 5 |
| `imageCount` |  | 7 | 7 |
| `tableCount` |  | 0 | 0 |
| `certifications` |  | ["AS9100D","ISO 9001:2015","ISO 13485","IATF 16949:2016","ITAR","IATF 16949"] | ["AS9100D","ISO 9001:2015","ISO 13485","IATF 16949:2016","ITAR"] |
| `certificationsCount` |  | 6 | 5 |
| `regionLocations` |  | [] | [] |
| `regionLocationsCount` |  | 0 | 0 |
| `tablesCount` |  | 0 | 0 |
| `sectionsCount` |  | 1 | 1 |
| `sliceTypesCount` |  | 15 | 15 |
| `ctaLinksCount` |  | 3 | 3 |
| `imagesCount` |  | 7 | 7 |
| `addressCheck` |  | {"status":"ok","precision":"address","countryCode":"US","reference":{"postal":{… | {"status":"ok","precision":"address","countryCode":"US","reference":{"postal":{… |

The first row is the section overview; tables can be empty, and public publisher phones and emails are hidden in the sample.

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
Use the OpenData MCP server to collect Xometry Capability Pages data. Request: What to collect: Manufacturing processes. Return up to 20 rows (one row per entity) as a table with these columns: uid, title, url, domain, country, children, contentDepth, source, phones, emails. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Xometry Capability Pages (52 columns, one row per entity). Filter page titles to find a process or material. Count rows by page type to separate overview and detailed pages. Compare page titles and summaries across manufacturing topics. Use only the values in the file and point out empty columns instead of guessing. Note: The first row is the section overview; tables can be empty, and public publisher phones and emails are hidden in the sample.
```

## n8n, Clay and Make

All three run `lentic_clockss/xometry-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~xometry-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "capabilities", "country": "DE", "language": "de", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/xometry-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/xometry-scraper",
  "input": {
    "mode": "capabilities",
    "country": "DE",
    "language": "de",
    "maxResults": 3,
    "startUrls": [
      "{{Start URLs}}"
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

### How much does it cost to scrape Xometry?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of Actor memory, with at least one event charged ($0.005 at the default 512 MB). Platform usage is included.

| Apify plan | Start fee at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- `maxResults` applies per input (default `70`). Free Apify plan users are limited to 10 runs of this Actor and 200 rows per run.
- **Maximum cost per run** (`maxTotalChargeUsd`) caps total spending for the run.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: three inputs delivering five rows each produce 15 billed rows. On the Free plan at 512 MB, the cost is `15 × $0.003 + $0.005 = $0.050`.

### Limitations

- Each order covers one whole section, starting with its overview page; there is no keyword box, so filter titles after download.
- This is a reference file, not an instant price quote, and it does not upload designs, quote on design files or place production orders.
- Partner machine shop contacts are excluded, and no Xometry account is needed.
- You can request up to 100,000 rows, but only the pages in the chosen section are available.

- Public marketing and reference content only, not a supplier directory or quoting API.
- Attribute lists are capped at 50 items; oversized rows may be shortened (`rowTruncated: true`).
- Sitemap rows list paths rather than full page bodies.
- Source layout changes or unpublished regional sections can yield fewer rows.

## FAQ

**What information is in the Xometry capabilities file?**

Each row describes a public page with its title, short summary, page type and link. You can compare page sections and follow quote-request links. Detailed pages can include questions and answers, images and certification mentions. Tables appear when the site shows them and can be empty. The first row is the section overview. The sample on this page shows the exact column names.

**What do I enter to order Xometry capability pages?**

Choose one section under What to collect: Manufacturing processes, Material guides or Customer case studies. Each file holds that section's pages, starting with the section's overview page; filter the titles in the file to find one process or material, such as CNC machining or aluminum.

**Does the Xometry file give price quotes for my parts?**

No. It is a table of published capability overviews, material guides and customer case studies. It does not quote on your design files, does not upload designs and does not place production orders. Contacts of partner machine shops are not collected. One order can ask for up to 100,000 rows.

**How can I compare the materials Xometry lists for CNC machining?**

Order the Manufacturing processes section and filter the rows whose title names CNC machining; the page heading and short summary say which process each page covers. For the materials, order the Material guides section as well and filter its titles for aluminum, steel or the plastics you need.

**How long does a Xometry capability table take to arrive?**

The capability and case study pages are read after you order. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If the section you chose holds fewer Xometry pages than the rows you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Xometry?**

This Actor collects public web pages and public CMS records. You are responsible for complying with Xometry's terms and applicable data protection laws.

**Does it return supplier-network contacts or Instant Quote prices?**

No. Contact fields describe Xometry's own published headquarters or regional offices, never private manufacturing partners ( leadAbsences explains empty contact fields). Instant Quote pricing, CAD uploads and private account routes ( /quoting/* , /suppliers/search , /orders/* ) are outside scope and marked not_available .

**Why did my run end as ABORTED or get held briefly?**

Timeout runs end SUCCEEDED with partial rows; ABORTED means the run was manually aborted without graceful mode. Brief startup holds can occur while collection settings are verified.

**Do all storefronts publish the same languages and sections?**

No. All eight storefronts are supported, but published page types, reviews and translations vary by region. Check the returned url , domain and lang fields on each row.

**How many rows can I collect per run?**

Request between 1 and 5,000 rows per input. Duplicate removal, source availability, your maximum cost limit and Free-plan caps can reduce the total delivered.

**Why are some fields empty on certain rows?**

Not every page publishes FAQs, tables, images or office contacts. Check leadAbsences for the reason a contact field is empty on a given row.

**Does turning off `enrichDetails` remove all detail fields?**

No. CMS endpoints already supply FAQs, images and structured metadata on many modes regardless of enrichDetails .

## Related b2b & suppliers sources

- [Europages Companies | European Suppliers & Categories](europages-com.md)
- [Faire Wholesale Products | Brands, Wholesale Prices & MOQs](faire-com.md)
- [Global Sources Supplier Products | Company & Country](globalsources-com.md)
- [IndiaMART Supplier Listings | Prices, Companies & Cities](indiamart-com.md)
- [iPROS | Japan B2B products and companies](ipros-com.md)
- [Kompass B2B Company Directory | Activities & Company Types](kompass-com.md)
- [MonotaRO Catalog Products | Yen Prices, Brands & Specs](monotaro-com.md)
- [Thomasnet US Supplier Profiles | Sales, Staff & Headings](thomasnet-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
