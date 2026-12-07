# Glassdoor jobs | US UK DE IN

**Glassdoor 职位表｜美英德印**

Jobs & talent / 招聘 · Source: glassdoor.com · Full web page: [https://kaneliu120.github.io/datasets/glassdoor-com/](https://kaneliu120.github.io/datasets/glassdoor-com/)

A CSV file of public Glassdoor jobs for your keyword and city, with employer ratings and published pay ranges. Pay may come from employers rather than Glassdoor estimates.

| | |
|---|---|
| Coverage | Glassdoor job listings, company overviews, employee reviews, salaries, interviews and benefits across US, UK, Germany and India, one row per entity. |
| Collection modes | Jobs, Company, Reviews, Salaries, Interviews, Benefits, Company jobs |
| Markets (4) | United States (.com), United Kingdom (.co.uk), Germany (.de), India (.co.in) |
| Row contract | 1 row = 1 entity. Each row is one public Glassdoor job posting, with employer and pay details to compare. |
| Output fields | 16 documented; free sample has 40 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/glassdoor-jobs) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/glassdoor-jobs?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/glassdoor-jobs) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/glassdoor-jobs.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/glassdoor-com/openapi.json) |
| Apify Store | [Apify Actor glassdoor-scraper](https://apify.com/lentic_clockss/glassdoor-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/glassdoor-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Jobs and Talent Data team)](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/glassdoor-jobs-reviews-and-salaries) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source glassdoor-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/glassdoor-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/glassdoor-jobs.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/glassdoor-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/glassdoor-com/](https://kaneliu120.github.io/datasets/glassdoor-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/glassdoor-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/glassdoor-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per job posting, read from public Glassdoor pages without an account.

You can read job titles and descriptions, see employer names and ratings, and follow links to the postings. You can compare job locations and published pay ranges, including whether the employer supplied the pay information. You can see whether Easy Apply is available; posting age is included when the site shows it and can be empty.

The file covers job postings on the United States, United Kingdom, Germany and India Glassdoor sites.

### What the file contains

- **Jobs and employers.** You can read job titles and descriptions, see employer names and ratings, and follow links to the postings.
- **Locations and pay.** You can compare job locations and published pay ranges, including whether the employer supplied the pay information.
- **Applying and posting age.** You can see whether Easy Apply is available; posting age is included when the site shows it and can be empty.

### What does Glassdoor Scraper do?

Glassdoor Scraper collects public, guest-visible information from Glassdoor for hiring research, compensation comparisons and employer analysis; choose one search or employer per run, or supply several job links or IDs.

- **Jobs:** search with `keyword`, or collect specific jobs with `detailUrls` or `jobListingIds`.
- **Company:** use `employerId` or `companyUrl` for an overview; a company location-page URL can return office rows.
- **Employer channels:** select `reviews`, `salaries`, `interviews`, `benefits` or `company_jobs` for that content.
- **Markets:** `us` uses `glassdoor.com`, `uk` uses `glassdoor.co.uk`, `de` uses `glassdoor.de`, and `in` uses `glassdoor.co.in`.
- **Job enrichment:** `enrichDetails` is on by default; available details join the job row, not charged as a second row.

Each review, salary entry, interview, benefit category or aggregate is a separate billed row. Aggregates share the limit with individual rows; a reported count is not that many delivered rows.

### What data can you extract from Glassdoor?

`dataType` identifies the row type below. Rows also carry `name`, `type`, `status`, `country`, `authority`, `url`, `scrapedAt` and `contentDepth`. Guest-visible output uses `contentDepth: "guest_preview"`. Examples illustrate the format, not a promise that a field is present.

#### Job search rows: `job_serp_item`

| Field | Description | Example |
| --- | --- | --- |
| `jobListingId` | Glassdoor job identifier | `1010204489922` |
| `title` | Job title | `Software Engineer` |
| `employer` | Employer name, ID and available rating | `{"name":"Example Company"}` |
| `location` | Job location | `{"name":"Austin, TX"}` |
| `pay` | Available pay display, currency, range and period | `{"min":120000,"currency":"USD"}` |

#### Job detail rows: `job_detail`

Job details also use the job fields above.

| Field | Description | Example |
| --- | --- | --- |
| `description` | Available job description | `Build software products.` |
| `employmentType` | Published employment types | `["FULL_TIME"]` |

#### Employer job rows: `company_job`

| Field | Description | Example |
| --- | --- | --- |
| `jobListingId` | Employer's job identifier | `1010204489922` |
| `employerId` | Employer identifier | `9079` |

#### Company overview rows: `company_overview`

| Field | Description | Example |
| --- | --- | --- |
| `overallRating` | Published employer rating | `4.2` |
| `reviewCount` | Published review count | `1200` |
| `industry` | Employer industry | `Software` |
| `website` | Employer website | `https://example.com` |
| `headquarters` | Headquarters location | `Austin, TX` |

#### Office rows: `office_location`

| Field | Description | Example |
| --- | --- | --- |
| `address` | Available office address fields | `{"locality":"Austin"}` |
| `geo` | Coordinates when shown | `{"lat":30.27,"lng":-97.74}` |

#### Review rows: `review`

| Field | Description | Example |
| --- | --- | --- |
| `reviewId` | Review identifier | `12345678` |
| `summary` | Available review text | `Supportive team.` |
| `overallRating` | Review's rating | `4` |

#### Review aggregate rows: `reviews_aggregate`

These can be returned when individual reviews are unavailable but published statistics exist.

| Field | Description | Example |
| --- | --- | --- |
| `aggregateRating` | Employer's aggregate rating | `4.2` |
| `reviewCount` | Published review count | `1200` |

#### Salary rows: `salary_item`

| Field | Description | Example |
| --- | --- | --- |
| `jobTitle` | Role associated with the salary | `Software Engineer` |
| `pay` | Available salary range and period | `{"display":"$120K - $180K","period":"YEAR"}` |

#### Salary aggregate rows: `salaries_aggregate`

| Field | Description | Example |
| --- | --- | --- |
| `salaryCount` | Published salary count | `500` |
| `basePayStatistics` | Available base-pay statistics | `null` |
| `totalPayStatistics` | Available total-pay statistics | `null` |

#### Interview rows: `interview_item`

| Field | Description | Example |
| --- | --- | --- |
| `interviewTitle` | Interview title | `Software Engineer Interview` |
| `outcome` | Reported offer outcome | `Accepted offer` |
| `snippet` | Available interview account | `Two technical interviews.` |

#### Interview aggregate rows: `interviews_aggregate`

| Field | Description | Example |
| --- | --- | --- |
| `interviewDifficultyScore` | Published difficulty score | `3.1` |
| `interviewExperienceCounts` | Available experience counts | `null` |

#### Benefit rows: `benefit_category`

| Field | Description | Example |
| --- | --- | --- |
| `categoryName` | Benefit category | `Health Insurance` |
| `categoryRating` | Category rating when available | `4.5` |

#### Benefit aggregate rows: `benefits_aggregate`

| Field | Description | Example |
| --- | --- | --- |
| `categoryCount` | Number of observed categories | `6` |

### How to scrape Glassdoor

1. Open Glassdoor Scraper in Apify Console.
2. Fill a target such as `keyword`, or an employer ID and the desired `channel`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the API.

An empty input runs the form's `software engineer` example in the US, limited to 3 rows (normal prices apply). With `channel: "auto"`, a keyword or job link selects jobs; an employer ID or company URL selects overview. Select other channels explicitly.

#### Jobs

Enter `keyword` and optionally `location`. Direct job links or IDs take precedence over searches and channels; search rows remain available when enrichment cannot obtain a description.

#### Company

Supply `employerId` or `companyUrl`; with an ID, add `companyName` with its original casing. A company URL containing `/Location/` requests office locations instead of an overview.

#### Reviews

Choose `reviews` and an employer; returns available review samples or, if none, a source-backed aggregate.

#### Salaries

Choose `salaries` and an employer; returns salary entries and available aggregates. `jobTitle` requests a role filter where supported; employer-wide statistics may still be returned.

#### Interviews

Choose `interviews` and an employer; returns interview accounts and available aggregate statistics, not a complete archive.

#### Benefits

Choose `benefits` and an employer; benefit categories are separate rows and an aggregate count may follow if space remains.

#### Company jobs

Choose `company_jobs` and an employer for visible open-role samples; a company page alone is not evidence of an available job.

### What you can do with it

- Compare pay ranges for similar job titles in the same city.
- Filter by employer to review a company’s open jobs.
- Count jobs that offer Easy Apply to compare application options.

### Why use this Glassdoor scraper?

- **Pay per delivered row:** no row charge for an attempted page that produces no row.
- **Keep available results:** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.
- **Inspect problems:** input errors identify the field; run summaries record warnings and partial results.
- **Keep missing values visible:** unavailable values stay empty rather than becoming invented contacts or salary figures.
- **Batch known jobs:** supply multiple job URLs or IDs in one run.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是 Glassdoor 的一则公开招聘信息，可比较雇主和薪资。填写“职位名称、技能或公司”，可选填“城市或州”，并选择“Glassdoor 国家站”或“仅 Easy Apply 职位”。

你会得到一份文件，每条是一则招聘信息，来自无需账户即可查看的 Glassdoor 公开页面。

你可以阅读职位名称和介绍、查看雇主名称及评分，并通过链接打开招聘页面。你可以比较工作地点和公布的薪资范围，了解薪资信息是否由雇主提供。文件还会显示是否支持 Easy Apply；网站显示发布时长时会包含这项信息，也可能留空。

文件覆盖 Glassdoor 美国、英国、德国和印度站的招聘信息。

- **职位与雇主**：可阅读职位名称和介绍、查看雇主名称及评分，并通过链接打开招聘页面。
- **地点与薪资**：你可以比较工作地点和公布的薪资范围，了解薪资信息是否由雇主提供。
- **申请与发布时长**：可查看是否支持 Easy Apply；发布时长仅在网站显示时包含，也可能留空。

**用法**

- 比较同一城市内相似职位名称的薪资范围。
- 按雇主筛选，查看某家公司的在招职位。
- 统计支持 Easy Apply 的职位数，比较申请方式。

**限制**

- 覆盖美国、英国、德国和印度，默认美国；城市留空则搜索全国。
- 不含公司概况、员工评价、薪资区间资料和面试反馈。
- 表单不提供仅远程、资历级别、排序或发布时长筛选；城市须属于所选国家。
- 列表不会点击 Show more，较大的搜索请按城市拆分；每单可订购 1 到 100,000 条。

## Input parameters

All 22 parameters of the Apify Actor `lentic_clockss/glassdoor-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `channel` | Channel | string | default `"auto"`; one of `auto`, `jobs`, `company`, `reviews`, `salaries`, `interviews`, `benefits`, `company_jobs` | What to collect. Auto picks Jobs search when you fill a keyword or job links, and Company overview when you fill an employer ID or company URL. Employer tabs show the guest preview only. |
| `keyword` | Job keyword | string | — | Job search keyword, e.g. "software engineer". Needed for Jobs search unless you fill job links or IDs below. Leave every target field empty to run a small example search. |
| `employerId` | Employer ID | string | — | Glassdoor employer ID for the company channels (e.g. 9079 for Google). You can fill a company URL instead. |
| `companyUrl` | Company URL | string | — | A Glassdoor company page link (Overview, Reviews, Salaries and so on), e.g. https://www.glassdoor.com/Overview/Working-at-Google-EI_IE9079.11,17.htm. Use instead of the employer ID. |
| `companyName` | Company name | string | — | Employer name as written on Glassdoor, for example Google. Preserve its spelling and casing when using an employer ID. |
| `detailUrls` | Job detail URLs | array | — | Glassdoor job links containing a job ID, such as the number after jl=. These take precedence over a keyword or employer channel and request available job details. |
| `jobListingIds` | Job listing IDs | array | — | Glassdoor job listing IDs (the number after jl= in a job link). Alternative to job links. |
| `maxResults` | Max rows per input | integer | default `70`; 1–200 | Maximum rows per search, employer, job URL or job ID: 1–200, default 70; available content may yield fewer rows. All row types count toward this limit and your maximum run cost; Free-plan runs also have a 200-row cap and a 10-run allowance. |
| `market` | Market | string | default `"us"`; one of `us`, `uk`, `de`, `in` | Choose the United States, United Kingdom, Germany or India Glassdoor host. |
| `location` | Location | string | — | Location filter (e.g. Austin, TX). Leave empty for nationwide; the literal "United States" is treated as nationwide and not sent as a locKeyword filter. |
| `jobTitle` | Job title filter | string | default `""` | Request a job-title filter for salaries where available. Employer-wide salary statistics may still be returned. |
| `maxPages` | Maximum pages | integer | default `1`; 1–10 | Maximum pages to try, from 1 to 10. Job searches stop on repeated or heavily overlapping results; additional review pages may repeat the same content. |
| `enrichDetails` | Enrich job details | boolean | default `true` | Add available job descriptions, pay details and employer information to search rows. Enabled by default; missing details do not remove the search row. |
| `easyApply` | Easy Apply only | boolean | default `false` | Request jobs with the Easy Apply filter. This does not submit an application. |
| `remote` | Remote only | boolean | default `false` | Request remote jobs in the selected market. |
| `seniority` | Seniority | string | default `""`; one of ``, `senior`, `junior`, `lead`, `staff`, `principal` | Request jobs at the selected seniority level. Leave empty for no seniority filter. |
| `sortBy` | Sort | string | default `""` | Optional Glassdoor sorting value, such as DD for date. Leave empty to use the source ordering. |
| `domain` | Domain override | string | default `""` | Optional supported Glassdoor host, such as www.glassdoor.co.uk. Overrides the market selection. |
| `includeRaw` | Include source fragments | boolean | default `false` | Attach additional source fragments in the raw field. Disabled by default. |
| `failover` | Retry temporary failures | boolean | default `true` | Retry eligible temporary collection failures. A retry does not guarantee that an unavailable page will return data. |
| `workerBaseUrl` | Developer testing URL | string | default `""` | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keyword": "software engineer",
  "location": "Austin, TX",
  "maxResults": 3
}
```

**Example input**

```json
{
  "jobListingIds": [
    "1010204489922"
  ],
  "maxResults": 1
}
```

**Example input**

```json
{
  "channel": "company",
  "employerId": "9079",
  "companyName": "Google",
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
| `phones` | array \| null | Phones | Employer phone entries with value, type and optional e164 fields. Usually empty for guest-visible content; an empty list does not mean no phone number exists. |
| `emails` | array \| null | Emails | Employer email entries with value and type fields. Usually empty for guest-visible content; an empty list does not mean no email address exists. |
| `address` | object \| null | Address | Available address fields, often limited to city or region. Street, unit and postal code remain empty when unavailable. |
| `geo` | object \| null | Geo | Latitude and longitude when shown for a job or office location. |
| `person` | object \| null | Person | Published executive name and role when available. Review-author role labels are not treated as executive or recruiter identities. |
| `org` | object \| null | Organization | Employer name and identifier associated with the row. |
| `web` | object \| null | Web | Employer website and social accounts when shown. Glassdoor platform accounts are excluded. |
| `leadSource` | string \| null | Lead source | Where the contact or employer information was found, such as search, detail or entity. |
| `leadReveal` | string \| null | Lead reveal | Availability of contact information, such as visible, gated or absent. |
| `leadAbsences` | object \| null | Lead absences | Reasons why individual contact fields are empty, indicating whether a field was not extracted, had restricted access, or was not verified; they do not prove that the information does not exist. |
| `billable` | boolean \| null | Billable | Whether the row represents a countable entity. Individual rows and aggregates share the delivery limit; benefit categories are separate rows and general FAQ entries are not interview rows. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/glassdoor-jobs.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `dataType` | job_detail | job_detail | job_detail |
| `jobListingId` | 1010164703230 | 1010326456896 | 1010296053315 |
| `listingId` | 1010164703230 | 1010326456896 | 1010296053315 |
| `title` | Senior, Indirect Tax Technology - Global Trade Analytics | Consultant Risk and Forensics - Data Management | Business Analyst, Functional Transformation |
| `name` | Senior, Indirect Tax Technology - Global Trade Analytics | Consultant Risk and Forensics - Data Management | Business Analyst, Functional Transformation |
| `type` | job | job | job |
| `status` | open | open | open |
| `country` | United States | United States | United States |
| `authority` | glassdoor.com | glassdoor.com | glassdoor.com |
| `source` | glassdoor.com | glassdoor.com | glassdoor.com |
| `brand` | glassdoor | glassdoor | glassdoor |
| `channel` | jobs | jobs | jobs |
| `market` | us | us | us |
| `url` | https://www.glassdoor.com/job-listing/senior-indirect-tax-technology-global-tra… | https://www.glassdoor.com/job-listing/consultant-risk-and-forensics-data-manage… | https://www.glassdoor.com/job-listing/business-analyst-functional-transformatio… |
| `listingUrl` | https://www.glassdoor.com/job-listing/senior-indirect-tax-technology-global-tra… | https://www.glassdoor.com/job-listing/consultant-risk-and-forensics-data-manage… | https://www.glassdoor.com/job-listing/business-analyst-functional-transformatio… |
| `easyApply` | false | false | false |
| `employer` | {"id":"2763","name":"Deloitte","rating":3.7,"logo":"https://media.glassdoor.com… | {"id":"2763","name":"Deloitte","rating":3.7,"logo":"https://media.glassdoor.com… | {"id":"2763","name":"Deloitte","rating":3.7,"logo":"https://media.glassdoor.com… |
| `location` | {"name":"New York, NY","locality":"New York","region":"NY","country":"United St… | {"name":"New York, NY","locality":"New York","region":"NY","country":"United St… | {"name":"New York, NY","locality":"New York","region":"NY","country":"United St… |
| `pay` | {"display":"$87K - $177K (Employer provided)","currency":"USD","min":87000,"max… | {"display":"$87K - $171K (Employer provided)","currency":"USD","min":87000,"max… | {"display":"$83K - $163K (Employer provided)","currency":"USD","min":83000,"max… |
| `descriptionSnippet` | Supporting trade technology strategy and enablement efforts, including current-… | Contribute to initiatives that strengthen the practice's tools, methods, and ca… | Analyze current-state processes, identify pain points, and translate business n… |
| `postedAge` |  |  |  |
| `ageInDays` |  |  |  |
| `indeedJobAttribute` |  |  |  |
| `query` | data analyst | data analyst | data analyst |
| `locationQuery` | New York, NY | New York, NY | New York, NY |
| `sourceUrl` | https://www.glassdoor.com/Job/index.htm?jl=1010164703230 | https://www.glassdoor.com/Job/index.htm?jl=1010326456896 | https://www.glassdoor.com/Job/index.htm?jl=1010296053315 |
| `scrapedAt` | 2026-11-27T01:14:24.232187+00:00 | 2026-11-27T01:14:24.232187+00:00 | 2026-11-27T01:14:24.232187+00:00 |
| `contentDepth` | guest_preview | guest_preview | guest_preview |
| `acquisitionPath` | patchright_chrome_base | patchright_chrome_base | patchright_chrome_base |
| `canonicalUrl` | https://www.glassdoor.com/job-listing/senior-indirect-tax-technology-global-tra… | https://www.glassdoor.com/job-listing/consultant-risk-and-forensics-data-manage… | https://www.glassdoor.com/job-listing/business-analyst-functional-transformatio… |
| `detailSource` | serp_pane | serp_pane | serp_pane |
| `descriptionHtml` | <div>Do you enjoy providing powerful business solutions to some of the world's … | <div><b>Consultant Risk and Forensics - Data Management </b><br/> <br/> Our Del… | <div>Our Deloitte Customer team empowers organizations to build deeper relation… |
| `description` | Do you enjoy providing powerful business solutions to some of the world's most … | Consultant Risk and Forensics - Data Management Our Deloitte Regulatory, Risk &… | Our Deloitte Customer team empowers organizations to build deeper relationships… |
| `address` | {"street":null,"unit":null,"locality":"New York","region":"NY","postalCode":nul… | {"street":null,"unit":null,"locality":"New York","region":"NY","postalCode":nul… | {"street":null,"unit":null,"locality":"New York","region":"NY","postalCode":nul… |
| `geo` | {"lat":null,"lng":null} | {"lat":null,"lng":null} | {"lat":null,"lng":null} |
| `org` | {"name":"Deloitte","id":"2763"} | {"name":"Deloitte","id":"2763"} | {"name":"Deloitte","id":"2763"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | detail | detail | detail |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_extracted (no verifiable contact phone was parsed for this row; … | {"phones":"not_extracted (no verifiable contact phone was parsed for this row; … | {"phones":"not_extracted (no verifiable contact phone was parsed for this row; … |

Posting age can be empty in your file; pay descriptions follow what Glassdoor publishes.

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
Use the OpenData MCP server to collect Glassdoor jobs data. Request: Job title, skill or company: data analyst; City or state: New York, NY; Glassdoor country site: United States. Return up to 20 rows (one row per entity) as a table with these columns: dataType, jobListingId, listingId, title, name, type, status, country, authority, source. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Glassdoor jobs (40 columns, one row per entity). Compare pay ranges for similar job titles in the same city. Filter by employer to review a company’s open jobs. Count jobs that offer Easy Apply to compare application options. Use only the values in the file and point out empty columns instead of guessing. Note: Posting age can be empty in your file; pay descriptions follow what Glassdoor publishes.
```

## n8n, Clay and Make

All three run `lentic_clockss/glassdoor-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~glassdoor-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "software engineer", "location": "Austin, TX", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/glassdoor-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/glassdoor-scraper",
  "input": {
    "keyword": "{{Job keyword}}",
    "location": "Austin, TX",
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

### How much does it cost to scrape Glassdoor?

The Actor uses pay-per-event pricing. Platform usage is included in these prices.

| Apify plan | Start event | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.002 | $2.00 |
| Starter | $0.005 | $0.0018 | $1.80 |
| Scale | $0.005 | $0.0016 | $1.60 |
| Business | $0.005 | $0.0014 | $1.40 |

Start events are charged per GB of allocated memory, with a minimum of one event. The default 512 MB run therefore costs $0.005 to start. Platinum and Diamond use the Business row price.

- `maxResults` applies to each search, employer target, detail URL or job ID. Its default is 70 and its supported range is 1–200. Requesting more does not guarantee more available rows.
- Free-plan runs are capped at 200 rows across the run, with 10 runs of this Actor in total. These are developer-set limits.
- The whole run stops at your **Maximum cost per run** (`maxTotalChargeUsd` in the API).
- The Apify Free plan includes **$5.00** in monthly usage credit (about **2,499 rows** at `$0.002` per row across Free-plan runs capped at 200 rows per run).

Example: 3 delivered rows on the Free plan at default memory cost `3 × $0.002 + $0.005 = $0.011`.

### Limitations

- Coverage is the United States, United Kingdom, Germany and India; the United States is the default, and an empty city searches the whole country.
- Company overviews, employee reviews, salary bands and interview feedback are not included.
- There are no remote-only, seniority, sort or posting-age filters on the form; the city must belong to the chosen country.
- Lists do not click Show more, so split larger searches by city; orders run from 1 to 100,000 rows.

- Supported hosts cover only the US, UK, Germany and India; availability varies by market and channel.
- One keyword or employer per run; arrays are supported for job URLs and IDs, not multiple search phrases.
- Unavailable pages can produce partial results or a failure.
- Salary statistics may describe the employer rather than the requested job title.
- No signed-in content, job applications or review submissions. Descriptions, contact fields and exact addresses are not guaranteed.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Glassdoor jobs file?**

Each row describes one job, with its title, description, employer and location. You can compare employer ratings and published pay ranges, see whether Easy Apply is available and follow the job link. Pay may be employer-provided or a Glassdoor estimate. Posting age can be empty when it is not published. The sample on this page shows the exact column names.

**What do I enter to order Glassdoor jobs, and which filters can I use?**

Job title, skill or company is required, for example product manager; City or state, such as San Francisco, CA, is optional, and without it jobs come from the whole country. There is no remote-only or posting-age filter, but you can filter by posting age in the sheet when it is available. Under Glassdoor country site you can pick United States, United Kingdom, Germany or India, and you can tick Easy Apply jobs only; seniority and sort order are not offered.

**Which countries does the Glassdoor data cover, and are reviews included?**

Public guest pages of the Glassdoor sites for the United States, United Kingdom, Germany and India are covered. The file is about job postings; company overviews, employee reviews, salary bands and interview feedback are not part of it. Lists do not click Show more, so split large orders by city. Orders run from 1 to 100,000 rows.

**Can I check one employer's Glassdoor rating and open jobs?**

Yes. Enter the company name as Job title, skill or company, with a location if you like. The job rows give employer ratings, published pay ranges and open titles, so you can see what the company is hiring for and how employees rate it. Company overviews, reviews and salary bands are not part of this file.

**How long does a Glassdoor jobs order take?**

Most Glassdoor orders arrive within 24–48 hours of payment and at the latest 72 hours after it. Postings, ratings and published pay ranges are read from public Glassdoor pages after you order, so any posting age counts from that day and can be empty. If your search returns fewer postings than the rows you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Glassdoor?**

Public accessibility is not permission for every use. Check Glassdoor's terms and data-protection law; personal data needs a lawful basis.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

Set maxResults from 1–200 per input; actual results depend on content, page limits and your cost cap.

**Why are some fields empty?**

Guest pages do not show every description, salary, rating or contact field; empty phone or email lists do not prove the employer has no contact details.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes; earlier runs returned Chinese labels, and the table maps each to its new code. stands for the Chinese note now written in English. Search rows have leadSource search . Field Earlier label (JSON-escaped) New value phones , emails , address "\u672a\u63d0\u53d6\uff08 \uff09" not_extracted ( ) , e.g. not_extracted (no verifiable contact email was parsed for this row) for emails geo and web on search rows "\u672a\u9a8c\u8bc1\uff08 \uff09" not_on_list_page ( ) , e.g. not_on_list_page (search card shows the city only) for geo geo and web on other rows, socials , org , and person on company_overview rows "\u672a\u9a8c\u8bc1\uff08 \uff09" not_verified ( ) , e.g. not_verified (this row has no employer name) for org person on other rows "\u672c\u7ad9\u65e0\uff1a " not_verified (recon: recruiters not shown on guest pages; a Reviews Person.name is a role label; not checked per row) overviewGate "\u95f8\u95e8\u9501\uff08 \uff09" gated (/Overview/ answers Security-403; this row takes employer-profile fields from the Reviews page) faq "\u975einterview\u5b9e\u4f53\uff08 \uff09" not_queried (not an interview record: FAQPage JSON-LD Q&A; billable=false) Rows with the earlier person recruiter label also carried person not_present in quality.missingFields and a Chinese quality.evidence note; new rows have neither.

**How do I search jobs by location?**

Set keyword , location and market ; add remote or easyApply if needed. Leaving location empty searches nationwide in the chosen market.

**Why preserve companyName casing?**

Company names are used in Glassdoor page URLs; keep the source spelling and casing, or supply a current company URL.

## Related jobs & talent sources

- [Bayt Job Postings | Company, City & Salary Text](bayt-com.md)
- [Fiverr Gigs & Service Pricing](fiverr-com.md)
- [Freelancer.com Projects & Bid Activity](freelancer-com.md)
- [Indeed Jobs & Salary Research | 60+ Country Sites](indeed-com.md)
- [LinkedIn Jobs & Hiring Signals | 45+ Markets](linkedin-com.md)
- [SEEK Job Listings | Salary Labels, Companies & Dates](seek-com.md)
- [Upwork Jobs & Freelance Demand](upwork-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
