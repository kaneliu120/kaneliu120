# SEEK Job Listings | Salary Labels, Companies & Dates

**SEEK 招聘职位｜薪资标签、公司与日期**

Jobs & talent / 招聘 · Source: seek.com.au · Full web page: [https://kaneliu120.github.io/datasets/seek-com/](https://kaneliu120.github.io/datasets/seek-com/)

Public SEEK job search results for your keyword and city on the Australia, New Zealand, Hong Kong or Singapore country site, delivered as a CSV file with one posting per row.

| | |
|---|---|
| Coverage | SEEK, JobsDB and Jobstreet job listings, company profiles, reviews, salaries and culture data across Australia, New Zealand, Hong Kong and Singapore, one row per entity. |
| Collection modes | Jobs search, Job details, Company overview, Reviews, Salaries, Company jobs, Culture, Company search, People search |
| Markets (4) | Australia (au.seek.com), New Zealand (nz.seek.com), Hong Kong (hk.jobsdb.com), Singapore (sg.jobstreet.com) |
| Row contract | 1 row = 1 entity. Each row is one public SEEK job posting for your Job title or search words and City, suburb or region. |
| Output fields | 19 documented; free sample has 66 columns, collected 2026-11-27 |
| Order size | 1–70,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/seek-jobs-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/seek-jobs-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/seek-jobs-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/seek-jobs-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/seek-com/openapi.json) |
| Apify Store | [Apify Actor seek-scraper](https://apify.com/lentic_clockss/seek-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/seek-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Jobs and Talent Data team)](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/seek-jobs-reviews-and-salaries) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-seek-com.opendata.best/s/seek-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source seek-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/seek-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/seek-jobs-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/seek-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/seek-com/](https://kaneliu120.github.io/datasets/seek-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/seek-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/seek-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per job posting, read from SEEK pages that visitors can view without signing in.

You can compare job titles, employers, locations and advertised pay. Pay stays in the wording used by the employer and can be empty. Job descriptions, work types and arrangements help you compare roles. Posting dates and links let you review recent openings, and promoted ads are marked.

Coverage includes seek.com.au in Australia, seek.co.nz in New Zealand, JobsDB Hong Kong and Jobstreet Singapore.

### What the file contains

- **Role and employer.** You can compare job titles, employer names, locations and job descriptions to find roles relevant to your search.
- **Pay and working arrangements.** You get advertised pay in the employer’s wording, work types and working arrangements, with pay empty if not stated.
- **Dates and job links.** You can see posting dates, the displayed age of each job and promoted-ad markers, with links to the listings.

### What does SEEK Scraper do?

SEEK Scraper collects publicly visible job and employer information for hiring research, salary comparison and vacancy monitoring. `market` selects Australia (`au`), New Zealand (`nz`), Hong Kong (`hk`) or Singapore (`sg`); availability varies by page and market.

- **Jobs:** keyword search or individual job details.
- **Employer pages:** company overview, reviews, salaries, company jobs or culture.
- **Discovery:** company search or public people search.
- **Job detail enrichment:** `enrichDetails` is on by default. It adds information to the same job row, not a separately billed row. Not every search row receives full details.

### What data can you extract from SEEK?

`dataType` identifies the kind of row. Fields depend on the source page; examples below illustrate the format, not current vacancies or guaranteed values.

#### Common fields

| Field | Description | Example |
| --- | --- | --- |
| `dataType` | Kind of row | `job_detail` |
| `listingId` | Entity identifier | `81234567` |
| `name` | Display title or name | `Software Engineer` |
| `url` | Source link | `https://au.seek.com/job/81234567` |

#### Job search: `job_serp_item`

| Field | Description | Example |
| --- | --- | --- |
| `jobListingId` | Job number | `81234567` |
| `companyName` | Advertiser or employer | `Example Company` |
| `location` | Advertised location | `Sydney NSW` |
| `salaryLabel` | Advertised pay text | `AUD 120,000 per year` |

#### Job details: `job_detail`

| Field | Description | Example |
| --- | --- | --- |
| `jobListingId` | Job number | `81234567` |
| `content` | Job description, possibly HTML | `<p>Example job description.</p>` |
| `companyName` | Employer name | `Example Company` |

#### Company jobs: `company_job`

| Field | Description | Example |
| --- | --- | --- |
| `jobListingId` | Job on the company page | `81234567` |
| `companyName` | Employer | `Example Company` |
| `location` | Job location | `Sydney NSW` |

#### Company overview: `company_overview`

| Field | Description | Example |
| --- | --- | --- |
| `employerId` | Company identifier | `432600` |
| `website` | Published company website | `https://example.com` |
| `aggregateRating` | Published rating summary | `{"ratingValue":4.2}` |

#### Reviews: `review`

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Review identifier | `example-review` |
| `overallRating` | Overall score | `4` |
| `pros` | Positive comments | `Supportive team` |
| `cons` | Negative comments | `Limited training time` |

#### Salary bands: `salary_item`

| Field | Description | Example |
| --- | --- | --- |
| `jobTitle` | Role being measured | `Software Engineer` |
| `min` | Lower salary figure | `100000` |
| `max` | Upper salary figure | `140000` |
| `currency` | Currency code | `AUD` |
| `salaryScope` | Company or industry comparison, when provided | `industry` |
| `currencySource` | Source currency or market fallback | `market` |

#### Salary summary: `salaries_aggregate`

When no salary bands are available, a published salary-rating summary may be returned instead. These are ratings, not salary amounts.

| Field | Description | Example |
| --- | --- | --- |
| `salaryFair` | Fair-pay rating from the source | `70` |
| `salaryGenerous` | Generous-pay rating from the source | `20` |
| `salaryPoor` | Poor-pay rating from the source | `10` |

#### Culture: `company_culture`

| Field | Description | Example |
| --- | --- | --- |
| `culture` | Published culture information | `Team learning sessions` |
| `galleryPhotos` | Company gallery entries, up to 30 | `[]` |

#### Company search: `company_search_item`

| Field | Description | Example |
| --- | --- | --- |
| `employerId` | Company identifier | `seek-432600` |
| `companyName` | Matching company | `SEEK` |

#### People search: `people_profile`

| Field | Description | Example |
| --- | --- | --- |
| `profileId` | Public profile identifier | `example-profile` |
| `headline` | Published role or headline | `Software Engineer` |

Rows also carry `org`, `web`, `address`, `phones`, `emails`, `person`, `geo` and `leadAbsences`. Contact information is often empty; absence reasons distinguish unavailable, restricted and unverified. Do not treat these as a verified contact directory.

### How to scrape SEEK

1. Open SEEK Scraper in Apify Console.
2. Enter a keyword, job link or company link in the input form.
3. Choose the market and set `maxResults` to 3 for a first run.
4. Click **Start** and wait for the run to finish.
5. Open the dataset and download the rows, or read them through the API.

Empty input starts an example jobs search for `software engineer` in `Sydney NSW`, supplying 3 rows within the 10-row example ceiling (a billed run, not a preview). With `channel: "auto"`, one target field selects the matching channel.

#### Jobs search

Fill `keyword` or `keywords`. Set `location` explicitly: when omitted, Australia uses Sydney NSW, while the other markets use their whole-market location. `classification` can replace an empty keyword.

#### Job details

Fill `detailUrls` or `jobListingIds`. A job link or number selects details rather than a keyword search. Use the matching `market` for numeric IDs.

#### Company overview

Fill `companyUrl` or `employerId`; automatic selection chooses `company`. For a numeric employer ID, `companyName` helps construct the company link.

#### Reviews

Choose `reviews` and supply a company link or employer ID. Each review is a separate row.

#### Salaries

Choose `salaries` with a company target. Use `jobTitle` to narrow the roles. Check `salaryScope` before interpreting an industry comparison as company pay.

#### Company jobs

Choose `company_jobs` with a company target to collect its advertised roles.

#### Culture

Choose `culture` with a company target for available culture text and gallery information.

#### Company search

Choose `company_search` and fill a keyword to find company pages.

#### People search

Choose `people` with a keyword. Only public profile information is in scope; a search may yield no accessible profiles.

### What you can do with it

- Filter by employer to compare its advertised roles.
- Sort by posting date to find the newest openings.
- Compare advertised pay only for jobs with the same pay period.

### Why use this SEEK scraper?

- **Pay for delivered rows.** Row charges follow dataset delivery, plus the start fee.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Understand missing values.** Unavailable contact information stays empty with absence reasons rather than invented details.
- **Process several inputs.** Supply multiple keywords or job links with a separate row limit for each.
- **No proxy setup.** You do not need to set up proxies or provide a SEEK API key.

## 中文说明

每条是一条符合你所填“职位名称或搜索词”和“城市、城区或地区”的 SEEK 公开招聘信息。选择“国家站”和“排序方式”，比较雇主、公布的薪酬和工作安排。

你会得到一份文件，每条是一条招聘信息，来自访客无需登录即可查看的 SEEK 页面。

你可以比较职位名称、雇主、地点和公布的薪酬。薪酬保留雇主的写法，可能为空。职位介绍、工作类型和工作安排方便比较岗位。发布日期和链接便于查看近期空缺，推广广告会加上标记。

覆盖澳大利亚的 seek.com.au、新西兰的 seek.co.nz、JobsDB Hong Kong 和 Jobstreet Singapore。

- **职位与雇主**：你可以比较职位名称、雇主名称、地点和职位介绍，寻找符合搜索需求的岗位。
- **薪酬与工作安排**：你会得到雇主原样写出的薪酬、工作类型和工作安排，未注明薪酬时保持为空。
- **日期与职位链接**：你可以查看发布日期、页面显示的职位已发布时长和推广广告标记，以及招聘信息链接。

**用法**

- 按雇主筛选，比较其发布的职位。
- 按发布日期排序，查找新发布的空缺。
- 仅在计薪周期相同的职位之间比较公布的薪酬。

**限制**

- 地点须位于所选“国家站”；“国家站”留空则选择“澳大利亚”。
- 工作类型、远程办公和职位分类不是表单筛选条件，交付文件有这些信息时可自行筛选。
- 不包含公司主页、公司评价和需登录才能查看的应聘者信息。
- 可订购 1 至 70,000 条，但范围较窄的搜索可能返回较少职位。

## Input parameters

All 25 parameters of the Apify Actor `lentic_clockss/seek-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `keyword` | Keyword | string | — | Search phrase for jobs, company search or people search. Leave all target fields empty for a small billed example run. |
| `keywords` | Multiple keywords | array | — | Search phrases for jobs, company search or people search. Each phrase has its own maxResults limit and uses the same location and filters. |
| `location` | Location | string | — | City, region or market-wide location to search. If omitted, Australia uses Sydney NSW; the other markets use their whole-market location. |
| `classification` | Classification | string | — | Job classification slug to search when keyword is empty, such as information-communication-technology. |
| `workType` | Work type | string | default `""`; one of ``, `full-time`, `part-time`, `contract`, `casual`, `hybrid`, `remote` | Filter jobs by full-time, part-time, contract, casual, hybrid or remote work. Leave empty for any work type. |
| `channel` | Channel | string | default `"auto"`; one of `auto`, `jobs`, `company`, `reviews`, `salaries`, `company_jobs`, `culture`, `company_search`, `people` | Choose what to collect. Auto selects job search from a keyword, job details from links or IDs, and company overview from a company link or employer ID. |
| `employerId` | Employer ID | string | — | Company number or slug-ID, such as 432600 or seek-432600. Required for company channels unless companyUrl is supplied. |
| `companyUrl` | Company URL | string | — | SEEK, JobsDB or Jobstreet company page link instead of employerId. Use a link from the selected market. |
| `companyName` | Company name | string | — | Company name used to construct a company link when employerId is numeric. |
| `jobTitle` | Job title filter | string | — | Optional role filter for the salaries channel. |
| `detailUrls` | Job detail URLs | array | — | Job page links from SEEK, JobsDB or Jobstreet. Each link is a separate input with its own maxResults limit. |
| `jobListingIds` | Job listing IDs | array | — | Job numbers, such as 81234567. Each number is a separate input; select the market containing the job. |
| `market` | Market | string | default `"au"`; one of `au`, `nz`, `hk`, `sg` | Select Australia, New Zealand, Hong Kong through JobsDB, or Singapore through Jobstreet. Content availability varies by market. |
| `maxResults` | Max results per input | integer | default `70`; 1–200 | Maximum rows per keyword, job link, job ID or company input; default 70, maximum 200. Larger requests are collected in parts of up to 70 where continuation is available; the whole run is capped by your maximum charge, and Free-plan users have a limit of 200 rows per run and 10 runs. |
| `maxPages` | Max pages | integer | default `1`; 1–10 | Page setting for paginated searches, from 1 to 10. More pages may be read to meet maxResults, up to 10 pages. |
| `enrichDetails` | Enrich job details | boolean | default `true` | Add available job descriptions and detail fields to search rows. Enabled by default; enrichment updates the same row without a separate row charge. |
| `sortBy` | Sort | string | default `""`; one of ``, `ListedDate`, `KeywordRelevance`, `Date`, `Helpful` | Jobs: ListedDate for newest listings or KeywordRelevance for relevance. Reviews: Date or Helpful; leave empty for the source order. |
| `remote` | Remote only | boolean | default `false` | Search remote jobs when workType is empty. A selected workType takes precedence. |
| `domain` | Domain override | string | default `""` | Optional recognized market host, such as au.seek.com or nz.seek.com. A recognized host takes precedence over market; unknown hosts are ignored. |
| `easyApply` | Easy Apply only | boolean | default `false` | Reserved option. It does not currently filter SEEK results. |
| `seniority` | Seniority | string | default `""` | Accepted for compatibility. It does not currently filter SEEK results. |
| `includeRaw` | Include raw | boolean | default `false` | Include extra source data under raw where available. Disabled by default. |
| `failover` | Failover | boolean | default `true` | Accepted for compatibility. Leave enabled; this option does not currently change retry behavior. |
| `workerBaseUrl` | Developer test URL | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keyword": "software engineer",
  "location": "Sydney NSW",
  "maxResults": 3
}
```

**Example input**

```json
{
  "detailUrls": [
    "https://www.seek.com.au/job/81234567"
  ],
  "maxResults": 1
}
```

**Example input**

```json
{
  "channel": "company",
  "companyUrl": "https://www.seek.com.au/companies/seek-432600",
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string |  |  |
| `type` | string |  |  |
| `status` | string |  |  |
| `country` | string |  |  |
| `authority` | string |  |  |
| `phones` | array \| null |  | Phone entries, if available, with value and type. Usually empty; leadAbsences explains missing contact information. |
| `emails` | array \| null |  | Email entries, if available, with value and type. Usually empty; leadAbsences explains missing contact information. |
| `address` | object \| null |  | Published address information with street, unit, locality, region, postalCode, country and full text. Job rows may contain only a city or region. |
| `geo` | object \| null |  | Coordinates as lat and lng, or null when unavailable. |
| `person` | object \| null |  | Public person name and role when available. This does not identify anonymous review authors. |
| `org` | object \| null |  | Employer or advertiser organization, with name and an identifier when available. |
| `web` | object \| null |  | Published company website and social links when available. |
| `leadSource` | string \| null |  | Source category for contact information: search, detail, entity, contact or reveal-xhr. |
| `leadReveal` | string \| null |  | Visibility category for contact information: visible, click, xhr, gated, image or absent. |
| `leadAbsences` | object \| null |  | Reasons for empty contact fields, indicating whether a field is not available on the site, restricted, or unverified. |
| `salaryScope` | string \| null |  | Salary comparison scope, when provided: industry or company. |
| `currencySource` | string \| null |  | Currency origin: source when stated on the page, or market when inferred from the selected market. |
| `industryAverageDescription` | string \| null |  | Published text describing an industry-average salary figure. |
| `profileId` | string \| null |  | Public profile identifier for a people-search row. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/seek-jobs-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `name` | Start your Tech Career - Junior Tech Engineer - Public Sector (NSW) | Software Developer | Software Engineer - Java/React Fullstack |
| `type` | job_detail | job_detail | job_detail |
| `status` | Active | Active | Active |
| `country` | Australia | Australia | Australia |
| `authority` | au.seek.com | au.seek.com | au.seek.com |
| `source` | au.seek.com | au.seek.com | au.seek.com |
| `dataType` | job_detail | job_detail | job_detail |
| `brand` | seek | seek | seek |
| `channel` | jobs | jobs | jobs |
| `market` | au | au | au |
| `listingId` | 96071405 | 96101408 | 96070939 |
| `jobListingId` | 96071405 | 96101408 | 96070939 |
| `jobId` | 96071405 | 96101408 | 96070939 |
| `title` | Start your Tech Career - Junior Tech Engineer - Public Sector (NSW) | Software Developer | Software Engineer - Java/React Fullstack |
| `teaser` | Launch your tech career with a fully funded government traineeship - no experie… | Play a critical role in the end-to-end engineering lifecycle of our core SaaS a… | Exciting opportunity to join the Product Engineering team in Sydney |
| `bulletPoints` | [] | [] | [] |
| `companyName` | Springtek | MVSI OnBoard | Objective Corporation |
| `advertiser` | {"id":"62736356","name":"Springtek","isVerified":true} | {"id":"41436829","name":"MVSI OnBoard","isVerified":true} | {"id":"34439355","name":"Objective Corporation","isVerified":true} |
| `locations` | [{"label":"Sydney NSW","countryCode":"AU","seoHierarchy":[{"contextualName":"Al… | [{"label":"North Sydney, Sydney NSW","countryCode":"AU","seoHierarchy":[{"conte… | [{"label":"Sydney NSW","countryCode":"AU","seoHierarchy":[{"contextualName":"Al… |
| `location` | Sydney NSW | North Sydney, Sydney NSW | Sydney NSW |
| `classifications` | [{"__typename":"ClassificationInfo","label":"Engineering - Software (Informatio… | [{"__typename":"ClassificationInfo","label":"Developers/Programmers (Informatio… | [{"__typename":"ClassificationInfo","label":"Engineering - Software (Informatio… |
| `salaryLabel` | $80,000 – $95,000 per year | $120,000 – $150,000 per year |  |
| `workTypes` | {"__typename":"JobWorkTypes","label":"Full time"} | {"__typename":"JobWorkTypes","label":"Full time"} | {"__typename":"JobWorkTypes","label":"Full time"} |
| `workArrangements` | {"__typename":"JobDetailsWorkArrangements","arrangements":[{"__typename":"JobDe… | {"__typename":"JobDetailsWorkArrangements","arrangements":[{"__typename":"JobDe… | {"__typename":"JobDetailsWorkArrangements","arrangements":[{"__typename":"JobDe… |
| `listingDate` | 2026-11-24T00:19:27Z | 2026-11-24T22:09:05Z | 2026-11-23T23:56:05Z |
| `listingDateDisplay` | 3d ago | 2d ago | 3d ago |
| `isFeatured` | false | false | false |
| `displayType` | standard | standard | standard |
| `displayStyle` | {"search":"sourcrProfile"} | {"search":"sourcrProfile"} | {"search":"sourcrProfile"} |
| `employer` | {"id":"3051772","name":"Springtek"} | {"id":"712388","name":"MVSI Onboard","companyId":"174968952642139","companyUrl"… | {"id":"22890","name":"Objective Corporation","companyId":"861341","companyUrl":… |
| `roleId` | engineer | software-developer | java-software-engineer |
| `branding` | {"serpLogoUrl":"https://bx-branding-gateway.cloud.seek.com.au/aefe6a39-28aa-471… | {"serpLogoUrl":"https://bx-branding-gateway.cloud.seek.com.au/fa36b741-98e9-5bb… | {"serpLogoUrl":"https://bx-branding-gateway.cloud.seek.com.au/ac1697af-8dcc-491… |
| `solMetadata` | {"searchRequestToken":"035f8ed1-fd01-47e0-8f90-601a351ee75d","token":"0~035f8ed… | {"searchRequestToken":"035f8ed1-fd01-47e0-8f90-601a351ee75d","token":"0~035f8ed… | {"searchRequestToken":"035f8ed1-fd01-47e0-8f90-601a351ee75d","token":"0~035f8ed… |
| `tracking` | ewogICJ0b2tlbiI6ICIzZDQ4NzNlZS03NDU3LTQwYWMtOWIxMi01YzJkNTlmYTZiNmNfMSIKfQ== | ewogICJ0b2tlbiI6ICIzZDQ4NzNlZS03NDU3LTQwYWMtOWIxMi01YzJkNTlmYTZiNmNfMiIKfQ== | ewogICJ0b2tlbiI6ICIzZDQ4NzNlZS03NDU3LTQwYWMtOWIxMi01YzJkNTlmYTZiNmNfMyIKfQ== |
| `seekId` | 96071405 | 96101408 | 96070939 |
| `tags` | [] | [] | [] |
| `companyProfileStructuredDataId` | 3051772 | 712388 | 22890 |
| `listingUrl` | https://au.seek.com/job/96071405 | https://au.seek.com/job/96101408 | https://au.seek.com/job/96070939 |
| `url` | https://au.seek.com/job/96071405 | https://au.seek.com/job/96101408 | https://au.seek.com/job/96070939 |
| `contentDepth` | guest_preview | guest_preview | guest_preview |
| `acquisitionPath` | curl_cffi_seek_redux_ldp | curl_cffi_seek_redux_ldp | curl_cffi_seek_redux_ldp |
| `scrapedAt` | 2026-11-27T01:13:33.914643+00:00 | 2026-11-27T01:13:33.914643+00:00 | 2026-11-27T01:13:33.914643+00:00 |
| `address` | {"street":null,"unit":null,"locality":"Sydney","region":"NSW","postalCode":null… | {"street":null,"unit":null,"locality":"North Sydney","region":"NSW","postalCode… | {"street":null,"unit":null,"locality":"Sydney","region":"NSW","postalCode":null… |
| `geo` |  |  |  |
| `org` | {"name":"Springtek","id":"62736356"} | {"name":"MVSI OnBoard","id":"41436829"} | {"name":"Objective Corporation","id":"34439355"} |
| `web` |  |  |  |
| `leadSource` | detail | detail | detail |
| `leadReveal` | gated | gated | gated |
| `leadAbsences` | {"phones":"gated","emails":"gated","geo":"not_verified (map coordinates are not… | {"phones":"gated","emails":"gated","geo":"not_verified (map coordinates are not… | {"phones":"gated","emails":"gated","geo":"not_verified (map coordinates are not… |
| `content` | <p><strong>Overview:</strong></p><p>We've partnered with a Federal Government D… | <p><strong>About the role</strong></p><p>As a Software Developer at MVSI, you w… | <p><strong>About Objective:</strong></p><p>At Objective, we create software tha… |
| `abstract` | Launch your tech career with a fully funded government traineeship - no experie… | Play a critical role in the end-to-end engineering lifecycle of our core SaaS a… | Exciting opportunity to join the Product Engineering team in Sydney |
| `isExpired` | false | false | false |
| `expiresAt` | {"__typename":"SeekDateTime","dateTimeUtc":"2026-12-24T12:59:59.999Z"} | {"__typename":"SeekDateTime","dateTimeUtc":"2026-12-25T12:59:59.999Z"} | {"__typename":"SeekDateTime","dateTimeUtc":"2026-12-24T12:59:59.999Z"} |
| `listedAt` | {"__typename":"SeekDateTime","label":"3d ago","dateTimeUtc":"2026-11-24T00:19:2… | {"__typename":"SeekDateTime","label":"2d ago","dateTimeUtc":"2026-11-24T22:09:0… | {"__typename":"SeekDateTime","label":"3d ago","dateTimeUtc":"2026-11-23T23:56:0… |
| `salary` | {"__typename":"JobSalary","currencyLabel":null,"label":"$80,000 – $95,000 per y… | {"__typename":"JobSalary","currencyLabel":null,"label":"$120,000 – $150,000 per… |  |
| `companyProfile` |  | {"__typename":"CompanyProfile","id":"174968952642139","name":"MVSI Onboard","co… | {"__typename":"CompanyProfile","id":"861341","name":"Objective Corporation","co… |
| `isLinkOut` | false | false | false |
| `isVerified` | true | true | true |
| `shareLink` | https://au.seek.com/job/96071405?tracking=SHR-WEB-SharedJob-anz-1 | https://au.seek.com/job/96101408?tracking=SHR-WEB-SharedJob-anz-1 | https://au.seek.com/job/96070939?tracking=SHR-WEB-SharedJob-anz-1 |
| `products` | {"__typename":"JobProducts","branding":{"__typename":"JobProductBranding","id":… | {"__typename":"JobProducts","branding":{"__typename":"JobProductBranding","id":… | {"__typename":"JobProducts","branding":{"__typename":"JobProductBranding","id":… |
| `seoInfo` | {"__typename":"SEOInfo","normalisedRoleTitle":"Engineer","workType":"242","clas… | {"__typename":"SEOInfo","normalisedRoleTitle":"Software Developer","workType":"… | {"__typename":"SEOInfo","normalisedRoleTitle":"Java Software Engineer","workTyp… |
| `gfjInfo` | {"__typename":"GFJInfo","location":{"__typename":"GFJLocation","countryCode":"A… | {"__typename":"GFJInfo","location":{"__typename":"GFJLocation","countryCode":"A… | {"__typename":"GFJInfo","location":{"__typename":"GFJLocation","countryCode":"A… |
| `restrictedApplication` | {"__typename":"JobDetailsRestrictedApplication","label":null} | {"__typename":"JobDetailsRestrictedApplication","label":null} | {"__typename":"JobDetailsRestrictedApplication","label":null} |
| `learningInsights` | {"__typename":"LearningInsights","analytics":{"title":"Start your Tech Career -… | {"__typename":"LearningInsights","analytics":{"title":"Software Developer","lan… | {"__typename":"LearningInsights","analytics":{"title":"Career Advice homepage",… |
| `companySearchUrl` | https://au.seek.com/Springtek-jobs/at-this-company | https://au.seek.com/MVSI-Onboard-jobs/at-this-company | https://au.seek.com/Objective-Corporation-jobs/at-this-company |
| `sourceUrl` | https://au.seek.com/job/96071405 | https://au.seek.com/job/96101408 | https://au.seek.com/job/96070939 |

Advertised pay stays empty when the employer does not state it; private applicant details are excluded.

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
Use the OpenData MCP server to collect SEEK Job Listings data. Request: Job title or search words: software engineer; City, suburb or region: Sydney NSW; Country site: Australia. Return up to 20 rows (one row per entity) as a table with these columns: name, type, status, country, authority, source, dataType, brand, channel, market. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of SEEK Job Listings (66 columns, one row per entity). Filter by employer to compare its advertised roles. Sort by posting date to find the newest openings. Compare advertised pay only for jobs with the same pay period. Use only the values in the file and point out empty columns instead of guessing. Note: Advertised pay stays empty when the employer does not state it; private applicant details are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/seek-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~seek-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "software engineer", "location": "Sydney NSW", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/seek-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/seek-scraper",
  "input": {
    "keyword": "{{Keyword}}",
    "location": "Sydney NSW",
    "maxResults": 3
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

### How much does it cost to scrape SEEK?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of allocated memory, with a minimum of one event. At the default 512 MB, a run start costs $0.005. Platform usage is included in these prices.

| Apify plan | Start at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.002 | $2.00 |
| Starter | $0.005 | $0.0018 | $1.80 |
| Scale | $0.005 | $0.0016 | $1.60 |
| Business | $0.005 | $0.0014 | $1.40 |
| Platinum | $0.005 | $0.0014 | $1.40 |
| Diamond | $0.005 | $0.0014 | $1.40 |

- `maxResults` applies to each input, defaults to 70 and allows up to 200. Requests above 70 are collected in parts of up to 70 where continuation is available.
- All row types count toward the limit. Free Apify plan runs are capped at 200 rows across the run, with 10 runs of this Actor in total.
- The whole run stops at **Maximum cost per run**, supplied as `maxTotalChargeUsd` in the API.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **2,499 rows** at `$0.002` per row across Free-plan runs capped at 200 rows per run).

Example: two keywords returning 3 rows each give 6 rows. On the Free plan at 512 MB, the event cost is 6 × $0.002 + $0.005 = **$0.017**. An empty result has no row charge, but still has the start fee.

### Limitations

- Your location must belong to the chosen Country site; leaving Country site empty selects Australia.
- Work type, remote work and job classification are not form filters, so filter the delivered file where those details are available.
- Company profile pages, company reviews and applicant details requiring sign-in are excluded.
- You can order 1 to 70,000 rows, but narrow searches may return fewer jobs.

- No full-site completeness or fixed result count is guaranteed.
- Job details can be incomplete even with `enrichDetails` enabled.
- The form fields `easyApply`, `seniority` and `failover` do not filter or otherwise change results.
- No automatic keyword translation or moving date window is provided.
- Company overview, culture and individual job details do not provide ongoing paginated lists.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the SEEK jobs file?**

Each row describes a job with its title, employer, location and country site: au, nz, hk or sg. You can compare advertised pay, work types and posting dates, and open the listing link. Pay keeps the employer’s wording, such as a range or hourly rate, and stays empty if not stated. Promoted ads are marked. The sample on this page shows the exact column names.

**How do I search SEEK by city and work type?**

Enter the job title or search words, such as software engineer, the city, suburb or region, such as Sydney NSW or Auckland, and the country site: Australia, New Zealand, Hong Kong or Singapore. You can pick the order of results, Best match or Newest first. Work type, remote work and job classification are not order options; work type is a column you can filter in the file.

**Does the SEEK data include JobsDB or company reviews?**

Four SEEK-run sites are covered through pages visible without signing in: seek.com.au, seek.co.nz, JobsDB Hong Kong (hk) and Jobstreet Singapore (sg). The file covers job search listings; company pages and reviews are not included. Narrow filters can return fewer rows than asked. Orders run from 1 to 70,000 rows.

**How can I compare nurse salary labels on SEEK in Auckland and Sydney?**

Order registered nurse with Auckland and the country site New Zealand, and a second order with Sydney and the country site Australia. Each row has advertised pay and work type when stated, so you can keep rows that show a salary label and split part-time from full-time before comparing pay. Putting the two files side by side shows the gap between the markets.

**How soon does a SEEK jobs order arrive?**

Most SEEK orders arrive within 24–48 hours of payment and at the latest within 72 hours. Listings are read after you order, so the displayed age of each posting counts from that day. If the keyword and city give fewer postings than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. The CSV is downloaded from your order page.

**Is it legal to scrape SEEK?**

This Actor collects publicly visible data. You are responsible for reviewing the site's terms and applicable data-protection law. Processing personal data requires a lawful basis; seek legal advice if unsure about your use.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Request up to 200 rows per input; free-plan runs have a 200-row total cap. Source availability, page limits and your maximum charge can reduce delivery.

**Why are some fields empty?**

The page may omit salary, contact details or other information; search rows can be less detailed than job-detail rows and restricted information is not unlocked. Salary currency may come from the selected market ( currencySource ).

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs returned Chinese labels. If you filter on the old labels, switch to the new codes. "\u672c\u7ad9\u65e0" appeared alone or followed by a full-width colon and evidence. Field Earlier label (JSON-escaped) New value phones , emails , address "\u95f8\u95e8\u9501" gated Any field "\u672a\u9a8c\u8bc1" not_verified geo , except on job cards and company search rows; person on company overview, culture, review and salary rows; web on review and salary rows; address.unit "\u672c\u7ad9\u65e0" not_verified ( ) geo and address.street on job cards; geo , person and web on company search rows "\u672c\u7ad9\u65e0" not_on_list_page ( ) address.street on job detail rows, and on review rows with a work location "\u672c\u7ad9\u65e0" not_verified (location label has no street part) address.street on review rows without a work location "\u672c\u7ad9\u65e0" moved to address : not_verified (this review row has no workLocation) Job cards are job_serp_item and company_job rows; says why the value is missing.

**How do I search another market?**

Set market and a matching location ( hk.jobsdb.com for Hong Kong, sg.jobstreet.com for Singapore). Not every company tab or public profile is available in every market.

**Does this collect signed-in content or apply for jobs?**

No. Rows describe public information with contentDepth: "guest_preview" ; the Actor does not log in, apply or submit reviews.

## Related jobs & talent sources

- [Bayt Job Postings | Company, City & Salary Text](bayt-com.md)
- [Fiverr Gigs & Service Pricing](fiverr-com.md)
- [Freelancer.com Projects & Bid Activity](freelancer-com.md)
- [Glassdoor jobs | US UK DE IN](glassdoor-com.md)
- [Indeed Jobs & Salary Research | 60+ Country Sites](indeed-com.md)
- [LinkedIn Jobs & Hiring Signals | 45+ Markets](linkedin-com.md)
- [Upwork Jobs & Freelance Demand](upwork-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
