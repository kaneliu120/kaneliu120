# Kompass B2B Company Directory | Activities & Company Types

**Kompass B2B 企业名录｜业务活动与公司类型**

B2B & suppliers / B2B 与供应商 · Source: kompass.com · Full web page: [https://kaneliu120.github.io/datasets/kompass-com/](https://kaneliu120.github.io/datasets/kompass-com/)

This page sells a CSV of companies from the public Kompass business directory for the country and industry you name, topped up from Europages when Kompass has too few matches, with company name, activities and directory link per row.

| | |
|---|---|
| Coverage | Kompass B2B company directories, public contacts and products across 70+ country subdomains, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Company search (keyword) (`company_search`), Product search (keyword) (`product_search`), Company page (`company`), Company product list (`company_products`), Product page (`product`), Region list (`region`), Sector list (`sector`), Country sitemap (company seed rows) (`sitemap`), Directory categories (markets, sectors & regions) (`categories`) |
| Markets (70) | ae, ar, at, au, az, be, bg, br, ca, ch, cl, cn, co, cz, de, dk, dz, ec, ee, eg, es, fi, fr, gb, ge, gr, hk, hr, hu, id, ie, il, in, it, jp, kr, kz, lb, lt, lu, lv, ma, md, mx, my, nl, no, nz, pe, ph, pk, pl, pt, ro, rs, ru, sa, se, sg, si |
| Row contract | 1 row = 1 entity. Each row is one public company listing for your Industry or product keyword and Country. |
| Output fields | 90 documented; free sample has 8 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/kompass-companies) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/kompass-companies?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/kompass-companies) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/kompass-companies.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/kompass-com/openapi.json) |
| Apify Store | [Apify Actor kompass-scraper](https://apify.com/lentic_clockss/kompass-scraper) |
| RapidAPI | [RapidAPI listing (kaneliu10 team)](https://rapidapi.com/kaneliu10/api/kompass-b2b-companies-and-products) |
| API.market | [API.market listing](https://api.market/store/opendata-best/kompass-b2b) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source kompass-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/kompass-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/kompass-companies.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/kompass-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/kompass-com/](https://kaneliu120.github.io/datasets/kompass-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/kompass-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

API.market native MCP endpoint: `https://api.market/api/mcp/opendata-best/kompass-b2b` (API.market key required).

## Overview

You get a file with one row per company, read from public Kompass directory searches, with public Europages companies added when Kompass has too few matches.

You can compare company names and locations, with reference numbers to spot the same company across searches. You can see what companies do, their roles such as manufacturer or distributor, and employee size ranges. You get directory links and public executive names or company phones and emails only if the company page publishes them.

Coverage spans 70 selectable country sites, with one keyword and one country per order.

### What the file contains

- **Companies and locations.** You can compare company names and locations, with reference numbers to spot the same company across searches.
- **Activities and company size.** You can see what companies do, their roles such as manufacturer or distributor, and employee size ranges.
- **Directory links and contacts.** You get directory links and public executive names or company phones and emails only if the company page publishes them.

### What does Kompass Scraper do?

Kompass Scraper collects public business directory information for supplier research, market mapping and catalog analysis. Select a country such as France, Germany, Australia or the United States. The input form accepts 70 country codes; page availability and field coverage vary by country.

- **Company and product search:** `company_search` and `product_search` use keywords.
- **Direct pages:** `company` and `product` read a supplied URL.
- **Company catalogs:** `company_products` returns separate product rows.
- **Directory browsing:** `region` and `sector` return company rows, with an optional `tradeRole` filter (`producer`, `distributor`, `service`, `supplier`, `importer` or `exporter`).
- **Country sitemaps and categories:** `sitemap` returns company seed rows from a country's public sitemap, and `categories` lists directory markets, sectors and regions.
- **Contact enrichment:** `enrichDetails` is on by default. It adds available company details to the same row, without a second row charge.
- **Sponsored rows:** `includeSponsored` is off by default. If enabled, each sponsored row is billed like any other row.

### What data can you extract from Kompass?

#### Company rows

Fields depend on what the public page contains. Listing cards are less detailed than company pages.

| Field | Description | Example |
| --- | --- | --- |
| `type` | Row kind. | `company` |
| `name` | Company name. | `Example Manufacturing` |
| `kompassId` | Company identifier; inspect the source URL. | `FR8380178` |
| `url` | Source company page. | `https://fr.kompass.com/c/ipo-technologie/fr8380178/` |
| `country` | Country code; meaning depends on the source. | `fr` |
| `description` | Public company description. | `Industrial equipment supplier` |
| `companyTypes` | Business categories when listed. | `["Producer"]` |
| `employees` | Published employee count or range. | `100-249` |
| `phones` | Public phone entries. | `[{"value":"+1 555 0100","type":"landline"}]` |
| `emails` | Public company mailboxes. | `[{"value":"name@example.com","type":"work"}]` |
| `address` | Street, locality, postal code and country. | `{"locality":"Paris","country":"FR"}` |
| `geo` | Coordinates when published. | `{"lat":48.85,"lng":2.35}` |
| `person` | First listed executive. | `{"name":"Jane Doe","role":"Director"}` |
| `executives` | Published executive names and roles. | `[{"name":"Jane Doe","role":"Director"}]` |
| `contacts` | Named contacts when available. | `[{"firstName":"Jane","lastName":"Doe","phone":null}]` |
| `web` | Company website and social links. | `{"website":"https://example.com","socials":[]}` |
| `phone` | Primary phone string. | `+1 555 0100` |
| `fax` | Primary fax number. | `+1 555 0101` |
| `email` | Primary email string. | `name@example.com` |
| `website` | Primary company URL. | `https://example.com` |
| `websites` | All company websites. | `["https://example.com"]` |
| `classifications` | Activity codes `{system, code, label}` (`NACE Rev.2`, `NACE Rev.2.1`, `WZ`, `NAF`, `CNAE`, `ISIC 4`). | `[{"system":"NACE Rev.2","code":"28.13","label":"Manufacture of pumps"}]` |
| `naceCodes` | NACE code strings. | `["28.13"]` |
| `certifications` | Listed certifications. | `["DIN EN ISO 9001","ISO 14001","ASME U"]` |
| `leadSource` | Contact source category. | `detail` |
| `leadReveal` | Contact availability: `visible`, `gated` or `none`. | `visible` |
| `leadAbsences` | Absent or unchecked contact fields (`{}` when complete). | `{"emails":"not_verified","address":"partial"}` |
| `scrapedAt` | Collection timestamp. | `2026-10-24T08:00:00+00:00` |

##### Contact availability (`leadReveal` and `leadAbsences`)

- `leadReveal` is `visible` when public phone or email appears on the page, `gated` when restricted behind a paid option, or `none`.
- `leadAbsences` maps missing or unchecked contact fields (`{}` when complete) to English prefixes: `Not on source` (verified absent), `gated` (paid option), `partial` (incomplete card address), and `not_verified` or `not_on_list_page` (card row without detail read).

#### Product rows

Product rows describe products, not supplier contacts. Use `companyUrl` in a separate company run for contacts.

| Field | Description | Example |
| --- | --- | --- |
| `type` | Row kind. | `product` |
| `productId` | Product identifier. | `example-product-id` |
| `title` | Product name. | `Hydraulic pump` |
| `url` | Product page. | A Kompass `/p/` URL |
| `description` | Published product description. | `Industrial hydraulic pump` |
| `category` | Product category when listed. | `Pumps` |
| `brand` | Brand on a product detail page. | `Example Brand` |
| `image` | Product image URL. | `https://example.com/product.jpg` |
| `companyName` | Supplier name. | `Example Manufacturing` |
| `companyUrl` | Related company page. | A Kompass `/c/` URL |

#### Category and sitemap rows

`categories` lists directory entries (markets, sectors and regions) for a country, and `sitemap` returns company URLs and identifiers from the country's public sitemap.

| Field | Description | Example |
| --- | --- | --- |
| `type` | Row kind (`category` or `sitemap`). | `category` |
| `kind` | Directory entry level when applicable (`country`, `sector` or `region`). | `sector` |
| `categoryId` | Category identifier on directory catalog rows. | `fr:sector:02` |
| `sectorId` | Numeric Kompass sector code on sector catalog rows. | `02` |
| `regionCode` | Kompass region code on region catalog rows. | `fr_11` |
| `kompassId` | Company identifier on sitemap seed rows. | `FR8380178` |
| `name` | Entry or company name when available. | `Ile-de-France` |
| `url` | Target Kompass URL. | `https://fr.kompass.com/r/ile-de-france/fr_11/` |

### How to scrape Kompass

1. Open Kompass Scraper in Apify Console.
2. Fill one target field and choose the country for searches.
3. Set `maxResults` to 3 for a first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

Empty input `{}` runs a sample `company_search` for `machinery` in `fr` (`maxResults: 3`); normal start and row charges apply. With `mode: "auto"`, filling one target field selects its mode:

- **Search (`company_search`, `product_search`):** fill `query` or `searchQueries` (set `mode: "product_search"` for products).
- **Direct pages (`company`, `company_products`, `product`):** fill `companyUrl`, `productUrl`, or matching `detailUrls` (set `mode: "company_products"` for catalog products).
- **Region & sector lists (`region`, `sector`):** fill `regionUrl`/`regionCode`/`region` or `sectorUrl`/`sectorId`/`sector`, plus optional `tradeRole` (`producer`, `distributor`, `service`, `supplier`, `importer`, `exporter`).
- **Country sitemaps & categories (`sitemap`, `categories`):** set `mode` and `country` to collect company seed rows or directory markets, sectors and regions.

### What you can do with it

- Filter by business role to compare manufacturers or distributors.
- Count distinct company reference numbers to avoid counting a company twice.
- Compare employee size ranges for companies with similar activities.

### Why use this Kompass scraper?

- **Pay per delivered row.** Pages that produce no dataset row do not incur a row charge; the start fee is separate.
- **Keep delivered data.** A run that reaches its timeout delivers the rows collected so far and gives you a `nextCursor` to continue.
- **Understand gaps.** Missing fields stay empty, with contact absence reasons where available.
- **Batch inputs.** Use several keywords or matching URLs without creating a run for each one.
- **No proxy setup.** You do not need to set up proxies.

## 中文说明

每条是一家与你填写的“行业或产品关键词”和“国家”匹配的公开公司。文件使用 Kompass 信息，Kompass 匹配结果太少时，会补充 Europages 的公开公司。

你会得到一份文件，每条对应一家公司，内容来自 Kompass 公开名录搜索；Kompass 匹配结果太少时，会补充 Europages 的公开公司。

你可以比较公司名称和地点，并用编号识别不同搜索中的同一家公司。可以了解公司的业务、制造商或经销商等角色，以及员工规模区间。文件提供名录链接；公开高管姓名、公司电话和邮箱仅在公司页面发布时提供。

覆盖 70 个可选国家站，每个订单对应一个关键词和一个国家。

- **公司与地点**：你可以比较公司名称和地点，并用编号识别不同搜索中的同一家公司。
- **业务与公司规模**：你可以了解公司的业务、制造商或经销商等角色，以及员工规模区间。
- **名录链接与联系方式**：你会得到名录链接；公开高管姓名、公司电话和邮箱仅在公司页面发布时提供。

**用法**

- 按业务角色筛选，比较制造商或经销商。
- 统计不同公司编号，避免重复计算同一家公司。
- 比较业务相近公司的员工规模区间。

**限制**

- 每个订单对应一个关键词，以及 70 个可选国家站中的一个国家。
- 表单没有公司分类和供应商类型筛选；可在文件中按业务活动和业务角色筛选。
- 不含 Kompass EasyBusiness 付费联系方式访问和代为联络，仅包含公开可见的公司详情。
- 每个订单可选择不超过 100,000 的任意整数条。

## Input parameters

All 21 parameters of the Apify Actor `lentic_clockss/kompass-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | Mode | string | default `"auto"`; one of `auto`, `company_search`, `product_search`, `company`, `company_products`, `product`, `region`, `sector`, `sitemap`, `categories` | Leave on Auto to select the mode from the target field you fill. Select Product search, Company product list, Country sitemap or Directory categories explicitly when you want those modes. |
| `country` | Country subdomain | string | default `"fr"`; one of `ae`, `ar`, `at`, `au`, `az`, `be`, `bg`, `br`, `ca`, `ch`, `cl`, `cn`, `co`, `cz`, `de`, `dk`, `dz`, `ec`, `ee`, `eg`, `es`, `fi`, `fr`, `gb`, `ge` … | Country subdomain for searches, such as au for au.kompass.com. The default and example use fr; www is a country-selection gateway. |
| `query` | Query | string | — | One company or product search keyword, such as machinery. This input has its own maxResults row allowance. |
| `searchQueries` | Search queries | array | — | Several search keywords instead of query. Each keyword has its own maxResults row allowance. |
| `companyUrl` | Company URL | string | — | A Kompass company page URL, or its product-list URL for Company product list mode. This target takes priority over a keyword. |
| `productUrl` | Product URL | string | — | A complete Kompass product-page URL whose path starts with /p/. |
| `detailUrls` | Detail URLs | array | — | Several company, product, region or sector URLs of the same kind; each has its own maxResults allowance. This list replaces individual target URLs, and region or sector mode requires matching /r/ or /a/ list URLs. |
| `regionUrl` | Region URL | string | — | A Kompass region directory URL whose path starts with /r/. This takes priority over a region name. |
| `regionCode` | Region code | string | — | A region code, such as au_vic, when no region URL is supplied. |
| `region` | Region name | string | — | A recognized region name, such as victoria, ile-de-france or new-york. Use a full region URL when the name is not recognized. |
| `sectorUrl` | Sector URL | string | — | A Kompass sector directory URL whose path starts with /a/. This takes priority over a sector name. |
| `sectorId` | Sector ID | string | — | A numeric sector ID entered as text when no sector URL is supplied. |
| `sector` | Sector name | string | — | A recognized sector name, such as agriculture, or a numeric sector ID. Use a full sector URL when the name is not recognized. |
| `tradeRole` | Trade role filter | string | default `""`; one of ``, `producer`, `distributor`, `service`, `supplier`, `importer`, `exporter` | Optional business role filter for region or sector lists (producer, distributor, service, supplier, importer or exporter). |
| `maxResults` | Max results per input | integer | default `70`; 1–1000 | Most company or product rows for each keyword or URL. Default 70; larger numbers are collected in parts of 70. The whole run stops at your maximum total charge. Free Apify plan: up to 200 rows per run and 10 runs of this Actor (limits set by the Actor developer). |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Page setting from 1 to 50, used to limit region, sector and company product-list pages. Search sources handle page depth differently; use maxResults to limit delivered rows. |
| `page` | Start page | integer | default `1`; 1–100 | Search start-page setting, beginning at 1. Not every search source uses this setting. |
| `enrichDetails` | Add company contact details | boolean | default `true` | Read company pages to add available phones, emails, street addresses, websites and executives to the same row. Enabled by default; product rows do not inherit supplier contacts. |
| `includeSponsored` | Include sponsored results | boolean | default `false` | Keep sponsored rows when enabled; they count toward maxResults and are billed like other rows. Disabled by default; RUN_SUMMARY.sponsoredSkipped counts excluded sponsored rows. |
| `workerBaseUrl` | Developer testing | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "mode": "company_search",
  "country": "de",
  "query": "armaturen",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "product_search",
  "country": "de",
  "query": "hydraulic pump",
  "maxResults": 3
}
```

**Example input**

```json
{
  "mode": "company",
  "companyUrl": "https://fr.kompass.com/c/ipo-technologie/fr8380178/",
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `type` | string \| null |  | Row kind: company, product, category or sitemap. |
| `kind` | string \| null |  | Finer row kind reported by the source, when different from type. |
| `url` | string \| null |  | Source page URL of the company or product. |
| `pageUrl` | string \| null |  | URL of the page the row was read from. |
| `source` | string \| null |  | Data source label for the row. |
| `scrapedAt` | string \| null |  | ISO 8601 collection timestamp. |
| `capturedAt` | string \| null |  | ISO 8601 timestamp when the page content was captured. |
| `kompassId` | string \| null |  | Kompass company identifier. |
| `companyId` | string \| null |  | Company identifier on product rows or Europages supplement rows. |
| `productId` | string \| null |  | Product identifier. |
| `categoryId` | string \| null |  | Category identifier on directory catalog rows. |
| `sectorId` | string \| null |  | Numeric Kompass sector code on sector catalog rows. |
| `regionCode` | string \| null |  | Kompass region code on region catalog rows. |
| `epId` | string \| null |  | Europages company identifier when the row comes from the Europages supplement. |
| `slug` | string \| null |  | URL slug of the company or product. |
| `name` | string \| null |  | Company name. |
| `title` | string \| null |  | Product title or page title. |
| `country` | string \| null |  | Country code of the source site or of the company. |
| `supplierCountry` | string \| null |  | Country of the supplier of a product. |
| `sponsored` | boolean \| null |  | True when the row is a sponsored listing. |
| `enriched` | boolean \| null |  | True when company page details were added to a listing row. |
| `leadSource` | string \| null |  | Source category for contact data, such as detail or ep_search. |
| `engine` | string \| null |  | Collection method used for the row. |
| `location` | string \| null |  | Location text shown on the listing card. |
| `legalForm` | string \| null |  | Legal form of the company. |
| `foundingDate` | string \| null |  | Founding date or year. |
| `registrationNumber` | string \| null |  | Company registration number. |
| `taxId` | string \| null |  | Tax identification number. |
| `vatId` | string \| null |  | VAT identification number. |
| `capital` | string \| null |  | Share capital as published. |
| `turnover` | string \| null |  | Published turnover or turnover range. |
| `employees` | string \| null |  | Published employee count or range. |
| `employeesAtSite` | string \| null |  | Published employee count at this site. |
| `banks` | array \| null |  | Banks listed for the company. |
| `exportAreas` | array \| null |  | Export areas or regions. |
| `importAreas` | array \| null |  | Import areas or regions. |
| `exportCountries` | array \| null |  | Countries the company exports to. |
| `importCountries` | array \| null |  | Countries the company imports from. |
| `spokenLanguages` | array \| null |  | Languages spoken by the company. |
| `associations` | array \| null |  | Trade associations the company belongs to. |
| `address` | object \| null |  | Company address. |
| `streetAddress` | string \| null |  | Street line of the address. |
| `postalCode` | string \| null |  | Postal code. |
| `city` | string \| null |  | City or locality. |
| `region` | string \| null |  | Region or state. |
| `addressCountry` | string \| null |  | Country of the address. |
| `geo` | object \| null |  | Coordinates when published. |
| `latitude` | number \| null |  | Latitude in decimal degrees. |
| `longitude` | number \| null |  | Longitude in decimal degrees. |
| `phone` | string \| null |  | Primary phone number as a single convenience string. |
| `phones` | array \| null |  | Structured phone entries: raw text, E.164 form and type such as landline or fax. |
| `fax` | string \| null |  | Primary fax number. |
| `email` | string \| null |  | Primary email address as a single convenience string. |
| `emails` | array \| null |  | All discovered email addresses. |
| `website` | string \| null |  | Primary company website URL. |
| `websites` | array \| null |  | All discovered company website URLs. |
| `socialLinks` | array \| null |  | Social media profile links. |
| `person` | object \| null |  | First listed executive. |
| `executives` | array \| null |  | Published executives with names and roles. |
| `contacts` | array \| null |  | Named contacts when available. |
| `web` | object \| null |  | Company website and social links. |
| `companyTypes` | array \| null |  | Business categories such as Producer or Distributor. |
| `description` | string \| null |  | Public company or product description. |
| `activities` | array \| null |  | Business activities listed for the company. |
| `categories` | array \| null |  | Product or service categories. |
| `keywords` | array \| null |  | Keywords listed for the company. |
| `brands` | array \| null |  | Brands the company carries. |
| `certified` | boolean \| null |  | True when the company lists any certification. |
| `certifications` | array \| null |  | Certifications such as DIN EN ISO 9001, ISO 14001 or ASME U. |
| `classifications` | array \| null |  | Official classification codes as system, code and label. |
| `naceCodes` | array \| null |  | NACE activity codes. |
| `productCount` | integer \| null |  | Number of products listed for the company. |
| `logo` | string \| null |  | Company logo URL. |
| `org` | object \| null |  | Organization reference. |
| `companyName` | string \| null |  | Supplier name on product rows. |
| `companyUrl` | string \| null |  | Related company page URL on product rows. |
| `category` | string \| null |  | Product category. |
| `brand` | string \| null |  | Brand on a product detail page. |
| `ean` | string \| null |  | EAN or GTIN product code. |
| `image` | string \| null |  | Main image URL. |
| `images` | array \| null |  | Image URLs. |
| `mainCharacteristics` | array \| null |  | Main product characteristics. |
| `delivery` | string \| null |  | Delivery information. |
| `leadReveal` | string \| null |  | Contact availability: visible, gated or none. |
| `leadAbsences` | object \| null |  | Sparse map of contact fields that are absent or unverified; empty when all are present. |
| `quality` | object \| null |  | Data quality information such as missing fields. |
| `verified` | boolean \| null |  | True when the source marks the company as verified. |
| `averageResponseTime` | string \| null |  | Average response time published by Europages. |
| `companySizes` | array \| null |  | Company size bands published by Europages. |
| `paymentTerms` | array \| null |  | Payment terms published by Europages. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/kompass-companies.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `title` | Northwind Components Ltd | Sample Industrial Supply |
| `name` | Northwind Components Ltd | Sample Industrial Supply |
| `productId` | 10481234 | 20489901 |
| `url` | https://www.kompass.com/company/10481234 | https://www.kompass.com/company/20489901 |
| `country` | United States | United States |
| `companyName` | Northwind | Northwind |
| `companyId` | 10481234 | 20489901 |
| `image` | https://cdn.example.com/kettle-10481234.jpg | https://cdn.example.com/banneton-20489901.jpg |

Only public company details are included; Europages companies supplement the file when Kompass has too few matches.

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
Use the OpenData MCP server to collect Kompass B2B Company Directory data. Request: Industry or product keyword: packaging; Country: United Kingdom. Return up to 20 rows (one row per entity) as a table with these columns: title, name, productId, url, country, companyName, companyId, image. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Kompass B2B Company Directory (8 columns, one row per entity). Filter by business role to compare manufacturers or distributors. Count distinct company reference numbers to avoid counting a company twice. Compare employee size ranges for companies with similar activities. Use only the values in the file and point out empty columns instead of guessing. Note: Only public company details are included; Europages companies supplement the file when Kompass has too few matches.
```

## n8n, Clay and Make

All three run `lentic_clockss/kompass-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~kompass-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "company_search", "country": "de", "query": "armaturen", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/kompass-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/kompass-scraper",
  "input": {
    "mode": "company_search",
    "country": "de",
    "query": "{{Query}}",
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

### How much does it cost to scrape Kompass?

The Actor charges for a start event and delivered rows. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.003 | $3.00 |
| Starter | $0.005 | $0.003 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.0020 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

Start billing is one event per GB of allocated memory, with a minimum of one event. At the default **512 MB**, the start charge is **$0.005**.

- `maxResults` applies to each keyword or URL. The default is 70; larger requests are collected in parts of 70.
- Free Apify plan users have a developer-set allowance of 10 runs and at most 200 rows per run. These limits do not make the event charges free.
- The whole run stops at your **Maximum cost per run** (`maxTotalChargeUsd` in the API).
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

Example: two keywords returning 5 rows each deliver 10 rows. On the Free plan at 512 MB, one start plus 10 rows costs **$0.005 + 10 × $0.003 = $0.035**. Fewer delivered rows mean fewer row charges.

### Limitations

- Each order covers one keyword and one country from 70 selectable country sites.
- Company classification and supplier type are not form filters; filter by activities and business roles in the file.
- Paid Kompass EasyBusiness contact access and outreach are excluded; only publicly visible company details are included.
- You can request any whole number of rows up to 100,000 per order.

- Accepting 70 country codes does not guarantee complete coverage in every country.
- Public keyword searches (`company_search` and `product_search`) show up to 5 guest result pages (about 100 organic cards per query); `region` and `sector` modes support deep pagination up to 200 pages.
- `maxPages` and `page` are not uniform controls across all search sources. Use `maxResults` to limit rows.
- Region-name lookup covers selected French, US and Australian regions. Other regions need a valid URL or code.
- Contact fields are not guaranteed. Product pages do not supply company phones or emails.
- Social links may include employee profiles, not only the company's profile.
- Inaccessible or changed pages may yield fewer rows or an error. No complete-directory or fixed-duration guarantee is offered.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Kompass companies file?**

Each row describes a public Kompass company or a supplementary Europages company when Kompass returns too few matches. You can compare names, locations, activities, business roles and employee size ranges. Reference numbers help identify repeated companies, and links open their directory pages. Only publicly visible details are included.

**How do I order Kompass companies for a country and industry?**

Enter the keyword under Industry or product keyword, for example industrial packaging, machine components or chemical materials, and pick the country, such as Germany, France or Spain, from the Country list. Company types and activities come as columns, so you can keep manufacturers or distributors afterwards.

**Does the Kompass file include executive emails or paid contacts?**

No. Paid Kompass subscriber contact access is not included; executive names and company phone numbers or emails appear only where the public page shows them, and no outreach is sent for you. The file holds the public company listings across the countries Kompass covers; when Kompass shows too few companies for a search, the file is topped up with company rows from Europages. You choose any whole number of rows up to 100,000 per order.

**Can I get a list of German packaging manufacturers from Kompass?**

Yes. Search industrial packaging with Germany as the country, then filter for companies listed as manufacturers. Compare company names and activities, and use the company reference numbers to avoid counting the same business twice. Follow each directory link to research the companies that fit.

**When is a Kompass company list delivered?**

The directory listings are collected after you order, for the country and keyword you entered. Most orders arrive within 24–48 hours of payment, and delivery happens within 72 hours at the latest; you download the file from your order page. If Kompass shows fewer matching companies than you paid for, the missing rows are credited to your account balance automatically.

**Is it legal to scrape Kompass?**

This Actor collects publicly accessible data. You are responsible for complying with the site's terms and applicable data protection laws. Processing personal data requires a lawful basis; public visibility alone does not establish one.

**Why did my run end as ABORTED?**

A run no longer pauses as ABORTED when the timeout is too short; it ends SUCCEEDED with partial results and a nextCursor , as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor; a plain abort stops the run without guaranteed delivery.

**How many results can I get?**

maxResults accepts up to 1,000 per input, subject to available pages, your spending limit and plan allowance. The default is 70; the example uses 3. A single detail URL usually produces one row.

**Why are some fields empty?**

Company listing cards lack many detail fields. Keep enrichDetails: true for richer company rows. Product rows do not copy supplier contacts. Read leadAbsences to distinguish missing, restricted and unchecked information.

**Why do `leadAbsences` reasons look different from earlier runs?**

Since 13 November 2026, leadAbsences uses English prefixes ( Not on source , gated , partial , not_verified , not_on_list_page ). quality.missingFields marks not_present only for verified Not on source fields, and website excludes social share or Kompass platform links.

**Is this an official Kompass tool?**

No. It is an independent Actor, not affiliated with Kompass. It does not sign in to paid products, purchase lead lists or submit contact forms.

**Why choose a country rather than www.kompass.com?**

www.kompass.com is a country-selection gateway. Choose a country subdomain for searches; direct URLs identify the page to read.

## Related b2b & suppliers sources

- [Europages Companies | European Suppliers & Categories](europages-com.md)
- [Faire Wholesale Products | Brands, Wholesale Prices & MOQs](faire-com.md)
- [Global Sources Supplier Products | Company & Country](globalsources-com.md)
- [IndiaMART Supplier Listings | Prices, Companies & Cities](indiamart-com.md)
- [iPROS | Japan B2B products and companies](ipros-com.md)
- [MonotaRO Catalog Products | Yen Prices, Brands & Specs](monotaro-com.md)
- [Thomasnet US Supplier Profiles | Sales, Staff & Headings](thomasnet-com.md)
- [Xometry Capability Pages | Processes, Materials & Cases](xometry-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
