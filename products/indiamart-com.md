# IndiaMART Supplier Listings | Prices, Companies & Cities

**IndiaMART 供应商商品｜报价、公司与城市**

B2B & suppliers / B2B 与供应商 · Source: indiamart.com · Full web page: [https://kaneliu120.github.io/datasets/indiamart-com/](https://kaneliu120.github.io/datasets/indiamart-com/)

This page offers a spreadsheet of IndiaMART marketplace listings: products, their public prices and the supplier company and city behind each one, for the product search you enter.

| | |
|---|---|
| Coverage | IndiaMART product listings, supplier profiles and category directories across India, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Category listing (category slug) (`mcat`), Category listing in one city (`city_mcat`), Product details (display ID or product link) (`product`), Company profile (`company`), Company products (`company_products`), Export search (keyword) (`export_search`), Directory keyword search (`dir_search`), Category tree (`categories`), Cities for a category (`cities`), Keyword search (`isearch`), Keyword ideas (suggestions) (`suggest`) |
| Row contract | 1 row = 1 entity. Each row is one public IndiaMART product listing with details about its supplier. |
| Output fields | 178 documented; free sample has 84 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/indiamart-suppliers) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/indiamart-suppliers?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/indiamart-suppliers) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/indiamart-suppliers.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/indiamart-com/openapi.json) |
| Apify Store | [Apify Actor indiamart-scraper](https://apify.com/lentic_clockss/indiamart-scraper) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/indiamart-b2b-products-and-suppliers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/indiamart-b2b) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source indiamart-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/indiamart-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/indiamart-suppliers.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/indiamart-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/indiamart-com/](https://kaneliu120.github.io/datasets/indiamart-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/indiamart-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/indiamart-b2b` (API.market key required).

## Overview

You get a file with one row per product, read from public IndiaMART search listings and supplier pages.

You can compare product names, specifications and photos, with listed prices, currencies, minimum quantities and product links. You can see company names, cities and states, with business types, company size and public registration details. You can compare ratings and review counts, with company establishment years and how long suppliers have been listed. You get published supplier phones, contact names and websites, with owner emails excluded.

Coverage is public IndiaMART listings across India or in your chosen supplier city.

### What the file contains

- **Products and prices.** You can compare product names, specifications and photos, with listed prices, currencies, minimum quantities and product links.
- **Suppliers and locations.** You can see company names, cities and states, with business types, company size and public registration details.
- **Ratings and company history.** You can compare ratings and review counts, with company establishment years and how long suppliers have been listed.
- **Public supplier contacts.** You get published supplier phones, contact names and websites, with owner emails excluded.

### What does IndiaMART Scraper do?

IndiaMART Scraper collects public catalog and supplier information from IndiaMART for sourcing, price research and supplier lists. It is an unofficial tool, not an IndiaMART API or an affiliated product.

- **Catalog modes:** category listings, city listings, keyword search and product details.
- **Supplier modes:** company profiles or company products (`includeProducts` adds separate billed product rows).
- **Discovery modes:** categories, available cities and keyword suggestions.
- **Export search:** a separate catalog search, not a source of Indian supplier contact details.

Each row is one entity; detail enrichment adds fields to an existing row rather than a second billed copy.

### What data can you extract from IndiaMART?

All rows contain `id` and `recordType`; other fields depend on the mode and what the source publishes. The examples illustrate the format, not a current offer.

#### Product details: `product`

| Field | Description | Example |
| --- | --- | --- |
| `id` | Row identifier | `13394577862` |
| `dispId` | Product display ID | `13394577862` |
| `title` | Product name | `Polyester Solar Panel` |
| `price` | Published price | `12000` |
| `currency` | Currency code | `INR` |
| `productUrl` | Product link | `https://www.indiamart.com/proddetail/solar-panel-13394577862.html` |
| `companyName` | Supplier name | `Sunlight Infra Energy Private Limited` |
| `tscode` | Company slug | `sunlightservices` |
| `city` | Supplier city | `Idar` |
| `state` | Supplier state | `Gujarat` |
| `phones` | Public numbers with type and optional normalized value | `[{"value":"7949357759","type":"pns","e164":"+917949357759","phoneSource":"platform"}]` |
| `emails` | Empty when no supplier email is provided | `[]` |
| `address` | Published address parts; street may be empty | `{"locality":"Idar","region":"Gujarat","postalCode":"383010","country":"IN"}` |
| `person` | Published contact name and role | `{"name":"Mehul Patel","role":"CEO"}` |
| `companyProfile` | Seller details such as employees and establishment year | `{"yearEstablished":"2010"}` |
| `leadAbsences` | Reasons for missing contact fields | `{"emails":"not_verified (supplier email is not read from any page)"}` |

The FAQ explains the `leadAbsences` values. Product rows can also contain `imageUrl`, `gstNumber`, `gstVerified`, `web`, `basicInfo` and `isq`; GST values are source claims, not verified by this Actor.

#### Product listings: `product_card`

These use the same product and supplier fields where available. Successful enrichment can turn a listing row into `product`. A `product_card` row also carries `title`, `mcatflname` (category slug, when present) and `priceText` (published price wording, such as `Rs 12,000 / Piece`).

#### Companies: `company`

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Supplier profile row | `company` |
| `tscode` | Company slug | `barkaat-packaging` |
| `companyName` | Supplier name | `Barkaat Packaging` |
| `phones` | Published supplier contacts | `[]` |
| `companyProfile` | Available seller profile details | `{"employees":"11 to 25"}` |
| `address` | Available location or registered address | `{"locality":"Mumbai"}` |

#### Categories: `category`

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Category row | `category` |
| `mcatflname` | Category slug | `solar-panels` |
| `name` | Category name | `Solar Panels` |
| `url` | Category link | `https://dir.indiamart.com/impcat/solar-panels.html` |

#### Category cities: `city_category`

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | City associated with a category | `city_category` |
| `cityFlName` | City slug to reuse as input | `delhi` |
| `cityName` | Display name | `Delhi` |
| `mcatflname` | Associated category | `solar-panels` |

#### Cities without category context: `city`

A `city` row carries `recordType`, `cityFlName` (the slug to reuse as input) and `cityName` (display name).

#### Keyword suggestions: `keyword_suggestion`

| Field | Description | Example |
| --- | --- | --- |
| `recordType` | Suggestion row | `keyword_suggestion` |
| `keyword` | Suggested search phrase | `solar panel` |
| `frequency` | Source-provided frequency value | `100` |
| `catIds` | Associated category IDs | `[]` |
| `searchUrl` | Link for the suggested search | `https://m.indiamart.com/isearch.php?s=solar+panel` |

### How to scrape IndiaMART

1. Open IndiaMART Scraper in Apify Console.
2. Leave `mode` on `auto` and fill one target field.
3. Set `maxResults` to `3` for a small first run, click **Start** and wait.
4. Open the dataset and download the rows.

Empty input starts the `solar-panels` example from the form, limited to 3 rows. Normal pricing applies. A target alone selects its mode automatically; with several target fields, URLs take priority over product IDs, then company slugs, category slugs and keywords. With `startUrls`, the first URL selects the mode.

#### Category listings: `mcat`
Use `mcatflname`, the slug after `/impcat/` in a category URL.

#### City listings: `city_mcat`
Add `cityFlName` to the category. Discover supported cities with `cities` first.

#### Keyword search: `isearch`
Use `query`, optionally with `cityName`. `fanOut` searches variants when more rows are needed; it shares the input's row limit.

#### Directory search: `dir_search`
Select this mode explicitly with `query`; it uses the same keyword search, with an alternative directory search when needed.

#### Product details: `product`
Supply `dispId`, several `dispIds`, or `productUrl`.

#### Company profile: `company`
Use `tscode`, the company slug in its storefront URL. Products are excluded unless `includeProducts` is enabled.

#### Company products: `company_products`
Use `tscode` to return product rows without a separate company row.

#### Export search: `export_search`
Use `query` for the export catalog. Do not use this mode to obtain supplier phones.

#### Categories: `categories`
Select this mode explicitly, optionally with `mcatflname`. It returns categories and associated cities; `taxonomyDepth` controls discovery depth. No target is required.

#### Available cities: `cities`
Use `mcatflname` to list the cities offered for that category.

#### Keyword ideas: `suggest`
Use `query` as a seed; rows contain suggestions, not suppliers.

### What you can do with it

- Group by state to compare product prices across locations.
- Compare ratings alongside the number of reviews for suppliers.
- Filter by company name to review one supplier’s products.

### Why use this IndiaMART scraper?

- **Pay per delivered row.** Unreturned rows incur no row charge; the start fee still applies.
- **Partial delivery.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue, recorded in `RUN_SUMMARY`.
- **Useful error records.** `ERROR_SUMMARY` records failures; `INPUT_ECHO` shows accepted settings.
- **No invented contacts.** Missing contact values stay empty, with reasons in `leadAbsences`.
- **Multiple inputs.** Supply several URLs or product IDs in a run.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是一件公开的 IndiaMART 商品，并附供应商信息。填写“要搜索的商品”，还可指定一个“供应商所在城市”，比较全印度或该城市的商品。

你会得到一份文件，每条是一件商品，来自 IndiaMART 公开搜索列表和供应商页面。

你可以比较商品名称、规格和照片，查看标价、币种、最低订购数量和商品链接。你可以查看公司名称、城市和邦，以及业务类型、公司规模和公开注册信息。还可比较评分、评价数、公司成立年份和供应商入驻时长。文件提供已公布的供应商电话、联系人姓名和网站，不含业主邮箱。

覆盖全印度或你指定供应商城市的 IndiaMART 公开商品。

- **商品与价格**：你可以比较商品名称、规格和照片，查看标价、币种、最低订购数量和商品链接。
- **供应商与地点**：你可以查看公司名称、城市和邦，以及业务类型、公司规模和公开注册信息。
- **评分与公司历史**：你可以比较评分、评价数、公司成立年份和供应商入驻时长。
- **供应商公开联系方式**：你会得到已公布的供应商电话、联系人姓名和网站，不含业主邮箱。

**用法**

- 按邦分组，比较不同地点的商品价格。
- 结合评价数，比较供应商评分。
- 按公司名称筛选，查看某家供应商的商品。

**限制**

- “供应商所在城市”须填写一个印度城市，不可填邦；留空则为全印度。
- 不包含业主个人邮箱、私密询盘收件箱和聊天记录，不代发询价请求或下单。
- 每个订单最多可要 100,000 条，价格反映采集时的情况。

## Input parameters

All 26 parameters of the Apify Actor `lentic_clockss/indiamart-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `mcat`, `city_mcat`, `product`, `company`, `company_products`, `export_search`, `dir_search`, `categories`, `cities`, `isearch`, `suggest` | Leave on Auto to choose a mode from your target fields. Select another mode explicitly for company products, category discovery, city discovery, export search or suggestions. |
| `startUrls` | Start URLs | array | — | IndiaMART HTTPS links for category listings, product details, company storefronts or search pages. The first link selects the mode in Auto; use links of the same page type together. |
| `productUrl` | Product URL | string | — | Paste an IndiaMART product detail URL containing its numeric display ID. This selects product mode automatically. |
| `dispIds` | Product display IDs | array | — | Enter product display IDs as a list. Each ID is a separate input for product details. |
| `dispId` | Product display ID | string | — | Enter the numeric display ID from an IndiaMART product URL, for example 8008419312. |
| `tscode` | Company slug | string | — | Enter the company slug from an IndiaMART storefront URL. Use company mode for its profile or company_products for its products. |
| `mcatflname` | Category slug | string | — | Enter the category slug after /impcat/ in an IndiaMART category URL, such as solar-panels. Add cityFlName to restrict listings to a city. |
| `cityFlName` | City slug | string | — | Enter the city slug, such as delhi or mumbai, for a category listing. Use cities mode to discover supported cities for that category. |
| `query` | Search query | string | — | Enter search words, such as solar panel. Auto selects keyword search; choose export_search or suggest explicitly for those results. |
| `cityName` | Keyword search city | string | — | Enter a city name for keyword search, such as Mumbai or New Delhi. If empty, cityFlName is used when provided. |
| `maxResults` | Maximum rows per input | integer | 1–5000 | Maximum billed rows per URL, display ID, category, keyword or company input; leave empty for 70. Larger requests are collected in parts of 70, subject to the maximum run cost and the free-plan cap of 200 rows per run. |
| `cityId` | City ID | string | — | Optional IndiaMART city ID for category listings. Leave empty when using a city slug; the ID is resolved when available. |
| `enrichDetails` | Enrich details | boolean | default `true` | Add available product and supplier details, including company profile and registered-address information. Enabled by default; missing details remain empty and enrichment may not cover every row. |
| `taxonomyDepth` | Taxonomy depth | integer | default `2`; 1–3 | Category discovery depth: 1 checks starting categories, 2 follows related categories, and 3 explores further. Applies to categories mode. |
| `quesId` | Category filter question ID | string | — | Category filter question ID from IndiaMART. Use together with optId when applying a known category filter. |
| `optId` | Category filter option ID | string | — | Category filter option ID corresponding to quesId. Leave empty when no category filter is needed. |
| `bizFilter` | Business filter | string | — | Business-type filter for category or keyword listings. Keyword search accepts 10 for manufacturer, 20 for exporter, 30 for wholesaler and 40 for retailer. |
| `isqFilters` | Additional category filters | object | — | Additional IndiaMART category filter parameters as an object with string values. Leave empty unless you know the relevant filter keys and values. |
| `includeDealsIn` | Include remote Deals-in sellers | boolean | default `false` | Allow sellers marked as serving the chosen city. Disabled by default; also disable strictCityMatch to include sellers located in other cities. |
| `strictCityMatch` | Strict seller city match | boolean | default `true` | Filter by requested city, or district in keyword search; keyword rows without a location are kept. Disable this when including sellers located elsewhere. |
| `fanOut` | Search variants (isearch) | boolean | default `true` | Expand keyword searches with city, business-type and suggested-keyword variants when more rows are needed. Enabled by default; variants share the same per-input row limit. |
| `expandRelated` | Related categories (isearch) | boolean | default `false` | Include related category names as additional keyword search terms. Disabled by default. |
| `includeProducts` | Include company products as rows | boolean | default `false` | In company mode, add company products as separate rows billed at the same rate. Disabled by default; company_products mode returns products without needing this option. |
| `cursor` | Continue from cursor | string | — | Paste RUN_SUMMARY.nextCursor from the earlier run to continue with the same target and filters: a cp1.… string as it is, or the site's own cursor object as JSON text. A cursor works once and is valid for 6 hours. Usually leave empty. |
| `proxyCountry` | Country hint | string | default `"IN"` | Leave at IN for IndiaMART India. This setting does not select another marketplace. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |

### Example input

**Auto**

```json
{
  "query": "solar panel",
  "maxResults": 3
}
```

**Category**

```json
{
  "mode": "mcat",
  "mcatflname": "solar-panels",
  "maxResults": 3
}
```

**City category**

```json
{
  "mode": "city_mcat",
  "mcatflname": "tmt-bars",
  "cityFlName": "delhi",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string |  |  |
| `dispId` | string \| null |  |  |
| `name` | string \| null |  |  |
| `title` | string \| null |  |  |
| `price` | number \| integer \| string \| null |  |  |
| `currency` | string \| null |  |  |
| `companyName` | string \| null |  |  |
| `tscode` | string \| null |  |  |
| `city` | string \| null |  |  |
| `state` | string \| null |  |  |
| `productUrl` | string \| null |  |  |
| `mcatflname` | string \| null |  |  |
| `recordType` | string |  |  |
| `source` | string \| null |  |  |
| `type` | string \| null |  | Row kind: listing, detail, company, suggestion, catalog or taxonomy. recordType identifies the more specific row type. |
| `surface` | string \| null |  | IndiaMART page type associated with the row, such as a keyword search, product detail, storefront or category listing. |
| `photoCount` | number \| integer \| string \| null |  |  |
| `companyContactNo` | string \| null |  |  |
| `exportsTo` | array \| string \| null |  |  |
| `statutoryProfile` | array \| object \| null |  |  |
| `whatsappInfo` | object \| null |  |  |
| `longAddress` | string \| null |  |  |
| `streetAddress` | string \| null |  |  |
| `c_ct` | string \| null |  |  |
| `MOBILE_PNS` | string \| null |  |  |
| `phone` | string \| null |  |  |
| `email` | string \| null |  |  |
| `website` | string \| null |  |  |
| `contactFirstName` | string \| null |  |  |
| `contactLastName` | string \| null |  |  |
| `contactType` | string \| null |  |  |
| `glId` | string \| null |  |  |
| `imageUrl` | string \| null |  |  |
| `gstVerified` | boolean \| null |  |  |
| `scrapedAt` | string \| null |  |  |
| `updatedAt` | string \| number \| null |  |  |
| `gstNumber` | string \| null |  |  |
| `glusrId` | string \| null |  |  |
| `pns` | string \| null |  |  |
| `pnsSuccessRatio` | integer \| number \| string \| null |  |  |
| `priceText` | string \| null |  |  |
| `priceFormatted` | string \| null |  |  |
| `priceNumeric` | number \| integer \| string \| null |  |  |
| `priceLow` | number \| integer \| string \| null |  |  |
| `priceHigh` | number \| integer \| string \| null |  |  |
| `priceUnit` | string \| null |  |  |
| `indiaPriceFormat` | string \| null |  |  |
| `companyAlias` | string \| null |  |  |
| `companyUrl` | string \| null |  |  |
| `mobileCompanyUrl` | string \| null |  |  |
| `companyLogoUrl` | string \| null |  |  |
| `companyVideoUrl` | string \| null |  |  |
| `logoUrl` | string \| null |  |  |
| `videoUrl` | string \| null |  |  |
| `pdfUrl` | string \| null |  |  |
| `documentUrl` | string \| null |  |  |
| `trustsealUrl` | string \| null |  |  |
| `detailSource` | string \| null |  |  |
| `keyword` | string \| null |  |  |
| `query` | string \| null |  |  |
| `searchQuery` | string \| null |  |  |
| `searchUrl` | string \| null |  |  |
| `annualTurnover` | string \| null |  |  |
| `yearEstablished` | string \| integer \| null |  |  |
| `employees` | string \| integer \| null |  |  |
| `employeeCount` | string \| integer \| null |  |  |
| `legalStatus` | string \| null |  |  |
| `iec` | string \| null |  |  |
| `iecNumber` | string \| null |  |  |
| `isIECVerified` | boolean \| string \| null |  |  |
| `cin` | string \| null |  |  |
| `cinNumber` | string \| null |  |  |
| `whatsappNumber` | string \| null |  |  |
| `companyProfile` | object \| null |  |  |
| `searchVariant` | object \| string \| null |  |  |
| `productDispIds` | array \| null |  |  |
| `url` | string \| null |  |  |
| `cityFlName` | string \| null |  |  |
| `addressCheck` | object \| string \| boolean \| null |  |  |
| `basicInfo` | object \| array \| null |  |  |
| `bizType` | string \| array \| null |  |  |
| `businessTypes` | array \| string \| null |  |  |
| `natureOfBusiness` | string \| array \| null |  |  |
| `catId` | string \| integer \| null |  |  |
| `catIds` | array \| null |  |  |
| `categoryIds` | object \| array \| null |  | Category and MCAT identifier mapping or list. |
| `categoryName` | string \| null |  |  |
| `mcatId` | string \| integer \| null |  |  |
| `mcatIds` | array \| null |  |  |
| `mcatName` | string \| null |  |  |
| `mcatNames` | array \| null |  |  |
| `mcatflnames` | array \| null |  |  |
| `glcatGrpId` | string \| integer \| null |  |  |
| `groupName` | string \| null |  |  |
| `cityCount` | number \| integer \| string \| null |  |  |
| `cityFromCard` | string \| null |  |  |
| `cityId` | string \| integer \| null |  |  |
| `cityName` | string \| null |  |  |
| `country` | string \| null |  |  |
| `countryCode` | string \| null |  |  |
| `dealsInCity` | boolean \| string \| array \| null |  | Whether the listing is a deals-in-city non-local placement. |
| `description` | string \| null |  |  |
| `smallDesc` | string \| null |  |  |
| `sellerDescription` | string \| null |  |  |
| `directorNames` | array \| string \| null |  |  |
| `displayName` | string \| null |  |  |
| `district` | string \| null |  |  |
| `districtId` | string \| integer \| null |  |  |
| `ecomUrls` | array \| object \| null |  |  |
| `emailVerified` | boolean \| string \| null |  |  |
| `mobileVerified` | boolean \| string \| null |  |  |
| `panVerified` | boolean \| string \| null |  |  |
| `exportSinceDisplay` | string \| null |  |  |
| `frequency` | number \| integer \| string \| null |  |  |
| `suggestFreq` | number \| integer \| string \| null |  |  |
| `googleBusinessAddress` | string \| object \| null |  |  |
| `gstin` | string \| null |  |  |
| `hsnCodes` | array \| string \| null |  |  |
| `iildisplayflag` | string \| integer \| boolean \| null |  |  |
| `images` | array \| null |  |  |
| `isLocalSeller` | boolean \| string \| null |  |  |
| `isTrustSeal` | boolean \| string \| integer \| null |  |  |
| `isVerified` | boolean \| string \| null |  |  |
| `isq` | array \| object \| null |  |  |
| `isqPairs` | array \| object \| null |  |  |
| `sellerIsq` | array \| object \| null |  |  |
| `keyCustomers` | array \| string \| null |  |  |
| `listingAd` | object \| boolean \| string \| null |  |  |
| `locality` | string \| null |  |  |
| `memberSince` | string \| integer \| null |  |  |
| `memberSinceText` | string \| null |  |  |
| `moq` | number \| integer \| string \| null |  |  |
| `moqUnit` | string \| null |  |  |
| `moreResults` | boolean \| integer \| string \| null \| array |  |  |
| `paidType` | string \| integer \| null |  |  |
| `postalCode` | string \| null |  |  |
| `prodsAvailable` | number \| integer \| string \| null |  |  |
| `productCount` | number \| integer \| string \| null |  |  |
| `proprietorName` | string \| null |  |  |
| `quality` | object \| number \| string \| null |  |  |
| `rating` | number \| integer \| string \| null |  |  |
| `ratingPercent` | number \| integer \| string \| null |  |  |
| `reviewCount` | number \| integer \| string \| null |  |  |
| `sellerStatus` | string \| integer \| null |  |  |
| `sellerTier` | string \| integer \| null |  |  |
| `social` | object \| array \| null |  |  |
| `trustSeal` | object \| boolean \| string \| null |  |  |
| `trustSealApprovals` | array \| object \| null |  |  |
| `tsName` | string \| null |  |  |
| `unit` | string \| null |  |  |
| `directors` | array \| null |  |  |
| `phones` | array \| null |  |  |
| `emails` | array \| null |  |  |
| `address` | object \| null |  |  |
| `geo` | object \| null |  |  |
| `person` | object \| null |  |  |
| `org` | object \| null |  |  |
| `web` | object \| null |  |  |
| `leadSource` | string \| null |  |  |
| `leadReveal` | string \| null |  |  |
| `leadAbsences` | object \| null |  |  |
| `verifiedExporter` | boolean \| null |  | Whether supplier is flagged as verified exporter. |
| `productDocUrl` | string \| null |  | Product brochure or specification PDF URL. |
| `premiumListing` | boolean \| null \| string |  | Whether the search card is a paid/premium placement. |
| `mobileProductUrl` | string \| null |  | Mobile m.indiamart.com product detail URL. |
| `originalTitle` | string \| null |  | Raw uncleaned product title from search card. |
| `dealsInLocation` | boolean \| string \| null |  | Deals-in location indicator on search cards. |
| `rank` | integer \| number \| null |  | Position rank within search response. |
| `typeData` | string \| null |  | Suggestion type code from suggest endpoint. |
| `value` | string \| null |  | Normalized suggestion keyword value. |
| `topExportCountries` | array \| string \| null |  | Top export destination countries. |
| `stateName` | string \| null |  | State display name on city/category records. |
| `mcatid` | integer \| string \| null |  | Raw category numeric identifier on taxonomy rows. |
| `mcatname` | string \| null |  | Category display name on taxonomy rows. |
| `cityid` | integer \| string \| null |  | City numeric identifier on city rows. |
| `cityflname` | string \| null |  | Lowercase city slug alias. |
| `cityname` | string \| null |  | Lowercase city name alias. |
| `catid` | integer \| string \| null |  | Parent category identifier. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/indiamart-suppliers.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `recordType` | product | product | product |
| `dispId` | 2855397075097 | 2857552159988 | 2854641683388 |
| `title` | Stainless Steel 304 Fasteners | Stainless Steel Fasteners | Ss 316 Fasteners |
| `originalTitle` | Stainless Steel 304 Fasteners | Stainless Steel Fasteners | Ss 316 Fasteners |
| `productUrl` | https://www.indiamart.com/proddetail/stainless-steel-304-fasteners-285539707509… | https://www.indiamart.com/proddetail/stainless-steel-fasteners-2857552159988.ht… | https://www.indiamart.com/proddetail/ss-316-fasteners-2854641683388.html |
| `url` | https://www.indiamart.com/proddetail/stainless-steel-304-fasteners-285539707509… | https://www.indiamart.com/proddetail/stainless-steel-fasteners-2857552159988.ht… | https://www.indiamart.com/proddetail/ss-316-fasteners-2854641683388.html |
| `mobileProductUrl` | https://m.indiamart.com/proddetail/stainless-steel-304-fasteners-2855397075097.… | https://m.indiamart.com/proddetail/stainless-steel-fasteners-2857552159988.html | https://m.indiamart.com/proddetail/ss-316-fasteners-2854641683388.html |
| `price` | 14 | 22 | 88 |
| `priceText` | ₹ 14 / Piece | ₹ 22 / Piece | ₹ 88 / Piece |
| `currency` | INR | INR | INR |
| `moq` | 1000 Piece |  |  |
| `moqUnit` | Piece | Piece | Piece |
| `companyName` | Swastik Industrial Works | Great Metal Solution | Kalp Industries |
| `companyAlias` | swastikindustrialworks-mumbai | greatmetalsolution | kalp-industries |
| `tscode` | swastikindustrialworks-mumbai | greatmetalsolution | kalpindustries |
| `glusrId` | 69800097 | 63670732 | 6256537 |
| `companyUrl` | https://www.indiamart.com/swastikindustrialworks-mumbai/ | https://www.indiamart.com/greatmetalsolution/ | https://www.indiamart.com/kalp-industries/ |
| `city` | Mumbai | Mumbai | Mumbai |
| `cityId` | 70624 | 70624 | 70624 |
| `district` | Mumbai | Mumbai | Mumbai |
| `districtId` | 64666 | 64666 | 64666 |
| `state` | Maharashtra | Maharashtra | Maharashtra |
| `country` | IN | IN | IN |
| `mcatName` | Stainless Steel Fasteners | Stainless Steel Fasteners | Stainless Steel Fasteners |
| `mcatNames` | ["Stainless Steel Fasteners"] | ["Stainless Steel Fasteners"] | ["Stainless Steel Fasteners"] |
| `mcatId` | 2159 | 2159 | 2159 |
| `mcatIds` | ["2159"] | ["2159"] | ["2159"] |
| `catId` | 195 | 195 | 195 |
| `isq` | [{"FK_IM_SPEC_MASTER_DESC":"Diameter","FK_IM_SPEC_MASTER_ID":806769,"IM_CAT_SPE… | [{"FK_IM_SPEC_MASTER_DESC":"Product Type","FK_IM_SPEC_MASTER_ID":3856172,"IM_CA… | [{"FK_IM_SPEC_MASTER_DESC":"Material","FK_IM_SPEC_MASTER_ID":891607,"IM_CAT_SPE… |
| `imageUrl` | https://5.imimg.com/data5/SELLER/Default/2024/12/470523545/OI/XZ/YA/69800097/st… | https://5.imimg.com/data5/SELLER/Default/2023/11/362445987/FF/CK/CJ/63670732/st… | https://5.imimg.com/data5/SELLER/Default/2024/8/442596675/OX/TX/ZS/6256537/ss-3… |
| `images` | ["https://5.imimg.com/data5/SELLER/Default/2024/12/470523545/OI/XZ/YA/69800097/… | ["https://5.imimg.com/data5/SELLER/Default/2023/11/362445987/FF/CK/CJ/63670732/… | ["https://5.imimg.com/data5/SELLER/Default/2024/8/442596675/OX/TX/ZS/6256537/ss… |
| `gstNumber` | 27ABSFS0462R1Z9 | 27ATNPC6840Q1Z0 | 27ANGPB1628N1ZY |
| `gstVerified` | true | true | true |
| `emailVerified` | true | true | true |
| `mobileVerified` | true | true | true |
| `verifiedExporter` | false | false | true |
| `rating` | 4.8 | 4.3 | 4.6 |
| `reviewCount` | 24 | 29 | 5 |
| `memberSince` | 2018-08-09T12:55:51Z | 2018-05-11T13:49:11Z | 2012-11-22T05:52:47Z |
| `memberSinceText` | 8 yrs | 8 yrs | 14 yrs |
| `pnsSuccessRatio` | 80 | 89 | 92 |
| `businessTypes` | ["Wholesaler"] | ["Retailer"] | ["Wholesaler"] |
| `premiumListing` | KWPL | KWPL |  |
| `productDocUrl` |  |  |  |
| `description` | Stainless Steel 304 Fasteners are among the most widely used fasteners due to t… | Established in the year 2021 in Mumbai, Maharashtra . We ' 'Great Metal Solutio… | We have Wide Varieties of Sizes and Variations Based on which Price will vary a… |
| `dealsInCity` | false | false | false |
| `dealsInLocation` |  |  |  |
| `query` | stainless steel fasteners | stainless steel fasteners | stainless steel fasteners |
| `source` | indiamart.com/isearch | indiamart.com/isearch | indiamart.com/isearch |
| `pns` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `photoCount` | 2 | 0 | 0 |
| `searchVariant` | {"query":"stainless steel fasteners","kind":"base"} | {"query":"stainless steel fasteners","kind":"base"} | {"query":"stainless steel fasteners","kind":"base"} |
| `address` | {"street":null,"unit":null,"locality":"Mumbai","region":"Maharashtra","postalCo… | {"street":null,"unit":null,"locality":"Mumbai","region":"Maharashtra","postalCo… | {"street":null,"unit":null,"locality":"Mumbai","region":"Maharashtra","postalCo… |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":"Swastik Industrial Works","id":"swastikindustrialworks-mumbai"} | {"name":"Great Metal Solution","id":"greatmetalsolution"} | {"name":"Kalp Industries","id":"kalpindustries"} |
| `web` | {"website":"https://www.siwindia.co.in/","socials":[]} | {"website":"https://www.greatmetalsolution.in/","socials":[]} | {"website":"https://www.kalpind.in/","socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"not_verified (supplier email is not read from any page)","address":"… | {"emails":"not_verified (supplier email is not read from any page)","address":"… | {"emails":"not_verified (supplier email is not read from any page)","address":"… |
| `website` | https://www.siwindia.co.in/ | https://www.greatmetalsolution.in/ | https://www.kalpind.in/ |
| `type` | detail | detail | detail |
| `surface` | isearch | isearch | isearch |
| `mcatflname` | stainless-steel-fasteners | stainless-steel-fasteners | stainless-steel-fasteners |
| `categoryIds` | {"catId":"195","mcatId":"2159"} | {"catId":"195","mcatId":"2159"} | {"catId":"195","mcatId":"2159"} |
| `isqPairs` | [{"name":"Diameter","value":"5.5 mm"},{"name":"Material Grade","value":"304"},{… | [{"name":"Product Type","value":"Anchor Fastener"},{"name":"Size","value":"1 in… | [{"name":"Material","value":"Stainless Steel"},{"name":"Diameter","value":"Less… |
| `basicInfo` | [{"DATA":"Exporter & Manufacturer","TITLE":"Nature of Business"},{"DATA":"Whole… | [{"DATA":"Manufacturer","TITLE":"Nature of Business"},{"DATA":"Wholesaler,Trade… | [{"DATA":"Wholesale Trader","TITLE":"Nature of Business"},{"DATA":"Retailer,Imp… |
| `statutoryProfile` | [{"DATA":"","TITLE":"Year of Incorporation"},{"DATA":"","TITLE":"Legal History"… | [{"DATA":"","TITLE":"Year of Incorporation"},{"DATA":"","TITLE":"Legal History"… | [{"DATA":"","TITLE":"Year of Incorporation"},{"DATA":"","TITLE":"Legal History"… |
| `longAddress` | Mumbai, Maharashtra | Mumbai, Maharashtra | Mumbai, Maharashtra |
| `updatedAt` | 13-May-2026 08:51:49 pm | 03-Nov-2025 12:13:24 am | 22-Sep-2025 12:24:24 pm |
| `companyProfile` | {"natureOfBusiness":"Exporter & Manufacturer","additionalBusiness":"Wholesaler"… | {"natureOfBusiness":"Manufacturer","additionalBusiness":"Wholesaler,Trader,Reta… | {"natureOfBusiness":"Wholesale Trader","additionalBusiness":"Retailer,Importer,… |
| `yearEstablished` | 1981 | 2021 | 2012 |
| `employees` | 51 to 100 People | Upto 10 People | 11 to 25 People |
| `annualTurnover` | Rs. 50 - 100 Crore | Rs. 2 - 5 Crore | Rs. 2 - 5 Crore |
| `legalStatus` | Partnership Firm | Individual - Proprietor | Individual - Proprietor |
| `natureOfBusiness` | Exporter & Manufacturer | Manufacturer | Wholesale Trader |
| `iec` | 0300065116 |  | 0312038933 |
| `sellerTier` | LEADER | STAR | ExportTS |
| `MOBILE_PNS` | (hidden in sample) | (hidden in sample) | (hidden in sample) |
| `quality` | {"missingFields":{"address":"not_present","geo":"not_present"},"evidence":{"add… | {"missingFields":{"address":"not_present","geo":"not_present"},"evidence":{"add… | {"missingFields":{"address":"not_present","geo":"not_present"},"evidence":{"add… |
| `detailSource` | m.indiamart.com/minipdp | m.indiamart.com/minipdp | m.indiamart.com/minipdp |
| `id` | 2855397075097 | 2857552159988 | 2854641683388 |
| `addressCheck` | {"status":"ok","precision":"city","countryCode":"IN","reference":{"city":"Mumba… | {"status":"ok","precision":"city","countryCode":"IN","reference":{"city":"Mumba… | {"status":"ok","precision":"city","countryCode":"IN","reference":{"city":"Mumba… |
| `displayName` |  | Stainless Steel Fasteners (SS Grade) | Stainless Steel Ss 316 Fasteners |
| `topExportCountries` |  |  | ["Indonesia","Kenya","United Arab Emirates","United Kingdom"] |

The sample hides public supplier phone numbers and contact names; personal owner emails are not collected.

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
Use the OpenData MCP server to collect IndiaMART Supplier Listings data. Request: Product to search for: stainless steel fasteners. Return up to 20 rows (one row per entity) as a table with these columns: dispId, title, originalTitle, productUrl, url, mobileProductUrl, price, priceText, currency, moq. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of IndiaMART Supplier Listings (84 columns, one row per entity). Group by state to compare product prices across locations. Compare ratings alongside the number of reviews for suppliers. Filter by company name to review one supplier’s products. Use only the values in the file and point out empty columns instead of guessing. Note: The sample hides public supplier phone numbers and contact names; personal owner emails are not collected.
```

## n8n, Clay and Make

All three run `lentic_clockss/indiamart-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~indiamart-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "solar panel", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/indiamart-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/indiamart-scraper",
  "input": {
    "query": "solar panel",
    "maxResults": 3,
    "startUrls": [
      "{{Start URLs}}"
    ]
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.003 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).

### How much does it cost to scrape IndiaMART?

The Actor uses pay-per-event pricing. Each start event costs $0.005: one event per GB of Actor memory, with a minimum of one. The default **512 MB** therefore costs **$0.005 to start**. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.0027 | $2.70 |
| Scale | $0.005 | $0.0024 | $2.40 |
| Business | $0.005 | $0.0021 | $2.10 |
| Platinum | $0.005 | $0.0021 | $2.10 |
| Diamond | $0.005 | $0.0021 | $2.10 |

- `maxResults` applies to each URL, display ID, category, query or company input (default 70); larger requests are collected in parts of 70.
- All row types, including company products, share that input's allowance. Fan-out does not multiply it.
- Free Apify plan runs are capped at 200 rows; this Actor also limits free-plan users to 10 runs.
- The whole run stops at the **Maximum cost per run** you set (`maxTotalChargeUsd` in the API).
- The Apify Free plan includes **$5.00** in monthly usage credit (about 1,666 rows at `$0.003` per row).

Example: 3 delivered rows on the Free plan cost `3 × $0.003 + $0.005 = $0.014`. Requesting 3 rows does not guarantee 3 are available.

### Limitations

- Supplier city must name one Indian city, not a state; leave it empty for all of India.
- Personal owner emails, private inquiry inboxes, chat logs, quote requests and orders on your behalf are excluded.
- Each order can request up to 100,000 rows, with prices reflecting the time of collection.

- Coverage is public IndiaMART data, not private accounts or inquiry responses.
- A category may not offer every city; use `cities` before a city-specific run.
- Keyword variants may broaden the original search. Turn `fanOut` off for a narrower search.
- `categories` may include associated city rows and categories beyond the starting slug.
- Detail enrichment is bounded; not every listing receives every detail field.
- Attribute lists such as phones and product specifications are capped at 50 entries.
- Prices are published values, not confirmed quotations or stock guarantees.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the IndiaMART supplier file?**

Each row describes a product and supplier. You can compare product details, photos, listed prices and order minimums, alongside company names, cities and states. Ratings and review counts add feedback, while business details and public contact links help identify suppliers. Prices and currency, usually Indian rupees (INR), reflect collection time. The sample on this page shows the exact column names.

**Can I search IndiaMART products from suppliers in one city?**

Yes. Enter the product search, for example stainless steel fasteners, textile dyes, agricultural pumps or corrugated packaging, and if you like one Supplier city such as Ahmedabad, Mumbai or New Delhi; only suppliers in that city are kept. Enter a city, not a state, and leave it empty for all of India. The city and state columns then show where each supplier is.

**Does the IndiaMART list include supplier phone numbers?**

Yes, where the listing shows one: rows can include the supplier's listed contact number and, where shown, a contact person's name; personal emails of supplier owners are not collected. Chat logs, requests for quotes and orders on your behalf are not part of it. Coverage is public IndiaMART listings across Indian states and industrial clusters, and one order can ask for up to 100,000 rows.

**How do I compare IndiaMART wholesale prices for one product across states?**

Order the product search for all of India, for example stainless steel fasteners, and compare states with the state column. Compare prices in the same currency by state and city, then compare suppliers’ ratings and review counts to see which have the most feedback.

**When will I get my IndiaMART supplier list?**

The listings are read after you order, so prices reflect what IndiaMART shows at that time. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If your product search returns fewer listings than you paid for, the amount for the missing rows goes to your account balance automatically.

**Is it legal to scrape IndiaMART?**

The Actor collects public data; you are responsible for complying with the site's terms and data protection law.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1 to 5000 per input. Source availability, the maximum run cost and free-plan caps can reduce delivery; keyword expansion is not exhaustive coverage.

**Why are some fields empty?**

Sellers do not publish every field; enrichDetails adds available details but cannot fill fields the source omits.

**Why do `leadAbsences` reasons look different from earlier runs?**

From 13 November 2026 the reasons are English codes; earlier runs wrote "\u672c\u7ad9\u65e0" for every empty contact field. If you filter on the old value, switch to the new ones: Where New value category , city_category , city , keyword_suggestion rows (all fields) not_queried (not a supplier record: catalog index row) emails on other rows not_verified (supplier email is not read from any page) phones , address , person , geo on search and export rows, unless a detail page gave another reason not_on_list_page (search result card) or not_on_list_page (export search result) phones , person , address , geo when the Actor read a present-but-empty page field Not on source: shows no (also not_present in quality.missingFields ) Otherwise not_verified ( ) , naming the page and what was missing If you counted every "\u672c\u7ad9\u65e0" as a confirmed gap, count only Not on source values now.

**Does it return supplier phones and emails?**

Public supplier phones are included when present; supplier emails are not returned. Export search does not provide supplier phone coverage.

**Does it submit inquiries or log in?**

No. It does not submit Contact Supplier, Get Best Price or Send Inquiry forms, and does not use an IndiaMART login.

## Related b2b & suppliers sources

- [Europages Companies | European Suppliers & Categories](europages-com.md)
- [Faire Wholesale Products | Brands, Wholesale Prices & MOQs](faire-com.md)
- [Global Sources Supplier Products | Company & Country](globalsources-com.md)
- [iPROS | Japan B2B products and companies](ipros-com.md)
- [Kompass B2B Company Directory | Activities & Company Types](kompass-com.md)
- [MonotaRO Catalog Products | Yen Prices, Brands & Specs](monotaro-com.md)
- [Thomasnet US Supplier Profiles | Sales, Staff & Headings](thomasnet-com.md)
- [Xometry Capability Pages | Processes, Materials & Cases](xometry-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
