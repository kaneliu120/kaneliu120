# Mercado Libre Listings | LatAm Multi-Site Prices & Links

**Mercado Libre 商品表｜拉美多站点售价与链接**

E-commerce / 电商 · Source: mercadolibre.com.ar · Full web page: [https://kaneliu120.github.io/datasets/mercadolibre-com/](https://kaneliu120.github.io/datasets/mercadolibre-com/)

A spreadsheet of public Mercado Libre products from the Imported goods (compra internacional) or Supermarket (supermercado) page in Argentina, Brazil or Mexico, with recorded prices and currency.

| | |
|---|---|
| Coverage | Mercado Libre and Mercado Livre official stores, storefronts, seller profiles, curated landings and category data across 18 Latin American markets, one row per entity. |
| Collection modes | Auto (choose from your input) (`auto`), Deals (unavailable: login required) (`ofertas`), Category listings (unavailable: login required) (`category`), Product search (unavailable: login required) (`search`), Product details (unavailable: login required) (`product`), Category record and children (`categories`), Store identity (`tienda`), Official-store directory (`tiendas`), Seller nickname lookup (`perfil`), International-shopping or supermarket grid (`landing`), Category navigation (`nav`), Marketplace metadata (`api`), Storefront and item identifiers (`storefront`) |
| Row contract | 1 row = 1 entity. Each row is one public Mercado Libre product shown on your chosen page. |
| Output fields | 55 documented; free sample has 31 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/mercadolibre-listings) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/mercadolibre-listings?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/mercadolibre-listings) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/mercadolibre-listings.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/mercadolibre-com/openapi.json) |
| Apify Store | [Apify Actor mercadolibre-scraper](https://apify.com/lentic_clockss/mercadolibre-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/mercadolibre-com/openapi.json) |
| RapidAPI | [RapidAPI listing (OpenData Best-Default team)](https://rapidapi.com/opendata-best-opendata-best-default/api/mercado-libre-latin-america-stores-and-catalog) |
| API.market | [API.market listing](https://api.market/store/opendata-best/mercadolibre-latam) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-mercadolibre-com.opendata.best/s/mercadolibre-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source mercadolibre-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/mercadolibre-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/mercadolibre-listings.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/mercadolibre-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/mercadolibre-com/](https://kaneliu120.github.io/datasets/mercadolibre-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/mercadolibre-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/mercadolibre-latam` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/mercadolibre-com/v1/stores` (402 quote, USDC on Base).

## Overview

You get a file with one row per product, read from the public Mercado Libre product page you choose.

You can see product titles and reference numbers, with links to the listings and catalog references if available. Each row includes a price and its recorded currency; check the currency column before comparing prices across country sites. You can see the country site, chosen product page and result position, with any public shipping or seller text; seller text can be empty.

Coverage is Imported goods (compra internacional) and Supermarket (supermercado) pages in Argentina, Brazil and Mexico.

### What the file contains

- **Products and links.** You can see product titles and reference numbers, with links to the listings and catalog references if available.
- **Prices and currency.** Each row includes a price and its recorded currency; check the currency column before comparing prices across country sites.
- **Country and page details.** You can see the country site, chosen product page and result position, with any public shipping or seller text; seller text can be empty.

### What does Mercado Libre Scraper do?

The Actor collects marketplace data for seller research, catalog organization and assortment comparisons. Choose one country and one mode per run. It is unofficial and is not affiliated with Mercado Libre.

- **Stores:** `tienda`, `tiendas`, `perfil` and `storefront` return store or seller records.
- **Products:** `landing` collects product grids. `search`, `product`, `category` and `ofertas` are unavailable because Mercado Libre shows those pages only to signed-in visitors; they stop with `INVALID_INPUT:` before any request and deliver no rows.
- **Categories and metadata:** `categories`, `nav` and `api` return category information, navigation entries or resource records.
- **Seller details:** `enrichDetails` defaults to `true`. With `storeSlug`, listing rows can receive seller information only when their seller identity matches that store. It does not add separate store rows.

The country selector accepts 18 hosts: Argentina, Mexico, Brazil, Chile, Colombia, Peru, Uruguay, Venezuela, Ecuador, Bolivia, Guatemala, Costa Rica, Panama, Dominican Republic, Honduras, Nicaragua, El Salvador and Paraguay. A selectable country does not guarantee every mode is available there.

### What data can you extract from Mercado Libre?

Fields vary by mode; store rows do not have product prices. Common fields identify the country, source link and collection time.

#### Common fields

| Field | Description | Example |
| --- | --- | --- |
| `mode` | Collection mode | `tienda` |
| `siteId` | Marketplace identifier | `MLA` |
| `countrySite` | Country host | `mercadolibre.com.ar` |
| `title` | Product title, store name or category label | `Example Store` |
| `permalink` | Source link | `https://www.mercadolibre.com.ar/tienda/2bambu` |
| `scrapedAt` | Collection timestamp | `2026-10-24T08:00:00Z` |

#### Store and seller rows

| Field | Description | Example |
| --- | --- | --- |
| `store_slug` | Store URL name | `2bambu` |
| `shop_name` | Public store name | `Example Store` |
| `seller_id` | Seller identifier, when present | `123456789` |
| `official_store_id` | Official-store identifier | `1234` |
| `followers` | Published follower count | `250` |
| `nickname` | Seller nickname in `perfil` | `EXAMPLESELLER` |
| `storefront_id` | Storefront identifier | `example-storefront-id` |
| `item_ids` | Item identifiers found in a `storefront` row | `["MLA1917258137"]` |
| `org` | Seller identity and store link | `{"name":"Example Store"}` |
| `leadAbsences` | Reasons contact or identity fields are unavailable | `{}` |

#### Product rows

| Field | Description | Example |
| --- | --- | --- |
| `item_id` | Listing identifier | `MLA1917258137` |
| `catalog_id` | Catalog identifier on a grid | `MLA64352063` |
| `price` | Displayed price | `12999.9` |
| `currency` | Currency code | `ARS` |
| `previous_price` | Previous price, when shown | `14999.9` |
| `shipping_text` | Displayed shipping information | `Envío gratis` |

#### Category, navigation and metadata rows

| Field | Description | Example |
| --- | --- | --- |
| `category_id` | Category identifier | `MLA1055` |
| `category_name` | Category name | `Celulares y Smartphones` |
| `category_slug` | Category URL name | `celulares-y-telefonos` |
| `path_from_root` | Category ancestry | `[]` |
| `children` | Immediate child-category descriptions | `[]` |
| `children_count` | Number of immediate children | `0` |

The `api` mode retains fields supplied by the selected resource, so its rows differ between countries, payment methods and attributes. A `storefront` row contains an identifier list, not one fully described product per identifier.

### How to scrape Mercado Libre

1. Open Mercado Libre Scraper in Apify Console.
2. Keep `mode` as `tiendas` to list official stores, one row per store. For one store, set `mode` to `tienda` and keep or replace `storeSlug` `2bambu`.
3. Choose `countrySite` and set `maxResults` to 1–5.
4. Click **Start** and wait for delivery.
5. Download the dataset or read it through the API.

Empty JSON input `{}` selects the sample store, `tienda`, and at most one row. Normal event charges apply. With `mode` set to `auto`, one target field selects its matching mode. Explicit target-free modes keep your chosen row limit instead of starting the example.

#### Store: `tienda`

Fill `storeSlug` from a `/tienda/` link, or `/loja/` in Brazil. One store produces one store row, not its entire catalog.

#### Store directory: `tiendas`

Choose this mode explicitly. It returns official-store directory entries for the selected country, up to the row limit.

#### Seller profile: `perfil`

Fill `nickname` to resolve a seller identifier. An unresolved nickname does not produce a charged placeholder row.

#### Storefront: `storefront`

Choose this mode and supply `storeSlug` or `storefrontId`. It returns one store record with any item identifiers found.

#### Product grid: `landing`

Choose `importados` for international-shopping products or `market` for the supermarket grid. Availability varies by country.

#### Category record: `categories`

Supply `categoryId`, or use the country-specific default ending in `1055`. One category record contains its ancestry and immediate children; this is not a recursive catalog export.

#### Navigation: `nav`

Choose this mode explicitly for category navigation entries and links. No target field is required.

#### Marketplace metadata: `api`

Select `countries`, `classified_locations`, `payment_methods`, `domain_discovery`, `categories` or `attributes`. For `domain_discovery`, also fill `keyword` to request category suggestions.

#### Unavailable modes: `search`, `product`, `category`, `ofertas`

Mercado Libre sends anonymous visitors on product search, product pages, category listings and deals to an account-verification page, in every country. A run that selects one of these modes, or fills `keyword`, `keywords`, `categorySlug` or a product field so that automatic selection picks one, stops with `INVALID_INPUT:` and a list of available modes. It makes no request and delivers no rows. Use `landing` for product grids, `tienda` or `storefront` for one store, and `categories` for category records.

### What you can do with it

- Compare prices only after checking the recorded currency.
- Filter by country site when combining files from several countries.
- Count distinct product reference numbers to avoid counting a listing twice.

### Why use this Mercado Libre scraper?

- **Row-based billing:** pay for delivered rows, plus the start fee, not attempted pages.
- **Saved output:** rows already written remain in the dataset. A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Input feedback:** inspect `INPUT_REPORT`; `RUN_SUMMARY` describes the result and `ERROR_SUMMARY` records handled failures.
- **Missing-data handling:** unavailable contact fields stay empty with absence reasons, rather than invented details.
- **No proxy setup:** you do not need to set up proxies or supply a marketplace account for the public modes.

## 中文说明

每条是一件所选页面上公开展示的 Mercado Libre 商品。“国家站”选“阿根廷”、“巴西”或“墨西哥”，再在“商品列表页”选“进口商品（compra internacional）”或“超市（supermercado）”。

你会得到一份文件，每条是一件商品，来自你所选的 Mercado Libre 公开商品列表页。

你可以查看商品标题和识别编号、商品链接，以及有提供的目录编号。每条含价格及其记录的币种；跨国家站比较价格前，请先检查币种这一列。你可以查看国家站、所选商品列表页和结果位置，以及公开的配送说明或卖家文字；卖家文字可能为空。

覆盖阿根廷、巴西和墨西哥的“进口商品（compra internacional）”及“超市（supermercado）”页面。

- **商品与链接**：你可以查看商品标题和识别编号、商品链接，以及有提供的目录编号。
- **价格与币种**：每条含价格及其记录的币种；跨国家站比较价格前，请先检查币种这一列。
- **国家站与页面详情**：你可以查看国家站、所选商品列表页和结果位置，以及公开配送说明或卖家文字；卖家文字可能为空。

**用法**

- 先检查记录的币种，再比较价格。
- 合并多个国家的文件时，按国家站筛选。
- 统计不重复的商品识别编号，避免重复计算同一商品。

**限制**

- 每笔订单读取一页“进口商品（compra internacional）”或“超市（supermercado）”，通常含几十件商品。
- 订购条数超过该页商品数量，也不会多出条目。
- 关键词搜索、分类页、优惠页和商品状况筛选需登录，这里不提供。
- 不含 Mercado Pago 记录、RFC 或 CNPJ 等卖家税号、卖家私人联系方式，也不代你购买或发消息。

## Input parameters

All 25 parameters of the Apify Actor `lentic_clockss/mercadolibre-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `ofertas`, `category`, `search`, `product`, `categories`, `tienda`, `tiendas`, `perfil`, `landing`, `nav`, `api`, `storefront` | Auto selects a mode from the target you supply; empty input selects one example store. The form starts with tiendas, the official-store directory, which returns one row per store up to maxResults. Choose target-free modes explicitly. Search, product, ofertas and category need a signed-in account, so they stop with INVALID_INPUT and no rows. |
| `countrySite` | Country site | string | default `"mercadolibre.com.ar"`; one of `mercadolibre.com.ar`, `mercadolibre.com.mx`, `mercadolivre.com.br`, `mercadolibre.cl`, `mercadolibre.com.co`, `mercadolibre.com.pe`, `mercadolibre.com.uy`, `mercadolibre.com.ve`, `mercadolibre.com.ec`, `mercadolibre.com.bo`, `mercadolibre.com.gt`, `mercadolibre.com.cr`, `mercadolibre.com.pa`, `mercadolibre.com.do`, `mercadolibre.com.hn`, `mercadolibre.com.ni`, `mercadolibre.com.sv`, `mercadolibre.com.py` | Choose a Mercado Libre or Mercado Livre country host. A recognized siteId, such as MLA, MLM or MLB, overrides this selection; availability varies by country and mode. |
| `storeSlug` | Store URL name | string | — | Use the store name from a /tienda/ URL, or /loja/ in Brazil, such as 2bambu. Auto selects tienda; specify storefront explicitly to request its item identifiers. |
| `nickname` | Seller nickname | string | — | Seller nickname for perfil mode. A matching profile returns a seller identifier; an unresolved nickname produces no seller row. |
| `storefrontId` | Storefront identifier | string | — | Identifier for storefront mode. Alternatively, select storefront and supply storeSlug to look up the identifier from that store. |
| `categorySlug` | Category slug | string | — | Category URL name for category mode, which is unavailable because category listings need a signed-in account. For category records, use categories with categoryId. |
| `keyword` | Search keyword | string | — | Term for api with resource set to domain_discovery. Search mode is unavailable because product search needs a signed-in account. |
| `keywords` | Keywords | array | — | Search terms for search mode, which is unavailable because product search needs a signed-in account. |
| `productUrl` | Product URL | string | — | Product link for product mode, which is unavailable because product pages need a signed-in account. |
| `productId` | Catalog product ID | string | — | Catalog product identifier for product mode, which is unavailable because product pages need a signed-in account. |
| `itemId` | Item ID | string | — | Listing identifier for product mode, which is unavailable because product pages need a signed-in account. |
| `userProductId` | User product ID | string | — | User-product identifier for product mode, which is unavailable because product pages need a signed-in account. |
| `maxResults` | Max rows per keyword or target | integer | default `70`; 1–500 | Maximum rows per keyword or selected target: default 70, maximum 500, with larger requests collected in parts of 70 and spending capped across the run. Free Apify plan: 200 rows per run and 10 runs of this Actor; the example store produces one row. |
| `siteId` | Site ID | string | — | Optional marketplace identifier, such as MLA for Argentina, MLM for Mexico or MLB for Brazil. A recognized identifier overrides countrySite. |
| `categoryId` | Category ID | string | — | Category identifier for categories mode, or a category filter for ofertas. In categories mode, it must match the selected country prefix; the default is the country site ID followed by 1055. |
| `containerId` | Deals collection identifier | string | — | Optional collection identifier from a deals page for ofertas mode. It does not remove page-access restrictions. |
| `price` | Deals price range | string | — | Optional ofertas price range, such as 65000.0-250000.0, using the selected market currency. |
| `installments` | Deals installment filter | string | — | Optional installment filter value taken from a deals page for ofertas mode. |
| `page` | Deals page | integer | default `1`; 1–100 | Starting deals page for ofertas mode, from 1 to 100. Defaults to 1. |
| `landing` | Product grid | string | default `"importados"`; one of `importados`, `market` | Product grid for landing mode: importados selects international shopping and market selects the supermarket. Availability varies by country. |
| `resource` | Metadata resource | string | default `"countries"`; one of `countries`, `classified_locations`, `payment_methods`, `domain_discovery`, `categories`, `attributes` | Resource for api mode: country information, classified locations, payment methods, category suggestions, category records or attributes. For domain_discovery, also supply keyword. |
| `resourceId` | Metadata resource identifier | string | — | Country code for countries or classified_locations, or category ID for categories or attributes. Defaults to the selected country or its category ID ending in 1055. |
| `enrichDetails` | Add matching seller information | boolean | default `true` | Enabled by default: with storeSlug, eligible listing rows receive store information only when their seller identity matches that store. It adds no separate rows and does not provide private phone numbers or email addresses. |
| `workerBaseUrl` | Developer test option | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Input examples**

```json
{
  "mode": "auto",
  "storeSlug": "2bambu",
  "maxResults": 1
}
```

**Input examples**

```json
{
  "mode": "tienda",
  "storeSlug": "2bambu",
  "maxResults": 1
}
```

**Input examples**

```json
{
  "mode": "tiendas",
  "countrySite": "mercadolibre.com.ar",
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string \| null |  |  |
| `mode` | string \| null |  |  |
| `siteId` | string \| null |  |  |
| `countrySite` | string \| null |  |  |
| `item_id` | string \| null |  |  |
| `product_id` | string \| null |  |  |
| `user_product_id` | string \| null |  |  |
| `title` | string \| null |  |  |
| `price` | number \| null |  |  |
| `currency` | string \| null |  |  |
| `permalink` | string \| null |  |  |
| `source_surface` | string \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `parsePath` | string \| null |  |  |
| `previous_price` | number \| null |  |  |
| `discount_label` | string \| null |  |  |
| `installments_text` | string \| null |  |  |
| `shipping_text` | string \| null |  |  |
| `seller_text` | string \| null |  | Seller badge text shown on a product card. A platform badge is not proof of the seller identity; see org where available. |
| `rating_alt_text` | string \| null |  |  |
| `highlight` | string \| null |  |  |
| `page` | integer \| null |  |  |
| `position` | integer \| null |  |  |
| `path` | string \| null |  |  |
| `catalog_id` | string \| null |  |  |
| `store_slug` | string \| null |  |  |
| `shop_name` | string \| null |  |  |
| `seller_id` | string \| number \| null |  |  |
| `official_store_id` | string \| number \| null |  |  |
| `followers` | number \| null |  |  |
| `shop_type` | string \| null |  |  |
| `storefront_type` | string \| null |  |  |
| `storefront_id` | string \| null |  |  |
| `zip_code` | string \| null |  |  |
| `nickname` | string \| null |  |  |
| `resolved_url` | string \| null |  |  |
| `category_id` | string \| null |  |  |
| `category_slug` | string \| null |  |  |
| `category_name` | string \| null |  |  |
| `path_from_root` | array \| null |  |  |
| `children` | array \| null |  |  |
| `children_count` | integer \| null |  |  |
| `parent` | string \| null |  |  |
| `item_ids` | array \| null |  |  |
| `item_count` | integer \| null |  |  |
| `phones` | array \| null |  | Seller phone numbers. Public store pages do not provide private phone numbers; an empty list is explained in leadAbsences. |
| `emails` | array \| null |  | Seller email addresses. Public store pages do not provide private email addresses; an empty list is explained in leadAbsences. |
| `address` | object \| null |  | Seller address fields, including street and unit. Values stay empty when the public page does not provide them. |
| `geo` | object \| null |  | Item coordinates, when available. Restricted product pages may leave both values empty. |
| `person` | object \| null |  | Contact person, when available. A seller nickname alone is not treated as a private contact identity. |
| `org` | object \| null |  | Seller identity from store information, such as name, seller identifier, official-store identifier, followers and store URL. Field availability varies by source. |
| `web` | object \| null |  | Seller website and social links, when available. Links belonging to the marketplace are not attributed to individual sellers. |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  | Reasons individual contact or identity fields are missing, such as not published, login required or not verified. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/mercadolibre-listings.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `siteId` | MLA | MLA | MLA |
| `countrySite` | mercadolibre.com.ar | mercadolibre.com.ar | mercadolibre.com.ar |
| `item_id` | MLA3479522936 | MLA2317907741 | MLA1488130931 |
| `product_id` |  |  |  |
| `user_product_id` |  |  |  |
| `title` | Muñeca Bebé Reborn Cuerpo Completo Vinilo 48cm | Scooter Eléctrico Garow D1 Todo Terreno Plegable Alta Veloci Negro | Momcozy BN002 Aspirador Nasal Portátil Para Bebés Eléctrico Color Verde Claro |
| `currency` | MXN | MXN | MXN |
| `price` | 92146 | 208350 | 62267 |
| `previous_price` |  |  |  |
| `discount_label` |  |  |  |
| `installments_text` |  |  |  |
| `shipping_text` | Envío gratis | Envío gratis | Envío gratis |
| `seller_text` |  |  |  |
| `rating_alt_text` |  |  |  |
| `highlight` |  |  |  |
| `permalink` | https://www.mercadolibre.com.ar/muneca-bebe-reborn-cuerpo-completo-vinilo-48cm/… | https://www.mercadolibre.com.ar/scooter-electrico-garow-d1-todo-terreno-plegabl… | https://www.mercadolibre.com.ar/momcozy-bn002-aspirador-nasal-portatil-para-beb… |
| `source_surface` | landing:importados | landing:importados | landing:importados |
| `page` | 1 | 1 | 1 |
| `position` | 1 | 2 | 3 |
| `scrapedAt` | 2026-11-26T00:06:21.775096+00:00 | 2026-11-26T00:06:21.775096+00:00 | 2026-11-26T00:06:21.775096+00:00 |
| `source` | mercadolibre | mercadolibre | mercadolibre |
| `parsePath` | poly-card | poly-card | poly-card |
| `mode` | landing | landing | landing |
| `address` | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… | {"street":null,"unit":null,"locality":null,"region":null,"postalCode":null,"cou… |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` |  |  |  |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | absent | absent | absent |
| `leadAbsences` | {"phones":"gated (contact is login-gated questions and messages by design; no t… | {"phones":"gated (contact is login-gated questions and messages by design; no t… | {"phones":"gated (contact is login-gated questions and messages by design; no t… |
| `catalog_id` |  |  | MLA42239185 |

Each row includes a price and its recorded currency; check the currency column before comparing prices across country sites.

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
Use the OpenData MCP server to collect Mercado Libre Listings data. Request: Country site: Argentina; Product page: Imported goods (compra internacional). Return up to 20 rows (one row per entity) as a table with these columns: siteId, countrySite, item_id, product_id, user_product_id, title, currency, price, previous_price, discount_label. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Mercado Libre Listings (31 columns, one row per entity). Compare prices only after checking the recorded currency. Filter by country site when combining files from several countries. Count distinct product reference numbers to avoid counting a listing twice. Use only the values in the file and point out empty columns instead of guessing. Note: Each row includes a price and its recorded currency; check the currency column before comparing prices across country sites.
```

## n8n, Clay and Make

All three run `lentic_clockss/mercadolibre-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~mercadolibre-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "auto", "storeSlug": "2bambu", "maxResults": 1}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/mercadolibre-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/mercadolibre-scraper",
  "input": {
    "mode": "auto",
    "storeSlug": "{{Store URL name}}",
    "maxResults": 1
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

### How much does it cost to scrape Mercado Libre?

Pricing is pay-per-event: a $0.005 start event plus each delivered row. Start billing is one event per GB of allocated memory, with a minimum of one. At the default 256 MB, the start charge is $0.005. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

- `maxResults` applies per input: default 70, maximum 500. Larger requests are collected in parts of 70.
- The Free Apify plan is limited to 200 rows per run and 10 runs of this Actor.
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) caps spending across the whole run.
- A store, category, navigation or metadata row has the same row price as a product row.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: five delivered directory rows on the Free plan at 256 MB cost `5 × $0.003 + $0.005 = $0.020`. The row limit is a ceiling, not a promise that five matches exist.

### Limitations

- Each order reads one page from Imported goods (compra internacional) or Supermarket (supermercado), usually a few dozen products.
- Ordering more rows than that page holds brings no extra rows.
- Keyword search, category pages, deals pages and condition filters require sign-in and are not available here.
- Mercado Pago records, seller tax numbers such as RFC or CNPJ, private seller contacts, purchases and messages on your behalf are excluded.

- Country support and populated fields vary by source page; a host in the selector is not a coverage guarantee.
- Product search, product details, deals and category listings are unavailable because Mercado Libre requires a signed-in account for them.
- `categories` returns a category record, not all descendant products; `storefront` identifiers are not full product details.
- Private contact details, buyer information, order histories and messages are not collected.
- Increasing `maxResults` cannot create matches or recover data from an inaccessible page.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Mercado Libre listings file?**

Each row describes one product, with its title, reference number and listing link. You can compare prices and the recorded currency, alongside country-site and product-page details. Public shipping notes, seller text and catalog references appear if available; seller text can be empty. Each row includes a price and its recorded currency; check the currency column before comparing prices across country sites. The sample on this page shows the exact column names.

**How do I choose the country site and product page for a Mercado Libre export?**

Pick the Country site, Argentina, Brazil or Mexico, and the Product page: Imported goods (compra internacional) or Supermarket (supermercado). Keyword search, condition and category filters are not available, because Mercado Libre shows those pages only to signed-in visitors.

**Which Mercado Libre data is not included in the file?**

The file covers the public products of the Imported goods (compra internacional) or Supermarket (supermercado) page of the Argentina, Brazil or Mexico site only. It has no Mercado Pago payment records, no seller tax numbers such as RFC or CNPJ, no private seller phone numbers or emails, and nothing is bought or messaged for you. Each order reads the single page of products the chosen Product page shows, usually a few dozen, so ordering more rows brings no extra rows.

**Can I compare one product's price across Mercado Libre Argentina, Brazil and Mexico?**

Only in part: order the same Product page on Argentina, Brazil and Mexico and compare items that appear on more than one site. Each row includes a price and its recorded currency. Check the currency column and convert prices before comparing them across country sites. Country-site details keep the rows apart when you combine files.

**How long does a Mercado Libre listings file take to arrive?**

Most orders arrive within 24–48 hours of payment, and delivery is guaranteed within 72 hours. The listings are collected after you pay, so prices are those shown on Mercado Libre at collection time. If fewer listings match than you paid for, the amount for the missing rows is credited to your account balance automatically. You download the CSV from your order page.

**Is it legal to scrape Mercado Libre?**

Use only data you are entitled to collect. You are responsible for complying with site terms and applicable data-protection law; processing personal data requires a lawful basis. This Actor does not grant permission.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–500 rows per input, within the run's spending cap. Free-plan runs stop at 200 rows. Store and category-record modes can return only one row despite a larger limit.

**Why are some fields empty?**

The source may omit them, or they may not apply to that mode. Seller phones and emails are not provided by public store pages. Check leadAbsences where present.

**Why are `leadAbsences` reasons in English now?**

From 06:59 UTC on 13 November 2026, each leadAbsences value is an English code with an English note in parentheses, such as gated (no mailto recipient; only share links) . Earlier runs used Chinese labels and notes. The keys and empty fields are unchanged. Keys Earlier label (JSON-escaped) New code phones "\u95f8\u95e8\u9501" gated emails "\u95f8\u95e8\u9501/\u672c\u7ad9\u65e0" gated address , socials "\u672c\u7ad9\u65e0" not_verified geo , person , org "\u672a\u9a8c\u8bc1" not_verified gated means the value is behind a login. not_verified means the run did not confirm the field; it does not mean the seller has none.

**Why do search, product, category or deals runs stop with INVALID_INPUT?**

Mercado Libre shows those pages only to signed-in visitors, and this Actor does not sign in. The run stops before any request and delivers no rows; only the start fee applies. Use landing , tienda , tiendas , storefront , categories , nav , perfil or api instead.

**Can it purchase items or access private seller accounts?**

No. Checkout, private messaging and account management are outside its scope. You do not supply account credentials for public-mode collection.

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
