# Europages Companies | European Suppliers & Categories

**Europages 企业名录｜欧洲供应商与行业分类**

B2B & suppliers / B2B 与供应商 · Source: europages.co.uk · Full web page: [https://kaneliu120.github.io/datasets/europages-com/](https://kaneliu120.github.io/datasets/europages-com/)

A spreadsheet of European manufacturers and suppliers from the public Europages directory, for the country and industry you name, with one company per row.

| | |
|---|---|
| Coverage | Europages B2B suppliers, company profiles, public contacts and products across European markets, one row per entity. |
| Collection modes | Auto (use the fields you fill) (`auto`), Product search (keywords) (`product_search`), Company search (keywords) (`company_search`), Company details (URL or ID) (`company`), Product details (URL or ID) (`product`), Category catalog (category tree rows) (`catalog`), Supplier catalogue (products of one company) (`instore_search`), Similar products (product and company) (`similar_products`), Autocomplete suggestions (`autocomplete`), Company-search interpretation (`ai_company_intent`), Product-search interpretation (`ai_product_intent`), Trending products (no query) (`trending`), Product recommendations (no query) (`product_recommendations`), Supplier recommendations (similar companies) (`supplier_recommendations`) |
| Markets (26) | English (europages.co.uk), French (europages.fr), German (europages.de), Spanish (europages.es), Italian (europages.it), Turkish (europages.com.tr), Polish (europages.pl), Dutch (europages.nl), Portuguese (europages.pt), Romanian (europages.ro), Greek (europages.gr), Swedish (europages.se), Danish (europages.dk), Finnish (europages.fi), Norwegian (europages.no), Czech (europages.cz), Hungarian (europages.co.hu), Bulgarian (europages.bg), Estonian (europages.ee), Lithuanian (europages.lt), Slovenian (europages.si), Austria (europages.de / de-AT), Switzerland (europages.de / de-CH), Belgium (europages.fr / fr-BE), Ireland (europages.co.uk / en-IE), Luxembourg (europages.fr / fr-LU) |
| Row contract | 1 row = 1 entity. Each row is one public Europages company, with business details to compare suppliers. |
| Output fields | 103 documented; free sample has 55 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/europages-companies) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/europages-companies?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/europages-companies) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/europages-companies.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/europages-com/openapi.json) |
| Apify Store | [Apify Actor europages-scraper](https://apify.com/lentic_clockss/europages-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/europages-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/europages-b2b-companies-and-products) |
| API.market | [API.market listing](https://api.market/store/opendata-best/europages-b2b) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-europages-com.opendata.best/s/europages-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source europages-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/europages-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/europages-companies.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/europages-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/europages-com/](https://kaneliu120.github.io/datasets/europages-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/europages-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/europages-b2b` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/europages-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per company, read from public Europages company search results and profiles. You can compare suppliers for your chosen industry and country.

You can see what each company does and where it is, with supplier types and main product categories. Staff size and founding year help you compare company backgrounds, while verified badges show which suppliers Europages has marked as verified. Profile links, websites and pictures help you review businesses. Public profiles can add company phones and emails, plus named executives and their published contact details.

Coverage spans the 32 European countries in the form, including EU members, the United Kingdom, Switzerland, Norway, Turkey and Ukraine.

### What the file contains

- **Companies and locations.** You get company names, descriptions and locations, with profile links and identifying numbers to match businesses.
- **Products and supplier types.** You can compare what suppliers offer through their main product categories and supplier types, such as manufacturing or distribution.
- **Company background.** You can compare staff size and founding year, with badges showing which suppliers Europages marks as verified.
- **Contacts and websites.** You get public company phones, emails and websites, plus named executives and their published contacts.

### What does Europages Scraper do?

Europages Scraper collects public product and supplier information for sourcing, company research and catalogue comparisons; unofficial and not affiliated with Europages or Visable.

- **Search:** `product_search` and `company_search` accept keywords and filters.
- **Details:** `product` and `company` accept page URLs or IDs.
- **Supplier catalogue:** `instore_search` lists products from one company.
- **Recommendations:** `similar_products` lists products related to a product and its company; `product_recommendations` lists recommended products with no keyword or URL required.
- **Search assistance:** `autocomplete` returns suggestions; `ai_company_intent` and `ai_product_intent` return the site's company-search and product-search interpretations.
- **Supplier recommendations:** `supplier_recommendations` lists companies similar to one company.
- **Trending:** `trending` lists currently popular products and needs no keyword or URL.
- **Category tree:** `catalog` outputs the Europages category tree as `category` rows.
- **Enrichment:** `enrichDetails` is on by default; it adds details to up to 70 search rows per run, not separately billed. Rows left out carry `enrichSkipped`.
- **Directory brand:** `brand` is `ep` (Europages, default) or `wlw` (Visable's DACH supplier directory across `www.wlw.de`, `www.wlw.at` and `www.wlw.ch`).
- **Incremental runs:** `incrementalMode` (`emitChanged` or `newOnly`) compares collected rows against a saved snapshot across runs so recurring schedules emit only new or changed rows.

All 13 modes: `product_search`, `company_search`, `company`, `product`, `catalog`, `instore_search`, `similar_products`, `product_recommendations`, `supplier_recommendations`, `autocomplete`, `trending`, `ai_company_intent`, `ai_product_intent`.

The form offers 26 market codes (`en`, `fr`, `de`, `es`, `it`, `tr`, `pl`, `nl`, `pt`, `ro`, `gr`, `se`, `dk`, `fi`, `no`, `cz`, `hu`, `bg`, `ee`, `lt`, `si`, `at`, `ch`, `be`, `ie`, `lu`) and accepts `xx-YY` locale tags such as `de-AT`, `de-CH`, `fr-BE`, `en-IE` or `fr-LU`, selecting the Europages language or regional site rather than the supplier's country. Availability and field coverage vary by market and mode.

### What data can you extract from Europages?

Fields depend on the selected mode and what Europages publishes. The examples below are illustrative; personal contact values are placeholders.

#### Product rows

| Field | Description | Example |
| --- | --- | --- |
| `type` | Row kind | `product` |
| `productId` | Europages product identifier | `1195411` |
| `title` | Product name | `Hydraulic cylinder` |
| `description` | Published description | `Industrial hydraulic cylinder` |
| `url` | Product page address | `https://www.europages.co.uk/en/company/example-490125/products/cylinder-1195411` |
| `companyId` | Supplier identifier | `490125` |
| `companyName` | Supplier name | `Example Components Ltd` |
| `companyUrl` | Supplier profile address | `https://www.europages.co.uk/en/company/example-490125` |
| `country` | Supplier country | `DE` |
| `priceText` | Displayed price text | `On request` |
| `minimumOrderQuantity` | Published minimum order | `10 pieces` |
| `images` | Product image addresses | `[]` |
| `attributes` | Named product specifications | `[{"name":"Material","value":"Steel"}]` |
| `shortDescription` | Concise product summary | `Stainless plate heat exchanger` |
| `certificates` / `attachments` | Published certificates and attachments (strings or `{name, url, type}` objects) | `[]` |
| `companyPublicId` / `supplierPublicId` | Public Visable company and supplier identifiers | `"EP000123"` |
| `packageName` | Supplier membership tier when published | `"Gold"` |
| `isTopResponder` | Top-responder flag | `false` |
| `market` | Selected market code | `en` |

#### Company rows

| Field | Description | Example |
| --- | --- | --- |
| `type` | Row kind | `company` |
| `companyId` | Europages company identifier | `286830` |
| `supplierPublicId` | Public Visable supplier identifier | `"EP000286"` |
| `name` | Company name | `Example Components Ltd` |
| `url` | Company page address | `https://www.europages.co.uk/en/company/example-286830` |
| `country` | Supplier country | `DE` |
| `supplierTypes` | Supplier activities | `["Production"]` |
| `employeeCount` | Published employee range | `20-49` |
| `employeeCountMin` / `employeeCountMax` | Integer bounds of the range; max is `null` for open-ended ranges such as `1000+` | `20` / `49` |
| `executives` | Published executives and decision-makers | `[{"name":"Jane Doe","role":"CEO"}]` |
| `websites` | External company website addresses | `["https://example.com"]` |
| `documents` | Catalogues, brochures and certificate PDFs | `[]` |
| `enrichSkipped` | Reason details were not added to this search row | `row_cap` |
| `foundingYear` | Year established | `1998` |
| `verified` | Europages verification flag | `true` |
| `isQuickResponder` / `isTopResponder` | Quick-response and top-responder flags | `false` |
| `packageName` | Supplier membership tier when published | `"Gold"` |
| `phones` | Published phone and fax entries | `[{"value":"+1 555 0100","type":"landline"}]` |
| `emails` | Publicly displayed email entries | `[]` |
| `emailExisting` | Whether an email is indicated | `true` |
| `address` | Street, building number, city and postcode | `{"street":"Example Street 1","unit":"1"}` |
| `geo` | Published coordinates | `{"lat":52.52,"lng":13.405}` |
| `person` | Published contact name and role | `{"name":"Jane Doe","role":"Sales"}` |
| `web` | Company website and social links | `{"website":"https://example.com","socials":[]}` |
| `vatId` / `vatNumber` | Published tax or VAT identifier, not a phone | `null` |
| `leadAbsences` | Why a contact field is empty: checked and absent, login-only, or not checked | Reason keyed by field name, e.g. `emails` |
| `changeType` / `previousValue` | Incremental diff status (`new`, `changed`, `unchanged`, `expired`) and prior values on `changed` rows when `incrementalMode` is enabled | `"changed"` / `{}` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00Z` |

Enriched product rows can also contain contact fields. `phone`, `email` and `website` remain available as simple aliases. An empty email list is not an invitation to guess an address.

#### Suggestion and category rows

| Field | Description | Example |
| --- | --- | --- |
| `type` | Row kind (`suggestion`, `category`, `trending` or `brand`) | `category` |
| `id` / `categoryId` | Suggestion or category identifier | `100109` |
| `parentId` | Parent category ID on L2 category tree rows | `null` |
| `title` | Display label | `Machinery & equipment` |
| `text` / `value` | Suggested search phrase or source category/brand value | `hydraulic pumps` |
| `query` | Original keyword when returned by `autocomplete` | `pump` |
| `url` | Category or search target address | `https://www.europages.co.uk/en/products?categories=100109` |

#### Intent rows

| Field | Description | Example |
| --- | --- | --- |
| `type` | Row kind | `intent` |
| `source` | Interpretation mode (`ai_company_intent` or `ai_product_intent`) | `ai_product_intent` |
| `query` | Original search phrase | `hydraulic cylinder` |
| `events` | Number of response events received | `3` |
| `categories` | Suggested category values | `[]` |
| `qpListData` | Search interpretation values | `[]` |
| `closedBy` | Response completion marker | `done` |

Trending and recommended products use the product row fields above with `source` indicating their listing feed. Each delivered row is billed at the same row price.

### How to scrape Europages

1. Open Europages Scraper in Apify Console.
2. Fill `query`, a page URL or an ID field, and choose `market` or `brand` if needed.
3. Set `maxResults` to `3` for a quick test, click **Start**, and export the dataset once finished.

Empty input runs the example (`heat exchanger`, market `en`, `maxResults: 3`; normal charges apply). With `mode: "auto"`, keywords select `product_search`; URLs/IDs select `company` or `product`.

- **Search (`product_search`, `company_search`):** Pass `query` or `searchQueries`. Filter with `countryFilters`, `supplierTypes`, `employeeCounts`, `categoryIds` or `searchCategory`; use `brand: "wlw"` for DACH (`www.wlw.de`, `www.wlw.at`, `www.wlw.ch`), or `sort: "distance"` with `latitude` and `longitude`.
- **Direct details (`company`, `product`):** Pass Europages or `wlw` addresses via `companyUrl`/`companyIds`, `productUrl`/`productIds`, or `detailUrls`.
- **Company-scoped lists (`instore_search`, `supplier_recommendations`, `similar_products`):** Pass `companyUrl` or `companyIds` (`similar_products` also requires `productUrl` or `productIds`).
- **Category tree (`catalog`):** Needs no target; outputs `category` rows. `includeCatalog=true` attaches lookup tables to diagnostics only.
- **Discovery (`trending`, `product_recommendations`, `autocomplete`, `ai_company_intent`, `ai_product_intent`):** `trending` and `product_recommendations` need no target; the others take `query` or `searchQueries`. Zero-match runs report `emptyHint` in `RUN_SUMMARY`.
- **Incremental runs (`incrementalMode`):** Set `"emitChanged"` or `"newOnly"` (with optional `stateKey`, `emitUnchanged`, `emitExpired`). Rows carry `changeType` and `previousValue`; all-unchanged runs finish `SUCCEEDED` with 0 rows.

### What you can do with it

- Filter by supplier type to compare manufacturers or distributors.
- Compare staff size for companies in the same industry.
- Count verified companies by country to compare supplier coverage.

### Why use this Europages scraper?

- **Row-based charges:** enrichment updates the same row without another row charge.
- **Partial delivery:** timeout runs keep collected rows and emit a continuation cursor.
- **Visible gaps:** `leadAbsences` (`quality.evidence`) separates checked-and-absent, login-only and unchecked fields.
- **Several inputs:** run multiple keywords or detail URLs at once without duplicate keyword fetches.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是 Europages 的一家公开企业，可根据企业信息比较供应商。填写“行业或产品关键词”，还可选择“供应商所在国家”“供应商类型”或“仅已认证供应商”。

你会得到一份文件，每条是一家企业，来自 Europages 公开企业搜索结果和主页。你可以比较所选行业及国家的供应商。

你可以了解各企业的业务和所在地、供应商类型及主要产品类别，通过员工规模和成立年份比较企业背景。认证标识显示哪些供应商已被 Europages 标为已认证。主页链接、网站和图片方便进一步了解企业。公开主页还可能提供企业电话和邮箱，以及高管姓名和其公开的联系方式。

覆盖表单中的 32 个欧洲国家，包括欧盟成员国、英国、瑞士、挪威、土耳其和乌克兰。

- **企业与位置**：包含企业名称、介绍、所在地和主页链接，以及方便对应企业的识别编号。
- **产品与供应商类型**：通过主要产品类别及生产、分销等供应商类型，比较供应商提供的产品和服务。
- **企业背景**：可比较员工规模和成立年份，并通过标识查看哪些供应商被 Europages 标为已认证。
- **联系方式与网站**：包含公开的企业电话、邮箱和网站，以及高管姓名和其公开的联系方式。

**用法**

- 按供应商类型筛选，比较生产商或分销商。
- 比较同一行业中各家企业的员工规模。
- 按国家统计已认证企业数量，比较供应商覆盖情况。

**限制**

- 覆盖表单中的 32 个欧洲供应商国家；“供应商所在国家”留空则搜索全部这些国家。
- 此企业搜索表单不含类别代码筛选，也不提供以单件产品为单位的记录。
- 不含付费联系人名单，不会代发采购消息；每单最多可订购 100,000 条。

## Input parameters

All 33 parameters of the Apify Actor `lentic_clockss/europages-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `product_search`, `company_search`, `company`, `product`, `catalog`, `instore_search`, `similar_products`, `autocomplete`, `ai_company_intent`, `ai_product_intent`, `trending`, `product_recommendations`, `supplier_recommendations` | Auto selects a mode from the target fields you fill; keywords select product search. Choose a specific mode with its required targets, or the Actor selects a compatible mode and records the change in INPUT_REPORT. Modes 'catalog', 'trending', and 'product_recommendations' need no target. Mode 'supplier_recommendations' returns companies similar to a given company (companyUrl, companyIds or detailUrls). |
| `query` | Query | string | — | One keyword or phrase for search, autocomplete or company-search interpretation. In product and company search it is combined with searchQueries, without repeating identical keywords. |
| `searchQueries` | Search queries | array | — | Keywords to search. In product and company search, each keyword can return up to maxResults rows. |
| `detailUrls` | Detail URLs | array | — | Europages or wlw company or product page URLs. With automatic mode, a list containing only company pages selects company details. |
| `companyUrl` | Company URL | string | — | A full Europages or wlw company page URL. Use a current profile address from the market site you want. |
| `productUrl` | Product URL | string | — | A full Europages or wlw product page URL. Prefer the current address containing the company and product names and identifiers. |
| `companyIds` | Company IDs | array | — | Numeric Europages company identifiers or full Europages/wlw company page URLs. |
| `productIds` | Product IDs | array | — | Full Europages/wlw product page URLs or numeric product identifiers. A numeric ID may point to a missing older page; missing pages do not produce billable rows. |
| `market` | Market (language site) | string | default `"en"`; one of `en`, `fr`, `de`, `es`, `it`, `tr`, `pl`, `nl`, `pt`, `ro`, `gr`, `se`, `dk`, `fi`, `no`, `cz`, `hu`, `bg`, `ee`, `lt`, `si`, `at`, `ch`, `be`, `ie` … | Choose the Europages language or regional site. Supplier country is a separate setting in countryFilters. |
| `maxResults` | Max results per input | integer | default `70`; 1–200 | Most rows for each search query, detail URL, company ID, or product ID. Default 70; larger numbers are collected in parts of 70. All row types count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor (limits set by the Actor developer). |
| `countryFilters` | Supplier countries | array | — | Supplier country codes such as DE or FR. Enter several codes to include suppliers from several countries. |
| `countryFilter` | Supplier country (single) | string | — | One two-letter supplier country code, such as DE. It is combined with countryFilters. |
| `supplierTypes` | Supplier types | array | — | Supplier activities: Production, CustomerSpecificManufacturing, Distribution, Service or Wholesaler. |
| `categoryIds` | Category IDs | array | — | Numeric category identifiers from Europages or the leafCategoryId field of a product. Category-filtered searches can take longer. |
| `searchCategory` | Category lookup text | string | — | Category name or slug for lookup only; it does not filter search results or add dataset rows. Use categoryIds to filter by category. |
| `employeeCounts` | Employee count buckets | array | — | Employee ranges such as 1-4, 20-49 or 100-199. The older From20To49 format is also accepted. |
| `verified` | Verified suppliers only | boolean | default `false` | Limit search results to suppliers with the Europages verification flag. |
| `quickResponder` | Quick responder only | boolean | default `false` | Limit search results to suppliers marked as quick responders by Europages. |
| `sort` | Sort | string | default `"relevance"`; one of `relevance`, `distance`, `newest`, `popular` | Result order. Sorting other than relevance can take longer. 'distance' needs latitude and longitude. |
| `latitude` | Latitude | string | — | Reference latitude between -90 and 90, used with sort 'distance'. Give it together with longitude. |
| `longitude` | Longitude | string | — | Reference longitude between -180 and 180, used with sort 'distance'. Give it together with latitude. |
| `brand` | Directory brand | string | default `"ep"`; one of `ep`, `wlw` | Which directory to search. 'wlw' searches Visable's DACH industrial supplier directory (Wer liefert was) instead of Europages. |
| `maxPages` | Maximum search pages | integer | default `5`; 1–50 | Maximum search pages to request, from 1 to 50. The row limit or end of available matches may stop collection earlier. |
| `page` | Start page | integer | default `1` | The first search page to collect, starting at 1. |
| `enrichDetails` | Add details to search rows | boolean | default `true` | Add available product or company details to search rows, including public contact fields. Enabled by default. Fetch full detail records for up to 70 search rows per run; rows beyond that carry enrichSkipped. Enrichment does not create another billable row. |
| `includeCatalog` | Request category information | boolean | default `false` | Attach category seed and pool lookup tables to the run diagnostics alongside a search run. This adds no dataset rows; to get the Europages category tree as dataset rows, use mode 'catalog' instead. |
| `companySearchFallback` | Allow English-site company search fallback | boolean | default `true` | For company searches using category or sort filters, allow the English site with a supplier-country hint when the selected market search is unavailable. |
| `incrementalMode` | Incremental mode | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Compare collected rows against saved incremental state across runs. 'emitChanged' outputs only new and changed rows; 'newOnly' outputs only unseen rows. |
| `stateKey` | Incremental state key | string | — | Custom identifier for saved incremental state across runs. Leave empty to derive a key from the mode and target inputs. |
| `emitUnchanged` | Emit unchanged rows | boolean | default `false` | Include rows whose tracked fields have not changed since the previous incremental snapshot, tagged with changeType 'unchanged'. |
| `emitExpired` | Emit expired rows | boolean | default `false` | Include previously seen rows that disappeared from the current snapshot, tagged with changeType 'expired'. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "product_search",
  "query": "heat exchanger",
  "market": "en",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "company_search",
  "query": "pumps",
  "countryFilters": [
    "DE"
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "company_search",
  "brand": "wlw",
  "market": "de",
  "query": "Hydraulikpumpen",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `type` | string \| null |  |  |
| `market` | string \| null |  |  |
| `productId` | string \| null |  |  |
| `companyId` | string \| null |  |  |
| `title` | string \| null |  |  |
| `name` | string \| null |  |  |
| `url` | string \| null |  |  |
| `companyName` | string \| null |  |  |
| `companyUrl` | string \| null |  |  |
| `country` | string \| null |  |  |
| `city` | string \| null |  |  |
| `priceText` | string \| null |  |  |
| `image` | string \| null |  |  |
| `logo` | string \| null |  |  |
| `description` | string \| null |  |  |
| `slug` | string \| null |  |  |
| `uuid` | string \| null |  |  |
| `epId` | string \| null |  |  |
| `epSlug` | string \| null |  |  |
| `vatId` | string \| null |  |  |
| `employeeCount` | string \| null |  |  |
| `foundingYear` | string \| null |  |  |
| `productCount` | string \| null |  |  |
| `distributionArea` | string \| null |  |  |
| `paymentTerms` | array \| null |  |  |
| `responseRate` | string \| null |  |  |
| `averageResponseTime` | string \| null |  |  |
| `verified` | boolean \| null |  |  |
| `isQuickResponder` | boolean \| null |  |  |
| `enriched` | boolean \| null |  |  |
| `supplierTypes` | array \| null |  |  |
| `certificates` | array \| null |  |  |
| `keywords` | array \| null |  |  |
| `paymentMethods` | array \| null |  |  |
| `incoterms` | array \| null |  |  |
| `products` | array \| null |  |  |
| `supplierType` | string \| null |  |  |
| `emailExisting` | boolean \| null |  |  |
| `isShowcased` | boolean \| null |  |  |
| `price` | object \| null |  |  |
| `minimumOrderQuantity` | string \| null |  |  |
| `images` | array \| null |  |  |
| `pictures` | array \| null |  |  |
| `sellPoints` | array \| null |  |  |
| `capabilities` | array \| null |  |  |
| `top3Categories` | array \| null |  |  |
| `vCategory` | string \| null |  |  |
| `companyUuid` | string \| null |  |  |
| `acronym` | string \| null |  |  |
| `portfolioProductCount` | integer \| null |  |  |
| `certificatesCount` | integer \| null |  |  |
| `detailSource` | string \| null |  |  |
| `phone` | string \| null |  |  |
| `email` | string \| null |  |  |
| `website` | string \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  | Keys: phones\|emails\|person\|web\|geo\|address\|address.street. Values indicate whether the company page or mobile company API was read and does not carry the field (with quality.evidence saying where), whether the field is behind login (e.g. emails), or whether the surface used for this row was not checked for the field. |
| `requestUrl` | string \| null |  |  |
| `cpvCategory` | string \| null |  |  |
| `cpvCategoryId` | string \| null |  |  |
| `leafCategoryId` | string \| null |  | Leaf category numeric identifier. |
| `verticalCategoryId` | string \| null |  |  |
| `externalUrl` | string \| null |  | External product page URL when provided by the supplier. |
| `attributes` | array \| null |  |  |
| `attachments` | array \| null |  |  |
| `videos` | array \| null |  | Product or company video URLs. |
| `similarProducts` | array \| null |  |  |
| `source` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `pageUrl` | string \| null |  |  |
| `urlKind` | string \| null |  |  |
| `rowType` | string \| null |  | Normalized row subtype (product, company, category, suggestion, trending, brand, intent). |
| `executives` | array \| null |  | Company executives and decision-makers (name, role, phone, mobile, executiveType). |
| `websites` | array \| null |  | External company website URLs. |
| `documents` | array \| null |  | Catalogues, brochures, and certificate PDFs attached to the profile. |
| `quality` | object \| null |  | Per-row completeness metadata. |
| `addressCheck` | object \| null |  | Structured postal address verification metadata. |
| `employeeCountMin` | integer \| null |  | Lower integer bound parsed from employeeCount (e.g. 50 for '50-99', 1000 for '1000+'). |
| `employeeCountMax` | integer \| null |  | Upper integer bound parsed from employeeCount (null when open-ended like '1000+'). |
| `enrichSkipped` | string \| null |  | Reason detail enrichment was skipped for this row when enrichDetails=true (e.g. 'row_cap' or 'detail_failed'). |
| `shortDescription` | string \| null |  | Concise product summary text. |
| `isTopProduct` | boolean \| null |  | Whether the product is highlighted as a top product by the supplier. |
| `isPublished` | boolean \| null |  | Publication flag on product detail records. |
| `categoryId` | string \| null |  | Category identifier on category directory rows. |
| `parentId` | string \| null |  | Parent category identifier on L2 category directory rows. |
| `customerId` | string \| null |  | Visable supplier customer identifier when present. |
| `platform` | string \| null |  | Visable listing platform coverage (EP, WLW, or EP_WLW). |
| `brand` | string \| null |  | Brand name or requested directory brand. |
| `supplierPublicId` | string \| null |  | Public Visable supplier identifier. |
| `companyPublicId` | string \| null |  | Public Visable company identifier on product records. |
| `packageName` | string \| null |  | Supplier membership package name when published. |
| `isTopResponder` | boolean \| null |  | Whether the supplier is flagged as a top responder. |
| `vatNumber` | string \| null |  | Published VAT or tax registration number. |
| `changeType` | string \| null |  | Incremental diff status ('new', 'changed', 'unchanged', or 'expired') when incrementalMode is active. |
| `previousValue` | object \| null |  | Previous tracked field values on 'changed' rows when incrementalMode is active. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/europages-companies.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `type` | company | company | company |
| `market` | en | en | en |
| `name` | Viclinapack, S.L. | Permasale | LOESCH Verpackungstechnik GmbH + Co. KG |
| `title` | Viclinapack, S.L. | Permasale | LOESCH Verpackungstechnik GmbH + Co. KG |
| `url` | https://www.europages.co.uk/en/company/viclinapack-sl-22310763 | https://www.europages.co.uk/en/company/permasale-20016569 | https://www.europages.co.uk/en/company/loesch-verpackungstechnik-gmbh-co-kg-541… |
| `companyId` | 22310763 | 20016569 | 541965 |
| `country` | ES | DE | DE |
| `description` | VICLINAPACK was founded in 2012, backed by over 40 years of experience in the r… | Permasale GmbH specializes in the trade of new and used industrial machines, in… | LoeschPack is the specialist when it comes to packaging machines, complete syst… |
| `supplierType` | production, customer_specific_manufacturing, distribution | service, wholesaler | production, service |
| `verified` | true | true | true |
| `logo` | https://media.visable.com/https://wlw-1-company-facts-media20191122174836234900… | https://media.visable.com/https://wlw-1-company-facts-media20191122174836234900… | https://media.visable.com/https://wlw-1-company-facts-media20191122174836234900… |
| `pageUrl` | https://www.europages.co.uk/en/company/viclinapack-sl-22310763 | https://www.europages.co.uk/en/company/permasale-20016569 | https://www.europages.co.uk/en/company/loesch-verpackungstechnik-gmbh-co-kg-541… |
| `source` | search_api | search_api | search_api |
| `urlKind` | canonical | canonical | canonical |
| `city` | Hospitalet De Llobregat, Barcelona | Grenzach-Wyhlen | Altendorf |
| `supplierTypes` | ["production","customer_specific_manufacturing","distribution"] | ["service","wholesaler"] | ["production","service"] |
| `employeeCount` | 5 – 9 | 20 – 49 | 200 – 499 |
| `employeeCountMin` | 5 | 20 | 200 |
| `employeeCountMax` | 9 | 49 | 499 |
| `foundingYear` | 2012 | 1990 | 1919 |
| `responseRate` | 1 | 0.5 | 0.71 |
| `averageResponseTime` | less_than_24h | less_than_24h | less_than_24h |
| `isQuickResponder` | true | true | true |
| `productCount` | 25 | 234 | 36 |
| `portfolioProductCount` | 5 | 5 | 5 |
| `certificatesCount` |  |  |  |
| `distributionArea` | international | international | international |
| `keywords` | [] | [] | [] |
| `capabilities` | [] | [] | [] |
| `acronym` | VSL | PER | LVC |
| `epId` |  |  | DEU373301-00101 |
| `epSlug` |  |  |  |
| `uuid` | 9d4e5875-c758-4f62-bf8e-a2c0f6e2484a | 8ccf2b99-1f6b-40e6-809e-7daf85f694f2 | 00505682-f25b-1ee9-bd91-d25558af37fb |
| `slug` | viclinapack-sl-22310763 | permasale-20016569 | loesch-verpackungstechnik-gmbh-co-kg-541965 |
| `emailExisting` | true | true | true |
| `pictures` | ["https://wlw-1-company-facts-media20191122174836234900000006.s3.eu-central-1.a… | ["https://wlw-1-company-facts-media20191122174836234900000006.s3.eu-central-1.a… | ["https://wlw-1-company-facts-media20191122174836234900000006.s3.eu-central-1.a… |
| `top3Categories` | [{"name":"Dosing Devices and Systems","count":15},{"name":"Blister Machines","c… | [{"name":"Laboratory Glassware (Other)","count":14},{"name":"Glass Pipes","coun… | [{"name":"Food Processing Machinery","count":8},{"name":"Pillow Bag Machines","… |
| `products` | [{"productId":"36203359","name":"Candy Packaging Machine for candies and confec… | [{"productId":"37351818","name":"Horn Noack TN 220 Packaging Machine for the Ph… | [{"productId":"30338162","name":"Horizontal High-Performance Pouch Packaging Ma… |
| `address` | {"street":"Pje. Can Politic N°17","unit":null,"locality":"Hospitalet De Llobreg… | {"street":"Gewerbestrasse 7a","unit":null,"locality":"Grenzach-Wyhlen","region"… | {"street":"Industriestrasse 1","unit":null,"locality":"Altendorf","region":null… |
| `geo` | {"lat":41.3542177,"lng":2.1074799} | {"lat":47.5373897,"lng":7.696828} | {"lat":49.796517,"lng":11.016076} |
| `org` | {"name":"Viclinapack, S.L.","id":"22310763"} | {"name":"Permasale","id":"20016569"} | {"name":"LOESCH Verpackungstechnik GmbH + Co. KG","id":"541965"} |
| `web` | {"website":"https://viclinapack.com/en/about/","socials":[]} | {"website":"http://permasale.de","socials":[]} | {"website":"https://www.loeschpack.com","socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | click | click | click |
| `leadAbsences` | {} | {} | {} |
| `website` | https://viclinapack.com/en/about/ | http://permasale.de | https://www.loeschpack.com |
| `detailSource` | mobile | mobile | mobile |
| `executives` | [{"name":"(hidden in sample)","role":"sales","executiveType":"sales","gender":"… | [{"name":"(hidden in sample)","role":"executive","phone":"(hidden in sample)","… | [{"name":"(hidden in sample)","role":"marketing","phone":"(hidden in sample)","… |
| `vatId` | ESB65814634 | DE340726367 | DE813920129 |
| `websites` | ["https://viclinapack.com/en/about/"] | ["http://permasale.de"] | ["https://www.loeschpack.com"] |
| `customerId` | 110072014 | 110019123 | 1186959 |
| `platform` | EP_WLW | EP_WLW | EP_WLW |
| `enriched` | true | true | true |
| `addressCheck` | {"status":"ok","precision":"address","countryCode":"ES","distanceKm":0.02,"refe… | {"status":"ok","precision":"address","countryCode":"DE","distanceKm":0,"referen… | {"status":"ok","precision":"address","countryCode":"DE","distanceKm":0.06,"refe… |
| `documents` |  |  | [{"content":{"title":"Katalog"},"file":{"url":"https://wlw-1-company-facts-medi… |

Company and executive contacts are included only when publicly listed; personal details are hidden in the sample.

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
Use the OpenData MCP server to collect Europages Companies data. Request: Industry or product keyword: packaging machines. Return up to 20 rows (one row per entity) as a table with these columns: type, market, name, title, url, companyId, country, description, supplierType, verified. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Europages Companies (55 columns, one row per entity). Filter by supplier type to compare manufacturers or distributors. Compare staff size for companies in the same industry. Count verified companies by country to compare supplier coverage. Use only the values in the file and point out empty columns instead of guessing. Note: Company and executive contacts are included only when publicly listed; personal details are hidden in the sample.
```

## n8n, Clay and Make

All three run `lentic_clockss/europages-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~europages-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "product_search", "query": "heat exchanger", "market": "en", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/europages-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/europages-scraper",
  "input": {
    "mode": "product_search",
    "query": "{{Query}}",
    "market": "en",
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

### How much does it cost to scrape Europages?

Pricing is pay-per-event. The start event costs $0.005 per GB of memory (minimum one); at the default 512 MB the start charge is $0.005. Platform usage is included.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.0020 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

`maxResults` applies to each input, defaults to 70 and accepts up to 200; larger requests are collected in parts of 70. Free-plan runs are capped at 200 rows and 10 runs of this Actor. All delivered row types count toward the limits; the run stops at your **Maximum cost per run** (`maxTotalChargeUsd`).

Example: three keywords delivering five rows each give 15 rows. On the Free plan at 512 MB: `15 × $0.003 + $0.005 = $0.050`. Fewer delivered rows mean fewer charges; an empty dataset can still incur the start fee.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Coverage spans the 32 European supplier countries in the form; leave Supplier country empty to search all of them.
- Category-code filters and individual product rows are not part of this company search form.
- Paid contact lists and procurement messages on your behalf are excluded, and orders allow up to 100,000 rows.

- Coverage varies across market and mode combinations; category and custom-sort searches may take longer or fall back to `en`.
- `searchCategory` auto-resolves (`emptyHint` in `RUN_SUMMARY` when unmatched); `includeCatalog` adds no rows (use `mode: catalog`).
- Row types are `product`, `company`, `category`, `suggestion`, `trending`, `brand` and `intent`.
- Private account data, supplier inquiries and category-showroom pages are unsupported; plain aborts deliver nothing.

## FAQ

**What information is in the Europages companies file?**

Each row describes a company and where it is, with a description and profile link. You can compare staff size and founding year, supplier types and top 3 product categories. Verified badges identify suppliers marked as verified. Public profiles may add company phones, emails and websites, plus named executives and their published contact details. The sample on this page shows the exact column names.

**How do I order Europages suppliers for one country and industry?**

Write the industry keyword, for example precision metal fabrication or commercial furniture, and pick the supplier country, such as Poland or Italy, under Supplier country. Tick Verified suppliers only or choose a Supplier type, such as Manufacturer or Distributor, if you like. Then set the number of rows you want.

**Does the Europages file include phone numbers or non-EU countries?**

Rows include the company phone and email where the profile shows them, and can list named executives with the email address and phone number published for them; paid contact lists are excluded. Supplier countries across Europe are covered, including the UK, Switzerland and Norway; pick one under Supplier country or leave it empty for all. An order can ask for up to 100,000 rows.

**Can I get a list of verified Europages manufacturers in Italy?**

Yes. Search for the industry, for example designer furniture and interior fitting manufacturers, with Italy as the supplier country and tick Verified suppliers only. The rows show company names, countries, supplier types and profile links, so you can sort a shortlist of verified producers before you contact them yourself.

**How long does a Europages supplier list take to deliver?**

The company listings are collected after you order, for the country and industry you entered. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If the directory has fewer matching companies than the rows you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Europages?**

Public availability does not settle permission for every use. Check Europages terms and data-protection law; personal data needs a lawful basis.

**Why did my run end as ABORTED?**

Timeout runs end SUCCEEDED with partial results. ABORTED means manually aborted; use Abort gracefully to keep rows and get a cursor.

**How many results can I get?**

Request 1–200 rows per input; matches, maxPages , your cost ceiling and Free-plan limits can reduce delivery.

**Why are some fields empty?**

Europages may not publish them, or a detail page may be unavailable. leadAbsences distinguishes checked-and-absent, login-only and not-checked fields.

**Can I collect phones and emails?**

Public phones and fax numbers appear in detail or enriched rows. emailExisting emails may require login and stay empty. The Actor never logs in or sends supplier inquiries.

**Which market should I choose?**

Choose the language or regional site ( en , de , at , ch , be , ie , lu , or locale tags like de-AT , fr-BE ). Set brand: "wlw" for www.wlw.{de,at,ch} . Use countryFilters for supplier country; .com is only a gateway.

**Can I use a product ID without its URL?**

Yes, though older numeric IDs may 404; prefer full URLs. Missing pages create no billable rows.

## Related b2b & suppliers sources

- [Faire Wholesale Products | Brands, Wholesale Prices & MOQs](faire-com.md)
- [Global Sources Supplier Products | Company & Country](globalsources-com.md)
- [IndiaMART Supplier Listings | Prices, Companies & Cities](indiamart-com.md)
- [iPROS | Japan B2B products and companies](ipros-com.md)
- [Kompass B2B Company Directory | Activities & Company Types](kompass-com.md)
- [MonotaRO Catalog Products | Yen Prices, Brands & Specs](monotaro-com.md)
- [Thomasnet US Supplier Profiles | Sales, Staff & Headings](thomasnet-com.md)
- [Xometry Capability Pages | Processes, Materials & Cases](xometry-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
