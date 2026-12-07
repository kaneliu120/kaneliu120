# Temu products | price and sold

**Temu 商品表｜价格与销量**

E-commerce / 电商 · Source: temu.com · Full web page: [https://kaneliu120.github.io/datasets/temu-com/](https://kaneliu120.github.io/datasets/temu-com/)

A spreadsheet of Temu products found through web search for your keyword and country site, with product links and, for the first rows, price, currency, rating and sold count from the product page, collected after you order.

| | |
|---|---|
| Coverage | Temu product listings, prices, ratings, sold counts, images and SKU variants across regional storefronts, one row per entity. |
| Collection modes | Auto (choose from your target) (`auto`), Home recommendations (`homeDiscover`), Keyword listings (temporarily unavailable) (`keywordSearch`), Channel listings (temporarily unavailable) (`channelSearch`), Category listings (`categorySearch`), Product details (`productDetail`), Regions, channels and categories (`regions`), Product pages (`seoPdp`), Product link discovery (`serpDiscover`), Alternative keyword search (`seoSearch`) |
| Row contract | 1 row = 1 entity. Each row is one public Temu product link found through web search for the Product to search for and Temu country site you choose. |
| Output fields | 76 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/temu-price-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/temu-price-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/temu-price-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/temu-price-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/temu-com/openapi.json) |
| Apify Store | [Apify Actor temu-scraper](https://apify.com/lentic_clockss/temu-scraper) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/temu-regional-products-prices-and-variants) |
| API.market | [API.market listing](https://api.market/store/opendata-best/temu-products) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source temu-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/temu-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/temu-price-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/temu-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/temu-com/](https://kaneliu120.github.io/datasets/temu-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/temu-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/temu-products` (API.market key required).

## Overview

You get a file with one row per public Temu product link found through web search for your keyword. Temu’s own search requires a signed-in account, so these are web-search results.

You can see the product’s position in web search and follow its link. For the first few rows, product pages add names, sale prices, currencies, ratings, review counts and displayed sold counts. Later rows can leave these details empty. Links found in saved web copies are marked and may no longer be on sale.

Coverage includes the 43 selectable Temu country sites.

### What the file contains

- **Product links and search order.** You get product references and links, with your search words and each product’s position in web search.
- **Prices and product details.** The first few rows add product names, sale prices and currencies from product pages, while later rows can leave them empty.
- **Feedback and saved pages.** The first few rows can add ratings, review counts and displayed sold counts, and links found in saved web copies are marked.

### What does Temu Scraper do?

Temu Scraper collects public product information from `temu.com` for price comparisons, assortment research and product monitoring. Each row represents one product, variant or catalog entry. Field availability depends on the page and mode; a discovered product link may have no price or title.

- **Products:** `seoPdp` accepts product URLs or IDs; `productDetail` is another explicit product-page mode.
- **Listings:** `categorySearch` and `homeDiscover` collect products from their respective pages. `keywordSearch` and `channelSearch` are temporarily unavailable.
- **Discovery:** `serpDiscover` finds product links; `seoSearch` collects search listings when available.
- **Catalog:** `regions` returns region, channel and category entries, not product offers.
- **Optional details:** `enrichDetails` adds available product-page fields (`images`, `videoUrl`, `categoryPath`, `rating`, `reviewCount`) to listing rows. It is off by default and has no extra per-field charge; rows are billed per delivered row.
- **Optional variants:** `expandVariants` is off by default. With `expandVariants: true`, each extra SKU row is billed at the same per-row price and shares the input's row limit.

### What data can you extract from Temu?

#### Product rows

These fields cover product pages and listings. `rowType` is `product`; `type` can distinguish a product page from a discovered listing. Examples illustrate the format, not current offers.

| Field | Description | Example |
| --- | --- | --- |
| `goodsId` | Temu product identifier | `601102486859949` |
| `title` | Product name, when available | `USB charging cable` |
| `url` | Product link | `https://www.temu.com/goods.html?goods_id=601102486859949` |
| `salePrice` | Sale price; number or string | `3.99` |
| `retailPrice` | Original price, when shown | `9.99` |
| `price` | Price on search listings or variants | `3.99` |
| `currency` | Currency reported with the price | `USD` |
| `image` | Main image URL | `https://example.com/product.jpg` |
| `images` | Available gallery image URLs | `[]` |
| `rating` | Aggregate product rating shown on the product page | `4.8` |
| `ratingValue` | Listing rating text | `4.8` |
| `reviewCount` | Aggregate review count shown on the product page; full review text is not returned | `1520` |
| `videoUrl` | Direct product video URL, when present | `https://example.com/product.mp4` |
| `detailImages` | Description image URLs, when present | `[]` |
| `breadcrumb` | Category path as a list | `["Appliances", "Ice Maker"]` |
| `categoryPath` | Category path as one formatted string | `Appliances > Ice Maker` |
| `categoryId` | Category identifier, when present | `2643` |
| `soldLabel` | Displayed sales label, not an exact total | `10k+ sold` |
| `soldQuantity` | Numeric sales signal, when supplied | `120` |
| `availability` | Reported availability | `InStock` |
| `mall` | Available seller name, ID and rating | `{}` |
| `degradedFrom` | Requested mode when fallback rows were returned | `categorySearch` |
| `archived` | `true` when the product link came from a public web archive, not from Temu during the run | `true` |
| `archivedAt` | Archive capture date of that link, when known | `2025-06-14` |
| `scrapedAt` | Collection timestamp in UTC | `2026-10-24T00:00:00+00:00` |

#### Variant rows

With `expandVariants: true`, `rowType` and `type` are `variant`. Rows also carry the parent product link, currency and available image.

| Field | Description | Example |
| --- | --- | --- |
| `skuId` | Variant identifier | `123456789` |
| `productId` | Parent product's `goodsId` | `601102486859949` |
| `productTitle` | Parent product name | `USB charging cable` |
| `attributes` | Available variant specifications | `{"Color": "Black"}` |
| `stock` | Stock count, when supplied | `5` |

#### Region rows

`rowType` is `region`.

| Field | Description | Example |
| --- | --- | --- |
| `code` | Region selection code | `us` |
| `name` | Region name | `United States` |
| `locale` | Catalog locale | `en_US` |

#### Channel rows

`rowType` is `channel`.

| Field | Description | Example |
| --- | --- | --- |
| `slug` | Channel selection value | `best-sellers` |
| `path` | Channel page path | `/channel/best-sellers.html` |

#### Category rows

`rowType` is `category`.

| Field | Description | Example |
| --- | --- | --- |
| `optId` | Category identifier | `2643` |
| `categoryId` | Category identifier matching `optId` | `2643` |
| `categorySlug` | Category URL name | `cables-adapters` |
| `level` | Category depth | `2` |

### How to scrape Temu

1. Open Temu Scraper in Apify Console.
2. Fill one target, such as `productUrl` or `query`. Clear the sample product URL when entering a different target.
3. Set `maxResults` to a small number, such as `3`.
4. Click **Start** and wait for the run to finish.
5. Download the dataset or read it through the API.

Empty input `{}` selects the sample product URL, `seoPdp`, region `us` and at most **1 row**; this example run is charged. With `mode: auto`, a filled target selects the matching mode. While `keywordSearch` is unavailable, keywords alone select `serpDiscover`; `INPUT_REPORT` notes the switch and any ignored fields.

#### Product pages: `seoPdp`

Enter `productUrl`, `goodsId` or a `goodsIds` array; a product URL next to `goodsIds` counts as one more product. Auto mode selects this mode for product targets.

#### Product details: `productDetail`

Select this mode explicitly and provide one product URL or goods ID.

#### Keyword listings: `keywordSearch` (temporarily unavailable)

Temu search results currently need a signed-in session. A `keywordSearch` run stops at once with an `INVALID_INPUT:` message and charges only the start fee. Use `serpDiscover` with the same `query`, or `seoPdp` with product IDs.

#### Categories: `categorySearch`

Provide a Temu `categoryUrl`, or use `optId` with `categorySlug`. A `categoryUrl` ending in `-o3-<ID>.html` fills an empty `optId`. `categoryId` is accepted as another name for `optId`. Category identifiers select this mode automatically.

#### Channels: `channelSearch` (temporarily unavailable)

Temu channel pages cannot be collected right now. A `channelSearch` run stops at once with an `INVALID_INPUT:` message and charges only the start fee. Use `homeDiscover` or `seoPdp` instead.

#### Home recommendations: `homeDiscover`

Select the mode explicitly and choose a region. Rows are products from Temu's home recommendation feed with title, price, image, sales label and rating where shown.

#### Catalog entries: `regions`

Select this mode for region, channel and category metadata. Regions appear first, so a small row limit can exclude channels and categories.

#### Product discovery: `serpDiscover`

Auto mode currently selects this for keywords; seed product IDs also work. Results may hold only an ID, URL and rank; enrichment may add details.

#### Alternative search: `seoSearch`

Select this mode with a query.

**No-target modes:** `homeDiscover` and `regions` run without a target; the `maxResults` you set applies.

**Archived links:** with `seoFallback`, some product links can come from a public web archive. Those rows carry `source` `wayback` or `cc-index`, `archived: true` and, when known, `archivedAt`; treat them as past listings.

### What you can do with it

- Sort by web-search position to compare which products appeared first.
- Filter out empty prices before comparing products in the same currency.
- Compare displayed sold counts for matching product references across repeat orders.

### Why use this Temu scraper?

- **Row-based pricing:** result charges apply to delivered rows, not pages tried.
- **Several inputs:** submit keyword or product-ID arrays rather than starting a run for each input.
- **Visible gaps:** unavailable fields can be empty or omitted instead of presented as confirmed values.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是按你选择的“要搜索的商品”和“Temu 国家站”，通过网页搜索找到的一个公开 Temu 商品链接。只有前几条会补充商品名称、价格和反馈。

你会得到一份文件，每条是按你的关键词通过网页搜索找到的一个公开 Temu 商品链接。Temu 自身搜索需要登录账户，因此这里提供的是网页搜索结果。

你可以查看商品在网页搜索中的位置，并打开链接。前几条会从商品页面补充名称、售价、币种、评分、评论数和显示的销量，后续记录的这些信息可能为空。从保存的网页副本中找到的链接会加上标记，这些商品可能已不再销售。

覆盖 43 个可选 Temu 国家站。

- **商品链接与搜索顺序**：你会得到商品参考信息和链接、搜索词，以及各商品在网页搜索中的位置。
- **价格与商品详情**：前几条会从商品页面补充名称、售价和币种，后续记录的这些信息可能为空。
- **反馈与保存的页面**：前几条可能补充评分、评论数和显示的销量，从保存的网页副本中找到的链接会加上标记。

**用法**

- 按网页搜索位置排序，比较哪些商品出现在前面。
- 先排除价格为空的记录，再比较同一币种的商品。
- 对照多次订单中相同的商品参考信息，比较显示的销量。

**限制**

- 只读取前几个商品页面，后续记录可能缺少名称、价格、币种、评分、评论数和销量。
- 共 43 个国家站，留空默认为“菲律宾”；不提供类目链接和排序筛选。
- 保存网页副本中的链接所指商品可能已不再销售；不含工厂名称、商家聊天、内部订单和私人联系方式。
- 可订购 1 至 100,000 条，但匹配条数可能较少；网页搜索结果不是 Temu 登录后的站内搜索结果。

## Input parameters

All 32 parameters of the Apify Actor `lentic_clockss/temu-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `homeDiscover`, `keywordSearch`, `channelSearch`, `categorySearch`, `productDetail`, `regions`, `seoPdp`, `serpDiscover`, `seoSearch` | Auto selects a mode from the product, category or keyword target you enter; keywords run serpDiscover while keywordSearch is temporarily unavailable. Choose homeDiscover or regions explicitly; they need no target. Selecting keywordSearch or channelSearch, both temporarily unavailable, stops the run at once without charging results: use serpDiscover for keywords, homeDiscover for live products, or seoPdp with product IDs. |
| `productUrl` | Product URL | string | — | A Temu product link containing goods_id= or -g- .html. Clear the sample link when searching by keyword or category. Next to goodsIds, a link you entered is collected as one more product ID; the untouched sample link is ignored. |
| `goodsIds` | Goods IDs (batch) | array | — | Product IDs to collect with seoPdp, or seed product IDs for serpDiscover. Each ID has its own maxResults allowance. |
| `goodsId` | Goods ID | string | — | The numeric product ID from a Temu product link, such as 601102486859949. |
| `keywords` | Keywords (batch) | array | — | Search phrases to collect in the selected search mode. maxResults applies separately to each phrase. |
| `query` | Search query | string | — | One search phrase for serpDiscover or seoSearch. keywordSearch is temporarily unavailable. |
| `keyword` | Keyword (alias) | string | — | Alternative field name for query. |
| `categoryUrl` | Category URL | string | — | A full Temu category link containing -o3- .html. |
| `categorySlug` | Category slug | string | — | The category name from its URL, such as cables-adapters. Use it with optId when you know both. |
| `optId` | Category ID | string | — | Category identifier from its Temu URL, such as 2643 for cables-adapters. |
| `catId` | Category ID (alternative field) | string | — | Alternative field name for optId. |
| `bucket` | Catalog group | string | — | Catalog group for selecting a category or filtering category metadata in regions mode. |
| `region` | Region path code | string | — | Temu region code, such as us, uk, de, fr, au or ph. The Actor uses us when no region is entered; availability can vary by mode. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Maximum rows per keyword, product ID or single target; product and variant rows share the allowance. Default 70, collected in parts of 70 for larger requests, subject to the spending limit and Free-plan limits of 200 rows per run and 10 runs; no-target example runs use a one-row cap. |
| `channel` | Channel slug | string | one of ``, `best-sellers`, `full-star`, `new-in`, `lightning-deals`, `clearance` | Channel for channelSearch, which is temporarily unavailable. Use homeDiscover for live products or seoPdp instead. |
| `sort` | Sort | string | — | Requested listing order: default, sales, new, price_asc, price_desc or rating. The source may not honor every sort option. |
| `minPrice` | Min price | number | — | Requested minimum listing price. Filtering depends on the source page. |
| `maxPrice` | Max price | number | — | Requested maximum listing price. Filtering depends on the source page. |
| `refine` | Additional filter | string | — | A known Temu filter string. Leave empty if you do not have one. |
| `currency` | Currency hint | string | — | Optional currency hint, such as USD, PHP or EUR. It does not convert prices or guarantee that the source uses this currency. |
| `browseCountry` | Country (alternative field) | string | — | Country selection used instead of region when supplied. For example, US selects us, GB selects uk, and PH selects ph. |
| `expandVariants` | Expand product variants | boolean | default `false` | Return available SKU variants as separately billed rows after their parent product. Off by default; product and variant rows share maxResults. |
| `enrichDetails` | Add product details | boolean | default `false` | Add available product-page details to listing or discovery rows, up to enrichLimit. Off by default; missing details remain empty or absent. |
| `enrichLimit` | Enrich limit | integer | default `3`; 0–50 | Maximum number of collected listings to enrich when enrichDetails is enabled. |
| `page` | Start page | integer | default `1`; 1–100 | Starting page for keyword, channel or category listings, counted from 1. |
| `maxPages` | Max pages | integer | default `1`; 1–20 | Maximum number of listing pages or home recommendation batches to request. The row allowance can stop collection earlier. |
| `cursor` | Continuation cursor | string | — | Paste nextCursor from an earlier run's RUN_SUMMARY as it is, with the same input, to continue that run. A run that stopped at its time limit gives a cursor starting with cp1. (valid for 6 hours, usable once); Temu's own page cursor is pasted as its JSON text. |
| `pageRetry` | Page retry | integer | default `2`; 1–5 | Retry limit when a requested page is unavailable or empty. Retries do not guarantee results. |
| `seoFallback` | Allow alternative snapshots | boolean | default `true` | Allow alternative product snapshots when a listing or product-page request fails. Such rows include degradedFrom and are not guaranteed current catalog data. |
| `offlineCorpus` | Include archived product links | boolean | default `false` | For serpDiscover, also look for product links in public web archives. Archived links may be stale; off by default. |
| `browserCountryPin` | Developer test option | string | — | Leave empty. Used only by the developer for testing. |
| `workerBaseUrl` | Developer test URL | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "mode": "seoPdp",
  "goodsIds": [
    "601102486859949"
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "productDetail",
  "goodsId": "601102486859949",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "serpDiscover",
  "query": "usb cable",
  "region": "us",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `type` | string \| null |  | Kind of row: product or productDetail for products, listing for discovered links, and variant for SKU variants. Regions mode returns region, channel and category rows. Other values identify catalog or contact records where available. |
| `source` | string \| null |  | Source label identifying where the row was found. |
| `sourceSurface` | string \| null |  |  |
| `mode` | string \| null |  |  |
| `goodsId` | string \| null |  | Temu product identifier from a product link. |
| `id` | string \| null |  | Unique row identifier: the goodsId for products or sku: for variants. |
| `skuId` | string \| null |  | SKU identifier on a variant row. |
| `skuCount` | integer \| null |  | Number of available variants summarized on a product row, when supplied. |
| `skuMinPrice` | number \| null |  | Lowest available variant price summarized on a product row. |
| `skuMaxPrice` | number \| null |  | Highest available variant price summarized on a product row. |
| `productId` | string \| null |  | Parent product goodsId on a variant row. |
| `productTitle` | string \| null |  | Parent product title on a variant row. |
| `productUrl` | string \| null |  |  |
| `title` | string \| null |  |  |
| `titleMasked` | boolean \| null |  | True when the source page starred out words of the title and no clean title was available. |
| `description` | string \| null |  | Available product description; may be shortened. |
| `price` | number \| string \| null |  | Price on alternative search listings or variant rows. Other product rows may use salePrice. |
| `salePrice` | number \| string \| null |  | Product sale price, represented as a number or string depending on the source. |
| `retailPrice` | number \| string \| null |  | Original or crossed-out product price, when shown. |
| `priceText` | string \| null |  | Displayed price text, such as $12.34. |
| `linePrice` | number \| string \| null |  | Original or crossed-out variant price, when shown. |
| `linePriceText` | string \| null |  | Displayed original variant price text. |
| `stock` | integer \| string \| null |  | Available stock count on a variant row, when supplied. |
| `currency` | string \| null |  |  |
| `region` | string \| null |  |  |
| `host` | string \| null |  |  |
| `url` | string \| null |  |  |
| `image` | string \| null |  |  |
| `images` | array \| null |  | Available product gallery image URLs. |
| `detailImages` | array \| null |  | Image URLs from the product description section. |
| `badges` | array \| null |  | Displayed labels, such as Top pick or Free shipping. |
| `brand` | string \| null |  | Product brand name, when supplied. |
| `rating` | number \| string \| null |  | Product-page aggregate rating, when supplied. |
| `ratingValue` | string \| null |  | Rating text shown on a listing, such as 4.8. |
| `reviewCount` | integer \| string \| null |  | Number of product reviews reported by the page. |
| `availability` | string \| null |  |  |
| `availabilityConflict` | boolean \| null |  | True when the page contains conflicting availability signals. |
| `availabilityRaw` | integer \| string \| null |  | Original availability code when no standard label is recognized. |
| `goodsStatus` | integer \| null |  | Source product status code: 7 indicates a removed or sold-out item, and 8 indicates an on-sale status; consult availability for stock information. |
| `statusExplain` | string \| null |  | Source availability explanation, such as NO_QUANTITY or SOLD_OUT. |
| `soldQuantity` | integer \| null |  | Numeric sales signal reported by the product page. |
| `soldTip` | string \| null |  | Displayed sales message from the product page. |
| `soldLabel` | string \| null |  | Displayed listing sales label, such as 5.2k sold; not an exact sales total. |
| `salesNum` | integer \| null |  | Numeric sales signal from an alternative search listing. |
| `salesTip` | string \| null |  | Displayed sales message from an alternative search listing. |
| `mallId` | string \| integer \| null |  | Seller or store identifier, when supplied. |
| `mall` | object \| null |  | Available seller details, including its ID, name, rating, logo and product count. |
| `specs` | array \| object \| null |  | Available product specifications. |
| `categoryIds` | array \| null |  |  |
| `breadcrumb` | array \| null |  | Category names in the product navigation path. |
| `rowType` | string \| null |  | Logical row category such as product, variant, region, channel, category or home_module. |
| `videoUrl` | string \| null |  | Direct product video URL when supplied in structured page metadata. |
| `video` | object \| null |  | Structured product video metadata (url, thumbnailUrl, name, uploadDate) when supplied. |
| `categoryId` | string \| null |  | Category identifier (for example the numeric -o3- ID on category pages or leaf product category ID). |
| `optId` | string \| null |  | Temu category option identifier. |
| `categoryPath` | string \| null |  | Joined category breadcrumb path, such as Appliances > Ice Maker. |
| `attributes` | object \| array \| string \| null |  | Available variant specifications, such as color or size. |
| `skuList` | array \| null |  | Variant details when supplied as a list. Normal Actor output uses separate variant rows when expandVariants is enabled. |
| `skus` | array \| null |  | Variant details when supplied as a list. Normal Actor output uses separate variant rows when expandVariants is enabled. |
| `query` | string \| null |  | Search phrase associated with a discovered listing. |
| `page` | integer \| null |  |  |
| `rank` | integer \| null |  | Position within the collected listing batch, counted from 1. |
| `position` | integer \| null |  | Alternative listing position field; rank is the preferred field when present. |
| `enriched` | boolean \| null |  | True when additional product-page details were added successfully. |
| `pdp` | object \| null |  | Available product details added to a listing, including prices, images, seller ID and description. |
| `parseError` | string \| null |  | Page-reading problem; error_page indicates a product error page. |
| `degradedFrom` | string \| null |  | Originally requested mode when seoFallback returns alternative snapshots instead. |
| `archived` | boolean \| null |  | True when the product link came from a public web archive (source cc-index or wayback), not from Temu during this run. |
| `archivedAt` | string \| null |  | Archive capture date (YYYY-MM-DD) of an archived product link, when the archive reports it. |
| `email` | string \| null |  | Public Temu contact email when present in a contact record. |
| `chatLink` | string \| null |  | Contact chat link, which may require login to open. |
| `offices` | array \| null |  | Office addresses included in contact records. |
| `officeCount` | integer \| null |  | Number of office addresses in a contact record. |
| `localInfo` | object \| null |  | Region, language and currency information in a contact record. |
| `contactInfo` | object \| null |  | Available public contact information in a contact record. |
| `scrapedAt` | string \| null |  | Collection timestamp in ISO 8601 format, in UTC. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/temu-price-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `goodsId` | 10481234 | 20489901 |
| `url` | https://www.temu.com/ip/10481234 | https://www.temu.com/ip/20489901 |
| `productUrl` | https://www.temu.com/ip/10481234 | https://www.temu.com/ip/20489901 |
| `salePrice` | $29.99 | $18.50 |
| `currency` | USD | USD |
| `id` | 10481234 | 20489901 |
| `retailPrice` | $29.99 | $18.50 |
| `ratingValue` | 4.6 | 4.4 |
| `mode` | product | product |

Only the first few rows get product-page details; links found in saved web copies may no longer be on sale.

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
Use the OpenData MCP server to collect Temu products data. Request: Product to search for: led strip lights; Temu country site: United States. Return up to 20 rows (one row per entity) as a table with these columns: title, goodsId, url, productUrl, salePrice, currency, id, retailPrice, ratingValue, mode. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Temu products (10 columns, one row per entity). Sort by web-search position to compare which products appeared first. Filter out empty prices before comparing products in the same currency. Compare displayed sold counts for matching product references across repeat orders. Use only the values in the file and point out empty columns instead of guessing. Note: Only the first few rows get product-page details; links found in saved web copies may no longer be on sale.
```

## n8n, Clay and Make

All three run `lentic_clockss/temu-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~temu-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "seoPdp", "goodsIds": ["601102486859949"], "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/temu-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/temu-scraper",
  "input": {
    "mode": "seoPdp",
    "goodsIds": [
      "601102486859949"
    ],
    "maxResults": 3,
    "productUrl": "{{Product URL}}"
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).

### How much does it cost to scrape Temu?

The Actor uses pay-per-event pricing: **$0.005 per start event**, plus the price of each delivered row. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |

Platinum and Diamond have the same row price as Business. Start billing is one event per GB of allocated memory, with a minimum of one event. At the default **128 MB**, a start costs **$0.005**.

`maxResults` defaults to `70` per input; larger values are collected in parts of 70. Product and variant rows share that allowance. Free-plan runs are limited to **200 rows per run and 10 runs** of this Actor.

The whole run is limited by **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: three keywords delivering 50 rows each produce 150 rows. On the Free plan, with one start at 128 MB, the event cost is `150 × $0.003 + $0.005 = $0.455`. Undelivered rows are not billed.

### Limitations

- Only the first few product pages are read; later rows can lack names, prices, currencies, ratings, reviews and sold counts.
- The 43 country sites default to Philippines when left empty; category links and sort filters are not offered.
- Links from saved web copies may no longer be on sale; factory names, merchant chats, internal orders and private contacts are excluded.
- You can order 1 to 100,000 rows, but fewer may match, and web-search results are not Temu’s signed-in search.

- A listed market or mode does not guarantee successful collection on every run.
- Sort and price filters are requests to the source, not guaranteed post-filtering.
- `seoSearch` is availability-dependent; discovery and archived links may be stale.

#### Published robots.txt directives

These are the rules Temu publishes, recorded as observed facts only:

- `www.temu.com/robots.txt` lists `Disallow` rules for `/s/`, `/w/`, `/m/`, `/k/` and account and checkout paths for the search and AI crawlers it names.
- `api.temu.com/robots.txt` lists `User-agent: *` with `Disallow: /`.

## FAQ

**What information is in the Temu price list file?**

Each row describes a product link and its position in web search for your keyword. The first few product pages add names, sale prices and currencies, plus ratings, review counts and sold-count wording. Later rows can lack these details. Product references help you match items across files, and links from saved web copies are marked.

**How do I set the keyword and country for a Temu export?**

Enter a search keyword in Product to search for, for example led strip lights, and choose one of the 43 options under Temu country site, for example United States; left empty, the Philippines is used. Then choose the number of rows; category links and sort filters are not offered on the form.

**Does a Temu file include factory names or merchant chats?**

No. It holds public Temu product links found through web search only: no factory names, internal orders, merchant private chats, phone numbers or emails. Sold volume and prices are as shown on the page at collection time. You choose a whole number of rows from 1 to 100,000, and fewer may match the keyword.

**Can I track Temu sold counts for low-priced items?**

Yes. Order the same search term again and match products by their product reference to compare displayed sold counts. For rows with product-page details, compare sale prices and sold-count labels to find lower-priced items with higher sales. Web-search positions show how high each product appeared at collection time.

**When does a Temu price file arrive after payment?**

Most Temu files arrive within 24–48 hours of payment, and delivery is guaranteed within 72 hours. The search is run after you pay, so prices, ranks and sold counts show that moment; rows marked as coming from an archive were found in saved web-archive copies and may no longer be on sale. If the search yields fewer products than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Temu?**

Use public data responsibly. You are responsible for checking Temu's terms and applicable data-protection law; processing personal data needs a lawful basis. This independent tool is not affiliated with Temu.

**Why did my run end as ABORTED?**

ABORTED means the run was aborted; a run that reaches its timeout ends SUCCEEDED with partial results. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxResults allows up to 500 per input, subject to available rows, page limits and the run's spending limit. Free-plan runs stop at 200 rows. No-target example runs currently use a one-row cap.

**Why are some fields empty?**

Pages expose different information. Discovery may return a link without a title or price, and sold-out products may lack prices.

**Can I collect every variant?**

Set expandVariants: true . Only variants found in product details are returned, within the shared row limit. Goods-ID lookups often lack variants; RUN_SUMMARY warnings then show variants_unavailable: .

**Does selecting a region guarantee local prices?**

No. Regional availability varies. Check the returned currency and source before comparing prices.

**Why do rows contain `degradedFrom`?**

The requested page failed and seoFallback returned alternative snapshots. They are not guaranteed current catalog data. Set seoFallback: false to turn it off.

## Related e-commerce sources

- [1688 Global Wholesale Products | Sellers, Prices & Sales](alibaba-1688-com.md)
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
- [TikTok Shop Products | Global Prices, Sales & Shops](tiktok-shop-com.md)
- [Walmart Product Cards | Price, Brand & Seller](walmart-com.md)
- [Watsons Products | PH HK TW TH Prices & Brands](watsons-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
