# Thomasnet US Supplier Profiles | Sales, Staff & Headings

**Thomasnet 美国供应商档案｜营收、人数与分类**

B2B & suppliers / B2B 与供应商 · Source: thomasnet.com · Full web page: [https://kaneliu120.github.io/datasets/thomasnet-com/](https://kaneliu120.github.io/datasets/thomasnet-com/)

A spreadsheet of North American manufacturers and industrial suppliers from public Thomasnet profiles, one company per row, for the capability you name, nationwide or near a US ZIP code.

| | |
|---|---|
| Coverage | Thomasnet US industrial supplier profiles, headings, catalogs and categories, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Supplier search (keyword) (`supplier_search`), Category (heading) supplier list (`heading`), Company profile (`company`), Browse categories (`browse`), Company directory (A-Z) (`enumerate`), Product catalog search (`catalog`), Category tree (taxonomy) (`taxonomy`), Suggestions / popular searches (`suggest`), Supplier filter reference list (`filters`) |
| Markets (4) | United States (USA), Canada, North America (US + Canada), All Regions |
| Row contract | 1 row = 1 entity. Each row is one public Thomasnet supplier profile for the Product or service you enter. |
| Output fields | 110 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/thomasnet-suppliers) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/thomasnet-suppliers?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/thomasnet-suppliers) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/thomasnet-suppliers.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/thomasnet-com/openapi.json) |
| Apify Store | [Apify Actor thomasnet-scraper](https://apify.com/lentic_clockss/thomasnet-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/thomasnet-com/openapi.json) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/thomasnet-us-industrial-suppliers) |
| API.market | [API.market listing](https://api.market/store/opendata-best/thomasnet-suppliers) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-thomasnet-com.opendata.best/s/thomasnet-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source thomasnet-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| n8n | [Dedicated n8n node package for this source](https://www.npmjs.com/package/n8n-nodes-thomasnet-suppliers) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/thomasnet-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/thomasnet-suppliers.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/thomasnet-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/thomasnet-com/](https://kaneliu120.github.io/datasets/thomasnet-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/thomasnet-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/thomasnet-suppliers` (API.market key required).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/thomasnet-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per industrial supplier, read from public Thomasnet profiles for the product or service you enter.

You can read company descriptions and compare their main categories and other capabilities. Annual sales, employee counts and founding years help you compare business size and age. Addresses, websites and profile links help you review suppliers. Phone numbers show only the first three and last two digits. Public staff names and roles appear if listed.

The profiles mainly cover US and Canadian suppliers, with nationwide or US ZIP-code searches.

### What the file contains

- **Company and capabilities.** You can read company names and descriptions, with the main industrial category and other listed capabilities.
- **Business size and age.** You can compare annual sales, employee counts and founding years to shortlist suppliers.
- **Locations and public contacts.** You get addresses, websites, profile links and available staff names and roles, with phone numbers showing only the first three and last two digits.

### What does Thomasnet Scraper do?

Thomasnet Scraper structures public US and Canadian supplier data for procurement and research (`usa`, `canada`, `north_america`, `all`). It is unofficial, not affiliated with Thomas Publishing or Thomasnet.

Collect supplier lists/profiles, categories, directory entries, catalogs, suggestions and filter references. `enrichDetails` adds profile information by default without separately billed rows; `includeProducts` adds billed product rows and defaults to off.

### What data can you extract from Thomasnet?

Rows carry `rowType`, `recordType`, `id`, `source` and `scrapedAt`. Types are `supplier`, `product`, `heading`, `category`, `catalog_item`, `suggestion` and `filter`; `entity` is a legacy value. Fields depend on the source and mode.

#### Supplier rows

| Field | Description | Example |
| --- | --- | --- |
| `tgramsId` | Thomasnet company identifier | `30989688` |
| `name` | Supplier name | `Example Manufacturing` |
| `profileUrl` | Company profile link | `https://www.thomasnet.com/company/…/profile` |
| `website` | Published supplier website | `https://example.com` |
| `primaryPhone` | Published phone; masked by default | `+1 555 0100` |
| `phones` | Public phone entries; values masked, `e164` omitted | `[{"value":"+1 555 0100"}]` |
| `address` | Street, locality, region, postal code, country | `{"locality":"Cleveland","region":"OH"}` |
| `countryCode` | ISO 3166-1 alpha-2 country code derived from the supplier address; null when unavailable | `US` or `CA` |
| `geo` | Published coordinates | `{"lat":41.5,"lng":-81.7}` |
| `annualSales` | Source sales band | `$1 - 4.9 Mil` |
| `numberEmployees` | Source employee band | `10-49` |
| `yearFounded` | Published founding year | `1980` |
| `capabilities` | Supplier capabilities | `[]` |
| `personnel` | Published names and roles | `[{"name":"Jane Doe","title":"Sales Manager"}]` |
| `web` | Website and published social links | `{"website":"https://example.com","socials":[]}` |

Company profile attributes include `descriptionByCompany` (supplier-authored), `logoTitle`, `otherActivities`, `premiums`, `isAffiliationPage` and `certifications`, depending on the source and enrichment.

`redactPhones` (default `true`) masks `primaryPhone`, `phones[].value` and personnel phone fields and omits `phones[].e164`; set `false` for unmasked numbers. Thomasnet's public supplier profiles do not publish emails: `emails` is `[]`, with `absenceReasons.emails = "absent_on_site"` (or `"not_requested"` when excluded via `fields`), and `leadAbsences` gives the readable reason.

#### Product rows

| Field | Description | Example |
| --- | --- | --- |
| `productId` | Product identifier within its supplier | `123:product:456` |
| `supplierId` | Parent company identifier | `123` |
| `supplierName` | Parent supplier name | `Example Manufacturing` |

Product rows also carry the product name and supplier location; supplier rows do not embed a product list.

#### Catalog rows

| Field | Description | Example |
| --- | --- | --- |
| `catalogId` | Catalog row identifier | `12345` |
| `thomasUrl` | Published catalog link | `https://www.thomasnet.com/` |
| `partNumber` | Published part number | `EX-100` |

Catalog rows use `rowType: "catalog_item"` and can include `company`, `imageUrl` and `attributes`.

#### Heading rows

| Field | Description | Example |
| --- | --- | --- |
| `headingId` | Supplier heading identifier | `45330503` |
| `name` | Heading name | `CNC Machining` |
| `companyCount` | Source's company count for the heading | `25` |

#### Category rows

| Field | Description | Example |
| --- | --- | --- |
| `categoryId` | Category identifier | `123` |
| `slug` | Category text used for navigation | `machinery` |
| `categoryCount` | Number of child categories reported | `12` |

#### Suggestion rows

| Field | Description | Example |
| --- | --- | --- |
| `suggestType` | Suggestion group | `headings_family` |
| `term` | Requested text or returned popular search | `valves` |

#### Filter rows

| Field | Description | Example |
| --- | --- | --- |
| `filterId` | Supplier filter reference ID | `123` |
| `section` | Group containing the reference | `Locations Served` |

### How to scrape Thomasnet

1. Open Thomasnet Scraper in Apify Console.
2. Fill a target field such as `query`, leaving `mode` on `auto` for supplier searches.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset to inspect and download rows.

Empty input `{}` starts a billed three-row `cnc machining` example. Targets auto-select modes: URLs win over IDs, category slugs, then keywords. Check `INPUT_REPORT` when combining targets.

#### Supplier search

Use `query` or `searchQueries`. `supplier_search` collects supplier lists up to `maxResults`; optional regional filters or `zip`/`radius` narrow geography and `taxonomyFamilyId` scopes to a taxonomy family.

#### Markets and geographic filters

Markets: `usa` (default), `canada`, `north_america` (US + Canada), `all` (all Thomasnet regions, not worldwide coverage). Aliases include `us`, `ca`, `na`, and `global`, respectively.

Coverage: **73 regions — 60 US industrial regions and 13 Canadian provinces/territories**: Alberta (AB), British Columbia (BC), Manitoba (MB), New Brunswick (NB), Newfoundland and Labrador (NL), Nova Scotia (NS), Ontario (ON), Prince Edward Island (PE), Quebec (QC), Saskatchewan (SK), Northwest Territories (NT), Nunavut (NU), and Yukon (YT).

- **`state`**: name or two-letter code for 50 US states, DC/PR/VI, or 13 Canadian provinces/territories. Seven split industrial states automatically expand to all sub-regions: California (CA), New York (NY), Texas (TX), Ohio (OH), Pennsylvania (PA), Massachusetts (MA), New Jersey (NJ). `state: "CA"` means California; `market: "ca"` means Canada.
- **`area`**: Thomasnet code, slug, or comma-separated codes: `ON`, `QC`, `BC`, `CS`, `CN`, `NT`, `GT`, `NA`, `ontario`, `CS,CN`. Unlike `state`, this can select individual industrial sub-regions.
- **`areaType`**: `SERVED` finds suppliers serving the region; `LOCATED` finds suppliers physically located there. Empty uses standard matching.
- **`zip` + `radius`**: US 5-digit ZIP (`44101`), Canadian postal code (`M5V2T6`, `L5T 1A1`), or forward sortation area/FSA (`M5V`). Radius is miles, entered as a string: `"50"`.
- **`location`**: location text; prefer regional codes or postal-code radius for precise selection.

`startUrls` accepts regional URLs, including `/suppliers/ontario/cnc-machining-45330503`. Without explicit `market`, `/suppliers/canada/cnc-machining-45330503` infers Canada and `/suppliers/north-america/cnc-machining-45330503` infers North America. An explicit market wins.

**Suppliers located in Ontario**
```json
{"market":"canada","query":"cnc machining","state":"ON","areaType":"LOCATED","maxResults":3}
```

**Suppliers serving selected California industrial regions**
```json
{"market":"usa","query":"cnc machining","area":"CS,CN","areaType":"SERVED","maxResults":3}
```

**Canadian postal-code radius search**
```json
{"market":"canada","query":"cnc machining","zip":"L5T 1A1","radius":"50","maxResults":3}
```

#### Heading

Use `headingId`, `headingSlug` or `startUrls` for curated shortlists. `supplementHeading` adds keyword matches up to `maxResults`, optionally scoped by `taxonomyFamilyId`. Prefer IDs for unresolved slugs.

#### Company

Use `companyUrl`, `detailUrls`, or `tgramsId` (optionally with `companySlug`). Profile URLs need a name and numeric ID.

#### Browse

Set `mode: "browse", query: ""` for root categories. Supply a returned slug in `query` or `headingSlug` for children. Omitted `query` retains the sample text.

#### Enumerate

Select `enumerate` for directory rows; `query: "A"` or `"A,B"` selects initial letters. Row limits still apply.

#### Catalog

Select `catalog` and enter product text in `query`; catalog rows are returned even when `includeProducts` is off.

#### Taxonomy

Select `taxonomy` for category trees, optionally scoped by `headingSlug`. Unavailable trees return no rows; try `browse` instead.

#### Suggest

Choose `suggest` and `suggestType`; provide `query` unless using `POPULAR`. Suggestions are not supplier profiles.

#### Filters

Select `filters` to list filter references, optionally scoped by `headingId`; they do not guarantee `filterIds` restrict public supplier search results.

### What you can do with it

- Filter by employee count to compare suppliers of a similar size.
- Sort by founding year to compare business age.
- Compare listed capabilities before opening supplier websites.

### Why use this Thomasnet scraper?

- Pay for delivered rows, plus the separate start fee.
- Match company and heading IDs across runs.
- Combine keywords or profile URLs.
- Continue partial runs using a cursor.
- Inspect missing fields and `RUN_SUMMARY` or `ERROR_SUMMARY`.

## 中文说明

每条是一份符合所填“产品或服务”的 Thomasnet 公开供应商档案。可填写“搜索中心的美国邮编”和“距邮编的距离”，或不填邮编，比较全美供应商。

你会得到一份文件，每条是一家工业供应商，来自与你所填产品或服务对应的 Thomasnet 公开档案。

你可以阅读公司描述，比较主要类别和其他能力。年销售额、员工人数和成立年份便于比较企业规模和年限。地址、网站和档案链接方便你了解供应商。电话号码仅显示前 3 位和后 2 位数字。公开员工姓名和职务仅在档案列出时提供。

档案主要覆盖美国和加拿大供应商，可搜索全美或美国邮编周边。

- **公司与业务能力**：你可以阅读公司名称和描述，查看主要工业类别及其他列出的能力。
- **企业规模与年限**：你可以比较年销售额、员工人数和成立年份，筛选供应商。
- **位置与公开联系方式**：你会得到地址、网站、档案链接及有提供的员工姓名和职务，电话号码仅显示前 3 位和后 2 位数字。

**用法**

- 按员工人数筛选，比较规模相近的供应商。
- 按成立年份排序，比较企业年限。
- 打开供应商网站前，先比较列出的业务能力。

**限制**

- 地点搜索使用 5 位美国邮编，可选 10 至 200 英里的距离，不接受州或地区；邮编留空时搜索全美。
- 交付文件中的电话经过部分遮挡，仅显示前 3 位和后 2 位数字。
- 不包含高管私人邮箱、询价请求或采购订单。
- 每笔订单最多 100,000 条，网站、销售额和员工人数需下载后筛选。

## Input parameters

All 32 parameters of the Apify Actor `lentic_clockss/thomasnet-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `supplier_search`, `heading`, `company`, `browse`, `enumerate`, `catalog`, `taxonomy`, `suggest`, `filters` | Choose Auto to select a mode from your URLs, IDs, category, or keywords. Choose browse, enumerate, taxonomy, filters, catalog, or suggest explicitly for those outputs. |
| `query` | Search query | string | — | Supplier or product search text. In browse mode, enter a category slug or an empty string for root categories; in enumerate mode, enter comma-separated initial letters. |
| `searchQueries` | Search queries | array | — | Supplier or catalog keywords. Each keyword has its own maxResults row limit. |
| `startUrls` | Start URLs | array | — | Thomasnet search, heading, or company URLs. Each URL has its own maxResults row limit. |
| `companyUrl` | Company profile URL | string | — | A Thomasnet company profile URL ending in /company/ - /profile. This is one input with its own maxResults row limit. |
| `detailUrls` | Detail URLs | array | — | Thomasnet company profile URLs ending in /company/ - /profile. Each URL has its own maxResults row limit. |
| `tgramsId` | Company tgramsId | string | — | Numeric Thomasnet company identifier for a company profile run. |
| `companySlug` | Company slug | string | — | Optional company URL slug to use with tgramsId, such as electro-plastics. |
| `headingSlug` | Heading slug | string | — | Heading slug such as cnc-machining, or a category slug for browse or taxonomy mode. |
| `headingId` | Heading ID | string | — | Numeric Thomasnet heading identifier, such as 45330503. Use it for a supplier heading list or to scope filter references. |
| `maxResults` | Max results per input | integer | 1–500 | Maximum rows for each keyword, URL, company, or heading input; omit for 70, with larger requests collected in parts of up to 70. Supplier and product rows share this limit; the total run also stops at your maximum charge, and Free plans allow 200 rows per run and 10 runs. |
| `market` | Market | string | default `"usa"`; one of `usa`, `canada`, `north_america`, `all` | Supplier directory coverage: United States, Canada, North America (US + Canada), or all available regions. Defaults to usa. |
| `area` | Region / Industrial Area | string | — | Thomasnet region code, slug, or comma-separated codes across 73 US and Canadian regions (60 US industrial regions and 13 Canadian provinces/territories). Examples: ON, QC, BC, CS, CN, NT, GT, NA, ontario, or CS,CN. Use areaType to choose suppliers serving or physically located in the selected area. |
| `areaType` | Location Match Type | string | default `""`; one of ``, `SERVED`, `LOCATED` | SERVED finds suppliers serving the selected region; LOCATED finds suppliers physically located there. Leave empty to use the standard location match. |
| `state` | State or Province | string | — | US state or Canadian province/territory name or two-letter code: 50 US states plus DC/PR/VI, or 13 Canadian provinces/territories. Examples: CA, TX, OH, ON, QC, BC. Split industrial states (CA, NY, TX, OH, PA, MA, NJ) automatically expand to all their sub-regions. |
| `suggestType` | Suggest facet | string | default `"HEADINGS_FAMILY"`; one of `HEADINGS_FAMILY`, `HEADINGS`, `CATEGORIES`, `BRANDS`, `PRODUCTS`, `CAD`, `COMPANIES`, `COMPANY`, `AUTO`, `GEO`, `POPULAR` | Suggestion group for suggest mode: category families, brands, products, CAD models, companies, autocomplete, locations, or popular searches. POPULAR needs no query; HEADINGS and CATEGORIES mean category families, and COMPANY means companies. |
| `zip` | ZIP or postal code | string | — | US 5-digit ZIP code (for example 44101), Canadian postal code (M5V2T6 or L5T 1A1), or forward sortation area (FSA, for example M5V). Use with radius in miles for geographic supplier search. |
| `radius` | Radius | string | — | Search radius in miles, entered as a whole-number string together with zip. |
| `filterIds` | Filter IDs | array | — | Optional filter IDs from filters mode. Accepted for compatibility, but ignored by Thomasnet guest search; do not rely on them to restrict results. |
| `taxonomyFamilyId` | Taxonomy family ID | string | default `""` | Optional Thomasnet taxonomyFamilyId filter for supplier_search (GetCompaniesTextGuided). |
| `supplementHeading` | Supplement heading shortlist | boolean | default `false` | When enabled in heading mode, backfill beyond the curated GetCompanies shortlist via GetCompaniesTextGuided filtered to matching headingId. |
| `maxPages` | Max pages | integer | default `1`; 1–40 | Page limit for catalog and enumerate modes. The default 1 follows maxResults; a value above 1 caps the pages read. |
| `enrichDetails` | Enrich details | boolean | default `true` | Add available company profile information to supplier rows from search, heading, and enumerate modes. Enabled by default; this does not add separately billed profile rows. |
| `includeProducts` | Include products as rows | boolean | default `false` | Add supplier products as separate billed rows; off by default. Supplier and product rows share the input limit, while catalog mode returns catalog rows regardless of this setting. |
| `includeStreet` | Include street address | boolean | default `true` | Include published street and unit details by default. Turning this off removes street, unit, address1-3, and the combined full address, including enriched rows. |
| `redactPhones` | Redact phones | boolean | default `true` | Mask phone numbers across primaryPhone, phones[], and personnel by default (omitting e164). Set to false to return unmasked company phone numbers. |
| `useSeedPool` | Prefer saved directory entries | boolean | default `false` | Prefer saved company directory and filter entries when available. Taxonomy always requires available category-tree data and may return no rows when it is unavailable. |
| `fields` | Output fields | array | — | Select output field names, or leave empty for the normal output; ["*"] requests all available fields. Selecting fewer fields does not turn off enrichDetails. |
| `location` | Location | string | — | Location text for geographic supplier search. Use state or area for specific regional selections, or zip with radius for a postal-code radius search. |
| `transactionType` | Compatibility transaction type | string | — | Legacy compatibility field; ignored. It does not change the query, mode, or supplier results. |
| `workerBaseUrl` | Developer testing setting | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "precision castings",
  "maxResults": 3
}
```

**Example input**

```json
{
  "headingId": "45330503",
  "maxResults": 3
}
```

**Example input**

```json
{
  "companyUrl": "https://www.thomasnet.com/company/electro-plastics-30989688/profile",
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string |  | Across all 9 live modes, rows use 7 concrete types: supplier, product, heading, category, catalog_item, suggestion, or filter. The entity value is retained for backward compatibility. |
| `id` | string |  | Identifier for the entity in this row. |
| `supplierId` | string \| null |  | Supplier tgramsId this row belongs to (supplier and product rows). |
| `supplierName` | string \| null |  | Parent supplier name (product rows only). |
| `supplierUrl` | string \| null |  | Parent supplier profile URL (product rows only). |
| `productId` | string \| null |  | Product identifier combining the supplier ID with a product-specific ID. |
| `productCount` | integer \| null |  | Size of the complete products list returned by company detail with includeProducts=true, before the row budget is applied (supplier rows only). Empty detail list is 0; search previews, unrequested, missing or null detail lists yield null. |
| `subproductCount` | integer \| null |  | Nested child products returned with this product row (detail queries only, capped by the source page size). Null when not collected. |
| `recordType` | string \| null |  | Record type; matches rowType in this Actor output. |
| `suggestType` | string \| null |  | Suggestion group selected for the run, such as headings_family, companies, geo, or popular. |
| `typename` | string \| null |  | Source-provided subtype of a suggestion. |
| `term` | string \| null |  | suggestion/popular term |
| `count` | integer \| null |  | suggestion count |
| `popularity` | number \| integer \| null |  | suggestion score |
| `filterId` | string \| null |  | Identifier of a supplier filter reference. |
| `section` | string \| null |  | filter rows: owning section (e.g. Locations Served) |
| `field` | string \| null |  | Source field associated with a filter reference. |
| `parentSlug` | string \| null |  | taxonomy/category rows: parent slug |
| `rootSlug` | string \| null |  | taxonomy/category rows: root category slug |
| `familyId` | string \| null |  | Identifier of the family containing a heading. |
| `familyName` | string \| null |  | heading rows: MLLP family name |
| `tgramsId` | string \| null |  | Thomas primary key |
| `catalogId` | string \| null |  | Catalog entity id (catalog_item rows) |
| `categoryId` | string \| null |  | Browse category id (category rows) |
| `headingId` | string \| null |  | Heading id (heading rows + supplier heading object) |
| `slug` | string \| null |  | URL slug for heading/category rows |
| `naturalName` | string \| null |  | Natural-language heading name |
| `name` | string \| null |  | Published name of the entity represented by this row. |
| `title` | string \| null |  | Alias of name |
| `url` | string \| null |  | Synthesized profile / heading / catalog URL |
| `profileUrl` | string \| null |  | Company /company/{slug}-{tgramsId}/profile |
| `thomasUrl` | string \| null |  | Catalog item URL on thomasnet.com |
| `imageUrl` | string \| null |  | Catalog item image |
| `website` | string \| null |  | Published supplier website URL. |
| `logoUrl` | string \| null |  | Published supplier logo image URL. |
| `logoTitle` | string \| null |  | Source-provided title of the supplier logo. |
| `description` | string \| null |  | HTML-stripped description/descriptionByCompany |
| `descriptionByCompany` | string \| null |  | Raw supplier-authored description (enumerate surface) |
| `pdmText` | string \| null |  | HTML-stripped pdm_text |
| `annualSales` | string \| null |  | Annual sales range reported by Thomasnet. |
| `numberEmployees` | string \| null |  | Employee count range reported by Thomasnet. |
| `yearFounded` | string \| null |  | Published company founding year. |
| `primaryPhone` | string \| null |  | Plaintext or redacted per redactPhones |
| `source` | string \| null |  | Constant 'thomasnet.com' |
| `sourceUrl` | string \| null |  | Source URL associated with the collected row. |
| `scrapedAt` | string \| null |  | ISO-8601 UTC row-generation time |
| `tier` | string \| null |  | Thomas tier (passthrough) |
| `type` | string \| null |  | Thomas company type (passthrough) |
| `rank` | integer \| string \| null |  | Thomas search rank |
| `distance` | number \| string \| null |  | Distance when zip/radius supplied |
| `catalogType` | string \| null |  | Thomas catalog type (passthrough) |
| `itemCount` | integer \| null |  | Catalog item count |
| `partNumber` | string \| null |  | Catalog part number |
| `categoryCount` | integer \| null |  | Category children count (category rows) |
| `companyCount` | integer \| null |  | Heading company count (heading rows) |
| `isAdvertiser` | boolean \| null |  | Whether Thomasnet marks the supplier as an advertiser. |
| `isClaimed` | boolean \| null |  | Whether Thomasnet marks the company profile as claimed. |
| `isMultiLocation` | boolean \| null |  | Whether Thomasnet marks the supplier as having multiple locations. |
| `isTopResponder` | boolean \| null |  | Whether Thomasnet marks the supplier as a top responder. |
| `isAffiliationPage` | boolean \| null |  | Whether Thomasnet marks the profile as an affiliation page. |
| `xometryVerified` | boolean \| null |  | Whether the supplier carries the source-provided Xometry verification flag. |
| `mainLocationTgramsId` | string \| null |  | Thomasnet identifier of the supplier's main location. |
| `mainLocationName` | string \| null |  | Published name of the supplier's main location. |
| `heading` | object \| null |  | Primary heading (singular). {headingId,name,naturalName,familyName,familyId,description,url} |
| `headings` | array \| null |  | All associated headings (plural) |
| `capabilities` | array \| null |  | Supplier capabilities listed by Thomasnet. |
| `families` | array \| null |  | Thomasnet classification families associated with the supplier. |
| `locationTypes` | array \| null |  | Source-provided location type identifiers and names. |
| `otherActivities` | array \| null |  | Enumerate surface |
| `premiums` | array \| null |  | Enumerate surface |
| `headingBrands` | array \| null |  | Brand entries associated with supplier headings. |
| `certificationTotals` | array \| null |  | [{type,count}] rollups |
| `certifications` | array \| null |  | Detail rows (enrich only) |
| `brands` | array \| null |  | Detail rows (enrich only) |
| `videos` | array \| null |  | Search cards preview first 2; enrich lists all |
| `products` | array \| null |  | Not embedded in supplier rows from this Actor. With includeProducts enabled, supplier products are delivered as separate rows. |
| `attributes` | array \| null |  | Catalog item attributes |
| `company` | object \| null |  | Catalog_item rows: nested {tgramsId,name,website} subset |
| `phones` | array \| null |  | Published business phone entries; values are masked and e164 is omitted when redactPhones is true (default). |
| `emails` | array \| null |  | Empty for the supported public records. The reason code in leadAbsences indicates that email addresses are not available on the site. |
| `address` | object \| null |  | Dual-track: raw keys (address1/2/3, city, state, stateName, zip, zip4, county, country, latitude, longitude) plus normalized lead keys (street=address1, unit=address2, locality=city, region=state\|stateName, postalCode=zip, full=concatenated). includeStreet=false drops street/unit/address1-3/full. |
| `geo` | object \| null |  | Published location coordinates normalized to lat and lng. |
| `person` | object \| null |  | Primary contact — first non-empty personnel[].name (not all personnel) |
| `org` | object \| null |  | Organization name and Thomasnet company identifier associated with the row. |
| `web` | object \| null |  | Published supplier website and deduplicated social profile URLs. |
| `leadSource` | string \| null |  | Source of the contact information: search, enumerate, detail, or catalog. |
| `leadReveal` | string \| null |  | Whether a public phone number was found: visible when present, otherwise absent. |
| `leadAbsences` | object \| null |  | Keys: emails\|phones\|address\|person\|org\|web. Values indicate whether the field is not on the source (with quality.evidence saying where it was checked), partially missing, or not carried on the source page or API used for this row. |
| `absenceReasons` | object |  | Structured per-field empty reason codes (absent_on_site, not_requested, not_in_surface, partial, not_applicable). |
| `personnel` | array \| null |  | Published personnel names and job titles, with phone fields masked when redactPhones is true (default). |
| `social` | array \| null |  | Published social entries. An accountId may be a full URL, an account name, or a path; only published full URLs are included in web.socials. |
| `quality` | object \| null |  | Per-field data provenance and absence metadata attached during normalization. |
| `isCad` | boolean \| null |  | Whether Thomasnet marks the product or catalog item as having CAD models available. |
| `subtitle` | string \| null |  | Secondary label or location/category subtitle returned on suggestion items. |
| `totalCount` | integer \| null |  | Upstream total match count associated with a catalog or directory response. |
| `address1` | string \| null |  | First address line returned as a top-level field by Thomasnet. |
| `address2` | string \| null |  | Second address line returned as a top-level field by Thomasnet. |
| `address3` | string \| null |  | Third address line returned as a top-level field by Thomasnet. |
| `city` | string \| null |  | City returned as a top-level address field or suggestion location. |
| `state` | string \| null |  | State or province code returned as a top-level address field or suggestion location. |
| `stateName` | string \| null |  | Full state or province name returned as a top-level address field. |
| `zip` | string \| null |  | ZIP or postal code returned as a top-level address field or suggestion location. |
| `zip4` | string \| null |  | Four-digit ZIP code extension returned as a top-level address field. |
| `country` | string \| null |  | Country returned as a top-level address field or suggestion location. |
| `county` | string \| null |  | County returned as a top-level address field. |
| `latitude` | number \| string \| null |  | Published latitude coordinate, returned as a number or numeric string. |
| `longitude` | number \| string \| null |  | Published longitude coordinate, returned as a number or numeric string. |
| `supplierAddress` | object \| null |  | Product rows: parent supplier address passthrough. |
| `supplierGeo` | object \| null |  | Product rows: parent supplier geo passthrough. |
| `countryCode` | string \| null |  | ISO 3166-1 alpha-2 country code derived from supplier address (US or CA). |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/thomasnet-suppliers.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Northwind Components Ltd | Sample Industrial Supply |
| `name` | Northwind Components Ltd | Sample Industrial Supply |
| `url` | https://www.thomasnet.com/company/10481234 | https://www.thomasnet.com/company/20489901 |
| `address` | 12 Example Street, Austin, TX | 12 Example Street, Austin, TX |
| `tgramsId` | 10481234 | 20489901 |
| `profileUrl` | https://www.thomasnet.com/company/10481234 | https://www.thomasnet.com/company/20489901 |
| `description` | Public listing example for a ceramic kettle. Dummy copy only. | Public listing example for a ceramic kettle. Dummy copy only. |
| `annualSales` | example | example |
| `heading` | example | example |
| `headings` | example | example |

Phone numbers show only the first three and last two digits; private executive emails are excluded.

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
Use the OpenData MCP server to collect Thomasnet US Supplier Profiles data. Request: Product or service: cnc machining. Return up to 20 rows (one row per entity) as a table with these columns: title, name, url, address, tgramsId, profileUrl, description, annualSales, heading, headings. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Thomasnet US Supplier Profiles (10 columns, one row per entity). Filter by employee count to compare suppliers of a similar size. Sort by founding year to compare business age. Compare listed capabilities before opening supplier websites. Use only the values in the file and point out empty columns instead of guessing. Note: Phone numbers show only the first three and last two digits; private executive emails are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/thomasnet-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~thomasnet-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "precision castings", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/thomasnet-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/thomasnet-scraper",
  "input": {
    "query": "{{Search query}}",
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
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Thomasnet?

The Actor uses pay-per-event pricing: a **$0.005** start event per GB of allocated memory, minimum one event (**$0.005** at 512 MB). Platform usage is included.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

- `maxResults` applies to each input (default 70; larger requests are split into parts of 70, subject to source limits).
- Supplier and optional product rows share the input limit; categories, headings, suggestions and filter references are also billed rows.
- Free Apify plan runs stop at 200 rows, with a developer-set allowance of 10 runs; paid plans remove this run allowance, not prices or input limits.
- Set **Maximum cost per run** (`maxTotalChargeUsd`) to cap the run's charges; collection stops when the allowance is exhausted.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row within the 200-row cap).

Example: three keywords delivering five rows each give 15 rows; on the Free plan at 512 MB the cost is `15 × $0.003 + $0.005 = $0.050`.

### Limitations

- Place searches use a five-digit US ZIP code and an optional distance of 10 to 200 miles, not states or regions; an empty ZIP searches nationwide.
- Phone numbers are partially hidden in the delivered file, showing only the first three and last two digits.
- Private executive emails, requests for quotes and purchase orders are excluded.
- Each order can include up to 100,000 rows, and website, sales and employee filters must be applied after download.

- Markets cover the United States and Canada; `all` means all available Thomasnet regions. No private account data, submitted inquiries or authenticated supplier information is collected.
- Heading shortlists vary in length; `supplementHeading` backfills keyword matches up to `maxResults`, subject to source availability.
- `maxPages` controls catalog and enumerate pagination, not every mode.
- Taxonomy availability and suggestion counts depend on available source data.
- `productCount` can be absent when a complete product list was not collected; absence does not mean zero products.
- Requesting fewer `fields` does not guarantee enrichment is off; set `enrichDetails` explicitly when appropriate.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Thomasnet supplier file?**

Each row describes a supplier, with its company name, description and industrial capabilities. You can compare annual sales, employee counts and founding years. Addresses, websites and profile links help you review companies. Phone numbers show only the first three and last two digits; public staff names and roles appear if listed.

**How do I order Thomasnet suppliers near one place?**

Enter an industrial category or manufacturing keyword in the Product or service box, for example CNC machining, custom injection molding or sheet metal fabrication. To search near one place, add a US ZIP code and choose a distance from 10 to 200 miles; left empty, suppliers from all of the US are listed. There are no filters for a verified website, revenue or headcount; annual sales, employee counts and websites in the rows let you narrow the list in the file.

**How are phone numbers shown in the Thomasnet file?**

Phone numbers are masked in the file: each number shows only the first three and last two digits. Staff names and roles appear where the public profile lists them; private emails of executives are not collected. Coverage is public profiles of mainly US and Canadian suppliers; requests for quotes and purchase orders are not part of it. Up to 100,000 rows per order.

**Can I get a list of CNC machining shops near one city from Thomasnet?**

Yes. Search CNC machining with a ZIP code in the area, such as 44114 for Cleveland, and a distance such as 200 miles, and choose how many suppliers you want. The rows carry addresses and websites alongside employee counts, annual sales and founding years, so you can filter shops by size and age and keep a shortlist to request quotes from yourself.

**When will my Thomasnet supplier list be delivered?**

The profiles are collected after you order, for the search you entered. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. When the directory lists fewer matching suppliers than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Thomasnet?**

This Actor collects publicly accessible data; you are responsible for complying with Thomasnet's terms and applicable data-protection law (personal data requires a lawful basis; public visibility alone is not permission for every use).

**Why did my run end as ABORTED?**

ABORTED means the run was aborted, not that it reached its timeout. Use Abort gracefully to retain collected rows and obtain a cursor.

**How many results can I get?**

Request 1–500 rows per input, subject to source availability, cost caps and Free-plan limits. Use supplementHeading to extend shortlists.

**Why are some fields empty?**

Check absenceReasons for structured empty-field codes and leadAbsences for explanations; emails are not published and personnel/social links are optional.

**Does this contact suppliers or sign in?**

No. It does not log in or submit Contact Supplier, Claim or registration forms; it is an unofficial data-collection tool, not a Thomasnet service.

**Can I filter by city or transaction type?**

Use regional filters, location , or zip / radius as described above. transactionType is ignored; filterIds is not a reliable search restriction.

**Why is a taxonomy run empty?**

Category-tree data may be unavailable, or the subtree may have no matching entries; try browse with query: "" for root categories, then follow a returned slug.

## Related b2b & suppliers sources

- [Europages Companies | European Suppliers & Categories](europages-com.md)
- [Faire Wholesale Products | Brands, Wholesale Prices & MOQs](faire-com.md)
- [Global Sources Supplier Products | Company & Country](globalsources-com.md)
- [IndiaMART Supplier Listings | Prices, Companies & Cities](indiamart-com.md)
- [iPROS | Japan B2B products and companies](ipros-com.md)
- [Kompass B2B Company Directory | Activities & Company Types](kompass-com.md)
- [MonotaRO Catalog Products | Yen Prices, Brands & Specs](monotaro-com.md)
- [Xometry Capability Pages | Processes, Materials & Cases](xometry-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
