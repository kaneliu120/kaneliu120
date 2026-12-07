# Global Sources Supplier Products | Company & Country

**Global Sources 供应商商品｜公司与国家**

B2B & suppliers / B2B 与供应商 · Source: globalsources.com · Full web page: [https://kaneliu120.github.io/datasets/globalsources-com/](https://kaneliu120.github.io/datasets/globalsources-com/)

A spreadsheet of export suppliers and factories from the public Global Sources directory, with one product and its supplier per row for the product or industry you name.

| | |
|---|---|
| Coverage | Global Sources wholesale products, suppliers, trade-show exhibitors and pricing, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Product search (keywords) (`product_search`), Supplier search (keywords or supplier country) (`supplier_search`), Supplier product catalog (`supplier_products`), Category page (`category`), Product pages (`product`), Supplier profiles (`supplier`), Exhibitor directory (`exhibitors`), New and hot products (`new_products`), Category taxonomy tree (`categories`), Keyword discovery (`keywords`) |
| Row contract | 1 row = 1 entity. Each row is one public Global Sources product with its supplier’s company details. |
| Output fields | 138 documented; free sample has 127 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/globalsources-suppliers) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/globalsources-suppliers?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/globalsources-suppliers) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/globalsources-suppliers.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/globalsources-com/openapi.json) |
| Apify Store | [Apify Actor globalsources-scraper](https://apify.com/lentic_clockss/globalsources-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/globalsources-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/global-sources-b2b-products-and-suppliers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/globalsources-b2b) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-globalsources-com.opendata.best/s/globalsources-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source globalsources-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/globalsources-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/globalsources-suppliers.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/globalsources-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/globalsources-com/](https://kaneliu120.github.io/datasets/globalsources-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/globalsources-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/globalsources-b2b` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/globalsources-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per product and supplier, read from public Global Sources directory and supplier pages.

You can compare product descriptions, photos and links, with public prices, minimum order quantities and product specifications. You can compare company names, countries and reference numbers, with business types, company size and export markets. You can compare supplier verification badges, public certifications and trade show details if published. You get public company contacts and websites; fax numbers and named product contacts can be empty.

Coverage is public Global Sources listings, mostly suppliers in Asia, Greater China and other export hubs.

### What the file contains

- **Products and prices.** You can compare product descriptions, photos and links, with public prices, minimum order quantities and product specifications.
- **Companies and experience.** You can compare company names, countries and reference numbers, with business types, company size and export markets.
- **Qualifications and trade shows.** You can compare supplier verification badges, public certifications and trade show details if published.
- **Public business contacts.** You get public company contacts and websites; fax numbers and named product contacts can be empty.

### What does Global Sources Scraper do?

Global Sources Scraper collects public product, supplier, category and keyword information from `globalsources.com` and its manufacturer subdomains across global and regional B2B markets; unofficial and not affiliated with Global Sources.

- **Product search (`product_search`):** enter `query` or `searchQueries` for product rows, with optional country and B2B filters.
- **Supplier search (`supplier_search`):** enter `query`, `searchQueries` or `supplierCountry` (`CN`, `China-Guangdong`, `HK`, `VN`, `IN`, `KR`, `SEA`, `OVERSEAS`) for supplier directory rows.
- **Supplier products (`supplier_products`):** enter `supplierIds`, `supplierUrls` or `homepageId` to list a supplier's catalog products.
- **Category (`category`):** enter `categoryUrl`, `categoryId` or `categoryIds` (numeric ID or category name) for category products.
- **Product (`product`):** enter `productUrls`, `productIds` or product links in `detailUrls`.
- **Supplier (`supplier`):** enter `supplierUrls`, supplier links in `detailUrls`, or `supplierShortName` with `homepageId`.
- **Exhibitors (`exhibitors`):** enter `exhibitorRegion` for trade-show directory supplier rows.
- **New products (`new_products`):** collect new arrivals (or `hotOnly: true` for hot products).
- **Categories (`categories`):** export the Global Sources B2B category tree (`rowType: "category"`).
- **Keywords (`keywords`):** discover autocomplete and trending keywords (`rowType: "keyword"`).

Each row represents one product, supplier, category or keyword. `enrichDetails` defaults to `true` and adds details to existing rows, not separately billed contact rows; supplier mode requests profile and contact info even when `false`.

### What data can you extract from Global Sources?

Fields depend on what the source publishes. Product, supplier, category and keyword rows use distinct identifiers; `homepageId` is not interchangeable with `supplierId`.

#### Product rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity represented by the row. | `product` |
| `id` | Stable row identifier. | `1226081829` |
| `productId` | Product number. | `1226081829` |
| `title` | Product title. | `Hydraulic cylinder` |
| `url` | Product page URL. | `https://www.globalsources.com/Hydraulic-cylinder/Single-Acting-Hydraulic-cylinders-1226081829p.htm` |
| `supplierName` | Supplier name when listed. | `Example Manufacturing Ltd` |
| `supplierShortName` | Supplier's short name. | `easy-buy` |
| `priceText` | Displayed price with unit. | `US$ 35-60 / Piece` |
| `priceLow` | Lower price bound as text. | `35` |
| `priceHigh` | Upper price bound as text. | `60` |
| `priceCurrency` | Currency code when available. | `USD` |
| `minOrderQuantity` | Minimum order quantity. | `100 Pieces` |
| `imageUrls` | Product image URLs (not downloads). | `[]` |
| `description` | Product description. | `Single-acting hydraulic cylinder` |
| `category` | Category path. | `Industrial Supplies` |
| `modelNumber` | Model reference. | `MODEL-EXAMPLE` |
| `searchQuery` | Search keyword. | `hydraulic cylinder` |
| `changeType` | Incremental diff label (`new`, `changed`, `unchanged`, `expired`). | `new` |

#### Supplier and exhibitor rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Supplier or exhibitor row type. | `supplier` |
| `id` | Stable supplier row identifier. | `6008855290824` |
| `name` | Company name. | `Example Manufacturing Ltd` |
| `homepageId` | Supplier homepage number. | `6008855290824` |
| `supplierId` | Separate supplier identifier. | `2008855290824` |
| `url` | Supplier or directory URL. | `https://easy-buy.manufacturer.globalsources.com/homepage_6008855290824.htm` |
| `supplierCountry` | Supplier country or province label. | `Vietnam` |
| `booth` | Exhibitor booth, when published. | `1A01` |
| `hall` | Exhibition hall, when published. | `Hall 1` |
| `contractCode` | Exhibitor contract code. | `C123` |
| `memberSince` | Year the supplier became a member. | `2012` |
| `o2oFlag` | Online-to-offline programme flag. | `true` |
| `mainProducts` | Supplier's main product keywords. | `["Hydraulic cylinders"]` |
| `phones` | Public phone entries. | `[{"value":"+1 555 0100","type":"landline"}]` |
| `emails` | Public email entries. | `[{"value":"name@example.com","type":"work"}]` |
| `address` | Published address components. | `{"country":"China"}` |
| `person` | Published contact name and role. | `{"name":"Jane Doe","role":"Manager"}` |
| `web.website` | Supplier's own website. | `https://example.com` |
| `leadReveal` | Contact availability (`visible`, `gated`, `absent` or `null`). | `visible` |
| `leadAbsences` | Reasons for missing contact fields when established. | `{"emails":"not_verified (no email address read for this supplier)"}` |

#### Category and keyword rows

`categories` mode outputs rows with `rowType: "category"`, `categoryId`, `title`, `url`, `level`, `parentId` and `categoryGroup`. `keywords` mode outputs rows with `rowType: "keyword"`, `keyword`, `url` and `seedQuery`.

Product rows can also include supplier contact fields after enrichment. Attribute and contact lists are capped at 50 values; a corresponding total count is retained when present.

### How to scrape Global Sources

1. Open Global Sources Scraper in Apify Console.
2. Fill one target field and leave `mode` on `auto`, or pick an explicit mode such as `supplier_search`, `categories` or `new_products`.
3. Set `maxResults` to 3 for a small first run.
4. Click **Start** and wait for completion.
5. Download your dataset rows or read them through the API.

Empty input `{}` starts a product search for `stainless steel pipe` with a maximum of 3 rows (a billed example, not free). Filling one target field selects the mode automatically.

#### Search, catalog and discovery modes

Use `query` or `searchQueries` in `product_search`, optionally combined with `supplierCountry` (`CN`, `China-Guangdong`, `HK`, `VN`, `SEA`, `OVERSEAS`), `fobPriceMin`, `fobPriceMax`, `leadTime`, `businessTypes`, `vbTypes`, `services`, `fobPorts`, `tradeShowOnly` or `o2oOnly`. Choose `supplier_search` to discover manufacturers by keyword or country, `supplier_products` to list a supplier's catalog, `new_products` (with optional `hotOnly: true`) for new or hot feeds, `categories` for the taxonomy tree, and `keywords` for search suggestions.

#### Detail and directory modes

Supply `categoryUrl`, `categoryId` or `categoryIds` in `category` mode, product links or IDs in `product` mode, supplier homepage links (or `supplierShortName` + `homepageId`) in `supplier` mode, or `exhibitorRegion` (such as `HK`) in `exhibitors` mode.

### What you can do with it

- Group products by supplier reference number to count products per company.
- Filter by country to compare suppliers in the same region.
- Compare minimum order quantities for similar products.

### Why use this Global Sources scraper?

- **Pay per delivered row.** Product, supplier, category and keyword rows share the same row price.
- **Filter by country and province.** Target suppliers in Vietnam, India, Hong Kong SAR, Taiwan, South Korea or 20 Mainland China provinces.
- **Track catalog changes.** Enable `incrementalMode` so scheduled runs emit and charge only new or changed rows.
- **Keep partial output.** A run that reaches its timeout delivers collected rows and provides a continuation cursor.
- **Avoid setup.** No proxies or Global Sources account required.

## 中文说明

每条是一件 Global Sources 公开商品及其供应商的公司详情。填写“要采购的产品”，例如 bluetooth headphones，即可比较商品和提供这些商品的公司。

你会得到一份文件，每条对应一件商品及其供应商，内容来自 Global Sources 公开名录和供应商页面。

你可以比较商品描述、照片和链接，以及公开价格、最低起订量和商品规格。还可比较公司名称、国家和编号，以及业务类型、公司规模和出口市场。供应商认证徽章、公开资质和展会详情在发布时可供比较。文件提供公开的公司联系方式和网站；传真号码和具名商品联系人可能为空。

覆盖 Global Sources 公开信息，供应商主要在亚洲、大中华区和其他出口集散地。

- **商品与价格**：你可以比较商品描述、照片和链接，以及公开价格、最低起订量和商品规格。
- **公司与经营情况**：你可以比较公司名称、国家和编号，以及业务类型、公司规模和出口市场。
- **资质与展会**：你可以比较公开发布的供应商认证徽章、公开资质和展会详情。
- **公开商家联系方式**：你会得到公开的公司联系方式和网站；传真号码和具名商品联系人可能为空。

**用法**

- 按供应商编号给商品分组，统计每家公司的商品数。
- 按国家筛选，比较同一地区的供应商。
- 比较相似商品的最低起订量。

**限制**

- 覆盖公开名录中的信息，供应商主要在亚洲、大中华区和其他出口集散地。
- 不含买家后台账户、展会胸卡扫描、样品订单和验厂。
- 表单没有国家、认证制造商或展会筛选；每个订单可选不超过 100,000 的任意整数条。

## Input parameters

All 42 parameters of the Apify Actor `lentic_clockss/globalsources-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `product_search`, `supplier_search`, `supplier_products`, `category`, `product`, `supplier`, `exhibitors`, `new_products`, `categories`, `keywords` | Leave on auto to select a mode from your target fields. Choose an explicit mode when running supplier search, supplier catalogs, new products, category trees or keyword discovery. |
| `query` | Query | string | — | One keyword, such as stainless steel pipe. A non-empty searchQueries list replaces this value. |
| `searchQueries` | Search queries | array | — | One or more keywords, each with its own maxResults row allowance. This list replaces query when filled. |
| `supplierUrls` | Supplier URLs | array | — | Supplier homepage links, e.g. https://easy-buy.manufacturer.globalsources.com/homepage_6008855290824.htm. |
| `supplierIds` | Supplier IDs | array | — | Supplier or homepage identifiers for supplier_products catalog collection. |
| `productUrls` | Product URLs | array | — | Global Sources product page URLs, such as links ending in p.htm. |
| `detailUrls` | Detail URLs | array | — | Global Sources product or supplier links. With mode set to auto, a list containing only supplier homepage links selects supplier mode; product links select product mode. |
| `productIds` | Product IDs | array | — | Product numbers, when you do not have the product link. |
| `categoryUrl` | Category URL | string | — | A Global Sources category URL or relative category path, such as /category/1-industrial-supplies-for-sale-price_48659/. |
| `categoryId` | Category ID or name | string | — | Numeric category ID or category label when you do not provide categoryUrl. |
| `categoryIds` | Category IDs | array | — | List of category IDs or labels for category, new_products or categories modes. |
| `supplierShortName` | Supplier short name | string | — | Supplier subdomain, such as easy-buy. Fill this together with homepageId when you do not provide supplierUrls or detailUrls. |
| `homepageId` | Homepage ID | string | — | Digits from the supplier homepage URL, such as 6008855290824. Pair with supplierShortName when you do not provide a supplier URL. |
| `exhibitorRegion` | Exhibitor region | string | — | Trade-show exhibitor directory region code, such as HK. Available suppliers depend on the directory. |
| `maxResults` | Max results per input | integer | default `70`; 1–200 | Maximum rows for each input target. Default 70; larger values are collected in parts of at most 70 when continuation is supported. All row types share this per-input allowance. The whole run stops at your maximum total charge; the free Apify plan is capped at 200 rows per run and 10 runs. |
| `maxPages` | Max pages | integer | default `5`; 1–50 | Maximum listing pages to request, from 1 to 50. Fewer pages may be needed to reach maxResults. |
| `page` | Start page | integer | default `1`; 1–100 | Starting listing page, from 1 to 100. Use 1 to begin at the first page. |
| `enrichDetails` | Add product and supplier details | boolean | default `true` | Add available details and public contacts to product, category and exhibitor rows; listing enrichment can be limited. Enabled by default, while supplier mode requests profile and contact information regardless of this setting. |
| `market` | Market or region | string | — | Target buyer or sourcing market code, such as GLOBAL, CN, HK, VN, SEA, US or EU. |
| `supplierCountry` | Supplier country or province | string | — | Filter by supplier country, region or Mainland China province, such as CN, China-Guangdong, HK, TW, VN, IN, KR, US, SEA or OVERSEAS. Comma-separated values are supported. |
| `supplierLevel` | Supplier star rating | string | — | Minimum supplier rating tier (for example 4 or 5). |
| `yearInBusiness` | Years in business | string | — | Supplier years in business filter (for example 5 or 10). |
| `businessTypes` | Business types | array | — | Optional business type filters, such as Manufacturer or Exporter. |
| `vbTypes` | Verified business types | array | — | Optional verified business badges, such as Verified Manufacturer. |
| `services` | OEM and customization services | array | — | Optional supplier service filters, such as OEM Service or Minor Customization. |
| `fobPorts` | FOB ports | array | — | Optional FOB shipping port names, such as Shenzhen, Ningbo or Hong Kong. |
| `fobPriceMin` | Minimum FOB price (USD) | string | — | Optional lower FOB price bound in USD, such as 1.5. |
| `fobPriceMax` | Maximum FOB price (USD) | string | — | Optional upper FOB price bound in USD, such as 50. |
| `leadTime` | Max lead time (days) | integer | 1–365 | Optional maximum production lead time in days, from 1 to 365. |
| `tradeShowOnly` | Trade-show suppliers only | boolean | default `false` | Limit search results to trade-show exhibitors when supported. |
| `o2oOnly` | Online-to-offline suppliers only | boolean | default `false` | Limit search results to suppliers participating in the online-to-offline programme. |
| `productAttributes` | Product attribute filters | array | — | Up to three product attribute filter tokens. |
| `hotOnly` | Hot products feed | boolean | default `false` | In new_products mode, switch from new arrivals to hot-selling products. |
| `incrementalMode` | Incremental monitoring mode | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Compare rows against the previous run stored in the named state store so repeated runs emit and bill only new or changed items. |
| `stateKey` | Incremental state key | string | — | Optional custom key for incremental state persistence. Leave empty to derive a stable key from the mode and target inputs. |
| `emitUnchanged` | Include unchanged rows | boolean | default `false` | Also emit rows whose tracked values have not changed, marked with changeType set to unchanged. |
| `emitExpired` | Include expired rows | boolean | default `false` | Emit previously tracked items missing from the current run with changeType set to expired. |
| `lang` | Language | string | default `"enus"` | Global Sources language setting: enus (English), zhcn (Simplified Chinese), eses (Spanish), ar (Arabic), ja (Japanese) or ru (Russian). |
| `surface` | Site version | string | default `"www"`; one of `www`, `mobile` | Choose www for the desktop site or mobile for the mobile site. Use www unless you specifically need the mobile version. |
| `fields` | Output fields | array | — | Optional list of output field names to keep. Leave empty to retain all available fields. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "usb hub",
  "supplierCountry": "VN",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "supplier_search",
  "query": "power bank",
  "supplierCountry": "China-Guangdong",
  "maxResults": 3
}
```

**Example input**

```json
{
  "query": "hydraulic cylinder",
  "incrementalMode": "emitChanged",
  "stateKey": "hydraulic-cylinder-watch",
  "maxResults": 20
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Entity represented by the row: product, supplier (exhibitors use supplier), category or keyword. |
| `id` | string |  | Stable row identifier. |
| `type` | string \| null |  | Source record type label. |
| `lang` | string \| null |  | Site language setting used for the row, such as enus. |
| `surface` | string \| null |  | Site surface used for collection: www or mobile. |
| `productId` | string \| null |  | Global Sources product number. |
| `title` | string \| null |  | Product title. |
| `name` | string \| null |  | Company name for supplier rows. |
| `url` | string \| null |  | Product page, supplier homepage or directory URL. |
| `supplierName` | string \| null |  | Supplier company name when listed. |
| `supplierUrl` | string \| null |  | Supplier homepage URL on Global Sources. |
| `supplierShortName` | string \| null |  | Supplier's short name (homepage subdomain). |
| `homepageId` | string \| null |  | Supplier homepage number; not interchangeable with supplierId. |
| `priceText` | string \| null |  | Displayed price text, including unit when present. |
| `image` | string \| null |  | Primary image URL. |
| `source` | string \| null |  | Source domain the row was collected from. |
| `scrapedAt` | string \| null |  | ISO 8601 timestamp when the row was collected. |
| `phone` | string \| null |  | First public phone number when available. |
| `email` | string \| null |  | First public email address when available. |
| `website` | string \| null |  | Supplier's own site, or null. Never a globalsources.com page. |
| `phones` | array \| null |  | Public phone entries (capped at 50). |
| `emails` | array \| null |  | Public email entries (capped at 50). |
| `address` | object \| null |  | Published address components. |
| `geo` | object \| null |  | Geographic coordinates when published. |
| `person` | object \| null |  | Published contact person name and role. |
| `org` | object \| null |  | Organization name and identifier. |
| `web` | object \| null |  | Supplier website and social links. |
| `leadSource` | string \| null |  | Where the contact details were read from. |
| `leadReveal` | string \| null |  | Contact availability: visible, gated, absent or null. |
| `leadAbsences` | object \| null |  | Reasons for missing contact fields when established. |
| `companyProfileUrl` | string \| null |  | Company profile page URL when available. |
| `companyName` | string \| null |  | Company name. |
| `enriched` | boolean \| null |  | Whether the row was enriched with additional details. |
| `enrichedProfile` | boolean \| null |  | Whether the supplier profile details were added to the row. |
| `city` | string \| null |  | City of the supplier or exhibitor. |
| `country` | string \| null |  | English country name, e.g. China. |
| `description` | string \| null |  | Product or company description. |
| `fax` | string \| null |  | Public fax number when available. |
| `mainProducts` | array \| string \| null |  | Main product keywords or entries published by the supplier. |
| `supplierId` | string \| null |  | Separate supplier identifier; not the homepage number. |
| `addressText` | string \| null |  | Address as a single text line. |
| `price` | string \| null |  | Displayed price text, such as US$ 35-60 / Piece. |
| `priceLow` | string \| null |  | Lower price bound as text, without the currency or unit. |
| `priceHigh` | string \| null |  | Upper price bound as text, without the currency or unit. |
| `priceCurrency` | string \| null |  | Currency code when available, such as USD. |
| `priceUnit` | string \| null |  | Unit the displayed price applies to, such as Piece or Set. |
| `category` | string \| null |  | Breadcrumb category path, e.g. 'Fashion Accessories & Footwear > Bags & Luggage > ABS luggage sets' |
| `breadcrumb` | string \| null |  | Same as category; alias kept for compatibility |
| `brand` | string \| null |  | Product brand when published by the source. |
| `manufacturer` | string \| null |  | Manufacturer name when published |
| `wechat` | string \| null |  | Public supplier WeChat ID when available; otherwise empty. |
| `whatsapp` | string \| null |  | Public supplier WhatsApp contact when available; otherwise empty. |
| `telegram` | string \| null |  | Public supplier Telegram handle when available; otherwise empty. |
| `skype` | string \| null |  | Public supplier Skype ID when available; otherwise empty. |
| `facebook` | string \| null |  | Supplier Facebook URL/handle |
| `linkedin` | string \| null |  | Supplier LinkedIn URL/handle |
| `instagram` | string \| null |  | Supplier Instagram handle |
| `twitter` | string \| null |  | Supplier Twitter/X handle |
| `youtube` | string \| null |  | Supplier YouTube channel |
| `tiktok` | string \| null |  | Supplier TikTok handle |
| `mode` | string \| null |  | Input mode that produced this row. |
| `market` | string \| null |  | Language or market label associated with the row, such as enus. |
| `searchQuery` | string \| null |  | Search query the row was collected under (product_search only) |
| `searchType` | string \| null |  | Type of search associated with the row. |
| `inputType` | string \| null |  | Target field associated with the row, such as query, categoryUrl or exhibitorRegion. |
| `minOrderQuantity` | string \| number \| integer \| null |  | Published minimum order quantity. |
| `minOrderUnit` | string \| null |  | Unit of the minimum order quantity, such as Pieces. |
| `fobPriceMin` | string \| number \| null |  | Lower FOB price bound as published. |
| `productFOBMin` | string \| number \| null |  | Alias of fobPriceMin. |
| `fobPriceMax` | string \| number \| null |  | Upper FOB price bound as published. |
| `productFOBMax` | string \| number \| null |  | Alias of fobPriceMax. |
| `fobPriceShowType` | string \| integer \| null |  | How the FOB price is displayed, such as range or single price. |
| `modelNumber` | string \| null |  | Published model reference. |
| `fobPort` | string \| null |  | FOB port named by the supplier. |
| `leadTime` | string \| integer \| null |  | Published lead time. |
| `paymentMethod` | string \| array \| null |  | Accepted payment methods when published. |
| `categoryId` | string \| integer \| null |  | Numeric category identifier. |
| `imageUrls` | array \| null |  | Product image URLs, not image downloads (capped at 50). |
| `primaryImageUrl` | string \| null |  | Main product image URL. |
| `firstOnlineDate` | string \| integer \| null |  | Date the product first appeared online, when published. |
| `newProductFlag` | boolean \| null |  | Whether the source marks the product as new. |
| `exportMarket` | string \| array \| null |  | Export markets listed by the supplier. |
| `brandName` | string \| null |  | Brand name when published. |
| `countryOrigin` | string \| null |  | Country of origin when published. |
| `sampleOrdersAcceptedFlag` | boolean \| null |  | Whether the supplier accepts sample orders. |
| `dataTier` | string \| null |  | Detail level of the row, such as list-only or enriched. |
| `supplierLevel` | string \| integer \| null |  | Supplier membership or verification level. |
| `employeeCount` | string \| integer \| null |  | Employee count range published by the supplier. |
| `yearInBusiness` | string \| integer \| null |  | Years in business or founding year, as published. |
| `verifiedBusinessType` | string \| array \| null |  | Verified business type, such as manufacturer or trading company. |
| `registerNumber` | string \| null |  | Company registration number when published. |
| `registerCompanyName` | string \| null |  | Registered company name when published. |
| `registerAddress` | string \| null |  | Registered company address when published. |
| `homePageUrl` | string \| null |  | Supplier homepage URL on Global Sources. |
| `otherHomepageUrl` | string \| null |  | Additional homepage URL published by the supplier. |
| `logoUrl` | string \| null |  | Supplier logo image URL. |
| `tradeShows` | array \| string \| null |  | Trade shows the supplier participates in. |
| `exhibitorIconFlag` | boolean \| null |  | Whether the supplier shows an exhibitor icon. |
| `hasMobileNumber` | boolean \| null |  | Whether the supplier has a mobile number shown only after login. |
| `booth` | string \| null |  | Exhibitor booth, when published. |
| `boothNum` | string \| array \| null |  | Booth number, when published. |
| `hall` | string \| null |  | Exhibition hall name, when published. |
| `hallId` | string \| integer \| null |  | Exhibition hall identifier. |
| `exhibitorRegion` | string \| null |  | Exhibitor directory region code, such as HK. |
| `o2oFlag` | boolean \| null |  | Whether the exhibitor takes part in the online-to-offline programme. |
| `vmFlag` | boolean \| null |  | Whether the exhibitor has the virtual meeting flag. |
| `vsFlag` | boolean \| null |  | Whether the exhibitor has the virtual show flag. |
| `contractCode` | string \| null |  | Exhibitor contract code. |
| `contractGroupCode` | string \| null |  | Exhibitor contract group code. |
| `memberTypeNum` | string \| integer \| null |  | Numeric membership type. |
| `memberSince` | string \| integer \| null |  | Year or date the supplier became a member. |
| `maxContractLevel` | string \| integer \| null |  | Highest contract level held by the supplier. |
| `supplierType` | string \| null |  | Supplier type label. |
| `websiteName` | string \| null |  | Supplier website name. |
| `contactName` | string \| null |  | Contact person name; flat alias of person.name. |
| `contactRole` | string \| null |  | Contact person role; flat alias of person.role. |
| `contactDepartment` | string \| null |  | Contact person department when published. |
| `websiteDomain` | string \| null |  | Domain of the supplier website. |
| `addressCountry` | string \| null |  | Country; flat alias of address.country. |
| `addressRegion` | string \| null |  | Region or state; flat alias of address.region. |
| `addressPostalCode` | string \| null |  | Postal code; flat alias of address.postalCode. |
| `latitude` | number \| null |  | Latitude; flat alias of geo.lat. |
| `longitude` | number \| null |  | Longitude; flat alias of geo.lng. |
| `categoryGroup` | string \| null |  | Top-level category group name for category taxonomy rows. |
| `level` | integer \| null |  | Hierarchy depth for category taxonomy rows. |
| `parentId` | string \| null |  | Parent category identifier when published. |
| `leafFlag` | boolean \| null |  | Whether the category node is a leaf category. |
| `keyword` | string \| null |  | Suggested or trending search keyword in keywords mode. |
| `seedQuery` | string \| null |  | Seed keyword used to discover related search suggestions. |
| `supplierCountry` | string \| null |  | Supplier country or province label reported by directory cards. |
| `supplierLocation` | string \| null |  | Supplier region or location text from supplier search. |
| `supplierRank` | string \| integer \| null |  | Supplier ranking or star badge reported in search cards. |
| `oemServices` | string \| boolean \| null |  | Published OEM or customization service indicator. |
| `paymentTerms` | string \| array \| null |  | Accepted payment terms published on supplier search cards. |
| `smallOrderAccept` | string \| boolean \| null |  | Whether the supplier accepts small orders. |
| `totalAnnualSales` | string \| number \| integer \| null |  | Published annual sales volume range. |
| `changeType` | string \| null |  | Incremental diff status when incrementalMode is enabled: new, changed, unchanged or expired. |
| `previousValue` | object \| null |  | Previously tracked field values when changeType is changed or expired. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/globalsources-suppliers.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `orgId` | 2008853941493 | 2008856556546 | 2008853084617 |
| `leadTime` | 0 | 0 | 0 |
| `categoryId` | 28786 | 28773 | 26543 |
| `tradeShow` | Exhibited at 3 GS shows | Exhibited at 2 GS shows | Exhibited at 4 GS shows |
| `firstOnlineDate` | Tue Nov 17 16:48:02 HKT 2026 | Mon Jun 22 09:16:02 HKT 2026 | Tue Sep 22 10:05:01 HKT 2026 |
| `maxContractLevel` | 5 | 6 | 5 |
| `businessType` | ["Online Seller","Exporter","Importer","Manufacturer"] | ["Trading Company","Exporter","Manufacturer"] | ["Exporter","Manufacturer"] |
| `fobPort` |  |  |  |
| `modelNumber` | JMK-CB02-#8525 | NK-230710-2 | PCBA-PDS-013 |
| `categoryIds` | [] | [] | [] |
| `productAttr` | [] | [] | [] |
| `productCerts` | [] | [] | [] |
| `videoFlag` | false | false | false |
| `videoPath` |  |  |  |
| `exhibition` |  |  |  |
| `tradeShowInfo` |  |  |  |
| `tradeShowBooth` |  |  |  |
| `meetShowCode` |  |  |  |
| `pastTradeShowCount` | 0 | 0 | 0 |
| `adFlag` | false | false | false |
| `primaryAdFlag` | false | false | false |
| `newProductFlag` | true | false | false |
| `directOrderFlag` | false | false | false |
| `o2oFlag` | false | false | false |
| `supplierNum` | 0 | 0 | 0 |
| `type` | product | product | product |
| `title` | LED Cabinet Lights | Hot sale cartoon fairy string LED lights Christmas LED curtain lights for outdo… | Customization LED light controller board, circuit board for led par light,led r… |
| `name` | LED Cabinet Lights | Hot sale cartoon fairy string LED lights Christmas LED curtain lights for outdo… | Customization LED light controller board, circuit board for led par light,led r… |
| `url` | https://www.globalsources.com/product/item-1240104835p.htm?lang=enus | https://www.globalsources.com/product/item-1201909314p.htm?lang=enus | https://www.globalsources.com/product/item-1164730462p.htm?lang=enus |
| `productId` | 1240104835 | 1201909314 | 1164730462 |
| `image` | https://p.globalsources.com/IMAGES/PDT/B1240104835/LED-Cabinet-Lights.png?ver=6… | https://p.globalsources.com/IMAGES/PDT/B1201909314/Hot-Sale-Cartoon-Fairy-Strin… | https://p.globalsources.com/IMAGES/PDT/B1164730462/circuit-board-for-led-light.… |
| `price` | 4.0 | 4.5-6.3 | 1.0 |
| `priceText` | 4.0 | 4.5-6.3 | 1.0 |
| `priceUnit` | US $ | US $ | US $ |
| `moqText` | 50 Pieces | 1000 Pieces | 3000 Pieces |
| `minOrderQuantity` | 50 Pieces | 1000 Pieces | 3000 Pieces |
| `companyName` | Shenzhen JMK Technology Co., Ltd. | Jinjiang Naike EcoTechnology Co.,ltd | Syhogy (Xiamen) Tech Co., Ltd |
| `supplierName` | Shenzhen JMK Technology Co., Ltd. | Jinjiang Naike EcoTechnology Co.,ltd | Syhogy (Xiamen) Tech Co., Ltd |
| `supplierUrl` | https://shjmk.manufacturer.globalsources.com/homepage_6008853941493.htm | https://naikeeco.manufacturer.globalsources.com/homepage_6008856556546.htm | https://syhogy.manufacturer.globalsources.com/homepage_6008853084617.htm |
| `supplierShortName` | shjmk | naikeeco | syhogy |
| `homepageId` | 6008853941493 | 6008856556546 | 6008853084617 |
| `lang` | enus | enus | enus |
| `pageUrl` | https://www.globalsources.com/api/agg-search/DESKTOP/v3/product/search/seo | https://www.globalsources.com/api/agg-search/DESKTOP/v3/product/search/seo | https://www.globalsources.com/api/agg-search/DESKTOP/v3/product/search/seo |
| `source` | api_list | api_list | api_list |
| `priceLow` | 4.0 | 4.5 | 1.0 |
| `priceHigh` | 4.0 | 6.3 | 1.0 |
| `priceCurrency` | USD | USD | USD |
| `imageUrls` | ["https://p.globalsources.com/IMAGES/PDT/B1240104835/LED-Cabinet-Lights.png?ver… | ["https://p.globalsources.com/IMAGES/PDT/B1201909314/Hot-Sale-Cartoon-Fairy-Str… | ["https://p.globalsources.com/IMAGES/PDT/B1164730462/circuit-board-for-led-ligh… |
| `imageCdn` | ["https://p.globalsources.com/IMAGES/PDT/B1240104835/LED-Cabinet-Lights.png?ver… | ["https://p.globalsources.com/IMAGES/PDT/B1201909314/Hot-Sale-Cartoon-Fairy-Str… | ["https://p.globalsources.com/IMAGES/PDT/B1164730462/circuit-board-for-led-ligh… |
| `dataTier` | full | full | full |
| `address` | {"street":"3F, No. 01 Factory BD.Xintianxia , Industrial City, Vanke Bantian St… | {"street":"NO.30 Jiahua Road, Anping Industial, District Anhai Town, Jinjiang,,… | {"street":"No.128, Tianan Road, Jimei District","unit":null,"locality":"Xiamen"… |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":"Shenzhen JMK Technology Co., Ltd.","id":"2008853941493"} | {"name":"Jinjiang Naike EcoTechnology Co.,ltd","id":"2008856556546"} | {"name":"Syhogy (Xiamen) Tech Co., Ltd","id":"2008853084617"} |
| `web` | {"website":"JMK-tech.com www.jmksmart.com","socials":[]} | {"website":"www.econaike.com","socials":[]} | {"website":"www.syhogy.com","socials":[]} |
| `leadSource` | entity | entity | entity |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"gated (hasMobileNumber=true)"} | {"phones":"not_verified (no phone number read for this supplier)"} | {} |
| `website` | JMK-tech.com www.jmksmart.com | www.econaike.com | www.syhogy.com |
| `fax` |  |  |  |
| `supplierId` | 2008853941493 | 2008856556546 | 2008853084617 |
| `verifiedSupplierFlag` | true | true | true |
| `memberSince` | 4 | 10 | 5 |
| `yearEstablished` | 2011 | 2001 | 2012 |
| `registerCompanyName` | 深圳市晶迈光电科技有限公司 | 晋江市耐科环保科技有限公司 | 厦门信合达电子有限公司 |
| `registerNum` | 9144030058915444XA | 91350582MA33NYMR4W | 91350211587899384A |
| `registerAddress` | 深圳市龙岗区坂田街道万科城社区新天下工业城01号厂房三层305 | 福建省泉州市晋江市安海镇庄头村北里157号B幢 | 厦门市集美区天安路128号之三5层 |
| `othHomePageAddress` | JMK-tech.com www.jmksmart.com | www.econaike.com | www.syhogy.com |
| `paymentMethod` | TT | TT | TT |
| `minOrderUnit` | Pieces | Pieces | Pieces |
| `exportMarket` | ["Australasia","Central/South America","Eastern Europe","Mid East/Africa","Nort… | ["Asia","Australasia","Central/South America","Eastern Europe","Mid East/Africa… | ["Asia","Australasia","Central/South America","Eastern Europe","Mid East/Africa… |
| `paymentMethodValue` | Telegraphic Transfer (TT,T/T) | Telegraphic Transfer (TT,T/T) | Telegraphic Transfer (TT,T/T) |
| `sampleOrdersAcceptedFlag` | false | false | false |
| `sampleAvailabilityFlag` | true | true | true |
| `supplierHomepageUrl` | https://shjmk.manufacturer.globalsources.com/homepage_6008853941493.htm | https://naikeeco.manufacturer.globalsources.com/homepage_6008856556546.htm | https://syhogy.manufacturer.globalsources.com/homepage_6008853084617.htm |
| `companyProfileUrl` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `images` | ["https://p.globalsources.com/IMAGES/PDT/B1240104835/LED-Cabinet-Lights.png?ver… | ["https://p.globalsources.com/IMAGES/PDT/B1201909314/Hot-Sale-Cartoon-Fairy-Str… | ["https://p.globalsources.com/IMAGES/PDT/B1164730462/circuit-board-for-led-ligh… |
| `priceList` | [{"productId":1240104835,"quantity":50,"seq":0,"fobPrice":4}] | [{"productId":1201909314,"quantity":1000,"seq":0,"fobPrice":6.3},{"productId":1… | [{"productId":1164730462,"quantity":3000,"seq":0,"fobPrice":1}] |
| `certs` | [{"certificateId":1900000978527,"certificateStandard":"ETL","certificateNum":"1… |  |  |
| `attributes` | [{"key":"Control Style","value":"Remote control"},{"key":"Feature","value":"Adj… | [{"key":"Emitting Color","value":"Multiple color"},{"key":"Feature","value":"Di… | [{"key":"Color Temperature","value":"Cool White, Pure White, Warm White"},{"key… |
| `categoryInfo` | {"l1CategoryVo":{"categoryId":22638,"categoryLevel":1,"categoryName":"Smart Liv… | {"l1CategoryVo":{"categoryId":22638,"categoryLevel":1,"categoryName":"Smart Liv… | {"l1CategoryVo":{"categoryId":22638,"categoryLevel":1,"categoryName":"Smart Liv… |
| `shippingAttribute` | 1 | 0 |  |
| `expiredFlag` | false | false | false |
| `unverifiedFlag` | false | false | false |
| `category` | Smart Living Electronics > LED & Energy-efficient Lighting > LED Lighting Fixtu… | Smart Living Electronics > LED & Energy-efficient Lighting > LED Lighting Fixtu… | Smart Living Electronics > LED & Energy-efficient Lighting > LED Lighting Fixtu… |
| `breadcrumb` | Smart Living Electronics > LED & Energy-efficient Lighting > LED Lighting Fixtu… | Smart Living Electronics > LED & Energy-efficient Lighting > LED Lighting Fixtu… | Smart Living Electronics > LED & Energy-efficient Lighting > LED Lighting Fixtu… |
| `supplierType` | ADV | ADV | ADV |
| `productRespPerson` | {"euRegisteredFlag":null,"respPersonList":[]} | {"euRegisteredFlag":null,"respPersonList":[]} | {"euRegisteredFlag":null,"respPersonList":[]} |
| `contactUrl` | https://shjmk.manufacturer.globalsources.com/contact-us_6008853941493.htm | https://naikeeco.manufacturer.globalsources.com/contact-us_6008856556546.htm | https://syhogy.manufacturer.globalsources.com/contact-us_6008853084617.htm |
| `enriched` | true | true | true |
| `website_domain` | jmk-tech.com | econaike.com | syhogy.com |
| `employeesText` | 100 to 149 | 500 to 549 | 150 to 199 |
| `employeeCount` | 100 to 149 | 500 to 549 | 150 to 199 |
| `establishedYear` | 2011 | 2001 | 2012 |
| `businessTypes` | ["Exporter","Importer","Manufacturer","Online Seller"] | ["Exporter","Manufacturer","Trading Company"] | ["Exporter","Manufacturer"] |
| `businessTypeInfos` | [{"value":"Exporter","vendorName":"3ʳᵈ party","verifiedFlag":true},{"value":"Im… | [{"value":"Exporter","vendorName":"Experian","verifiedFlag":true},{"value":"Man… | [{"value":"Exporter","vendorName":"SGS","verifiedFlag":true},{"value":"Manufact… |
| `annualSales` | US$8,000,000 to 8,999,999 | More than US$999,999,999 | US$8,000,000 to 8,999,999 |
| `totalCapitalization` | US$1,000,000 to 1,999,999 | US$1,000,000 to 1,999,999 | US$5,000,000 to 5,999,999 |
| `mainMarkets` | Mid East/Africa,North America,Western Europe,Australasia,Central/South America,… | Australasia,Central/South America,Mid East/Africa,North America,Western Europe | Asia,Australasia,Central/South America,Eastern Europe,Mid East/Africa,North Ame… |
| `exportMarketInfos` | [{"value":"Mid East/Africa","vendorName":"3ʳᵈ party","verifiedFlag":false,"expo… | [{"value":"Australasia","vendorName":"Experian","verifiedFlag":false,"exportCou… | [{"value":"Asia","vendorName":"SGS","verifiedFlag":false,"exportCountries":["Ta… |
| `productCertStandards` | ["EMC","ROHS","ETL","CE"] | ["Test Report","EN71"] | ["CE"] |
| `registerNumber` | 9144030058915444XA | 91350582MA33NYMR4W | 91350211587899384A |
| `video` | {"id":null,"name":"","url":"https://b.globalsources.com/video/5/O8853941493_647… | {"id":null,"name":"","url":"https://b.globalsources.com/video/5/O8856556546_747… | {"id":null,"name":"","url":"https://b.globalsources.com/video/8/O8853084617_611… |
| `country` | China | China | China |
| `productionCapacity` | {"hasBuType":true,"addCooperateFactory":false,"supplierProductionList":[{"id":n… | {"hasBuType":true,"addCooperateFactory":false,"supplierProductionList":[{"id":n… | {"hasBuType":true,"addCooperateFactory":false,"supplierProductionList":[{"id":n… |
| `qualityControl` | {"showControlProcess":true,"supplierQuality":{"id":null,"showTestEquipment":nul… | {"showControlProcess":true,"supplierQuality":{"id":null,"showTestEquipment":nul… | {"showControlProcess":true,"supplierQuality":{"id":null,"showTestEquipment":nul… |
| `rdCapacity` | {"supplierRd":{"id":null,"sid":null,"orgId":null,"showRdProcess":true,"custom1"… | {"supplierRd":{"id":null,"sid":null,"orgId":null,"showRdProcess":true,"custom1"… | {"supplierRd":{"id":null,"sid":null,"orgId":null,"showRdProcess":true,"custom1"… |
| `trTradeCapabilities` | {"supplierTradeVO":{"id":null,"sid":null,"orgId":null,"totalAnnualSales":"US$8,… | {"supplierTradeVO":{"id":null,"sid":null,"orgId":null,"totalAnnualSales":"More … | {"supplierTradeVO":{"id":null,"sid":null,"orgId":null,"totalAnnualSales":"US$8,… |
| `certificationForm` | {"companyCertifications":[],"productCertifications":[{"certificateUrl":"https:/… | {"companyCertifications":[{"certificateUrl":"https://s.globalsources.com/IMAGES… | {"companyCertifications":[],"productCertifications":[{"certificateUrl":"https:/… |
| `comprehensiveBRProfile` | {"creditId":null,"orgId":null,"vendorName":"3ʳᵈ party","address":"Room 301, No.… | {"creditId":null,"orgId":null,"vendorName":"Experian","address":"Building B, No… | {"creditId":null,"orgId":null,"vendorName":"SGS","address":"5th Floor, No.128-3… |
| `supplierCustomDetails` | [{"id":null,"orgId":null,"pageTitle":"CC","type":"","customInfos":[{"title":"em… | [{"id":null,"orgId":null,"pageTitle":"CC","type":"","customInfos":[{"title":"em… | [{"id":null,"orgId":null,"pageTitle":"CC","type":"","customInfos":[{"title":"em… |
| `enrichedProfile` | true | true | true |
| `hasMobileNumber` | true | false | true |
| `quality` | {"missingFields":{"phones":"redacted_by_policy"},"evidence":{"phones":"hasMobil… |  |  |
| `contactApiUrl` | https://www.globalsources.com/api/web/bff/supplier/v1/contact-us/2008853941493 | https://www.globalsources.com/api/web/bff/supplier/v1/contact-us/2008856556546 | https://www.globalsources.com/api/web/bff/supplier/v1/contact-us/2008853084617 |
| `enrichedContact` | true | true | true |
| `regCompanyName` | 深圳市晶迈光电科技有限公司 | 晋江市耐科环保科技有限公司 | 厦门信合达电子有限公司 |
| `regAddress` | 深圳市龙岗区坂田街道万科城社区新天下工业城01号厂房三层305 | 福建省泉州市晋江市安海镇庄头村北里157号B幢 | 厦门市集美区天安路128号之三5层 |
| `email_domain_mismatch` | true | true |  |
| `city` | Shenzhen | Quanzhou | Xiamen |
| `addressText` | 3F, No. 01 Factory BD.Xintianxia , Industrial City, Vanke Bantian St., Longgang… | NO.30 Jiahua Road, Anping Industial, District Anhai Town, Jinjiang,, Quanzhou F… | No.128, Tianan Road, Jimei District |
| `surface` | www | www | www |
| `addressCheck` | {"status":"ok","precision":"city","countryCode":"CN","reference":{"city":"Shenz… | {"status":"ok","precision":"postal","countryCode":"CN","reference":{"postal":{"… | {"status":"ok","precision":"city","countryCode":"CN","reference":{"city":"Xiame… |
| `sampleOrderUnitPrice` |  | 50 |  |
| `sampleOrderMinOrderQuantity` |  | 1 |  |
| `description` |  | Produce: Christmas tree is ringed with Christmas figures Material: ABS + LED Co… | PCBA features: Place of origin : Xiamen, China (Mainland) Layer : Single layer … |
| `majorCustomerNames` |  | ["Disney","Coca-cola","McDonald's","Target","WalMart","Tesco","Boots"] | ["LOWE'S","China Railway","Haier","Philips","Walmart","COSTCO","JOMOO"] |
| `companyCertStandards` |  | ["TCCC"] |  |

Public contact details may be empty; the sample hides personal contact details rather than promising to hide them in delivery.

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
Use the OpenData MCP server to collect Global Sources Supplier Products data. Request: Product to source: led lights. Return up to 20 rows (one row per entity) as a table with these columns: orgId, leadTime, categoryId, tradeShow, firstOnlineDate, maxContractLevel, businessType, fobPort, modelNumber, categoryIds. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Global Sources Supplier Products (127 columns, one row per entity). Group products by supplier reference number to count products per company. Filter by country to compare suppliers in the same region. Compare minimum order quantities for similar products. Use only the values in the file and point out empty columns instead of guessing. Note: Public contact details may be empty; the sample hides personal contact details rather than promising to hide them in delivery.
```

## n8n, Clay and Make

All three run `lentic_clockss/globalsources-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~globalsources-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "usb hub", "supplierCountry": "VN", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/globalsources-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/globalsources-scraper",
  "input": {
    "query": "{{Query}}",
    "supplierCountry": "VN",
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

### How much does it cost to scrape Global Sources?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of memory (at least one); at the default 1024 MB the start fee is $0.005. Platform usage is included.

| Apify plan | Start fee at 1024 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

- `maxResults` applies to each input, defaults to 70 and accepts up to 200; larger allowances are collected in parts of 70 when continuation is available. All row types share the allowance.
- Free Apify plan runs are capped at 200 rows across the run and 10 runs of this Actor (developer-set limits).
- The whole run stops at your **Maximum cost per run** setting, called `maxTotalChargeUsd` in the API.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: 3 keywords delivering 5 rows each produce 15 rows. On the Free plan at 1024 MB, the cost is 15 × $0.003 + $0.005 = **$0.050**.

### Limitations

- Coverage is public directory listings, mostly suppliers in Asia, Greater China and other export hubs.
- Buyer back-office accounts, trade show badge scans, sample orders and factory audits are not included.
- There are no country, verified-maker or trade show filters on the form; one order can request any whole number up to 100,000 rows.

- Source changes, unavailable pages and time limits can reduce delivery; `maxResults` is a ceiling, not a guaranteed total.
- Listing and exhibitor enrichment is bounded; later rows may contain list data only.
- Mobile coverage, non-English coverage (`zhcn`, `eses`, `ar`, `ja`, `ru`), social links and coordinates are not guaranteed.
- Category pages can expose fewer products than keyword searches; `supplier` mode returns company profiles while `supplier_products` enumerates catalog listings.
- Empty contact fields do not imply missing company identity; check `companyName`, `name` or `org.name`.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Global Sources supplier file?**

Each row describes a product and its supplier. You can compare product details, photos, prices and order minimums, alongside company names, countries and business details. Supplier reference numbers help group products from one company. Public contacts, verification badges, certifications and trade show details can appear; fax numbers and named product contacts can be empty. The sample on this page shows the exact column names.

**How do I search Global Sources suppliers for a product?**

Write a product or industry under Product to source, for example Bluetooth audio OEM, home textiles or smart home hardware. The form has no country, verified-maker or trade show filter. You can filter by country and any available verification or trade show details in the spreadsheet.

**Which suppliers does the Global Sources list cover, and what is left out?**

It covers public Global Sources directory listings, mostly suppliers in Asia, Greater China and other export hubs. Public supplier pages can provide phones, emails, fax numbers and named product contacts. Fax numbers and named product contacts can be empty. Buyer back-office accounts, trade show badge scans, sample orders and factory audits are excluded. One order can ask for any whole number of rows up to 100,000.

**Can I get a list of Bluetooth headphone OEM factories from Global Sources?**

Yes. Enter Bluetooth audio OEM or wireless headphones and choose how many rows. Filter by country afterwards if you want one region. Each matching product comes with its company name, supplier reference number and link, so you can count products per company and open the listings that fit.

**How long does it take to receive a Global Sources supplier list?**

The supplier listings are collected after you order, for the product or industry you entered. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. When fewer supplier listings match than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Global Sources?**

This Actor collects public data. Check the site's terms and data-protection law; public availability does not remove those obligations and personal data needs a lawful basis.

**Why did my run end as ABORTED?**

Runs end SUCCEEDED with partial results when the timeout is too short. ABORTED means the run was aborted; use Abort gracefully to keep collected rows and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 200 per input; delivery also depends on available rows, page limits, time and your cost cap. One supplier homepage yields one row; use supplier_products mode for a supplier's catalog.

**Why are some fields empty?**

The supplier may not publish them, they may require login, or enrichment may not finish. leadReveal / leadAbsences distinguish established contact availability from unknown data when possible.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs returned Chinese labels, and the table maps each to its new value. Field Earlier label (JSON-escaped) New value phones "\u672c\u7ad9\u65e0" not_verified (no phone number read for this supplier) phones "\u95f8\u95e8\u9501" gated (hasMobileNumber=true) emails "\u672c\u7ad9\u65e0" not_verified (no email address read for this supplier) address "\u90e8\u5206" partial (city, region or country only; no street read) address "\u672c\u7ad9\u65e0" not_verified (no address read for this supplier) person "\u672c\u7ad9\u65e0" not_verified (no contact person read for this supplier) web "\u672c\u7ad9\u65e0" not_verified (no website or social link read for this supplier)

**Does the Actor return supplier phones and emails?**

It returns public contacts when available, not guaranteed contacts for every supplier. Keep enrichDetails enabled for product and exhibitor requests; supplier mode requests profile and contact info regardless of that switch.

**Do I need to log in or submit an inquiry?**

No. The Actor does not submit inquiries, chat messages, registrations or payments, and does not retrieve private buyer-account information.

## Related b2b & suppliers sources

- [Europages Companies | European Suppliers & Categories](europages-com.md)
- [Faire Wholesale Products | Brands, Wholesale Prices & MOQs](faire-com.md)
- [IndiaMART Supplier Listings | Prices, Companies & Cities](indiamart-com.md)
- [iPROS | Japan B2B products and companies](ipros-com.md)
- [Kompass B2B Company Directory | Activities & Company Types](kompass-com.md)
- [MonotaRO Catalog Products | Yen Prices, Brands & Specs](monotaro-com.md)
- [Thomasnet US Supplier Profiles | Sales, Staff & Headings](thomasnet-com.md)
- [Xometry Capability Pages | Processes, Materials & Cases](xometry-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
