# Foodora Restaurants | Cuisines, Ratings & Delivery Fees

**Foodora 餐厅｜菜系、评分与配送费**

Food delivery / 外卖 · Source: foodora.no · Full web page: [https://kaneliu120.github.io/datasets/foodora-com/](https://kaneliu120.github.io/datasets/foodora-com/)

A spreadsheet of Foodora restaurants in Norway, Sweden, Austria, Hungary or the Czech Republic. You can compare cuisines, customer feedback and delivery costs, with links to review each restaurant.

| | |
|---|---|
| Coverage | Foodora restaurants, menu prices, reviews and offers across Norway, Sweden, Austria, Hungary and Czechia, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Cuisine list in a city (`cuisine`), One restaurant and optional menu (`restaurant`), Restaurants around a city (`city`), Shops in a city (`shops`), Discover cities (`discoverCities`), Discover cuisines (`discoverCuisines`), Chain / brand (`chain`), Keyword search (`searchKeyword`), Start URLs (`startUrls`), Restaurant catalog (`enumerateRestaurants`) |
| Markets (5) | Norway (foodora.no), Sweden (foodora.se), Austria (foodora.at), Hungary (foodora.hu), Czechia (foodora.cz) |
| Row contract | 1 row = 1 entity. Each row is one public Foodora restaurant, with details to compare places to eat. |
| Output fields | 190 documented; free sample has 94 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/foodora-menus) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/foodora-menus?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/foodora-menus) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/foodora-menus.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/foodora-com/openapi.json) |
| Apify Store | [Apify Actor foodora-scraper](https://apify.com/lentic_clockss/foodora-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/foodora-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Food Delivery Data team)](https://rapidapi.com/opendata-best-food-delivery-data/api/foodora-restaurants-menus-and-offers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/foodora-restaurants) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-foodora-com.opendata.best/s/foodora-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source foodora-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/foodora-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/foodora-menus.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/foodora-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/foodora-com/](https://kaneliu120.github.io/datasets/foodora-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/foodora-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/foodora-restaurants` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/foodora-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per restaurant, read from public Foodora restaurant pages for your chosen city.

You can compare restaurant names, chains and cuisines, with photos and links to their Foodora pages. You can compare ratings and review counts, minimum order amounts and minimum delivery fees in the chosen country’s currency. You can see estimated delivery and pickup times and whether each service is available. You get addresses, map positions and public business details such as legal names and registration numbers.

The file covers public restaurants in Norway, Sweden, Austria, Hungary and the Czech Republic.

### What the file contains

- **Restaurants and cuisines.** You can compare restaurant names, chains and cuisines, with photos and links to their Foodora pages.
- **Ratings and delivery costs.** You can compare ratings and review counts, minimum order amounts and minimum delivery fees in the chosen country’s currency.
- **Delivery and pickup.** You can see estimated delivery and pickup times and whether each service is available.
- **Locations and business details.** You get addresses, map positions and public business details such as legal names and registration numbers.

### What does Foodora Scraper do?

Foodora Scraper collects public data from `foodora.no`, `foodora.se`, `foodora.at`, `foodora.hu` and `foodora.cz`. Use it to compare menus, build restaurant lists or track available offers. It is unofficial and is not affiliated with Foodora or Delivery Hero.

- **Listings:** `cuisine`, `city`, `shops` and `chain` return restaurant or shop rows around a location.
- **Restaurant details:** `restaurant` returns one restaurant, with optional menu, review and offer rows.
- **Keyword search:** `searchKeyword` finds matching restaurants around a location, not every restaurant in a country.
- **Discovery:** `discoverCities`, `discoverCuisines` and `enumerateRestaurants` return city, cuisine or restaurant rows.
- **Several URLs:** `startUrls` accepts restaurant, city and cuisine links.

`includeMenuItems`, `includeReviews`, `includeOffers` and `enrichMenus` are off by default. Each added menu item, review or offer is a separate row, billed at the same rate as a restaurant row. These rows share the input's row limit.

### What data can you extract from Foodora?

Fields vary by mode and source availability. `rowType` distinguishes `restaurant`, `menuItem`, `city`, `cuisine`, `review` and `offer`. Shops and chain outlets use restaurant rows. The following values illustrate the format; they are not a live capture.

#### Restaurant rows

| Field | Description | Example |
| --- | --- | --- |
| `rowType` | Entity represented by the row | `restaurant` |
| `vendorCode` | Foodora restaurant identifier | `tu8l` |
| `name` | Restaurant name | `Example Pizza` |
| `url` | Restaurant page | `https://www.foodora.no/restaurant/tu8l/perfetto-yalla` |
| `market` | Country code | `no` |
| `rating` | Source rating, when available | `4.5` |
| `restaurantAddress` | Restaurant address | `Example Street 1, Oslo` |
| `locationResolution` | Actual location used and whether it was broadened | `{"name":"Oslo","relaxed":false}` |

#### Menu item rows

| Field | Description | Example |
| --- | --- | --- |
| `productId` | Dish identifier | `example-product-1` |
| `name` | Dish name | `Margherita` |
| `categoryName` | Menu category | `Pizza` |
| `price` | Current price, including a discount when applicable | `149` |
| `originalPrice` | Price before a discount, when shown | `169` |
| `currency` | Currency code | `NOK` |
| `productVariations` | Available sizes or variants; at most 50 | `[{"name":"Large","price":179}]` |
| `restaurantId` | Parent restaurant identifier | `tu8l` |

#### City rows

| Field | Description | Example |
| --- | --- | --- |
| `citySlug` | City key for later inputs | `oslo` |
| `name` | City name | `Oslo` |
| `market` | Country code | `no` |

#### Cuisine rows

| Field | Description | Example |
| --- | --- | --- |
| `cuisineSlug` | Cuisine key for later inputs | `pizza` |
| `name` | Source cuisine label | `Pizza` |
| `citySlug` | City whose cuisine list was returned | `oslo` |

#### Review rows

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Review identifier | `example-review-1` |
| `vendorCode` | Reviewed restaurant | `tu8l` |
| `text` | Public review text, possibly empty | `Example review text` |
| `createdAt` | Source review date | `2026-10-01T12:00:00Z` |

#### Offer rows

| Field | Description | Example |
| --- | --- | --- |
| `offerId` | Offer identifier | `example-offer-1` |
| `title` | Offer label | `Example discount` |
| `value` | Amount interpreted with `valueType` | `10` |
| `termsAndConditions` | Conditions shown for the offer | `["Selected dishes only"]` |

### How to scrape Foodora

1. Open Foodora Scraper in Apify Console.
2. Choose `market` and fill a target such as `citySlug`, `cuisineSlug` or `restaurantUrl`.
3. Start with `maxResults: 5`; enable extra row types only if needed.
4. Click **Start**, then check the dataset and run status.
5. Download the rows or read them through the API.

An empty input runs the form's Oslo pizza example with at most 3 rows. Example rows are charged normally. With `mode: "auto"`, a filled target selects the mode. If targets conflict, priority is `startUrls`, `restaurantUrl`, `vendorCode`, `chainName`, `searchKeyword`, `cuisineSlug`, then `citySlug`. `INPUT_REPORT` records the choice.

#### Cuisine

Fill `cuisineSlug`, optionally with `citySlug`. Without a city, the selected market's capital is used.

#### Restaurant

Fill `restaurantUrl` or `vendorCode`. Enable `includeMenuItems` for dish rows. `menuKeyword` narrows the dishes; `includeReviews` and `includeOffers` request those extra rows.

#### City

Fill `citySlug` for nearby restaurants. A city input is location-based, not a guarantee of every outlet inside its administrative boundary.

#### Shops

Choose `mode: "shops"` and fill `citySlug`. Availability depends on the location and selected `vertical`.

#### Discover cities

Choose `discoverCities` and a market. Returned city keys can be reused as `citySlug`; this is not an exhaustive city directory.

#### Discover cuisines

Choose `discoverCuisines` and optionally a city. Without one, the market capital is used. Reuse a returned `cuisineSlug` for a listing.

#### Chain

Fill `chainName`, optionally with `citySlug`. Without a city, the capital is used. Matching depends on the chain and restaurant names available from Foodora.

#### Keyword search

Fill `searchKeyword`. Add a city or coordinates for the area; without them, the search uses the market capital.

#### Start URLs

Supply a `startUrls` list of supported Foodora links. Each URL is one input with its own row limit.

#### Enumerate restaurants

Choose `enumerateRestaurants` and a market, without a city or cuisine. It returns restaurant details for available catalog entries and skips entries whose details cannot be obtained.

### What you can do with it

- Filter by cuisine to compare pizza or burger restaurants.
- Sort by minimum delivery fee to compare delivery costs.
- Compare ratings alongside review counts for restaurants in the same city.

### Why use this Foodora scraper?

- **Pay per delivered row.** Restaurant and optional child rows use the same price, plus the start fee.
- **Keep available results.** Rows already written remain in the dataset. When an early-ending run returns partial results, the Actor can deliver them; a forced abort does not guarantee recovery of unfinished collection.
- **Inspect failures.** Input reports and error summaries help distinguish a bad input from a collection failure.
- **See missing values.** Unavailable source details remain absent or empty rather than being presented as verified facts.
- **Reuse identifiers.** Menu rows retain restaurant linkage, and discovery rows provide keys for later runs.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是 Foodora 的一家公开餐厅，方便比较用餐选择。选择“Foodora 国家站”，填写“城市”，例如 oslo 或 wien，即可比较菜系、评价和配送费用。

你会得到一份文件，每条是一家餐厅，来自所选城市的 Foodora 公开餐厅页面。

你可以比较餐厅名称、所属连锁和菜系，查看照片及 Foodora 页面链接；还可比较评分、评价数，以及按所选国家币种显示的起送金额和最低配送费。文件显示预计配送和自取时间，以及各项服务是否可用，并包含地址、地图位置和企业法定名称、登记号等公开企业信息。

文件覆盖挪威、瑞典、奥地利、匈牙利和捷克的公开餐厅。

- **餐厅与菜系**：你可以比较餐厅名称、所属连锁和菜系，查看照片及其 Foodora 页面链接。
- **评分与配送费用**：可比较评分、评价数，以及按所选国家币种显示的起送金额和最低配送费。
- **配送与自取**：你可以查看预计配送和自取时间，以及各项服务是否可用。
- **位置与企业信息**：包含地址、地图位置及企业法定名称、登记号等公开企业信息。

**用法**

- 按菜系筛选，比较披萨店或汉堡店。
- 按最低配送费排序，比较配送费用。
- 结合评价数比较同一城市中餐厅的评分。

**限制**

- 覆盖挪威、瑞典、奥地利、匈牙利和捷克；Foodpanda 是另一项服务，不在范围内。
- 不含单道菜品、菜品价格、仅按菜系筛选或从餐厅链接开始查询的方式。
- 所选国家中找不到城市时会改用该国首都；可订购 1 到 100,000 条，但匹配条数可能更少。
- 不含配送员位置、骑手信息和内部销售数字，也不会代你订餐。

## Input parameters

All 32 parameters of the Apify Actor `lentic_clockss/foodora-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `cuisine`, `restaurant`, `city`, `shops`, `discoverCities`, `discoverCuisines`, `chain`, `searchKeyword`, `startUrls`, `enumerateRestaurants` | Choose auto to select a mode from your target fields, or select a mode explicitly. City and cuisine discovery and restaurant enumeration can run without a target. |
| `market` | Market | string | default `"no"`; one of `no`, `se`, `at`, `hu`, `cz` | Foodora country: Norway, Sweden, Austria, Hungary or Czechia. |
| `citySlug` | City or place | string | — | Enter a city key, district with its city, postal code or region. If a broader area is used, locationResolution records it; an empty city in cuisine mode uses the market capital. |
| `cuisineSlug` | Cuisine slug | string | — | Enter a cuisine key such as pizza or sushi, optionally with a city. Use discoverCuisines to find available keys. |
| `restaurantUrl` | Restaurant URL | string | — | Paste a Foodora restaurant link, such as https://www.foodora.no/restaurant/tu8l/perfetto-yalla. A vendorCode can be used instead. |
| `vendorCode` | Vendor code | string | — | Enter the short restaurant code from a Foodora link, such as tu8l, when not using restaurantUrl. |
| `searchKeyword` | Search keyword | string | — | Find matching restaurants around a city or coordinates. Without a location, the search uses the selected market capital, not the whole country. |
| `chainName` | Chain name | string | — | Enter a brand name to find its restaurants around the selected city. An empty city uses the market capital. |
| `startUrls` | Start URLs | array | — | Enter Foodora restaurant, city or cuisine links. Each link is one input with its own row limit. |
| `maxResults` | Maximum rows per input | integer | default `70`; 1–500 | Maximum rows for each start URL, or the single input in other modes; all row types count together. Default 70, collected in parts of 70 for larger requests; the whole run is capped by maximum cost and Free-plan limits of 200 rows and 10 runs when per-user usage can be determined. |
| `includeMenuItems` | Include menu items | boolean | default `false` | Add each dish as a separate menuItem row, billed at the same price as other rows. Menu and restaurant rows share maxResults. |
| `maxMenuItemsPerRestaurant` | Maximum menu items per restaurant | integer | default `20`; 0–200 | Cap dish rows for each restaurant within the overall input row limit. Set to 0 to omit dish rows. |
| `menuKeyword` | Menu keyword | string | — | With restaurant mode and includeMenuItems, request dishes matching this keyword. Leave empty to request available menu items up to your limits. |
| `includeToppings` | Include topping identifiers | boolean | default `true` | Keep available topping identifiers with menu variations. This does not request separate topping rows. |
| `includeReviews` | Include reviews | boolean | — | In restaurant mode, add public review rows when available. Each review is billed as one row and shares maxResults with the restaurant and other rows. |
| `includeOffers` | Include offers | boolean | — | In restaurant mode, add available offer or voucher rows and a summary on the restaurant row. Each offer is billed as one row and shares maxResults. |
| `enrichMenus` | Add menus to listings | boolean | default `false` | After a cuisine, city, shops or chain listing, request menus for up to maxEnrich restaurants. Also enable includeMenuItems; all emitted rows share maxResults. |
| `maxEnrich` | Maximum restaurants to enrich | integer | default `5`; 0–50 | Maximum restaurants to load menus for when enrichMenus is enabled. Set to 0 to skip enrichment. |
| `vertical` | Business category | string | default `"restaurants"`; one of `restaurants`, `shops`, `groceries`, `pharmacy`, `retail` | Choose the business category for location-based listings. Availability varies by market and location. |
| `openingType` | Service type | string | default `"delivery"`; one of `delivery`, `pickup`, `dine_in` | Choose delivery, pickup or dine-in for listing modes. Availability depends on the source. |
| `latitude` | Latitude | string | — | Optional decimal latitude as text, used together with longitude to select the location. |
| `longitude` | Longitude | string | — | Optional decimal longitude as text, used together with latitude to select the location. |
| `vendorSlug` | Vendor slug | string | — | Optional restaurant-name part of a Foodora URL, used with the vendor code when needed. |
| `lang` | Page language prefix | string | default `"en"` | Language prefix used when constructing page links, such as en. It does not guarantee translated output. |
| `locale` | Country hint | string | — | Optional country hint such as sv-SE or nb-NO. Prefer market to select a country explicitly. |
| `loadMoreRounds` | Extra listing expansion rounds | integer | default `0`; 0–20 | Maximum extra listing expansion rounds on pages that support them. Leave at 0 unless needed. |
| `gridRadiusKm` | Geo-grid radius (km) | integer | default `0`; 0–25 | Optional sweep radius in kilometers around the selected city or coordinates for wider coverage. Leave at 0 for a single pin. |
| `gridStepKm` | Geo-grid step (km) | integer | default `2`; 1–10 | Spacing in kilometers between geo-grid points when gridRadiusKm is greater than 0. |
| `cursor` | Continuation cursor | object | — | Optional continuation object for supported requests. Normally leave empty; the Actor handles continuation. |
| `continueCursor` | Continuation cursor | string | — | Paste RUN_SUMMARY.continueCursor from an earlier run that stopped at its time limit to continue the same request. If both fields are set, this one wins over `cursor`. Normally leave empty. |
| `proxyCountry` | Request country | string | — | Leave empty to use the selected market country. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "market": "no",
  "citySlug": "oslo",
  "cuisineSlug": "pizza",
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "restaurant",
  "market": "no",
  "vendorCode": "tu8l",
  "includeMenuItems": true,
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "city",
  "market": "se",
  "citySlug": "stockholm",
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null | Row type | Entity type: restaurant, menuItem, cuisine, city, review or offer. |
| `itemType` | string \| null | Item type | Detailed row label retained for compatibility, such as restaurant, chain_restaurant or menu_product. |
| `source` | string \| null | Data source |  |
| `market` | string \| null | Market (no/se/at/hu/cz) |  |
| `vendorCode` | string \| null | Vendor code |  |
| `code` | string \| null | Code alias |  |
| `id` | string \| number \| integer \| null | Id |  |
| `title` | string \| null | Title |  |
| `name` | string \| null | Name |  |
| `url` | string \| null | URL |  |
| `slug` | string \| null | Slug |  |
| `citySlug` | string \| null | City slug | City key. Cuisine discovery rows identify the city whose named cuisine list was returned. |
| `cuisineSlug` | string \| null | Cuisine slug |  |
| `chain` | string \| null | Chain label |  |
| `matchedChain` | string \| null | Matched chain filter |  |
| `rating` | string \| number \| null | Rating |  |
| `category` | string \| null | Menu category |  |
| `categoryName` | string \| null | Menu category | Menu category title as plain text (never an object). |
| `menuCategory` | string \| null | Menu category (alias) |  |
| `productId` | string \| number \| integer \| null | Product id |  |
| `productCode` | string \| null | Product code |  |
| `price` | string \| number \| integer \| null | Live price | Amount payable now: the discounted price when a discount applies, otherwise the list price. |
| `originalPrice` | string \| number \| integer \| null | Pre-discount list price | Struck-through list price before any discount. |
| `discountedPrice` | string \| number \| integer \| null | Discounted price | Discount price exactly as the source reports it; null when no discount applies. |
| `currency` | string \| null | Currency | ISO currency code of the price fields (NOK, SEK, EUR, CZK, HUF). |
| `priceSource` | string \| null | Price resolution path |  |
| `productVariations` | array \| null | Size/variant options | Up to 50 sizes or variants per dish. Available fields may include identifiers, name, current price, original price, discounted price, container price and topping identifiers. |
| `toppingIds` | array \| null | Topping/add-on ids |  |
| `isSoldOut` | boolean \| null | Sold out |  |
| `isBundle` | boolean \| null | Bundle |  |
| `isAlcoholicItem` | boolean \| null | Alcoholic |  |
| `isCustomizable` | boolean \| null | Customizable |  |
| `dietaryAttributes` | array \| object \| null | Dietary attributes |  |
| `image` | string \| null | Image URL | Dish image URL. |
| `imageUrl` | string \| null | Image URL (alias) | Same value as image; kept for compatibility. |
| `menuAvailable` | boolean \| null | Menu items available | True when menu items were loaded; false when an observed menu contains no products. Absent when no menu was observed or no dish matched the menu keyword. |
| `menuTotal` | number \| integer \| null | Full dish count on the menu | Number of dishes on the full menu when reported. Absent for a keyword-filtered menu or when no total is available. |
| `menuTruncated` | boolean \| null | Dishes capped by maxResults | True when more dishes were available than loaded within the input or per-restaurant limit. |
| `vendorId` | string \| number \| integer \| null | Vendor id |  |
| `vendorName` | string \| null | Vendor name |  |
| `vendorUrl` | string \| null | Vendor URL |  |
| `restaurantId` | string \| number \| integer \| null | Parent restaurant id |  |
| `restaurantName` | string \| null | Parent restaurant name |  |
| `restaurantUrl` | string \| null | Parent restaurant URL |  |
| `restaurantCity` | string \| null | Parent restaurant city |  |
| `restaurantAddress` | string \| object \| null | Parent restaurant address |  |
| `streetAddress` | string \| null | Street |  |
| `addressLocality` | string \| null | Locality |  |
| `postCode` | string \| null | Post code |  |
| `latitude` | string \| number \| null | Latitude |  |
| `longitude` | string \| number \| null | Longitude |  |
| `customerPhone` | string \| null | Vendor phone (lead) |  |
| `phone` | string \| null | Phone alias |  |
| `legalName` | string \| null | Legal entity name |  |
| `tradeRegisterNumber` | string \| null | Trade register no. |  |
| `ncrToken` | string \| null | NCR token |  |
| `website` | string \| null | Website |  |
| `reviewNumber` | number \| integer \| null | Review count |  |
| `reviewWithCommentNumber` | number \| integer \| null | Reviews w/ comments |  |
| `cuisines` | array \| null | Cuisine names |  |
| `cuisineKeys` | array \| null | Cuisine url_keys |  |
| `city` | string \| null | City |  |
| `deliveryFeeType` | string \| null | Delivery fee type |  |
| `deliveryProvider` | string \| null | Delivery provider |  |
| `minimumOrderAmount` | string \| number \| null | Min order amount |  |
| `minimumDeliveryFee` | string \| number \| null | Min delivery fee |  |
| `isActive` | boolean \| null | Active |  |
| `isDeliveryEnabled` | boolean \| null | Delivery enabled |  |
| `isPickupEnabled` | boolean \| null | Pickup enabled |  |
| `isSuperVendor` | boolean \| null | Super vendor |  |
| `isNew` | boolean \| null | New vendor |  |
| `isPremium` | boolean \| null | Premium |  |
| `isBestInCity` | boolean \| null | Best in city |  |
| `isPromoted` | boolean \| null | Promoted |  |
| `isPreferredPartner` | boolean \| null | Preferred partner |  |
| `hasOnlinePayment` | boolean \| null | Online payment |  |
| `hasDeliveryProvider` | boolean \| null | Has delivery provider |  |
| `maximumExpressOrderAmount` | number \| integer \| null | Max express order amt |  |
| `isPreorderEnabled` | boolean \| null | Preorder enabled |  |
| `isVoucherEnabled` | boolean \| null | Voucher enabled |  |
| `isVatDisabled` | boolean \| null | VAT disabled |  |
| `isVatIncludedInProductPrice` | boolean \| null | VAT in price |  |
| `isVatVisible` | boolean \| null | VAT visible |  |
| `isServiceFeeEnabled` | boolean \| null | Service fee enabled |  |
| `isServiceTaxEnabled` | boolean \| null | Service tax enabled |  |
| `isServiceTaxVisible` | boolean \| null | Service tax visible |  |
| `isNewUntil` | string \| null | New until |  |
| `acceptsInstructions` | boolean \| null | Accepts instructions |  |
| `isTest` | boolean \| null | Test vendor |  |
| `isMealForOneVendor` | boolean \| null | Meal-for-one vendor |  |
| `isCheckoutCommentEnabled` | boolean \| null | Checkout comment |  |
| `isReplacementDishEnabled` | boolean \| null | Replacement dish |  |
| `distance` | number \| null | Distance (geo units) |  |
| `customerType` | string \| null | Customer type |  |
| `premiumPosition` | number \| integer \| null | Premium position |  |
| `vertical` | string \| null | Vertical |  |
| `verticalParent` | string \| null | Vertical parent |  |
| `verticalSegment` | string \| null | Vertical segment |  |
| `verticalTypeIds` | array \| null | Vertical type ids |  |
| `primaryCuisineId` | number \| integer \| null | Primary cuisine id |  |
| `foodCharacteristics` | array \| null | Food characteristics |  |
| `loyaltyProgramEnabled` | boolean \| null | Loyalty enabled |  |
| `loyaltyPercentageAmount` | number \| null | Loyalty % |  |
| `loyaltyPrograms` | array \| null | Loyalty programs |  |
| `paymentTypes` | array \| null | Payment types |  |
| `serviceFeePercentageAmount` | number \| integer \| null | Service fee % |  |
| `serviceTaxPercentageAmount` | number \| integer \| null | Service tax % |  |
| `vatPercentageAmount` | number \| integer \| null | VAT % |  |
| `vendorPoints` | number \| integer \| null | Vendor points |  |
| `score` | number \| null | Score |  |
| `tag` | string \| null | Tag |  |
| `tags` | array \| null | Tags |  |
| `tagIds` | array \| null | Tag ids |  |
| `heroImage` | string \| null | Hero image |  |
| `heroListingImage` | string \| null | Hero listing image |  |
| `logo` | string \| null | Logo |  |
| `deals` | array \| null | Deals/discount labels |  |
| `description` | string \| null | Description |  |
| `budget` | number \| integer \| null | Budget |  |
| `deliveryDurationRange` | string \| object \| null | Delivery duration range |  |
| `webPath` | string \| null | Web path |  |
| `redirectionUrl` | string \| null | Redirection URL |  |
| `metadata` | object \| null | Raw vendor metadata |  |
| `schedules` | array \| object \| null | Opening schedules |  |
| `characteristics` | object \| array \| null | Vendor characteristics |  |
| `disclaimers` | array \| null | Disclaimers |  |
| `discountsInfo` | array \| object \| null | Discounts info |  |
| `customLocationUrl` | string \| null | Custom location URL |  |
| `deliveryBox` | string \| null | Delivery box |  |
| `address` | object \| string \| null | Address |  |
| `ncrPricingModel` | string \| null | NCR pricing model |  |
| `detailSource` | string \| null | Detail source |  |
| `chainCode` | string \| null | Chain code |  |
| `uuid` | string \| null | Vendor UUID |  |
| `position` | number \| integer \| null | Listing position |  |
| `minimumDeliveryTime` | number \| integer \| null | Minimum delivery time (min) |  |
| `minimumPickupTime` | number \| integer \| null | Minimum pickup time (min) |  |
| `seedPool` | number \| integer \| null | Catalog reference indicator |  |
| `variantsTruncated` | boolean \| null | Product variations truncated |  |
| `modifierChoicesIncluded` | boolean \| null | Modifier choices included |  |
| `topicRatings` | array \| null | Review topic ratings |  |
| `performance` | object \| null | Review performance indicators |  |
| `offerCount` | number \| integer \| null | Offer count |  |
| `hasOffers` | boolean \| null | Has offers |  |
| `bestOffer` | string \| null | Best offer |  |
| `reviewId` | string \| null | Review ID |  |
| `createdAt` | string \| null | Review created at |  |
| `text` | string \| null | Review text |  |
| `reviewerName` | string \| null | Reviewer name |  |
| `reviewerId` | string \| null | Reviewer ID |  |
| `likeCount` | number \| integer \| null | Review likes |  |
| `isAnonymous` | boolean \| null | Anonymous review |  |
| `ratings` | array \| null | Review ratings by topic |  |
| `topReviewer` | boolean \| string \| null | Top reviewer |  |
| `hasDish` | boolean \| null | Review names a dish |  |
| `offerId` | string \| null | Offer ID |  |
| `offerType` | string \| null | Offer type |  |
| `value` | string \| number \| integer \| null | Offer value |  |
| `valueType` | string \| null | Offer value type |  |
| `termsAndConditions` | array \| null | Offer terms and conditions |  |
| `minimumOrderValue` | string \| number \| integer \| null | Offer minimum order value |  |
| `maximumDiscountAmount` | string \| number \| integer \| null | Offer maximum discount |  |
| `isNewCustomer` | boolean \| null | Offer for new customers |  |
| `isPro` | boolean \| null | Offer for Pro members |  |
| `startDate` | string \| null | Offer start date |  |
| `endDate` | string \| null | Offer end date |  |
| `isBogo` | boolean \| null | Buy one get one |  |
| `conditions` | array \| null | Offer conditions |  |
| `cuisineId` | string \| null | Cuisine ID |  |
| `count` | number \| integer \| null | Vendor count (cuisine facet) |  |
| `verifiedAt` | string \| null | Reference verification date |  |
| `countryCode` | string \| null | Country code |  |
| `zipcode` | string \| null | Zip code (geocoder) |  |
| `addressLine2` | string \| null | Address line 2 |  |
| `choiceGroups` | array \| null | Modifier choice groups | Structured modifier and add-on groups for customizable dishes. |
| `toppings` | array \| null | Toppings and add-on groups | Alias of choiceGroups with structured add-on groups and choices. |
| `replies` | array \| null | Review replies | Merchant or platform replies attached to a review. |
| `type` | string \| null | Review type |  |
| `updatedAt` | string \| null | Updated at |  |
| `commentPrettyDate` | object \| string \| null | Relative review date |  |
| `isLiked` | boolean \| null | Review liked flag |  |
| `topReviewerTranslationKey` | string \| null | Top reviewer badge key |  |
| `constructId` | string \| null | Offer construct ID |  |
| `quantity` | number \| integer \| null | Offer quantity |  |
| `usedQuantity` | number \| integer \| null | Offer used quantity |  |
| `action` | object \| null | Offer action |  |
| `isFullBasketApplicable` | boolean \| null | Offer applies to full basket |  |
| `enrichedFrom` | string \| null | Enriched from vendor |  |
| `scrapedAt` | string \| null | Scraped at |  |
| `locationResolution` | object \| null | Location resolution | Location used for collection, including the requested place, resolved name and area level. relaxed is true when a broader area was used than requested. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/foodora-menus.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `itemType` | restaurant | restaurant | restaurant |
| `id` | n9th | n1ki | j0vr |
| `code` | n9th | n1ki | j0vr |
| `vendorCode` | n9th | n1ki | j0vr |
| `slug` | max-egertorget | loren-kiosk-and-grill-halal | pizza-baronen-lilleaker |
| `name` | Max - Egertorget | Løren Kiosk & Grill (Halal) | Pizza Baronen Lilleaker |
| `title` | Max - Egertorget | Løren Kiosk & Grill (Halal) | Pizza Baronen Lilleaker |
| `url` | https://foodora.no/restaurant/n9th/max-egertorget | https://foodora.no/restaurant/n1ki/loren-kiosk-and-grill-halal | https://foodora.no/restaurant/j0vr/pizza-baronen-lilleaker |
| `market` | no | no | no |
| `latitude` | 59.91277313 | 59.93115 | 59.9221934 |
| `longitude` | 10.741786 | 10.79177 | 10.6382942 |
| `rating` | 3.7 | 3.9 | 4 |
| `reviewNumber` | 4719 | 4858 | 10 |
| `reviewWithCommentNumber` | 0 | 0 | 0 |
| `cuisines` | ["Vegetarian","Burger"] | ["American"] | ["Middle Eastern","Pizza","Desserts","Burger","Turkish","Kebab"] |
| `cuisineKeys` | ["vegetar","burger"] | ["amerikansk"] | ["middle-eastern-mediterranean","pizza","dessert","burger","tyrkisk","kebab"] |
| `chain` | Max | Kiosk og Grill | Pizza Baronen |
| `chainCode` | ck2ep | ch3zq | cz7pl |
| `city` | Oslo | Oslo | Oslo |
| `postCode` | 0159 | 0585 | 0284 |
| `streetAddress` | Karl Johans gate 18C | Lørenveien 40 | Lilleakerveien 47 |
| `address` | Karl Johans gate 18C | Lørenveien 40 | Lilleakerveien 47 |
| `addressLine2` | MAX NORWAY AS | BISMILLAH KIOSK OG GRILL AS |  |
| `legalName` | MAX NORWAY AS | Asr Restaurant AS | PIZZA BARONEN LILLEAKER AS |
| `tradeRegisterNumber` | 917808643MVA | 937442629MVA | 834898772MVA |
| `ncrToken` | POt+BQobn4iwgL1IordoPeb0dvo99Vx0uTLni8LrpYYId/fFfL6uk3pxNDlYnxlxYq9igw/IsL/i6bE… | tHtyBfYKdr9iwIGj2pf7Jy3soG8B3L4X6XuW5X+eNNYQbdGP5tuMd4VimxERqzeMO8MTClj1JUcP5Ne… | MsMmP8y6sTPl2YXLh+kCRqqUbLSAmq7ezH7WfnjgJfr4JVSknOaWVCXEZoARt4jgIIp7S6iX9g6+G38… |
| `deliveryFeeType` | amount | amount | amount |
| `deliveryProvider` | platform_delivery | platform_delivery | platform_delivery |
| `minimumOrderAmount` | 150 | 150 | 150 |
| `minimumDeliveryFee` | 49 | 99 | 49 |
| `minimumDeliveryTime` | 30 | 30 | 30 |
| `minimumPickupTime` | 15 | 15 | 15 |
| `isActive` | true | true | true |
| `isDeliveryEnabled` | true | true | true |
| `isPickupEnabled` | true | true | true |
| `isNew` | false | false | false |
| `isPremium` | true | true | true |
| `isBestInCity` | false | false | false |
| `vertical` | restaurants | restaurants | restaurants |
| `verticalParent` | Restaurant | Restaurant | Restaurant |
| `verticalSegment` | restaurants | restaurants | restaurants |
| `verticalTypeIds` | ["restaurants"] | ["restaurants"] | ["restaurants"] |
| `primaryCuisineId` | 49 | 51 | 37 |
| `foodCharacteristics` | [{"id":177,"name":"Vegetarian","is_halal":false,"is_vegetarian":false},{"id":17… | [{"id":80,"name":"Red Bull","is_halal":false,"is_vegetarian":false},{"id":171,"… |  |
| `loyaltyProgramEnabled` | false | false | false |
| `loyaltyPercentageAmount` | 0 | 0 | 0 |
| `serviceFeePercentageAmount` | 0 | 0 | 0 |
| `serviceTaxPercentageAmount` | 0 | 0 | 0 |
| `vatPercentageAmount` | 0 | 0 | 0 |
| `vendorPoints` | 4241 | 4191 | 3057 |
| `score` | 0 | 0 | 0 |
| `tag` | NEXTGEN_FEATURED_TAG | NEXTGEN_FEATURED_TAG | NEXTGEN_FEATURED_TAG |
| `tags` | [{"code":"FEAT","text":"NEXTGEN_FEATURED_TAG"},{"code":"VOUCHER","text":"180kr … | [{"code":"FEAT","text":"NEXTGEN_FEATURED_TAG"},{"code":"DEAL","text":"Up to 50%… | [{"code":"FEAT","text":"NEXTGEN_FEATURED_TAG"},{"code":"DEAL","text":"Up to 20%… |
| `heroImage` | https://images.deliveryhero.io/image/fd-no/LH/n9th-listing.jpg | https://images.deliveryhero.io/image/fd-no/LH/n1ki-listing.jpg | https://foodora.dhmedia.io/image/fd-no/LH/j0vr-listing.jpg |
| `heroListingImage` | https://images.deliveryhero.io/image/fd-no/LH/n9th-listing.jpg | https://images.deliveryhero.io/image/fd-no/LH/n1ki-listing.jpg | https://foodora.dhmedia.io/image/fd-no/LH/j0vr-listing.jpg |
| `description` | Burgere av gode råvarer |  |  |
| `budget` | 2 | 3 | 2 |
| `webPath` | https://foodora.no/restaurant/n9th/max-egertorget | https://foodora.no/restaurant/n1ki/loren-kiosk-and-grill-halal | https://foodora.no/restaurant/j0vr/pizza-baronen-lilleaker |
| `redirectionUrl` | https://foodora.no/restaurant/n9th/max-egertorget | https://foodora.no/restaurant/n1ki/loren-kiosk-and-grill-halal | https://foodora.no/restaurant/j0vr/pizza-baronen-lilleaker |
| `metadata` | {"has_discount":true,"timezone":"Europe/Oslo","close_reasons":[],"available_in"… | {"has_discount":true,"timezone":"Europe/Oslo","close_reasons":[],"available_in"… | {"has_discount":true,"timezone":"Europe/Oslo","close_reasons":[],"available_in"… |
| `distance` | 0.594 | 2.923 | 6.415 |
| `characteristics` | {"cuisines":[{"id":58,"name":"Vegetarian","url_key":"vegetar","main":false},{"i… | {"cuisines":[{"id":51,"name":"American","url_key":"amerikansk","main":true}],"f… | {"cuisines":[{"id":77,"name":"Middle Eastern","url_key":"middle-eastern-mediter… |
| `customerType` | all | all | all |
| `premiumPosition` | 0 | 1 | 2 |
| `isPromoted` | false | false | false |
| `isPreferredPartner` | false | false | false |
| `hasOnlinePayment` | true | true | true |
| `hasDeliveryProvider` | true | true | true |
| `maximumExpressOrderAmount` | 0 | 0 | 0 |
| `isPreorderEnabled` | true | true | true |
| `isVoucherEnabled` | true | true | true |
| `isVatDisabled` | false | false | false |
| `isVatIncludedInProductPrice` | true | true | true |
| `isVatVisible` | false | false | false |
| `isServiceFeeEnabled` | false | false | false |
| `isServiceTaxEnabled` | false | false | false |
| `isServiceTaxVisible` | false | false | false |
| `isNewUntil` | 2017-10-15T00:00:00Z | 2019-06-29T00:00:00Z | 2026-10-17T00:00:00Z |
| `acceptsInstructions` | false | true | true |
| `isTest` | false | false | false |
| `isMealForOneVendor` | false | false | false |
| `isCheckoutCommentEnabled` | false | false | false |
| `isReplacementDishEnabled` | false | false | false |
| `ncrPricingModel` | cpc | cpc | cpc |
| `source` | fdapi_pandora | fdapi_pandora | fdapi_pandora |
| `scrapedAt` | 2026-11-26T00:06:32.211573+00:00 | 2026-11-26T00:06:32.211584+00:00 | 2026-11-26T00:06:32.211586+00:00 |
| `locationResolution` | {"requested":"oslo","requestedLevel":"city","level":"city","source":"seed","nam… | {"requested":"oslo","requestedLevel":"city","level":"city","source":"seed","nam… | {"requested":"oslo","requestedLevel":"city","level":"city","source":"seed","nam… |
| `rowType` | restaurant | restaurant | restaurant |
| `restaurantId` | n9th | n1ki | j0vr |
| `restaurantName` | Max - Egertorget | Løren Kiosk & Grill (Halal) | Pizza Baronen Lilleaker |
| `restaurantUrl` | https://foodora.no/restaurant/n9th/max-egertorget | https://foodora.no/restaurant/n1ki/loren-kiosk-and-grill-halal | https://foodora.no/restaurant/j0vr/pizza-baronen-lilleaker |
| `restaurantCity` | Oslo | Oslo | Oslo |
| `restaurantAddress` | Karl Johans gate 18C, 0159, Oslo | Lørenveien 40, 0585, Oslo | Lilleakerveien 47, 0284, Oslo |
| `addressCheck` | {"status":"ok","precision":"address","countryCode":"NO","distanceKm":0.02,"refe… | {"status":"ok","precision":"address","countryCode":"NO","distanceKm":0.01,"refe… | {"status":"ok","precision":"postal","countryCode":"NO","distanceKm":0.23,"refer… |

The sample hides public restaurant phone numbers; the delivered file can include them if Foodora publishes them.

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
Use the OpenData MCP server to collect Foodora Restaurants data. Request: Foodora country site: Norway; City: oslo. Return up to 20 rows (one row per entity) as a table with these columns: itemType, id, code, vendorCode, slug, name, title, url, market, latitude. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Foodora Restaurants (94 columns, one row per entity). Filter by cuisine to compare pizza or burger restaurants. Sort by minimum delivery fee to compare delivery costs. Compare ratings alongside review counts for restaurants in the same city. Use only the values in the file and point out empty columns instead of guessing. Note: The sample hides public restaurant phone numbers; the delivered file can include them if Foodora publishes them.
```

## n8n, Clay and Make

All three run `lentic_clockss/foodora-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~foodora-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"market": "no", "citySlug": "oslo", "cuisineSlug": "pizza", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/foodora-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/foodora-scraper",
  "input": {
    "market": "no",
    "citySlug": "{{City or place}}",
    "cuisineSlug": "pizza",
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

### How much does it cost to scrape Foodora?

The Actor uses pay-per-event pricing. The start event costs **$0.005 per GB of allocated memory, with a minimum of one event**. At the default **512 MB**, the start fee is **$0.005**. Platform usage is included in these prices.

| Apify plan | Start fee at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.002 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

- `maxResults` applies to each URL in `startUrls`, or the single input in other modes. It defaults to 70; larger requests are collected in parts of 70, up to the input maximum of 500.
- Restaurant, menu, review, offer and discovery rows share that limit. Requesting five rows does not mean five restaurants plus their dishes.
- Free Apify plan runs are capped at 200 rows. This Actor also has a 10-run allowance for Free-plan users, enforced when per-user usage can be determined.
- Set **Maximum cost per run** (`maxTotalChargeUsd` in the API) to cap the whole run. Collection can return fewer rows than requested.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: five delivered rows on the Free plan at 512 MB cost `5 × $0.003 + $0.005 = $0.020`. A run with no delivered rows has no row charges, but still incurs its start fee.

### Limitations

- Coverage is Norway, Sweden, Austria, Hungary and the Czech Republic; Foodpanda is a separate service and is not included.
- Individual dishes, dish prices, cuisine-only filters and starting from restaurant links are not included.
- A city not found in the chosen country falls back to that country’s capital; you can request 1 to 100,000 rows, but fewer may match.
- Courier locations, rider details, back-office sales figures and food orders on your behalf are excluded.

- Listings depend on location, service type and source availability; shops may have limited coverage.
- Complete menus, all cities, all reviews and every offer are not guaranteed.
- Dish variants are capped at 50. Prices and availability can change after collection.
- Checkout, payments, private account data and order history are outside scope.
- A broadened location must not be treated as an exact match to the requested district or postal code.

## FAQ

**What information is in the Foodora restaurants file?**

Each row describes one restaurant, with its name, cuisines, photos and page link. You can compare ratings, review counts, minimum order amounts and delivery fees in the country site’s currency. Addresses, map positions and public business details help identify each place. Public phones can appear. The sample on this page shows the exact column names.

**How do I choose the country and city for Foodora?**

Pick the country under Foodora country site and type the City as written in the Foodora web address, for example oslo for Oslo or budapest for Budapest; Vienna, Prague and Gothenburg also work as typed. Both are required, and a city not found in the chosen country gives that country's capital instead. Each row is one restaurant; restaurant links, dish rows and a cuisine filter are not part of this form.

**Which Foodora countries are covered?**

Public Foodora restaurant pages in Norway, Sweden, Austria, Hungary and the Czech Republic, each priced in its own currency. Courier GPS, rider data and back-office sales figures are not included, and nothing is ordered for you; rows can include the restaurant's public phone number, legal name and trade register number where Foodora shows them. You can order any whole number of rows from 1 to 100,000; fewer may match the city.

**Can I compare Vienna restaurants on Foodora?**

Yes. Choose Austria under Foodora country site and enter wien as the City; you can compare restaurant names, cuisines and ratings, with minimum order amounts in euro. Dish menus and dish prices are not part of this file. For a city overview elsewhere, order Oslo under Norway and count pizza and burger places by their cuisines.

**How long does it take to get a Foodora restaurants file?**

Foodora restaurant pages are collected after you pay, so the restaurant list matches that day. Most orders arrive within 24–48 hours of payment and all within 72 hours, as a CSV on the order page. If the city yields fewer rows than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Foodora?**

Use public data responsibly. You are responsible for checking site terms and applicable data protection law. Processing personal data requires a lawful basis; public visibility alone does not establish permission for every use.

**Why did my run end as ABORTED?**

A run can be stopped by you or another caller. Check its log and status message. Already delivered rows remain in the dataset, but an aborted run does not promise automatic continuation or delivery of unfinished work.

**How many results can I get?**

Set maxResults from 1 to 500 per input. The default is 70, while an empty-input example requests at most 3. Free-plan and maximum-cost limits can reduce the total, as can source availability.

**Why are some fields empty?**

Foodora does not supply every field for every restaurant or market. An omitted menuAvailable is not proof of an empty menu; it can mean the menu was not observed or no dish matched menuKeyword .

**Which place names can I use?**

Use local city keys such as wien , praha and goteborg . Aliases vienna , prague and gothenburg are mapped automatically. Districts, postal codes and regions can also be resolved; inspect locationResolution to see whether a broader area was used.

**Why did I get fewer menu items than expected?**

The restaurant row and any reviews or offers consume the same limit as dishes. maxMenuItemsPerRestaurant adds a separate dish cap, default 20. Increase the relevant limits or disable unneeded row types. menuTruncated signals that more dishes were available than loaded.

**Does this collect a whole country's restaurants?**

Location-based listings and keyword searches do not guarantee national coverage. enumerateRestaurants follows the public restaurant catalog, still subject to availability and row limits. Unavailable restaurant details are skipped.

## Related food delivery sources

- [Deliveroo Restaurants & Menus | Dishes, Prices & Markets](deliveroo-com.md)
- [DoorDash Restaurants | Ratings, Price Ranges & Delivery Fees](doordash-com.md)
- [Foodpanda Restaurants | Cuisines, Ratings & Vendor Codes](foodpanda-com.md)
- [GrabFood Restaurants & GrabMart Shops | Ratings & Fees](grab-com.md)
- [iFood Brazil Restaurants | Names, Merchant IDs & Links](ifood-com-br.md)
- [PedidosYa Restaurants | Ratings, Delivery Prices & Markets](pedidosya-com.md)
- [Rappi Stores | Ratings, Delivery Costs & Delivery Times](rappi-com.md)
- [Talabat Restaurants & Menus | Dishes, Prices & Area IDs](talabat-com.md)
- [Uber Eats Stores | Ratings, Price Levels & Delivery Times](ubereats-com.md)
- [Wolt Restaurants & Venues | Ratings, Price Range & Fees](wolt-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
