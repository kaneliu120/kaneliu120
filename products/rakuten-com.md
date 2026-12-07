# Rakuten Ichiba Listings | Japan Shop Prices & Reviews

**乐天市场商品表｜日本店铺价格与评价**

E-commerce / 电商 · Source: rakuten.co.jp · Full web page: [https://kaneliu120.github.io/datasets/rakuten-com/](https://kaneliu120.github.io/datasets/rakuten-com/)

A spreadsheet of Rakuten Ichiba Japan products for your search, with yen prices, review counts, merchant shop codes and product links, collected from public rakuten.co.jp pages after you order.

| | |
|---|---|
| Coverage | Rakuten Ichiba Japan products, JPY prices, shop details, category rankings, taxonomy and reviews, one row per entity. |
| Collection modes | Automatic selection (`auto`), Keyword search (`search`), Item details (`item`), Shop and listed products (`shop`), Rankings (`ranking`), Category hierarchy (`categories`), Search suggestions (`suggest`), Product or shop reviews (`review`) |
| Row contract | 1 row = 1 entity. Each row is one product shown in public Rakuten Ichiba Japan search results, with its yen price and review count. |
| Output fields | 86 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/rakuten-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/rakuten-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/rakuten-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/rakuten-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/rakuten-com/openapi.json) |
| Apify Store | [Apify Actor rakuten-scraper](https://apify.com/lentic_clockss/rakuten-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/rakuten-com/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/rakuten-japan-products-shops-and-rankings) |
| API.market | [API.market listing](https://api.market/store/opendata-best/rakuten-japan) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-rakuten-com.opendata.best/s/rakuten-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source rakuten-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/rakuten-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/rakuten-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/rakuten-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/rakuten-com/](https://kaneliu120.github.io/datasets/rakuten-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/rakuten-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/rakuten-japan` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/rakuten-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per product shown in public Rakuten Ichiba search results. You can compare products from different merchants without opening every listing.

Product names, pictures and categories help you identify what each shop sells. Prices are in Japanese yen, and review counts help you compare buyer feedback. Shop references identify the merchant. Product and review links take you back to the public pages.

The file covers keyword searches on Rakuten Ichiba Japan at rakuten.co.jp.

### What the file contains

- **Products and categories.** You can see product names, pictures and categories to compare matching items across shops.
- **Prices and reviews.** You can compare Japanese yen prices and review counts, with links to the public item reviews.
- **Merchant shops and links.** You get shop references to identify each merchant and links to the products on Rakuten Ichiba.

### What does Rakuten Scraper do?

Rakuten Scraper collects publicly available data from Rakuten Ichiba at `rakuten.co.jp`. Use it for price tracking, catalog research or comparing shops. It does not cover the global `rakuten.com` marketplace and is not an official Rakuten product.

- **Search**: use `keyword` or `searchQueries`; narrow results with `genreId`, prices or filters.
- **Items**: supply `itemUrl`, or `shopUrlCode` with `manageNumber`.
- **Shops**: use `shopUrlCode` to collect a shop row and product rows found on its page.
- **Rankings**: choose `ranking`, optionally with a genre and ranking period.
- **Categories**: choose `categories` for genre names and hierarchy information.
- **Suggestions**: choose `suggest` with a keyword for autocomplete suggestions.
- **Reviews**: choose `review` with `itemUrl`, `startUrls`, `shopUrlCode` or `shopId` to collect full-text product or shop reviews.

`enrichReviews` is off by default. Each returned review becomes a separate billed row, sharing the input's row allowance with products. Shop disclosure enrichment, `enrichLead`, is on by default and adds available business information to the shop row.

### What data can you extract from Rakuten?

Fields depend on the page and mode. These examples illustrate the format, not a current price or guaranteed result.

Fields fall into three groups:

- **Default Overview**: core identity, price, shipping, rating and URL columns, shown in the dataset's Overview table.
- **Optional Enrichment**: stock, shipping calculation, points, full-text reviews and shop disclosures, added when the matching `enrich*` option or mode is used.
- **Raw/Legacy**: page attributes kept for compatibility; they may be `null` depending on the page template.

#### Product and ranking rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity type | `product` |
| `id` | Identifier within the row type | `example-shop:bottle-1` |
| `title` | Product title | `Stainless steel bottle` |
| `price` | Listed price | `2050` |
| `currency` | Price currency | `JPY` |
| `itemId` | Rakuten item identifier | `10005699` |
| `manageNumber` | Item code within the shop | `bottle-1` |
| `shopUrlCode` | Shop code in its URL | `example-shop` |
| `shopName` | Displayed shop name | `Example Shop` |
| `url` | Product page address | `https://item.rakuten.co.jp/example-shop/bottle-1/` |
| `shippingIncluded` | Whether shipping is included | `true` |
| `pointCount` | Listed reward points | `18` |
| `reviewScore` | Aggregate review rating | `4.5` |
| `reviewCount` | Number of reviews | `120` |
| `rankingRank` | Position in the selected ranking | `1` |
| `imageUrl` | Main product image address | `https://example.com/product.jpg` |

#### Review rows

These have `rowType="review"`. Product rows retain aggregate review fields rather than a `reviewSnippets` list. Review mode and `enrichReviews` return up to 30 reviews per review page, deduplicated by the source review identifier. Review rows share `maxResults` with product rows. `enrichReviews` is off by default.

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Identifier for this review row | `example-shop:bottle-1:review:example-1` |
| `sourceReviewId` | Review identifier on the source page | `example-1` |
| `productId` | Parent product identifier | `example-shop:bottle-1` |
| `productUrl` | Parent product address | `https://item.rakuten.co.jp/example-shop/bottle-1/` |
| `rating` | Star rating given by the reviewer | `5` |
| `reviewTitle` | Review headline | `Keeps drinks cold` |
| `text` | Full review text | `Example review text` |
| `postDate` | Date the review was posted | `2026-10-01` |
| `orderDate` | Order date shown with the review | `2026-09-20` |
| `nickname` | Reviewer display name | `example-user` |
| `helpfulCount` | Number of helpful votes | `3` |
| `reviewKind` | `item` for product reviews, `shop` for shop reviews | `item` |

#### Shop rows

These have `rowType="shop"`, with shop identity fields and available disclosure details. Public disclosures come from the shop's company overview page (`会社概要`). Individual fields may be empty or absent; in particular, a public email address is usually absent. Shop rows are delivered when the shop page is available.

| Field | Description | Example |
| --- | --- | --- |
| `companyName` | Disclosed business name | `Example Company` |
| `tel` | Public business telephone | `03-5555-0100` |
| `phoneKind` | Structural class of the telephone prefix | `geographic_or_mobile` |
| `address` | Disclosed business address | `東京都千代田区1-1-1` |
| `postalCode` | Postal code | `100-0001` |
| `businessHours` | Published opening hours | `09:00-17:00` |
| `disclosureStates` | Which disclosure fields were found, empty or absent | `{"email": "absent"}` |

`phoneKind` classifies the Japanese telephone number prefix by structure only: `ip_050` (`050`), `tollfree_0120` (`0120` or `0800`), `geographic_or_mobile` (other domestic landline or mobile prefixes) or `absent` (no number disclosed). It reflects the numbering prefix only and does not identify the carrier or whether calls are forwarded.

#### Category rows

These have `rowType="category"`.

| Field | Description | Example |
| --- | --- | --- |
| `genreId` | Rakuten genre identifier | `564500` |
| `name` | Category name | `スマートフォン・タブレット` |
| `depth` | Level in the returned hierarchy | `1` |

#### Suggestion rows

These have `rowType="suggestion"` and `recordType="suggestion"`.

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Distinguishes suggestions from listings | `suggestion` |
| `keyword` | Requested search word | `水筒` |
| `name` | Suggested search phrase | `水筒 子供` |

### How to scrape Rakuten

1. Open Rakuten Scraper in Apify Console (a free account works).
2. Fill one target field (such as `keyword`), leave `mode` on `auto`, set `maxResults` to `5`, and click **Start**.
3. Export the dataset or read it via API.

Empty input runs a 3-row example search for `水筒` (standard charges apply). Filling one target auto-selects the mode (URLs > item/shop IDs > keywords); `genreId` narrows a mode without selecting one.

- **Search**: `keyword` or `searchQueries` (Japanese recommended; queries are not translated), optionally filtered by `genreId`, price or facets.
- **Items**: `itemUrl` or `shopUrlCode` + `manageNumber`.
- **Shops**: `shopUrlCode` (shop row plus listed items share `maxResults`; not guaranteed to cover full shop inventory).
- **Rankings**: `mode="ranking"` with optional `genreId` and `period` (`daily`, `realtime`, `weekly`, `monthly`). Collected directly from public Ichiba ranking pages — **no Rakuten API key (`application_id` or `access_key`) or proxy setup is required**.
- **Categories**: `mode="categories"` with optional `genreId` and `maxResults` (hierarchy may be partial).
- **Suggestions**: `mode="suggest"` with `keyword` (search phrases, not priced listings).
- **Reviews**: `mode="review"` with `itemUrl`, `startUrls`, `shopUrlCode`, `shopId`, or `shopId` + `itemId` (each review counts toward `maxResults`).

### What you can do with it

- Sort by yen price to compare matching products.
- Filter by merchant shop to compare its products with other shops.
- Compare review counts for similar products.

### Why use this Rakuten scraper?

- **Pay per row.** Row charges apply to delivered dataset rows, not pages attempted.
- **Several inputs.** Supply multiple keywords or URLs in one run, each with its own row allowance.
- **Explicit input feedback.** Check `INPUT_REPORT` before changing a query that produced unexpected results.
- **Keep delivered data.** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **No proxy setup.** You do not need to set up proxies or supply a Rakuten account.

## 中文说明

每条是日本乐天市场公开搜索结果中的一件商品，提供日元价格和评价数。填写“搜索词”并选择“排序方式”，比较匹配的商品和店铺。

你会得到一份文件，每条是乐天市场公开搜索结果中的一件商品。无需逐一打开商品页面，就能比较不同商家的商品。

商品名称、图片和类别帮助你识别各店铺出售的商品。价格以日元标示，评价数方便比较买家反馈。店铺参考信息用于识别商家，商品链接和评价链接则带你返回对应的公开页面。

文件覆盖日本乐天市场 rakuten.co.jp 上的关键词搜索结果。

- **商品与类别**：你可以查看商品名称、图片和类别，比较不同店铺中的匹配商品。
- **价格与评价**：你可以比较日元价格和评价数，并打开商品的公开评价链接。
- **商家店铺与链接**：你会得到用于识别各商家的店铺参考信息，以及乐天市场商品链接。

**用法**

- 按日元价格排序，比较匹配商品。
- 按商家店铺筛选，将其商品与其他店铺比较。
- 比较相似商品获得的评价数量。

**限制**

- 仅覆盖日本乐天市场的关键词搜索，不含国际站或单一店铺库存订单。
- 不包含商家后台访问、积分结算记录和商家私人电话或邮箱，也不代为购买商品。
- 可订购 1 至 100,000 条，日文搜索词的匹配更精确。

## Input parameters

All 31 parameters of the Apify Actor `lentic_clockss/rakuten-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `item`, `shop`, `ranking`, `categories`, `suggest`, `review` | Choose what to collect, or leave auto to select from the fields you fill. Ranking and category modes need no keyword; review mode needs an item or shop. genreId narrows the selected mode. |
| `keyword` | Search keyword | string | — | Search word or phrase for search or suggestion mode. Japanese keywords are recommended. |
| `searchQueries` | Search queries | array | — | Several keywords at once. Each keyword gets its own maxResults row allowance. |
| `startUrls` | Start URLs | array | — | Rakuten Ichiba search, item, shop, ranking or review page addresses, including shop and item pages on a shop's own subdomain ( .rakuten.co.jp). Each address selects its page type and has its own maxResults allowance. |
| `itemUrl` | Item URL | string | — | One item page address, e.g. https://item.rakuten.co.jp/ / / or https:// .rakuten.co.jp/item/ / |
| `shopUrlCode` | Shop URL code | string | — | Shop code from the shop address, e.g. rakutenmobile-store in https://www.rakuten.co.jp/rakutenmobile-store/. Alone it lists the shop; with a manage number it opens one item. |
| `manageNumber` | Manage number | string | — | Item code from the final part of an item page address. Use with shopUrlCode to select one item. |
| `shopId` | Shop ID | string | — | Numeric Rakuten shop identifier. Selects a shop for shop or review mode; use with itemId to select one item. |
| `itemId` | Item ID | string | — | Numeric Rakuten item identifier. Use with shopId to select one item for item or review mode. |
| `maxResults` | Max rows per query or URL | integer | default `70`; 1–500 | Maximum rows for each keyword or start URL; a single item, shop, ranking, category or suggestion request counts as one input. Default 70, collected in parts of 70 for larger requests; all row types share the allowance, subject to the run cost cap and the Free plan limit of 200 rows per run. |
| `genreId` | Genre ID | string | — | Rakuten genre identifier, such as 564500 for smartphones and tablets. Narrows search, ranking or category mode; does not select a mode by itself. |
| `genreSlug` | Genre slug / Japanese name | string | — | Recognized genre name or alias, such as smartphone. Used when genreId is empty; a known numeric genreId is more precise. |
| `sort` | Sort | string | — | Search result order: standard, price_asc, price_desc, newest, review_count or review_score. Leave empty for the site order. |
| `minPrice` | Min price (JPY) | integer | 0–… | Minimum listed price in JPY for search results. Leave empty for no minimum. |
| `maxPrice` | Max price (JPY) | integer | 0–… | Maximum listed price in JPY for search results. Leave empty for no maximum. |
| `filters` | Facet filters | array | — | Search filters: free_shipping, super_deal, student, subscription or include_sold_out. Availability depends on the search page. |
| `tags` | Tag filters | array | — | Tag identifiers from a Rakuten search page. Leave empty if you do not need tag filtering. |
| `used` | Used flag | integer | 0–1 | Optional used-item setting from the search page: 0 or 1. Availability depends on the page. |
| `period` | Ranking period | string | default `"daily"`; one of `daily`, `realtime`, `weekly`, `monthly` | Ranking period: daily, realtime, weekly or monthly. Used in ranking mode. |
| `page` | Start page | integer | default `1`; 1–150 | First search result page to collect, starting at 1. |
| `maxGenreNodes` | Max genre nodes | integer | default `800`; 1–5000 | Limit category exploration in categories mode. maxResults separately limits the rows delivered. |
| `enrichDetails` | Enrich item details | boolean | default `false` | Add available item-page details to product listings. May increase run time. |
| `enrichReviews` | Enrich reviews | boolean | default `false` | Request available full-text reviews as separate billed rows. Review rows and product rows share the same maxResults allowance; a complete review history is not guaranteed. |
| `enrichStock` | Enrich real-time stock | boolean | default `false` | Request available stock and variant information for items. These details may be missing. |
| `enrichShipping` | Enrich shipping | boolean | default `false` | Request available item shipping fees and delivery estimates. These details may be missing. |
| `enrichBenefits` | Enrich points/benefits | boolean | default `false` | Request available item reward points and benefit eligibility. These details may be missing. |
| `enrichLead` | Add shop business details | boolean | default `true` | Add available public business disclosures to the shop row, such as company name, telephone and opening hours. Enabled by default for shop mode. |
| `engine` | Search method | string | default `"auto"`; one of `auto`, `web`, `bff` | Choose a search method, or leave auto for the default. Availability of optional fields can differ between methods. |
| `proxyCountry` | Access country | string | default `"JP"` | Keep JP for Japan. This setting does not select a different Rakuten marketplace. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keyword": "水筒",
  "sort": "price_asc",
  "minPrice": 500,
  "maxPrice": 3000,
  "filters": [
    "free_shipping"
  ],
  "maxResults": 5
}
```

**Example input**

```json
{
  "itemUrl": "https://item.rakuten.co.jp/example-shop/example-item/",
  "maxResults": 1
}
```

**Example input**

```json
{
  "shopUrlCode": "example-shop",
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null |  | Entity type: product, review, shop, category or suggestion. |
| `id` | string \| null |  | Stable identifier within rowType. |
| `reviewId` | string \| null |  |  |
| `sourceReviewId` | string \| null |  |  |
| `reviewIndex` | integer \| null |  |  |
| `productId` | string \| null |  |  |
| `productName` | string \| null |  |  |
| `productUrl` | string \| null |  |  |
| `text` | string \| null |  |  |
| `source` | string \| null |  |  |
| `recordType` | string \| null |  |  |
| `itemId` | string \| null |  |  |
| `manageNumber` | string \| null |  |  |
| `shopUrlCode` | string \| null |  |  |
| `shopId` | string \| null |  |  |
| `shopName` | string \| null |  |  |
| `title` | string \| null |  |  |
| `name` | string \| null |  |  |
| `price` | number \| string \| null |  |  |
| `currency` | string \| null |  |  |
| `shippingPrice` | number \| string \| null |  |  |
| `shippingIncluded` | boolean \| null |  |  |
| `pointCount` | number \| string \| null |  |  |
| `reviewScore` | number \| string \| null |  |  |
| `reviewCount` | number \| string \| null |  |  |
| `reviewUrl` | string \| null |  |  |
| `reviewSnippets` | array \| null |  | Older output may contain this list. Current output delivers available snippets as separate review rows. |
| `imageUrl` | string \| null |  |  |
| `url` | string \| null |  |  |
| `originalItemUrl` | string \| null |  |  |
| `genreId` | string \| null |  |  |
| `genreIds` | array \| null |  |  |
| `tags` | array \| null |  |  |
| `superDeal` | boolean \| null |  |  |
| `rankingRank` | number \| string \| null |  |  |
| `country` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `description` | string \| null |  |  |
| `stockQuantity` | integer \| null |  |  |
| `stockSource` | string \| null |  |  |
| `variantStock` | object \| null |  |  |
| `variantCount` | integer \| null |  |  |
| `isSoldOut` | boolean \| null |  |  |
| `canBuy` | boolean \| null |  |  |
| `canReserve` | boolean \| null |  |  |
| `deliveryScheduleText` | string \| null |  |  |
| `shippingFee` | number \| string \| null |  |  |
| `shippingText` | string \| null |  |  |
| `expectedDeliveryDate` | string \| null |  |  |
| `points` | number \| string \| null |  |  |
| `spuEligible` | boolean \| null |  |  |
| `gtin13` | string \| null |  |  |
| `availability` | string \| object \| boolean \| null |  |  |
| `shop39` | boolean \| null |  |  |
| `hometownTax` | boolean \| null |  |  |
| `usedCondition` | string \| null |  |  |
| `pointMultiplier` | number \| string \| null |  |  |
| `priceMin` | number \| string \| null |  |  |
| `priceMax` | number \| string \| null |  |  |
| `genrePath` | array \| null |  |  |
| `preRank` | string \| integer \| null |  |  |
| `engine` | string \| null |  |  |
| `rating` | number \| null |  |  |
| `reviewTitle` | string \| null |  |  |
| `postDate` | string \| null |  |  |
| `orderDate` | string \| null |  |  |
| `nickname` | string \| null |  |  |
| `ageRange` | string \| null |  |  |
| `sex` | string \| null |  |  |
| `helpfulCount` | integer \| null |  |  |
| `skuInfo` | string \| object \| null |  |  |
| `media` | array \| null |  |  |
| `reviewKind` | string \| null |  | Review target: item (product review) or shop (shop review). |
| `companyName` | string \| null |  |  |
| `tel` | string \| null |  |  |
| `phoneKind` | string \| null |  | Structural classification of the Japanese telephone numbering prefix only: ip_050 (050), tollfree_0120 (0120/0800), geographic_or_mobile (other domestic prefixes) or absent. Does not identify the carrier or call forwarding. |
| `fax` | string \| null |  |  |
| `email` | string \| null |  |  |
| `address` | string \| null |  |  |
| `postalCode` | string \| null |  |  |
| `businessHours` | string \| null |  |  |
| `holidays` | string \| null |  |  |
| `licenses` | array \| null |  |  |
| `disclosureStates` | object \| null |  |  |
| `keyword` | string \| null |  |  |
| `suggestionType` | string \| null |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/rakuten-listings.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `name` | Ceramic pour-over kettle 1.0L | Banneton proofing basket 9 inch |
| `itemId` | 10481234 | 20489901 |
| `url` | https://www.rakuten.co.jp/ip/10481234 | https://www.rakuten.co.jp/ip/20489901 |
| `price` | 29.99 | 18.50 |
| `currency` | USD | USD |
| `country` | United States | United States |
| `reviewCount` | 128 | 76 |
| `imageUrl` | https://cdn.example.com/kettle-10481234.jpg | https://cdn.example.com/banneton-20489901.jpg |
| `categoryId` | 10481234 | 20489901 |

Prices, points and coupon notices reflect the public page at collection time, not later changes.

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
Use the OpenData MCP server to collect Rakuten Ichiba Listings data. Request: Search words: 炊飯器 (rice cooker). Return up to 20 rows (one row per entity) as a table with these columns: title, name, itemId, url, price, currency, country, reviewCount, imageUrl, categoryId. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Rakuten Ichiba Listings (10 columns, one row per entity). Sort by yen price to compare matching products. Filter by merchant shop to compare its products with other shops. Compare review counts for similar products. Use only the values in the file and point out empty columns instead of guessing. Note: Prices, points and coupon notices reflect the public page at collection time, not later changes.
```

## n8n, Clay and Make

All three run `lentic_clockss/rakuten-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~rakuten-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "水筒", "sort": "price_asc", "minPrice": 500, "maxPrice": 3000, "filters": ["free_shipping"], "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/rakuten-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/rakuten-scraper",
  "input": {
    "keyword": "{{Search keyword}}",
    "sort": "price_asc",
    "minPrice": 500,
    "maxPrice": 3000,
    "filters": [
      "free_shipping"
    ],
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

### How much does it cost to scrape Rakuten?

The Actor uses pay-per-event pricing. The start event costs **$0.005**, billed once per allocated GB with a minimum of one event. At the default **512 MB**, that means one start event, or **$0.005**. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

Apify applies your account plan's tier automatically.

All input types and row types (products, reviews, shops, categories, suggestions) share one per-row price; item-URL inputs have no separate detail surcharge.

**Runs with 0 rows** still incur the $0.005 start event, with $0 in row charges and no extra platform-usage charge.

`maxResults` applies to each keyword or start URL. The default is 70 rows; larger requests are collected in parts of 70, and all row types share the allowance.

Free Apify plan users are limited to 10 runs of this Actor and 200 rows per run. Set **Maximum cost per run** (`maxTotalChargeUsd` in the API) to cap the whole run.

Example: 3 keywords returning 50 rows each give 150 rows. At default memory on the Free plan: `150 × $0.003 + $0.005 = $0.455`.

- The Apify Free plan includes **$5.00** in monthly usage credit.

### Limitations

- Only Rakuten Ichiba Japan keyword searches are covered, not international sites or inventory orders for a single shop.
- Merchant back-office access, point settlement logs and private merchant phones or emails are excluded, and no purchases are placed for you.
- You can order 1 to 100,000 rows, and Japanese search words give the most precise matches.

- Japan Ichiba only; no login, checkout or private account data.
- Site changes or unavailable pages can cause partial data, empty results or failures.
- Shop and category modes return available entries, not guaranteed complete inventories or trees.
- Enrichment may add run time and leave unavailable fields empty; collected reviews are not a complete archive.
- Each run produces a point-in-time snapshot; use Apify Schedules for recurring runs (incremental change-only tracking is not enabled in this version).

#### Query parameters and robots.txt

- Standard search and `?p=` pagination do not match `search.rakuten.co.jp/robots.txt` Disallow patterns.
- Optional search parameters `sort` (`s`), `minPrice` (`min`) and `maxPrice` (`max`) correspond to query patterns in `search.rakuten.co.jp/robots.txt` Disallow rules.
- `review.rakuten.co.jp/robots.txt` currently returns HTTP 400, so its rules cannot be determined.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Rakuten Ichiba listings file?**

Each row describes a product shown in search results, with its name, picture and product category. You can compare prices in Japanese yen and the number of public reviews. Shop references identify the merchant selling the item. Links take you to the product and its public reviews on rakuten.co.jp.

**Should I search Rakuten in Japanese, and how can I order the results?**

Japanese queries give the most precise matches, for example 炊飯器 for rice cooker. Enter the search words and the number of rows, and if you like an order of results such as Lowest price first or Most reviews first. Orders limited to one shop are not offered.

**Does the file include Rakuten Global or shop back-office data?**

Coverage is Rakuten Ichiba Japan (rakuten.co.jp) only; Rakuten's international sites are not offered. Merchant back-office data, point settlement logs, and private merchant phone numbers or emails are not included. Points and coupon notices are as shown on the public page at collection time. You can order 1 to 100,000 rows.

**How do I compare rice cooker prices across Rakuten shops?**

Order the query 炊飯器 and group the rows by merchant shop to compare rice cooker models and prices. Review counts show how much public feedback each item has. Sort prices from lowest to highest, and follow the product link to open any item on Rakuten.

**How soon do I get a Rakuten Ichiba file after paying?**

The products shown in search results are collected after payment, and most orders arrive within 24–48 hours; delivery is guaranteed within 72 hours. Prices, points and coupon notices are those shown on Rakuten at that time. If fewer items match your query than you paid for, the amount for the missing rows goes to your account balance automatically. Download the CSV from the order page.

**Is it legal to scrape Rakuten?**

This Actor targets public data. Check Rakuten's terms and applicable data-protection law before collecting or using it; personal data requires a lawful basis. This is not legal advice.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

maxResults accepts 1–500 rows per input, subject to availability, your cost cap and Free-plan limits (200 rows per run).

**Why are some fields empty?**

Different pages expose different fields. Use enrichDetails for extra item-page attributes; stock, shipping and points depend on the item.

**Does this cover rakuten.com, Rakuma, Travel or Books?**

No. Only Japan's Rakuten Ichiba ( rakuten.co.jp ).

**Can I collect every review?**

No completeness guarantee is made. Full-text reviews (up to 30 per page) become separate billed rows in review mode or when enrichReviews is enabled, sharing maxResults with products.

**Which identifiers should I use to join exports?**

Join on rowType + id (or shopUrlCode + manageNumber for products). Review rows reference productId and productUrl .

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
- [SHEIN Products | Sale Prices, USD Prices & Reviews](shein-com.md)
- [Shopee Products | Prices, Sold Counts & Star Ratings](shopee-com.md)
- [Target Products | Prices, Ratings & Reviews](target-com.md)
- [Temu products | price and sold](temu-com.md)
- [TikTok Shop Products | Global Prices, Sales & Shops](tiktok-shop-com.md)
- [Walmart Product Cards | Price, Brand & Seller](walmart-com.md)
- [Watsons Products | PH HK TW TH Prices & Brands](watsons-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
