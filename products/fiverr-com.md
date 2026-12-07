# Fiverr Gigs & Service Pricing

**Fiverr 服务报价与卖家等级表**

Jobs & talent / 招聘 · Source: fiverr.com · Full web page: [https://kaneliu120.github.io/datasets/fiverr-com/](https://kaneliu120.github.io/datasets/fiverr-com/)

Public Fiverr search and category listings turned into a CSV file, one gig per row with its seller level, starting price, currency, rating and link.

| | |
|---|---|
| Coverage | Public Fiverr gigs, pricing packages, ratings, category listings, gig reviews and seller profiles, one row per entity. |
| Collection modes | Search, Categories and listing paths, Gig details, Sitemap inventory |
| Row contract | 1 row = 1 entity. Each row is one Fiverr gig, a service offered by a seller, with starting prices to compare. |
| Output fields | 98 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/fiverr-gigs) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/fiverr-gigs?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/fiverr-gigs) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/fiverr-gigs.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/fiverr-com/openapi.json) |
| Apify Store | [Apify Actor fiverr-programming-tech-gigs-scraper](https://apify.com/lentic_clockss/fiverr-programming-tech-gigs-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/fiverr-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Jobs and Talent Data team)](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/fiverr-gigs-reviews-and-sellers) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-fiverr-com.opendata.best/s/fiverr-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source fiverr-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/fiverr-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/fiverr-gigs.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/fiverr-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/fiverr-com/](https://kaneliu120.github.io/datasets/fiverr-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/fiverr-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/fiverr-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per gig, a service offer read from public Fiverr search and category pages.

You can read gig titles, see their categories and follow links to the listed services. You can compare sellers’ public names and accounts, levels and countries, and see whether they are Pro sellers. You can compare starting prices and currencies alongside star ratings and review counts.

### What the file contains

- **Services and categories.** You can read gig titles, see their categories and follow links to the listed services.
- **Sellers and experience.** You can compare sellers’ public names and accounts, levels and countries, and see whether they are Pro sellers.
- **Prices and reviews.** You can compare starting prices and currencies alongside star ratings and review counts.

### What does Fiverr Scraper do?

Fiverr Scraper collects public marketplace data from `fiverr.com`. Use it to compare services, research categories or build a list of gig URLs. A listing row contains card-level information; a gig-detail row can also contain descriptions and packages.

- **Search:** `searchQuery` returns gigs matching one keyword or phrase.
- **Categories and listing paths:** `categories` and `subcategories` select areas such as `graphics-design`, `online-marketing`, `programming-tech`, `writing-translation`, `video-animation`, `music-audio`, `business`, `lifestyle`, `data` and `photography`.
- **Gig details:** `gigPaths` selects individual gigs.
- **Sitemap inventory:** `sitemap` returns URLs, not full page details.
- **Optional rows:** `includeReviews` adds review rows for gig details; `sellerLimit` enables seller profiles after search or category collection. Both are off by default. Each additional row is billed at the same price as a gig row and uses the remaining row allowance.

### What data can you extract from Fiverr?

Every row has `id`, `rowType`, `record_type`, `source_url` and `crawled_at`. Available fields depend on the selected collection type and what Fiverr shows.

#### Gig rows: `rowType=gig`

| Field | Description | Example |
| --- | --- | --- |
| `record_type` | Listing card or full gig detail | `gig_listing` |
| `title` | Gig title | `I will design a minimalist logo` |
| `gig_id` | Fiverr gig identifier | `123456789` |
| `seller_username` | Seller handle | `example_seller` |
| `seller_level` | Seller level shown by Fiverr | `level_two_seller` |
| `price` | Listed price or first detail-package price | `50` |
| `currency` | Currency when supplied | `USD` |
| `delivery_days` | Listed delivery time | `3` |
| `rating` | Gig rating, not the seller's overall rating | `4.9` |
| `reviews_count` | Gig review count | `120` |
| `seller_rating` | Seller's overall rating, separately | `4.8` |
| `listing_path` | Category and listing context | `graphics-design/logo-design` |
| `sourceSearchQuery` | Search phrase for search rows | `logo design` |
| `searchRank` | Position in collected search results | `1` |
| `description_html` | Description on detail rows | `<p>Logo design service</p>` |
| `packages` | Package options on detail rows | `[]` |

#### Seller rows: `rowType=seller`

These have `record_type=seller_profile` and share the gig rows' seller identifiers, rating and source-link fields.

| Field | Description | Example |
| --- | --- | --- |
| `seller_display_name` | Public display name | `Jane Doe` |
| `seller_country` | Country shown on the profile | `United Kingdom` |
| `skills` | Listed skills | `["Logo design"]` |
| `description` | Public profile biography | `Brand identity designer` |
| `hourly_rate_cents` | Hourly rate in cents, when present | `5000` |

#### Review rows: `rowType=review`

These have `record_type=review`; `gig_id` links each review to its gig.

| Field | Description | Example |
| --- | --- | --- |
| `comment` | Review text | `Clear communication and delivery.` |
| `value` | Review score | `5` |
| `reviewer_country` | Reviewer's displayed country | `Canada` |
| `created_at` | Source review date or timestamp | `2026-10-01` |
| `seller_response` | Seller response when present | `null` |

#### Inventory rows: `rowType=inventory`

The `record_type` is `sitemap_gig`, `sitemap_seller`, `sitemap_category`, `sitemap_tag` or `sitemap_logomaker`. Titles are `null` because these rows describe URLs.

| Field | Description | Example |
| --- | --- | --- |
| `source_url` | Canonical URL | `https://www.fiverr.com/example_seller/example-gig` |
| `gig_path` | Path on gig inventory rows | `example_seller/example-gig` |
| `inventory_source` | Sitemap group | `sitemap_gigs` |
| `lastmod` | Published modification timestamp, or empty string | `2026-10-01` |

### How to scrape Fiverr

1. Open Fiverr Scraper in Apify Console.
2. Fill one target field, such as `searchQuery`; clear the example keyword when selecting another collection type.
3. Set `maxItems` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download your rows.

Empty input starts an example `logo design` search limited to 3 rows — a normal billable run, not a free preview. Filling a target field selects the collection type automatically.

#### Search

Enter one phrase in `searchQuery`. Search is site-wide and category fields do not filter it; use `maxPages` and `startPage` for pagination within the row allowance.

#### Categories and listing paths

Enter top-level slugs in `categories`, or specific paths in `subcategories`. Display names such as `Graphics & Design` work; `digital-marketing` maps to `online-marketing`. Leaf names such as `website-development` resolve to listing paths. A category can expand into many paths; pick specific paths and set a cost limit for small runs. With both fields supplied, categories filter the selected paths.

#### Gig details

Paste Fiverr gig URLs or `seller/gig-slug` paths into `gigPaths` and enable `includeReviews` for separate review rows. Reviews use the same allowance as gigs, so a limit of 1 leaves no room for reviews.

#### Sitemap inventory

Choose `gigs`, `users`, `categories`, `tags`, `logomaker` or `all` in `sitemap` with a small `inventoryLimit`; this returns URL inventory without fetching each page's details.

When different target types are filled together, priority is `sitemap`, `gigPaths`, `searchQuery`, then category/listing selection; use one target type to avoid ambiguity.

### What you can do with it

- Sort by starting price to compare services in the same category.
- Filter by seller level to compare offers from sellers at a similar level.
- Compare ratings alongside review counts before choosing gigs to review.

### Why use this Fiverr scraper?

- **Pay per delivered row:** unsuccessful page attempts are not result rows.
- **Keep delivered data:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Separate ratings:** gig ratings and seller ratings are distinct fields.
- **No invented contacts:** unavailable values stay empty, with contact-field explanations in `leadAbsences`.
- **Several inputs per run:** provide multiple gig paths or listing paths; `searchQuery` remains one phrase.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一项卖家在 Fiverr 上提供的服务，附起步价，方便比较。填写“搜索关键词”，或选择“类目路径”或“一级类目”，查找所需服务。

你会得到一份 Fiverr 服务文件，每条对应卖家提供的一项服务，内容来自 Fiverr 公开的搜索结果页面和类目页面。

你可以阅读每项服务的标题，查看服务所属类目，并通过链接前往所列的服务页面。你可以比较卖家公开的名称和账户信息、卖家等级和所在国家，也可以查看卖家是否为 Pro 卖家。你还可以在比较服务起步价及其币种的同时，参考星级评分和评价数量。

- **服务与类目**：你可以阅读服务标题、查看所属类目，并通过链接查看所列服务。
- **卖家与经验**：你可以比较卖家公开的名称和账户、等级及国家，并查看是否为 Pro 卖家。
- **价格与评价**：你可以结合星级评分和评价数量，比较起步价及其币种。

**用法**

- 按起步价排序，比较同一类目的服务。
- 按卖家等级筛选，比较相近等级卖家的报价。
- 结合评价数量比较评分，再选择要进一步查看的服务。

**限制**

- “类目路径”只填 fiverr.com/categories/ 后的部分，不填完整网址；填写“搜索关键词”会覆盖两种类目选择。
- 不包含卖家简介、时薪、技能和邮箱。
- 不包含交易记录、私下订单、聊天和定制报价。
- Fiverr 每个列表页约显示 48 项服务；可要 1 至 100,000 条，大类目可按子类目或搜索词拆分。

## Input parameters

All 18 parameters of the Apify Actor `lentic_clockss/fiverr-programming-tech-gigs-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchQuery` | Site-wide search keyword | string | — | Free-text query for the Fiverr search box (site-wide), for example logo design. Fill this, or gig links, or categories / listing paths. If several are filled, sitemap wins, then gig links, then this query, then categories. |
| `gigPaths` | Gig links or paths (optional) | array | — | Gig pages for descriptions, packages, ratings and seller information. Use https://www.fiverr.com/ / or / ; enable includeReviews for separate review rows. |
| `categories` | Top-level categories (optional) | array | — | Fiverr top-level categories, for example graphics-design, online-marketing, programming-tech, writing-translation, video-animation, music-audio, business, lifestyle, data, photography, finance. Names as shown on Fiverr (Graphics & Design) also work. Used only when the search keyword and gig links are empty. |
| `subcategories` | Listing paths (optional) | array | — | Listing paths such as graphics-design/logo-design or programming-tech/website-development. A bare leaf such as website-development is matched to the catalog. Used only when the search keyword and gig links are empty. |
| `maxItems` | Max results per query, path, or URL | integer | 0–5000 | Most rows for each search query, listing path, or gig URL/path. Default 70 when left empty (also accepted as maxResults or limit); larger numbers are collected in parts of 70. Gigs, optional reviews, sellers, and inventory rows count together. The whole run stops at your maximum total charge. Set 0 for the legacy paid-plan safety cap of 5,000. Free Apify plan: up to 200 rows per run and 10 runs of this Actor. |
| `includeReviews` | Include review rows | boolean | default `false` | When enabled for gig detail inputs, reviews are emitted as separate billed rows. All gig, review, seller, and inventory rows share maxItems. |
| `sellerLimit` | Seller profiles (optional) | integer | default `0`; 0–200 | Maximum unique seller profiles to collect after search or category gigs. Each seller is a billed row using the remaining row allowance; 0 disables profile collection. |
| `sellerFailureLimit` | Seller failure limit | integer | default `5`; 1–50 | Stop seller profile collection after this many failed profiles. Default 5. |
| `phase2BudgetSeconds` | Seller collection time limit (seconds) | integer | default `240`; 30–900 | Maximum time for optional seller profile collection, in seconds. Default 240. |
| `sitemap` | Sitemap inventory mode (optional) | string | — | Collect URL inventory from Fiverr sitemaps. Choose categories, gigs, users, tags, logomaker or all; rows contain URLs and any published modification dates, not full page details. |
| `inventoryLimit` | Inventory row cap (optional) | integer | default `0`; 0–5000 | Additional cap on sitemap inventory rows. A value of 0 adds no separate cap; maxItems and the run cost limit still apply. |
| `sitemapSinceTs` | Sitemap incremental since timestamp (optional) | string | default `""` | Optional ISO-8601 date/datetime cutoff. When set with sitemap mode, only sitemap entries whose is after this timestamp are emitted (incremental inventory refresh). Entries with no lastmod are kept. Example: 2026-10-01 or 2026-10-01T00:00:00Z. |
| `sitemapShardState` | Previous sitemap state (optional) | object | default `{}` | Reuse RUN_SUMMARY.diagnostics.sitemapShardState from a previous inventory run to skip unchanged sitemap files. Keep its URL keys and etag/lastModified values unchanged. |
| `maxPages` | Pages per listing/search (optional) | integer | default `1`; 1–20 | Maximum pages to read for each search or listing, starting at startPage. Default 1; collection stops earlier when results or the row allowance run out. |
| `startPage` | Start page (optional) | integer | default `1`; 1–20 | First ?page=N to fetch when paginating (resume from a later page). Default 1. |
| `workerBaseUrl` | Developer test setting | string | default `""` | Leave empty. Used only by the developer for testing. |
| `mintCanary` | Developer test check | boolean | default `false` | Leave disabled. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "searchQuery": "logo design",
  "maxItems": 3
}
```

**Example input**

```json
{
  "categories": [
    "graphics-design"
  ],
  "maxItems": 3
}
```

**Example input**

```json
{
  "subcategories": [
    "graphics-design/logo-design"
  ],
  "maxItems": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string \| null |  |  |
| `rowType` | string |  |  |
| `record_type` | string |  |  |
| `gig_id` | string \| null |  |  |
| `uuid` | string \| null |  |  |
| `title` | string \| null |  | Gig title / seller one-liner. Null on sitemap inventory rows (sitemaps publish URLs only; see gig_path, seller_username, tag_slug, logomaker_path). |
| `seller_username` | string \| null |  |  |
| `seller_display_name` | string \| null |  |  |
| `seller_id` | string \| null |  |  |
| `seller_level` | string \| null |  |  |
| `seller_country` | string \| null |  |  |
| `seller_online` | boolean \| null |  |  |
| `price` | number \| integer \| null |  |  |
| `currency` | string \| null |  |  |
| `delivery_days` | number \| integer \| null |  |  |
| `gig_type` | string \| null |  |  |
| `rating` | number \| integer \| null |  | Gig-level rating on gig rows (seller rows: the seller's own rating). |
| `reviews_count` | number \| integer \| null |  | Gig-level review count on gig rows (seller rows: the seller's own count). |
| `seller_rating` | number \| integer \| null |  | Seller's overall rating across all gigs (gig rows). |
| `seller_reviews_count` | number \| integer \| null |  | Seller's overall review count across all gigs (gig rows). |
| `is_pro` | boolean \| null |  |  |
| `is_fiverr_choice` | boolean \| null |  |  |
| `num_of_packages` | number \| integer \| null |  |  |
| `subcategory` | string \| null |  |  |
| `category` | string \| null |  |  |
| `listing_path` | string \| null |  |  |
| `country_code` | string \| null |  |  |
| `one_liner` | string \| null |  |  |
| `description` | string \| null |  |  |
| `is_verified` | boolean \| null |  |  |
| `is_highly_responsive` | boolean \| null |  |  |
| `hourly_rate_cents` | integer \| number \| null |  |  |
| `skills` | array \| null |  |  |
| `languages` | array \| null |  |  |
| `certifications` | array \| null |  |  |
| `education` | array |  |  |
| `approved_gigs_count` | number \| integer \| null |  |  |
| `portfolio_count` | number \| integer \| null |  |  |
| `member_since` | string \| null |  | Seller join time, ISO-8601 UTC (e.g. 2018-05-08T01:19:56Z). |
| `response_time_hours` | number \| integer \| null |  |  |
| `phones` | array \| null | Phones | Phone entries with value and type. This Actor leaves the array empty; leadAbsences explains unavailable contact fields. |
| `emails` | array \| null | Emails | Email entries with value and type. This Actor leaves the array empty; leadAbsences explains unavailable contact fields. |
| `address` | object \| null | Address | Country-level seller address when present on seller profiles or gig details. Street, unit, postalCode and full remain empty. |
| `geo` | object \| null | Geo | Latitude and longitude fields. This Actor leaves them empty rather than estimating coordinates. |
| `person` | object \| null | Person | Public seller name and role on profile, detail, listing and seller inventory rows when present. |
| `org` | object \| null | Organization | Seller identity {name=seller_username, id=seller_id}. |
| `web` | object \| null | Web | External website and social links. This Actor leaves these empty; external links from seller profiles are not confirmed. |
| `leadSource` | string \| null | Lead source | search (gig card) or entity (seller profile). |
| `leadReveal` | string \| null | Lead reveal | visible (seller identity) or absent (no reveal control). |
| `leadAbsences` | object \| null | Lead absences | Reasons why contact fields are empty. Each value is an English code with a note, such as not_verified (no street address on Fiverr gig cards). |
| `sourceSearchQuery` | string \| null |  |  |
| `searchRank` | integer \| null |  |  |
| `source_url` | string |  |  |
| `source` | string |  |  |
| `platform` | string |  |  |
| `attribution_url` | string |  |  |
| `crawled_at` | string |  |  |
| `gig_path` | string \| null |  |  |
| `gig_status` | string \| null |  |  |
| `encrypted_gig_id` | string \| null |  |  |
| `description_html` | string \| null |  |  |
| `is_on_vacation` | boolean \| null |  |  |
| `reviews_total_count` | integer \| null |  |  |
| `reviews_has_next` | boolean \| null |  |  |
| `reviews` | array \| null |  |  |
| `gig_url` | string \| null |  |  |
| `username` | string \| null |  |  |
| `comment` | string \| null |  |  |
| `value` | number \| integer \| null |  |  |
| `reviewer_country_code` | string \| null |  |  |
| `reviewer_country` | string \| null |  |  |
| `created_at` | — |  |  |
| `order_duration_in_days` | number \| integer \| null |  |  |
| `repeat_buyer` | boolean \| null |  |  |
| `is_business` | boolean \| null |  |  |
| `seller_response` | — |  |  |
| `packages` | array \| null |  |  |
| `recurring_options` | array \| null |  |  |
| `star_summary` | object \| null |  |  |
| `reviews_breakdown` | array \| null |  |  |
| `faq_count` | integer \| null |  |  |
| `gallery_count` | integer \| null |  |  |
| `tags` | array \| null |  |  |
| `portfolio_projects_count` | integer \| null |  |  |
| `portfolio_projects` | array \| null |  |  |
| `orders_in_queue` | integer \| null |  |  |
| `category_slug` | string \| null |  |  |
| `subcategory_slug` | string \| null |  |  |
| `completed_orders_count` | integer \| null |  |  |
| `inventory_source` | string \| null |  |  |
| `market_country` | string \| null |  |  |
| `market_locale` | string \| null |  |  |
| `market_currency` | string \| null |  |  |
| `tag_slug` | string \| null |  |  |
| `logomaker_path` | string \| null |  |  |
| `source_html_bytes` | integer \| null |  |  |
| `lastmod` | string \| null | Sitemap lastmod | Sitemap timestamp carried through on inventory rows (empty string when the sitemap shard does not publish lastmod). |
| `raw` | object |  |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/fiverr-gigs.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `gig_id` | 123456789 | 987654321 |
| `title` | I will design a modern logo | I will build a Shopify app |
| `seller_username` | pixelstudio | appforge |
| `seller_level` | level_two_seller | top_rated_seller |
| `price` | 25 | 150 |
| `currency` | USD | USD |
| `rating` | 4.9 | 5.0 |
| `reviews_count` | 1204 | 86 |
| `category` | graphics-design | programming-tech |
| `source_url` | https://www.fiverr.com/pixelstudio/design-a-modern-logo | https://www.fiverr.com/appforge/build-a-shopify-app |

The file covers public service offers and starting prices, not private orders or seller email addresses.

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
Use the OpenData MCP server to collect Fiverr Gigs & Service Pricing data. Request: Search keyword: logo design. Return up to 20 rows (one row per entity) as a table with these columns: gig_id, title, seller_username, seller_level, price, currency, rating, reviews_count, category, source_url. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Fiverr Gigs & Service Pricing (10 columns, one row per entity). Sort by starting price to compare services in the same category. Filter by seller level to compare offers from sellers at a similar level. Compare ratings alongside review counts before choosing gigs to review. Use only the values in the file and point out empty columns instead of guessing. Note: The file covers public service offers and starting prices, not private orders or seller email addresses.
```

## n8n, Clay and Make

All three run `lentic_clockss/fiverr-programming-tech-gigs-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~fiverr-programming-tech-gigs-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchQuery": "logo design", "maxItems": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/fiverr-programming-tech-gigs-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/fiverr-programming-tech-gigs-scraper",
  "input": {
    "searchQuery": "{{Site-wide search keyword}}",
    "maxItems": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.002 per delivered row (Free plan) plus a $0.005 start event per GB of memory.
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Fiverr?

Pricing is pay-per-event. The start event costs $0.005 per GB of allocated memory, with at least one event. At the default 512 MB, the start charge is $0.005. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.002 | $2.00 |
| Starter | $0.005 | $0.0018 | $1.80 |
| Scale | $0.005 | $0.0016 | $1.60 |
| Business | $0.005 | $0.0014 | $1.40 |
| Platinum | $0.005 | $0.0014 | $1.40 |
| Diamond | $0.005 | $0.0014 | $1.40 |

- `maxItems` applies to each input, defaults to 70, and larger requests are collected in parts of 70 — a ceiling, not a promise of that many rows.
- Gig, review, seller and inventory rows all count toward the allowance at the same price.
- Free Apify plan users have a developer-set limit of 200 rows per run and 10 runs of this Actor. Paid plans remove the 10-run limit.
- The whole run is bounded by **Maximum cost per run** (`maxTotalChargeUsd` in the API run options, not the input).
- `maxItems=0` uses the legacy 5,000-row safety cap, not unlimited collection; in detail/inventory collection a positive `inventoryLimit` can supply that cap instead.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **2,499 rows** at `$0.002` per row across Free-plan runs capped at 200 rows per run).

Example: one search delivering 3 rows at 512 MB costs $0.005 + 3 × $0.002 = **$0.011** on the Free plan. Optional rows replace part of the allowance, not free extras.

### Limitations

- Category paths must be the part after fiverr.com/categories/, not a full web address; a filled Search keyword overrides both category choices.
- Seller biographies, hourly rates, skills and emails are not included.
- Transaction histories, private orders, chats and custom offers are excluded.
- Fiverr shows about 48 gigs per listing page; you can request 1 to 100,000 rows and split large categories by subcategory or search term.

- Category paths and public pages can change. Complete marketplace coverage is not guaranteed.
- No country or language selector is provided; search words are not automatically translated.
- Reviews are limited to those returned with gig details, not a complete review-history export.
- Sitemap rows identify URLs, not availability, current prices or full profiles. Incremental inventory keeps entries with no modification date.
- Seller collection can stop at its time or failure limit. A fresh collection with no valid rows is reported as a failure, not a successful empty dataset.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Fiverr gigs file?**

Each row describes one gig, with its title, category and link. You can compare sellers by public account details, level, country and Pro status. Starting prices include their currency, and ratings and review counts help you compare feedback. Seller biographies, hourly rates and skills cannot be requested through this order form.

**How do I choose which Fiverr gigs go into my order?**

Type a search keyword such as logo design or shopify developer into Search keyword, or give a path such as graphics-design/creative-logo-design under Category paths. Category paths take only the part after fiverr.com/categories/, not a full web address. Without a keyword you can instead tick whole Top-level categories such as Graphics & design; when a keyword is filled in, the category choices are not used. Then choose a whole-number maximum of rows for the file.

**How many Fiverr gigs can one order cover, and what is not included?**

Fiverr shows about 48 gigs per listing page, and an order can ask for 1 to 100,000 rows; for a large category, split the order by subcategory or search term. Only public gig data and starting prices are included, not transaction histories, private orders, chats or custom offers. Seller email addresses are not collected; sellers appear by public username, display name, seller ID, level and country.

**How can I compare logo design starting prices on Fiverr?**

Order the search logo design or the path graphics-design/creative-logo-design with a row maximum such as 200. Sort the file by price and group it by seller level to see how starting prices change between new sellers and top rated sellers, and use ratings and review counts to weigh them. The same works for developer gigs such as shopify developer.

**How long until I receive my Fiverr gigs file?**

Most orders arrive within 24–48 hours of payment and at the latest within 72 hours. The gigs are read from Fiverr after you order, so starting prices and ratings are the ones shown at that time. If the search lists fewer gigs than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. The CSV is downloaded from your order page.

**Is it legal to scrape Fiverr?**

This Actor collects public data. You are responsible for Fiverr's terms and applicable data-protection law; processing personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxItems per input, up to 5,000. Available results, pagination, optional rows, the 200-row free-plan cap and your cost limit can reduce delivery.

**Why are some fields empty?**

Listing cards expose less than detail pages; seller-only fields need a seller row. Inventory titles are intentionally empty, and missing gig ratings are not replaced with seller ratings.

**Why do `leadAbsences` reasons look different from earlier runs?**

From 13 November 2026 each reason is an English code with a note; earlier runs returned "\u672c\u7ad9\u65e0" or "\u672a\u9a8c\u8bc1" with a note in "\uff08" parentheses. record_type web reason now gig_listing not_verified (no website link on Fiverr gig cards) gig_detail , review not_verified (website links are not read from Fiverr gig pages) seller_profile not_verified (no website link seen in Fiverr seller page data) sitemap_* not_on_index_page (a sitemap entry holds only the page URL) Gig cards with a seller name now fill person and have no person reason; no other reason was removed.

**Is this limited to Programming & Tech?**

No. The Actor's identifier retains that name, but search and category selection cover other Fiverr categories too.

**Why did I receive no seller rows?**

sellerLimit defaults to 0. Raising it permits profiles after search/category gigs while row allowance remains; if gigs fill the allowance, no seller profiles are collected.

## Related jobs & talent sources

- [Bayt Job Postings | Company, City & Salary Text](bayt-com.md)
- [Freelancer.com Projects & Bid Activity](freelancer-com.md)
- [Glassdoor jobs | US UK DE IN](glassdoor-com.md)
- [Indeed Jobs & Salary Research | 60+ Country Sites](indeed-com.md)
- [LinkedIn Jobs & Hiring Signals | 45+ Markets](linkedin-com.md)
- [SEEK Job Listings | Salary Labels, Companies & Dates](seek-com.md)
- [Upwork Jobs & Freelance Demand](upwork-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
