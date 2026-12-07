# Allegro Listings | Offers, Prices & Sellers

**Allegro 在售商品｜报价、价格与卖家**

E-commerce / 电商 · Source: allegro.pl · Full web page: [https://kaneliu120.github.io/datasets/allegro-pl/](https://kaneliu120.github.io/datasets/allegro-pl/)

This page offers a CSV of Allegro marketplace search results for your keyword in Poland, the Czech Republic, Slovakia or Hungary, one offer per row with its price in local currency.

| | |
|---|---|
| Coverage | Allegro and Allegro Lokalnie product offers, prices, sellers, categories and EAN matches across Poland, Czechia, Slovakia and Hungary, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Search by keyword (`search`), Search suggestions (autocomplete) (`suggestions`), Category listing (`category`), Category tree (`categories`), Department (`department`), Deals (Strefa Okazji) (`deals`), Product page (`product`), Product offers (`product_offers`), Product reviews (`reviews`), Single offer (`offer`), Seller storefront (`seller`), Allegro Lokalnie search (`lokalnie`), Allegro Lokalnie discovery (`lokalnie_crawl`), Allegro API search (currently unavailable) (`allegro_api`), EAN / GTIN lookup (`ean`), Image search (currently unavailable) (`image_search`), Allegro Wakacje (currently unavailable) (`wakacje`) |
| Markets (4) | Poland (allegro.pl), Czechia (allegro.cz), Slovakia (allegro.sk), Hungary (allegro.hu) |
| Row contract | 1 row = 1 entity. Each row is one public Allegro offer, with product details and local prices to compare. |
| Output fields | 155 documented; free sample has 37 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/allegro-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/allegro-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/allegro-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/allegro-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/allegro-pl/openapi.json) |
| Apify Store | [Apify Actor allegro-scraper](https://apify.com/lentic_clockss/allegro-scraper) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/allegro-products-prices-and-sellers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/allegro-poland) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source allegro-pl)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/allegro-pl/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/allegro-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/allegro-pl.md) |
| Web page | [https://kaneliu120.github.io/datasets/allegro-pl/](https://kaneliu120.github.io/datasets/allegro-pl/) |

MCP endpoint for this source: `https://ai.opendata.best/s/allegro-pl/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/allegro-poland` (API.market key required).

## Overview

You get a file with one row per offer, read from public Allegro search results for your search words. Product and offer numbers help you match the same product across sellers.

You can compare product descriptions, prices and currencies, including delivery costs. Ratings and review counts give you customer feedback, while purchase counts show recent demand. Photos and product links help you review items. Seller badges and offer counts add context. Public seller names are included when listed and can be empty.

The file covers Poland, the Czech Republic, Slovakia and Hungary, priced in PLN, CZK, EUR or HUF.

### What the file contains

- **Products and pictures.** You get product descriptions, category details and photos, with product and offer numbers to match items and links to review them.
- **Prices and delivery.** You can compare local prices, delivery charges and prices with delivery, in the currency of the chosen country site.
- **Ratings and demand.** You can compare star ratings, review counts and recent purchase counts, with sponsored offers marked.
- **Sellers and competing offers.** You get seller badges and the number of offers for a product; public seller names appear when listed and can be empty.

### What does Allegro Scraper do?

Allegro Scraper collects publicly accessible marketplace data from `allegro.pl`, `allegro.cz`, `allegro.sk` and `allegro.hu`. It is unofficial, not affiliated with Allegro, and does not place orders or access private accounts.

- **Find offers:** keyword, category, department, seller, EAN barcode and image searches.
- **Search suggestions:** `mode=suggestions` returns keyword autocomplete phrases from the Polish `allegro.pl` suggestion index (`recordType=suggestion`).
- **Product reviews:** `mode=reviews` returns one row per published buyer review of a catalog product (`recordType=review`).
- **Richer listing fields:** `priceWithDelivery`, `deliveryCost`, `productOffersCount`, `popularityLabel`, `buyersQuantity`, `smart` and `discountPercent` appear when shown.
- **Compare products:** single offers, product pages and multi-seller offers.
- **Explore:** category nodes across all four markets, deals (`mode=deals`), Allegro Lokalnie and Wakacje.
- **Optional details:** `enrichDetails` (off by default) adds available attributes to existing rows. In `lokalnie_crawl`, it can also add related offers; each is a separate billed row.

### What data can you extract from Allegro?

Fields vary by mode and source availability; `recordType` distinguishes rows.

#### Offer rows: `recordType=offer`

| Field | Description | Example |
| --- | --- | --- |
| `offerId` | Offer identifier | `12345678901` |
| `productId` | Catalog product identifier, when present | `00000000-0000-0000-0000-000000000000` |
| `title` | Listing title | `Mysz bezprzewodowa` |
| `price` | Listed price | `149.99` |
| `currency` | Price currency | `PLN` |
| `url` | Offer link | `https://allegro.pl/oferta/example-12345678901` |
| `country` | Market code | `pl` |
| `seller` | Available seller information | `{"login":"example-shop"}` |
| `promoted` | Promotion flag | `false` |
| `sellingMode` | Sale format | `BUY_NOW` |
| `searchEan` | Barcode used for the search, not proof of a match | `5901234123457` |
| `ean` | Barcode reported by the offer itself | `null` |
| `priceWithDelivery` | Price including displayed delivery, when shown | `159.98` |
| `deliveryCost` | Displayed delivery cost | `9.99` |
| `productOffersCount` | Offers grouped under the product, when shown | `12` |
| `popularityLabel` | Popularity text on the listing | `Bestseller` |
| `buyersQuantity` | Buyer count shown on the listing | `120` |
| `smart` | Allegro Smart flag | `true` |
| `discountPercent` | Displayed discount | `15` |
| `scrapedAt` | Collection timestamp | `2026-10-24T10:00:00Z` |

#### Detail rows: `recordType=offer_detail`

| Field | Description | Example |
| --- | --- | --- |
| `offerId` | Offer identifier | `12345678901` |
| `title` | Product or offer title | `Mysz bezprzewodowa` |
| `price` | Current price | `149.99` |
| `brand` | Brand shown on the page | `Logitech` |
| `gtin` | Source-reported barcode | `null` |
| `parameters` | Named product attributes | `{"Kolor":"czarny"}` |
| `images` | Available image links | `[]` |
| `rating` | Published rating | `4.8` |
| `reviewCount` | Published review count, not review text | `24` |
| `categoryPath` | Available category names | `["Elektronika"]` |
| `location` | Lokalnie location, when shown | `{"city":"Warszawa"}` |

#### Category rows: `recordType=category`

| Field | Description | Example |
| --- | --- | --- |
| `nodeType` | Department or leaf category | `leaf` |
| `categoryId` | Numeric category identifier | `257228` |
| `departmentCode` | Department identifier | `elektronika` |
| `name` | Category name | `Smartfony i telefony komórkowe` |
| `slug` | Category URL text | `smartfony-i-telefony-komorkowe` |
| `path` | Category path names | `["Elektronika"]` |
| `url` | Category link | `https://allegro.pl/kategoria/smartfony-i-telefony-komorkowe-257228` |

#### Review rows: `recordType=review`

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Review identifier | `a1b2c3d4` |
| `productId` | Catalog product UUID the review belongs to | `00000000-0000-0000-0000-000000000000` |
| `opinion` | Review text | `Działa świetnie.` |
| `pros` | Listed advantages, when given | `Bateria` |
| `cons` | Listed disadvantages, when given | `Cena` |
| `rating` | Star rating given by the reviewer | `5` |
| `authorName` | Displayed reviewer name | `Anna` |
| `reviewFeatures` | Rated product features, when shown | `[{"name":"Jakość","rating":5}]` |

#### Travel rows: `recordType=travel`

| Field | Description | Example |
| --- | --- | --- |
| `title` | Travel listing title | `Weekend nad morzem` |
| `url` | Listing link | `https://wakacje.allegro.pl/example` |
| `price` | Displayed price, if available | `499` |
| `currency` | Displayed currency | `PLN` |
| `country` | Market code | `pl` |
| `domain` | Source domain | `wakacje.allegro.pl` |

### How to scrape Allegro

1. Open Allegro Scraper in Apify Console.
2. Fill one target field, such as `query`, and choose your `country`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download the rows.

Empty input runs the form's example: `query=iphone`, `country=pl`, at most 3 rows. Normal start and row charges apply. With `mode=auto`, one target field selects the matching mode. URLs take priority over IDs, then keywords, then city; inspect `INPUT_REPORT` when mixing targets.

#### Automatic selection
Use `startUrls` for existing listing or detail links; a URL's market overrides the country selection.

#### Keyword search
Use `query` or `searchQueries` with `mode=search`.

#### Search suggestions
Use `query` or `searchQueries` with `mode=suggestions` for autocomplete phrases from the Polish `allegro.pl` suggestion index. Each row has `recordType=suggestion` with `completionText`, `suggestionUrl` and `suggestionType`.

#### Category listing
Use `categoryId` or `categoryIds` with `mode=category`; supply `categorySlug` when known.

#### Category tree
Choose `mode=categories` with `country` (`pl`, `cz`, `sk` or `hu`) to collect top-level marketplace departments and deal category nodes (`recordType=category`); no target is required.

#### Department
Use `departmentCode` with `mode=department`.

#### Deals
Choose `mode=deals` with `country` (`pl`, `cz`, `sk` or `hu`) for marketplace deal offers; no target is required.

#### Product page
Use `productId` with `mode=product` for a catalog product page.

#### Product offers
Use `productId` with `mode=product_offers` to compare available seller offers.

#### Product reviews
Use `productId` or a `/produkt/` link in `startUrls` with `mode=reviews`. Each row has `recordType=review` with `reviewId`, `opinion`, `pros`, `cons`, `rating`, `authorName` and `reviewFeatures`; every review is a separate billed row.

#### Single offer
Use `offerId` with `mode=offer`. To look up several offers in one run, list them in `offerIds`; each offer counts as a separate input. Optional `currency` (`PLN`, `EUR`, `CZK` or `HUF`) asks for display prices in that currency.

#### Seller storefront
Use `sellerLogin` with `mode=seller`; optionally restrict it with `categoryId`.

#### Lokalnie search
Choose `mode=lokalnie` with `query` or `city`. This uses the Polish marketplace.

#### Lokalnie discovery
Choose `mode=lokalnie_crawl` to discover local offers; a target is optional.

#### Allegro API search
**Currently unavailable.** Runs with `mode=allegro_api` fail the input check: no rows, no charge. Use `search` instead.

#### EAN lookup
Use `eans` or `ean` with `mode=ean`; codes must contain 8–14 digits. Search results can include near matches.

#### Image search
**Currently unavailable.** Runs with `mode=image_search` fail the input check: no rows, no charge.

#### Wakacje
**Currently unavailable.** Runs with `mode=wakacje` fail the input check: no rows, no charge.

### What you can do with it

- Sort by price with delivery to compare the full listed cost.
- Group by product number to compare offers for the same item.
- Filter for products with several offers to compare sellers.

### Why use this Allegro scraper?

- **Row-based billing:** row charges apply to delivered rows, not unsuccessful page attempts.
- **Retained output:** rows already written remain available after a stop. A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understandable failures:** inspect `ERROR_SUMMARY` for failures and `RUN_SUMMARY` for completed runs.
- **Source-based fields:** unavailable attributes stay empty rather than being guessed.
- **Several inputs:** submit keyword, category, barcode or URL lists in one run.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一个公开的 Allegro 报价，含商品详情和当地价格，便于比较。填写“网站所用语言的搜索词”，选择“Allegro 国家站”，也可设置“排序方式”。

你会得到一份文件，每条对应一个报价，来自与你的搜索词匹配的 Allegro 公开搜索结果。商品编号和报价编号可帮你对应不同卖家的同一商品。

你可以比较商品描述、价格和币种，也包括运费。评分和评价数反映买家反馈，购买次数显示近期需求。照片和商品链接便于查看商品，卖家徽章和报价数量提供更多参考。公开列出的卖家名称会包含在内，也可能为空。

文件覆盖波兰、捷克、斯洛伐克和匈牙利，价格以 PLN、CZK、EUR 或 HUF 计。

- **商品与图片**：你会得到商品描述、分类详情和照片，可用商品编号和报价编号对应商品，并通过链接查看。
- **价格与运费**：你可以比较当地价格、运费和含运费价格，均使用所选国家站的币种。
- **评分与需求**：你可以比较星级评分、评价数和近期购买次数，付费推广的报价也有标注。
- **卖家与同款报价**：你会得到卖家徽章和商品的报价数量；卖家名称仅在公开列出时提供，也可能为空。

**用法**

- 按含运费价格排序，比较页面列出的全部费用。
- 按商品编号分组，比较同一商品的不同报价。
- 筛出有多个报价的商品，比较不同卖家。

**限制**

- 公开搜索结果覆盖波兰、捷克、斯洛伐克和匈牙利，每个订单最多 100,000 条。
- 请使用所选国家站语言的搜索词；缺少的详情保持为空。
- 不含卖家私人电话和邮箱、议价聊天及会员账单日志，也不代你购买或发送消息。

## Input parameters

All 33 parameters of the Apify Actor `lentic_clockss/allegro-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `search`, `suggestions`, `category`, `categories`, `department`, `deals`, `product`, `product_offers`, `reviews`, `offer`, `seller`, `lokalnie`, `lokalnie_crawl`, `allegro_api`, `ean`, `image_search`, `wakacje` | Choose Auto to select a mode from your target fields, or choose a specific mode below. allegro_api, image_search and wakacje are currently unavailable: they stop at the input check with an error, return no rows and are not charged. |
| `startUrls` | Start URLs | array | — | Enter Allegro page URLs as strings or objects with a url field. The URL determines the market. |
| `query` | Search query | string | — | Enter one keyword for search, Lokalnie, Allegro API search or Wakacje. With Auto selected, this field starts a keyword search. |
| `searchQueries` | Search queries | array | — | Optional list of keywords. Each keyword is collected separately, up to maxResults rows for each keyword; every row is charged. |
| `categoryId` | Category ID | string | — | Enter the numeric category ID from an Allegro category URL. |
| `categoryIds` | Category IDs | array | — | Optional list of category IDs. Each category is collected separately, up to maxResults rows for each category; every row is charged. |
| `productId` | Product UUID | string | — | Enter the catalog product UUID from an Allegro product URL. |
| `offerId` | Offer ID | string | — | Enter the numeric identifier of a single-seller offer. |
| `offerIds` | Offer IDs (batch) | array | — | List of numeric Allegro offer IDs for batch offer lookup (mode=offer). |
| `sellerLogin` | Seller login | string | — | Enter the seller login used in the storefront URL. |
| `eans` | EANs / GTINs | array | — | Enter 8–14 digit EAN or GTIN barcodes for EAN lookup. Results may include near matches; keywords belong in search mode. |
| `ean` | EAN | string | — | Enter one EAN barcode instead of the eans list. |
| `imageUrl` | Image URL | string | — | Enter a publicly accessible HTTP or HTTPS image URL for image search. The run can fail if image upload is unavailable. |
| `departmentCode` | Department code | string | — | Enter a department code, such as elektronika or moda, for department mode. |
| `city` | City / geo | string | — | Enter a city for Lokalnie, such as warszawa. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Maximum rows for each keyword, URL, category, barcode or other target, from 1 to 500; default 70. All row types share the limit, with the whole run constrained by your maximum charge and Free plan limits of 200 rows per run and 10 runs. |
| `country` | Country | string | default `"pl"`; one of `pl`, `cz`, `sk`, `hu` | Choose the main Allegro market: Poland, Czechia, Slovakia or Hungary. |
| `domain` | Domain | string | default `"allegro.pl"`; one of `allegro.pl`, `allegro.cz`, `allegro.sk`, `allegro.hu`, `allegrolokalnie.pl`, `wakacje.allegro.pl` | Choose the matching Allegro domain. A supplied page URL takes priority; Lokalnie and Wakacje use their Polish domains. |
| `categorySlug` | Category slug | string | — | Enter the text part of the category URL when known, for category or seller-category listings. |
| `order` | Sort order | string | default `"m"`; one of `m`, `p`, `pd`, `d`, `n`, `qd` | Choose relevance, price ascending, price descending, price with delivery, newest or popularity. Availability varies by page. |
| `p` | Category page | integer | default `1`; 1–500 | Enter the starting category page number, from 1 to 500. |
| `enrichDetails` | Enrich details | boolean | default `false` | Add available brand, barcode, attributes, images and other offer details. This is optional and may take longer; in Lokalnie discovery it can also add separately billed related offers within the row limit. |
| `scrapeProductDetails` | Scrape product details | boolean | default `false` | Alternative switch for enrichDetails. Enabling either switch requests available product details. |
| `priceFrom` | Price from | number | — | Minimum offer price in the selected market currency, where the page supports this filter. |
| `priceTo` | Price to | number | — | Maximum offer price in the selected market currency, where the page supports this filter. |
| `condition` | Condition | string | — | Enter the site condition value, such as new or used, where supported. |
| `buyNow` | Buy now only | boolean | — | Request buy-now offers only, where supported. |
| `freeShipping` | Free shipping | boolean | — | Request offers with free shipping, where supported. |
| `offerType` | Offer type | string | — | Enter the offer-type filter used by the selected page. |
| `seller` | Seller filter | string | — | Enter a seller login to filter listing results, where supported. |
| `currency` | Display currency (optional) | string | — | Optional display currency code (PLN, EUR, CZK, HUF) for batch offer lookup. |
| `fields` | Output fields projection (optional) | array | — | Optional list of output field names to include on each returned row. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "auto",
  "startUrls": [
    "https://allegro.pl/listing?string=rower"
  ],
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "search",
  "query": "rower",
  "country": "pl",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "category",
  "categoryId": "257228",
  "categorySlug": "smartfony-i-telefony-komorkowe",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string \| null |  |  |
| `recordType` | string \| null |  |  |
| `id` | string \| null |  | Row entity identifier, such as categoryId or departmentCode on category rows. |
| `offerId` | string \| null |  |  |
| `productId` | string \| null |  |  |
| `title` | string \| null |  | Displayed listing or offer title. On catalog-grouped search or category rows (itemType PRODUCT) it is the catalog product name, whereas on seller storefront rows it is the seller's offer title (see productName when available). |
| `name` | string \| null |  | Alias of title on offer, category and suggestion rows. |
| `productName` | string \| null |  | Catalog product name from ListingProductInfo when distinct from the offer title. |
| `price` | number \| string \| null |  |  |
| `currency` | string \| null |  |  |
| `url` | string \| null |  |  |
| `domain` | string \| null |  |  |
| `country` | string \| null |  |  |
| `sourceHost` | string \| null |  |  |
| `brand` | string \| null |  |  |
| `gtin` | string \| null |  |  |
| `ean` | string \| null |  | Barcode reported by the offer itself, when available from detail collection. Compare with searchEan for an exact match; it can be null when details are absent or unreadable. |
| `searchEan` | string \| null |  | Barcode used as the search input in EAN mode, not a confirmed product attribute. |
| `rating` | number \| null |  |  |
| `reviewCount` | integer \| number \| null |  |  |
| `seller` | object \| null |  |  |
| `promoted` | boolean \| null |  |  |
| `isSponsored` | boolean \| null |  |  |
| `sellingMode` | string \| null |  |  |
| `deliveryCost` | number \| null |  |  |
| `parameters` | object \| null |  |  |
| `categoryPath` | array \| null |  |  |
| `images` | array \| null |  |  |
| `searchId` | string \| null |  |  |
| `city` | string \| null |  |  |
| `categoryId` | string \| null |  |  |
| `departmentCode` | string \| null |  |  |
| `offerCount` | integer \| null |  | Product offers mode: number of offers for this product on the fetched page, counted before maxResults; see aggregationScope. |
| `minPrice` | number \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `channel` | string \| null |  | Source classification attached to the row, when available. |
| `relation` | string \| null |  | Relationship to the source offer; similar marks a related offer. |
| `seedOfferId` | string \| null |  | Identifier of the offer from which a related offer was found. |
| `position` | integer \| number \| null |  | Position in a Lokalnie listing, or of the phrase in suggestions mode. |
| `itemCondition` | string \| null |  | Item condition, such as new or used, when available. |
| `offerType` | string \| null |  | Offer format, such as buy_now, auction or classified. |
| `priceCents` | integer \| number \| null |  | Price in minor currency units; Lokalnie prices use PLN grosz. |
| `initialPriceCents` | integer \| number \| null |  | Original price in minor currency units, when shown. |
| `priceReductionPercentage` | integer \| number \| null |  | Displayed price reduction percentage. |
| `deliveryLowestPrice` | number \| string \| null |  | Lowest displayed delivery price. |
| `availability` | string \| null |  | Availability reported by the offer page. |
| `description` | string \| null |  | Offer description, when available from details. |
| `isBuyNow` | boolean \| null |  | Whether the offer supports a fixed-price purchase; null means unknown. |
| `isAvailable` | boolean \| null |  | Whether a Lokalnie offer is available, when reported. |
| `priceNegotiable` | boolean \| null |  | Whether the displayed price is negotiable. |
| `isBuyNowRequestAvailable` | boolean \| null |  | Whether a buy-now request is available; the Actor does not submit requests. |
| `isReservationRequestAvailable` | boolean \| null |  | Whether a reservation request is available; the Actor does not submit requests. |
| `badges` | array \| null |  | Badges displayed on the offer. |
| `sellerBadges` | array \| null |  | Badges displayed for the seller. |
| `categories` | array \| null |  | Available category information for the offer. |
| `rootCategory` | string \| null |  | Top-level category name, when available. |
| `categoryType` | string \| null |  | Category classification reported by the listing. |
| `conversationPath` | string \| null |  | Link path for contacting the seller, not private contact details. |
| `buyNowRequestPath` | string \| null |  | Buy-now request link path; no purchase is made. |
| `requestReservationPath` | string \| null |  | Reservation request link path; no reservation is made. |
| `phoneNumber` | string \| null |  | Reserved contact field; null for anonymous Lokalnie collection. |
| `email` | string \| null |  | Reserved email field; null for anonymous Lokalnie collection. |
| `obfuscatedPhoneNumber` | string \| null |  | Reserved masked phone field; null for anonymous Lokalnie collection. |
| `obfuscatedEmail` | string \| null |  | Reserved masked email field; null for anonymous Lokalnie collection. |
| `location` | object \| null |  | Available location information, such as city and state. |
| `params` | array \| null |  | Available product attributes as a list of name-value entries. |
| `sellerLogin` | string \| null |  | Seller login, when available. |
| `biddersCount` | integer \| number \| null |  | Number of bidders, when available. |
| `endingAt` | string \| null |  | Auction end time, when available. |
| `isMoto` | boolean \| null |  | Whether the listing belongs to a motoring category. |
| `smart` | boolean \| null |  | Whether the offer displays an Allegro Smart flag. |
| `additionalData` | object \| null |  | Additional source-provided offer attributes; common attributes also appear as separate fields. |
| `nodeType` | string \| null |  | Category node type: department or leaf. |
| `slug` | string \| null |  | Text portion of the category URL. |
| `path` | array \| string \| null |  | Category path supplied for the node. |
| `maxPrice` | number \| null |  | Product offers mode: highest offer price on the fetched page, not only in the returned rows. |
| `sellerCount` | integer \| number \| null |  | Product offers mode: distinct sellers among the offers on the fetched page. |
| `productOffersCount` | integer \| number \| null |  | Number of offers grouped under the listed product, when shown. |
| `priceWithDelivery` | number \| string \| null |  | Listed price including the displayed delivery cost, when shown. |
| `freeShipping` | boolean \| null |  | Whether the listing shows free delivery; null means unknown. |
| `discountPercent` | integer \| number \| null |  | Displayed discount percentage, when shown. |
| `popularityLabel` | string \| null |  | Popularity text displayed on the listing, when shown. |
| `buyersQuantity` | integer \| number \| null |  | Number of buyers displayed on the listing, when shown. |
| `sponsoredCampaignId` | string \| null |  | Identifier of the sponsored campaign for promoted listings, when shown. |
| `completionText` | string \| null |  | Suggested search phrase returned in suggestions mode. |
| `suggestionUrl` | string \| null |  | Allegro listing URL opened by the suggested phrase. |
| `suggestionType` | string \| null |  | Kind of suggestion, such as keyword or category. |
| `buyerOffer` | object \| null |  | Structured buyer-facing offer details, when available. |
| `productOffersCountLabel` | string \| null |  |  |
| `productOffersCountSource` | string \| null |  |  |
| `freeboxAlt` | string \| null |  |  |
| `avgPrice` | number \| null |  | Product offers mode: average offer price on the fetched page. |
| `lowestPriceWithDelivery` | number \| null |  |  |
| `eanMatched` | boolean \| null |  |  |
| `queryEan` | string \| null |  |  |
| `rank` | integer \| null |  |  |
| `offerRank` | integer \| null |  |  |
| `vendor` | string \| null |  |  |
| `isFeatured` | boolean \| null |  |  |
| `itemType` | string \| null |  |  |
| `initialPrice` | number \| null |  |  |
| `companyTaxIdNip` | string \| null |  |  |
| `courtRegisterKrs` | string \| null |  |  |
| `eprBdoNumbers` | array \| null |  |  |
| `hasHiddenDiscount` | boolean \| null |  |  |
| `purchaseLimits` | object \| null |  |  |
| `beforeExchange` | object \| null |  |  |
| `ratingCount` | integer \| null |  |  |
| `returnDays` | integer \| null |  |  |
| `xdOffers` | array \| null |  |  |
| `reviewId` | string \| null |  | Review identifier in reviews mode. |
| `opinion` | string \| null |  | Review text in reviews mode. |
| `pros` | string \| null |  |  |
| `cons` | string \| null |  |  |
| `authorName` | string \| null |  |  |
| `reviewFeatures` | array \| null |  |  |
| `currencyMismatch` | boolean \| null |  |  |
| `currencyMixed` | boolean \| null |  |  |
| `aggregationScope` | string \| null |  | What the product offer summary covers: page_offers (every offer on the fetched page) or observed_rows (only the returned rows). |
| `aggregationCoverage` | string \| null |  | partial when the summary covers one page of the product offers, not every offer of the product. |
| `image` | string \| null |  | Primary image URL displayed on the listing or offer. |
| `imageUrl` | string \| null |  | Primary image URL from the listing card. |
| `isActive` | boolean \| null |  | Whether the offer is currently active on buyer-offers lookups. |
| `isEnded` | boolean \| null |  | Whether the offer has ended on buyer-offers lookups. |
| `stockAvailable` | integer \| number \| null |  | Available stock units reported by buyer-offers. |
| `stockAvailableLabel` | string \| null |  | Localized stock availability label reported by buyer-offers. |
| `suggestionActionQuery` | string \| null |  | Target search phrase executed when selecting a suggestion. |
| `suggestionParentType` | string \| null |  | Parent container type of a nested suggestion, such as CAROUSEL. |
| `labelTexts` | array \| null |  | Auxiliary label strings attached to a suggestion. |
| `query` | string \| null |  | Input query that produced the suggestion row. |
| `productUrl` | string \| null |  | Canonical catalog product page URL on review rows. |
| `reviewPage` | integer \| null |  | 1-based review page number. |
| `reviewTotalPages` | integer \| null |  | Total pages of reviews reported for the product. |
| `reviewsTotalCount` | integer \| null |  | Total published reviews reported for the product. |
| `ratingScore` | number \| null |  | Numeric star score on review rows. |
| `ratingPercentage` | integer \| number \| null |  | Star rating expressed as a percentage (0-100) on review rows. |
| `ratingLabel` | string \| null |  | Text label accompanying the review score, when shown. |
| `createdAt` | string \| null |  | Review publication timestamp. |
| `helpfulness` | object \| null |  | Helpful/unhelpful vote counts on a review. |
| `sourceLanguage` | string \| null |  | Original language code of a buyer review. |
| `sourceType` | string \| null |  | Source marketplace or origin tag of a buyer review. |
| `translation` | object \| null |  | Translated review text when provided by Allegro. |
| `media` | array \| null |  | Buyer-uploaded review photos or media items. |
| `flags` | object \| array \| null |  | Moderation or verification flags attached to a review. |
| `featureMentions` | array \| null |  | Product feature tags mentioned in a review. |
| `dealCategoryAlias` | string \| null |  | URL slug of a deal category node. |
| `hasChildren` | boolean \| null |  | Whether a category node reports child subcategories. |
| `item_brand` | string \| null |  | Raw Lokalnie additionaldata brand value. |
| `item_category` | string \| null |  | Raw Lokalnie additionaldata category label. |
| `item_category_path` | string \| null |  | Raw Lokalnie additionaldata category path string. |
| `item_root_category` | string \| null |  | Raw Lokalnie additionaldata top-level category. |
| `item_type` | string \| null |  | Raw Lokalnie additionaldata offer format. |
| `item_variant` | string \| null |  | Raw Lokalnie additionaldata condition variant. |
| `itemConditionSchema` | string \| null |  | Schema.org itemCondition URI from Lokalnie JSON-LD. |
| `itemListPosition` | integer \| number \| null |  | 1-based position from Lokalnie ItemList JSON-LD. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/allegro-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `recordType` | offer | offer | offer |
| `offerId` | 18871340078 | 9672822667 | 18382543214 |
| `productId` | 29f7e10c-cc2a-446f-b990-c2cfdd0e2154 | 1293873d-edbb-4933-81c0-68a060517d8c | e38fc914-3868-41f1-9459-7d5b92468ba9 |
| `title` | Czajnik elektryczny Adler AD 1305 2200 W 1,7 l czarny | Czajnik elektryczny Tefal Loft 2400 W 1,7 l czarny | CZAJNIK ELEKTRYCZNY SZKLANY 2000W 1,8L MOCNY CICHY LED STAL PODŚWIETLANY |
| `url` | https://allegro.pl/oferta/18871340078 | https://allegro.pl/produkt/czajnik-elektryczny-tefal-loft-2400-w-1-7-l-czarny-1… | https://allegro.pl/produkt/czajnik-elektryczny-szklany-2000w-1-8l-mocny-cichy-l… |
| `vendor` | allegro | allegro | allegro |
| `price` | 80.24 | 112.77 | 47.33 |
| `priceCents` | 8024 | 11277 | 4733 |
| `currency` | PLN | PLN | PLN |
| `categoryId` | 67428 | 67428 | 67428 |
| `categoryPath` | ["Elektronika","RTV i AGD","AGD drobne","Do kuchni","Czajniki elektryczne"] | ["Elektronika","RTV i AGD","AGD drobne","Do kuchni","Czajniki elektryczne"] | ["Elektronika","RTV i AGD","AGD drobne","Do kuchni","Czajniki elektryczne"] |
| `rating` | 4.8 | 4.91 | 4.76 |
| `reviewCount` | 284 | 4666 | 853 |
| `productOffersCount` |  | 95 | 81 |
| `productOffersCountLabel` |  | ZOBACZ 95 OFERT | ZOBACZ 81 OFERT |
| `discountPercent` |  |  |  |
| `priceWithDelivery` | 90.73 |  |  |
| `deliveryCost` | 10.49 | 0 | 0 |
| `freeShipping` | false | true | true |
| `freeboxAlt` | SMART | SMART | SMART |
| `smart` | true | true | true |
| `popularityLabel` | 292 osoby kupiły ostatnio | 1670 osób kupiło ostatnio | 1226 osób kupiło ostatnio |
| `buyersQuantity` | 292 | 1670 | 1226 |
| `promoted` | true | true | true |
| `isSponsored` | true | true | true |
| `sponsoredCampaignId` | NDRiYjFhMGEtZjgyMS00OTgwLTljZWMtMWMwNjlhNzA3ZTA3AA |  |  |
| `parameters` | {"Pojemność":"1.7 l","Szerokość produktu":"21 cm","Wysokość produktu":"15.5 cm"… | {"Pojemność":"1.7 l","Szerokość produktu":"22 cm","Wysokość produktu":"24.5 cm"… | {"Pojemność":"1.8 l","Szerokość produktu":"20.4 cm","Wysokość produktu":"20 cm"… |
| `brand` |  |  |  |
| `seller` | {"superSeller":true,"isCompany":true} | {"id":"89155236","superSeller":true} | {"id":"79464160","superSeller":true,"isCompany":true} |
| `imageUrl` | https://a.allegroimg.com/original/11b1b5/11b91ddc472faad11ee4b91fd0ec/CZAJNIK-E… | https://a.allegroimg.com/original/03d497/8ace092440609390fe393d82c3b8/Czajnik-e… | https://a.allegroimg.com/original/11b66c/d0aa44af4057b7666b7057db0d87/CZAJNIK-E… |
| `image` | https://a.allegroimg.com/original/11b1b5/11b91ddc472faad11ee4b91fd0ec/CZAJNIK-E… | https://a.allegroimg.com/original/03d497/8ace092440609390fe393d82c3b8/Czajnik-e… | https://a.allegroimg.com/original/11b66c/d0aa44af4057b7666b7057db0d87/CZAJNIK-E… |
| `images` | ["https://a.allegroimg.com/original/11b1b5/11b91ddc472faad11ee4b91fd0ec/CZAJNIK… | ["https://a.allegroimg.com/original/03d497/8ace092440609390fe393d82c3b8/Czajnik… | ["https://a.allegroimg.com/original/11b66c/d0aa44af4057b7666b7057db0d87/CZAJNIK… |
| `searchId` | fdfef283-29b2-4c70-bb4f-fe42c8b396ee | fdfef283-29b2-4c70-bb4f-fe42c8b396ee | fdfef283-29b2-4c70-bb4f-fe42c8b396ee |
| `isFeatured` | false | false | false |
| `itemType` | PRODUCT | PRODUCT | PRODUCT |
| `channel` | edge_bff | edge_bff | edge_bff |
| `productOffersCountSource` |  | button_text_derived | button_text_derived |

Private seller phone numbers and emails are not included, and details missing from public listings stay empty.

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
Use the OpenData MCP server to collect Allegro Listings data. Request: Search words in the site's language: czajnik elektryczny; Allegro country site: Poland. Return up to 20 rows (one row per entity) as a table with these columns: offerId, productId, title, url, vendor, price, priceCents, currency, categoryId, categoryPath. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Allegro Listings (37 columns, one row per entity). Sort by price with delivery to compare the full listed cost. Group by product number to compare offers for the same item. Filter for products with several offers to compare sellers. Use only the values in the file and point out empty columns instead of guessing. Note: Private seller phone numbers and emails are not included, and details missing from public listings stay empty.
```

## n8n, Clay and Make

All three run `lentic_clockss/allegro-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~allegro-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "auto", "startUrls": ["https://allegro.pl/listing?string=rower"], "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/allegro-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/allegro-scraper",
  "input": {
    "mode": "auto",
    "startUrls": [
      "{{Start URLs}}"
    ],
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

### How much does it cost to scrape Allegro?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.0020 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

Start events are charged per GB of allocated memory (minimum one event), so the default 512 MB run incurs one $0.005 start event.

`maxResults` applies to each input, defaults to 70 and accepts up to 500. Larger requests are collected in parts. All row types count together. Free Apify plan runs are capped at 200 rows, with 10 runs of this Actor. The whole run is constrained by **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: three keywords delivering five rows each produce 15 rows. On the Free plan at 512 MB this costs $0.005 + 15 × $0.003 = **$0.050**; fewer delivered rows mean fewer row charges.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Public search results cover Poland, the Czech Republic, Slovakia and Hungary, with up to 100,000 rows per order.
- Use search words in the language of the chosen country site; missing details stay empty.
- Private seller phones and emails, bargaining chats and member billing logs are not included, and nothing is bought or messaged for you.

- Only the listed marketplaces and modes are supported; private accounts and checkout are outside scope.
- Site restrictions can prevent collection. No success rate or complete catalog coverage is promised.
- Image search, Wakacje and Allegro API search depend on feature availability.
- Filters vary by page and market; a supplied filter is not proof every returned offer matches it.
- Review counts do not include review text. Related offers share the row limit and are billed separately.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Allegro listings file?**

Each row describes one Allegro offer, with product details and links. Product and offer numbers help you match items across sellers. You can compare ratings and prices in the country site's local currency: PLN, CZK, EUR or HUF. Seller badges and offer counts add context. Public seller names appear when listed and can be empty. The sample on this page shows the exact column names.

**How do I order Allegro offers for one keyword and country?**

Enter the search words in the site's language, for example kawa (coffee) on the Poland site, and pick the Allegro country site: Poland, Czech Republic, Slovakia or Hungary. You can set Order of results to Best match; Price, low to high; Price, high to low; Price with delivery, low to high; Newest listings first; or Most popular first. The file shows how many offers each product has, so you can keep those with several.

**Does the Allegro file cover only Poland?**

No. Poland (PL), the Czech Republic (CZ), Slovakia (SK) and Hungary (HU) are all covered, from public Allegro search results. Private seller phone numbers and emails, bargaining chats and member billing are not collected, and nothing is bought or sent for you. Blank values stay empty. Up to 100,000 rows per order.

**How can I compare seller offers for the same product on Allegro?**

Order your keyword, for example sluchátka (earphones) on the Czech Republic site, and keep the rows with more than one offer for the product. Product and offer numbers let you count the offers per product and line up their prices, so you see how far sellers differ. Ordering the same keyword on the Poland site shows how prices compare between markets.

**How long does it take to receive an Allegro listings file?**

The search results are read after you order, so prices are as Allegro shows them on that day. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If your keyword yields fewer offers than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Allegro?**

Use public data responsibly; you are responsible for complying with Allegro's terms and data-protection law.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input. Actual output depends on available matches, the run's charge ceiling and free-plan limits; this is not a full-market export.

**Why are some fields empty?**

The page may omit them, or detail collection may not finish. Lokalnie contact fields remain null ; login-only contacts are not provided.

**Is this an official Allegro API?**

No. This is an independent Actor, not an Allegro product or an endorsed service.

**Which countries are supported?**

The main marketplaces ( search , category , categories , department , deals , product , product_offers , offer , seller , ean ) support pl , cz , sk and hu . Lokalnie and Wakacje are Poland-specific.

**Does EAN lookup guarantee an exact barcode match?**

No. searchEan is the searched code. Enable enrichDetails and compare it with the source-reported ean when available; ads and near matches can appear.

## Related e-commerce sources

- [1688 Global Wholesale Products | Sellers, Prices & Sales](alibaba-1688-com.md)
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
