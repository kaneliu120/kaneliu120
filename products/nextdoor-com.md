# Nextdoor Local Businesses | Phones, Addresses & Categories

**Nextdoor 本地商家｜电话、地址与分类**

Social media & ads / 社媒与广告 · Source: nextdoor.com · Full web page: [https://kaneliu120.github.io/datasets/nextdoor-com/](https://kaneliu120.github.io/datasets/nextdoor-com/)

A spreadsheet of local businesses listed on Nextdoor for one city and category, such as plumbers in Oakland, with the contacts each business publishes.

| | |
|---|---|
| Coverage | Public Nextdoor local businesses, neighborhood directories, categories, contact details and recommendations across 5 markets, one row per entity. |
| Markets (5) | United States, United Kingdom, Canada, Australia (not available), France (limited coverage) |
| Row contract | 1 row = 1 entity. Each row is one local business on Nextdoor for the Business category, Nextdoor city code and Country you enter, such as plumber in oakland--ca. |
| Output fields | 81 documented; free sample has 40 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/nextdoor-businesses) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/nextdoor-businesses?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/nextdoor-businesses) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/nextdoor-businesses.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/nextdoor-com/openapi.json) |
| Apify Store | [Apify Actor nextdoor-scraper](https://apify.com/lentic_clockss/nextdoor-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/nextdoor-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Media and Community Data team)](https://rapidapi.com/opendata-best-media-and-community-data/api/nextdoor-neighborhoods-and-businesses-data) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source nextdoor-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/nextdoor-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/nextdoor-businesses.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/nextdoor-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/nextdoor-com/](https://kaneliu120.github.io/datasets/nextdoor-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/nextdoor-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/nextdoor-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per business, read from public Nextdoor business pages and topic directories.

You can compare names and business categories, with descriptions and license numbers if published; these can be empty. You get public addresses, phones and emails, with hidden street addresses left empty. You get owner names, websites and social links when the site shows it, but these can be empty in your file. You can compare recommendation counts, see whether a business has claimed its page and follow links, with notes explaining missing contacts.

Coverage is public business pages and directories in the United States, United Kingdom and Canada.

### What the file contains

- **Businesses and services.** You can compare names and business categories, with descriptions and license numbers if published; these can be empty.
- **Locations and public contacts.** You get public addresses, phones and emails, with hidden street addresses left empty.
- **Websites and owners.** You get owner names, websites and social links when the site shows it, but these can be empty in your file.
- **Recommendations and links.** You can compare recommendation counts, see whether a business has claimed its page and follow links, with notes explaining missing contacts.

### What does Nextdoor Scraper do?

Nextdoor Scraper collects public business profiles and directories for local research, catalogs and coverage comparisons. It does not log in, read private feeds, or send messages; it is unofficial and not affiliated with Nextdoor.

- **Business discovery:** `topics` or its alias `business-search` finds categories; `neighborhood` finds linked businesses.
- **Profiles:** `pages` reads a business slug; `detailUrls` accepts several public URLs.
- **Location discovery:** `city` explores a city; `find-neighborhood` lists cities in a state or region.
- **Catalogs:** `taxonomy` lists topics; `cities` the US catalog; `free-finds` limited classified identifiers.
- **Organization contacts:** `about` reads Nextdoor's public organization contact pages, not local merchant leads.

`enrichDetails` is on by default, adding business details to discovery results.

### What data can you extract from Nextdoor?

Fields vary by row type.

#### Common fields

| Field | Description | Example |
| --- | --- | --- |
| `id` | Business, topic, classified, or other row identifier | `business_123` |
| `kind` | Row type | `pages` |
| `name` | Source display name, when supplied | `Example Business` |
| `url` | Source page URL | `https://nextdoor.com/pages/example-business/` |
| `market` | Selected market | `us` |
| `scrapedAt` | Collection time in UTC | `2026-10-24T00:00:00+00:00` |

#### Business profiles: `pages`

| Field | Description | Example |
| --- | --- | --- |
| `phones` | Published phone entries | `[{"value":"+1 555 0100","type":"phone"}]` |
| `emails` | Published email entries | `[{"value":"name@example.com","type":"email"}]` |
| `web.website` | Published website | `https://example.com` |
| `address` | Street and locality, subject to privacy flags | `{"locality":"Oakland","country":"US"}` |
| `licenseId` | License identifier, when supplied | `EXAMPLE-123` |
| `openingHours` | Weekly operating hours | `[{"dayOfWeek":"Monday","opens":"09:00","closes":"17:00"}]` |
| `claimed` | Claim indicator: true, false, or unknown | `null` |
| `hasContact` | Contact presence indicator, not proof of ownership | `true` |
| `hideAddress` | Whether precise location must be withheld | `true` |
| `leadAbsences` | Reasons fields are missing, as English codes (see FAQ) | `{}` |

#### Directory cards: `directory`

| Field | Description | Example |
| --- | --- | --- |
| `topic` | Requested category | `plumber` |
| `phones` | Phone shown on the directory card | `[]` |

#### Linked business cards: `pages-card`

| Field | Description | Example |
| --- | --- | --- |
| `slug` | Public business page slug; name may be absent | `example-business` |

#### Neighborhood rows: `neighborhood`

| Field | Description | Example |
| --- | --- | --- |
| `slug` | Neighborhood identifier | `rockridge--oakland--ca` |
| `city` | City associated with the neighborhood, when supplied | `oakland--ca` |

#### City rows: `city`

| Field | Description | Example |
| --- | --- | --- |
| `state` | State or region | `CA` |
| `neighborhoodCount` | Neighborhood count, when supplied | `12` |

#### Topic rows: `topic`

| Field | Description | Example |
| --- | --- | --- |
| `topicIds` | Topic identifiers | `[123]` |
| `namePlural` | Plural topic label, when supplied | `Plumbers` |
| `parentId` | Parent topic identifier | `10` |

#### Free-finds rows: `classified`

| Field | Description | Example |
| --- | --- | --- |
| `legacyClassifiedId` | Classified identifier | `123456` |
| `isSold` | Source sold flag | `false` |
| `neighborhood` | Origin neighborhood reference | `{"id":"123","city":"Oakland","state":"CA"}` |

#### Organization contacts: `about`

| Field | Description | Example |
| --- | --- | --- |
| `emails` | Published organization contacts, not merchant contacts | `[{"value":"name@example.com","type":"email"}]` |

### How to scrape Nextdoor

1. Open Nextdoor Scraper in Apify Console.
2. Select `auto` for `searchType`, then fill a target such as `query` and a `city`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Open the dataset and download the rows.

Empty `{}` starts the Oakland (`oakland--ca`) example with at most 3 rows and enrichment on. With `auto`, a target field selects the mode; chosen catalog modes need no target.

- **Category directory** (`topics`/`business-search`): fill `query` with a category such as `plumber` and `city` with a slug; without `query` it lists the city's topic index.
- **Neighborhood** (`neighborhood`): fill `neighborhood`, or pass a `city` to use its first neighborhood.
- **Business profiles** (`pages`): use `pageSlug` or paste public `/pages/` URLs into `detailUrls`.
- **City discovery** (`city`): fill `city`. With `enrichDetails: false`, get neighborhood identity rows; with the default `true`, the Actor looks for linked profiles and falls back to neighborhood rows.
- **State or region** (`find-neighborhood`): fill `state`, such as `wa` or `england`, with the matching market.
- **Topic catalog** (`taxonomy`): list topic names and identifiers.
- **City catalog** (`cities`): the US city catalog.
- **Free classifieds** (`free-finds`): public free-finds identifiers and sold flags.
- **Organization contacts** (`about`): Nextdoor's public organization contacts.

### What you can do with it

- Filter for rows with a public phone or email to make a contact list.
- Sort by recommendation count to compare community feedback.
- Count businesses by category to compare the services in your file.

### Why use this Nextdoor scraper?

- **Pay per delivered row.** No row fee for a page that produces no dataset row.
- **Usable partial results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **No account setup on Nextdoor.** You do not need to set up proxies.

## 中文说明

每条是与你填写的“商家类目”“Nextdoor 城市标识”和“国家”匹配的一家 Nextdoor 本地商家，例如 oakland--ca 的 plumber。你可以比较商家及其公开联系方式。

你会得到一份文件，每条对应一家商家，内容来自 Nextdoor 公开商家页面和主题名录。

你可以比较名称和商家类目，并查看公开发布的介绍和许可证编号；这些内容可能为空。文件提供公开地址、电话和邮箱，隐藏的街道地址保持为空。店主姓名、网站和社交链接仅在网站展示时提供，也可能在文件中为空。你可以比较推荐次数、查看商家是否已认领页面并打开链接，附带说明会解释联系方式缺失的情况。

覆盖美国、英国和加拿大的公开商家页面和名录。

- **商家与服务**：你可以比较名称和商家类目，并查看公开发布的介绍和许可证编号；这些内容可能为空。
- **地点与公开联系方式**：你会得到公开地址、电话和邮箱，隐藏的街道地址保持为空。
- **网站与店主**：店主姓名、网站和社交链接仅在网站展示时提供，也可能在你的文件中为空。
- **推荐与链接**：你可以比较推荐次数、查看商家是否已认领页面并打开链接，附带说明会解释联系方式缺失的情况。

**用法**

- 筛选有公开电话或邮箱的记录，整理联系名单。
- 按推荐次数排序，比较社区反馈。
- 按类目统计商家数量，比较文件中的服务。

**限制**

- 覆盖美国、英国和加拿大，每个订单对应整个城市内的一个商家类目。
- 不提供单一社区筛选、不选类目的城市搜索或粘贴商家页链接。
- 不含社区动态、居民帖子、成员个人资料和消息沟通。
- 可选择 1 至 100,000 条；未公开的联系方式和隐藏的街道地址保持为空。

## Input parameters

All 13 parameters of the Apify Actor `lentic_clockss/nextdoor-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `searchType` | Search type | string | default `"auto"`; one of `auto`, `city`, `neighborhood`, `pages`, `find-neighborhood`, `about`, `topics`, `business-search`, `taxonomy`, `cities`, `free-finds`, `search`, `feed`, `login`, `map`, `contact` | Auto selects a mode from your target fields. Choose topics for category businesses, pages for a known business profile, or a catalog mode; search, feed, login, map, and contact are not available. |
| `city` | City slug | string | — | Nextdoor city slug, such as oakland--ca, york--england, or ajax--on. Used for city, neighborhood, and category directory searches. |
| `state` | State / region | string | — | State or region for find-neighborhood, such as wa (Washington) or england (England). Defaults to or (Oregon). |
| `neighborhood` | Neighborhood slug | string | — | Nextdoor neighborhood slug. In neighborhood mode, leaving this empty selects the first neighborhood linked from the city. |
| `pageSlug` | Business page slug | string | — | Slug from a public /pages/{slug}/ business URL. Required in pages mode unless you provide detailUrls. |
| `query` | Business search query | string | — | Business category for topics or business-search, such as plumber, bakery, or electrician. An empty query lists the city topic index rather than businesses. |
| `market` | Market | string | default `"us"`; one of `us`, `gb`, `ca`, `au`, `fr` | Select the market for public pages. US, UK, and Canada support city and neighborhood directories; France has limited profile and location coverage, and Australia is not available. |
| `enrichDetails` | Enrich details | boolean | default `true` | Add available public business details to city, neighborhood, and directory results. Enabled by default; if details cannot be collected, results may contain location rows or business link cards instead. |
| `maxResults` | Max results per input | integer | default `70`; 1–200 | Maximum rows for each detail URL or single search input, counting all row types together. Default 70, collected in parts of 70 for larger requests; the run is capped by your maximum charge and, on the Free plan, 200 rows per run and 10 total runs. |
| `maxPages` | Max pages | integer | default `1`; 1–50 | Maximum directory pages to read in topics or business-search mode, from 1 to 50. More pages can yield more rows, but maxResults still applies. |
| `detailUrls` | Detail URLs | array | — | Array of public Nextdoor /pages/ or /city/ URLs to collect. These take precedence over other targets; do not use private feed or generic search URLs. |
| `workerBaseUrl` | Developer testing URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "query": "plumber",
  "city": "hillsboro--or",
  "maxResults": 3
}
```

**Example input**

```json
{
  "searchType": "topics",
  "query": "bakery",
  "city": "oakland--ca",
  "maxResults": 3
}
```

**Example input**

```json
{
  "searchType": "business-search",
  "query": "plumber",
  "city": "hillsboro--or",
  "maxResults": 3
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `id` | string \| null |  | Row identifier: a business ID, page slug, topic ID, classified ID, or generated row identifier. |
| `kind` | string \| null |  | Row type: pages is a business profile; pages-card a business link; directory a category card; neighborhood or city a location; topic a catalog entry; classified a free-find; about an organization contact row. |
| `name` | string \| null |  | Display name when the source supplies one. Null means no display name was supplied; a business name is not guessed from its slug. |
| `slug` | string \| null |  | URL slug for a business page, city, or neighborhood, when available. |
| `url` | string \| null |  | Source page URL for this row, when available. |
| `type` | string \| null |  | Entity type from the source, or the row kind when no separate type is supplied. |
| `status` | string \| null |  | Sold or available for classified rows when isSold is supplied. Other rows may have no status. |
| `country` | string \| null |  | Country code from the source or the selected market, when available. |
| `authority` | string \| null |  | Source attribution label, when available. |
| `market` | string \| null |  | Market code associated with the row. Coverage depends on the selected mode and market. |
| `scrapedAt` | string \| null |  | Collection timestamp in ISO 8601 format, in UTC. |
| `hideAddress` | boolean \| null |  | When true, the street, unit, full address, and precise coordinates are withheld. Coarse location fields may remain. |
| `topics` | array |  | Topic names associated with a business profile. |
| `topicId` | integer \| string \| null |  | Single topic identifier on topic catalog rows. Prefer topicIds when handling multiple topics. |
| `topicIds` | array \| null |  | Topic identifiers associated with the business or topic catalog row. |
| `faveCount` | integer \| string \| null |  | Neighbor favorite count, when available. May be returned as a number or display string. |
| `followerCount` | integer \| string \| null |  | Follower count, when available. May be returned as a number or display string. |
| `licenseId` | string \| null |  | Published business license identifier, when available. |
| `stateLicenseId` | string \| null |  | Published state license identifier, when available. |
| `contractorLicenseId` | string \| null |  | Published contractor license identifier, when available. |
| `locationStatus` | string \| null |  | Source operating status, such as OPEN or PERMANENTLY_CLOSED. |
| `businessCategory` | string \| null |  | Business category name supplied by Nextdoor. |
| `verificationStatus` | string \| null |  | Nextdoor verification value, such as VERIFIED or UNVERIFIED. This is separate from whether contact details are present. |
| `partnershipStatus` | string \| null |  | Nextdoor partnership status value, when supplied. |
| `claimed` | boolean \| null |  | Claim indicator: true for a verified profile, false for an unverified profile or a profile with all contact fields absent, and null when unknown. Contact presence alone does not establish ownership. |
| `hasContact` | boolean \| null |  | Whether the profile contact response contains a phone, website, or email. This does not establish that the business is claimed. |
| `giftCardUrl` | string \| null |  | Published gift-card purchase URL, when available. |
| `description` | string \| null |  | Business description supplied by Nextdoor. |
| `jobHours` | array |  | Recruiting shift descriptions, not business operating hours. |
| `openStatus` | string \| null |  | Formatted current opening status, such as Closed until Mon 9:00 AM. |
| `openingHours` | array |  | Weekly operating schedule with day, opening time, and closing time. |
| `computedHours` | array |  | Dated operating schedule, including formatted hours when supplied. |
| `badges` | array |  |  |
| `coverPhotoUrl` | string \| null |  |  |
| `avatarUrl` | string \| null |  |  |
| `legacyBusinessId` | string \| null |  | Legacy numeric business identifier, when available. |
| `legacyClassifiedId` | string \| null |  | Legacy classified identifier on free-finds rows. |
| `isSold` | boolean \| null |  | Whether a free-find is marked sold by the source. |
| `connectionsCount` | integer \| null |  |  |
| `galleryMediaCount` | integer \| null |  |  |
| `isCheckmarkEligible` | boolean \| null |  |  |
| `takeoutOffered` | boolean \| null |  |  |
| `deliveryOffered` | boolean \| null |  |  |
| `partnershipName` | string \| null |  |  |
| `aiSummary` | string \| null |  | Recommendation summary supplied by Nextdoor, not generated by this Actor. |
| `neighborhoodFavorites` | object \| null |  | Neighborhood Favorite information, including years won, the survey year, and related location references when supplied. |
| `formattedPhone` | string \| null |  | Display-formatted phone number supplied by Nextdoor. |
| `phones` | array |  | Published phone entries with value, type, and e164 fields. e164 is null if the number cannot be normalized. |
| `emails` | array |  |  |
| `address` | object |  | Published address details. Street, unit, and full address are withheld when hideAddress is true. |
| `geo` | object |  | Latitude and longitude, when supplied. Empty when hideAddress is true. |
| `person` | object |  | Published contact person and role. Both fields may be null. |
| `org` | object \| null |  | Organization information when supplied; the organization name is not inferred from the row name. |
| `web` | object |  |  |
| `leadSource` | string \| null |  | Source category for the row, such as search, detail, contact, taxonomy, or free-finds. |
| `leadReveal` | string \| null |  | How the source exposes contact information, or whether it is absent. |
| `leadAbsences` | object |  | Per-field reasons for missing data, as English codes such as not_on_list_page, not_collected, not_verified, gated, or Not on source: ; keys identify fields such as phones, emails, address.street, and geo. |
| `neighborhood` | string \| object \| null |  | Neighborhood name on business rows, or an object with id, city, and state on classified rows. |
| `city` | string \| null |  |  |
| `state` | string \| null |  |  |
| `canonicalName` | string \| null |  | Canonical neighborhood name, when supplied. |
| `gqlOnly` | boolean \| null |  | Indicates that the row was obtained without a public directory page. |
| `contentId` | string \| null |  | Source content identifier for a business directory card. |
| `inlineEntityPage` | object \| null |  | Additional profile information included with a directory card. |
| `topic` | string \| null |  | Requested category associated with a business directory card. |
| `parentId` | integer \| string \| null |  |  |
| `category` | integer \| string \| null |  |  |
| `namePlural` | string \| null |  |  |
| `photo` | string \| null |  |  |
| `tinyIcon` | string \| null |  |  |
| `viewable` | boolean \| null |  |  |
| `taggable` | boolean \| null |  |  |
| `searchable` | boolean \| null |  |  |
| `isCategoryRoot` | boolean \| null |  |  |
| `neighborhoodCount` | integer \| null |  |  |
| `cityName` | string \| null |  |  |
| `region` | string \| null |  |  |
| `residentsCount` | integer \| null |  |  |
| `buildId` | string \| null |  |  |
| `pageSlug` | string \| null |  |  |
| `note` | string \| null |  |  |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/nextdoor-businesses.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `id` | business_74122275 | business_106172447 | business_1225425 |
| `kind` | pages | pages | pages |
| `name` | Huahai Inc | Bullfrog Plumbing LLC | B & B Plumbing and Installation |
| `slug` | huahai-inc-oakland-ca | bullfrog-plumbing-llc-oakland-ca | b-b-plumbing-and-instalation-oakland-ca |
| `url` | https://nextdoor.com/pages/huahai-inc-oakland-ca/ | https://nextdoor.com/pages/bullfrog-plumbing-llc-oakland-ca/ | https://nextdoor.com/pages/b-b-plumbing-and-instalation-oakland-ca/ |
| `topic` | plumber | plumber | plumber |
| `city` | oakland--ca | oakland--ca | oakland--ca |
| `market` | us | us | us |
| `country` | US | US | US |
| `scrapedAt` | 2026-11-27T01:13:10.058375+00:00 | 2026-11-27T01:13:10.058375+00:00 | 2026-11-27T01:13:10.058375+00:00 |
| `contentNextdoorId` | business_74122275 | business_106172447 | business_1225425 |
| `contentId` | 74122275 | 106172447 | 1225425 |
| `claimed` | false | false | false |
| `address` | {"street":"905 37th Avenue","unit":null,"locality":"Oakland","region":"CA","pos… | {"street":"676 Fruitvale Ave","unit":null,"locality":"Oakland","region":"CA","p… | {"street":"3629 San Leandro Street","unit":null,"locality":"Oakland","region":"… |
| `geo` | {"lat":37.77257,"lng":-122.223202} | {"lat":37.77238075257571,"lng":-122.22799252114842} | {"lat":37.77327,"lng":-122.22284} |
| `org` | {"name":"Huahai Inc","id":"business_74122275"} | {"name":"Bullfrog Plumbing LLC","id":"business_106172447"} | {"name":"B & B Plumbing and Installation","id":"business_1225425"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"emails":"not_on_list_page (directory card shows no email)","person":"not_on_l… | {"phones":"not_on_list_page (directory card and its inline entityPage show no p… | {"person":"not_on_list_page (directory card shows no owner)","socials":"not_ver… |
| `formattedPhone` | (hidden in sample) |  | (hidden in sample) |
| `hideAddress` | false | false | false |
| `followerCount` | 0 | 0 | 0 |
| `faveCount` | 0 | 0 | 2 |
| `partnershipStatus` | True | True | True |
| `verificationStatus` | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| `locationStatus` | OPEN |  | OPEN |
| `openStatus` |  |  |  |
| `computedHours` | [{"date":"2026-11-27","dayOfWeek":"FRIDAY","formatted":"7:30 AM–4:30 PM"},{"dat… |  | [{"date":"2026-11-27","dayOfWeek":"FRIDAY","formatted":"8:00 AM–4:30 PM"},{"dat… |
| `businessCategory` | Engineer | Plumber | Plumber |
| `topics` | ["Engineer","Plumber"] | ["Plumber"] | ["Plumber"] |
| `topicIds` | ["topic_143912","topic_17756"] | ["topic_17756"] | ["topic_17756"] |
| `hasContact` | true | false | true |
| `gqlOnly` | true | true | true |
| `httpStatus` |  |  |  |
| `inlineEnriched` | true | true | true |
| `finalUrl` | https://nextdoor.com/pages/huahai-inc-oakland-ca/ | https://nextdoor.com/pages/bullfrog-plumbing-llc-oakland-ca/ | https://nextdoor.com/pages/b-b-plumbing-and-instalation-oakland-ca/ |
| `addressCheck` | {"status":"ok","precision":"postal","countryCode":"US","distanceKm":1.06,"refer… | {"status":"ok","precision":"postal","countryCode":"US","distanceKm":1.36,"refer… | {"status":"ok","precision":"postal","countryCode":"US","distanceKm":0.98,"refer… |
| `addressCorrected` |  | {"district":"coordinates"} |  |
| `aiSummary` |  |  | Neighbors in Oakland frequently seek out skilled, knowledgeable plumbers for le… |

Phones, emails, websites and owner names appear only when the business publishes them; hidden street addresses stay empty. The sample hides contacts.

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
Use the OpenData MCP server to collect Nextdoor Local Businesses data. Request: Business category: plumber; Nextdoor city code: oakland--ca; Country: United States. Return up to 20 rows (one row per entity) as a table with these columns: id, kind, name, slug, url, topic, city, market, country, contentNextdoorId. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Nextdoor Local Businesses (40 columns, one row per entity). Filter for rows with a public phone or email to make a contact list. Sort by recommendation count to compare community feedback. Count businesses by category to compare the services in your file. Use only the values in the file and point out empty columns instead of guessing. Note: Phones, emails, websites and owner names appear only when the business publishes them; hidden street addresses stay empty. The sample hides contacts.
```

## n8n, Clay and Make

All three run `lentic_clockss/nextdoor-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~nextdoor-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "plumber", "city": "hillsboro--or", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/nextdoor-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/nextdoor-scraper",
  "input": {
    "query": "plumber",
    "city": "{{City slug}}",
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- MCP gateway: $0.005 per delivered row (prepaid OpenData balance).
- x402: $0.003 per delivered row in USDC on Base.

### How much does it cost to scrape Nextdoor?

Pricing is pay-per-event: **$0.005 per start event**, plus the price per delivered row. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.003 | $3.00 |
| Scale | $0.0026 | $2.60 |
| Business | $0.0022 | $2.20 |
| Platinum | $0.002 | $2.00 |
| Diamond | $0.0016 | $1.60 |

Start billing uses one event per GB of allocated memory, with a minimum of one. Default memory is **1024 MB**, so a normal start costs **$0.005**.

- `maxResults` applies to each detail URL or single search input. Default: 70; larger requests are collected in parts of 70, up to the input limit of 200. All row types count together.
- The Free Apify plan is capped at 200 rows per run and 10 total runs of this Actor.
- **Maximum cost per run** (`maxTotalChargeUsd` in the API) caps the whole run.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row).

Example: one input delivering 3 rows on the Free plan at 1024 MB costs `3 × $0.003 + $0.005 = $0.014`.

### Limitations

- Coverage is the United States, United Kingdom and Canada, one business category across a whole city per order.
- Single-neighborhood filters, city searches without a category and pasted business-page links are not offered.
- Neighborhood feeds, resident posts, member profiles and messaging are excluded.
- You can request 1 to 100,000 rows; unpublished contacts and hidden street addresses stay empty.

- Enrichment can return sparse cards instead of complete profiles. No contact coverage rate is guaranteed.
- The city catalog is US-only. Free-finds exposes identifiers, not full content; other markets may return no rows.
- `jobHours` describes recruiting shifts, not operating hours; use `openingHours` where supplied.
- Category searches have no date-window or query-translation option.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Nextdoor businesses file?**

Each row describes a business, with its name, services, location and public page link. You can compare recommendation counts and see whether the page is claimed. Phones, emails, websites and owner names appear only if published; owner names and websites can be empty. Descriptions and license details can also be empty. Hidden street addresses stay empty, and notes explain missing contacts. The sample on this page shows the exact column names.

**How do I search Nextdoor businesses for a city?**

Enter a Nextdoor city code such as oakland--ca, york--england or ajax--on, a Business category such as plumber, bakery or electrician, and the Country: United States, United Kingdom or Canada. Each order covers the whole city; a neighborhood cannot be chosen, and pasted business page links are not part of this form.

**Which countries does the Nextdoor business data cover?**

The United States, the United Kingdom and Canada; other countries are not available. Phones, emails, websites and the owner's name appear only when the business publishes them, and hidden addresses stay empty. Neighborhood feeds, posts, member profiles and messaging are not included. An order can ask for 1 to 100,000 rows.

**Can I build a lead list of local tradespeople from Nextdoor?**

Yes. Order a category and city, for example plumbers in Oakland, CA, then filter for published contacts and sort by recommendation count to see which ones neighbors recommend most. Order several nearby cities to see where a trade is dense or thin. Many businesses publish a phone but no email.

**When will my Nextdoor business list be delivered?**

The business pages are read after you order, so contacts are those published at that time. Most orders arrive within 24–48 hours of payment and every order within 72 hours; download the file from the order page. If the category and city hold fewer businesses than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Nextdoor?**

Public access is not blanket permission for every use; you are responsible for Nextdoor's terms, data-protection law, and a lawful basis for processing personal data.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request 1–200 rows per input, subject to source availability, directory pages, your cost cap, and Free-plan limits.

**Why are some fields empty?**

A business may publish a phone but no email. With hideAddress: true , street, unit, full address and precise coordinates are withheld.

**Does it work in the UK and Canada?**

Both have city and neighborhood support. Directory availability varies; if a UK category returns no rows, try neighborhood with enrichment. Use gb or ca .

**What about France and Australia?**

France has limited profile and location support, not the same public directories. Australia is unavailable.

**Can I scrape private feeds or send messages?**

No. Generic search, feeds, login, maps, and contact-form actions are outside this Actor's scope. No Nextdoor account is needed.

## Related social media & ads sources

- [Douban Films, Books & Music | Ratings, Genres & Synopses](douban-com.md)
- [Facebook Ad Library Public Ads Database](facebook-com.md)
- [Google Ads Transparency Creatives | Headlines & Formats](google-ads-transparency-vn.md)
- [Hacker News feed | Ask, Show, Jobs](hackernews-com.md)
- [IMDb Film & TV Titles | Ratings, Votes, Genres & Cast](imdb-com.md)
- [Public Telegram Channel Posts | Views, Forwards & Reactions](telegram-com.md)
- [Reddit posts | subreddit and score](reddit-com.md)
- [TikTok Ad Creative Intelligence & Commercial Library](tiktok-ads-com.md)
- [TikTok Hashtag Videos | Plays, Likes & Sound Titles](tiktok-com.md)
- [YouTube Shorts | Views, Channels & Video Links](youtube-shorts-scraper.md)
- [YouTube Videos | Views, Length & Channels](youtube-research-scraper.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
