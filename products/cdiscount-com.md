# Cdiscount Products | French Prices, Offers & GTINs

**Cdiscount 商品表｜法国电商售价与多卖家报价**

E-commerce / 电商 · Source: cdiscount.com · Full web page: [https://kaneliu120.github.io/datasets/cdiscount-com/](https://kaneliu120.github.io/datasets/cdiscount-com/)

A spreadsheet of Cdiscount France search results for your French query: each product with its euro price and seller, plus GTIN and offer count for the top results, collected after you order.

| | |
|---|---|
| Coverage | Cdiscount France products, prices, ratings, categories, marketplace sellers and optional offers, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Keyword search (`keywordSearch`), Campaign browse (`campaignBrowse`), Category browse (`categoryBrowse`), Reconditioned (`reconditioned`), Product detail (`productDetail`), Seller shop (`sellerShop`), Suggest (autocomplete) (`suggest`) |
| Row contract | 1 row = 1 entity. Each row is one public Cdiscount product, with French prices and seller details to compare. |
| Output fields | 104 documented; free sample has 46 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/cdiscount-price-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/cdiscount-price-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/cdiscount-price-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/cdiscount-price-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/cdiscount-com/openapi.json) |
| Apify Store | [Apify Actor cdiscount-scraper](https://apify.com/lentic_clockss/cdiscount-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/cdiscount-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/cdiscount-france-products-and-offers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/cdiscount-france) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-cdiscount-com.opendata.best/s/cdiscount-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source cdiscount-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/cdiscount-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/cdiscount-price-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/cdiscount-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/cdiscount-com/](https://kaneliu120.github.io/datasets/cdiscount-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/cdiscount-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/cdiscount-france` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/cdiscount-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per product, read from public Cdiscount search results in France. The top results also include details from product pages.

You can compare product names, brands and prices in EUR. Ratings and review counts give you customer feedback, while photos and product links help you review items. For top results, GTIN product numbers help you match your catalog, and availability and offer counts help you compare sellers. Item condition and public seller legal or contact details appear if published and can be empty.

The file covers cdiscount.com in France.

### What the file contains

- **Products and pictures.** You get product names, brands, photos and links, with GTIN product numbers for top results to match your catalog.
- **Prices and competing offers.** You get prices in EUR, with availability and offer counts from product pages for top results.
- **Ratings and condition.** You can compare star ratings and review counts, with item condition if published, which can be empty.
- **Seller and contact details.** Top results may add public seller company and SIRET registration details, phones and emails, but contacts can be empty.

### What does Cdiscount Scraper do?

Cdiscount Scraper collects public shopping data from `www.cdiscount.com`. Each row is one product, offer, review, question or suggestion, using the French catalog, not separate national stores.

- **Keyword search (`keywordSearch`):** enter `keyword` to find matching products.
- **Category browse (`categoryBrowse`):** enter `categoryUrl` or `categoryId`. Showcase pages (`/v-*.html`) are accepted.
- **Campaign browse (`campaignBrowse`):** enter `campaignUrl` or `campaignId`.
- **Reconditioned products (`reconditioned`):** select `reconditioned`; a keyword is optional.
- **Product detail (`productDetail`):** enter `productUrl`, or `sku` with `categoryId`.
- **Seller shop (`sellerShop`):** enter `shopUrl` (`/mpv-<sellerId>-<slug>.html`) or `sellerId`.
- **Suggest (`suggest`):** enter `keyword` for the catalog's autocomplete terms and cards.
- **Optional child rows:** `includeOffers`, `includeReviews` and `includeQuestions` are off by default; each is billed like a product row, paginates within the remaining budget, and counts toward `maxResults`.
- **Delivery quotes:** `shipToCountry` and `shippingPostalCode` (matching the destination country's postal format, such as 5 digits for FR/DE/ES/IT or 4 digits for BE/LU/AT) request destination delivery options on product detail runs and record `shippingSource`.
- **Change monitoring:** `monitorMode` compares each product with the previous run and adds `changeType` and `changedFields`.

### What data can you extract from Cdiscount?

Fields depend on what the page publishes and whether detail collection succeeds; missing values can be empty or absent.

#### Product rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Type of row | `product` |
| `id` | Product identifier used by the scraper | `10703:m280cs1030500rb` |
| `sku` | Cdiscount product code | `m280cs1030500rb` |
| `categoryId` | Product category identifier | `10703` |
| `title` | Product name | `SSD 500 Go` |
| `url` | Product page address | `https://www.cdiscount.com/f-10703-m280cs1030500rb.html` |
| `price` | Listed product price | `84.99` |
| `currency` | Currency for a reported price | `EUR` |
| `brand` | Brand shown on the product | `PNY` |
| `gtin` | Product barcode, when published | `null` |
| `rating` | Product rating | `4.5` |
| `reviewCount` | Number of product reviews | `120` |
| `condition` | New, used or refurbished | `refurbished` |
| `offerCount` | Reported offer count, not the delivered row count | `3` |
| `minOfferPrice` | Lowest known offer price | `79.99` |
| `energyLabel` | Energy label, when available | `null` |
| `shipping` | Shipping details for the requested destination or Buy Box offer, when available | `null` |
| `shippingSource` | Shipping quote source or destination fallback state | `"bff_product_sheets"` |
| `companyName` | Published seller company name | `Example Company` |
| `phones` | Published seller business phone entries | `[]` |
| `emails` | Published seller business email entries | `[]` |
| `strikedPrice` | Struck-through reference price | `99.99` |
| `manufacturerName` | EU product-safety (GPSR) manufacturer name | `PNY Technologies` |
| `manufacturerPostalAddress` | GPSR manufacturer postal address | `null` |
| `manufacturerElectronicAddress` | GPSR manufacturer email or web contact | `null` |
| `gpsrOperatorSeller1P` / `gpsrOperatorMarketplace3P` | GPSR responsible operator for Cdiscount or marketplace sales | `null` |
| `changeType` / `changedFields` | With `monitorMode`: `NEW`, `UPDATED`, `UNCHANGED`, `REAPPEARED` or `EXPIRED`, and changed fields | `UPDATED`, `["price"]` |

#### Offer rows

Offer rows also carry product references (`sku`, `categoryId`, `url`, `currency`).

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Type of row | `offer` |
| `id` | Unique offer row identifier | `10703:m280cs1030500rb:offer:12345` |
| `productId` | Related product identifier | `10703:m280cs1030500rb` |
| `offerId` | Source offer identifier; may be absent | `12345` |
| `productTitle` | Related product name | `SSD 500 Go` |
| `sellerName` | Seller named for this offer | `Example Store` |
| `sellerId` | Cdiscount seller identifier | `1234` |
| `price` | Offer price | `79.99` |
| `availability` | Set on the offer shown on the product page; other sellers' offers leave it empty because Cdiscount's offer list states no per-offer stock | `InStock` |
| `freeShipping` | Free-shipping flag | `true` |

#### Review, question and suggest rows

| Row type | Main fields |
| --- | --- |
| `review` (`includeReviews`) | `reviewId`, `reviewBody`, `reviewAuthor`, `reviewCreatedAt`, `rating`, `verifiedBuyer`, `positiveVotes`, `productId` |
| `question` (`includeQuestions`) | `questionId`, `questionText`, `answers`, `productId` |
| `suggest` (mode `suggest`) | `suggestKind`, `term`, `title`, `categoryName`, `imageUrl`, `url`, `score` |

### How to scrape Cdiscount

1. Open Cdiscount Scraper in Apify Console.
2. Fill one target field, such as `keyword`; leave `mode` on `auto`.
3. Set `maxResults` to `5` and click **Start**.
4. Download the dataset or read its rows through the API.

Empty input starts a 3-row example search for `ecouteurs` (normal charges apply). Filling one target selects the mode; priority: product URL, SKU, category URL, category ID, campaign URL, campaign ID, shop URL, seller ID, keyword.

- **Keyword search:** enter a French search term in `keyword` (`query` is an alias). Sort with `sort`.
- **Category browse:** supply a `/l-<id>.html` category URL, a `/v-<id>.html` showcase URL, or `categoryId`.
- **Campaign browse:** supply `campaignUrl` or `campaignId` (`campaignSlug` optional).
- **Reconditioned products:** select `reconditioned` (optional `keyword` narrows listings; without it the run is normal, not a 3-row sample).
- **Product detail:** supply a `/f-<category>-<sku>.html` `productUrl`, or `sku` + `categoryId`. Enable `includeOffers`, `includeReviews` or `includeQuestions` for child rows sharing `maxResults`; `shippingPostalCode` adds postal quotes.
- **Seller shop:** supply `shopUrl` (`/mpv-<sellerId>-<slug>.html`) or `sellerId` (optional `shopSlug`).
- **Suggest:** select `suggest` with `keyword` to collect autocomplete cards and terms.
- **Change monitoring:** `monitorMode` compares price, reference price, offer summary, availability and seller across runs (`changeType`, `changedFields`; `emitUnchanged` keeps unchanged rows, `monitorStateKey` separates watch lists).

### What you can do with it

- Sort by price to compare products in the same search.
- Group by GTIN product number to compare matching items among top results.
- Sort by offer count to see which top products have more competing offers.

### Why use this Cdiscount scraper?

- **Pay per delivered row.** Pages tried are not billed as rows.
- **Keep partial results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Clear input errors.** Messages name the field and the fix.
- **Honest missing values.** Missing prices, barcodes or contacts are never invented; generated row IDs stay distinct from source offer numbers.
- **No proxy setup.** Public catalog collection needs no proxies or account.

## 中文说明

每条是一件公开的 Cdiscount 商品，含法国价格和卖家详情，便于比较。填写“法语搜索词”，例如 cafetière，也可选择“排序方式”。

你会得到一份文件，每条对应一件商品，来自法国 Cdiscount 的公开搜索结果。靠前的结果还含商品页面上的详情。

你可以比较商品名称、品牌和以 EUR 计的价格。评分和评价数反映买家反馈，照片和商品链接便于查看商品。靠前的结果含 GTIN 商品编号，可与你的商品目录对应，供货情况和报价数量则便于比较卖家。商品成色及卖家的公开法定资料或联系方式仅在发布时提供，也可能为空。

文件覆盖法国的 cdiscount.com。

- **商品与图片**：你会得到商品名称、品牌、照片和链接，靠前的结果还含 GTIN 商品编号，便于与你的商品目录对应。
- **价格与同款报价**：你会得到以 EUR 计的价格，靠前的结果还含商品页面上的供货情况和报价数量。
- **评分与成色**：你可以比较星级评分和评价数，商品成色在公开发布时提供，也可能为空。
- **卖家与联系方式**：靠前的结果可能补充公开的卖家公司及 SIRET 登记资料、电话和邮箱，但联系方式可能为空。

**用法**

- 按价格排序，比较同一次搜索中的商品。
- 按 GTIN 商品编号分组，比较靠前结果中的同款商品。
- 按报价数量排序，查看靠前商品中哪些有更多竞争报价。

**限制**

- 仅覆盖法国的 cdiscount.com，不含比利时站，每个订单最多 100,000 条。
- 搜索词按你输入的原样使用，不会翻译英文词。
- 不含商家后台和 Cdiscount à Volonté 会员记录，也不代你购买或发送消息。

## Input parameters

All 36 parameters of the Apify Actor `lentic_clockss/cdiscount-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `keywordSearch`, `campaignBrowse`, `categoryBrowse`, `reconditioned`, `productDetail`, `sellerShop`, `suggest` | Auto picks the mode from what you fill in: a product URL (or SKU + category ID) opens that product, a category or campaign URL/ID browses it, a keyword searches. Pick a mode to force it. Reconditioned lists refurbished items (a keyword narrows it). Seller shop lists one marketplace seller's products from a shop URL or seller ID. Suggest returns the catalog's autocomplete cards and suggested terms for a keyword. |
| `keyword` | Keyword | string | — | Search keyword, e.g. ecouteurs (keyword search and suggest; optional for reconditioned). |
| `query` | Query (alias) | string | — | Same as Keyword (older name). Leave empty if Keyword is filled. |
| `productUrl` | Product URL | string | — | Product page on cdiscount.com (any subdomain), or a path starting with /. Opens that product (product detail). |
| `sku` | SKU | string | — | Product SKU. Use together with Category ID for a product page (/f- - .html). |
| `categoryUrl` | Category URL | string | — | Category page on cdiscount.com (any subdomain), or a path starting with /. Browses that category. |
| `categoryId` | Category ID | string | — | Category ID: browses the category (/l- .html), or with SKU opens one product. |
| `campaignUrl` | Campaign URL | string | — | Campaign page on cdiscount.com (any subdomain), or a path starting with /. Browses that campaign. |
| `campaignId` | Campaign ID | string | — | Campaign ID (campaign browse). |
| `campaignSlug` | Campaign slug | string | — | Campaign slug (optional, with Campaign URL or ID). |
| `shopUrl` | Seller shop URL | string | — | Marketplace seller shop on cdiscount.com (https://www.cdiscount.com/mpv- - .html), or a path starting with /. Lists that seller's products (seller shop). |
| `sellerId` | Seller ID | string | — | Cdiscount marketplace seller ID (seller shop). Use instead of Seller shop URL. |
| `shopSlug` | Shop slug | string | — | Seller shop slug (optional, with Seller ID). |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Most rows for the selected keyword, category, campaign, or product input. Default 70; larger numbers are collected in parts of 70. Product and offer rows count together. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor. |
| `sort` | Sort | string | one of `relevance`, `priceAsc`, `priceDesc`, `rating`, `sales` | Choose relevance, ascending or descending price, rating, or sales order. Availability of sorting depends on the page type. |
| `brand` | Brand filter | string | — | Brand to request as a listing filter. Filter support depends on the selected page. |
| `minPrice` | Min price | number | — | Minimum listing price to request, in euros. |
| `maxPrice` | Max price | number | — | Maximum listing price to request, in euros. |
| `condition` | Condition | string | one of `new`, `used`, `refurbished` | Request new, used or refurbished products where the listing supports this filter. |
| `shipToCountry` | Ship-to country | string | one of `FR`, `BE`, `ES`, `IT`, `DE`, `NL`, `LU`, `AT`, `IE`, `PT` | Delivery destination country for postal delivery quotes and row annotation on the French catalog (FR, BE, ES, IT, DE, NL, LU, AT, IE, PT). Cdiscount operates one French catalog in EUR rather than separate national stores. |
| `browseCountry` | Browse country | string | default `"FR"`; one of `FR` | Catalog market (FR only). |
| `currency` | Currency | string | default `"EUR"` | Prices use EUR when a price is available. Other currency values do not convert prices. |
| `page` | Start page | integer | default `1`; 1–100 | Listing page to start from, between 1 and 100. |
| `maxPages` | Max pages | integer | default `50`; 1–50 | Maximum number of listing pages to scan, from 1 to 50 (default 50). Collection stops earlier once maxResults is reached. |
| `enrichDetails` | Add product and seller details | boolean | default `true` | Try product pages and published seller business information for listing rows. Enabled by default; enrichLimit controls how many listing products are checked. |
| `enrichLimit` | Enrich limit | integer | default `1`; 1–20 | Maximum number of listing products to try for extra details, from 1 to 20. The default is 1; unavailable details can remain empty. |
| `includeOffers` | Include offers as rows | boolean | default `false` | Add a separate, billed row for each collected marketplace offer. Product and offer rows count together toward maxResults. |
| `includeReviews` | Include reviews as rows | boolean | default `false` | Add separate, billed customer review rows (paginated up to the remaining maxResults budget). Product, offer, review and question rows count together toward maxResults. |
| `includeQuestions` | Include questions as rows | boolean | default `false` | Add separate, billed customer question-and-answer rows (paginated up to the remaining maxResults budget). Product, offer, review and question rows count together toward maxResults. |
| `includeCarousel` | Include product carousel | boolean | default `false` | On product detail runs, also request the product recommendation carousel summary when available. This adds detail to the product row, not separate billed rows. |
| `shippingPostalCode` | Shipping postal code | string | — | Optional destination postal code for delivery quotes (for example 75001 for FR, 1000 for BE, 1111 for LU, 10115 for DE, 28001 for ES, 00100 for IT, 1012 AB for NL, 1010 for AT, 1000-001 for PT, or D01 F5P2 for IE). Must match shipToCountry (defaults to FR). |
| `monitorMode` | Monitor changes | boolean | default `false` | Track product changes across runs using business-field snapshots (price, reference price, offer summary, availability, seller) and attach changeType and changedFields. |
| `monitorStateKey` | Monitor state key | string | — | Optional snapshot namespace when monitorMode is enabled (defaults to default). |
| `emitUnchanged` | Emit unchanged products | boolean | default `false` | When monitorMode is enabled, also emit products whose tracked business fields have not changed since the previous snapshot. |
| `fetchBff` | Additional offer and shipping details | boolean | default `true` | Request additional offer and shipping details where available. Published data and the selected collection options determine which details are returned. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keyword": "ecouteurs",
  "sort": "priceAsc",
  "maxResults": 5
}
```

**Example input**

```json
{
  "categoryId": "14404",
  "maxResults": 5
}
```

**Example input**

```json
{
  "campaignUrl": "https://www.cdiscount.com/b-123456-example.html",
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Kind of row: product, offer, suggest (autocomplete), review, question or answer. Each row is billed separately. |
| `id` | string |  | Stable row identifier, unique per row type within the run. |
| `productId` | string \| null |  | Identifier of the product the row describes or belongs to. |
| `parentId` | string \| null |  | Identifier of the parent row (for example the product of an offer, review or question row). |
| `offerId` | string \| null |  | Offer number published by Cdiscount. It may be empty when the source provides none; id can still contain a generated row identifier. |
| `offerCount` | integer \| null |  | Number of offers reported by Cdiscount for the product; not the number of delivered offer rows. |
| `minOfferPrice` | number \| null |  | Lowest offer price reported for the product, in euros. |
| `maxOfferPrice` | number \| null |  | Highest offer price, populated only when all offers have been collected and priced. It is not an estimate from a partial sample. |
| `sellerCount` | integer \| null |  | Number of distinct sellers, populated only when every collected offer identifies its seller. |
| `recordType` | string \| null |  | Type of entity described by the row: product or offer. |
| `host` | string \| null |  | Cdiscount hostname from which the row was collected. |
| `page` | integer \| null |  | Listing page number, starting at 1. |
| `mpos` | integer \| null |  | Product position stated on the listing page, when available. |
| `position` | integer \| null |  | Row position within the results from one page. |
| `enginePath` | string \| null |  | Technical collection label. Not a product or seller attribute. |
| `shipToCountry` | string \| null |  | Requested delivery destination country (FR, BE, ES, IT, DE, NL, LU, AT, IE or PT); the product remains from the French catalog. |
| `availability` | string \| null |  | Availability stated on the product page. The offer row for the offer shown on the product page carries it; other sellers' offer rows leave it empty because Cdiscount's offer list states no per-offer stock. |
| `images` | array \| null |  | Product image URLs, up to 20. |
| `offers` | array \| null |  | Offer samples in older results. Current Actor runs return enabled offers as separate rows instead. |
| `sellerPoolId` | string \| null |  | Seller group identifier stated by Cdiscount, when available. |
| `sellerRating` | number \| string \| null |  | Seller rating stated on the product page. |
| `sellerRatingCount` | integer \| number \| null |  | Number of seller ratings stated on the product page. |
| `sellerSalesCount` | integer \| number \| null |  | Seller sales count stated on the product page. |
| `sellerComments` | integer \| number \| string \| null |  | Seller comment count or comment text stated on the product page; the source can return text instead of a number. |
| `variants` | array \| null |  | Product variants such as size or color references in legacy nested results; entity rows publish variantCount instead. |
| `variantCount` | integer \| null |  | Number of published product variants on the product page, when available. |
| `technicalDescription` | string \| null |  | Long product description published on the product page. |
| `repairabilityIndex` | number \| string \| object \| null |  | French repairability score stated on the product page, on a 0 to 10 scale. |
| `energyLabel` | object \| string \| null |  | Published energy label information, returned as an object or text depending on the source. |
| `condition` | string \| null |  | Product condition: new, used or refurbished. Listing values may be inferred from the title or SKU; product and offer pages can state the condition directly. |
| `shipping` | object \| null |  | Shipping details quoted for the requested destination or Buy Box offer where available. |
| `shippingSource` | string \| null |  | Source or fallback state of the shipping quote, such as bff_product_sheets, bff_shipping_geoloc, bff_shipping, bff_shipping_fr_fallback or bff_destination_unsupported. |
| `carousel` | object \| null |  | Optional recommendation carousel summary (title, trackingKey, count and productIds) when carousel collection is enabled. |
| `freeShipping` | boolean \| string \| null |  | Whether the source states free shipping for this offer. |
| `deepLink` | string \| null |  | Direct offer address supplied by Cdiscount. |
| `productTitle` | string \| null |  | Title of the related product, included on offer rows. |
| `sourceOfferId` | string \| null |  | Offer identifier published by Cdiscount, also available as offerId. It is distinct from a generated row identifier. |
| `legalForm` | string \| null |  | Legal business form published on the seller page. |
| `siretNumber` | string \| null |  | French SIRET business registration number published on the seller page, separate from sellerId. |
| `leadFollowed` | boolean \| null |  | Whether the seller page was read and its published business information was attached. |
| `sku` | string \| null |  | Cdiscount product code (the last part of /f- - .html). |
| `categoryId` | string \| null |  | Cdiscount category identifier of the product. |
| `title` | string \| null |  | Product name as shown on Cdiscount. |
| `url` | string \| null |  | Cdiscount page address the row was read from or refers to. |
| `price` | number \| string \| null |  | Listed price of the product or offer, in euros. |
| `currency` | string \| null |  | Currency of the reported price (EUR). |
| `rating` | number \| string \| null |  | Average customer rating of the product, out of 5. |
| `reviewCount` | integer \| number \| null |  | Number of customer reviews reported for the product. |
| `gtin` | string \| null |  | Product barcode (EAN/GTIN), when published. |
| `brand` | string \| null |  | Brand shown for the product. |
| `strikedPrice` | number \| string \| null |  | Struck-through reference price shown next to the current price, in euros. |
| `productConditionEnum` | string \| null |  | Product condition code as published by Cdiscount (for example new, used or reconditioned). |
| `technicalSpecifications` | array \| object \| null |  | Technical specification groups and values published on the product page. |
| `summaryReviews` | object \| null |  | Review summary published on the product page, such as the rating distribution. |
| `totalQuestions` | integer \| null |  | Number of customer questions published for the product. |
| `totalAnswered` | integer \| null |  | Number of customer questions that have at least one answer. |
| `manufacturerName` | string \| null |  | EU product-safety (GPSR) manufacturer name shown on the product page. Describes the product manufacturer, not the marketplace seller. |
| `manufacturerModel` | string \| null |  | Manufacturer model reference published on the product page, when available. |
| `manufacturerPostalAddress` | string \| null |  | EU product-safety (GPSR) manufacturer postal address shown on the product page. |
| `manufacturerElectronicAddress` | string \| null |  | EU product-safety (GPSR) manufacturer electronic contact (email or web address) shown on the product page. |
| `gpsrOperatorSeller1P` | object \| string \| null |  | EU product-safety (GPSR) responsible operator stated for products sold by Cdiscount itself. |
| `gpsrOperatorMarketplace3P` | object \| string \| null |  | EU product-safety (GPSR) responsible operator stated for products sold by a marketplace seller. |
| `suggestKind` | string \| null |  | On suggest rows: kind of suggestion, such as a search term, product, category or brand. |
| `term` | string \| null |  | On suggest rows: suggested search term. |
| `categoryName` | string \| null |  | Category name attached to a suggestion or product. |
| `imageUrl` | string \| null |  | Main image URL of the suggested or listed item. |
| `score` | number \| null |  | On suggest rows: relevance score returned with the suggestion, when available. |
| `reviewId` | string \| null |  | On review rows: review identifier published by Cdiscount. |
| `reviewBody` | string \| null |  | On review rows: review text. |
| `reviewAuthor` | string \| null |  | On review rows: display name of the reviewer as published. |
| `reviewCreatedAt` | string \| null |  | On review rows: date the review was published. |
| `verifiedBuyer` | boolean \| null |  | On review rows: whether the review is marked as from a verified buyer. |
| `positiveVotes` | integer \| null |  | On review rows: number of helpful votes. |
| `questionId` | string \| null |  | On question and answer rows: question identifier published by Cdiscount. |
| `questionText` | string \| null |  | On question rows: question text. |
| `answers` | array \| null |  | On question rows: published answers to the question. |
| `changeType` | string \| null |  | With monitorMode: new, changed or unchanged compared with the previous snapshot. |
| `changedFields` | array \| null |  | With monitorMode: tracked business fields that changed since the previous snapshot. |
| `firstSeenAt` | string \| null |  | With monitorMode: time the product was first recorded in the snapshot (ISO 8601). |
| `lastSeenAt` | string \| null |  | With monitorMode: time the product was last recorded before this run (ISO 8601). |
| `fulfillment_flag` | string \| null |  | Fulfillment information stated or inferred from the listing or product page. On an offer row it describes that offer, not another offer for the product. |
| `browseCountry` | string \| null |  | Catalog market the row was collected from (FR). |
| `mode` | string \| null |  | Collection mode of the run that produced the row. |
| `source` | string \| null |  | Source site label (cdiscount). |
| `sourceSurface` | string \| null |  | Kind of Cdiscount page or data source the row was read from, such as search, category, product or seller shop. |
| `scrapedAt` | string \| null |  | Time the row was collected (ISO 8601, UTC). |
| `sellerName` | string \| null |  | Seller name shown for the product or offer (CDISCOUNT for first-party sales). |
| `sellerId` | string \| number \| null |  | Cdiscount seller identifier (0 for Cdiscount itself); not a business registration number. |
| `sellerExpeditionCountry` | string \| null |  | Country the seller ships from, as stated by Cdiscount. |
| `shopUrl` | string \| null |  | Address of the marketplace seller's shop page (/mpv- - .html). |
| `companyName` | string \| null |  | Seller company name published on the seller shop page. |
| `vatNumber` | string \| null |  | Seller VAT number published on the seller shop page. |
| `rcsNumber` | string \| null |  | Seller trade register (RCS) number published on the seller shop page. |
| `shareCapital` | string \| number \| null |  | Seller share capital published on the seller shop page. |
| `phones` | array \| null |  | Seller business phone entries published on the seller shop page. |
| `emails` | array \| null |  | Seller business email entries published on the seller shop page. |
| `address` | object \| null |  | Seller business address published on the seller shop page. |
| `geo` | object \| null |  | Empty for this catalog; seller coordinates are not provided. |
| `person` | object \| null |  | Empty for this catalog; individual contact details are not provided. |
| `org` | object \| null |  | Seller organization: display or company name and Cdiscount seller ID. |
| `web` | object \| null |  | Seller website and social profiles are not provided: website stays empty and socials is an empty list. |
| `leadSource` | string \| null |  | Where seller information was read: search for a listing, detail for a product page, or entity for a seller page. |
| `leadReveal` | string \| null |  | Whether seller information was available: absent on listing or product rows without it, visible when published seller details were read. |
| `leadAbsences` | object \| null |  | Per-field reasons seller information is missing, as English codes: not_on_list_page when a listing row's third-party seller contact is on its shop page, not_verified ( ) when a value was not read or could not be confirmed, and not_collected (quota exhausted) for listing rows past enrichLimit. No field is claimed absent from the source. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/cdiscount-price-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `sku` | phi1697530897996 | del8004399332164 | delbco2641 |
| `categoryId` | 1000003677 | 1000023344 | 1000003669 |
| `url` | https://www.cdiscount.com/electromenager/petit-dejeuner-cafe/cafetiere-a-dosett… | https://www.cdiscount.com/electromenager/petit-dejeuner-cafe/machine-expresso-b… | https://www.cdiscount.com/electromenager/petit-dejeuner-cafe/delonghi-bco-264-1… |
| `title` | Cafetière à dosette - PHILIPS - SENSEO - HD6592/65 - Switch 2-en-1 dosette & fi… | Machine expresso broyeur - De'Longhi - Magnifica S - ECAM22.110.W - 4 recettes … | DELONGHI BCO 264.1 - Combiné expresso cafetière - Noir - Café moulu ou dosettes… |
| `price` | 89.99 | 259.99 | 146.99 |
| `currency` | EUR | EUR | EUR |
| `rating` | 4.49185667752443 | 4.542941757156959 | 4.267657992565056 |
| `reviewCount` | 307 | 3039 | 269 |
| `page` | 1 | 1 | 1 |
| `mpos` | 1 | 2 | 3 |
| `position` | 1 | 2 | 3 |
| `offerId` | 3729700284 | 4250320010 | 131619425 |
| `sellerName` | CDISCOUNT | CDISCOUNT | CDISCOUNT |
| `sellerId` | 0 | 0 | 0 |
| `sourceSurface` | keywordSearch | keywordSearch | keywordSearch |
| `source` | cdiscount | cdiscount | cdiscount |
| `browseCountry` | FR | FR | FR |
| `scrapedAt` | 2026-11-26T00:06:03.849704+00:00 | 2026-11-26T00:06:03.849704+00:00 | 2026-11-26T00:06:03.849704+00:00 |
| `enginePath` | http+lplr | http+lplr | http+lplr |
| `imageUrl` | https://www.cdiscount.com/pdt2/9/9/6/1/300x300/phi1697530897996/rw/cafetiere-a-… | https://www.cdiscount.com/pdt2/1/6/4/1/300x300/del8004399332164/rw/machine-expr… | https://www.cdiscount.com/pdt2/6/4/1/1/300x300/delbco2641/rw/delonghi-bco-264-1… |
| `sponsored` | false | false | false |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `org` | {"name":"CDISCOUNT","id":"0"} | {"name":"CDISCOUNT","id":"0"} | {"name":"CDISCOUNT","id":"0"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | absent | absent | absent |
| `leadAbsences` | {"phones":"not_verified (first-party seller has no seller shop page; contacts a… | {"phones":"not_verified (first-party seller has no seller shop page; contacts a… | {"phones":"not_verified (first-party seller has no seller shop page; contacts a… |
| `mode` | keywordSearch | keywordSearch | keywordSearch |
| `gtin` | 8720389014253 | 8004399332164 | 8004399327498 |
| `brand` | PHILIPS | DELONGHI | DELONGHI |
| `availability` | InStock | InStock | InStock |
| `images` | ["https://www.cdiscount.com/pdt2/9/9/6/1/700x700/phi1697530897996/rw/cafetiere-… | ["https://www.cdiscount.com/pdt2/1/6/4/1/700x700/del8004399332164/rw/machine-ex… | ["https://www.cdiscount.com/pdt2/6/4/1/1/700x700/delbco2641/rw/delonghi-bco-264… |
| `energyLabel` | {"eligibility":"CategoryNotEligible"} | {"eligibility":"CategoryNotEligible"} | {"eligibility":"CategoryNotEligible"} |
| `offerCount` | 2 | 1 | 2 |
| `minOfferPrice` | 89.988 | 259.99 | 146.99 |
| `manufacturerName` | Versuni France | De' Longhi Appliances s.r.l. | De' Longhi Appliances s.r.l. |
| `manufacturerPostalAddress` | 11 place des Vosges, 92400 Courbevoie | Via L. Seitz, 47 -31100 Treviso Italy | Via L. Seitz, 47 -31100 Treviso Italy |
| `manufacturerElectronicAddress` | (hidden in sample) | delonghi.com | delonghi.com |
| `gpsrOperatorSeller1P` | Nom : PHILIPS PERSONAL HEALTH FRANCE \| Adresse postale : 33 RUE DE VERDUN 92150… | Nom : De’Longhi Appliances S.r.l. \| Adresse postale : via Seitz, 47 31100 Trevi… | Nom : De’Longhi Appliances S.r.l. \| Adresse postale : via Seitz, 47 31100 Trevi… |
| `gpsrOperatorMarketplace3P` | Voir rubrique Infos vendeur / CGV & Politique de retour. | Voir rubrique Infos vendeur / CGV & Politique de retour. |  |
| `host` | www.cdiscount.com | www.cdiscount.com | www.cdiscount.com |
| `rowType` | product | product | product |
| `recordType` | product | product | product |
| `id` | 1000003677:phi1697530897996 | 1000023344:del8004399332164 | 1000003669:delbco2641 |
| `productId` | 1000003677:phi1697530897996 | 1000023344:del8004399332164 | 1000003669:delbco2641 |
| `strikedPrice` |  | 293.79 |  |

Extra product and seller details apply to top results only; seller phones and emails can be empty.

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
Use the OpenData MCP server to collect Cdiscount Products data. Request: Search words in French: cafetière. Return up to 20 rows (one row per entity) as a table with these columns: sku, categoryId, url, title, price, currency, rating, reviewCount, mpos, offerId. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Cdiscount Products (46 columns, one row per entity). Sort by price to compare products in the same search. Group by GTIN product number to compare matching items among top results. Sort by offer count to see which top products have more competing offers. Use only the values in the file and point out empty columns instead of guessing. Note: Extra product and seller details apply to top results only; seller phones and emails can be empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/cdiscount-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~cdiscount-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "ecouteurs", "sort": "priceAsc", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/cdiscount-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/cdiscount-scraper",
  "input": {
    "keyword": "{{Keyword}}",
    "sort": "priceAsc",
    "maxResults": 5
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Cdiscount?

Pay-per-event pricing: **$0.005 per start event** (per GB of memory, minimum one; $0.005 at the default **512 MB**), plus per-row charges including platform usage:

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

- `maxResults` applies per input (default 70, max 500; collected in parts of 70). All row types share the limit.
- Free plan: up to 200 rows per run, 10 runs of this Actor, **$5.00** monthly credit (~**1,666 rows** at `$0.003`).
- Set **Maximum cost per run** (`maxTotalChargeUsd`) to cap run spend.

Example: 50 rows on the Free plan at 512 MB costs `50 × $0.003 + $0.005 = $0.155`.

### Limitations

- Only cdiscount.com in France is covered, not the Belgian site, with up to 100,000 rows per order.
- Search words are used as typed, and English words are not translated.
- Merchant back offices and Cdiscount à Volonté member records are excluded, and nothing is bought or messaged for you.

- Only the French shopping catalog is covered; travel, mobile plans, insurance and seller administration are out of scope.
- Filters and sorting depend on the page type and what Cdiscount supports; listing pages do not always apply every filter.
- Listing detail collection is limited by `enrichLimit`; seller business contacts are not guaranteed.
- A limited result is not a complete inventory of sellers or offers.
- Prices and availability describe collection time, not a checkout quote; no currency conversion.
- Successful searches can return zero matching rows.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Cdiscount price list?**

Each row describes a product, with its brand, seller and product link. You can compare prices in EUR, star ratings and review counts. Top results add GTIN product numbers to match your catalog, availability and offer counts. Condition and published seller legal or contact details may be included and can be empty. The sample on this page shows the exact column names.

**What do I enter to order Cdiscount products?**

Enter a French search query, for example cafetière for coffee makers, and the number of rows. Optional: under Order of results, choose Lowest price first, Highest price first, Best sellers or Best rated; leave it empty for Cdiscount's own order.

**Does the Cdiscount file cover the Belgian site?**

No. The file covers the France country site, cdiscount.com, with prices in EUR. Merchant back offices and Cdiscount à Volonté member records are not collected; for the top results, rows can include the seller's legal details as Cdiscount publishes them, such as company name, SIRET number, phone number and email address; contacts can be empty. Marketplace offers change with merchant competition. Up to 100,000 rows per order.

**How can I see how many Cdiscount marketplace sellers offer a product?**

Order your French search, for example cafetière. For the top results, compare offer counts and seller names. Group by GTIN product number to match items and compare their prices before listing the same item yourself.

**When will my Cdiscount price list be delivered?**

The search results are collected after you order, so prices and offer counts are those Cdiscount shows at that time. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; the file is on your order page. If your query returns fewer products than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Cdiscount?**

This Actor collects public data. You are responsible for the site's terms and data-protection law. Processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows for one input. Matches, your spending limit and collection limits can reduce the delivered count.

**Why are some fields empty?**

Not every listing publishes every field. Detail collection defaults to one listing product; rows may lack barcodes, contacts or shipping details. Raise enrichLimit or use a product URL when they matter.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs returned Chinese labels. First-party rows are sold by CDISCOUNT ( sellerId 0 ); entity rows came from the seller's shop page. Field and row Earlier label (JSON-escaped) New value phones , emails , address , address.street , address.unit on third-party search rows "\u672a\u9a8c\u8bc1" not_on_list_page (search card has no seller contact; the seller shop page has it) Same fields on third-party detail rows "\u672a\u9a8c\u8bc1" not_verified (product page has no seller contact block; seller shop page not read) Same fields on first-party rows "\u672c\u7ad9\u65e0" not_verified (first-party seller has no seller shop page; contacts not read) phones , emails , address , address.street , address.country on entity rows; org on rows without a seller name "\u672a\u9a8c\u8bc1" not_verified ( ) geo , person , web on every row "\u672c\u7ad9\u65e0" not_verified ( ) enrich on listing rows past enrichLimit "\u914d\u989d\u8017\u5c3d" not_collected (quota exhausted)

**What is the difference between the GPSR fields and the seller contact fields?**

The GPSR fields come from the product page and describe the manufacturer or EU product-safety operator. phones , emails , address and siretNumber describe the marketplace seller from its /mpv- page; the two can name different companies.

**Is this an official Cdiscount API?**

No. This is an unofficial scraper, not affiliated with Cdiscount. It places no orders and accesses no private accounts.

## Related e-commerce sources

- [1688 Global Wholesale Products | Sellers, Prices & Sales](alibaba-1688-com.md)
- [Allegro Listings | Offers, Prices & Sellers](allegro-pl.md)
- [Amazon Search Results | ASIN, Price & Rank](amazon-com.md)
- [ASOS Fashion Products | Prices, Markdowns & Colourways](asos-com.md)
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
