# iPROS | Japan B2B products and companies

**iPROS 日本 B2B 工业产品与企业名录**

B2B & suppliers / B2B 与供应商 · Source: ipros.com · Full web page: [https://kaneliu120.github.io/datasets/ipros-com/](https://kaneliu120.github.io/datasets/ipros-com/)

A spreadsheet of Japanese industrial products and the companies that list them on iPROS, with one product per row for the Japanese keyword you enter.

| | |
|---|---|
| Coverage | iPROS Japan industrial products, manufacturers, weekly rankings and category trees, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Product search (`product_search`), Product detail (`product_detail`), Company search (industry / region / market) (`company_search`), Company detail (`company_detail`), Company product list (`company_products`), Weekly product ranking (`ranking`), Weekly company ranking (`company_ranking`), Category reference tables (`categories`), Live sitemap directory index (`sitemap`) |
| Markets (2) | English (/en/), Japanese (/) |
| Row contract | 1 row = 1 entity. Each row is one public iPROS industrial product with details about the company that lists it. |
| Output fields | 64 documented; free sample has 42 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/ipros-b2b) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/ipros-b2b?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/ipros-b2b) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/ipros-b2b.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/ipros-com/openapi.json) |
| Apify Store | [Apify Actor ipros-scraper](https://apify.com/lentic_clockss/ipros-scraper) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/ipros-japan-industrial-manufacturers-and-products) |
| API.market | [API.market listing](https://api.market/store/opendata-best/ipros-japan) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source ipros-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/ipros-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/ipros-b2b.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/ipros-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/ipros-com/](https://kaneliu120.github.io/datasets/ipros-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/ipros-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/ipros-japan` (API.market key required).

## Overview

You get a file with one row per product, read from public Japanese iPROS search, product and company pages.

You can read Japanese product names, descriptions and uses, with photos, categories and product links. You can see company names and reference numbers, addresses and map positions, with official websites and public phones where published. You get public catalog links and update dates, with published price ranges and delivery notes if available.

Coverage is public product listings on the Japanese iPROS site.

### What the file contains

- **Products and uses.** You can read Japanese product names, descriptions and uses, with photos, categories and product links.
- **Companies and locations.** You can see company names and reference numbers, addresses and map positions, with official websites and public phones where published.
- **Catalogs and buying details.** You get public catalog links and update dates, with published price ranges and delivery notes if available.

### What does iPROS Scraper do?

iPROS Scraper collects public product and supplier information from `www.ipros.com` (iPROS, イプロス), covering Japanese manufacturers (`JP`, 47 prefectures) and 35 overseas supplier countries (`US`, `CN`, `TW`, `KR`, `DE`, `GB`, `SG`, `TH`, `VN`, `IN`, `CA`, `MX`, `FR`, `IT` and 21 others, plus `OVERSEAS` and `ALL`). It returns eight row types (`product`, `product_detail`, `company`, `company_detail`, `ranking_product`, `ranking_company`, `taxonomy` and `sitemap`) with corporate contact fields and optional incremental change tracking. It is an unofficial tool, not affiliated with iPROS.

- **Product search & detail:** `keyword`, `searchQueries`, `categoryId`, `category2Id`, `productId`, `productIds`, `detailUrls` or `startUrls`.
- **Company search & detail:** `market`, `businessClass`, `prefecture`, `district`, `companyId`, `companyIds`, `detailUrls` or `startUrls`. Category, industry and region fields accept numeric IDs or English/Japanese names (`Tokyo`, `東京都`, `Logistics Equipment`).
- **Company products:** choose `company_products` for separate product rows per `companyId` / `companyIds`.
- **Rankings & sitemap:** choose `ranking` (`rankingType`: `product` or `company`), `company_ranking`, `categories` (`taxonomy` row) or `sitemap` (`/sitemap/` live directory).
- **Incremental monitoring:** set `incrementalMode` (`emitChanged` or `newOnly`) to emit only new or changed rows with `changeType` and `previousValue`.

`locale` accepts `en` and `ja` (default `en`). Company lead fields and weekly rankings read the Japanese source pages so street numbers, building floors and corporate fields are preserved. `enrichDetails` is enabled by default for searches and adds details to existing rows without a second row charge.

### What data can you extract from iPROS?

Every row includes `rowType`, `id`, `locale` and `scrapedAt`. The dataset schema declares 64 nullable fields across eight row types, keeping columns consistent within each mode. Examples below illustrate the format; they are not a live sample.

#### Product and product detail rows: `product`, `product_detail`

| Field | Description | Example |
| --- | --- | --- |
| `productId` | Product identifier | `2000123456` |
| `name` | Product name | `Industrial sensor` |
| `url` | Product URL | `https://www.ipros.com/product/detail/2000123456/` |
| `companyId` | Supplier ID | `2099665` |
| `companyName` | Supplier name | `Example Co.` |
| `countryCode` | Supplier ISO-2 country | `JP` |
| `image` | Product image URL | `https://example.com/sensor.jpg` |
| `catchCopy` | Product catch line | `Compact and durable` |
| `tags` | Application tags | `["Automation"]` |
| `description` | Product overview | `Sensor for equipment` |
| `basicInformation` | Core specs | `0-10 V` |
| `detailedInformation` | Extended specs | `Options` |
| `applications` | Use cases | `Packaging` |
| `deliveryTime` | Lead time | `2 weeks` |
| `priceRange` | Price text | `Contact supplier` |
| `companyInformation` | Supplier summary | `Example Co., Tokyo` |
| `relatedCategories` | Category labels | `Sensors` |
| `categoryLinks` | Breadcrumb links | `[{"id":"100113"}]` |
| `relatedProductCount` | Related product count | `6` |
| `relatedProducts` | Related products | `[{"productId":"2000123457"}]` |
| `inquiryUrl` | Inquiry form URL | `https://www.ipros.com/inquiry/` |
| `officialSiteUrl` | External URL | `https://example.com/` |
| `catalogs` | Linked catalogs | `[{"catalogId":"1"}]` |

#### Company and company detail rows: `company`, `company_detail`

Search rows include profile fields when enrichment succeeds.

| Field | Description | Example |
| --- | --- | --- |
| `companyId` | Company ID | `2099665` |
| `name` | Company name | `Example Co.` |
| `url` | Company URL | `https://www.ipros.com/company/detail/2099665/` |
| `countryCode` | Supplier ISO-2 code | `US` |
| `logo` | Logo URL | `https://example.com/logo.png` |
| `industries` | Listed industries | `[{"id":"100077"}]` |
| `phones` | Phone and fax list | `[{"value":"+1 555 0100","type":"landline"}]` |
| `address.full` | Business address | `Tokyo, Japan` |
| `address.postalCode` | Postal code | `100-0000` |
| `representative` | Corporate representative | `Jane Doe` |
| `capital` | Stated capital | `JPY 10,000,000` |
| `employees` | Headcount | `120` |
| `founded` | Founded year | `1985` |
| `industryText` | Industry summary | `Machinery` |
| `businessActivities` | Business overview | `Industrial equipment` |
| `web.website` | External website | `https://example.com/` |
| `org` | Organization summary | `{"id":"2099665"}` |
| `geo` | Coordinates | `{}` |
| `addressCheck` | Address check metadata | `{}` |
| `productCount` | Total products stated | `25` |
| `catalogCount` | Catalog count | `4` |
| `emails` | Public email list | `[]` |
| `person` | Named contact | `{}` |
| `leadAbsences` | Absence reasons | `{"emails":"not_verified (<note>)"}` |

#### Ranking, taxonomy, sitemap and incremental fields: `ranking_product`, `ranking_company`, `taxonomy`, `sitemap`

| Field | Description | Example |
| --- | --- | --- |
| `rank` | Weekly position from 1 to 100 (`ranking_product`, `ranking_company`) | `1` |
| `productCategories` | Bundled category IDs, labels and markets (`taxonomy`) | `[{"id":"100113","name":"Logistics Equipment"}]` |
| `section` | Directory section heading (`sitemap` rows) | `Product Categories` |
| `changeType` | Incremental status (`new`, `changed`, `unchanged`, `expired`) | `changed` |
| `previousValue` | Prior tracked field values when `changeType` is `changed` or `expired` | `{"priceRange":"JPY 5,000"}` |

When combining modes in one workflow, prefer JSONL or filter with `json_extract` on `rowType` in SQLite instead of a single wide CSV.

### How to scrape iPROS

1. Open iPROS Scraper in Apify Console.
2. Fill a target field (`keyword`, `searchQueries`, `market`, `categoryId`, `prefecture` or `detailUrls`) and leave `mode` on `auto`.
3. Set `maxResults` to `5` for a quick test run.
4. Click **Start** and download your dataset as JSON, CSV or Excel.

Empty input runs an example product search capped at 3 rows. In `auto` mode, URLs take precedence over IDs, keywords, product categories and company filters; setting an overseas `market` (such as `US` or `DE`) with no product target automatically selects `company_search`.

### What you can do with it

- Group products by company reference number to compare makers.
- Filter product descriptions for the type of equipment you need.
- Compare update dates to find products with recently revised information.

### Why use this iPROS scraper?

- **36-country coverage.** Filter domestic Japanese manufacturers (`JP`) or 35 overseas supplier markets (`US`, `CN`, `DE`, `TW`, `KR`, `OVERSEAS`, `ALL`) with normalized `countryCode`.
- **Human-friendly inputs & batching.** Pass English or Japanese category, industry and prefecture names, and batch multiple keywords, IDs or URLs in one run.
- **Pay per delivered row.** Detail enrichment and incremental filtering never double-bill rows.
- **No setup.** No external proxies or iPROS account required.

## 中文说明

每条是 iPROS 的一件公开工业产品，并附发布企业的信息。填写“日文商品关键词”，例如 センサー 或 ポンプ，比较产品及其公开介绍。

你会得到一份文件，每条是一件产品，来自日本 iPROS 的公开搜索结果、产品页面和企业页面。

你可以阅读日文产品名称、介绍和用途，查看照片、类别及产品链接；了解企业名称、编号、地址和地图位置，以及公开的官方网站和电话。文件还包含公开的目录链接和更新日期，以及已公布且可获取的价格区间和交货说明。

覆盖范围为日本 iPROS 网站的公开产品信息。

- **产品与用途**：可阅读日文产品名称、介绍和用途，并查看照片、类别和产品链接。
- **企业与位置**：可查看企业名称、编号、地址、地图位置，以及公开的官方网站和电话。
- **目录与采购信息**：包含公开的目录链接和更新日期，以及已公布且可获取的价格区间和交货说明。

**用法**

- 按企业编号给产品分组，比较生产商。
- 在产品介绍中筛选所需的设备类型。
- 比较更新日期，找出近期修改过资料的产品。

**限制**

- 仅覆盖日文站；表单不支持英文站、类别编号筛选或指定单个页面。
- 没有要求必须带企业名称的筛选，未公开的信息会留空。
- 不含供应商私人电话和邮箱，也不提供门户账户访问；不会代购或代发消息。
- 目录链接仅按公开页面公布的内容提供；每单最多可订购 100,000 条。

## Input parameters

All 24 parameters of the Apify Actor `lentic_clockss/ipros-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `product_search`, `product_detail`, `company_search`, `company_detail`, `company_products`, `ranking`, `company_ranking`, `categories`, `sitemap` | Choose what to collect. Auto selects detail mode from page URLs or IDs, product search from keywords or categories, and company search from industries, regions or an overseas market; select company_products, ranking, company_ranking, categories or sitemap explicitly. |
| `market` | Country / market | string | — | Supplier country or market selector: JP (default domestic), OVERSEAS, ALL, or any of the 35 overseas supplier ISO-2 codes or country names such as US, CN, TW, KR, DE or GB. In Auto mode without a product target, an overseas country selects company_search. |
| `startUrls` | Start URLs | array | — | iPROS page URLs: `/product/detail/{id}/`, `/company/detail/{id}/`, `/search/product/`, `/search/company/`, `/ranking/product/`, `/ranking/company/` and `/sitemap/`. Detail URLs in one list should be of the same page type; a single search-page URL supplies its keyword and filters. |
| `detailUrls` | Detail URLs | array | — | Batch iPROS product or company detail page URLs (`/product/detail/{id}/` or `/company/detail/{id}/`). |
| `keyword` | Keyword | string | — | One search phrase in English or Japanese. A keyword selects product search unless you choose company_search. |
| `searchQueries` | Batch search keywords | array | — | Multiple product or company search keywords in English or Japanese, each collecting up to maxResults rows. |
| `productId` | Product ID | string | — | Identifier from an iPROS product detail URL. With Auto mode, this selects product_detail. |
| `productIds` | Batch product IDs | array | — | Multiple iPROS product identifiers to collect in product_detail mode. |
| `companyId` | Company ID | string | — | Identifier from an iPROS company detail URL. With Auto mode, this selects company_detail; choose company_products to collect its products. |
| `companyIds` | Batch company IDs | array | — | Multiple iPROS company identifiers to collect in company_detail or company_products mode. |
| `categoryId` | Product category (first level) | string | — | First-level product category numeric ID or English/Japanese name, such as 100113, Building Materials or Logistics Equipment. |
| `category2Id` | Product category (second level) | string | — | Second-level product category numeric ID or English/Japanese name, such as 100385 or Cargo Handling. |
| `businessClass` | Company industry | string | — | Company industry numeric ID or English/Japanese name, such as 100077 or Information and Communications. With Auto mode, this selects company_search. |
| `prefecture` | Prefecture / foreign region | string | — | Prefecture or overseas supplier region: numeric ID (1-47 for Japan such as 13, or overseas IDs such as 100036), English/Japanese name (such as Tokyo or 東京都) or ISO-2 country code (such as US or CN). |
| `district` | Company region group | string | — | Company region-group numeric ID or English/Japanese name, such as 4 or Southern Kanto. With Auto mode, this selects company_search. |
| `rankingType` | Ranking type | string | default `"product"`; one of `product`, `company` | Weekly ranking list to collect when mode is ranking: product (`/ranking/product/`) or company (`/ranking/company/`). |
| `locale` | Locale | string | default `"en"`; one of `en`, `ja` | Search-page language: en for English or ja for Japanese. Company lead and detail fields (address, phones, representative, capital, employees, founded) and weekly rankings always read the authoritative Japanese source page, so street numbers, building floors and corporate fields are preserved. |
| `maxResults` | Max results per input | integer | default `70`; 1–5000 | Maximum rows per keyword, search target, ID or start URL; default 70, with larger requests collected in parts of up to 70. Your maximum charge limits the run; Free Apify plan users are limited to 200 rows per run and 10 total runs. |
| `enrichDetails` | Enrich details | boolean | default `true` | Add available product details and company contacts to search rows without a separate row charge. Enabled by default; attempts up to 10 product rows or 8 company rows per search. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |
| `incrementalMode` | Incremental mode | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Compare rows against a saved state snapshot in the named key-value store to emit only new or changed items across recurring runs. |
| `stateKey` | Incremental state key | string | — | Optional identifier for the saved incremental snapshot. Leave empty to derive a stable key automatically from your target fields. |
| `emitUnchanged` | Emit unchanged rows | boolean | default `false` | Also emit rows whose tracked values have not changed since the previous snapshot, marked with changeType = unchanged. |
| `emitExpired` | Emit expired rows | boolean | default `false` | Emit expired rows (changeType = expired) for previously tracked items that are absent from the current run. |

### Example input

**Example input**

```json
{
  "searchQueries": [
    "sensor",
    "inverter"
  ],
  "categoryId": "Logistics Equipment",
  "maxResults": 5
}
```

**Example input**

```json
{
  "market": "US",
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "ranking",
  "rankingType": "company",
  "maxResults": 10
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string \| null |  |  |
| `rowType` | string \| null |  |  |
| `id` | string \| null |  |  |
| `type` | string \| null |  |  |
| `locale` | string \| null |  |  |
| `productId` | string \| null |  |  |
| `companyId` | string \| null |  |  |
| `name` | string \| null |  |  |
| `title` | string \| null |  |  |
| `description` | string \| null |  |  |
| `image` | string \| null |  |  |
| `companyName` | string \| null |  |  |
| `companyUrl` | string \| null |  |  |
| `url` | string \| null |  |  |
| `officialSiteUrl` | string \| null |  |  |
| `priceRange` | string \| null |  |  |
| `companyLogo` | string \| null |  |  |
| `isPr` | boolean \| null |  |  |
| `addressCheck` | object \| string \| null |  | Address verification metadata when present on a company record. |
| `applications` | string \| null |  | Product application domains and use-case notes from the product detail page. |
| `basicInformation` | string \| null |  | Core product specification summary block from the product detail page. |
| `categoryLinks` | array \| null |  | Breadcrumb and related category links `{id, level, name, url}` on a product detail page. |
| `companyInformation` | string \| null |  | Supplier overview section printed on a product detail page. |
| `deliveryTime` | string \| null |  | Lead-time or delivery schedule text on a product detail page. |
| `inquiryUrl` | string \| null |  | iPROS inquiry form URL associated with the product or supplier. |
| `logo` | string \| null |  | Company logo image URL from Organization JSON-LD or ranking/detail header. |
| `rank` | integer \| null |  | Weekly ranking position (1-100) on `/ranking/product/` or `/ranking/company/`. |
| `relatedCategories` | string \| null |  | Related category labels printed on a product detail page. |
| `relatedProductCount` | integer \| null |  | Count of related product items linked from a product detail page. |
| `relatedProducts` | array \| null |  | Related product items `{productId, name, url}` when full child arrays are requested. |
| `phone` | string \| null |  |  |
| `profile` | string \| null |  |  |
| `businessActivities` | string \| null |  |  |
| `detailedInformation` | string \| null |  |  |
| `industries` | array \| null |  |  |
| `products` | array \| null |  |  |
| `productCount` | integer \| null |  | Total products stated in the company page heading; null when the page shows no total. |
| `productsOnPage` | integer \| null |  | Product cards listed on the company page itself (usually fewer than productCount). |
| `productsUrl` | string \| null |  |  |
| `catalogs` | array \| null |  |  |
| `catalogCount` | integer \| null |  | Catalog total from the page heading, or the number of distinct listed catalogs when no total is shown. |
| `lastUpdated` | string \| null |  | Date the page was last updated, YYYY-MM-DD. |
| `catchCopy` | string \| null |  | Product catch line from the company's product list (company_products rows). |
| `tags` | array \| null |  | Application tags on the product card (company_products rows). |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `representative` | string \| null |  |  |
| `founded` | string \| null |  |  |
| `employees` | string \| null |  |  |
| `capital` | string \| null |  |  |
| `industryText` | string \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |
| `countryCode` | string \| null |  | ISO-2 supplier country code resolved from market, prefecture or company address. |
| `section` | string \| null |  | Directory section label on live sitemap rows. |
| `changeType` | string \| null |  | Incremental diff status (`new`, `changed`, `unchanged`, or `expired`) when incremental monitoring is active. |
| `previousValue` | object \| null |  | Previously recorded tracked field values when `changeType` is `changed` or `expired`. |
| `scrapedAt` | string \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/ipros-b2b.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `type` | product | product | product |
| `productId` | 2000552201 | 409269001 | 2000156409 |
| `name` | 最大2400mm対応！下水管止水プラグ『止水ボール』 | チラー用DCキャンドモータポンプ | 圧送排水ポンプユニット 【スマートポンプNシリーズ】 |
| `title` | 最大2400mm対応！下水管止水プラグ『止水ボール』 \| イプロス | チラー用DCキャンドモータポンプ \| イプロス | 圧送排水ポンプユニット 【スマートポンプNシリーズ】 \| イプロス |
| `url` | https://www.ipros.com/product/detail/2000552201/ | https://www.ipros.com/product/detail/409269001/ | https://www.ipros.com/product/detail/2000156409/ |
| `description` | ホーシンの最大2400mm対応！下水管止水プラグ『止水ボール』の技術や価格情報などをご紹介。空気を注入するだけで設置完了！下水管工事の短縮に貢献する止水プラグ… | 三相電機のチラー用DCキャンドモータポンプの技術や価格情報などをご紹介。冷温水循環装置用！DCブラシレスモータを用いたキャンドモータポンプ！イプロスでは 配管… | スマートポンプジャパンの圧送排水ポンプユニット 【スマートポンプNシリーズ】の技術や価格情報などをご紹介。クリーニング機能搭載モデルで汚れの堆積激減！バックア… |
| `image` | https://image.www.ipros.com/public/product/image/5c4/2000552201/IPROS3783818621… | https://image.www.ipros.com/public/product/image/5e4/409269001/IPROS14360770657… | https://image.www.ipros.com/public/product/image/8ec/2000156409/IPROS9050252603… |
| `companyId` | 1393606 | 409269 | 2036343 |
| `companyName` | 株式会社ホーシン | 三相電機株式会社 | 有限会社スマートポンプジャパン 東京本社 |
| `companyUrl` | https://www.ipros.com/company/detail/1393606/ | https://www.ipros.com/company/detail/409269/ | https://www.ipros.com/company/detail/2036343/ |
| `companyLogo` | https://image.www.ipros.com/public/company/logo/90f/1393606/IPROS09968943904809… | https://image.www.ipros.com/public/company/logo/de4/409269/IPROS905245977564629… | https://image.www.ipros.com/public/company/logo/fd2/2036343/IPROS33269420682120… |
| `officialSiteUrl` | https://hoshin.co.jp/ | http://www.sanso-elec.co.jp | https://www.smartpump.jp/ |
| `isPr` | true | true | false |
| `locale` | ja | ja | ja |
| `source` | product_serp+detail+company | product_serp+detail+company | product_serp+detail+company |
| `tags` | ["排水材"] | ["配管・断熱"] | ["ショーケース（店舗一般用・冷凍・冷蔵・保温等）","ポンプ","配管・断熱"] |
| `address` | {"street":"四宮3-10-34","unit":"","locality":"門真市","region":"大阪府","postalCode":"5… | {"street":"青山北一丁目１番１号","unit":"","locality":"姫路市","region":"兵庫県","postalCode":"… | {"street":"北沢3-2-16","unit":"","locality":"世田谷区","region":"東京都","postalCode":"1… |
| `geo` | {"lat":34.7350991,"lng":135.61395200000004} | {"lat":34.8530417,"lng":134.6440082} | {"lat":35.6667591,"lng":139.67311159999997} |
| `org` | {"name":"株式会社ホーシン","id":"1393606"} | {"name":"三相電機株式会社","id":"409269"} | {"name":"有限会社スマートポンプジャパン 東京本社","id":"2036343"} |
| `web` | {"website":"https://hoshin.co.jp/","socials":[]} | {"website":"http://www.sanso-elec.co.jp","socials":[]} | {"website":"https://www.smartpump.jp/","socials":[]} |
| `leadSource` | entity | entity | entity |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"not_verified (email is not read from iPROS pages)","person":"not_ver… | {"emails":"not_verified (email is not read from iPROS pages)","person":"not_ver… | {"emails":"not_verified (email is not read from iPROS pages)","person":"not_ver… |
| `basicInformation` | 【展示会出展情報】 開催：先進建設・防災・減災技術フェアin熊本2026 場所：グランメッセ熊本 会期：2026年11月18日(水) 10:00-17:00 … | 【ラインアップ】 ■PD-051 ■PDH-054 ■PD-055 ■PD-22 ■PD-51（駆動回路別置型） ■PDS-72 ※詳しくはPDF資料をご覧い… | 【特長】 ■用途・仕様によって選べる10機種！ ■全モデルともに点検口を標準搭載しています ■「クリーニング機能」や、「バックアップ機能」を搭載(雑排Nシリー… |
| `priceRange` | 詳細はお問い合わせください | - | 10万円 ~ 50万円 |
| `deliveryTime` | 詳細はお問い合わせください | 詳細はお問い合わせください | 詳細はお問い合わせください ※機種によって納期が変動します。お問い合わせください。 |
| `applications` | 【用途】 下水管渠内の工事・調査時や清掃、メンテナンス、事故・災害復旧工事等における水替え工 など | ※使用例についてはお問い合わせください。 ※詳しくはPDF資料をご覧いただくか、お気軽にお問い合わせ下さい。 | 鉄道施設(駅ナカ店舗や駅職員室)、オフィスビル、コンビニエンスストア、ファミリーレストラン、スーパーマーケット、飲食店、クリニック、戸建て住宅の地下などにご採… |
| `companyInformation` | 株式会社ホーシン 建材・資材・什器メーカー 特設サイト 公式サイト 電話番号・住所 当社では昭和57年の創業以来、「建設資材のパイオニア」として、独自の工夫を… | 三相電機株式会社 その他 特設サイト 公式サイト 電話番号・住所 誠実に…ただひたすら、誠実にありたい お客様、仕入れ先様、株主様、地域の皆様、従業員とそのご… | 有限会社スマートポンプジャパン 東京本社 建材・資材・什器メーカー 特設サイト 公式サイト 電話番号・住所 フランスSFA社製サニポンプシリーズ(SFAポンプ… |
| `relatedCategories` | 土木資材 一般土木資材 排水材 | 設備 給排水設備機器 配管・断熱 | 設備 店舗設備 ショーケース（店舗一般用・冷凍・冷蔵・保温等） 給排水設備機器 ポンプ 配管・断熱 |
| `categoryLinks` | [{"name":"建材 36246 件","url":"https://www.ipros.com/search/product/?category1=10… | [{"name":"建材 36246 件","url":"https://www.ipros.com/search/product/?category1=10… | [{"name":"建材 36246 件","url":"https://www.ipros.com/search/product/?category1=10… |
| `relatedProducts` | [{"productId":"2000749419","name":"設備 【KM式】塩ビパイプに接続シリーズ 株式会社鬼頭忠兵衛商店","url":"htt… | [{"productId":"2000749742","name":"設備 超小型PMキャンドモータポンプ『NEX』 株式会社ニクニ 本社、本社営業部、大阪営… | [{"productId":"2000382387","name":"設備 『ソウゴ排水ポンプユニット』 株式会社相互ポンプ製作所","url":"https… |
| `catalogs` | [{"catalogId":"280504","name":"管路維持用品総合カタログVer.7","url":"https://www.ipros.com/… | [{"catalogId":"51385","name":"チラー用ＤＣキャンドモータポンプ カタログ","url":"https://www.ipros.c… | [{"catalogId":"790838","name":"【製品資料】床上げ不要。圧送排水ポンプ『スマートポンプNシリーズカタログ』","url":"ht… |
| `catalogCount` | 3 | 1 | 3 |
| `inquiryUrl` | https://www.ipros.com/inquiry/register/1/2706674 | https://www.ipros.com/inquiry/register/1/293056 | https://www.ipros.com/inquiry/register/1/1124993 |
| `lastUpdated` | 2026-10-27 | 2019-04-18 | 2025-12-16 |
| `catchCopy` | 空気を注入するだけで設置完了！下水管工事の短縮に貢献する止水プラグ【NETIS登録済】NETIS登録番号：QS-200018-A | 冷温水循環装置用！DCブラシレスモータを用いたキャンドモータポンプ！ | クリーニング機能搭載モデルで汚れの堆積激減！バックアップ機能搭載により排水トラブルでもストップしない安心設計 ※施工ガイド配布中 |
| `detailedInformation` |  |  |  |
| `relatedProductCount` | 7 | 9 | 9 |
| `countryCode` | JP | JP | JP |
| `rowType` | product | product | product |
| `id` | 2000552201 | 409269001 | 2000156409 |
| `addressCheck` | {"status":"ok","precision":"postal","countryCode":"JP","distanceKm":0.07,"refer… | {"status":"ok","precision":"postal","countryCode":"JP","distanceKm":2.94,"refer… | {"status":"ok","precision":"postal","countryCode":"JP","distanceKm":0.32,"refer… |

Product names and descriptions are in Japanese; unpublished details stay empty, and the sample hides public company phones.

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
Use the OpenData MCP server to collect iPROS data. Request: Product keyword in Japanese: ポンプ. Return up to 20 rows (one row per entity) as a table with these columns: type, productId, name, title, url, description, image, companyId, companyName, companyUrl. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of iPROS (42 columns, one row per entity). Group products by company reference number to compare makers. Filter product descriptions for the type of equipment you need. Compare update dates to find products with recently revised information. Use only the values in the file and point out empty columns instead of guessing. Note: Product names and descriptions are in Japanese; unpublished details stay empty, and the sample hides public company phones.
```

## n8n, Clay and Make

All three run `lentic_clockss/ipros-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~ipros-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchQueries": ["sensor", "inverter"], "categoryId": "Logistics Equipment", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/ipros-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/ipros-scraper",
  "input": {
    "searchQueries": [
      "sensor",
      "inverter"
    ],
    "categoryId": "Logistics Equipment",
    "maxResults": 5,
    "market": "{{Country / market}}"
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).

### How much does it cost to scrape iPROS?

Pricing is pay per event: an Actor start event costs $0.005, plus the per-row charge for each delivered dataset item. Platform usage is included.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

For example, 50 rows on the Free plan cost `50 × $0.003 + $0.005 = $0.155`. `maxResults` caps each target input (default `70`), and **Maximum cost per run** (`maxTotalChargeUsd` in the API) caps total spend. Free plan users can collect up to 200 rows per run across 10 runs, and the **$5.00** monthly Free credit covers about **1,666 rows**.

### Limitations

- Only the Japanese site is covered; the English site, category-number filters and individual page requests are not offered by this form.
- There is no filter requiring a company name, and unpublished details stay empty.
- Private supplier phone numbers and emails, and portal account access are excluded, and no purchases or messages are made for you.
- Catalog links appear only as published on public pages; each order can request up to 100,000 rows.

- Public `www.ipros.com` profiles do not publish staff email addresses or contact names (`emails` is `[]` and `person` is `{}`).
- The `robots.txt` of `www.ipros.com` lists `*?*&keyword=` for combined query URLs; category, industry and region filters use directory paths, while `keyword` and `searchQueries` run targeted lookups.
- Weekly rankings read `/ranking/product/` and `/ranking/company/` on the Japanese pages (up to 100 items per list).
- Search enrichment is capped at 10 product or 8 company detail pages per search page to stay within run time budgets.
- Company profile rows omit embedded product arrays; use `company_products` for full product lists.
- A non-graceful abort stops immediately without delivering rows.

## FAQ

**What information is in the iPROS product file?**

Each row describes one product in Japanese, with its name, description, uses, photo and page link. You can group products by company reference number and see published company names, locations and websites. Public catalog links, price ranges, delivery notes and update dates can help you compare products. Unpublished details stay empty. The sample on this page shows the exact column names.

**What keyword do I enter to order iPROS products?**

Enter a Japanese product word in Product keyword in Japanese, for example センサー for sensors or ポンプ for pumps, and the number of rows you want. Each row names the listing company where iPROS shows one, so you can group or filter by company afterwards. Unpublished details stay empty rather than being filled in.

**Does the iPROS file cover the English site or supplier contacts?**

The Japanese iPROS site is what is collected by default, so product titles and descriptions come in Japanese. Private supplier phone numbers and emails are not included, and nothing is bought or sent to suppliers for you. Only guest-visible public pages are used. An order can ask for up to 100,000 rows.

**How can I list Japanese sensor makers from iPROS?**

Order the keyword センサー. Compare product names and descriptions, then group rows by company reference number to see which makers list the most sensor products. Follow the product and company links to read the public catalogs and product details they publish.

**How long does an iPROS product list take to arrive?**

The product listings are collected from the Japanese iPROS site after you order. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If your Japanese keyword matches fewer listings than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape iPROS?**

This Actor reads publicly accessible pages only. You remain responsible for complying with iPROS terms of use and applicable data-protection laws when storing or contacting businesses.

**Why did my run end as ABORTED?**

Timeout-limited runs end SUCCEEDED with partial: true and a nextCursor . ABORTED means the run was manually stopped; use Abort gracefully to keep collected rows and receive a continuation cursor.

**How do country filtering and free-text names work?**

market accepts JP , OVERSEAS , ALL or any of the 35 supported overseas ISO-2 codes and country names ( US , CN , TW , KR , DE , GB , etc.). categoryId , category2Id , businessClass , prefecture and district accept numeric IDs or English/Japanese labels.

**How does incremental monitoring bill rows?**

When incrementalMode is emitChanged or newOnly , rows are compared against the saved snapshot in the incremental-state store before dataset delivery, so you are billed only for the rows actually emitted.

**Why are `emails` and `person` empty?**

Public pages on www.ipros.com do not publish individual staff emails or contact names; check leadAbsences and RUN_SUMMARY for structured absence notes.

**Can I download gated PDF catalogs or submit inquiries?**

No. Catalog metadata and inquiryUrl links are extracted when public, without logging in or submitting forms.

## Related b2b & suppliers sources

- [Europages Companies | European Suppliers & Categories](europages-com.md)
- [Faire Wholesale Products | Brands, Wholesale Prices & MOQs](faire-com.md)
- [Global Sources Supplier Products | Company & Country](globalsources-com.md)
- [IndiaMART Supplier Listings | Prices, Companies & Cities](indiamart-com.md)
- [Kompass B2B Company Directory | Activities & Company Types](kompass-com.md)
- [MonotaRO Catalog Products | Yen Prices, Brands & Specs](monotaro-com.md)
- [Thomasnet US Supplier Profiles | Sales, Staff & Headings](thomasnet-com.md)
- [Xometry Capability Pages | Processes, Materials & Cases](xometry-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
