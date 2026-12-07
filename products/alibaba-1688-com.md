# 1688 Global Wholesale Products | Sellers, Prices & Sales

**1688 国际站批发商品｜卖家、价格与销量**

E-commerce / 电商 · Source: 1688.com · Full web page: [https://kaneliu120.github.io/datasets/alibaba-1688-com/](https://kaneliu120.github.io/datasets/alibaba-1688-com/)

A spreadsheet of wholesale offers from 1688 Global search: one public product per row with the seller name and the price and sales text where shown, for your search term.

| | |
|---|---|
| Coverage | 1688 Global wholesale product search, rankings, offer details and supplier profiles in English with USD pricing, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Keyword search (`search`), Global ranking (`ranking`), Product detail (offer IDs or URLs) (`detail`), Supplier (member IDs or shop URLs) (`supplier`), Search facets and category filters (`facets`), Supported markets directory (`markets`) |
| Markets (33) | United States (US - Global default), China Domestic (CN - CNY), United Kingdom (GB), Germany (DE), France (FR), Spain (ES), Italy (IT), Netherlands (NL), Poland (PL), Portugal (PT), Turkey (TR), Russia (RU), Japan (JP), South Korea (KR), Vietnam (VN), Thailand (TH), Indonesia (ID), Malaysia (MY), Philippines (PH), Singapore (SG), Hong Kong (HK), Taiwan (TW), Mexico (MX), Brazil (BR), Chile (CL), Colombia (CO), Australia (AU), Canada (CA), United Arab Emirates (AE), Saudi Arabia (SA), India (IN), South Africa (ZA), United Kingdom (UK alias for GB) |
| Row contract | 1 row = 1 entity. Each row is one public 1688 Global wholesale product offer, with supplier details and prices where shown. |
| Output fields | 168 documented; free sample has 112 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/1688-product-search) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/1688-product-search?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/1688-product-search) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/1688-product-search.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/alibaba-1688-com/openapi.json) |
| Apify Store | [Apify Actor 1688-global-scraper](https://apify.com/lentic_clockss/1688-global-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/alibaba-1688-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/1688-global-wholesale-and-suppliers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/alibaba-1688-wholesale) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-alibaba-1688-com.opendata.best/s/alibaba-1688-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source alibaba-1688-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/alibaba-1688-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/1688-product-search.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/alibaba-1688-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/alibaba-1688-com/](https://kaneliu120.github.io/datasets/alibaba-1688-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/alibaba-1688-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/alibaba-1688-wholesale` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/alibaba-1688-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per wholesale product, read from guest-visible search results on 1688 Global. You can compare products and suppliers for one English search term.

You can identify the product, its seller and its product version using their names and identifying codes. Prices and sales figures keep the wording shown on the product listing, including price ranges and sold counts. Supplier details can include a contact person, phone numbers, emails, fax and address where published on 1688.

### What the file contains

- **Products and pictures.** You get product descriptions, identifying codes for offers and product versions, photo links and product links.
- **Prices and sales.** You get prices and sold counts as shown, with price ranges, currencies and minimum order quantities where published.
- **Supplier background.** You can identify the supplier by name and account details, with shop links, ratings, years in business and badges where shown.
- **Contact details.** You may get the supplier's contact person, phone numbers, emails, fax and address where published.
- **Product choices and feedback.** Where product details are available, you can compare product versions, stock levels, star ratings and review counts.
- **Shipping and offers.** You can see dispatch information, shipping locations and promotions where published, with whether product details were available.

### What does 1688 Global Scraper do?

1688 Global Scraper collects product, supplier, review, facet and market rows from 1688.com across 31 international Global country catalogs (`US` English/USD default) and the domestic China catalog (`market: "CN"`, Chinese/CNY).

- **Search:** enter one phrase in `keyword` or up to 50 phrases in `keywords` (any language or script).
- **Ranking:** choose `mode: "ranking"` and a ranking tab or category.
- **Detail:** provide `offerIds` or product links (`/offer/<id>.html`, `?offerId=<id>`) in `startUrls`.
- **Supplier:** provide `memberIds` or shop links (`https://<shop>.1688.com/page/...`, `?memberId=<id>`, `/winport/<id>.html`) in `startUrls`.
- **Facets & Markets:** choose `mode: "facets"` with a `keyword` to discover filter IDs for `searchTags`, or `mode: "markets"` to list all 32 supported markets, languages and currencies.
- **Enrichment:** `includeDetails` and `includeFullDetail` are on by default (`maxDetailItems: 1`); `includeLeads` follows `includeDetails`. Enrichment adds fields to existing rows, not extra billed rows.

#### Supported markets, languages and currencies

- **32 markets (`market`):** `US` (default), `CN` (domestic China), `GB` (`UK` alias), `DE`, `FR`, `ES`, `IT`, `NL`, `PL`, `PT`, `TR`, `RU`, `JP`, `KR`, `VN`, `TH`, `ID`, `MY`, `PH`, `SG`, `HK`, `TW`, `MX`, `BR`, `CL`, `CO`, `AU`, `CA`, `AE`, `SA`, `IN`, `ZA`.
- **16 languages (`language: "auto"` or explicit):** `en`, `zh`, `zh-TW`, `ja`, `ko`, `vi`, `th`, `id`, `es`, `fr`, `de`, `pt`, `ru`, `ar`, `pl`, `tr`. Set `includeTranslation: true` for localized titles and attributes when a market does not localize natively.
- **20 currencies (`currency: "auto"` or explicit):** `USD`, `CNY`, `GBP`, `EUR`, `JPY`, `KRW`, `VND`, `THB`, `IDR`, `MYR`, `PHP`, `SGD`, `HKD`, `TWD`, `MXN`, `BRL`, `AED`, `SAR`, `PLN`, `TRY`.

### What data can you extract from 1688 Global?

#### Product rows

Search, ranking and detail modes return product rows (`recordType: "product"`). Fields vary by mode and availability.

| Field | Description | Example |
| --- | --- | --- |
| `offerId` | Product identifier | `123456789` |
| `market` | Selected market code | `US` |
| `title` | Product title | `Clear phone case` |
| `detailUrl` | Product page | `https://detail.1688.com/offer/123456789.html` |
| `sellerName` | Supplier name | `Example Supplier` |
| `priceMin` | Lowest captured price in `priceCurrency` | `1.25` |
| `priceCurrency` | Selected search currency (`USD` default; `CNY` for `CN` and direct details) | `USD` |
| `priceInCny` | Separate CNY reference price, if supplied | `9.00` |
| `consignPrice` | Dropship / consignment price when offered | `9.50` |
| `isCrossBorderSupply` | Marked for cross-border supply | `true` |
| `isOnePsale` | Supports single-piece dropshipping | `true` |
| `isToTikTok` | Tagged for TikTok supply | `false` |
| `mainImage` | Main image URL | `https://example.com/product.jpg` |
| `minimumOrderQuantity` | Minimum order quantity (MOQ) | `2` |
| `salesText` | Sales wording as displayed | `Sold 100+` |
| `rank` | Ranking position | `1` |
| `rankingCode` | Ranking tab read | `TRENDING` |
| `monthlySales` | Monthly sales in rankings | `150` |
| `detailPriceCurrency` | Domestic detail price currency | `CNY` |
| `skuSpecs` | SKU variants (`skuId`, `spec`, `price`, `canBookCount`, `saleCount`, `imageUrl`, `weight`) | `[{"skuId":"1","spec":"Black","price":1.25}]` |
| `stock` | Total stock, where shown | `5000` |
| `isOutOfStock` | Out-of-stock flag | `false` |
| `priceTiers` | Quantity price tiers | `[{"minQuantity":2,"price":12.5,"currency":"CNY"}]` |
| `orderCount` | Order count | `320` |
| `badges` | Product or supplier badges | `["Super Factory"]` |
| `certifications` | Product certifications | `["CE","ROHS"]` |
| `supplierYears` | Years traded | `5` |
| `goodRates` | Supplier good-review rate | `98%` |
| `sellerType` | Supplier type | `manufacturer` |
| `isSuperFactory` | Super Factory badge flag | `true` |
| `leafCategoryName` | Leaf category name | `Phone cases` |
| `similarOffers` | Comparable offers (`includeSimilar`) | `[{"offerId":"987654321"}]` |
| `recommendedOffers` | Store recommendations (`includeRecommend`) | `[{"offerId":"987654322"}]` |
| `changeType` | Incremental status (`new`, `changed`, `unchanged`, `expired`) | `changed` |
| `previousValue` | Prior tracked values on `changed` or `expired` rows | `{"priceMin":1.40}` |
| `detailStatus` | Detail enrichment status | `not_requested` |
| `detailMissingGroups` | Unavailable detail groups | `[]` |
| `capturedAt` | Capture timestamp | `2026-10-24T08:00:00Z` |

#### Supplier, review, facet and market rows

- **Supplier rows (`recordType: "supplier"`):** `supplierMemberId`, `org`, `companyProfile`, `phones`, `address`, `geo`, `web`, `supplierOffers` (up to 50 offer IDs) and `leadAbsences`. These fields can also enrich product rows.
- **Review rows (`recordType: "review"`):** added with `includeReviews` (`reviewId`, `offerId`, `rating`, `content`, `reviewDate`), sharing `maxResults` with product rows.
- **Facet rows (`recordType: "facet"`):** returned by `mode: "facets"` (`filterGroup`, `filterId`, `name`) for `searchTags`.
- **Market rows (`recordType: "market"`):** returned by `mode: "markets"` (`marketCode`, `name`, `region`, `language`, `currency`, `catalog`, `nativeTitleLocalized`).

### How to scrape 1688 Global

1. Open 1688 Global Scraper in Apify Console.
2. Fill one target (`keyword`, `keywords`, `offerIds`, `startUrls` or `memberIds`) and optionally choose `market`.
3. Set `maxResults` to `3` for a quick test and click **Start**.
4. Export results as JSON, CSV or Excel, or call the API / Standby endpoint.

Empty input runs a three-row `phone case` example with normal charges. Filling a target selects its mode automatically; explicit `ranking` and `markets` modes need no target.

### What you can do with it

- Sort by supplier name to bring offers from the same seller together.
- Count offers by supplier to see which sellers appear most often.
- Compare displayed price ranges and sold counts for similar products.

### Why use this 1688 Global scraper?

- **32 markets in one Actor.** Cover 31 international Global catalogs plus domestic China (`market: "CN"`) with 20 native currencies and optional translation.
- **Pay per delivered row.** Added detail fields do not create extra row charges, and `diff_only` incremental runs charge only emitted changes.
- **Keep usable partial results.** Runs reaching timeout deliver collected rows as `SUCCEEDED` with `nextCursor` to continue.
- **Keep currencies separate.** CNY detail enrichment never overwrites localized Global search prices.
- **No proxy setup.** Routing across supported countries is managed automatically.

## 中文说明

每条是一件公开的 1688 国际站批发商品，附供应商信息及页面显示的价格。填写“英文商品关键词”和所需条数，还可选择“排序方式”和“供应商类型”。

你会得到一份批发商品文件，每条对应一件商品，内容来自 1688 国际站访客可见的搜索结果。你可以围绕一个英文搜索词比较不同商品和供应商。

你可以通过名称和识别编号辨认每件商品、它的卖家及其商品款式。价格和销量保留商品页面显示的原文，包括价格区间和已售数量。供应商信息可包含其在 1688 上公开发布的联系人、电话号码、邮箱、传真和地址。

- **商品与图片**：你会得到商品描述、商品及款式的识别编号、照片链接和商品链接。
- **价格与销量**：你会得到页面显示的价格和已售数量，以及已公开的价格区间、币种和最低起订量。
- **供应商背景**：你可以通过名称和账户信息辨认供应商，并查看页面显示的店铺链接、评分、经营年限和徽章。
- **联系方式**：供应商已公开时，你可能会得到其联系人、电话号码、邮箱、传真和地址。
- **商品选择与反馈**：有商品详情时，你可以比较商品款式、库存量、星级评分和评价数量。
- **发货与优惠**：你可以查看已公开的发货信息、发货地点和促销活动，以及是否取得商品详情。

**用法**

- 按供应商名称排序，把同一卖家的商品放在一起。
- 统计各供应商的商品数量，看看哪些卖家出现最多。
- 比较相似商品显示的价格区间和已售数量。

**限制**

- 每笔订单覆盖 1688 国际站访客可见页面上的一个英文关键词搜索，最多 100,000 条。
- 许多批发价需要询价，未公开时价格留空，也不能只筛选显示价格或销量的商品。
- 不能按单个商品链接下单，也不能访问卖家非公开页面。
- 不包含阿里旺旺聊天，也不代你购买商品或向卖家发消息。

## Input parameters

All 41 parameters of the Apify Actor `lentic_clockss/1688-global-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `ranking`, `detail`, `supplier`, `facets`, `markets` | Auto selects detail for product URLs or offer IDs, supplier for member IDs or supplier shop URLs, and search for keyword or keywords. Select ranking, facets, or markets explicitly for ranking tabs, dynamic search filter facets, or the supported markets directory. |
| `keyword` | Search keyword | string | — | Enter a search phrase in any language or Unicode script (for example English, Chinese, Japanese, Korean, Spanish, or Arabic). Leaving all target fields empty starts the three-row phone case example, with normal charges. |
| `keywords` | Batch search keywords | array | — | Enter up to 50 search phrases in any language to collect multiple keyword searches in one run. Each keyword has its own maxResults allowance. |
| `offerIds` | Offer IDs | array | — | Enter numeric 1688 product IDs, such as the digits in detail.1688.com/offer/123456789.html. Direct details retain their source language and CNY prices unless translation is enabled. |
| `startUrls` | Product or shop URLs | array | — | Enter 1688 product URLs (/offer/ .html or ?offerId= ) or supplier shop URLs (https:// .1688.com/page/..., ?memberId= , or /winport/ .html). |
| `memberIds` | Supplier member IDs | array | — | Enter supplier member IDs, including b2b- IDs or older alphanumeric login IDs. For supplier shop URLs, paste them in startUrls. |
| `market` | Target market | string | default `"US"`; one of `US`, `CN`, `GB`, `DE`, `FR`, `ES`, `IT`, `NL`, `PL`, `PT`, `TR`, `RU`, `JP`, `KR`, `VN`, `TH`, `ID`, `MY`, `PH`, `SG`, `HK`, `TW`, `MX`, `BR`, `CL` … | Select one of 32 supported markets: 31 Global country catalogs (US default; UK aliases GB) or CN for the domestic 1688 China catalog. |
| `language` | Output language | string | default `"auto"`; one of `auto`, `en`, `zh`, `zh-TW`, `ja`, `ko`, `vi`, `th`, `id`, `es`, `fr`, `de`, `pt`, `ru`, `ar`, `pl`, `tr` | Choose auto to use the selected market's default language, or override with one of 16 supported languages. |
| `currency` | Price currency | string | default `"auto"`; one of `auto`, `USD`, `CNY`, `GBP`, `EUR`, `JPY`, `KRW`, `VND`, `THB`, `IDR`, `MYR`, `PHP`, `SGD`, `HKD`, `TWD`, `MXN`, `BRL`, `AED`, `SAR`, `PLN`, `TRY` | Choose auto to use the selected market's native currency, or override with one of 20 supported currencies. |
| `maxResults` | Maximum rows per keyword or ID | integer | default `70`; 1–100 | Most rows to deliver for each keyword, product ID or supplier member ID, from 1 to 100; default 70. Your maximum charge limits the whole run; Free Apify plan users are limited by the developer to 200 rows per run and 10 runs of this Actor. |
| `maxPages` | Maximum pages | integer | default `1`; 1–5 | Number of search pages to check per keyword, from 1 to 5. Collection can stop sooner when the requested row limit is reached. |
| `sortBy` | Sort order | string | default `"default"`; one of `default`, `sales`, `price_asc`, `price_desc` | Sort order for keyword search results. |
| `minPrice` | Minimum price | number | 0–… | Optional lower price bound for keyword search in the active search currency (USD by default for US). |
| `maxPrice` | Maximum price | number | 0–… | Optional upper price bound for keyword search in the active search currency (USD by default for US). |
| `minOrderQuantity` | Minimum order quantity (MOQ) | integer | 1–1000000 | Optional minimum order quantity filter for keyword search. |
| `supplierFilter` | Supplier badge filter | string | default `"all"`; one of `all`, `super_factory`, `certified_merchant`, `global_verified` | Filter keyword search results by verified 1688 supplier tier. |
| `certifications` | Product certifications | array | — | Optional certification filters for keyword search. Supported codes: CE, ROHS, FCC, MSDS, UL, CPC, TUV, UKCA, CB, KC, FSC, PSE. |
| `searchTags` | Search filter tags | array | — | Optional dynamic facet or category filter IDs (returned by mode: facets) to refine keyword search results, up to 20 tags. |
| `rankingName` | Ranking | string | default `"Most_Popular"`; one of `Most_Popular`, `New_Arrivals`, `TRENDING`, `Trending`, `Ranked_by_L30_Days_Total_Orders` | Choose the ranking tab to read when mode is ranking. Trending is the older name of TRENDING; Most orders in the last 30 days was merged into Most_Popular. Rows keep the name you chose in rankingName and the tab read in rankingCode. |
| `categoryId` | Ranking category ID | string | default `"54"` | Enter the numeric category ID used by the ranking page, such as 54. |
| `categoryLevel` | Category level | integer | default `1`; 1–3 | Category depth for the ranking filter, from 1 to 3. |
| `countryCode` | Ranking country | string | default `"CN"` | Two-letter country filter for rankings, such as CN or US. Use market to switch the search catalog. |
| `includeDetails` | Include product details | boolean | default `true` | Add available product specifications, SKU prices, images, shipping and ratings to search or ranking rows. Enabled by default; CNY details do not overwrite localized search prices. |
| `maxDetailItems` | Maximum detail attempts | integer | default `1`; 0–20 | Maximum search or ranking rows to enrich with details, up to 20 and no more than maxResults. Use at least 1 when includeDetails is enabled; direct detail mode attempts all selected products. |
| `includeFullDetail` | Include full detail payload | boolean | default `true` | Fetch full detail specifications, tier pricing and attributes when enriching product rows. Turn off to collect lightweight summary details only. |
| `includeTranslation` | Include localized translation | boolean | default `false` | Translate Chinese or non-localized product titles and attributes into the selected output language when native localization is unavailable. |
| `includeLeads` | Include supplier contacts and company profiles | boolean | — | Add available supplier contacts and company fields to product rows; defaults to includeDetails. Supplier mode always attempts supplier information. |
| `maxLeadItems` | Maximum supplier enrichment rows | integer | 0–100 | Maximum search or ranking rows to enrich with supplier information, up to 100 and no more than maxResults. Defaults to maxDetailItems; supplier mode attempts all selected suppliers. |
| `includeDescription` | Include detail description and images | boolean | default `true` | Include available product description text and images when collecting product details. |
| `includeContactInfo` | Include extra contact information | boolean | default `false` | Attempt additional published landline and fax details. Requires includeLeads; unavailable contacts remain empty. |
| `includeSku` | Include extended SKU selector | boolean | default `false` | Fetch the standalone SKU selector surface for enriched product rows when available. |
| `includeReviews` | Include buyer reviews as rows | boolean | default `false` | Add buyer reviews of each enriched product as rows of their own (recordType review). Review rows share each input's maxResults with the product rows and are charged like any row: one offer ID with maxResults 3 gives the product and up to two reviews. |
| `includeDsr` | Include seller DSR breakdown | boolean | default `false` | Fetch detailed store rating tags and fulfillment scores for enriched product rows. |
| `includeSimilar` | Include similar offers | boolean | default `false` | Fetch comparable similarOffers cards on enriched product rows when available. |
| `includeRecommend` | Include recommended offers | boolean | default `false` | Fetch store recommendedOffers cards on enriched product rows when available. |
| `incrementalMode` | Incremental monitoring mode | string | default `"off"`; one of `off`, `diff_only`, `state_track` | Track product and supplier changes across runs using a persisted state snapshot: diff_only emits only new or changed rows; state_track emits all rows stamped with changeType and previousValue. |
| `stateKey` | Incremental state key | string | — | Optional identifier for the incremental snapshot stored in the incremental-state key-value store. Leave empty to derive a stable key from the mode and target inputs. |
| `emitUnchanged` | Emit unchanged rows | boolean | default `false` | Also emit unchanged rows (changeType: unchanged) when incrementalMode is diff_only. |
| `emitExpired` | Emit expired rows | boolean | default `false` | Emit previously tracked items absent from the current run as rows with changeType: expired. |
| `proxyCountry` | Catalog exit country | string | default `"US"`; one of `US`, `GB`, `DE`, `FR`, `ES`, `IT`, `NL`, `PL`, `PT`, `TR`, `RU`, `JP`, `KR`, `VN`, `TH`, `ID`, `MY`, `PH`, `SG`, `HK`, `TW`, `MX`, `BR`, `CL`, `CO` … | Select one of 31 supported international ISO-2 countries (US default; set market="CN" for the domestic China catalog). Network routing is managed automatically; no proxy configuration is needed. |
| `cursor` | Continue from cursor | string | — | Paste RUN_SUMMARY.nextCursor from an earlier run that stopped at its time limit to continue with the same search or ranking input. The site's own continuation object is pasted as JSON text (for example {"version":1,...}). Usually leave empty. |

### Example input

**Example input**

```json
{
  "keywords": [
    "phone case",
    "usb c cable"
  ],
  "market": "JP",
  "currency": "JPY",
  "maxResults": 5
}
```

**Example input**

```json
{
  "keyword": "手机壳",
  "market": "CN",
  "maxResults": 5
}
```

**Example input**

```json
{
  "keyword": "phone case",
  "incrementalMode": "diff_only",
  "stateKey": "daily-cases",
  "emitExpired": true,
  "maxResults": 20
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `recordType` | string | Row type (product, supplier, review, facet, or market) |  |
| `market` | string \| null | Selected market code (for example US, CN, JP) |  |
| `consignPrice` | number \| string \| null | Dropship / one-piece consignment price when offered |  |
| `isCrossBorderSupply` | boolean \| null | Whether the product is marked for cross-border export supply |  |
| `isOnePsale` | boolean \| null | Whether single-piece dropshipping (one-piece consign) is supported |  |
| `isToTikTok` | boolean \| null | Whether the product is tagged for TikTok cross-border supply |  |
| `similarOffers` | array \| null | Comparable similar offer cards (when includeSimilar is enabled) |  |
| `recommendedOffers` | array \| null | Store recommended offer cards (when includeRecommend is enabled) |  |
| `changeType` | string \| null | Incremental change classification when incremental monitoring is enabled |  |
| `previousValue` | object \| null | Previous tracked field values when changeType is changed or expired |  |
| `filterGroup` | string \| null | Facet group identifier (facet rows) |  |
| `filterId` | string \| null | Facet filter identifier usable in searchTags (facet rows) |  |
| `marketCode` | string \| null | ISO-2 market code (market rows) |  |
| `name` | string \| null | Display name (facet or market rows) |  |
| `region` | string \| null | Region code (market rows) |  |
| `language` | string \| null | Default language code (market rows) |  |
| `currency` | string \| null | Default currency code (market rows) |  |
| `currencySymbols` | array \| null | Currency symbols (market rows) |  |
| `catalog` | string \| null | Catalog family: global or cn_domestic (market rows) |  |
| `nativeTitleLocalized` | boolean \| null | Whether the market natively localizes titles (market rows) |  |
| `minimumOrderQuantity` | integer \| null |  |  |
| `repurchaseRatePercent` | number \| null |  |  |
| `shipsWithin` | string \| null |  |  |
| `badges` | array |  |  |
| `shopUrl` | string \| null |  |  |
| `rankingName` | string |  |  |
| `rankingCode` | string |  |  |
| `rank` | integer |  |  |
| `categoryId` | string |  |  |
| `categoryLevel` | integer |  |  |
| `countryCode` | string |  |  |
| `monthlySales` | number \| null |  |  |
| `monthlyGrowthPercent` | number \| null |  |  |
| `monthlyCollects` | number \| null |  |  |
| `rating` | number \| null | Search-card rating, or a review row's star rating from 1 to 5 |  |
| `releasedText` | string \| null |  |  |
| `rankingMetrics` | object |  |  |
| `detailTitle` | string |  |  |
| `detailPriceCurrency` | string |  |  |
| `detailPriceModel` | object |  |  |
| `detailPriceMin` | number \| null | Lowest detail price in CNY over every SKU and price tier (not limited to the 50 skuSpecs entries) |  |
| `detailPriceText` | string \| null | Detail price range text as shown on the offer (CNY) |  |
| `detailPriceType` | string \| null | Detail price model, for example skuPrice or rangePrice |  |
| `detailCaptureSource` | string \| null | Source of the detail capture |  |
| `detailCapturedAt` | string \| null | Time the detail response was captured (ISO 8601) |  |
| `coupons` | array \| null | Offer coupons (up to 50); null when the source did not include coupon data |  |
| `promotions` | array \| null | Offer promotions (up to 50); null when the source did not include promotion data |  |
| `isSupportMix` | boolean \| null | Whether different SKUs can be combined to reach the minimum order (trade condition); null when not reported |  |
| `isOfficialInspectionApproved` | boolean \| null | Whether the supplier passed the official factory inspection; null when not reported |  |
| `isFreeSample` | boolean \| null | Whether a free sample is offered; null when not reported |  |
| `hasFreightTemplate` | boolean \| null | Whether the offer has a shipping fee template; null when not reported |  |
| `reviewCount` | integer \| null | Number of buyer reviews |  |
| `ratingValue` | number \| null | Average buyer rating (0 to 5) |  |
| `dsrItems` | array \| null | Shop service ratings by dimension |  |
| `dsrSummary` | object \| null | Shop service rating summary (only when includeDsr is on) |  |
| `contactStatus` | string \| null | Status of the supplier contact module, for example captured, blocked or empty_module |  |
| `contactErrorCodes` | array \| null | Upstream error codes of the supplier contact module |  |
| `addressCheck` | object \| null | Address check result (status, precision and suggested corrections) |  |
| `priceLadder` | array \| object |  |  |
| `skuSpecs` | array |  |  |
| `stock` | integer \| null |  |  |
| `isOutOfStock` | boolean \| null |  |  |
| `priceTiers` | array \| null |  |  |
| `orderCount` | integer \| null |  |  |
| `salesCountApprox` | integer \| null |  |  |
| `minimumOrderUnit` | string \| null |  |  |
| `moqText` | string \| null |  |  |
| `supplierYears` | integer \| null |  |  |
| `certifications` | array |  |  |
| `sellerType` | string \| null |  |  |
| `isSuperFactory` | boolean \| null |  |  |
| `isFactoryDealer` | boolean \| null |  |  |
| `leafCategoryName` | string \| null |  |  |
| `leafCategoryId` | string \| null |  |  |
| `goodRates` | string \| null |  |  |
| `shipsFrom` | string \| null |  |  |
| `shippingPromise` | string \| null |  |  |
| `deliveryHours` | integer \| null |  |  |
| `unitWeight` | number \| null |  |  |
| `offerlistSource` | string \| null |  |  |
| `offerlistDegraded` | boolean \| null |  |  |
| `skuProps` | array |  |  |
| `attributes` | array \| object |  |  |
| `pieceWeightScaleInfo` | array |  |  |
| `detailGalleryImages` | array |  |  |
| `detailVideo` | object |  |  |
| `shipping` | object | Available shipping and freight information |  |
| `rateInfo` | object | Available ratings and review information |  |
| `supplier` | object | Available supplier information |  |
| `descriptionUrl` | string \| null | Product description URL, not the product page |  |
| `descriptionText` | string |  |  |
| `descriptionImages` | array |  |  |
| `relatedOfferIds` | array |  |  |
| `descriptionStatus` | string |  |  |
| `fullDetailStatus` | string \| null | failed when the optional full detail request or its parsing failed; the row keeps its main details |  |
| `skuStatus` | string \| null | failed when the optional SKU request or its parsing failed; the row keeps its main details |  |
| `reviewsStatus` | string \| null | Why the offer has no or not all of its review rows: failed (request failed), blocked (the site blocked it), budget_exhausted or cancelled (the run stopped first), missing_login_id (no seller login to ask with), no_row_budget (maxResults left no room). Empty when every review that fit was read. The product row is kept either way |  |
| `dsrStatus` | string \| null | failed when the optional shop service rating request or its parsing failed; the row keeps its main details |  |
| `similarStatus` | string \| null | failed when the optional similar offers request or its parsing failed; the row keeps its main details |  |
| `recommendStatus` | string \| null | failed when the optional recommended offers request or its parsing failed; the row keeps its main details |  |
| `detailSource` | string |  |  |
| `leadStatus` | string |  |  |
| `companyStatus` | string |  |  |
| `companyProfile` | object |  |  |
| `leadSources` | array |  |  |
| `contactInfoStatus` | string |  |  |
| `fax` | string \| null |  |  |
| `keyword` | string | Keyword |  |
| `page` | integer | Page |  |
| `position` | integer | Position |  |
| `offerId` | string | Offer ID |  |
| `title` | string | Source title |  |
| `sellerName` | string \| null | Supplier name |  |
| `sourceLanguage` | string | Source language |  |
| `outputLanguage` | string | Output language |  |
| `priceMin` | number \| null | Price in priceCurrency |  |
| `priceText` | string | Displayed price text, when supplied |  |
| `priceCurrency` | string | Price currency |  |
| `priceInCny` | number \| null | CNY source price |  |
| `cnyToUsdRate` | number \| null | USD per CNY reference rate |  |
| `mainImage` | string \| null | Main image |  |
| `galleryImages` | array | Gallery images |  |
| `imageCount` | integer | Search-card image count |  |
| `supplierLoginId` | string \| null | Supplier login ID |  |
| `supplierMemberId` | string \| null | Supplier member ID |  |
| `supplierTagAssetUrl` | string \| null | Supplier tag asset URL |  |
| `sellingPoints` | array | Search-card selling points |  |
| `salesText` | string \| null | Sales wording as displayed |  |
| `starLevel` | string \| null | Star level |  |
| `supplierYearsText` | string \| null | Supplier years |  |
| `offerType` | string \| null | Offer type |  |
| `isAd` | boolean | Advertisement |  |
| `skuId` | string \| null | Highlighted SKU ID |  |
| `detailUrl` | string \| null | Detail landing URL |  |
| `detailStatus` | string | Detail status |  |
| `detailError` | string \| null | Detail error reason |  |
| `detailFinalUrl` | string \| null | Final detail page URL |  |
| `detailMissingGroups` | array | Detail groups not captured |  |
| `detailPageTitle` | string \| null | Observed detail page title |  |
| `detailObservedTextSnippet` | string \| null | Observed detail page excerpt |  |
| `captureSource` | string | Capture source |  |
| `capturedAt` | string | Captured at |  |
| `phones` | array | Published supplier phones, when available |  |
| `emails` | array | Supplier emails; currently empty |  |
| `address` | object | Published supplier address |  |
| `geo` | object | Published supplier coordinates |  |
| `person` | object \| null | Contact person supplied by merchant |  |
| `org` | object | Supplier organization |  |
| `web` | object | Vendor web presence |  |
| `leadSource` | string | Source of supplier information |  |
| `leadReveal` | string | Availability of supplier information |  |
| `leadAbsences` | object | Reasons supplier fields are unavailable |  |
| `supplierOffers` | array |  | Product IDs listed by the supplier, capped at 50 references per supplier. Open a product at https://detail.1688.com/offer/{id}.html. |
| `offerlistStatus` | string |  |  |
| `offerUnit` | string \| null |  |  |
| `postCategoryId` | string \| null |  |  |
| `topCategoryId` | string \| null |  |  |
| `skuCount` | integer \| null |  |  |
| `reviewId` | string | Review ID (review rows) |  |
| `content` | string \| null | Review text (review rows) |  |
| `reviewDate` | string \| null | Review date as shown by 1688, China time (review rows) |  |
| `buyerNick` | string \| null | Masked buyer nickname (review rows) |  |
| `buyerRegion` | string \| null | Buyer region (review rows) |  |
| `skuSpec` | string \| null | Variant the buyer bought (review rows) |  |
| `quantity` | number \| null | Quantity the buyer bought (review rows) |  |
| `quantityUnit` | string \| null | Unit of quantity (review rows) |  |
| `images` | array | Review photos, up to 20 (review rows) |  |
| `followUp` | object \| null | Follow-up review with content and date, when present (review rows) |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/1688-product-search.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `keyword` | silicone spatula | silicone spatula | silicone spatula |
| `page` | 1 | 1 | 1 |
| `position` | 1 | 2 | 3 |
| `offerId` | 974333356844 | 815774094191 | 1059085446636 |
| `title` | Silicone Scraper Integrated Spatula Food Grade Baking Tool Cake Cutter Cream Sc… | Baking Scraper Food Grade Silicone High Temperature Cream Shovel Integrated Cak… | Silicone Scraper for Cleaning Pot Bottoms, High-Temperature Resistant Scraper, … |
| `sellerName` | Yiwu Jihui Daily General Merchandise Co., Ltd. | Changsha Wanpinyou Trading Co., Ltd. | Wenzhou Mingyou Sanitary Ware Co., Ltd. |
| `sourceLanguage` | en | en | en |
| `outputLanguage` | en | en | en |
| `priceMin` | 0.36 | 0.24 | 0.08 |
| `priceText` | $0.36 | $0.24 | $0.08 |
| `priceCurrency` | USD | USD | USD |
| `priceInCny` | 2.35 | 1.54 | 0.5 |
| `cnyToUsdRate` |  |  |  |
| `mainImage` | https://cbu01.alicdn.com/img/ibank/O1CN01FLMKAx25xePqKFZFQ_!!2218359047593-0-ci… | https://cbu01.alicdn.com/img/ibank/O1CN01wyv7d92CSgv2KpLLj_!!2216152588473-0-ci… | https://cbu01.alicdn.com/img/ibank/O1CN01kLYqYb1O4fRrDrDIX_!!2219062951652-0-ci… |
| `galleryImages` | ["https://cbu01.alicdn.com/img/ibank/O1CN01FLMKAx25xePqKFZFQ_!!2218359047593-0-… | ["https://cbu01.alicdn.com/img/ibank/O1CN01wyv7d92CSgv2KpLLj_!!2216152588473-0-… | ["https://cbu01.alicdn.com/img/ibank/O1CN01kLYqYb1O4fRrDrDIX_!!2219062951652-0-… |
| `imageCount` | 5 | 5 | 5 |
| `supplierLoginId` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `supplierMemberId` | b2b-22183590475938e1d2 | b2b-2216152588473090c6 | b2b-2219062951652dde79 |
| `supplierTagAssetUrl` | https://img.alicdn.com/imgextra/i2/O1CN01zoYgCL1XGQ9PYJyHK_!!6000000002896-2-tp… | https://img.alicdn.com/imgextra/i2/O1CN01zoYgCL1XGQ9PYJyHK_!!6000000002896-2-tp… | https://img.alicdn.com/imgextra/i4/O1CN01Bma73p1ogO4eByzuM_!!6000000005254-2-tp… |
| `sellingPoints` | ["Ships within 6h","元宝可抵1%","Repurchase Rate 14%"] | ["Ships within 8h","首单减1元","Repurchase Rate 18%"] | ["Ships within 13h","Repurchase Rate 13%"] |
| `salesText` | 9K+ sold | 6K+ sold | 4K+ sold |
| `starLevel` | 4.7 | 4.9 | 5 |
| `supplierYearsText` | 3 yrs | 4 yrs | 2 yrs |
| `offerType` | normal | normal | normal |
| `isAd` | false | false | false |
| `skuId` | 5924521172981 | 5515114125855 | 6103543228649 |
| `detailUrl` | https://detail.1688.com/offer/974333356844.html | https://detail.1688.com/offer/815774094191.html | https://detail.1688.com/offer/1059085446636.html |
| `recordType` | product | product | product |
| `minimumOrderQuantity` | 1 | 1 | 1 |
| `minimumOrderUnit` |  |  |  |
| `moqText` | 1 | 1 | 1 |
| `salesCountApprox` | 9000 | 6000 | 4000 |
| `repurchaseRatePercent` | 14 | 18 | 13 |
| `shipsWithin` | 6h | 8h | 13h |
| `supplierYears` | 3 | 4 | 2 |
| `badges` | ["Certified Merchant"] | ["Certified Merchant","Global Trade Choice"] | ["Super Factory","Global Trade Choice"] |
| `certifications` | [] | [] | [] |
| `priceTiers` | [] |  |  |
| `orderCount` | 967 |  |  |
| `detailStatus` | complete | not_requested | not_requested |
| `captureSource` | mtop.cbu.global.marketing.search.keyword.query | mtop.cbu.global.marketing.search.keyword.query | mtop.cbu.global.marketing.search.keyword.query |
| `capturedAt` | 2026-11-26T00:06:51.807994+00:00 | 2026-11-26T00:06:51.808058+00:00 | 2026-11-26T00:06:51.808086+00:00 |
| `address` | {"street":"浙江稠江街道汇通路333号","unit":"301室","locality":null,"region":"浙江省","postalC… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` | {"lat":29.2764,"lng":119.99652} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":"义乌市映界日用百货有限公司","id":"b2b-22183590475938e1d2","sellerLoginId":"(hidden … | {"name":"Changsha Wanpinyou Trading Co., Ltd.","id":"b2b-2216152588473090c6"} | {"name":"Wenzhou Mingyou Sanitary Ware Co., Ltd.","id":"b2b-2219062951652dde79"} |
| `web` | {"website":"https://jihui888.1688.com/","socials":[{"type":"wangwang-im","url":… | {"website":"https://shop16s5582h87054.1688.com/","socials":[]} | {"website":"https://shop1a216w6p37710.1688.com/","socials":[]} |
| `leadSource` | entity | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"not_verified (no email found on any researched surface)","postalCode… | {"phones":"not_on_list_page (search card has no phone; the contact module retur… | {"phones":"not_on_list_page (search card has no phone; the contact module retur… |
| `shopUrl` | https://jihui888.1688.com/ | https://shop16s5582h87054.1688.com/ | https://shop1a216w6p37710.1688.com/ |
| `detailTitle` | 硅胶刮刀一体式抹刀铲刀食品级烘焙工具蛋糕切刀奶油刮板家用铲子 |  |  |
| `detailPriceCurrency` | CNY |  |  |
| `detailPriceMin` | 1.36 |  |  |
| `detailPriceText` | ￥1.36-￥2.35 |  |  |
| `detailGalleryImages` | ["https://cbu01.alicdn.com/img/ibank/O1CN01FLMKAx25xePqKFZFQ_!!2218359047593-0-… |  |  |
| `detailVideo` | {} |  |  |
| `skuSpecs` | [{"skuId":"5924521172980","spec":"[{'fid': '1234', 'imgSupport': 'false', 'name… |  |  |
| `stock` | 1157 |  |  |
| `isOutOfStock` | false |  |  |
| `reviewCount` | 41 |  |  |
| `ratingValue` | 4.5 |  |  |
| `dsrItems` | [{"diffRate":"-4","avgScore":4.8,"name":"货描","indScorePer":"-4","shortName":"货描… |  |  |
| `coupons` | [{"actionType":"display","couponDesc":"全店满1个可混批采购","couponName":"混批","disType":… |  |  |
| `promotions` | [{"promotionDesc":"全店满1个可混批采购"}] |  |  |
| `isSupportMix` | true |  |  |
| `isFreeSample` |  |  |  |
| `isOfficialInspectionApproved` |  |  |  |
| `leafCategoryId` | 127774003 |  |  |
| `shipsFrom` | 浙江省金华市 |  |  |
| `shippingPromise` | 承诺48小时发货·常发韵达快递; 1+ 个: 48h |  |  |
| `hasFreightTemplate` | true |  |  |
| `skuCount` | 4 |  |  |
| `skuProps` | [{"prop":"规格","value":[{"imageUrl":"https://cbu01.alicdn.com/img/ibank/O1CN01r2… |  |  |
| `attributes` | [{"name":"货号","value":"A10757"},{"name":"品牌","value":"集辉"},{"name":"是否进口","valu… |  |  |
| `priceLadder` | [] |  |  |
| `detailPriceModel` | {"currentPriceName":"抢批价","currentPrices":[{"startAmount":"1","price":"1.36"},{… |  |  |
| `detailPriceType` | skuPrice |  |  |
| `pieceWeightScaleInfo` | [] |  |  |
| `shipping` | {"hasFare":true,"location":"浙江省 金华市","unit":"个","startAmount":1} |  |  |
| `rateInfo` | {"commentTotalNum":41,"rateAverageStarLevel":4.5,"saledCount":967,"canBookedAmo… |  |  |
| `supplier` | {"companyName":"义乌市映界日用百货有限公司","sellerMemberId":"b2b-22183590475938e1d2","selle… |  |  |
| `descriptionUrl` | https://itemcdn.tmall.com/1688offer/icoss831075154e51bc43c4e4399f8 |  |  |
| `offerUnit` | 个 |  |  |
| `postCategoryId` | 127774003 |  |  |
| `topCategoryId` | 201547801 |  |  |
| `detailSource` | mtop-queryMainOfferInfo |  |  |
| `detailCaptureSource` | mtop.1688.wosc.wlofferreadservice.queryMainOfferInfo |  |  |
| `detailMissingGroups` | [] |  |  |
| `detailError` |  |  |  |
| `detailCapturedAt` | 2026-11-26T00:06:54.992750+00:00 |  |  |
| `detailFinalUrl` | https://detail.1688.com/offer/974333356844.html |  |  |
| `sellerType` | slsj |  |  |
| `isSuperFactory` | false |  |  |
| `isFactoryDealer` | false |  |  |
| `leafCategoryName` | 烘焙刮刀 |  |  |
| `goodRates` | 92.7 |  |  |
| `deliveryHours` | 48 |  |  |
| `descriptionText` |  |  |  |
| `descriptionImages` | ["https://cbu01.alicdn.com/img/ibank/O1CN01ez4yLf25xeS67jty0_!!2218359047593-0-… |  |  |
| `relatedOfferIds` | [] |  |  |
| `descriptionStatus` | captured |  |  |
| `leadStatus` | captured |  |  |
| `contactStatus` | captured |  |  |
| `companyStatus` | captured |  |  |
| `companyProfile` | {"companyName":"义乌市映界日用百货有限公司","address":"浙江稠江街道汇通路333号3号楼301室","fundDate":"202… |  |  |
| `leadSources` | ["ModuleAsyncService/wp_pc_contactsmall","ModuleAsyncService/wp_pc_company"] |  |  |
| `fax` |  |  |  |
| `offerlistStatus` | degraded_challenge |  |  |
| `offerlistSource` | page |  |  |
| `offerlistDegraded` | true |  |  |
| `supplierOffers` | [] |  |  |
| `addressCheck` | {"status":"ok","precision":"city","countryCode":"CN","reference":{"city":"Yiwu"… |  |  |

Prices stay empty when no public price is shown, and supplier contact details appear only where published on 1688. The sample hides personal contacts.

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
Use the OpenData MCP server to collect 1688 Global Wholesale Products data. Request: Product keyword in English: silicone spatula. Return up to 20 rows (one row per entity) as a table with these columns: offerId, title, sellerName, priceMin, priceText, priceCurrency, priceInCny, cnyToUsdRate, mainImage, galleryImages. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of 1688 Global Wholesale Products (112 columns, one row per entity). Sort by supplier name to bring offers from the same seller together. Count offers by supplier to see which sellers appear most often. Compare displayed price ranges and sold counts for similar products. Use only the values in the file and point out empty columns instead of guessing. Note: Prices stay empty when no public price is shown, and supplier contact details appear only where published on 1688. The sample hides personal contacts.
```

## n8n, Clay and Make

All three run `lentic_clockss/1688-global-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~1688-global-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keywords": ["phone case", "usb c cable"], "market": "JP", "currency": "JPY", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/1688-global-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/1688-global-scraper",
  "input": {
    "keywords": [
      "phone case",
      "usb c cable"
    ],
    "market": "JP",
    "currency": "JPY",
    "maxResults": 5,
    "keyword": "{{Search keyword}}"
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

### How much does it cost to scrape 1688 Global?

The Actor uses pay-per-event pricing: a start event costs $0.005, plus $0.003 per delivered row on the Free plan. Platform usage is included.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

Start events are counted per GB of allocated memory, with at least one event. The default memory is 256 MB because the Actor is a lightweight API client, so the start fee is $0.005. For example, three delivered rows cost `3 × $0.003 + $0.005 = $0.014`.

`maxResults` applies per keyword or ID (default 70, range 1–100). Free Apify plan users are limited to 200 rows per run and 10 runs of this Actor. Runs stop at **Maximum cost per run** (`maxTotalChargeUsd`). The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Each order covers one English keyword search on guest-visible 1688 Global pages, with up to 100,000 rows.
- Many wholesale prices require an inquiry, so prices stay empty when not public and you cannot filter for only products showing prices or sales.
- You cannot order by a single offer link or get access to private seller pages.
- Aliwangwang chats, purchases and messages to sellers on your behalf are not included.

- Network routing is automatic across 31 international exit countries; `proxyCountry` cannot be `CN` (use `market: "CN"` for domestic China).
- Image search, category-URL browse without a keyword/ranking tab, full-shop crawling beyond `supplierOffers`, and buyer-login purchasing/RFQs are out of scope.
- Detail fields, stock, translations and contacts are not guaranteed or binding quotes.
- Plain (non-graceful) aborts stop immediately without delivering rows.

## FAQ

**What information is in the 1688 product search file?**

Each row describes one public 1688 Global product. You can identify the product, its version and its supplier through names and identifying codes. Prices and sales figures keep the wording shown by 1688, including price ranges and sold counts. You can also see whether product details were available. The sample on this page shows the exact column names.

**How do I order 1688 search results for one product?**

Enter a search term, for example silicone spatula, and the number of rows you want, such as 50. Each order runs one keyword search on 1688 Global, and the search term must be written in English. Optionally, set Order of results to Best match; Most sold first; Price, low to high; or Price, high to low, and Supplier type to Super Factory suppliers only or Certified merchants only.

**Why are some 1688 prices empty in the spreadsheet?**

On 1688 Global many wholesale prices are only given on inquiry. You get a price only when the product listing shows one publicly; otherwise it stays empty. Only guest-visible pages are used. Private seller pages, chats, purchases and messages on your behalf are not included. Rows can include a supplier's contact person, phone numbers, emails, fax and address as shown on public 1688 pages. You can request up to 100,000 rows per order.

**Can I use a 1688 spreadsheet to screen factories for one product?**

Yes. Order your product search, for example silicone spatula, and sort the file by supplier name or account name. Sellers with many offers stand out. Compare the displayed prices and sales figures to see which offers already sell. You can then shortlist suppliers to contact yourself before requesting a quotation.

**When is a 1688 product search file delivered?**

The products shown in search results are collected from 1688 Global after you order, so price and sales text are as shown at that time. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the spreadsheet from your order page. If the search returns fewer products than you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape 1688?**

Use only data you are entitled to collect and comply with 1688's terms and applicable data-protection laws.

**Why did my run end as ABORTED?**

Runs reaching their timeout finish as SUCCEEDED with partial results rather than ABORTED . ABORTED means the run was manually stopped. Use Abort gracefully to keep collected rows and receive a nextCursor .

**How many results can I get?**

Set maxResults from 1 to 100 per keyword or ID ( keywords up to 50 entries; ID lists up to 100 entries), subject to page, Free-plan and maxTotalChargeUsd limits.

**Why are some fields empty?**

The source may omit fields or restrict access. Check detailStatus , detailMissingGroups , skuStatus , leadStatus , companyStatus , contactInfoStatus and leadAbsences .

**Are all prices in USD?**

US defaults to USD , while other markets and currency overrides return prices across 20 supported currencies ( CN and direct domestic details use CNY ). Always check priceCurrency and detailPriceCurrency .

**Are supplier phones and emails guaranteed?**

No. Published contacts are returned when available; restricted or absent fields stay empty with an English reason code in leadAbsences .

**Can a successful run contain zero rows?**

Yes. Confirmed empty searches and diff_only incremental runs with no changes finish as SUCCEEDED ( VALID_ZERO_RESULTS ) with zero row charges.

## Related e-commerce sources

- [Allegro Listings | Offers, Prices & Sellers](allegro-pl.md)
- [Amazon Search Results | ASIN, Price & Rank](amazon-com.md)
- [ASOS Fashion Products | Prices, Markdowns & Colourways](asos-com.md)
- [Cdiscount Products | French Prices, Offers & GTINs](cdiscount-com.md)
- [Costco Retail Prices & Item Numbers | 8 Country Sites](costco-com.md)
- [Coupang Products | South Korea Rocket Prices & Badges](coupang-com.md)
- [DHgate Wholesale | Prices, MOQ & Units Sold](dhgate-com.md)
- [eBay listings | price and condition](ebay-com.md)
- [Etsy Listings | Handmade Prices, Shops & Reviews](etsy-com.md)
- [Instacart Grocery | US CA Store Prices & Stock](instacart-com.md)
- [Lazada Search Results | Prices, Discounts & Sellers](lazada-com.md)
- [Mercado Libre Listings | LatAm Multi-Site Prices & Links](mercadolibre-com.md)
- [Mercari Japan Listings | Secondhand & New Item Prices](mercari-com.md)
- [OLX Brazil Classified Ads | Prices, Cities & Categories](olx-com-br.md)
- [Rakuten Ichiba Listings | Japan Shop Prices & Reviews](rakuten-com.md)
- [SHEIN Products | Sale Prices, USD Prices & Reviews](shein-com.md)
- [Shopee Products | Prices, Sold Counts & Star Ratings](shopee-com.md)
- [Target Products | Prices, Ratings & Reviews](target-com.md)
- [Temu products | price and sold](temu-com.md)
- [TikTok Shop Products | Global Prices, Sales & Shops](tiktok-shop-com.md)
- [Walmart Product Cards | Price, Brand & Seller](walmart-com.md)
- [Watsons Products | PH HK TW TH Prices & Brands](watsons-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
