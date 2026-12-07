# Indeed Jobs & Salary Research | 60+ Country Sites

**Indeed 岗位与薪资调研表｜60+ 国家站点**

Jobs & talent / 招聘 · Source: indeed.com · Full web page: [https://kaneliu120.github.io/datasets/indeed-com/](https://kaneliu120.github.io/datasets/indeed-com/)

Indeed job postings for your keyword and location on the country sites you choose, one job per row with disclosed pay and benefits, delivered as a CSV file.

| | |
|---|---|
| Coverage | Indeed job listings across 60+ country sites by keyword, location, employment filters or Browse Jobs categories, one row per entity. |
| Collection modes | Search jobs, Browse Jobs |
| Markets (62) | United Arab Emirates (ae), Argentina (ar), Austria (at), Australia (au), Belgium (be), Bahrain (bh), Brazil (br), Canada (ca), Switzerland (ch), Chile (cl), China (cn), Colombia (co), Costa Rica (cr), Czech Republic (cz), Germany (de), Denmark (dk), Ecuador (ec), Egypt (eg), Spain (es), Finland (fi), France (fr), United Kingdom (gb), Greece (gr), Hong Kong (hk), Hungary (hu), Indonesia (id), Ireland (ie), Israel (il), India (in), Italy (it), Japan (jp), South Korea (kr), Kuwait (kw), Luxembourg (lu), Morocco (ma), Mexico (mx), Malaysia (my), Nigeria (ng), Netherlands (nl), Norway (no), New Zealand (nz), Oman (om), Panama (pa), Peru (pe), Philippines (ph), Pakistan (pk), Poland (pl), Portugal (pt), Qatar (qa), Romania (ro), Saudi Arabia (sa), Sweden (se), Singapore (sg), Thailand (th), Turkey (tr), Taiwan (tw), Ukraine (ua), United States (us), Uruguay (uy), Venezuela (ve) |
| Row contract | 1 row = 1 entity. Each row is one public Indeed job posting, with job details and disclosed pay to help you compare openings. |
| Output fields | 42 documented; free sample has 40 columns, collected 2026-11-27 |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/indeed-jobs-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/indeed-jobs-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/indeed-jobs-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/indeed-jobs-list.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/indeed-com/openapi.json) |
| Apify Store | [Apify Actor indeed-jobs-scraper](https://apify.com/lentic_clockss/indeed-jobs-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/indeed-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Jobs and Talent Data team)](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/indeed-global-job-search) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source indeed-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/indeed-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/indeed-jobs-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/indeed-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/indeed-com/](https://kaneliu120.github.io/datasets/indeed-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/indeed-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/indeed-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per job posting, read from public Indeed search and job pages. You can compare openings for your chosen role and locations.

You can see who is hiring, where the work is based and whether it is remote where shown. Pay appears as the employer writes it. Job types and benefits help you compare similar roles. Posting dates and job links let you check openings, and you get the full job description where the posting page could be read. Company ratings and review counts add context about employers.

The file covers public search pages across 62 Indeed country sites.

### What the file contains

- **The job and employer.** You can see the role, employer and job type, with the full job description where the posting page could be read.
- **Location and work arrangements.** You can see where the job is based, with map locations and remote or hybrid work details if listed.
- **Pay and benefits.** You get pay as written by the employer, hourly or yearly, and benefits where shown, while undisclosed pay stays empty.
- **Employer background.** You can compare company ratings and review counts, with company addresses, websites and leadership details where shown.
- **Posting and application details.** You get posting dates and job links where shown, plus whether the listing offers applications through Indeed.
- **Contact and privacy.** Phone numbers and emails can be empty when not verified; company leaders’ names appear if published.

### What does Indeed Scraper do?

Indeed Scraper collects job listings from Indeed country sites, including `www.indeed.com`, `uk.indeed.com` and `ca.indeed.com`. Each row represents one job. Use the rows for recruiting research, salary comparisons or tracking employers' advertised roles.

- **Country selection:** choose from more than 60 configured country sites. Availability and filter support vary by market; a configured country is not a guarantee of results.
- **Optional details:** `scrapeDetails` is off by default. Turn it on to request job descriptions and available employer information. These fields enrich the job row, rather than creating extra rows.

### What data can you extract from Indeed?

Values depend on what Indeed publishes and whether details are requested. These are illustrative values, not a live sample.

| Field | Description | Example |
| --- | --- | --- |
| `jobKey` | Stable hashed job identity | `9f9f5111f7b27a781f1f1ddde5ebc2dd` |
| `job_id` | Same hashed identity as `jobKey` | `9f9f5111f7b27a781f1f1ddde5ebc2dd` |
| `title` | Job title as published | `Pharmacist` |
| `company` | Employer name | `Example Company` |
| `location_text` | Displayed job location | `Phoenix, AZ` |
| `city` | City when available | `Phoenix` |
| `state` | State or region when available | `AZ` |
| `country` | Selected country code (uppercase ISO2) | `US` |
| `host` | Indeed country domain | `www.indeed.com` |
| `salary_text` | Published salary wording | `$60 - $65 an hour` |
| `salary_min` | Lower bound of a published salary range, or `null` | `60000` |
| `salary_max` | Upper bound of a published salary range, or `null` | `65000` |
| `salary_period` | Salary pay period when published | `YEARLY` |
| `salary_currency` | Salary currency code when published | `USD` |
| `job_types` | Published employment types | `["Full-time"]` |
| `remote_type` | Remote or hybrid information when shown | `remote` |
| `benefits` | Published benefit labels, or `null` | `["Health insurance"]` |
| `description` | Job description when details are available | `Example job description.` |
| `company_rating` | Employer rating when shown | `3.9` |
| `company_review_count` | Employer review count when shown | `120` |
| `posted_relative` | Displayed age of the listing | `2 days ago` |
| `posted_timestamp` | Posting timestamp when available | `null` |
| `sponsored` | Whether the listing is marked sponsored | `false` |
| `indeed_apply_enabled` | Whether Indeed Apply is available | `true` |
| `browse_category` | Category associated with a browsed job | `Healthcare` |
| `url` | Public link to the listing | `https://www.indeed.com/viewjob?jk=0123456789abcdef` |
| `apply_url` | External apply link when published | `https://example-ats.example/apply/123` |
| `apply_redirect_url` | Indeed apply redirect link when shown, or `null` | `https://www.indeed.com/applystart?jk=0123456789abcdef` |
| `company_key` | Employer identifier used for dossier lookups | `1f9a6328e6e785f3` |
| `captured_at` | Collection time | `2026-10-24T00:00:00+00:00` |
| `address` | Employer headquarters, not the job location | `{"locality": "Phoenix"}` |
| `ldp_address` | Job location address when published | `null` |
| `web` | Available employer website and social links | `{"website": "https://example.com", "socials": []}` |
| `leadAbsences` | Reasons that employer information is missing | `{}` |

`jobKey`, `job_id` and `job_id_hash` contain the same truncated SHA-256 identity. The public `url` still contains Indeed's original `jk` parameter, so hashing the ID fields does not anonymize the link.

### How to scrape Indeed

1. Open Indeed Scraper in Apify Console. A free Apify account is enough to try it.
2. Enter a `keyword`, such as `pharmacist`, and optionally a `location`.
3. Set `maxResults` to `5` for a small first run.
4. Click **Start** and wait for completion. Check the status message for warnings.
5. Download the dataset as JSON, CSV or Excel, or read it through the API.

An empty input starts the example search for `pharmacist` in `Phoenix, AZ`, with at most 3 rows. Example rows are billed at the same rate as other rows. Entering only `keyword` selects search mode and searches the whole selected country site. A category alone does not select browse mode: set `scrapeMode` explicitly.

#### Search jobs

Fill `keyword` with a title, skill or company. Use `location` for a city, region, postal code or `Remote`. Select the matching `country`; `us` is the default. For UK jobs use `gb`, which selects `uk.indeed.com`.

#### Browse Jobs

Set `scrapeMode` to `browse`. No keyword is needed. Use `browseCategory`, such as `Healthcare`, to narrow the categories, or leave it empty to explore up to `maxCategories`. `location` can narrow the job searches within those categories.

### What you can do with it

- Filter by work arrangement to compare remote and on-site jobs.
- Filter for rows with disclosed pay to compare salaries.
- Sort by posting date to see recent job openings first.

### Why use this Indeed scraper?

- **Pay per row.** The row charge applies to jobs written to the dataset, not pages attempted.
- **Usable partial rows.** When job details cannot be fetched, available listing rows can still be delivered. Check the status message for missing descriptions.
- **Keep delivered results.** A run that reaches its timeout delivers the rows collected so far and gives you a `nextCursor` to continue.
- **Source values stay recognizable.** Missing salaries and benefits stay empty. Published titles are preserved, including occasional `Jobs for you` titles.
- **No proxy setup.** You do not need to set up proxies or supply an Indeed account or API key.

## 中文说明

每条是一个 Indeed 公开招聘职位，含职位详情和已披露薪资，便于比较招聘机会。填写“职位名称或关键词”，可添加“城市、州或地区”，并选择最多 10 个“Indeed 国家站”。

你会得到一份文件，每条对应一个招聘职位，内容来自 Indeed 公开搜索页和职位页。你可以比较所选职位和地点的招聘机会。

你可以查看招聘雇主、工作地点，以及页面展示的远程办公情况。薪资保留雇主的原话，工作类型和福利便于比较相似职位。发布日期和职位链接让你核查招聘机会，职位页面可读取时还会提供完整职位描述。公司评分和评价数提供更多雇主背景参考。

文件覆盖 62 个 Indeed 国家站的公开搜索页面。

- **职位与雇主**：你可以查看职位、雇主和工作类型，职位页面可读取时还会提供完整职位描述。
- **地点与办公安排**：你可以查看工作所在地，以及页面列出的地图位置、远程或混合办公详情。
- **薪资与福利**：薪资保留雇主的时薪或年薪原文，并提供展示的福利；未披露的薪资保持为空。
- **雇主背景**：你可以比较公司评分和评价数，并查看页面展示的公司地址、网站和管理层详情。
- **发布与申请详情**：你会得到页面展示的发布日期和职位链接，以及是否可通过 Indeed 申请该职位。
- **联系与隐私**：电话和邮箱未核实时可能为空；公司领导姓名在公开发布时出现。

**用法**

- 按办公安排筛选，比较远程和到岗工作。
- 筛选已披露薪资的记录，比较薪酬。
- 按发布日期排序，先查看近期招聘职位。

**限制**

- 每个订单可选 62 个国家站中的最多 10 个，条数在所选站点间平均分配；未选时使用美国。
- “仅限远程或混合办公”仅适用于美国、加拿大、英国、澳大利亚和爱尔兰站，其他站点会跳过。
- 选择多个国家时，“城市、州或地区”留空或填 Remote；表单没有工作类型、经验、学历、搜索半径或仅限 Indeed 申请的筛选。
- 可选择 1 至 100,000 条，但筛选范围较窄时职位可能较少；不会投递申请。

## Input parameters

All 24 parameters of the Apify Actor `lentic_clockss/indeed-jobs-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `keyword` | Search keyword | string | — | Job title, skill or company to search for. An empty input starts the example search for pharmacist in Phoenix, AZ, with at most 3 billed job rows. |
| `location` | Location | string | — | City, region, postal code or Remote. Leave empty to search the whole selected country site. |
| `country` | Country site | string | default `"us"`; one of `ae`, `ar`, `at`, `au`, `be`, `bh`, `br`, `ca`, `ch`, `cl`, `cn`, `co`, `cr`, `cz`, `de`, `dk`, `ec`, `eg`, `es`, `fi`, `fr`, `gb`, `gr`, `hk`, `hu` … | Indeed country domain (ISO-2). An unknown code is ignored with a warning and the US site is used. |
| `maxResults` | Maximum rows per search input | integer | default `70`; 1–1000 | Maximum billed job rows for this keyword/location or Browse Jobs request. Default 70; larger requests are collected in parts of 70. All countries and pages for the request share this input budget. The run stops at your maximum total charge. Free Apify plan: 200 rows per run and 10 runs. |
| `scrapeMode` | Scrape mode | string | default `"search"`; one of `search`, `browse` | Choose search for jobs matching a keyword and filters, or browse for jobs from Browse Jobs categories. Browse mode does not require a keyword. |
| `countries` | Countries (batch) | array | default `[]` | Optional list of up to 10 country codes, used instead of country. Invalid codes are skipped with a warning; all selected countries share maxResults. |
| `browseCategory` | Browse category | string | default `""` | Optional category name, such as Healthcare, when scrapeMode is browse. Leave empty to explore categories up to maxCategories. |
| `maxCategories` | Max browse categories | integer | default `20`; 1–100 | Maximum Browse Jobs categories to follow. |
| `sort` | Sort | string | default `"relevance"`; one of `relevance`, `date` | Order search results by relevance or posting date. |
| `datePosted` | Date posted | string | default `""`; one of ``, `1`, `3`, `7`, `14` | Keep jobs posted within the last 1, 3, 7 or 14 days. Leave empty for any posting age. |
| `jobType` | Job type | string | default `""`; one of ``, `fulltime`, `parttime`, `contract`, `temporary`, `internship`, `permanent`, `commission`, `new_grad`, `freelance`, `seasonal` | Filter by employment type, such as fulltime, parttime or contract. Leave empty for any type. |
| `experienceLevel` | Experience level | string | default `""`; one of ``, `entry_level`, `mid_level`, `senior_level` | Filter by entry_level, mid_level or senior_level. Leave empty for any experience level. |
| `education` | Education | string | default `""`; one of ``, `high_school`, `associate`, `bachelor`, `master`, `doctoral` | Filter by the selected education level. Support varies by country, with strongest support on US, Canadian, UK, Australian and Irish sites. |
| `remoteType` | Remote / hybrid | string | default `""`; one of ``, `remote`, `hybrid` | Filter for remote or hybrid jobs. Support varies by country, with strongest support on US, Canadian, UK, Australian and Irish sites. |
| `radius` | Radius (miles) | string | default `""`; one of ``, `0`, `5`, `10`, `15`, `25`, `35`, `50`, `100` | Search radius around the location. Choose a value from the list, or leave empty to use the country site default. |
| `encouragedToApply` | Encouraged to apply | string | default `""`; one of ``, `fairchance`, `no_degree`, `military_encouraged` | Filter for fairchance, no_degree or military_encouraged listings. Leave empty to omit this filter. |
| `indeedApplyOnly` | Indeed Apply only | boolean | default `false` | Request only listings that offer Indeed Apply. This does not submit applications. |
| `scExtra` | Advanced sc fragment | string | default `""` | Optional advanced Indeed sc filter fragment, such as attr(...), explvl(...) or jt(...). Leave empty unless you know the filter value. |
| `maxPages` | Maximum search pages | integer | default `1`; 1–100 | Maximum result pages to request for each search. A small page limit can return fewer rows than maxResults. |
| `scrapeDetails` | Scrape job details | boolean | default `false` | Request job descriptions and available employer details, such as headquarters and website. Off by default; missing details remain empty in the job row. |
| `detailConcurrency` | Detail concurrency | integer | default `1`; 1–5 | Number of detail pages requested at the same time, from 1 to 5. Applies only when scrapeDetails is enabled. |
| `proxyCountry` | Advanced country override | string | default `""` | Optional two-letter country override for advanced use. Leave empty to use the selected Indeed country site. |
| `workerBaseUrl` | Developer test URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keyword": "pharmacist",
  "location": "Phoenix, AZ",
  "country": "us",
  "maxResults": 5,
  "scrapeDetails": true
}
```

**Example input**

```json
{
  "scrapeMode": "browse",
  "country": "us",
  "browseCategory": "Healthcare",
  "maxCategories": 1,
  "maxResults": 5
}
```

**Example input**

```json
{
  "keyword": "nurse",
  "countries": [
    "gb",
    "ie",
    "au"
  ],
  "maxResults": 6
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `source` | string |  |  |
| `job_id` | string \| null | Hashed job id | Truncated SHA-256 identity for the job, used to identify repeated listings. The public url still contains the original Indeed job key. |
| `job_id_hash` | string \| null | Job id hash | Same hashed identity as job_id and jobKey. This does not anonymize the public job URL. |
| `jobKey` | string \| null | Stable job key | Stable hashed identity, with the same value as job_id. Use it to compare or deduplicate rows; the public url still contains the original Indeed job key. |
| `title` | string |  |  |
| `company` | string \| null |  |  |
| `location_text` | string \| null |  |  |
| `city` | string \| null |  |  |
| `state` | string \| null |  |  |
| `country` | string \| null |  |  |
| `host` | string \| null |  |  |
| `browse_category` | string \| null |  |  |
| `remote_type` | string \| object \| null |  |  |
| `salary_text` | string \| null |  |  |
| `job_types` | array |  |  |
| `benefits` | array \| null |  | Published benefit labels, when available. Null when no readable labels are provided; raw.rankedBenefits may contain unlabeled codes. |
| `posted_relative` | string \| null |  |  |
| `posted_timestamp` | integer \| string \| null |  |  |
| `sponsored` | boolean \| null |  |  |
| `indeed_apply_enabled` | boolean \| null |  |  |
| `company_rating` | number \| null |  |  |
| `company_review_count` | integer \| null |  |  |
| `description` | string \| null |  |  |
| `job_type` | string \| null |  |  |
| `work_setting` | string \| null |  |  |
| `url` | string \| null |  |  |
| `captured_at` | string \| null |  |  |
| `raw` | object \| null |  |  |
| `phones` | array \| null | Phones | Employer phone entries with value, type and optional e164 fields. Usually empty when no phone is published; see leadAbsences for the reason. |
| `emails` | array \| null | Emails | Employer email entries with value and type fields. Usually empty when no email is published; see leadAbsences for the reason. |
| `address` | object \| null | Address | Employer headquarters from the company page, not the job location. Fields remain empty when unavailable; job location is recorded separately in location_text and ldp_address. |
| `ldp_address` | object \| null | Job location address | Job location address, not employer headquarters. Available when the job page or search listing provides address details; otherwise null. |
| `geo` | object \| null | Geo | Job location latitude and longitude when the listing publishes them. |
| `rowPoint` | object \| null | Row point | Job location coordinates when available, with lat and lng fields. |
| `scopeLevel` | string \| null | Scope level | Geographic search scope associated with the row, when available. |
| `distanceKm` | number \| null | Distance (km) | Distance in kilometers from the requested place, when both locations have coordinates. |
| `person` | object \| null | Person | Named company leader or recruiter when published on the employer or job page. Empty when unavailable. |
| `org` | object \| null | Organization | Employer name and, when available, its Indeed company identifier. |
| `web` | object \| null | Web | Employer website and social links when published. Missing values remain empty. |
| `leadSource` | string \| null | Lead source | Page or source type that provided the employer information. |
| `leadReveal` | string \| null | Lead reveal | How the employer information was displayed, or whether it was absent. |
| `leadAbsences` | object \| null | Lead absences | Reasons for missing employer information, recorded separately for each field. Each value is an English code with a note, such as not_on_list_page (search card has no phone) or not_verified (this row has no company name). |

## Sample preview

All 3 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/indeed-jobs-list.csv)

| Column | Row 1 | Row 2 | Row 3 |
|---|---|---|---|
| `source` | indeed | indeed | indeed |
| `job_id` | 5051e105cf2871e870fefe200e7dd9ef | 0543723e8a95f7a17a2de4cbc76be096 | fc97d9cb30769be361dfd3ae9938fa48 |
| `job_id_hash` | 5051e105cf2871e870fefe200e7dd9ef | 0543723e8a95f7a17a2de4cbc76be096 | fc97d9cb30769be361dfd3ae9938fa48 |
| `jobKey` | 5051e105cf2871e870fefe200e7dd9ef | 0543723e8a95f7a17a2de4cbc76be096 | fc97d9cb30769be361dfd3ae9938fa48 |
| `title` | Clinical Lead Nurse | Clinical Lead Nurse | Triage Nurse |
| `company` | Texas Children's Hospital | Texas Children's Hospital | Memorial Hermann Health System |
| `location_text` | Houston, TX | Sugar Land, TX 77478 | Houston, TX 77024 |
| `city` | Houston | Sugar Land | Houston |
| `state` | TX | TX | TX |
| `country` | US | US | US |
| `host` | www.indeed.com | www.indeed.com | www.indeed.com |
| `browse_category` |  |  |  |
| `remote_type` |  |  |  |
| `salary_text` |  |  |  |
| `job_types` | ["Psychiatry","RN License","Patient assessment","Full-time","Mid-level","Clinic… | ["Ambulatory care","RN License","Patient assessment","Full-time","Mid-level","C… | ["Nursing policy compliance","Open-ended questioning","Patient treatment planni… |
| `benefits` |  |  |  |
| `posted_relative` |  |  |  |
| `posted_timestamp` | 1792645200000 | 1794204000000 | 1795500000000 |
| `sponsored` |  |  |  |
| `indeed_apply_enabled` |  |  |  |
| `company_rating` | 4.1 | 4.1 | 3.9 |
| `company_review_count` | 1282 | 1282 | 3473 |
| `description` | <div><p>At our company, our mission starts with our people. Guided by our HEART… | <div><p>At our company, our mission starts with our people. Guided by our HEART… | At Memorial Hermann, we pursue a common goal of delivering high quality, effici… |
| `job_type` |  |  |  |
| `work_setting` |  |  |  |
| `snippet_text` |  |  |  |
| `url` | https://www.indeed.com/viewjob?jk=2137e7df04dad626 | https://www.indeed.com/viewjob?jk=4183b714d49e1ba8 | https://www.indeed.com/viewjob?jk=e59f364fc3f8ab58 |
| `captured_at` | 2026-11-27T01:14:54.574795+00:00 | 2026-11-27T01:14:54.574795+00:00 | 2026-11-27T01:14:54.574795+00:00 |
| `raw` | {"title":"Registered Nurse (RN) - Outpatient Psychiatry Clinic","displayTitle":… | {"title":"Registered Nurse (RN)- Outpatient Specialty Care Clinic","displayTitl… | {"title":"Telephonic Triage Nurse","displayTitle":"Triage Nurse","normalizedTit… |
| `ldp_address` |  | {"street":"15400 Southwest Fwy Ste 100","unit":null,"locality":"Sugar Land","re… | {"street":"915 Gessner Rd","unit":null,"locality":"Houston","region":"TX","post… |
| `geo` | {"lat":29.76328,"lng":-95.36327} | {"lat":29.606216,"lng":-95.616585} | {"lat":29.780151,"lng":-95.54561} |
| `address` | {"street":"6621 Fannin Street","unit":null,"locality":"Houston","region":"Texas… | {"street":"6621 Fannin Street","unit":null,"locality":"Houston","region":"Texas… | {"street":null,"unit":null,"locality":"Houston","region":"TX","postalCode":null… |
| `org` | {"name":"Texas Children's Hospital","id":"Texas-Children's-Hospital"} | {"name":"Texas Children's Hospital","id":"Texas-Children's-Hospital"} | {"name":"Memorial Hermann Health System","id":"Memorial-Hermann-Health-System"} |
| `web` | {"website":"https://texaschildrenspeople.org/","socials":[]} | {"website":"https://texaschildrenspeople.org/","socials":[]} | {"website":"https://www.memorialhermann.org/","socials":[]} |
| `leadSource` | entity | entity | entity |
| `leadReveal` | visible | visible | visible |
| `leadAbsences` | {"phones":"not_verified (research found no tel: link on guest search, job pages… | {"phones":"not_verified (research found no tel: link on guest search, job pages… | {"address":"not_verified (company overview headquartersLocation has no street o… |
| `rowPoint` | {"lat":29.76328,"lng":-95.36327} | {"lat":29.606216,"lng":-95.616585} | {"lat":29.780151,"lng":-95.54561} |
| `rowType` | job | job | job |
| `id` | 5051e105cf2871e870fefe200e7dd9ef | 0543723e8a95f7a17a2de4cbc76be096 | fc97d9cb30769be361dfd3ae9938fa48 |

Results reflect the time of collection; pay stays empty when an employer does not disclose it, and no applications are sent.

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
Use the OpenData MCP server to collect Indeed Jobs & Salary Research data. Request: Job title or keyword: data analyst, Indeed country sites: United States, Remote or hybrid only: Remote only. Return up to 20 rows (one row per entity) as a table with these columns: source, job_id, job_id_hash, jobKey, title, company, location_text, city, state, country. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Indeed Jobs & Salary Research (40 columns, one row per entity). Filter by work arrangement to compare remote and on-site jobs. Filter for rows with disclosed pay to compare salaries. Sort by posting date to see recent job openings first. Use only the values in the file and point out empty columns instead of guessing. Note: Results reflect the time of collection; pay stays empty when an employer does not disclose it, and no applications are sent.
```

## n8n, Clay and Make

All three run `lentic_clockss/indeed-jobs-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~indeed-jobs-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "pharmacist", "location": "Phoenix, AZ", "country": "us", "maxResults": 5, "scrapeDetails": true}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/indeed-jobs-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/indeed-jobs-scraper",
  "input": {
    "keyword": "{{Search keyword}}",
    "location": "Phoenix, AZ",
    "country": "us",
    "maxResults": 5,
    "scrapeDetails": true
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

### How much does it cost to scrape Indeed?

The Actor uses pay-per-event pricing. The start event costs $0.005 per GB of Actor memory, with a minimum of one event. At the configured default of 512 MB, that is $0.005 per start, plus the row charges below.

| Apify plan | Price per row | Price per 1,000 rows |
| --- | --- | --- |
| Free | $0.002 | $2.00 |
| Starter | $0.0018 | $1.80 |
| Scale | $0.0016 | $1.60 |
| Business | $0.0014 | $1.40 |
| Platinum | $0.0014 | $1.40 |
| Diamond | $0.0014 | $1.40 |

- `maxResults` applies to the keyword/location or Browse Jobs input. Countries, categories and pages share that limit; it is not a separate allowance for each country.
- The default is 70 rows. Larger requests are collected in parts of 70, subject to available jobs and other limits. The input allows up to 1,000.
- Set **Maximum cost per run** in the run options (`maxTotalChargeUsd` in the API) to cap spending for the whole run.
- The Apify Free plan includes **$5.00** in monthly usage credit (about **2,499 rows** at `$0.002` per row across Free-plan runs capped at 200 rows per run).

Example: a Free-plan run delivering 150 rows at the default memory costs `150 × $0.002 + $0.005 = $0.305`. Returning fewer rows costs less. A three-row example costs `$0.011`, including one start event.

### Limitations

- Each order covers up to 10 of 62 country sites, split evenly across your choices, with United States used when none is picked.
- Remote or hybrid only works on United States, Canada, United Kingdom, Australia and Ireland sites and is skipped elsewhere.
- With several countries, leave City, state or region empty or enter Remote; job type, experience, education, radius and Indeed Apply only are not form filters.
- You can request 1 to 100,000 rows, but narrow filters may return fewer jobs, and no applications are sent.

- Search results change over time. This is not a complete archive of all Indeed jobs, and a requested row count is not a promise of that many matches.
- The default `maxPages` is 1. Increase it for broader searches, while keeping `maxResults` and the spending cap appropriate.
- Country sites, categories and filters differ. A country listed in the form may be unavailable, and narrow filters can return no matches.
- Job details and employer information are optional and may be unavailable even when a listing row is returned. Phone numbers, emails and full addresses are not guaranteed.
- The public input supports keyword search and Browse Jobs, not a list of individual job URLs. It does not submit applications.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the Indeed jobs file?**

You can see the role, employer and location for each job, with remote work details where shown. Pay appears as written, hourly or yearly, and stays empty when not disclosed. Job types and benefits help you compare roles. You get posting dates, job links and whether you can apply through Indeed, plus company ratings and review counts. The full job text is included where the posting page could be read. The sample on this page shows the exact column names.

**How do I choose the country site and filters for an Indeed order?**

Enter a Job title or keyword and optionally a City, state or region. Pick up to 10 Indeed country sites; United States is used if none is picked. Remote or hybrid only works on United States, Canada, United Kingdom, Australia and Ireland sites. Posting date offers Last 24 hours, Last 3 days, Last 7 days or Last 14 days. Job type, experience level, education, search radius and Indeed Apply only are not order options. The file still shows job types and whether you can apply through Indeed.

**Which Indeed countries are covered, and why might I get fewer rows?**

Major Indeed country sites are covered, such as indeed.com for the United States and uk.indeed.com for the United Kingdom, plus Japan, India, Singapore and over 50 more. One order does not sweep all 60+ sites at once; name up to about 10. Indeed results change constantly and narrow filters can return fewer rows than asked. No applications are sent. An order can ask for 1 to 100,000 rows.

**How do I benchmark nurse pay across Indeed UK, Ireland and Australia?**

Order the keyword nurse on the United Kingdom, Ireland and Australia country sites in one request. Filter for rows with disclosed pay, then compare similar job types and benefits. Placing the same order every week shows how the number of openings for the role shifts in each market.

**How fast is an Indeed jobs file delivered?**

Most orders arrive within 24–48 hours of payment and at the latest within 72 hours. Each file is a copy of Indeed listings read after you order, so a repeat order can show different jobs as postings open and close. If your search gives fewer postings than the rows paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape Indeed?**

Public access is not automatic permission for every use. You are responsible for complying with Indeed's terms and applicable data protection law. Processing personal data requires a lawful basis. Collect only what you need and assess your intended use before running the Actor.

**Why did my run end as ABORTED?**

A run no longer pauses as ABORTED when the timeout is too short; it ends SUCCEEDED with partial results and a nextCursor , as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor; a plain abort stops the run without guaranteed delivery.

**How many results can I get?**

maxResults accepts 1 to 1,000 for one search or browse input. Matching listings, maxPages , spending limits and free-plan limits can reduce the delivered count.

**Why are some fields empty?**

Indeed does not publish every field for every job. Descriptions generally need scrapeDetails: true , and a failed detail request can leave them empty. benefits stays null when no readable benefit labels are available. Employer headquarters in address is separate from the job location in ldp_address .

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 each reason is an English code with a note. Earlier runs returned Chinese labels with a note in "\uff08" parentheses: Earlier label (JSON-escaped) Now "\u672c\u7ad9\u65e0" on rows with leadSource search not_on_list_page "\u672a\u9a8c\u8bc1" on address when the company page was not requested not_collected Any other "\u672c\u7ad9\u65e0" or "\u672a\u9a8c\u8bc1" not_verified search rows hold only what a search-result card shows. With scrapeDetails: false , searches using a filter such as jobType and Browse Jobs give them.

**Can I scrape remote jobs only?**

Use remoteType: "remote" , or hybrid for hybrid roles, and optionally location: "Remote" . Remote and education filters have their strongest support on us , ca , gb , au and ie ; check the returned rows rather than assuming identical filtering in every country.

**Does Browse Jobs require a keyword?**

No. Set scrapeMode: "browse" and optionally browseCategory . The category and page limits still apply, and not every country site exposes the same categories.

## Related jobs & talent sources

- [Bayt Job Postings | Company, City & Salary Text](bayt-com.md)
- [Fiverr Gigs & Service Pricing](fiverr-com.md)
- [Freelancer.com Projects & Bid Activity](freelancer-com.md)
- [Glassdoor jobs | US UK DE IN](glassdoor-com.md)
- [LinkedIn Jobs & Hiring Signals | 45+ Markets](linkedin-com.md)
- [SEEK Job Listings | Salary Labels, Companies & Dates](seek-com.md)
- [Upwork Jobs & Freelance Demand](upwork-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
