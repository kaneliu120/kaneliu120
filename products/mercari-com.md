# Mercari Japan Listings | Secondhand & New Item Prices

**Mercari 日本商品表｜二手与新品价格**

E-commerce / 电商 · Source: jp.mercari.com · Full web page: [https://kaneliu120.github.io/datasets/mercari-com/](https://kaneliu120.github.io/datasets/mercari-com/)

A spreadsheet of secondhand and new items listed on Mercari Japan for your search, with yen prices, brands, seller IDs and item links, collected after you order.

| | |
|---|---|
| Coverage | Mercari Japan listings, JPY prices, images, item details, seller profiles, categories and search facets, one row per entity. |
| Collection modes | Auto (choose from your target fields) (`auto`), Keyword search (`search`), Category listings (`category`), Brand listings (`brand`), Single item details (`item`), Seller profile and listings (`seller`), Category tree (`categories`), Suggested search filters (`facets`) |
| Row contract | 1 row = 1 entity. Each row is one public Mercari Japan item, with prices and details to compare new and used goods. |
| Output fields | 29 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/mercari-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/mercari-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/mercari-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/mercari-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/mercari-com/openapi.json) |
| Apify Store | [Apify Actor mercari-scraper](https://apify.com/lentic_clockss/mercari-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/mercari-com/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/mercari-japan-listings-and-sellers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/mercari-japan) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-mercari-com.opendata.best/s/mercari-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source mercari-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/mercari-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/mercari-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/mercari-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/mercari-com/](https://kaneliu120.github.io/datasets/mercari-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/mercari-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/mercari-japan` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/mercari-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per item, read from public Mercari Japan listings without needing a Mercari account.

You can see item titles and photos, with brands and category references if published. You can compare prices in Japanese yen and whether items are on sale or sold, with links to review each listing. You get seller and item reference numbers to group listings, but not seller names, profile links, phones or emails.

Coverage is public listings on Mercari Japan at jp.mercari.com.

### What the file contains

- **Items and photos.** You can see item titles and photos, with brands and category references if published.
- **Prices and listing status.** You can compare prices in Japanese yen and whether items are on sale or sold, with links to review each listing.
- **Seller and item references.** You get seller and item reference numbers to group listings, but not seller names, profile links, phones or emails.

### What does Mercari Scraper do?

Mercari Scraper collects public data from `jp.mercari.com` for price tracking, resale research and catalog analysis. It covers Japan, not Mercari US. This is an unofficial tool, not affiliated with Mercari.

- **Search, category and brand:** collect item rows matching keywords or IDs.
- **Item:** retrieve one listing by `itemId`.
- **Seller:** retrieve a profile row followed by available item rows. Both count toward the same limit and have the same row price.
- **Categories:** collect category names, IDs and hierarchy.
- **Facets:** collect suggested search-filter rows, not products.
- **Optional details:** `enrichDetails` adds fields to existing search, category and brand rows. It is off by default and does not create extra billed rows.

### What data can you extract from Mercari?

Fields vary by mode and source availability. `recordType` distinguishes `item`, `seller`, `category` and `facet` rows. Missing values can be absent or `null`; examples below illustrate the format, not a fresh collection.

#### Item rows

| Field | Description | Example |
| --- | --- | --- |
| `itemId` | Listing identifier | `m60491956645` |
| `title` | Listing title | `Kindle Paperwhite` |
| `url` | Listing link | `https://jp.mercari.com/item/m60491956645` |
| `price` | Listed price | `8500` |
| `currency` | Price currency | `JPY` |
| `status` | Listing state | `on_sale` |
| `itemType` | Marketplace listing type | `mercari` |
| `imageUrl` | Main image | `https://example.com/item.jpg` |
| `images` | Image links, up to 50 | `["https://example.com/item.jpg"]` |
| `brand` | Brand name | `Apple` |
| `brandId` | Brand identifier | `3272` |
| `categoryId` | Category identifier | `7` |
| `categoryPath` | Available category names | `["Electronics", "Phones"]` |
| `sellerId` | Seller identifier | `123456789` |
| `sellerName` | Public display name | `Jane Doe` |
| `description` | Item description from details | `Used device with charging cable` |
| `shippingIncluded` | Whether shipping is included | `true` |
| `shippingFee` | Shipping label, not a numeric fee | `送料込み` |
| `itemConditionId` | Condition identifier | `1` |
| `numLikes` | Likes reported in details | `12` |
| `numComments` | Comment count, not comment text | `2` |
| `enriched` | Whether optional details succeeded | `true` |
| `scrapedAt` | Collection timestamp | `2026-10-24T03:00:00+00:00` |

#### Seller rows

| Field | Description | Example |
| --- | --- | --- |
| `sellerId` | Seller identifier | `123456789` |
| `sellerName` | Public display name | `Jane Doe` |
| `url` | Profile link | `https://jp.mercari.com/user/profile/123456789` |
| `introduction` | Public profile text | `Secondhand books and electronics` |
| `numSellItems` | Source-reported item count | `25` |
| `listingCount` | Listing rows collected in this portion, not lifetime total | `4` |
| `ratings` | Available rating counts | `{"good": 20, "normal": 0, "bad": 0}` |
| `followerCount` | Public follower count | `10` |
| `identityVerified` | Source-provided verification signal | `true` |
| `badges` | Available profile badges | `["official"]` |

#### Category rows

| Field | Description | Example |
| --- | --- | --- |
| `categoryId` | Category identifier | `7` |
| `name` | Category name | `スマートフォン本体` |
| `url` | Category search link | `https://jp.mercari.com/search?category_id=7` |
| `depth` | Hierarchy depth, starting at 1 | `3` |
| `nodeType` | Hierarchy position | `leaf` |
| `parentId` | Parent category identifier | `100` |
| `level` | Source level, starting at 0 | `2` |
| `rootCategoryId` | Top-level category identifier | `1` |
| `rootCategoryName` | Top-level category name | `Electronics` |
| `hasChild` | Whether child categories exist | `false` |

#### Facet rows

| Field | Description | Example |
| --- | --- | --- |
| `facetId` | Opaque filter identifier | `example-facet-id` |
| `parentFacetId` | Parent filter identifier | `null` |
| `searchableValue` | Filter name or value | `category_id` |
| `displayNames` | Labels by language | `{"ja": "カテゴリー"}` |
| `leaf` | Whether the filter has no children | `false` |
| `selected` | Whether the filter is selected | `false` |
| `selectedState` | Source selection state | `null` |
| `metadata` | Additional filter information | `null` |
| `searchableValueTypes` | Source value-type labels | `[]` |
| `recordType` | Identifies filter rows | `facet` |

### How to scrape Mercari

1. Open Mercari Scraper in Apify Console.
2. Fill one target field, such as `keyword`. Clear the example keyword when using an ID instead.
3. Set `maxResults` to 5 for a first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download rows or read them through the API.

Empty input starts a `kindle` example search using the form prefill, capped at 10 rows. The form prefills `maxResults` with 3. This is a billed run, not a free preview. With `mode: "auto"`, filling one target field selects its mode.

#### Search

Use `keyword` for one search or `searchQueries` for several. A nonempty `searchQueries` list replaces `keyword`. Add `categoryId` or `brandId` to narrow a keyword search.

#### Category

Set `categoryId` alone to list that category. Use `categories` mode first if you need IDs rather than guessing them.

#### Brand

Set `brandId` alone to list its items. This is not a brand-directory export.

#### Item

Set `itemId` to the identifier after `/item/` in a Mercari Japan URL. Item mode returns details for one item, not related products.

#### Seller

Set `sellerId` from a profile URL. With `maxResults: 1`, the profile uses the allowance; choose a larger limit to include listings.

#### Categories

Choose `mode: "categories"` explicitly. No target is required. `taxonomyDepth` selects depth 1–4, with 3 as the default; `maxResults` limits returned category rows.

#### Facets

Choose `mode: "facets"` with a `keyword`, `categoryId` or `brandId`. Results describe suggested filters rather than matching listings.

#### URLs and conflicting targets

`startUrls` accepts search, item, seller and category-tree URLs. The URL path determines what is collected. A category or brand search URL without `keyword=` lists that page; to narrow it, put the keyword in the URL.

Automatic target priority is `startUrls`, `itemId`, `sellerId`, `searchQueries`, `keyword`, `categoryId`, then `brandId`. Do not mix unrelated targets; ignored fields appear in `INPUT_REPORT`.

### What you can do with it

- Sort by price to compare asking prices for the same kind of item.
- Group by seller reference number to compare listings from one seller.
- Compare separate files for new and used items to review price differences.

### Why use this Mercari scraper?

- **Pay for delivered rows:** result charges correspond to dataset rows, not attempted pages.
- **Keep partial results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand missing data:** unavailable fields stay absent or empty rather than being invented.
- **Process several inputs:** use `searchQueries` or `startUrls`, with a separate allowance for each input.
- **Avoid extra setup:** you do not need to set up proxies.

## 中文说明

每条是 Mercari 日本站的一件公开商品，可通过价格和详情比较新旧商品。填写“搜索词”或“Mercari 品牌编号”，还可选择“挂牌状态”“商品成色”和“排序方式”。

你会得到一份文件，每条是一件商品，来自 Mercari 日本站的公开商品信息，无需 Mercari 账户。

你可以查看商品标题、照片，以及已公布的品牌和类别编号；比较日元价格和商品是在售还是已售，并通过链接查看每件商品。文件包含卖家及商品编号，方便将商品分组，但不含卖家姓名、个人主页链接、电话或邮箱。

覆盖范围为 jp.mercari.com 上 Mercari 日本站的公开商品信息。

- **商品与照片**：可查看商品标题、照片，以及已公布的品牌和类别编号。
- **价格与挂牌状态**：可比较日元价格，查看商品是在售还是已售，并通过链接查看每件商品。
- **卖家与商品编号**：包含卖家和商品编号，方便分组，但不含卖家姓名、个人主页链接、电话或邮箱。

**用法**

- 按价格排序，比较同类商品的卖家要价。
- 按卖家编号分组，比较同一卖家的商品。
- 比较分别订购的新旧商品文件，了解价格差异。

**限制**

- 仅覆盖 jp.mercari.com 的 Mercari 日本站，不含美国站。
- “Mercari 品牌编号”须填写品牌页面地址中的数字，不能填品牌名。
- “挂牌状态”留空则返回在售商品，“排序方式”留空则使用“推荐”；未公开信息会留空。
- 不含私聊和完整评价讨论，也不会代购或代竞价；可订购 1 到 100,000 条，但匹配条数可能更少。

## Input parameters

All 21 parameters of the Apify Actor `lentic_clockss/mercari-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `category`, `brand`, `item`, `seller`, `categories`, `facets` | Choose what to collect, or leave auto to select a mode from your target fields. Select categories or facets explicitly; seller mode returns a profile row and available listing rows within the same limit. |
| `keyword` | Search keyword | string | — | Enter a search word or phrase, such as kindle; use Japanese product names when appropriate. Empty input starts a billed kindle example search capped at 10 rows. |
| `searchQueries` | Search queries | array | — | Enter a list of search words or phrases. A nonempty list replaces keyword, and each query has its own maxResults allowance. |
| `startUrls` | Start URLs | array | — | Enter Mercari Japan search, item, seller profile or category-tree URLs. A category or brand search URL without keyword= lists that page without applying the separate keyword field. |
| `itemId` | Item ID | string | — | Enter one item ID, such as m60491956645, from the end of a Mercari Japan item URL. |
| `sellerId` | Seller / user ID | string | — | Enter the numeric seller ID from the end of a Mercari Japan user/profile URL. |
| `categoryId` | Category ID | string | — | Enter a Mercari category ID. Alone it selects category listings; with a keyword it narrows the search to that category. |
| `brandId` | Brand ID | string | — | Enter a Mercari brand ID. Alone it selects brand listings; with a keyword it narrows the search to that brand. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Maximum rows per input, from 1 to 500; default 70, with larger allowances collected in parts of at most 70. All row types count, the run stops at your maximum total charge, and the Free plan allows 10 runs with at most 200 rows per run. |
| `sort` | Sort | string | default `"recommended"`; one of `recommended`, `created_time_desc`, `price_asc` | Choose recommended order, newest first or lowest price first for listing searches. |
| `status` | Listing status | string | — | Filter listing searches by status, such as on_sale or sold_out. Leave empty to avoid selecting a status. |
| `priceMin` | Min price (JPY) | number | — | Optional minimum listing price in Japanese yen (JPY). |
| `priceMax` | Max price (JPY) | number | — | Optional maximum listing price in Japanese yen (JPY). |
| `itemConditionId` | Item condition ID | string | — | Optional Mercari condition ID for listing searches. Leave empty if you do not need a condition filter. |
| `pageToken` | Page token | string | — | Optional search-page token for starting from a later page. Normally leave empty for automatic pagination. |
| `enrichDetails` | Enrich item details | boolean | default `false` | Add item details (items/get), such as description, photos, seller, shipping and category fields, to search, category and brand rows. This is off by default; it updates the same rows without adding a separate row charge. |
| `taxonomyDepth` | Taxonomy depth | integer | default `3`; 1–4 | Category-tree depth for categories mode, from 1 to 4. The default is 3; maxResults also limits the number of category rows. |
| `useSeedPool` | Use recent category data | boolean | default `true` | Allow previously collected category data when it is within seedPoolMaxAgeS. Turn off to request current category data instead. |
| `seedPoolMaxAgeS` | Maximum category-data age (seconds) | integer | default `86400`; 60–… | Maximum age of previously collected category data, in seconds; default 86400 (24 hours). Older data is not used for the category tree. |
| `workerBaseUrl` | Developer testing override | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "search",
  "keyword": "kindle",
  "status": "on_sale",
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "category",
  "categoryId": "3088",
  "enrichDetails": true,
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "brand",
  "brandId": "3272",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string \| null |  |  |
| `recordType` | string \| null |  |  |
| `itemId` | string \| null |  |  |
| `sku` | string \| null |  |  |
| `title` | string \| null |  |  |
| `name` | string \| null |  |  |
| `price` | number \| string \| null |  |  |
| `currency` | string \| null |  |  |
| `url` | string \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `images` | array \| null |  |  |
| `brand` | string \| null |  |  |
| `sellerId` | string \| null |  |  |
| `sellerName` | string \| null |  |  |
| `sellerUrl` | string \| null |  |  |
| `categoryId` | string \| null |  |  |
| `categoryPath` | array \| null |  |  |
| `availability` | string \| null |  |  |
| `status` | string \| null |  |  |
| `statusRaw` | string \| null |  |  |
| `facetId` | string \| null |  |  |
| `parentFacetId` | string \| null |  |  |
| `searchableValue` | string \| null |  |  |
| `displayNames` | object \| null |  |  |
| `leaf` | boolean \| null |  |  |
| `badges` | array \| null |  |  |
| `enriched` | boolean \| null |  |  |
| `country` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/mercari-listings.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `name` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `itemId` | 10481234 | 20489901 |
| `url` | https://www.mercari.com/ip/10481234 | https://www.mercari.com/ip/20489901 |
| `price` | 29.99 | 18.50 |
| `currency` | USD | USD |
| `listingType` | product | product |
| `brand` | Northwind Home | Example Bakery Lab |
| `sellerName` | Northwind Store | Example Market |
| `imageUrl` | https://cdn.example.com/kettle-10481234.jpg | https://cdn.example.com/banneton-20489901.jpg |

Missing brands and other unpublished details stay empty; seller names and contact details are not included.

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
Use the OpenData MCP server to collect Mercari Japan Listings data. Request: Search words: 無印 バッグ. Return up to 20 rows (one row per entity) as a table with these columns: title, name, itemId, url, price, currency, listingType, brand, sellerName, imageUrl. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Mercari Japan Listings (10 columns, one row per entity). Sort by price to compare asking prices for the same kind of item. Group by seller reference number to compare listings from one seller. Compare separate files for new and used items to review price differences. Use only the values in the file and point out empty columns instead of guessing. Note: Missing brands and other unpublished details stay empty; seller names and contact details are not included.
```

## n8n, Clay and Make

All three run `lentic_clockss/mercari-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~mercari-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "search", "keyword": "kindle", "status": "on_sale", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/mercari-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/mercari-scraper",
  "input": {
    "mode": "search",
    "keyword": "{{Search keyword}}",
    "status": "on_sale",
    "maxResults": 5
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

### How much does it cost to scrape Mercari?

The Actor uses pay-per-event pricing. One start event costs $0.005, charged per GB of allocated memory with a minimum of one event. At the default 512 MB, the start charge is $0.005. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- `maxResults` applies to each input, defaults to 70 and accepts up to 500. Larger allowances are collected in parts of at most 70.
- All row types count, including seller profiles, categories and facets.
- Free Apify plan runs are capped at 200 rows in total and 10 runs of this Actor.
- The whole run stops at your **Maximum cost per run** setting, called `maxTotalChargeUsd` in the API.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: three keywords returning 50 rows each produce 150 delivered rows. On the Free plan at 512 MB, the charge is 150 × $0.003 + $0.005 = **$0.455**. Fewer delivered rows mean a smaller result charge; the start fee remains.

### Limitations

- Coverage is Mercari Japan at jp.mercari.com only, not US Mercari.
- Mercari brand number must be a number from the brand-page address, not a brand name.
- An empty Listing status returns items on sale, and an empty Order of results uses Recommended; unpublished details stay empty.
- Private chats, full review threads, purchases and bids on your behalf are excluded; you can request 1 to 100,000 rows, but fewer may match.

- Japan only; no private accounts, purchases or login-only pages.
- Item IDs can become unavailable; no fixed example is guaranteed to remain listed.
- Mercari Shops listings may appear in search, but optional detail enrichment skips them and sets `enriched` to `false`.
- Seller `listingCount` describes collected listings, not complete seller inventory.
- Category data can be reused within `seedPoolMaxAgeS`; it is not necessarily refreshed for each run.
- No automatic search-word translation or date-window expansion is provided.
- Source limits, interruptions and deduplication can produce fewer rows than requested.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Mercari Japan listings file?**

Each row describes one item, with its title, photo, brand and listing link. You can compare prices in Japanese yen and listing status. Item, brand, category and seller reference numbers help group results. Unpublished details, such as a missing brand, stay empty.

**Can I search Mercari in Japanese and leave out sold items?**

Yes. Enter the query in Japanese or English, for example 無印 バッグ or switch ソフト 中古, and the number of rows. The form also offers Listing status (On sale or Sold), a Mercari brand number, the Item condition, and the Order of results: Recommended, Newest first or Lowest price first. Leave Listing status empty to get only items still for sale.

**Does the Mercari file cover the US site or private chats?**

It covers Mercari Japan (jp.mercari.com) only; US Mercari is not available. Private buyer-seller chats, full review threads, seller phone numbers and emails are not included, and nothing is bought or bid on for you. You can ask for any whole number of rows from 1 to 100,000; fewer may match.

**How do I price used Nintendo Switch games from Mercari listings?**

Order a file for a query such as switch ソフト 中古 and sort the price column to see what sellers ask for each title. A second order for the same query with Item condition set to New, unused (新品、未使用) lets you compare new and used asking prices. Prices are in yen, brands and seller reference numbers help group offers, and the link opens each listing so you can check it.

**When will my Mercari Japan file be ready?**

Usually within 24–48 hours of payment, and no later than 72 hours. The items are read from Mercari after you pay, so the file is a copy of what was listed and its price at that time. If fewer items match than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Mercari?**

This Actor collects public data. You are responsible for complying with Mercari's terms and applicable data-protection law. Public availability does not remove those obligations; processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 500 per input. Availability, filters and the run's cost limit may reduce delivery. The Free plan allows at most 200 rows per run and 10 runs of this Actor. Seller profiles use one row of the allowance.

**Why are some fields empty?**

Mercari may omit a field, or it may exist only in item details. Try enrichDetails for search, category and brand rows. Missing details are not guaranteed to become available.

**Does this support Mercari US?**

No. Coverage is Mercari Japan. Acceptance of a Mercari-domain URL does not imply support for another country's marketplace.

**Why did a seller run return a profile but no listings?**

A limit of 1 leaves no room for listings. A seller may also have no available listings, or collection may stop early. Check RUN_SUMMARY for warnings and partial results.

**Can I filter or sort listings?**

Use status , priceMin , priceMax , itemConditionId and sort . Supported sorts are recommended, newest first and price ascending. These are listing-search controls, not filters for category or facet rows.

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
