# Talabat Restaurants & Menus | Dishes, Prices & Area IDs

**Talabat 餐厅与菜单｜菜品、价格与区域 ID**

Food delivery / 外卖 · Source: talabat.com · Full web page: [https://kaneliu120.github.io/datasets/talabat-com/](https://kaneliu120.github.io/datasets/talabat-com/)

A CSV file of public Talabat restaurant pages for the delivery area you choose in the UAE, Saudi Arabia, Kuwait, Qatar, Egypt or nearby markets, with menu items and local prices.

| | |
|---|---|
| Coverage | Talabat restaurants, merchant profiles, menu items, promotions and delivery areas across nine Middle East markets, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Catalog: country-wide public merchants (`catalog`), Merchant: one public brand profile (`merchant`), Sitemap: merchant URLs (`sitemap`), Area: restaurants in one delivery area (`area`), Restaurant: branch details and optional menu rows (`restaurant`), Cuisine: restaurants of one cuisine (`cuisine`), Discover areas (`discoverAreas`), Discover cities (`discoverCities`), Discover cuisines in an area (`discoverCuisines`), Chain: branches of one brand in an area (`chain`), City: discover links on a city page (`city`), Cuisines hub: discover cuisine links (`cuisinesHub`), Vertical hub (groceries, pharmacies ...) (`vertical`), Country home page (`home`), Start URLs (`startUrls`), Search: keyword in one area (`search`) |
| Markets (9) | uae, kuwait, ksa, qatar, bahrain, egypt, oman, jordan, iraq |
| Row contract | 1 row = 1 entity. Each row describes a Talabat restaurant or one of its dishes for the Talabat delivery area page you paste. |
| Output fields | 49 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/talabat-menus) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/talabat-menus?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/talabat-menus) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/talabat-menus.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/talabat-com/openapi.json) |
| Apify Store | [Apify Actor talabat-scraper](https://apify.com/lentic_clockss/talabat-scraper) |
| RapidAPI | [RapidAPI listing (Food Delivery Data team)](https://rapidapi.com/opendata-best-food-delivery-data/api/talabat-middle-east-restaurants-and-menus) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-talabat-com.opendata.best/s/talabat-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source talabat-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/talabat-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/talabat-menus.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/talabat-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/talabat-com/](https://kaneliu120.github.io/datasets/talabat-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/talabat-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

## Overview

You get a file of public Talabat restaurants and dishes for one delivery area. Each row describes a restaurant or a menu item, with menu details for the first five restaurants.

Restaurant names, cuisines, ratings and delivery fees help you compare places to order from. Dish names, menu sections, prices and currencies help you compare meals. Branch references connect dishes to their restaurants, and page links let you review them.

Coverage includes the UAE, Saudi Arabia, Kuwait, Bahrain, Oman, Qatar, Egypt and Jordan.

### What the file contains

- **Restaurants and cuisines.** You can see restaurant names, cuisines and ratings, with branch references and page links.
- **Dishes and local prices.** You get dish names, menu sections and local prices for the first five restaurants, linked to their restaurant details.
- **Delivery and area details.** You get delivery fees and area references, with the country and currency taken from the delivery area page.

### What does Talabat Scraper do?

Talabat Scraper collects `talabat.com` data. Select UAE, Kuwait, Saudi Arabia, Qatar, Bahrain, Egypt, Oman, Jordan or Iraq. Available data varies by market and page.

- **Public merchants:** `catalog`, `merchant` and `sitemap` return brand profiles or merchant URLs, not branch menus.
- **Local listings:** `area`, `search`, `cuisine` and `chain` find restaurants for a delivery area.
- **Restaurant details:** `restaurant` returns a branch profile and requested menu data.
- **Discovery:** location, cuisine facet, country and category pages help identify targets.
- **Optional rows:** `includeMenuItems`, `includePromotions`, `includePaymentMethods`, `includeReviews` and `enrichMenus` are off by default. Each added row is billed like a restaurant row.

This is an unofficial Actor, not affiliated with Talabat or Delivery Hero.

### What data can you extract from Talabat?

`rowType` identifies the entity. Optional rows include parent restaurant context. Examples show format, not current prices or ratings.

#### Restaurant rows: `restaurant`

| Field | Description | Example |
| --- | --- | --- |
| `id` | Entity identifier | `754009` |
| `name` | Restaurant name | `Example Restaurant` |
| `url` | Restaurant or brand page | `https://www.talabat.com/kuwait/v-garden` |
| `country` | Country path | `kuwait` |
| `branchId` | Delivery branch identifier, when known | `754009` |
| `restaurantId` | Brand identifier on public profiles | `1234` |
| `identityType` | Identifies public brand profiles | `brand` |
| `rate` | Published rating | `4.2` |
| `deliveryFee` | Published delivery fee | `5` |
| `minimumOrderAmount` | Published minimum order | `20` |
| `cuisineString` | Cuisine labels | `Burgers, Fast Food` |
| `geo` | Coordinates when published | `{"lat":25.1,"lng":55.2}` |
| `menuAvailability` | Public-profile menu status | `not_collected` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00Z` |

#### Menu rows: `menuItem`

| Field | Description | Example |
| --- | --- | --- |
| `productId` | Menu product identifier | `12345` |
| `name` | Product name | `Vegetable Burger` |
| `price` | Listed price, without currency conversion | `18` |
| `sectionName` | Menu section | `Burgers` |
| `restaurantId` | Parent branch identifier | `754009` |
| `restaurantName` | Parent restaurant name | `Example Restaurant` |
| `choiceGroups` | Options and modifiers when choices are enabled | `[{"name": "Size"}]` |
| `choicesNote` | Notes an item has options the menu page lacks | See FAQ |

#### Promotion rows: `promotion`

| Field | Description | Example |
| --- | --- | --- |
| `promotionId` | Promotion identifier | `offer-1` |
| `promotion` | One promotion's source details | `{"id":"offer-1"}` |

#### Payment rows: `paymentMethod`

| Field | Description | Example |
| --- | --- | --- |
| `paymentMethodId` | Payment option identifier | `cash` |
| `paymentMethod` | One payment option | `{"name":"Cash"}` |

#### Review rows: `review`

| Field | Description | Example |
| --- | --- | --- |
| `review` | Published review text | `Order arrived warm.` |
| `reviewDateIso` | Normalized review date when parseable | `2026-10-20T00:00:00Z` |
| `rate` | Review rating | `4` |

#### Merchant URL rows: `restaurantUrl`

| Field | Description | Example |
| --- | --- | --- |
| `url` | Discovered merchant URL | `https://www.talabat.com/kuwait/v-garden` |

#### Area rows: `area`

| Field | Description | Example |
| --- | --- | --- |
| `areaId` | Delivery area identifier | `1174` |
| `areaSlug` | Area path segment | `al-barsha-1` |

#### City rows: `city`

| Field | Description | Example |
| --- | --- | --- |
| `citySlug` | City path segment | `dubai` |

#### Cuisine rows: `cuisine`

| Field | Description | Example |
| --- | --- | --- |
| `cuisineSlug` | Cuisine path segment | `pizza` |

#### Filter rows: `filter`

| Field | Description | Example |
| --- | --- | --- |
| `filterSlug` | Available listing filter | `free_delivery` |

#### Link rows: `link`

| Field | Description | Example |
| --- | --- | --- |
| `url` | Discovered page link | `https://www.talabat.com/uae` |

#### Page rows: `page`

| Field | Description | Example |
| --- | --- | --- |
| `url` | Parsed landing page, not a restaurant | `https://www.talabat.com/uae` |

### How to scrape Talabat

1. Open Talabat Scraper in Apify Console.
2. Choose `country`, then fill a target field or select a discovery mode.
3. Set `maxResults` to 3 for a small first run.
4. Click **Start**, then inspect the dataset and run messages.
5. Download the rows or read them through the API.

Empty input `{}` uses the prefilled Al Barsha 1 area URL with a 3-row allowance, billed normally. With `mode` `auto`, one filled target selects its mode. A public brand URL uses `mode: "merchant"`; a menu URL selects `restaurant`.

#### Catalog
Choose `catalog` for a country directory without an area.

#### Merchant
Choose `merchant` with `merchantSlug` or a public brand URL. Brand IDs are not branch IDs.

#### Sitemap
Choose `sitemap` for merchant URLs. `maxPages` counts XML documents, including the index; `lang: "ar"` selects Arabic entries.

#### Area
Supply `areaId` and `areaSlug`, with optional `filters` or `sort`.

#### Restaurant
Supply `restaurantUrl` or `branchId`; enable `includeMenuItems` for menu rows.

#### Cuisine
Supply `cuisineSlug` with an area; bare cuisine pages may be landing pages.

#### Discover areas
Choose `discoverAreas` for the selected country's area IDs and slugs.

#### Discover cities
Choose `discoverCities` for cities from the area directory.

#### Discover cuisines
Choose `discoverCuisines` with an area for cuisine and filter entries.

#### Chain
Supply `chainName` or `restaurantId` with an area to filter restaurants.

#### City
Supply `citySlug` for city-page links, not a guaranteed complete restaurant list.

#### Cuisines hub
Choose `cuisinesHub` for cuisine discovery links.

#### Vertical
Choose `vertical` and a category such as `groceries` or `talabat-mart`. Results vary by category and market.

#### Home
Choose `home` for country-page discovery.

#### Start URLs
Supply one or more `startUrls` from one country with a matching `country`; do not mix country paths.

#### Search
Supply `searchQuery` and the delivery area to search restaurant names or terms.

### What you can do with it

- Filter by row type to separate restaurants from dishes.
- Compare dish prices within the same currency.
- Count restaurants by cuisine to compare choices in the area.

### Why use this Talabat scraper?

- **Row-based billing:** only delivered rows incur the row charge.
- **Keep delivered data:** rows already written remain available after a stop; undelivered data is not guaranteed after a hard timeout.
- **No proxy setup:** none required.

## 中文说明

每条介绍你粘贴的“Talabat 配送区域页”中的一家餐厅或一道菜。你可以比较餐厅和当地菜品价格，菜品详情仅覆盖前 5 家餐厅。

你会得到一份覆盖一个配送区域的 Talabat 公开餐厅和菜品文件。每条介绍一家餐厅或一道菜单菜品，菜单详情仅包含前 5 家餐厅。

餐厅名称、菜系、评分和配送费方便比较订餐选择。菜品名称、菜单分组、价格和币种方便比较餐食。分店编号将菜品与所属餐厅对应起来，页面链接方便你进一步查看。

覆盖范围包括阿联酋、沙特阿拉伯、科威特、巴林、阿曼、卡塔尔、埃及和约旦。

- **餐厅与菜系**：可查看餐厅名称、菜系和评分，以及分店编号和页面链接。
- **菜品与当地价格**：包含前 5 家餐厅的菜品名称、菜单分组和当地价格，并与所属餐厅详情对应。
- **配送与区域信息**：包含配送费和区域编号，国家及币种取自配送区域页面。

**用法**

- 按记录类型筛选，将餐厅和菜品分开。
- 在同一币种内比较菜品价格。
- 按菜系统计餐厅数，比较区域内的选择。

**限制**

- 每单覆盖一个配送区域页，没有菜系或关键词筛选，也无需账户。
- 菜品详情及任何促销或付款方式记录仅覆盖前 5 家餐厅；之后的餐厅仅有餐厅记录。
- 不含伊拉克、Talabat Mart 生鲜杂货、骑手信息、GPS 信息、内部销售数据和经理私人联系方式。
- 可订购 1 到 100,000 条，价格使用国家站的当地币种。

## Input parameters

All 40 parameters of the Apify Actor `lentic_clockss/talabat-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `catalog`, `merchant`, `sitemap`, `area`, `restaurant`, `cuisine`, `discoverAreas`, `discoverCities`, `discoverCuisines`, `chain`, `city`, `cuisinesHub`, `vertical`, `home`, `startUrls`, `search` | Leave on Auto and fill a target field to select its mode, or choose a mode explicitly. Empty input runs a billed example of up to 3 rows; use Merchant mode for public brand URLs and Restaurant mode for branch menus. |
| `country` | Country | string | default `"uae"`; one of `uae`, `kuwait`, `ksa`, `qatar`, `bahrain`, `egypt`, `oman`, `jordan`, `iraq` | Choose the Talabat country path. Use a country that matches all URLs in the run. |
| `areaId` | Area ID | string | — | Delivery area identifier, such as 1174 for Al Barsha 1 in Dubai. Supply the matching areaSlug for local listings. |
| `areaSlug` | Area slug | string | — | Area slug that goes with the area id (for example al-barsha-1). |
| `searchQuery` | Search query | string | — | Search term for restaurants in a delivery area. Use areaId and areaSlug to choose the location. |
| `restaurantUrl` | Restaurant URL | string | — | Full menu URL for restaurant mode, or /country/slug brand URL for merchant mode |
| `startUrls` | Start URLs | array | — | Talabat links: area listings (/uae/restaurants/1174/al-barsha-1), restaurant menus, cuisine, city or brand pages. One country per run. Each URL gets its own maxResults row allowance. Leave empty to use the verified App API area example. |
| `cuisineSlug` | Cuisine slug | string | — | Cuisine path segment, such as pizza. Include areaId and areaSlug to request restaurants in that area. |
| `citySlug` | City slug | string | — | City path segment for city mode, such as dubai. City pages may return discovery links rather than restaurant rows. |
| `chainName` | Chain name filter | string | — | Restaurant name filter for chain mode. Matches names containing this text within the selected area. |
| `restaurantId` | Restaurant ID | string | — | Brand restaurant identifier for chain mode. This is different from a delivery branch ID. |
| `branchId` | Branch ID | string | — | Delivery branch identifier for restaurant mode. Alternatively, provide its full restaurantUrl. |
| `branchSlug` | Branch slug | string | — | Branch path segment used with branchId to form a restaurant URL. |
| `merchantSlug` | Merchant slug | string | — | Public merchant path segment for merchant mode, such as v-garden. Alternatively, supply a public brand restaurantUrl. |
| `maxResults` | Max results per input | integer | default `70`; 1–500 | Most Dataset rows for each start URL or selected target, across every enabled row type. Default 70; larger numbers are collected in parts of 70. The whole run stops at your maximum total charge. Free plan capped at 200 rows/run. |
| `enrichDetails` | Enrich public merchant details | boolean | default `false` | For catalog/sitemap/public startUrls: replace up to maxEnrich rows with brand profiles, not menus. |
| `market` | Market (alias of country) | string | — | Alternative country field for saved inputs. Prefer country and keep it consistent with all URLs. |
| `lang` | Language path | string | — | Use en or ar for the requested language where available. This does not translate search terms. |
| `vertical` | Vertical hub | string | default `"restaurants"`; one of `restaurants`, `groceries`, `pharmacies`, `talabat-mart`, `flowers`, `donations` | Category for vertical mode. Availability and row types vary by category and country. |
| `filters` | Listing filters | array | — | Listing filters such as free_delivery, top_rated or Offers. Availability depends on the selected area. |
| `sort` | Sort slug | string | — | Listing sort value, such as rating, fastest_delivery, min_order, deliverycharges or a_z. |
| `groceryOnly` | Grocery vendors only | boolean | default `false` | Keep grocery vendors in listing results when the source identifies them as grocery businesses. |
| `includeMenuItems` | Include menu items | boolean | default `false` | Add menu products as separate menuItem rows when available. These rows share maxResults with restaurants and all other row types. |
| `includeChoices` | Include choices/modifiers | boolean | default `true` | Include available menu choices when maxChoicesPerRestaurant is greater than zero. Choices are disabled by the default zero cap. |
| `includePromotions` | Include promotions | boolean | default `false` | Add available promotions as separate billed rows. Off by default; these rows share maxResults. |
| `includePaymentMethods` | Include payment methods | boolean | default `false` | Add available payment options as separate billed rows. Off by default; these rows share maxResults. |
| `includeReviews` | Include reviews | boolean | default `false` | Add available restaurant reviews as separate billed rows. Off by default; these rows share maxResults. |
| `maxReviewsPerRestaurant` | Max reviews per restaurant | integer | default `20`; 0–200 | Maximum review rows per restaurant, within the shared maxResults allowance. |
| `maxChoicesPerRestaurant` | Max choices fetches per restaurant | integer | default `0`; 0–50 | Maximum menu products per restaurant for which choices are requested. Zero disables choice collection. |
| `fetchChannel` | Collection compatibility setting | string | default `"auto"`; one of `auto`, `app_api`, `ssr` | Leave on auto for normal use. This compatibility setting is intended for developer testing. |
| `menuFetch` | Menu compatibility setting | string | default `"app_api"`; one of `app_api`, `ssr`, `auto` | Leave at the default for normal use. This compatibility setting is intended for developer testing. |
| `enrichMenus` | Enrich listing with menus | boolean | default `false` | Request enabled menu or other detail rows for up to maxEnrich restaurants in supported listing modes. Off by default; additional rows are billed separately. |
| `maxEnrich` | Max restaurants to enrich | integer | default `5`; 0–50 | Maximum restaurants eligible for detail, menu or review enrichment. Each enabled row type still shares maxResults. |
| `maxMenuItemsPerRestaurant` | Max menu items per restaurant | integer | default `20`; 0–200 | Per-parent cap for menuItem rows. Menu items share the current input's maxResults allowance. |
| `fetchAllPages` | Fetch all listing pages | boolean | default `false` | Expand listing pagination where supported. maxPages and maxResults still apply. |
| `maxPages` | Max listing pages | integer | default `3`; 1–100 | Maximum listing pages to read; for sitemap mode, this counts XML documents including the index. Detail enrichment has a separate maxEnrich cap. |
| `page` | Listing page | integer | default `1`; 1–100 | First listing page to request, starting at 1. Pagination support depends on the selected mode. |
| `cursor` | Continue from cursor | string | — | Paste RUN_SUMMARY.nextCursor from an earlier run that stopped at its time limit to continue with the same target and settings. The site's own continuation object is pasted as JSON text (for example {"version":1,...}). Usually leave empty. |
| `proxyCountry` | Developer country setting | string | — | Leave empty. Used only by the developer for testing. |
| `workerBaseUrl` | Developer endpoint setting | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Example input**

```json
{
  "mode": "catalog",
  "country": "qatar",
  "maxResults": 3,
  "enrichDetails": true,
  "maxEnrich": 1
}
```

**Example input**

```json
{
  "mode": "merchant",
  "country": "kuwait",
  "merchantSlug": "v-garden",
  "maxResults": 1
}
```

**Example input**

```json
{
  "mode": "sitemap",
  "country": "kuwait",
  "maxPages": 2,
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string \| null | Billed entity type | Entity represented by this billed row: restaurant, menuItem, promotion, paymentMethod, review, restaurantUrl, area, city, cuisine, filter, link or page. |
| `id` | string \| number \| integer \| null | Stable entity ID |  |
| `itemType` | string \| null | Item type | restaurant \| restaurant_detail \| restaurant_url \| menu_item \| cuisine \| area \| link \| page |
| `source` | string \| null | Source host |  |
| `country` | string \| null | Country slug |  |
| `market` | string \| null | Market alias |  |
| `branchId` | string \| number \| integer \| null | Branch ID |  |
| `vendorCode` | string \| null | Vendor / branch code |  |
| `restaurantId` | string \| number \| integer \| null | Restaurant ID |  |
| `restaurantBranchId` | string \| number \| integer \| null | Talabat branch ID |  |
| `brandRestaurantId` | string \| number \| integer \| null | Talabat brand restaurant ID |  |
| `restaurantName` | string \| null | Parent restaurant name |  |
| `restaurantUrl` | string \| null | Parent restaurant URL |  |
| `restaurantCity` | string \| null | Parent restaurant city |  |
| `restaurantAddress` | object \| string \| null | Parent restaurant address |  |
| `identityType` | string \| null | Identity type (brand for public merchants) |  |
| `restaurantSlug` | string \| null | Merchant slug |  |
| `dataSurface` | string \| null | Public source surface |  |
| `menuAvailability` | string \| null | Menu collection status |  |
| `availablePaymentMethods` | array \| null | Public payment methods |  |
| `title` | string \| null | Title |  |
| `name` | string \| null | Name |  |
| `url` | string \| null | URL |  |
| `sourceUrl` | string \| null | Source listing URL | Listing page where this row was discovered; not the restaurant's own URL. |
| `areaId` | string \| number \| integer \| null | Area ID |  |
| `areaSlug` | string \| null | Area slug |  |
| `cuisineSlug` | string \| null | Cuisine slug |  |
| `cuisineString` | string \| null | Cuisine string |  |
| `rate` | string \| number \| null | Rating |  |
| `deliveryFee` | string \| number \| null | Delivery fee |  |
| `minimumOrderAmount` | string \| number \| null | Minimum order |  |
| `productId` | string \| number \| integer \| null | Menu product id |  |
| `price` | string \| number \| integer \| null | Price |  |
| `sectionName` | string \| null | Menu section |  |
| `promotionId` | string \| number \| integer \| null | Promotion ID |  |
| `promotion` | object \| null | Promotion details |  |
| `paymentMethodId` | string \| number \| integer \| null | Payment method ID |  |
| `paymentMethod` | object \| string \| number \| integer \| null | One payment method |  |
| `scrapedAt` | string \| null | Scraped at |  |
| `phones` | array \| null | Merchant phones |  |
| `emails` | array \| null | Merchant emails |  |
| `address` | object \| null | Merchant address |  |
| `geo` | object \| null | Merchant coordinates |  |
| `person` | object \| null | Merchant contact person |  |
| `org` | object \| null | Merchant organization |  |
| `web` | object \| null | Merchant web presence |  |
| `leadSource` | string \| null | Lead source |  |
| `leadReveal` | string \| null | Lead reveal |  |
| `leadAbsences` | object \| null | Reasons contact fields are missing |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/talabat-menus.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Northwind Noodles | Sample Tacos |
| `name` | Northwind Noodles | Sample Tacos |
| `productId` | 10481234 | 20489901 |
| `url` | https://www.talabat.com/store/10481234 | https://www.talabat.com/store/20489901 |
| `price` | $29.99 | $29.99 |
| `country` | United States | United States |
| `areaId` | 10481234 | 20489901 |
| `branchId` | 10481234 | 20489901 |
| `itemType` | store | store |
| `vendorCode` | example | example |

Dish details cover only the first five restaurants; later restaurants appear without menu-item rows.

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
Use the OpenData MCP server to collect Talabat Restaurants & Menus data. Request: Talabat delivery area page: https://www.talabat.com/uae/restaurants/1174/al-barsha-1. Return up to 20 rows (one row per entity) as a table with these columns: title, name, productId, url, price, country, areaId, branchId, itemType, vendorCode. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Talabat Restaurants & Menus (10 columns, one row per entity). Filter by row type to separate restaurants from dishes. Compare dish prices within the same currency. Count restaurants by cuisine to compare choices in the area. Use only the values in the file and point out empty columns instead of guessing. Note: Dish details cover only the first five restaurants; later restaurants appear without menu-item rows.
```

## n8n, Clay and Make

All three run `lentic_clockss/talabat-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~talabat-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "catalog", "country": "qatar", "maxResults": 3, "enrichDetails": true, "maxEnrich": 1}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/talabat-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/talabat-scraper",
  "input": {
    "mode": "catalog",
    "country": "qatar",
    "maxResults": 3,
    "enrichDetails": true,
    "maxEnrich": 1,
    "areaId": "{{Area ID}}"
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).

### How much does it cost to scrape Talabat?

Pricing is pay-per-event. The start event costs $0.005 per GB of memory, minimum one event; at the default 1024 MB, one start costs $0.005. Platform usage is included.

| Apify plan | Start at 1024 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |

Platinum and Diamond have the same row price as Business.

`maxResults` applies to each start URL or selected target, across all enabled row types. It defaults to 70; larger requests are collected in parts of 70. The Free plan is capped at 200 rows per run and 10 runs. The whole run stops at **Maximum cost per run** (`maxTotalChargeUsd`).

Example: three URLs delivering 5 rows each produce 15 rows. On the Free plan, one start at 1024 MB costs `15 × $0.003 + $0.005 = $0.050`. The empty-input example, if it delivers 3 rows, costs $0.014.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row, up to 200 rows per run).

### Limitations

- Each order covers one delivery area page without a cuisine or keyword filter, and no account is needed.
- Dish details and any promotion or payment-method rows cover the first five restaurants; later restaurants appear only as restaurant rows.
- Iraq, Talabat Mart groceries, rider details, GPS information, internal sales and private manager contacts are excluded.
- You can order 1 to 100,000 rows, and prices use the country site’s local currency.

- Only the nine listed country paths are accepted.
- Login-only data, ordering and checkout are outside scope.
- Menu items, reviews, choices, promotions and payment methods depend on what the source exposes; coverage is not promised.
- City, home and category pages can return discovery links or page rows rather than restaurants.
- Sitemap rows initially contain URLs, not invented names or ratings.
- Results are snapshots; source changes can affect repeated runs and pagination.

## FAQ

**What information is in the Talabat menu file?**

Rows describe either restaurants or dishes. Restaurant details include names, cuisines, ratings and delivery fees. Dish details include names, menu sections and prices in the country site’s local currency, such as Saudi riyals on the Saudi site. Branch references connect dishes to restaurants, and links let you review the pages.

**How do I pick the delivery area for a Talabat order?**

Open talabat.com, choose the country and delivery area, and paste the address of that area's restaurant list into the Talabat delivery area page box, such as https://www.talabat.com/uae/restaurants/1174/al-barsha-1. The country is taken from the address. There is no cuisine or keyword filter; the order covers the restaurants that deliver to that one area.

**Which countries are in the Talabat data, and are groceries included?**

Talabat delivery areas in the UAE, Saudi Arabia, Kuwait, Bahrain, Oman, Qatar, Egypt and Jordan are covered, one area page per order. Orders cover restaurants; Talabat Mart groceries are not part of this product. Rider data and private contacts of store managers are never collected. An order can ask for 1 to 100,000 rows.

**How can I compare Talabat menu prices between Dubai and Riyadh?**

Place one order per delivery area, for example one area page in Dubai and one in Riyadh, with the same row maximum. Each file lists dishes with name, price and the restaurant title, so you can line up the same dish across restaurants and cities. Each price is in the local currency of its country site, so convert before comparing.

**When will my Talabat menu file be delivered?**

Usually within 24–48 hours of payment, and at the latest 72 hours after it. The restaurant and dish rows are read from Talabat after the order, so prices are those shown on the day of collection. Should the delivery area give fewer rows than you paid for, the amount for the missing rows goes to your account balance automatically. You download the file from your order page.

**Is it legal to scrape Talabat?**

This Actor collects public data. You are responsible for Talabat's terms and applicable data-protection law. Personal data needs a lawful basis.

**Why did my run end as ABORTED?**

A queued-status message can indicate an automatic pause, not a failed collection; see the timeout section. A manual abort is different and does not resume.

**How many results can I get?**

Set maxResults from 1 to 500 per input. Available data, pagination, your maximum charge and Free-plan caps can reduce delivery. Optional rows share the allowance. Menu choices attach to menuItem rows as choiceGroups ; they are not a billed choice row type.

**Why are some fields empty?**

Talabat exposes different fields on brand, branch and discovery pages. A missing rating, address or menu does not prove the restaurant lacks one; unavailable source fields stay empty.

**Why do I need an area?**

Availability is location-dependent. Use discoverAreas first, then copy areaId and areaSlug for your country.

**Why does a cuisine page return no restaurants?**

A bare cuisine page can be a landing page; add an area to cuisineSlug for local restaurants.

**Does catalog mode include menus?**

No. catalog , merchant and sitemap do not collect menus. enrichDetails replaces up to maxEnrich rows with public profiles; failed enrichment keeps the row.

## Related food delivery sources

- [Deliveroo Restaurants & Menus | Dishes, Prices & Markets](deliveroo-com.md)
- [DoorDash Restaurants | Ratings, Price Ranges & Delivery Fees](doordash-com.md)
- [Foodora Restaurants | Cuisines, Ratings & Delivery Fees](foodora-com.md)
- [Foodpanda Restaurants | Cuisines, Ratings & Vendor Codes](foodpanda-com.md)
- [GrabFood Restaurants & GrabMart Shops | Ratings & Fees](grab-com.md)
- [iFood Brazil Restaurants | Names, Merchant IDs & Links](ifood-com-br.md)
- [PedidosYa Restaurants | Ratings, Delivery Prices & Markets](pedidosya-com.md)
- [Rappi Stores | Ratings, Delivery Costs & Delivery Times](rappi-com.md)
- [Uber Eats Stores | Ratings, Price Levels & Delivery Times](ubereats-com.md)
- [Wolt Restaurants & Venues | Ratings, Price Range & Fees](wolt-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
