# Bayt Job Postings | Company, City & Salary Text

**Bayt 招聘职位｜公司、城市与薪资文本**

Jobs & talent / 招聘 · Source: bayt.com · Full web page: [https://kaneliu120.github.io/datasets/bayt-com/](https://kaneliu120.github.io/datasets/bayt-com/)

Public Bayt job postings for the role and Middle East, North African or South Asian country you name, one posting per row with employer, city and salary where shown, delivered as a CSV file.

| | |
|---|---|
| Coverage | Bayt.com job listings, full job descriptions, company profiles and regional locations across the Middle East, one row per entity. |
| Collection modes | Auto (infer from the fields you fill) (`auto`), Job search (`jobs`), Job pages (IDs or URLs) (`jobDetails`), Company profile and optional jobs (`company`), Countries and cities (`locations`), All-jobs search (`allJobs`) |
| Row contract | 1 row = 1 entity. Each row is one public Bayt job posting, with employer details and disclosed pay to compare openings. |
| Output fields | 119 documented; free sample has 61 columns, collected 2026-11-26 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/bayt-jobs-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/bayt-jobs-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/bayt-jobs-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/bayt-jobs-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/bayt-com/openapi.json) |
| Apify Store | [Apify Actor bayt-scraper](https://apify.com/lentic_clockss/bayt-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/bayt-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Jobs and Talent Data team)](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/bayt-middle-east-jobs-and-companies) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-bayt-com.opendata.best/s/bayt-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source bayt-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/bayt-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/bayt-jobs-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/bayt-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/bayt-com/](https://kaneliu120.github.io/datasets/bayt-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/bayt-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/bayt-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per job posting, read from public Bayt search results. You can compare openings for your chosen role and country.

You can see the role, employer and city, with job summaries and experience requirements. Posting dates and listing links help you review recent openings. Salary text keeps the employer's wording and stays empty when pay is not disclosed.

The 15 country sites cover United Arab Emirates, Saudi Arabia, Qatar, Kuwait, Oman, Bahrain, Egypt, Jordan, Lebanon, Iraq, Morocco, Algeria, Tunisia, Pakistan and India.

### What the file contains

- **Jobs and employers.** You get job titles, employer names and brief job summaries, with career level and experience requirements if listed.
- **Locations and pay.** You can compare cities and countries, with salary text as published by the employer and empty when pay is not disclosed.
- **Dates and job links.** You get posting dates and links to the job and company pages, with job numbers to match postings across searches.

### What does Bayt Scraper do?

Bayt Scraper collects job and employer information from Bayt.com. Use it to compare hiring activity, track vacancies or build a shortlist of roles. Markets include the UAE, Saudi Arabia, Egypt, Qatar, Kuwait and other countries listed on Bayt; availability depends on the source.

- **Job search**: search with `keyword`, `country`, `city` and optional filters.
- **Job pages**: supply `jobIds` to read specific jobs in full.
- **Company**: supply `companyUrl` for one employer profile.
- **Locations**: select `locations` to list countries, or a country's cities, with job counts.
- **All jobs**: select `allJobs` for broader searches and continuation with `cursor`, subject to coverage and row limits.
- **Company open-job rows**: `includeCompanyJobs` is off by default. Each added job is a separate row, billed at the same price as the company row.

### What data can you extract from Bayt?

Fields depend on the row type and what Bayt publishes. Missing values remain empty or `null`.

#### Job rows (`dataType`: `job`)

| Field | Description | Example |
| --- | --- | --- |
| `jobId` | Bayt job identifier | `5488783` |
| `title` | Job title | `Software Engineer` |
| `listingUrl` | Job page link | `https://www.bayt.com/en/uae/jobs/software-engineer-5488783/` |
| `company` | Employer name, unless confidential | `Example Company` |
| `companyUrl` | Employer's Bayt page | `https://www.bayt.com/en/company/al-futtaim-1661592/` |
| `location` | Displayed job location | `Dubai, UAE` |
| `countryCode` | Country code | `AE` |
| `salaryDisplay` | Published salary range | `AED 5,000 - 7,000` |
| `careerLevel` | Career level | `Mid Career` |
| `experienceYears` | Minimum and maximum experience | `{"min": 2, "max": 5}` |
| `workplace` | Work arrangement | `on-site` |
| `postedAt` | Posting timestamp | `2026-10-20T09:00:00+00:00` |

#### Full job rows (`dataType`: `job_detail`)

Full pages add these fields to job information where available. Reading a full page enriches the same row; it does not create a second billed row.

| Field | Description | Example |
| --- | --- | --- |
| `description` | Full job description as text | `Develop and maintain applications.` |
| `skills` | Published skills and requirements | `Python and SQL` |
| `aiSummary` | Summary supplied by Bayt, if present | `null` |
| `employmentType` | Employment arrangement | `Full Time Employee` |
| `monthlySalaryRange` | Salary text from the job page | `null` |
| `vacancies` | Published vacancy count as text | `1` |

#### Company rows (`dataType`: `company`)

| Field | Description | Example |
| --- | --- | --- |
| `name` | Company name | `Example Company` |
| `groupId` | Bayt employer identifier | `1661592` |
| `website` | Website with `includeCompanyPage` | `https://example.com` |
| `about` | Company introduction with `includeCompanyPage` | `Example company description.` |
| `employees` | Up to 50 listed employees; part of the company row | `[{"name": "Jane Doe", "title": "Recruiter", "profileUrl": null}]` |
| `openJobs` | Job count when `includeCompanyJobs` is enabled | `12` |
| `leadAbsences` | Reasons contact fields are empty | `{"geo": "Not on this site: Bayt gives no coordinates."}` |

#### Location rows (`dataType`: `location`)

| Field | Description | Example |
| --- | --- | --- |
| `type` | Country or city | `city` |
| `name` | Place name | `Dubai` |
| `locationId` | Bayt location identifier | `ae,4,0` |
| `jobsCount` | Listed job count, not rows delivered | `120` |
| `jobsCountedAt` | When the count was recorded | `2026-10-20T09:00:00+00:00` |

### How to scrape Bayt

1. Open Bayt Scraper in Apify Console. A free Apify account is enough to try it.
2. Fill a target such as `keyword`, `jobIds` or `companyUrl`.
3. Set `maxResults` to `5` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read it through the Apify API.

Empty input `{}` starts an example search for `software engineer` in `uae`, limited to 3 rows. This is a normal priced run, not a free preview. The form prefills use the same example. Explicit `jobs`, `locations` and `allJobs` modes do not trigger the example just because their target fields are empty.

With `mode` set to `auto`, filling one target selects the matching mode. Job IDs take priority over a company; a company takes priority over a keyword or place. Check `INPUT_REPORT` for ignored fields and inferred choices.

#### Job search

Enter a title or skill in `keyword`. Add `country` before using `city`. In explicit `jobs` mode, an empty keyword means all jobs and an empty country means all countries. Enable `enrichDetails` for full pages.

#### Job pages

Put Bayt job IDs or job links in `jobIds`. Each available job produces one full job row. Closed or missing IDs can return no row. `includeSimilarJobs` adds related IDs inside each row, not separate job rows.

#### Company

Enter a Bayt company link or numeric ID in `companyUrl`. Enable `includeCompanyPage` for its website, about text, followers and listed employees. Enable `includeCompanyJobs` separately for job rows; with `maxResults: 5`, the company and its jobs share five rows.

#### Locations

Set `mode` to `locations`. Leave `country` empty for countries, or fill it for cities in that country. Check `jobsCountedAt`: some country counts were recorded earlier, rather than during this run.

#### All jobs

Set `mode` to `allJobs`, optionally narrowing by country or filters. When `RUN_SUMMARY.nextCursor` is present, send it as `cursor` in another run with the same search input. This mode can reach beyond one search's window, but does not guarantee every matching job.

### What you can do with it

- Sort by posting date to put recent openings first.
- Count jobs by employer to see which companies are hiring.
- Filter for jobs with disclosed pay to compare salary text.

### Why use this Bayt scraper?

- **Pay per delivered row.** Job, company and location rows have the same price.
- **Optional detail without duplicate rows.** Full job pages enrich existing rows; listed employees remain company attributes and are not billed separately.
- **Useful partial results.** If some job pages cannot be read, successfully read rows can still be returned with warnings. A hard stop before delivery is not guaranteed to preserve undelivered rows.
- **Explainable empty fields.** Missing salary and employer details are not invented; `leadAbsences` explains unavailable contact information.
- **Several IDs per run.** `jobIds` accepts multiple jobs. `keyword` accepts one search string, not separate keyword searches.
- **No proxy setup.** You do not need to set up proxies, supply cookies or provide a Bayt account.
- **Partial results:** a run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue.

## 中文说明

每条是一个 Bayt 公开招聘职位，含雇主详情和已公开的薪资，便于比较职位。填写“职位名称或技能”和“国家”，还可选择“城市”“发布时间范围”和“排序方式”。

你会得到一份文件，每条对应一个招聘职位，来自 Bayt 公开搜索结果。你可以比较所选职位和国家的招聘机会。

你可以查看职位、雇主和城市，以及职位概要和经验要求。发布日期和职位链接便于查看近期的招聘机会。薪资文字保留雇主的原话，未披露薪资时保持为空。

15 个国家站覆盖阿联酋、沙特阿拉伯、卡塔尔、科威特、阿曼、巴林、埃及、约旦、黎巴嫩、伊拉克、摩洛哥、阿尔及利亚、突尼斯、巴基斯坦和印度。

- **职位与雇主**：你会得到职位名称、雇主名称和简短的职位概要，以及页面列出的职级和经验要求。
- **地点与薪资**：你可以比较城市和国家，薪资文字按雇主发布的原文提供，未披露薪资时保持为空。
- **日期与职位链接**：你会得到发布日期、职位和公司页面链接，以及可用于对应不同搜索中同一职位的编号。

**用法**

- 按发布日期排序，把近期发布的职位放在前面。
- 按雇主统计职位数，查看哪些公司在招聘。
- 筛选已披露薪资的职位，比较薪资文字。

**限制**

- 仅覆盖表单中的 15 个国家站；若城市不在所选国家列出的城市中，则不会返回任何记录。
- 不含私密简历和仅登录账户可见的信息，也不代你投递申请或向雇主发送消息。
- 每次搜索可选 1 至 10,000 条；筛选范围较窄时，匹配结果可能更少。

## Input parameters

All 18 parameters of the Apify Actor `lentic_clockss/bayt-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `mode` | What to scrape | string | default `"auto"`; one of `auto`, `jobs`, `jobDetails`, `company`, `locations`, `allJobs` | Choose job search, specific job pages, a company profile, locations or all-jobs search. Auto selects a mode from your target fields; empty input starts the three-row example. |
| `keyword` | Keyword | string | — | One job title, skill or company search, such as accountant. Leave empty in an explicit jobs or allJobs search to include all matching jobs. |
| `country` | Country | string | — | Country name, code or Bayt slug, such as uae, saudi-arabia or egypt. Leave empty in an explicit search mode for all countries. |
| `city` | City | string | — | City within the country you selected, such as Dubai or Riyadh. Use locations mode with that country to find city names. |
| `jobIds` | Job IDs or URLs | array | — | Bayt job IDs or job URLs to read in full. Auto selects jobDetails when this field is filled. |
| `companyUrl` | Company link or ID | string | — | A Bayt company URL, such as https://www.bayt.com/en/company/al-futtaim-1661592/, or its numeric ID. Auto selects company mode when this is the highest-priority target. |
| `maxResults` | Max results per input | integer | default `70`; 1–100000 | Maximum rows per input, including the company row and any requested job rows; default 70, capped at 5,000 outside allJobs and 100,000 in allJobs. The maximum run cost also applies; Free-plan users have up to 200 rows per run and 10 runs of this Actor. |
| `dateInterval` | Posted within | string | default `""`; one of ``, `24h`, `7d`, `30d` | Limit jobs to those posted or updated within the last 24 hours, 7 days or 30 days. Leave empty for any time. |
| `remote` | Remote jobs only | boolean | default `false` | Apply Bayt's remote-work filter to searches. |
| `careerLevel` | Career level | string | default `""`; one of ``, `student`, `graduate`, `entry`, `mid`, `management`, `director`, `executive` | Filter jobs by the career level shown by Bayt. Leave empty for any level. |
| `employmentType` | Employment type | string | default `""`; one of ``, `full time`, `part time`, `contractor`, `temporary`, `internship`, `freelance` | Filter jobs by employment arrangement, such as full time, part time or freelance. Leave empty for any type. |
| `sortBy` | Sort | string | default `"relevance"`; one of `relevance`, `date` | Use Bayt relevance order or show the newest jobs first. All-jobs searches read each group newest first. |
| `enrichDetails` | Read full job pages | boolean | default `false` | Add full descriptions, skills and other available job-page fields to matching job rows. This enriches the same rows without a separate row charge. |
| `enrichLimit` | Job pages to read | integer | default `30`; 0–300 | Maximum matching jobs to enrich with full-page fields, from 0 to 300 and no more than maxResults. Used when enrichDetails is enabled. |
| `includeSimilarJobs` | Similar job IDs | boolean | default `false` | In jobDetails mode, include IDs of similar jobs when Bayt supplies them. These IDs remain inside the job row. |
| `includeCompanyJobs` | Company's open jobs | boolean | default `false` | In company mode, add open jobs after the company row. Each job is separately billed and shares the company input row limit. |
| `includeCompanyPage` | Company website and employees | boolean | default `false` | In company mode, add the website, introduction, followers and up to 50 listed employees from the public company page when available. Employees remain part of the company row and are not billed separately. |
| `cursor` | Continue from (cursor) | string | default `""` | Continue an allJobs search using RUN_SUMMARY.nextCursor from an earlier run with the same search input. Leave empty to start from the beginning. |

### Example input

**Example input**

```json
{
  "keyword": "accountant",
  "country": "uae",
  "city": "Dubai",
  "dateInterval": "7d",
  "maxResults": 5
}
```

**Example input**

```json
{
  "mode": "jobDetails",
  "jobIds": [
    "5488783"
  ],
  "maxResults": 1
}
```

**Example input**

```json
{
  "companyUrl": "https://www.bayt.com/en/company/al-futtaim-1661592/",
  "includeCompanyJobs": true,
  "includeCompanyPage": true,
  "maxResults": 5
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `name` | string |  | Job title, company name or location name, depending on the row type. |
| `type` | string |  | Entity represented by the row: job, company, country or city. |
| `dataType` | string |  | Row detail level: job for a search result, job_detail for a full job page, company or location. |
| `channel` | string |  | The kind of collection that returned the row: jobs, company or locations. |
| `status` | string |  | Status label: open for a job, active for a company or listed for a location. |
| `country` | string |  | Country associated with the job, company or location. Empty when it cannot be determined; company rows can gain this value from the optional company page. |
| `countryCode` | string \| null |  | Uppercase country code, such as AE for the UAE. |
| `authority` | string |  | Source site: www.bayt.com. |
| `source` | string \| null |  | Source site, when included: www.bayt.com. |
| `scrapedAt` | string \| null |  | Date and time when this row was collected, in ISO format. |
| `contentDepth` | string \| null |  | Whether the row comes from a job search, a full job page or a company profile. |
| `title` | string \| null |  | Job title as published by Bayt. |
| `company` | string \| null |  | Employer name, or null when the job hides the employer. |
| `companyId` | string \| null |  | Bayt company identifier, when available. |
| `groupId` | string \| null |  | Bayt employer group identifier used to identify the company across job and company rows. |
| `profileId` | string \| null |  | Bayt employer profile identifier, when supplied. |
| `jobId` | string \| null |  | Bayt job identifier, returned as text. |
| `listingId` | string \| null |  | The jobId on job rows or groupId on company rows. |
| `locationId` | string \| null |  | Bayt location identifier: a country code or a city identifier such as ae,4,0. |
| `regionId` | string \| null |  | Bayt region identifier associated with the job, when available. |
| `location` | string \| null |  | Displayed job or company location, such as Dubai, UAE. Company locations require the optional company page. |
| `city` | string \| null |  | City where the job is located, when supplied or identifiable from its location. |
| `area` | string \| null |  | Area name when supplied by Bayt; otherwise null. |
| `companyUrl` | string \| null |  | Link to the employer profile on Bayt. |
| `companyLogo` | string \| null |  | Employer logo URL, when available. |
| `listingUrl` | string \| null |  | Link to the job page, company profile or location job listings represented by the row. |
| `url` | string \| null |  | The same link as listingUrl, when included. |
| `salaryDisplay` | string \| null |  | Salary range displayed by Bayt. Null when no salary is specified. |
| `salaryRangeId` | string \| null |  | Bayt salary-range identifier, when supplied. |
| `salaryCurrencyId` | string \| null |  | Bayt salary-currency identifier, when supplied. |
| `monthlySalaryRange` | string \| null |  | Salary text shown on a full job page, when available. |
| `careerLevel` | string \| null |  | Published career level, or null when unspecified. |
| `careerLevelId` | string \| null |  | Bayt career-level identifier, when available. |
| `experienceYears` | object \| null |  | Minimum and maximum required experience in years. Either bound may be null. |
| `employmentType` | string \| null |  | Employment arrangement shown on a full job page, such as full time or contract. |
| `jobRole` | string \| null |  | Job role shown on a full job page. |
| `workplace` | string \| null |  | Work arrangement: on-site, remote or hybrid, when available. |
| `summary` | string \| null |  | Short English description supplied by Bayt. |
| `summaryAr` | string \| null |  | Short Arabic description supplied by Bayt, when available. |
| `descriptionSnippet` | string \| null |  | Short job-description excerpt with extra whitespace removed. |
| `description` | string \| null |  | Full job description as plain text, when the job page is read. |
| `descriptionHtml` | string \| null |  | Full job description with its original HTML formatting. |
| `skills` | string \| null |  | Skills and requirements from the full job page as plain text. |
| `aiSummary` | string \| null |  | AI summary published by Bayt, when the full job page includes one. |
| `postedAt` | string \| null |  | Job posting timestamp in ISO format, when available from the search result. |
| `postedDate` | string \| null |  | Posting date text as displayed on the full job page. |
| `postedDateTimeZone` | string \| null |  | Timezone basis of postedDate: 'naive' because Bayt serves it without an offset; not assumed local or UTC. |
| `closesIn` | string \| null |  | Closing-time text as displayed on the full job page. |
| `citizenship` | string \| null |  | Citizenship label supplied with the job, when available. |
| `citizenshipId` | string \| null |  | Bayt citizenship identifier associated with the job, when supplied. |
| `occupationId` | string \| null |  | Occupation identifier supplied by Bayt, or null when absent. |
| `gstId` | string \| null |  | Bayt internal job/group tracking identifier, when supplied. |
| `bccId` | string \| null |  | Bayt internal listing identifier, when supplied. |
| `rankWeight` | integer \| number \| null |  | Bayt sort weight for the listing, when supplied. |
| `submissionCount` | integer \| null |  | Number of applications Bayt reports for the job, when supplied. |
| `managesOthers` | boolean \| null |  | Whether Bayt marks the job as managing other staff. |
| `titleTranslated` | string \| null |  | Bayt-translated job title, when supplied. |
| `descriptionTranslated` | string \| null |  | Bayt-translated job description as plain text, when supplied. |
| `summaryTranslated` | string \| null |  | Bayt-translated short description as plain text, when supplied. |
| `descriptionText` | string \| null |  | Plain-text version of the job description snippet, when supplied. |
| `employerLogo` | string \| null |  | Employer logo filename/URL on the search card, when supplied. |
| `hasAiSummary` | boolean \| null |  | Whether the full job page includes an AI summary. |
| `expirationLabel` | string \| null |  | Expiry state label on the full job page. |
| `hasExternalApply` | boolean \| null |  | Whether the full job page offers an external application link. |
| `workFromHome` | boolean \| null |  | Whether the full job page marks the job as work-from-home. |
| `jobStage` | string \| null |  | Bayt job-stage identifier on the full job page. |
| `dynamicLink` | string \| null |  | Bayt short dynamic link for the job. |
| `similarJobsUrl` | string \| null |  | Search URL for similar jobs supplied on the full job page. |
| `criteriaId` | string \| null |  | Bayt criteria identifier on the full job page. |
| `hasJobAlert` | boolean \| null |  | Whether a job alert is configured for this job. |
| `jobAlertLimitReached` | boolean \| null |  | Whether the job-alert limit was reached. |
| `posterProfileId` | string \| null |  | Poster profile identifier on the full job page (profile_id). |
| `hrUserId` | string \| null |  | HR user identifier on the full job page. |
| `posterUserId` | string \| null |  | Posting user identifier on the full job page. |
| `recruiterName` | string \| null |  | Recruiter first name on the full job page, when public. |
| `showFeedback` | boolean \| null |  | Whether the full job page enables the feedback widget. |
| `showTranslationToggle` | boolean \| null |  | Whether the full job page offers a translation toggle. |
| `companyCover` | string \| null |  | Company cover image URL on the full job page or company profile. |
| `companyTypeId` | string \| null |  | Bayt company-type identifier for the employer. |
| `companyPageLink` | string \| null |  | Employer page link supplied on the full job page. |
| `preferredNationality` | string \| null |  | Nationality preference published on the full job page, when present. |
| `major` | string \| null |  | Academic major specified on the full job page, when available. |
| `vacancies` | string \| null |  | Number of vacancies displayed on the full job page, returned as text. |
| `isExternal` | boolean \| null |  | Whether Bayt marks the job as external. |
| `isAggregated` | boolean \| null |  | Whether Bayt marks the job as aggregated from another source. |
| `isHighlighted` | boolean \| null |  | Whether Bayt highlights the job. |
| `isBranded` | boolean \| null |  | Whether Bayt marks the job or company as branded. |
| `employerProfileHidden` | boolean \| null |  | Whether the job hides its employer profile. |
| `confidential` | boolean \| null |  | Whether the full job page marks the employer as confidential. |
| `isFeatured` | boolean \| null |  | Whether the full job page marks the job as featured. |
| `externalApplyUrl` | string \| null |  | External application link supplied on the full job page, when present. |
| `isBlueCollar` | boolean \| null |  | Whether Bayt marks the job as a blue-collar role. |
| `companyIndustry` | string \| null |  | Employer industry shown on the full job page. |
| `companyType` | string \| null |  | Employer type shown on the full job page. |
| `companySize` | string \| null |  | Company size shown on the full job page or optional company page. |
| `companyLocation` | string \| null |  | Employer location shown on the full job page. |
| `companyAbout` | string \| null |  | Employer introduction shown on the full job page. |
| `similarJobIds` | array \| null |  | Similar job IDs supplied by Bayt when jobDetails mode uses includeSimilarJobs. These remain attributes of the job row. |
| `openJobs` | integer \| null |  | Company open-job count, when includeCompanyJobs is enabled and the search returns a count. This can exceed the number of job rows delivered. |
| `pageSections` | array \| null |  | Names of sections available in the company profile; this does not mean all section content was collected. |
| `hasWebsite` | boolean \| null |  | Whether the company profile indicates that a website exists. Enable includeCompanyPage to read the link. |
| `hiddenFromSearch` | boolean \| null |  | Whether Bayt marks the company profile as hidden from search. |
| `website` | string \| null |  | Company website link from the optional public company page. |
| `industry` | string \| null |  | Company industry from the optional public company page. |
| `followers` | string \| null |  | Company follower count displayed on the optional public company page, returned as text. |
| `about` | string \| null |  | Company introduction from the optional public company page. |
| `jobsCount` | integer \| null |  | Job count for the country or city, not the number of delivered rows. |
| `jobsCountedAt` | string \| null |  | Date and time when jobsCount was recorded. Some country counts can predate the run. |
| `phones` | array \| null | Phones | Empty on job and company rows: no employer phone numbers are returned. See leadAbsences for the reason. |
| `emails` | array \| null | Emails | Empty on job and company rows: no employer email addresses are returned. See leadAbsences for the reason. |
| `address` | object \| null | Address | City and country information only; street, unit and postal-code fields are empty. |
| `geo` | object \| null | Geo | Null on job and company rows because no coordinates are returned. |
| `person` | object \| null | Person | An HR or recruiting employee listed on the optional company page, when present. Job rows do not identify a recruiter. |
| `employees` | array \| null | Employees | Up to 50 employees listed on the public company page when includeCompanyPage is enabled. They are part of the company row, not separate rows and not billed separately. |
| `org` | object \| null | Organization | Employer name and identifier, when available. The identifier uses groupId, falling back to companyId. |
| `web` | object \| null | Web | Company website from the optional company page. No social links are returned. |
| `leadSource` | string \| null | Lead source | Where employer information was read: search, detail or entity for a company profile. |
| `leadReveal` | string \| null | Lead reveal | Whether employer identity is visible or absent, such as on a confidential job. |
| `leadAbsences` | object \| null | Lead absences | Reasons for missing contact information, keyed by field name. These distinguish unavailable data from an optional company page that was not read. |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/bayt-jobs-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `jobId` | 5512172 | 5511591 | 5511982 |
| `listingId` | 5512172 | 5511591 | 5511982 |
| `dataType` | job | job | job |
| `type` | job | job | job |
| `channel` | jobs | jobs | jobs |
| `title` | General Accountant – Beauty Salon | Accountant | Branch Accountant |
| `name` | General Accountant – Beauty Salon | Accountant | Branch Accountant |
| `company` | My style salon | JAZP GENERAL TRADING LLC | Al Futtaim Group |
| `companyId` | 2412029 | 2392413 | 560656 |
| `groupId` | 2330898 | 2311279 | 1661592 |
| `companyUrl` | https://www.bayt.com/en/company/my-style-salon-2330898/ | https://www.bayt.com/en/company/jazp-general-trading-llc-2311279/ | https://www.bayt.com/en/company/al-futtaim-group-1661592/ |
| `companyLogo` | https://secure.b8cdn.com/120x120/images/logo/98/2330898_logo_1795181803_n.png | https://secure.b8cdn.com/120x120/images/logo/79/2311279_logo_1795076621_n.png | https://secure.b8cdn.com/120x120/images/logo/92/1661592_logo_1567339898_n.png |
| `location` | Dubai, UAE | Dubai, UAE | Dubai, UAE |
| `city` | Dubai | Dubai | Dubai |
| `area` |  |  |  |
| `country` | UAE | UAE | UAE |
| `countryCode` | AE | AE | AE |
| `regionId` | 4 | 4 | 4 |
| `salaryDisplay` | AED 5,509 - AED 7,345 | AED 1,836 - AED 3,673 |  |
| `salaryRangeId` | 4 | 2 |  |
| `salaryCurrencyId` | 126 | 126 | 127 |
| `careerLevel` | Mid career | Entry level |  |
| `careerLevelId` | 2 | 1 |  |
| `experienceYears` | {"min":3,"max":5} | {"min":1,"max":0} |  |
| `workplace` | on-site | on-site | on-site |
| `summary` | Elevate your career as a General Accountant at a prestigious beauty salon in Du… | An exciting opportunity awaits an experienced Accountant in Dubai, UAE, with JA… | In a dynamic automotive environment, the Branch Accountant plays a crucial role… |
| `summaryAr` | ارتقِ بمسيرتك المهنية كمدير حسابات عام في صالون تجميل مرموق في دبي. تتطلب هذه ا… | تنتظر فرصة مثيرة محاسبًا متمرسًا في دبي، الإمارات العربية المتحدة، مع شركة جازب… | في بيئة سيارات ديناميكية، يلعب محاسب الفرع دورًا حيويًا في إدارة عمليات المالية… |
| `descriptionSnippet` | General Accountant – Beauty Salon Location: Nad Al Sheba 4, Dubai, UAE Salary: … | Accountant – Dubai, UAE Company: jazp.com Job Location: Dubai, United Arab Emir… | Overview Of The Role: The Branch Accountant supports day-to-day dealership fina… |
| `postedAt` | 2026-11-23T07:44:11Z | 2026-11-22T17:19:56Z | 2026-11-20T05:12:08Z |
| `citizenship` |  |  |  |
| `citizenshipId` | 9899 | 5560 | 9899 |
| `listingUrl` | https://www.bayt.com/en/uae/jobs/general-accountant-beauty-salon-5512172/ | https://www.bayt.com/en/uae/jobs/accountant-5511591/ | https://www.bayt.com/en/uae/jobs/branch-accountant-5511982/ |
| `url` | https://www.bayt.com/en/uae/jobs/general-accountant-beauty-salon-5512172/ | https://www.bayt.com/en/uae/jobs/accountant-5511591/ | https://www.bayt.com/en/uae/jobs/branch-accountant-5511982/ |
| `status` | open | open | open |
| `authority` | www.bayt.com | www.bayt.com | www.bayt.com |
| `source` | www.bayt.com | www.bayt.com | www.bayt.com |
| `contentDepth` | search | search | search |
| `scrapedAt` | 2026-11-26T00:06:03.773255+00:00 | 2026-11-26T00:06:03.773255+00:00 | 2026-11-26T00:06:03.773255+00:00 |
| `occupationId` |  |  |  |
| `gstId` | 636 | 636 | 636 |
| `bccId` | 0 | 0 | 0 |
| `rankWeight` | 100 | 100 | 100 |
| `submissionCount` |  |  |  |
| `managesOthers` | false | false | false |
| `titleTranslated` |  |  |  |
| `descriptionTranslated` |  |  |  |
| `summaryTranslated` |  |  |  |
| `isExternal` | true | true | false |
| `isAggregated` | false | false | false |
| `isHighlighted` | false | false | false |
| `isBranded` | false | false | false |
| `employerProfileHidden` | false | false | false |
| `employerLogo` | 2330898_logo_1795181803_n.png | 2311279_logo_1795076621_n.png | 1661592_logo_1567339898_n.png |
| `descriptionText` |  |  |  |
| `address` | {"street":null,"unit":null,"locality":"Dubai","region":null,"postalCode":null,"… | {"street":null,"unit":null,"locality":"Dubai","region":null,"postalCode":null,"… | {"street":null,"unit":null,"locality":"Dubai","region":null,"postalCode":null,"… |
| `geo` |  |  |  |
| `org` | {"name":"My style salon ","id":"2330898"} | {"name":"JAZP GENERAL TRADING LLC","id":"2311279"} | {"name":"Al Futtaim Group","id":"1661592"} |
| `web` | {"website":null,"socials":[]} | {"website":null,"socials":[]} | {"website":null,"socials":[]} |
| `leadSource` | search | search | search |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"Not on this site: Bayt publishes no employer phone or email; contact… | {"phones":"Not on this site: Bayt publishes no employer phone or email; contact… | {"phones":"Not on this site: Bayt publishes no employer phone or email; contact… |

Salary text stays empty when employers do not publish pay; private resumes and account-only information are excluded.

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
Use the OpenData MCP server to collect Bayt Job Postings data. Request: Job title or skill: accountant; Country: United Arab Emirates. Return up to 20 rows (one row per entity) as a table with these columns: jobId, listingId, dataType, type, channel, title, name, company, companyId, groupId. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Bayt Job Postings (61 columns, one row per entity). Sort by posting date to put recent openings first. Count jobs by employer to see which companies are hiring. Filter for jobs with disclosed pay to compare salary text. Use only the values in the file and point out empty columns instead of guessing. Note: Salary text stays empty when employers do not publish pay; private resumes and account-only information are excluded.
```

## n8n, Clay and Make

All three run `lentic_clockss/bayt-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~bayt-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "accountant", "country": "uae", "city": "Dubai", "dateInterval": "7d", "maxResults": 5}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/bayt-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/bayt-scraper",
  "input": {
    "keyword": "{{Keyword}}",
    "country": "uae",
    "city": "Dubai",
    "dateInterval": "7d",
    "maxResults": 5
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

### How much does it cost to scrape Bayt?

The Actor uses pay-per-event pricing. The start event costs **$0.005**, charged once per GB of run memory with a minimum of one event. At the default **512 MB**, one start costs **$0.005**. Platform usage is included in these prices.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.003 | $3.00 |
| Starter | $0.0027 | $2.70 |
| Scale | $0.0024 | $2.40 |
| Business | $0.0021 | $2.10 |
| Platinum | $0.0021 | $2.10 |
| Diamond | $0.0021 | $2.10 |

`maxResults` applies to each input: a search, company, location request or job ID/URL. Its default is 70, not a promise of 70 matches. Larger requests are collected in parts. All row types share the applicable allowance; adding company jobs does not add a separate allowance.

Free Apify plan runs are capped at **200 rows**, with **10 runs of this Actor** in total. Paid plans remove that run-count restriction, but row limits, source availability and your spending limit still apply. The whole run is capped by **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: one search delivering 5 rows on the Free plan at 512 MB costs `5 × $0.003 + $0.005 = $0.020`. A run with no rows has no row charge; it can still incur the start fee.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Coverage is limited to the 15 country sites in the form; a city not listed under the chosen country returns no rows.
- Private resumes and account-only information are excluded, and no applications or employer messages are sent for you.
- Each search allows 1 to 10,000 rows; narrow filters can return fewer matches.

- One Bayt search can expose only its first 10,000 matches. `allJobs` widens coverage, but some groups remain capped. Use `RUN_SUMMARY.coverage` rather than assuming a complete export.
- Job counts and pages change. Continuation across runs can repeat rows; deduplicate saved exports by `jobId`.
- City filtering needs a country. `UK` covers the two country codes Bayt uses, but country availability is not a fixed market count.
- Full descriptions, company-page attributes and similar-job IDs are optional and may be missing. `enrichLimit` allows at most 300 full-page enrichments.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Bayt jobs file?**

Each row describes a job, its employer and location, with a brief summary and experience requirements if listed. You get posting dates and listing links to review openings. Salary text keeps the employer's wording and stays empty when pay is not published. The sample on this page shows the exact column names.

**How do I search Bayt by role and country for an order?**

Enter the role in Job title or skill, for example marketing manager or civil engineer, and pick the Country, such as United Arab Emirates, Saudi Arabia or Qatar; a City is optional. You can also pick a Posted within window, such as Last 7 days, and an Order of results: Most relevant first or Newest first.

**Which countries does the Bayt job data cover, and why are salaries blank?**

It covers public Bayt job postings across the 15 country sites in the form: United Arab Emirates, Saudi Arabia, Qatar, Kuwait, Oman, Bahrain, Egypt, Jordan, Lebanon, Iraq, Morocco, Algeria, Tunisia, Pakistan and India. Many employers in the region do not publish pay, so salary text is often empty. Very narrow filters can return fewer rows than asked. No resumes or member data are collected and no applications are sent. An order can ask for 1 to 10,000 rows per search.

**How can I track marketing manager openings in the UAE on Bayt?**

Order the keyword marketing manager with United Arab Emirates as the country and pick a Posted within window, such as Last 7 days, to keep only recent ads. The file lists each opening with employer details, locations and listing links, so you can see which employers are hiring and in which cities. Placing the same order again later shows which postings are new since the last file.

**How long does it take to get a Bayt jobs file?**

Most Bayt orders arrive within 24–48 hours of payment and at the latest within 72 hours. The postings are read from Bayt after you order, so the file shows the ads open at that time. If your keyword and country give fewer postings than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. Download the CSV from your order page.

**Is it legal to scrape Bayt?**

This Actor collects publicly available information. You are responsible for checking Bayt's terms and applicable data-protection law. Personal data needs a lawful basis for collection and use; public visibility alone does not settle that question.

**Why did my run end as ABORTED?**

Runs no longer pause as ABORTED when the timeout is too short; they end SUCCEEDED with partial results, as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor.

**How many results can I get?**

The default is 70 rows per input; allJobs accepts up to 100,000, other modes cap maxResults at 5,000. Availability, Free-plan limits and the cost cap can reduce delivery.

**Why are some fields empty?**

Bayt may omit salary, hide an employer or provide no value. Description fields require full pages. Company websites and employees require includeCompanyPage ; reading that page can fail without losing the basic company row.

**Are phone numbers, email addresses and employees included?**

Job and company rows return empty phones and emails . Public company pages can add up to 50 listed employees, with names, titles and profile links where shown. They are attributes, not separately billed rows or guaranteed contact details.

**Why did I get no rows?**

Check RUN_SUMMARY.emptyReason : LOCATION_UNRESOLVED means the place was not recognized; NO_MATCH can mean no matching jobs, an unknown company or closed job IDs. A successful empty run is different from a collection failure.

**Can I continue a large search?**

For allJobs , reuse RUN_SUMMARY.nextCursor with the same search input; a changed search makes the cursor unsuitable. A cursor may be omitted when the charge cap stopped delivery.

## Related jobs & talent sources

- [Fiverr Gigs & Service Pricing](fiverr-com.md)
- [Freelancer.com Projects & Bid Activity](freelancer-com.md)
- [Glassdoor jobs | US UK DE IN](glassdoor-com.md)
- [Indeed Jobs & Salary Research | 60+ Country Sites](indeed-com.md)
- [LinkedIn Jobs & Hiring Signals | 45+ Markets](linkedin-com.md)
- [SEEK Job Listings | Salary Labels, Companies & Dates](seek-com.md)
- [Upwork Jobs & Freelance Demand](upwork-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
