# Shopee Products | Prices, Sold Counts & Star Ratings

**Shopee 商品｜价格、销量与星级评分**

E-commerce / 电商 · Source: shopee.sg · Full web page: [https://kaneliu120.github.io/datasets/shopee-com/](https://kaneliu120.github.io/datasets/shopee-com/)

A spreadsheet of public Shopee products related to your keyword in one regional market, with price, sold count, rating, shop and product links, collected after you order.

| | |
|---|---|
| Coverage | Shopee search suggestions, discover-feed listings, products and shop profiles across 11 regional markets, one row per entity. |
| Collection modes | Suggestions, Products, Discover & Shop |
| Markets (11) | Philippines, Singapore, Malaysia, Thailand, Taiwan, Vietnam, Indonesia, Brazil, Mexico, Colombia, Chile |
| Row contract | 1 row = 1 entity. Each row is one public Shopee product related to your Product search words. |
| Output fields | 10 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/shopee-search-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/shopee-search-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/shopee-search-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/shopee-search-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/shopee-com/openapi.json) |
| Apify Store | [Apify Actor shopee-search-scraper](https://apify.com/lentic_clockss/shopee-search-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/shopee-com/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/shopee-regional-products-suggestions-and-shops) |
| API.market | [API.market listing](https://api.market/store/opendata-best/shopee-products) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-shopee-com.opendata.best/s/shopee-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source shopee-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/shopee-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/shopee-search-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/shopee-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/shopee-com/](https://kaneliu120.github.io/datasets/shopee-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/shopee-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/shopee-products` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/shopee-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per public Shopee product related to the first search suggestion matching your words. Each order covers one keyword in one country site.

Titles, pictures and product links help you compare items. Prices use the market’s local currency. Sold counts and star ratings help you compare sales and customer feedback. Shop references and locations identify sellers. Details not displayed stay empty.

Coverage includes 11 country sites: Singapore, Malaysia, Philippines, Thailand, Vietnam, Indonesia, Taiwan, Brazil, Mexico, Colombia and Chile.

### What the file contains

- **Products and pictures.** You can see product titles and pictures and open the product and source-page links.
- **Prices and customer response.** You can compare local prices and currencies alongside sold counts and star ratings.
- **Shops and country sites.** You get shop references and locations, with the country site shown so you can separate markets.

### What does Shopee Scraper do?

Shopee Scraper collects public Shopee data for keyword, product, shop, brand and category research across all 11 Shopee markets. Each row is one suggestion, product card, shop profile, Mall brand, category or flash sale session. Suggestions are search signals, not product search results.

- **Suggestions**: enter `keyword` or `keywords` to receive suggested queries (plus optional category facets, shipping locations and search prefills via `includeFacets`).
- **Products**: provide a product seed (`itemUrl`, or `itemId` + `shopId`, or a keyword) to collect related product cards.
- **Discover**: collect product cards from a market's homepage feed.
- **Shop**: provide `shopUrl`, `shopId`, or `shopUsername` to collect its profile and available categories.
- **Official Mall brands (`mall_brands`)**: list official Shopee Mall brand shops (filterable by `keyword` or `categoryId`).
- **Categories (`categories`)**: extract the market category hierarchy across all 11 markets, including Colombia (`CO`) and Chile (`CL`).
- **Flash sales (`flash_sales`)**: collect live and upcoming flash sale session schedules with time windows and categories.

Choose `PH` (Philippines), `SG` (Singapore, default), `MY` (Malaysia), `TH` (Thailand), `TW` (Taiwan), `VN` (Vietnam), `ID` (Indonesia), `BR` (Brazil), `MX` (Mexico), `CO` (Colombia) or `CL` (Chile). When `itemUrl` or `shopUrl` is provided without `market`, the market is inferred automatically from the link domain. Available data varies by market and mode.

Optional filters, category trees and category details are off by default and add supporting information, not separately billed rows.

### What data can you extract from Shopee?

All row types include `rowType`, `id`, `title`, `market`, `keyword` and `captured_at`. The dataset schema defines every field; each row fills only its `rowType`'s fields plus Shopee metadata when present, and missing fields stay `null`. Examples illustrate field shapes, not verified offers.

#### Suggestions: `rowType="suggestion"`

| Field | Description | Example |
| --- | --- | --- |
| `query` | Suggested search text; also used as `title`. | `phone case clear` |
| `id` | Normalized query used to identify the row. | `phone case clear` |
| `rank` | Position among returned suggestions. | `1` |
| `market` | Selected market code. | `SG` |
| `item_id` | First linked product ID, if present. | `123456789` |
| `shop_id` | First linked shop ID, if present. | `1234567` |
| `product_url` | Link assembled from those IDs. | `https://shopee.sg/product/1234567/123456789` |
| `suggestion_item_ids` | Linked product IDs, capped at 50. | `["123456789"]` |
| `suggestion_shop_ids` | Linked shop IDs, capped at 50. | `["1234567"]` |
| `suggestion_images` | Linked image URLs, capped at 50. | `[]` |
| `suggestion_item_count` | Product-ID count before truncation. | `1` |
| `tracking` | Available ranking information. | `{"rank_score":0.2}` |
| `search_info` | Additional search information supplied by Shopee. | `{}` |

Suggestion rows leave `price`, `sold_text` and `rating_text` empty; a linked product ID carries no price or stock.

#### Products and discover: `rowType="product_listing"`

| Field | Description | Example |
| --- | --- | --- |
| `title` | Product name. | `Clear phone case` |
| `item_id` / `shop_id` | Product ID and seller shop ID. | `123456789` / `1234567` |
| `product_url` | Product page link. | `https://shopee.sg/product/1234567/123456789` |
| `price` / `currency_code` | Listed sell price and market currency (`null` if omitted). | `12.90` / `SGD` |
| `voucher_discounted_price` | New-buyer voucher price (`null` when absent). | `0.72` |
| `original_price` / `discount` | Pre-discount price and discount label when present. | `15.00` / `15%` |
| `price_min` / `price_max` | Lowest and highest listed prices when supplied. | `10.90` / `14.90` |
| `sold` / `monthly_sold` / `stock` | Sales and stock counts when present. | `120` / `25` / `40` |
| `rating_star` / `rating_count` | Aggregate rating and total rating count. | `4.8` / `52` |
| `shop_name` / `is_official_shop` | Shop name and Mall flag when supplied. | `Example Shop` / `true` |
| `images` / `tier_variations` | Product image URLs and variation data. | `[]` |
| `category_breadcrumb` / `global_cat` | Optional breadcrumb path and category ID. | `["Mobile & Gadgets"]` / `100011` |
| `product_key` / `discovery_source` | Stable market:shop:item key and feed source. | `SG:1234567:123456789` |

`price` never falls back to `strikethrough_price` or `original_price`. Missing values stay `null`, never invented.

#### Shops: `rowType="shop_profile"`

| Field | Description | Example |
| --- | --- | --- |
| `shop_id` / `username` | Shop ID and handle. | `1234567` / `example_shop` |
| `shop_name` / `description` | Shop display name (`title`) and public description. | `Example Shop` |
| `shop_url` | Storefront link. | `https://shopee.sg/shop/1234567` |
| `item_count` / `follower_count` | Reported product and follower counts. | `80` / `500` |
| `rating_star` / `response_rate` | Aggregate rating and response rate. | `4.9` / `95` |
| `shop_categories` / `mall_categories` | In-shop categories and optional Mall categories. | `[]` |
| `profileSource` | Profile source label (`shop_base_v2`). | `shop_base_v2` |

Rating breakdowns (`rating_good`, `rating_normal`, `rating_bad`) and `cancellation_rate` are included when present.

#### Mall brands: `rowType="mall_brand"`

| Field | Description | Example |
| --- | --- | --- |
| `shop_id` | Official Mall shop ID. | `142401765` |
| `brand_name` | Official brand display name; also used as `title`. | `Abbott Official Store` |
| `username` | Shop username. | `abbott_official` |
| `shop_url` | Storefront link. | `https://shopee.sg/abbott_official` |
| `logo` | Brand logo image URL. | `https://cf.shopee.sg/file/...` |
| `shop_collection_id` | Official Mall collection ID when present. | `12345` |

#### Categories: `rowType="category"`

| Field | Description | Example |
| --- | --- | --- |
| `catid` | Numeric Shopee category ID. | `11013247` |
| `parent_catid` | Parent category ID (`0` for root categories). | `0` |
| `display_name` | Localized category name; also used as `title`. | `Mobile & Gadgets` |
| `level` | Category tree depth (`1` = root, `2` = child). | `1` |
| `child_count` | Number of direct child categories. | `12` |
| `category_url` | Category link. | `https://shopee.sg/cat.11013247` |

#### Flash sale sessions: `rowType="flash_sale_session"`

| Field | Description | Example |
| --- | --- | --- |
| `promotion_id` | Flash sale session ID. | `40123456` |
| `name` | Session label; also used as `title`. | `12:00 Flash Sale` |
| `start_time_iso` | Session start time in UTC ISO-8601. | `2026-11-27T04:00:00+00:00` |
| `end_time_iso` | Session end time in UTC ISO-8601. | `2026-11-27T06:00:00+00:00` |
| `is_ongoing` | Whether the flash sale window is currently active. | `true` |
| `categories` | Session category entries (`catid`, `catname`). | `[]` |

When incremental monitoring (`incrementalMode`) is enabled, delivered rows also include `changeType` (`new`, `changed`, `unchanged`, or `expired`) and `previousValue` when a tracked metric changed.

### How to scrape Shopee

1. Open Shopee Scraper in Apify Console.
2. Fill a target field and select its `market`.
3. Set `limit` to `3` for a small first run.
4. Click **Start**.
5. Open the dataset and download rows, or read them through the API.

Empty input runs the form's example (`phone case`, `SG`, three suggestion rows) at normal charges. With `fetchMode: "auto"`, a product link or item ID selects products, a shop ID or username selects shop, and a keyword selects suggestions.

#### Suggestions
Enter one `keyword` or a `keywords` list. Each keyword gets its own `limit`, within the run's budget.

#### Products, Discover & Shop
- **Products**: enter `itemUrl`, `itemId` + `shopId`, or a `keyword` matching a Shopee suggestion.
- **Discover**: select `fetchMode: "discover"` and a market (homepage feed, no keyword required).
- **Shop**: enter `shopUrl`, `shopId`, or `shopUsername` to collect 1 profile row.
- **Mall brands, Categories & Flash sales**: set `fetchMode` to `"mall_brands"`, `"categories"`, or `"flash_sales"` with a `market` (optionally filter by `keyword` or `categoryId`). Categories work across all 11 markets including `CO` and `CL`.

### What you can do with it

- Sort by price within one currency to compare products.
- Compare sold counts and star ratings for similar items.
- Filter by shop location to compare sellers in the same area.

### Why use this Shopee scraper?

- **Pay per delivered row.** Row charges follow dataset output, plus a start fee.
- **Partial results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Distinct row types.** Suggestions never pose as zero-price products.
- **Inspect input decisions.** `INPUT_REPORT` explains how fields were read.
- **Several keywords per run.** Use one `keywords` list.
- **No proxy setup.** Nothing to configure.

This Actor writes rows after processing the inputs; an interruption before that write can leave no output.

## 中文说明

每条是一件与你填写的“商品搜索词”相关的 Shopee 公开商品。选择“Shopee 国家站”，即可比较当地价格、销量和星级评分，并查看店铺详情和商品链接。

你会得到一份文件，每条对应一件与首条匹配搜索建议相关的 Shopee 公开商品。每个订单覆盖一个国家站的一个关键词。

标题、图片和商品链接便于比较商品，价格使用该市场的当地币种。销量和星级评分便于比较销售情况和买家反馈，店铺编号和所在地用于识别卖家。未展示的详情保持为空。

覆盖 11 个国家站：新加坡、马来西亚、菲律宾、泰国、越南、印度尼西亚、中国台湾、巴西、墨西哥、哥伦比亚和智利。

- **商品与图片**：你可以查看商品标题和图片，并打开商品及来源页面链接。
- **价格与买家反应**：你可以结合销量和星级评分，比较当地价格和币种。
- **店铺与国家站**：你会得到店铺编号和所在地，并标明国家站，便于区分不同市场。

**用法**

- 在同一币种内按价格排序，比较商品。
- 比较相似商品的销量和星级评分。
- 按店铺所在地筛选，比较同一地区的卖家。

**限制**

- 每个订单对应一个关键词和国家站，使用首条匹配的搜索建议；没有匹配建议时返回空文件。
- 表单没有类目链接、排序方式或卖家详情查询选项。
- 不含卖家聊天、内部订单管理以及卖家电话或邮箱。
- 每个订单可选 1 至 100,000 条，但匹配结果可能较少；价格使用当地币种，未展示的详情保持为空。

## Input parameters

All 23 parameters of the Apify Actor `lentic_clockss/shopee-search-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `fetchMode` | Fetch mode | string | default `"auto"`; one of `auto`, `suggestions`, `products`, `discover`, `shop`, `mall_brands`, `categories`, `flash_sales` | What to fetch. Leave on Auto to infer from filled fields: a product link or item ID runs Products, a shop URL/ID/username runs Shop profile, a keyword runs Search suggestions. Discover, Official Mall brands, Categories, and Flash sales need no keyword. |
| `keyword` | Keyword | string | — | Search phrase for suggestions, product seed matching, or optional filtering in Mall brands and Categories modes. Discover, Flash sales, and Shop modes do not require a keyword. |
| `keywords` | Keywords | array | — | Optional list of search phrases. Each phrase can return up to limit rows; takes precedence over keyword. |
| `itemUrl` | Shopee product URL | string | — | Shopee product link, such as https://shopee.sg/product/ / or a link ending in -i. . . Automatically infers market when omitted. |
| `shopUrl` | Shopee shop URL | string | — | Shopee shop link, such as https://shopee.sg/abbott_official or https://shopee.sg/shop/142401765. Automatically infers market when omitted and runs Shop profile. |
| `itemId` | Item ID | string | — | Numeric Shopee item ID. Use together with Shop ID (or give itemUrl instead). Runs Products. |
| `shopId` | Shop ID | string | — | Numeric Shopee shop ID. On its own it runs Shop profile; together with Item ID it names a product seed. |
| `shopUsername` | Shop username | string | — | The shop's username (the path segment after the Shopee domain in the shop link). Directly queries shop profile. |
| `categoryId` | Category ID | string | — | Optional numeric Shopee category ID to filter Official Mall brands, Categories (by parent category), or Flash sale sessions. |
| `market` | Shopee market / country or region | string | default `"SG"`; one of `PH`, `SG`, `MY`, `TH`, `TW`, `VN`, `ID`, `BR`, `MX`, `CO`, `CL` | Shopee country or region to collect from. When omitted and itemUrl/shopUrl is supplied, inferred automatically from the link domain. Categories are available across all 11 markets including CO and CL. |
| `limit` | Rows per input | integer | 1–200 | Maximum rows per input, from 1 to 200; defaults to 70 when a target is supplied without a limit. Also accepts maxResults or maxItems; Free-plan users have a 200-row run cap and 10 runs of this Actor, subject to their maximum run charge. |
| `includeFilterConfig` | Include search filters | boolean | default `false` | In suggestions mode, include Shopee's search filter configuration in SEARCH_SIGNALS. |
| `includeCatTree` | Include category tree | boolean | default `false` | In suggestions mode, save the available market category tree to CATEGORY_TREE in the default key-value store. |
| `includeSearchFacet` | Include search facet | boolean | default `false` | In products mode, request category breadcrumbs for up to the first three rows. In shop mode, request the market-level Shopee Mall category list. |
| `includeFacets` | Include keyword facets & prefills | boolean | default `false` | In suggestions mode, also fetch category facet counts, shipping locations, and promoted search prefills into SEARCH_SIGNALS. |
| `exampleMode` | Example mode | boolean | default `false` | Run the schema's small example plan (at most 3 rows) instead of the given targets. |
| `resumeToken` | Resume token | string | — | Continuation token returned by an earlier discover or products run (nextResumeToken); continues from where that run stopped. |
| `discoverySource` | Discover source | string | default `"daily_discover"`; one of `auto`, `daily_discover`, `hot_picks_bfs` | Catalog face used by discover mode. |
| `incrementalMode` | Incremental monitoring mode | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Track entity changes across runs in a named key-value store. 'emitChanged' delivers only new and changed rows; 'newOnly' delivers only newly seen rows. Off by default. |
| `stateKey` | Incremental state key | string | — | Optional key identifying the saved state snapshot for incremental runs. Leave empty to derive automatically from target inputs. |
| `emitUnchanged` | Emit unchanged rows | boolean | default `false` | When incremental monitoring is active, also emit unchanged rows tagged with changeType='unchanged'. |
| `emitExpired` | Emit expired rows | boolean | default `false` | When incremental monitoring is active, emit rows that disappeared since the previous snapshot tagged with changeType='expired'. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keywords": [
    "phone case",
    "wireless earbuds"
  ],
  "market": "SG",
  "limit": 3
}
```

**Example input**

```json
{
  "fetchMode": "products",
  "itemUrl": "https://shopee.sg/product/1234567/123456789",
  "market": "SG",
  "limit": 3
}
```

**Example input**

```json
{
  "fetchMode": "discover",
  "market": "MY",
  "limit": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `title` | — |  |  |
| `price` | — |  |  |
| `currency` | — |  |  |
| `country` | — |  |  |
| `location` | — |  |  |
| `item_id` | — |  |  |
| `product_id` | — |  |  |
| `shop_id` | — |  |  |
| `product_url` | — |  |  |
| `source_url` | — |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/shopee-search-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `price` | 29.99 | 18.50 |
| `currency` | USD | USD |
| `country` | United States | United States |
| `location` | 12 Example Street, Austin, TX | 12 Example Street, Austin, TX |
| `item_id` | 10481234 | 20489901 |
| `product_id` | 10481234 | 20489901 |
| `shop_id` | 10481234 | 20489901 |
| `product_url` | https://www.shopee.sg/ip/10481234 | https://www.shopee.sg/ip/20489901 |
| `source_url` | https://www.shopee.sg/ip/10481234 | https://www.shopee.sg/ip/20489901 |

Prices use each market’s local currency, and details missing from the public listing stay empty.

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
Use the OpenData MCP server to collect Shopee Products data. Request: Product search words: phone case; Shopee country site: Singapore. Return up to 20 rows (one row per entity) as a table with these columns: title, price, currency, country, location, item_id, product_id, shop_id, product_url, source_url. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Shopee Products (10 columns, one row per entity). Sort by price within one currency to compare products. Compare sold counts and star ratings for similar items. Filter by shop location to compare sellers in the same area. Use only the values in the file and point out empty columns instead of guessing. Note: Prices use each market’s local currency, and details missing from the public listing stay empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/shopee-search-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~shopee-search-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keywords": ["phone case", "wireless earbuds"], "market": "SG", "limit": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/shopee-search-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/shopee-search-scraper",
  "input": {
    "keywords": [
      "phone case",
      "wireless earbuds"
    ],
    "market": "SG",
    "limit": 3,
    "keyword": "{{Keyword}}"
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

### How much does it cost to scrape Shopee?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of allocated memory, with a minimum of one event. At the default **1024 MB**, the start charge is **$0.005**. Platform usage is included in these prices.

| Apify plan | Start at 1024 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- All row types (`suggestion`, `product_listing`, `shop_profile`, `mall_brand`, `category`, `flash_sale_session`) share the same per-row price.
- A `shop` input returns 1 row (`1 × $0.003 + $0.005 = $0.008` on Free or Starter at 1024 MB). Other modes deliver up to `limit` rows per input.
- `limit` applies to each input, not the whole run; the default is 70 and the maximum 200.
- Free Apify plan users are capped at 200 rows per run and 10 lifetime runs of this Actor.
- Set **Maximum cost per run** (`maxTotalChargeUsd` in the API) to bound the run charge.
- Requested counts are ceilings; fewer available rows mean fewer row charges.
- The Apify Free plan includes **$5.00** in monthly usage credit.

Example: three keywords delivering 50 rows each produce 150 rows. On the Free plan at 1024 MB, the charge is `150 × $0.003 + $0.005 = $0.455`.

### Limitations

- Each order covers one keyword and country site, using the first matching search suggestion; no matching suggestion returns an empty file.
- Category links, sort order and seller detail lookups are not form options.
- Seller chat, internal order management and seller phone numbers or emails are excluded.
- You can order 1 to 100,000 rows, but fewer may match; prices use local currencies and undisplayed details stay empty.

- Only the 11 listed market codes are accepted; `CO` and `CL` support `categories` while retail recommendation/discover pools may be empty.
- Product cards are not full PDP records; prices, stock and ratings may be omitted by Shopee.
- Confirmed empty results succeed with zero rows and `emptyReason: "NO_MATCH"`.
- Linked suggestion lists are capped at 50 entries; product breadcrumbs cover up to three rows.

## FAQ

**What information is in the Shopee search results file?**

Each row describes a product with its title, picture and page link. You can compare prices in the country site’s local currency, sold counts and star ratings. Shop references and locations help you identify the seller. Details not shown in the public listing stay empty.

**Which Shopee markets can I choose, and how do I set the keyword?**

A search keyword is required, and you pick the Shopee country site: Singapore, Malaysia, Philippines, Thailand, Vietnam, Indonesia, Taiwan, Brazil, Mexico, Colombia or Chile. Each order covers one keyword in one market; category links, sort order and seller details are not options.

**Does the Shopee export include seller chats or phone numbers?**

No. The file covers public Shopee product listings across regional markets only: no seller chat, no internal order management, and no seller phone or email. Categories and currencies differ by site, so each price is in the currency of its market. You can order any whole number of rows from 1 to 100,000; fewer may match.

**Can I compare one keyword across Shopee Singapore and Malaysia?**

Yes: order the same keyword with the Shopee country site Singapore and again with Malaysia, and compare prices, sold counts and star ratings across the files. Each price uses its market’s currency, so convert before comparing. Country site details keep rows from different markets apart when you combine the files.

**How fast is a Shopee search results file delivered?**

The products are read from Shopee after you pay, and most orders arrive within 24–48 hours; delivery is guaranteed within 72 hours of payment. Prices and sold counts are as shown at that time. If the keyword returns fewer products than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Shopee?**

The Actor collects public data. You remain responsible for Shopee's terms and applicable data-protection law.

**Why did my run end as ABORTED?**

Timeouts no longer abort runs — they finish SUCCEEDED with partial rows and a nextCursor . ABORTED only occurs when manually aborted; use Abort gracefully to retain collected rows.

**How many results can I get?**

Up to 200 rows per input (1 row for shop mode). Free-plan users have a 200-row per-run cap and 10 lifetime runs.

**Why are some fields empty or null?**

Shopee omits some fields by mode and market (e.g. suggestions have no price; CO and CL have limited retail feeds while categories works on all 11 markets). Missing values stay null or empty, never invented.

**Can this collect private shop data or reviews?**

No. Only public storefront, suggestion, catalog, Mall brand, category and flash-sale schedule data is returned.

**Is this an official Shopee API?**

No. This is an independent Actor returning structured Shopee data through Apify.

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
- [Target Products | Prices, Ratings & Reviews](target-com.md)
- [Temu products | price and sold](temu-com.md)
- [TikTok Shop Products | Global Prices, Sales & Shops](tiktok-shop-com.md)
- [Walmart Product Cards | Price, Brand & Seller](walmart-com.md)
- [Watsons Products | PH HK TW TH Prices & Brands](watsons-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
