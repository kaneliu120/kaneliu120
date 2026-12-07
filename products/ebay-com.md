# eBay listings | price and condition

**eBay 商品表｜价格与成色**

E-commerce / 电商 · Source: ebay.com · Full web page: [https://kaneliu120.github.io/datasets/ebay-com/](https://kaneliu120.github.io/datasets/ebay-com/)

A spreadsheet of eBay search results for your keyword on one country marketplace: each listing with its price, condition and shipping text as shown, one listing per row.

| | |
|---|---|
| Coverage | Live eBay listings, prices, conditions, shipping and seller details across 17 country marketplaces, one row per listing. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Keyword search (`search`), Seller or store inventory (`seller`), Item details by ID or URL (`detail`), Category browse (`category`), Deals hub (selected markets) (`deals`), Seller feedback snapshot (`feedback`), Keyword autocomplete suggestions (`autosug`) |
| Markets (20) | United States (ebay.com), United Kingdom (ebay.co.uk), Germany (ebay.de), France (ebay.fr), Italy (ebay.it), Spain (ebay.es), Australia (ebay.com.au), Canada English (ebay.ca), Canada French (cafr.ebay.ca), Netherlands (ebay.nl), Austria (ebay.at), Switzerland (ebay.ch), Ireland (ebay.ie), Poland (ebay.pl), Belgium French (befr.ebay.be), Belgium Dutch (benl.ebay.be), Hong Kong (ebay.com.hk), Singapore (ebay.com.sg), Malaysia (ebay.com.my), Philippines (ebay.ph) |
| Row contract | 1 row = 1 entity. Each row is one public eBay listing, with prices, condition and shipping details to compare. |
| Output fields | 114 documented; free sample has 68 columns, collected 2026-11-25 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/ebay-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/ebay-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/ebay-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/ebay-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/ebay-com/openapi.json) |
| Apify Store | [Apify Actor ecommerce-scraper](https://apify.com/lentic_clockss/ecommerce-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/ebay-com/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/ebay-global-listings-prices-and-sellers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/ebay-listings) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source ebay-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/ebay-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/ebay-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/ebay-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/ebay-com/](https://kaneliu120.github.io/datasets/ebay-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/ebay-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/ebay-listings` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/ebay-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per listing, read from public eBay search results for your search words and country site. You can compare items offered by different sellers.

You can see product titles, photos and links, with the stated item condition. Prices and currencies let you compare costs, while shipping wording keeps the delivery terms shown in search. Ratings and review counts help you compare feedback. Public seller usernames, feedback figures and item locations give you context about the seller.

The file covers live public search listings across 17 regional eBay country sites.

### What the file contains

- **Items and pictures.** You get item titles, condition descriptions, photos and listing links to review products.
- **Prices and shipping.** You can compare listed prices and currencies, with shipping costs and wording as shown in search results.
- **Ratings and seller feedback.** You get item ratings and review counts, plus seller feedback figures to compare customer feedback.
- **Sellers and item locations.** You get public seller usernames and item locations such as city and region.

### What does eBay Scraper do?

eBay Scraper collects live marketplace data for pricing research, assortment tracking, seller benchmarking, and catalog discovery. Each delivered row represents one listing, deal, feedback entry, or keyword suggestion according to the selected collection mode.

- **Keyword search (`search`):** fill `keyword` or `keywords`, then filter by category, condition, format, price, shipping, returns, or location.
- **Seller and store inventory (`seller`):** fill `seller`, `storeName`, `sellers`, or a `/str/<store>` / `/usr/<seller>` URL, with full support for in-store keyword and listing filters.
- **Direct item details (`detail`):** pass `itemIds`, `itemUrls`, or `/itm/` `startUrls` to extract full listing details, specifics, shipping, returns, and seller cards.
- **Category browse (`category`):** browse a `category` or numeric `categoryId` (or `/b/.../bn_<id>` URL) without a keyword.
- **Deals (`deals`), feedback (`feedback`), and autocomplete (`autosug`):** collect current deals (18 markets; unavailable in `SG` and `MY`), recent seller feedback, or autocomplete suggestions.
- **Enrichment & incremental runs:** `enrichDetails` is on by default at no extra row fee; `includeDescription` adds HTML and plain-text descriptions; `incrementalMode` filters runs to `emitChanged` or `newOnly`.

Selectable markets: `US`, `GB`, `DE`, `FR`, `IT`, `ES`, `AU`, `CA`, `CAFR`, `NL`, `AT`, `CH`, `IE`, `PL`, `BE`, `BENL`, `HK`, `SG`, `MY`, `PH` (`UK` and `BEFR` accepted via API). Market chooses the country/language site and currency, not the seller's country.

### What data can you extract from eBay?

Availability varies by listing, mode, and marketplace; optional values can be `null`.

| Field | Description | Example |
| --- | --- | --- |
| `id` | Stable row identifier across all modes | `146637072148` |
| `rowType` | Row kind: `listing`, `deal`, `feedback`, or `suggestion` | `listing` |
| `itemId` | eBay listing identifier | `146637072148` |
| `title` | Listing title | `Apple iPhone 15 128GB` |
| `itemUrl` | Link to the listing | `https://www.ebay.com/itm/146637072148` |
| `price` | Listing price, or lower end of a range | `378.37` |
| `priceMax` | Upper end of a price range, otherwise empty | `429.99` |
| `currency` | Currency associated with the selected market | `USD` |
| `condition` | Item condition label | `Used` |
| `conditionId` | Canonical numeric eBay condition ID when mapped | `3000` |
| `listingType` | Buying format (`buy_it_now` or `auction`) | `buy_it_now` |
| `imageUrl` | Card or primary image URL | `https://i.ebayimg.com/images/g/example/s-l500.webp` |
| `highResImageUrl` | High-resolution `s-l1600` image URL | `https://i.ebayimg.com/images/g/example/s-l1600.webp` |
| `epid` | eBay catalog product ID when linked | `2339481029` |
| `timeLeft` | Remaining time on auction cards when shown | `2d 4h` |
| `couponText` | Coupon or promotional badge text when shown | `Save 10% with coupon` |
| `shippingCost` | Numeric shipping charge when available | `0` |
| `freeShipping` | Whether shipping is labelled free | `true` |
| `freeReturns` | Whether free returns are indicated | `true` |
| `acceptsOffers` | Whether Best Offer is accepted | `true` |
| `sellerUsername` | Seller's eBay username | `example-seller` |
| `sellerType` | Seller account type (`business` or `private`) when shown | `business` |
| `storeSlug` | eBay Store slug when linked | `example-store` |
| `sellerPositiveRate` | Positive feedback percentage | `99.9` |
| `sellerFeedbackCount` | Seller feedback count | `40649` |
| `sellerStoreName` | Store display name when available | `Example Store` |
| `sellerStoreUrl` | Store link when available | `https://www.ebay.com/str/example-store` |
| `address` | Item location, not a seller's postal address | `{"locality":"Brooklyn","country":"United States"}` |
| `phones` | No phone numbers collected | `[]` |
| `emails` | No email addresses collected | `[]` |
| `item_specs` | Item specifics from listing details | `{"Brand":"Apple","Storage Capacity":"128 GB"}` |
| `categoryPath` | Category breadcrumb from listing details | `["Cell Phones & Accessories","Cell Phones & Smartphones"]` |
| `descriptionText` | Plain-text seller description when `includeDescription` is enabled | `Unlocked phone in clean working condition.` |
| `changeType` | `new`, `changed`, `unchanged`, or `expired` in incremental runs | `changed` |
| `leadSource` | Whether seller fields came from search or details | `detail` |
| `leadAbsences` | Reasons unavailable seller fields are empty | `{"geo":"not_verified (eBay pages have no latitude/longitude fields)"}` |
| `market` | Selected country-site code | `US` |
| `scrapedAt` | Collection timestamp | `2026-11-26T08:00:00Z` |

`leadAbsences` records why a seller field is empty, such as unavailable on the supported surface, login-gated, or unverified. `person`, `org`, and `web` also group the seller identity, store, and links.

### How to scrape eBay

1. Open eBay Scraper in Apify Console.
2. Leave `mode` on `auto` and fill a target (`keyword`, `seller`, `storeName`, `itemIds`, or `startUrls`).
3. Choose `market` and set `maxResults` to `3` for a quick test run.
4. Click **Start** and wait for completion.
5. Open the dataset and download the rows, or read them through the Apify API.

An empty input starts a billed example run using `iphone 15`, market `US`, up to 3 rows.

#### Modes and languages

- **Search & category:** enter `keyword` / `keywords`, or set `mode: "category"` (or a `/b/.../bn_<id>` `startUrls` entry) to browse without a keyword.
- **Seller & Store:** fill `seller` (`/usr/<user>` or `/str/<store>`), `storeName`, or `sellers`. Listing filters (`keyword`, `category`, `categoryId`, `condition`, `buyingFormat`, `minPrice`, `maxPrice`, `freeShippingOnly`, `freeReturnsOnly`, `itemLocation`, `sortBy`) apply directly; `seedSeller: true` selects a suggested seller when none is supplied.
- **Details, deals, feedback & autocomplete:** pass `itemIds` / `itemUrls` for `detail` (`includeDescription` adds `descriptionHtml` and `descriptionText`), `mode: "deals"` for promotional hubs (rejected for `SG`/`MY` before row charges), `mode: "feedback"` with `seller` for feedback snapshots, or `mode: "autosug"` with `keyword` for suggestions.
- **Local languages:** pages appear in English, German (`DE`, `AT`, `CH`), French (`FR`, `BE`, `CAFR`), Italian (`IT`), Spanish (`ES`), Dutch (`NL`, `BENL`), Polish (`PL`), and Traditional Chinese (`HK`). Structured fields (`condition`, `conditionId`, `freeShipping`, `freeReturns`, `acceptsOffers`, `sellerType`, `currency`) are normalised across all 20 sites.

### What you can do with it

- Filter by item condition to compare similar listings.
- Compare listed prices and shipping costs within one currency.
- Sort by seller feedback count to compare established sellers.

### Why use this eBay scraper?

- **Pay per delivered row.** Listings without a numeric price are skipped, not charged.
- **20 markets and 7 modes in one Actor.** Search, `/str/` stores, `/usr/` sellers, categories, `/itm/` details, deals, feedback, and autocomplete share one schema.
- **Keep partial results.** Runs nearing timeout deliver collected rows and write a continuation cursor.
- **Verified empty results.** Zero-match searches record `NO_MATCH` rather than masking collection errors.
- **Incremental monitoring.** Use `incrementalMode: "emitChanged"` or `"newOnly"` on schedules so only new or changed rows are billed.

## 中文说明

每条是一件公开的 eBay 商品，提供价格、成色和配送信息，方便比较。填写“搜索词”并选择“eBay 国家站”，还可选填“商品成色”和“仅一口价商品（不含拍卖）”。

你会得到一份文件，每条是一件商品，来自你所填搜索词和所选国家站的 eBay 公开搜索结果，可用于比较不同卖家出售的商品。

你可以查看商品标题、照片、链接和标示的成色。价格和币种方便比较费用，配送说明保留搜索结果显示的配送条件。评分和评论数帮助你比较反馈，卖家公开用户名、信用评价数据和商品所在地则提供卖家相关信息。

文件覆盖 17 个地区 eBay 国家站的公开在售搜索商品。

- **商品与图片**：你会得到商品标题、成色描述、照片和商品链接，方便查看商品。
- **价格与配送**：你可以比较标价和币种，以及搜索结果显示的运费和配送说明。
- **评分与卖家信用评价**：你会得到商品评分和评论数，以及卖家信用评价数据，方便比较顾客反馈。
- **卖家与商品所在地**：你会得到卖家公开用户名和商品所在地，例如城市与地区。

**用法**

- 按商品成色筛选，比较相似商品。
- 在同一币种下比较标价和运费。
- 按卖家信用评价数量排序，比较已有一定积累的卖家。

**限制**

- 覆盖 17 个地区国家站，默认使用“美国”和“最佳匹配”，每个订单最多 100,000 条。
- 不提供已售出或已结束商品，也不提供仅看拍卖的筛选。
- 不包含卖家私人电话、邮箱和法定全名，不代为出价、议价或发消息；缺失信息保持为空。

## Input parameters

All 34 parameters of the Apify Actor `lentic_clockss/ecommerce-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Collection mode | string | default `"auto"`; one of `auto`, `search`, `seller`, `detail`, `category`, `deals`, `feedback`, `autosug` | Choose automatically from the filled fields, search by keyword, collect seller or store inventory, fetch item details by ID or link, browse a category, collect promotional listings from the deals hub (not available in SG or MY), read seller feedback, or look up keyword suggestions. |
| `keyword` | Search keyword | string | — | Search phrase for keyword search or autocomplete suggestions (for example 'iphone 15' or 'gaming laptop'), or an in-store keyword filter when collecting seller inventory. Empty with no other target starts a small example run. |
| `seller` | Seller username or store URL | string | — | eBay seller username, profile link, or store link whose live inventory or feedback to collect. Filling this selects seller mode when Mode is Auto. |
| `storeName` | Store slug | string | — | eBay Store slug from a /str/ link when querying an eBay Store directly. |
| `sellers` | Multiple sellers or stores | array | — | Optional list of seller usernames or store links to collect in one run. |
| `seedSeller` | Select a suggested seller | boolean | default `false` | Select a suggested seller for the chosen market when seller is empty. Availability varies by market. |
| `minSellerFeedback` | Minimum feedback for suggested sellers | integer | 0–… | Minimum feedback count used when selecting a suggested seller. Predefined seller suggestions remain eligible regardless of this setting. |
| `keywords` | Multiple search keywords | array | — | Optional list of search phrases to run in sequence. |
| `itemIds` | Item IDs | array | — | Numeric eBay listing identifiers (for example '146637072148') for direct item detail collection. |
| `itemUrls` | Listing URLs | array | — | Direct eBay /itm/ listing links to collect in detail mode. |
| `startUrls` | Start URLs | array | — | Direct eBay search, category (/b/.../bn_ ), store (/str/ ), seller (/usr/ ), deals (/deals), feedback (/fdbk/...), or item (/itm/ ) URLs. |
| `market` | eBay market | string | default `"US"`; one of `US`, `GB`, `DE`, `FR`, `IT`, `ES`, `AU`, `CA`, `CAFR`, `NL`, `AT`, `CH`, `IE`, `PL`, `BE`, `BENL`, `HK`, `SG`, `MY`, `PH` | Choose one of the 20 eBay country and language sites and its associated currency. This does not restrict sellers to that country. |
| `country` | Legacy country setting | string | — | Legacy alternative to market. If both are supplied, use the same country code; prefer market for new inputs. |
| `category` | Top-level category | string | default `"all"`; one of `all`, `motors`, `antiques`, `art`, `baby`, `books`, `business-industrial`, `cameras-photo`, `cell-phones`, `fashion`, `coins`, `collectibles`, `computers`, `electronics`, `crafts`, `dolls-bears`, `movies-tv`, `entertainment-memorabilia`, `health-beauty`, `home-garden`, `jewelry-watches`, `music`, `musical-instruments`, `pet-supplies`, `pottery-glass` … | Choose a top-level category for search, category browse, or seller inventory. A supplied categoryId overrides this choice. |
| `categoryId` | Category ID | string | — | Numeric eBay category identifier, such as 9355, for search, category browse, or seller inventory. Overrides category. |
| `maxResults` | Maximum rows per input | integer | default `70`; 1–500 | Most rows to deliver per input target, from 1 to 500; default 70. The maximum cost can lower this limit; Free-plan users get up to 200 rows per run and 10 runs of this Actor. |
| `condition` | Condition | string | default `""`; one of ``, `new`, `open_box`, `refurbished`, `used`, `for_parts` | Filter listings by new, open box, refurbished, used, or for-parts condition; empty means any condition. |
| `buyItNow` | Buy It Now only | boolean | default `false` | Restrict listings to Buy It Now offers. |
| `buyingFormat` | Buying format | string | default `""`; one of ``, `all`, `buy_it_now`, `auction`, `accepts_offers` | Filter listings by buying format: all, Buy It Now, auction, or listings accepting Best Offer. |
| `freeShippingOnly` | Free shipping only | boolean | default `false` | Restrict search or seller listings to items offering free shipping. |
| `freeReturnsOnly` | Free returns only | boolean | default `false` | Restrict search or seller listings to items offering free returns. |
| `itemLocation` | Item location filter | string | default `""`; one of ``, `any`, `domestic`, `worldwide` | Filter listings by item origin relative to the chosen market site (any, domestic, or worldwide). |
| `postalCode` | Destination postal code | string | — | Optional postal or ZIP code used for shipping and nearest-first sorting. |
| `minPrice` | Minimum price | number | — | Minimum listing price in the selected market currency. |
| `maxPrice` | Maximum price | number | — | Maximum listing price in the selected market currency. |
| `sortBy` | Sort order | string | default `"best_match"`; one of `best_match`, `price_asc`, `price_desc`, `newly_listed`, `ending_soonest`, `distance_nearest` | Choose the listing sort order. |
| `enrichDetails` | Add listing details | boolean | default `true` | Enabled by default: adds available seller, store, price, specification, and item-location details to the same listing row. Phone numbers and email addresses are not collected. |
| `includeDescription` | Include seller description | boolean | default `false` | Fetch the seller's item description (HTML and plain text) for enriched or direct detail rows. |
| `incrementalMode` | Incremental monitoring mode | string | default `"off"`; one of `off`, `emitChanged`, `newOnly` | Track rows across runs in key-value storage and emit all rows (off), new and changed rows (emitChanged), or only newly seen rows (newOnly). |
| `stateKey` | Incremental state key | string | — | Optional identifier for the incremental state snapshot; leave empty to derive one automatically from your input. |
| `emitUnchanged` | Also emit unchanged rows | boolean | default `false` | Include unchanged rows with changeType set to unchanged during incremental runs. |
| `emitExpired` | Emit disappeared rows | boolean | default `false` | Emit previously tracked rows that did not appear in a full non-cursor run with changeType set to expired. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keyword": "iphone 15",
  "market": "US",
  "condition": "used",
  "freeShippingOnly": true,
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "seller",
  "storeName": "example-store",
  "keyword": "charger",
  "market": "DE",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string | Record ID | Stable row identifier (itemId for listings/deals, feedbackId for feedback, suggestion text for autocomplete). |
| `itemId` | string \| null | Item ID | eBay listing identifier. |
| `title` | string \| null | Title | Listing title. |
| `price` | number \| null | Price | Listing price in the market currency. |
| `currency` | string \| null | Currency | ISO currency code for the selected market. |
| `condition` | string \| null | Condition | Listing condition when detected. |
| `conditionId` | string \| null | Condition ID | Canonical eBay numeric condition code when mapped (for example 1000, 1500, 2500, 3000, 7000). |
| `imageUrl` | string \| null | Image URL |  |
| `highResImageUrl` | string \| null | High-resolution image URL | Upgraded s-l1600 listing image URL when available. |
| `itemUrl` | string \| null | Item URL |  |
| `rating` | number \| null | Rating |  |
| `reviewCount` | integer \| null | Review count |  |
| `shipping` | string \| null | Shipping |  |
| `freeShipping` | boolean \| null | Free shipping | True for free shipping, false when a shipping cost is shown, null when neither the search card nor the listing page states either (no shipping text, or only a 'may not ship to' notice). |
| `acceptsOffers` | boolean \| null | Accepts offers |  |
| `badge` | string \| null | Badge |  |
| `listingType` | string \| null | Listing type |  |
| `market` | string | Market | eBay country site code, e.g. US, GB, DE. |
| `category` | string | Category | L1 category key used for the search. |
| `source` | string | Source |  |
| `keyword` | string | Keyword |  |
| `scrapedAt` | string | Scraped at |  |
| `phones` | array \| null | Phones | Always an empty array. This Actor does not collect phone numbers. |
| `emails` | array \| null | Emails | Always an empty array. This Actor does not collect email addresses or access seller messaging. |
| `address` | object \| null | Item location | Item location at city, region, and country level when available. Street, unit, and postal code are not collected; this is not a seller postal address. |
| `geo` | object \| null | Geo | Always null. Coordinates are not collected. |
| `person` | object \| null | Seller (person) | Seller identity with the eBay username in name and seller in role; not a verified personal name. |
| `org` | object \| null | Store (org) | Store name and seller username when available. The store name stays null when it cannot be found. |
| `web` | object \| null | Web | Available store, feedback, or seller-profile link. The socials array is empty. |
| `sellerPositiveRate` | number \| null | Seller positive rate (%) | Positive feedback percentage, e.g. 99.9. |
| `sellerFeedbackCount` | integer \| null | Seller feedback count | Seller feedback count, e.g. 40649. |
| `sellerUsername` | string \| null | Seller username | Seller username shown with the listing, such as example-seller. |
| `sellerStoreName` | string \| null | Seller store name | Store display name when available, such as Example Store. |
| `sellerStoreUrl` | string \| null | Seller store URL | Store link when available, such as https://www.ebay.com/str/example-store. |
| `locationCountry` | string \| null | Item location country | Country of the item location from the search card (e.g. United States, Japan). |
| `watchers` | integer \| null | Watchers | Watcher count. Listing page value when the row was enriched with details, otherwise the search card value. |
| `detailPrice` | number \| null | Detail price | Price shown in listing details when enrichment succeeds. |
| `detailCurrency` | string \| null | Detail currency | Currency from the detail page when detail enrichment ran. |
| `detailCondition` | string \| null | Detail condition | Condition from the detail page when detail enrichment ran. |
| `detailRating` | number \| null | Detail rating | Aggregate rating from the detail page when detail enrichment ran. |
| `detailAvailability` | string \| null | Detail availability | Offer availability from the detail page when detail enrichment ran. |
| `leadSource` | string \| null | Lead source | Where seller information was found: search or detail. |
| `leadReveal` | string \| null | Lead reveal | Always absent. This Actor does not reveal private contact details. |
| `leadAbsences` | object \| null | Lead absences | Reasons seller fields are empty, indicating whether a field is unavailable, login-gated, or unverified. |
| `priceMax` | number \| null | Price max | Upper bound when the listing shows a price range (e.g. '$50.00 to $120.00'). Null for single-price listings. |
| `priceIsRange` | boolean \| null | Price is a range | True when the card carried a two-sided price; price is the lower bound. |
| `priceRaw` | string \| null | Raw price text | Verbatim price text from the search card for audit. |
| `itemCurrency` | string \| null | Item currency | The listing's own currency (detailCurrency when the detail page reports one, else the market currency). currency stays the market's currency. |
| `conditionNormalized` | string \| null | Normalized condition | Detail-page itemCondition mapped into the card condition vocabulary; the authoritative condition value when enrichment ran. |
| `cardCondition` | string \| null | Card condition | The search card's own condition text, kept for provenance when the detail value overwrote condition. |
| `shippingCost` | number \| null | Shipping cost | Numeric shipping cost from the search card's shipping label, or from the listing page's shipping line when the card shows none (0.0 when freeShipping). |
| `shippingCurrency` | string \| null | Shipping currency | Currency of shippingCost. |
| `transport` | string \| null | Transport | Diagnostic label. Not needed to interpret listing data. |
| `engine` | string \| null | Engine | Diagnostic label. Not needed to interpret listing data. |
| `sellerMode` | boolean \| null | Seller mode | True when the row came from a mode=seller inventory run. |
| `sellerQuery` | string \| null | Seller query | The seller username input of a mode=seller run. |
| `seeded` | boolean \| null | Seeded seller | True when the seller was selected automatically because no seller username was supplied. |
| `feedbackUrl` | string \| null | Feedback URL | Seller feedback profile link (detail page). |
| `locationFull` | string \| null | Full item location | Full 'Located in …' string from the detail page. |
| `locationCity` | string \| null | Item location city | City from the detail page's item location. |
| `locationRegion` | string \| null | Item location region | State/region from the detail page's item location. |
| `qtyAvailable` | integer \| null | Quantity available | Items available from the detail page (sparse coverage). Null when the page only gives a lower bound such as "More than 10 available". |
| `qtySold` | integer \| null | Quantity sold | Quantity sold when shown on the listing. Not available for every listing. |
| `bidCount` | integer \| null | Bid count | Number of bids when shown for an auction listing. |
| `bestOffer` | boolean \| null | Best Offer (detail) | True when the detail page shows a Best Offer module; same source that upgrades acceptsOffers. |
| `estDelivery` | string \| null | Estimated delivery | Estimated delivery window text from the detail page. |
| `detailReviewCount` | integer \| null | Detail review count | Product review count shown in listing details. |
| `cardSellerUsername` | string \| null | Card seller username | Seller username as parsed from the search card, kept when the detail value overwrote sellerUsername. |
| `cardSellerPositiveRate` | number \| null | Card seller positive rate | Search-card positive rate, kept for provenance. |
| `cardSellerFeedbackCount` | integer \| null | Card seller feedback count | Search-card feedback count, kept for provenance. |
| `cardWatchers` | integer \| null | Card watchers | Search card watcher count, kept only when it differs from the listing page value in watchers. |
| `cardRating` | number \| null | Card rating | Product rating from the search card, kept when detail overwrote rating. |
| `cardReviewCount` | integer \| null | Card review count | Review count from the search card, kept when detail overwrote reviewCount. |
| `rowType` | string \| null | Row type | Record type label when set, such as deal for deals-hub listings. |
| `sold` | integer \| null | Sold count (card) | Units sold shown on the search card when available. |
| `bids` | integer \| null | Bids (card) | Bid count shown on the search card for auction listings. |
| `originalPrice` | number \| null | Original price | Strikethrough reference price shown on deals cards when available. |
| `discountText` | string \| null | Discount label | Promotional discount text shown on deals cards, such as '41% off'. |
| `availability` | string \| null | Availability | Availability status on deals cards when present, such as InStock. |
| `listPrice` | number \| null | List price | Reference or strikethrough list price from the detail page when available. |
| `detailShippingCost` | number \| null | Detail shipping cost | Primary numeric shipping rate from the detail page when available. |
| `availabilityStarts` | string \| null | Availability start | Listing start timestamp from detail metadata when available. |
| `endDate` | string \| null | Listing end date | Scheduled listing end timestamp from detail lifecycle metadata when available; not a sold timestamp. |
| `watchCount` | integer \| null | Detail watch count | Watcher count from the listing's detail lifecycle metadata when available. |
| `detailName` | string \| null | Detail title | Full product title from the detail page structured metadata, or from the visible page title when the page carries no structured metadata. |
| `detailImages` | array \| null | Detail images | Image URLs from the detail page structured metadata. |
| `categoryPath` | array \| null | Category breadcrumb | Category breadcrumb names from the detail page when available. |
| `item_specs` | object \| null | Item specifics | Key-value specification attributes from the detail page (up to 60 pairs). |
| `shipto` | string \| null | Ships to | Short shipping destination summary from the detail page when available. |
| `returns` | string \| null | Returns summary | Returns policy line from the detail page's returns section, in the marketplace's language, when available. |
| `shippingDetails` | array \| null | Structured shipping details | Shipping rate and destination entries from detail structured metadata. |
| `returnPolicy` | array \| null | Structured return policy | Merchant return policy entries from detail structured metadata. |
| `buyItNow` | boolean \| null | Buy It Now available | True when the detail page displays a Buy It Now purchase action. |
| `descriptionHtml` | string \| null | Description HTML | Optional seller item description HTML when explicitly requested and verified. |
| `descriptionText` | string \| null | Description text | Plain-text seller description extracted when includeDescription is enabled. |
| `epid` | string \| null | eBay Product ID (ePID) | Catalog product identifier when linked on the card or listing page. |
| `timeLeft` | string \| null | Time left | Remaining auction time shown on the search card when available. |
| `couponText` | string \| null | Coupon text | Promotional coupon badge text shown on the card when available. |
| `freeReturns` | boolean \| null | Free returns | True when free returns are indicated, false when buyer-paid or no returns are stated. |
| `sellerType` | string \| null | Seller account type | Seller classification (business or private) when disclosed on the listing. |
| `storeSlug` | string \| null | Store slug | eBay Store URL slug when linked on the listing or queried via storeName. |
| `cardLocationCountry` | string \| null | Card location country | Search-card item location country preserved when detail enrichment updated locationCountry. |
| `cardAcceptsOffers` | boolean \| null | Card accepts offers | Search-card Best Offer flag preserved when detail enrichment updated acceptsOffers. |
| `feedbackId` | string \| null | Feedback ID | Unique feedback entry identifier in feedback mode. |
| `comment` | string \| null | Feedback comment | Buyer feedback text in feedback mode. |
| `contextTime` | string \| null | Feedback time | Relative time label on a feedback entry. |
| `buyerMasked` | string \| null | Masked buyer | Masked buyer identifier on a feedback entry. |
| `verifiedPurchase` | boolean \| null | Verified purchase | Whether a feedback entry carries a verified-purchase badge. |
| `suggestion` | string \| null | Keyword suggestion | Suggested search phrase in autosug mode. |
| `rank` | integer \| null | Suggestion rank | 1-based position of a keyword suggestion. |
| `autosugUrl` | string \| null | Suggestion search URL | Search link for a suggested phrase in autosug mode. |
| `suggestedCategories` | array \| null | Suggested categories | Category hints attached to a top autocomplete suggestion. |
| `changeType` | string \| null | Incremental change type | new, changed, unchanged, or expired when incrementalMode is active. |
| `previousValue` | object \| null | Previous tracked values | Prior snapshot values when changeType is changed or expired. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/ebay-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `itemId` | 398130077435 | 398130098945 | 800909071338 |
| `title` | Canon AE-1 35mm SLR Film Camera W/ 50mm FD Film Tested! | Canon AE-1 Program 35mm SLR Film Camera W/50mm 1:1.8 Lens Film Tested! | Konica Auto S2 35mm Rangefinder Camera Hexanon 45mm f/1.8 UNTESTED Japan |
| `price` | 220.99 | 220.99 | 49.99 |
| `priceMax` |  |  |  |
| `priceIsRange` | false | false | false |
| `priceRaw` | $220.99 | $220.99 | $49.99 |
| `currency` | USD | USD | USD |
| `condition` | Pre-Owned | Pre-Owned | Pre-Owned |
| `imageUrl` | https://i.ebayimg.com/images/g/x-8AAeSwG7dqRa-w/s-l500.webp | https://i.ebayimg.com/images/g/o-oAAeSwaPdqRbEC/s-l500.webp | https://i.ebayimg.com/images/g/N0cAAeSwF5BqmIeE/s-l500.webp |
| `itemUrl` | https://www.ebay.com/itm/398130077435 | https://www.ebay.com/itm/398130098945 | https://www.ebay.com/itm/800909071338 |
| `rating` | 4.5 | 4.5 |  |
| `reviewCount` | 209 | 59 |  |
| `shipping` | +$7.03 delivery | +$7.03 delivery | +$4.39 delivery |
| `shippingCost` | 7.03 | 7.03 | 4.39 |
| `shippingCurrency` | USD | USD | USD |
| `freeShipping` | false | false | false |
| `acceptsOffers` | true | true | true |
| `badge` |  |  |  |
| `listingType` | buy_it_now | buy_it_now | buy_it_now |
| `market` | US | US | US |
| `sellerUsername` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `sellerPositiveRate` | 98.8 | 98.8 | 0 |
| `sellerFeedbackCount` | 314 | 314 | 1 |
| `locationCountry` | United States | United States | United States |
| `watchers` | 51 | 38 | 7 |
| `sold` |  |  |  |
| `bids` |  |  |  |
| `source` | ebay | ebay | ebay |
| `keyword` | film camera | film camera | film camera |
| `scrapedAt` | 2026-11-25T16:59:55.209057+00:00 | 2026-11-25T16:59:55.209057+00:00 | 2026-11-25T16:59:55.209057+00:00 |
| `category` | all | all | all |
| `engine` | patchright-chrome-base | patchright-chrome-base | patchright-chrome-base |
| `transport` | render | render | render |
| `address` | {"locality":"Atlanta","region":"Georgia","country":"United States","full":"Atla… | {"locality":"Atlanta","region":"Georgia","country":"United States","full":"Atla… | {"locality":"Brooklyn","region":"New York","country":"United States","full":"Br… |
| `geo` |  |  |  |
| `org` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `web` | {"website":"https://www.ebay.com/fdbk/mweb_profile?username=(hidden in sample)&… | {"website":"https://www.ebay.com/fdbk/mweb_profile?username=(hidden in sample)&… | {"website":"https://www.ebay.com/fdbk/mweb_profile?username=(hidden in sample)&… |
| `leadSource` | detail | detail | detail |
| `leadReveal` | absent | absent | absent |
| `leadAbsences` | {"phones":"not_verified (recon: no phone numbers on any eBay guest surface, rev… | {"phones":"not_verified (recon: no phone numbers on any eBay guest surface, rev… | {"phones":"not_verified (recon: no phone numbers on any eBay guest surface, rev… |
| `detailPrice` | 220.99 | 220.99 | 49.99 |
| `detailCurrency` | USD | USD | USD |
| `detailAvailability` | InStock | InStock | InStock |
| `detailCondition` | Used | Used | Used |
| `detailRating` | 4.72 | 4.68 |  |
| `detailReviewCount` | 209 | 59 |  |
| `detailShippingCost` | 8.41 | 8.41 | 4.39 |
| `shippingDetails` | [{"cost":8.41,"currency":"USD","destination":"USA"}] | [{"cost":8.41,"currency":"USD","destination":"USA"}] | [{"cost":4.39,"currency":"USD","destination":"USA"}] |
| `availabilityStarts` | 2026-07-02T00:28:00Z | 2026-07-02T00:30:56Z | 2026-11-12T18:46:54Z |
| `detailName` | Canon AE-1 35mm SLR Film Camera W/ 50mm FD Film Tested! | Canon AE-1 Program 35mm SLR Film Camera W/50mm 1:1.8 Lens Film Tested! | Konica Auto S2 35mm Rangefinder Camera Hexanon 45mm f/1.8 UNTESTED Japan |
| `detailImages` | ["https://i.ebayimg.com/images/g/x-8AAeSwG7dqRa-w/s-l1600.jpg","https://i.ebayi… | ["https://i.ebayimg.com/images/g/o-oAAeSwaPdqRbEC/s-l1600.jpg","https://i.ebayi… | ["https://i.ebayimg.com/images/g/N0cAAeSwF5BqmIeE/s-l1600.jpg","https://i.ebayi… |
| `feedbackUrl` | https://www.ebay.com/fdbk/mweb_profile?username=(hidden in sample)&fdbkType=Fee… | https://www.ebay.com/fdbk/mweb_profile?username=(hidden in sample)&fdbkType=Fee… | https://www.ebay.com/fdbk/mweb_profile?username=(hidden in sample)&fdbkType=Fee… |
| `locationFull` | Atlanta, Georgia, United States | Atlanta, Georgia, United States | Brooklyn, New York, United States |
| `locationCity` | Atlanta | Atlanta | Brooklyn |
| `locationRegion` | Georgia | Georgia | New York |
| `qtyAvailable` | 3 | 2 |  |
| `qtySold` | 4 | 3 |  |
| `bestOffer` | true | true | true |
| `watchCount` | 51 | 38 | 7 |
| `endDate` | 2026-12-02T01:28:00.000Z | 2026-12-02T01:30:56.000Z | 2026-12-12T18:46:54.000Z |
| `buyItNow` | true | true | true |
| `estDelivery` | Estimated between Sat, Nov 28 and Wed, Dec 2 | Estimated between Sat, Nov 28 and Wed, Dec 2 | Get it between Sat, Nov 28 and Tue, Dec 1 |
| `item_specs` | {"Condition":"Used: An item that has been used previously. The item may have so… | {"Condition":"Used: An item that has been used previously. The item may have so… | {"Condition":"Used: An item that has been used previously. The item may have so… |
| `shipto` | Ships to"}]}],"values":[{"_type":"ExpandableTextualDisplayBlock","textualDispla… | Ships to"}]}],"values":[{"_type":"ExpandableTextualDisplayBlock","textualDispla… | Ships to"}]}],"values":[{"_type":"ExpandableTextualDisplayBlock","textualDispla… |
| `returns` | Seller does not accept returns | Seller does not accept returns | Seller does not accept returns |
| `itemCurrency` | USD | USD | USD |
| `conditionNormalized` | Pre-Owned | Pre-Owned | Pre-Owned |
| `categoryPath` |  |  | ["eBay","Electronics","Cameras & Photo","Film Photography","Film Cameras"] |

Shipping wording reflects search time; private seller contacts and full legal names are excluded, and missing details stay empty.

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
Use the OpenData MCP server to collect eBay listings data. Request: Search words: film camera; eBay country site: United States. Return up to 20 rows (one row per entity) as a table with these columns: itemId, title, price, priceMax, priceIsRange, priceRaw, currency, condition, imageUrl, itemUrl. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of eBay listings (68 columns, one row per entity). Filter by item condition to compare similar listings. Compare listed prices and shipping costs within one currency. Sort by seller feedback count to compare established sellers. Use only the values in the file and point out empty columns instead of guessing. Note: Shipping wording reflects search time; private seller contacts and full legal names are excluded, and missing details stay empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/ecommerce-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~ecommerce-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "iphone 15", "market": "US", "condition": "used", "freeShippingOnly": true, "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/ecommerce-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/ecommerce-scraper",
  "input": {
    "keyword": "{{Search keyword}}",
    "market": "US",
    "condition": "used",
    "freeShippingOnly": true,
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.0012 per delivered row (Free plan) plus a $0.003 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape eBay?

The Actor uses pay-per-event pricing. The start event costs $0.003 per GB of allocated memory, with a minimum of one event. At the default 256 MB (or up to 1024 MB), one start costs $0.003. Platform usage is included in these prices.

| Apify plan | Start at 1024 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.003 | $0.0012 | $1.20 |
| Starter | $0.003 | $0.00108 | $1.08 |
| Scale | $0.003 | $0.00096 | $0.96 |
| Business | $0.003 | $0.00084 | $0.84 |
| Platinum | $0.003 | $0.00084 | $0.84 |
| Diamond | $0.003 | $0.00084 | $0.84 |

- `maxResults` applies per input target (`70` by default, up to `500` total per run).
- Free-plan users are limited to 200 rows per run and 10 runs of this Actor.
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) caps the whole run. The Actor reduces the requested rows to what the remaining budget covers.
- Detail enrichment and optional descriptions have no separate row fee. A small example run is billed normally.

Example: one keyword delivering 50 rows costs `50 × $0.0012 + $0.003 = $0.063`, assuming one start event. Requesting 50 does not guarantee 50 matches.

### Limitations

- Coverage spans 17 regional country sites, with United States and Best match used by default and up to 100,000 rows per order.
- Sold or completed listings and auction-only filters are not offered.
- Private seller phones, emails and full legal names are excluded, and no bids, offers or messages are sent; missing details stay empty.

- Live listings, deals, feedback snapshots, and autocomplete suggestions only; sold/completed history (`LH_Sold=1`) and mobile app endpoints are rejected.
- Deals hub (`mode: "deals"`) is unavailable on `SG` and `MY`; feedback returns the first-page public snapshot.
- Field coverage varies across the 20 markets. Street addresses, postal codes, social profiles, phone numbers, email addresses, and coordinates are not collected.
- Partial enrichment emits `detail_enrich_partial` warnings. Plain aborts stop immediately without delivering rows.

## FAQ

**What information is in the eBay listings file?**

Each row describes an eBay item, with a title, condition, photos and listing link. You can compare prices and currencies for the country site used. Shipping wording keeps the delivery terms shown in search. Ratings and reviews give context, along with public seller usernames, feedback figures and item locations. The sample on this page shows the exact column names.

**How do I order eBay listings for one keyword and country site?**

Enter Search words, for example vintage camera, and choose an eBay country site, such as United States or United Kingdom. Sort order offers Best match; Price, lowest first; Price, highest first; Newly listed; or Ending soonest. You can also select Buy It Now listings only (no auctions) and an Item condition, such as Used.

**Does the eBay file include seller names or contact details?**

Rows carry the seller's public username and feedback figures, plus the item location, such as city and region, as the listing shows it. Private seller phone numbers, emails and full legal names are not collected; only what the public listing shows is included, and missing details stay empty. Condition and shipping text are as the listings show them at search time. No bidding, offers or messages are made for you. Up to 100,000 rows per order.

**How can I check used prices for an item on eBay UK?**

Order the keyword, for example vintage camera, on the United Kingdom site with the condition set to Used. The rows give price, currency, condition and shipping for each listing, so you can see the price range of used items and how shipping terms add to it. Ordering the same search on the United States site shows the other market.

**When will my eBay listings file be ready?**

The listings are read after you order, so prices and shipping text are those live on eBay at that time. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If your keyword returns fewer listings than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape eBay?**

This Actor collects publicly accessible marketplace data. You are responsible for checking eBay's terms and applicable data-protection law. Processing personal data requires a lawful basis; public availability alone does not establish one.

**Why did my run end as ABORTED?**

Runs do not pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input target (capped at 500 rows per run, or 200 rows on the Free plan). Available matches, the maximum cost, and collection limits can reduce delivery below the requested number.

**Why are some fields empty?**

Listings do not all show product ratings, coupons, ePIDs, or store details. Detail enrichment may finish only partially when time is short.

**Why did my free-plan access stop after 10 runs?**

The publisher limits Free-plan users to 10 runs of this Actor. Reaching the cap produces a status message, not an Apify platform error. Paid plans do not have this restriction.

**Can I collect seller phone numbers, email addresses, or sold-listing history?**

No. Phone numbers and email addresses stay empty arrays ( phones: [] , emails: [] ), and historical sold or completed listings ( LH_Sold=1 / soldOnly ) are rejected before any row charge.

**Can I send several keywords or filter an eBay Store's inventory?**

Yes. Supply keywords for multiple search phrases, sellers for multiple sellers or stores, or storeName (or a /str/ link) with keyword , category , condition , minPrice , maxPrice , buyingFormat , or sortBy to filter within a seller's or store's live inventory.

## Related e-commerce sources

- [1688 Global Wholesale Products | Sellers, Prices & Sales](alibaba-1688-com.md)
- [Allegro Listings | Offers, Prices & Sellers](allegro-pl.md)
- [Amazon Search Results | ASIN, Price & Rank](amazon-com.md)
- [ASOS Fashion Products | Prices, Markdowns & Colourways](asos-com.md)
- [Cdiscount Products | French Prices, Offers & GTINs](cdiscount-com.md)
- [Costco Retail Prices & Item Numbers | 8 Country Sites](costco-com.md)
- [Coupang Products | South Korea Rocket Prices & Badges](coupang-com.md)
- [DHgate Wholesale | Prices, MOQ & Units Sold](dhgate-com.md)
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
