# LinkedIn Jobs & Hiring Signals | 45+ Markets

**领英岗位与企业招聘动向表｜LinkedIn Jobs**

Jobs & talent / 招聘 · Source: pages and data you supply · Full web page: [https://kaneliu120.github.io/datasets/linkedin-com/](https://kaneliu120.github.io/datasets/linkedin-com/)

Public LinkedIn job postings for the keyword and city you choose, read from the logged-out jobs search and delivered as a spreadsheet, with no LinkedIn account needed.

| | |
|---|---|
| Coverage | Extract LinkedIn jobs, profiles, posts, and company data across supported countries. Filter jobs by location, employer, seniority, and date. Pay per delivered row plus a small start fee. |
| Collection modes | Keyword search, Employer jobs, Known jobs, Posts, Profiles and company pages, Organizations, Discovery |
| Markets (47) | Any, United States, United Kingdom, Canada, Australia, Germany, France, India, Singapore, Philippines, Japan, South Korea, Netherlands, Spain, Italy, Brazil, Mexico, United Arab Emirates, New Zealand, Ireland, Sweden, Switzerland, Poland, Indonesia, Malaysia, Thailand, Vietnam, Hong Kong, Taiwan, South Africa, Austria, Belgium, Denmark, Norway, Finland, Portugal, Czechia, Romania, Argentina, Chile, Colombia, Israel, Saudi Arabia, Egypt, Nigeria, Turkey, Remote only |
| Row contract | 1 row = 1 entity. Each row is one public LinkedIn job posting, read without a personal LinkedIn account. |
| Output fields | 70 documented; free sample has 17 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/linkedin-jobs-list) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/linkedin-jobs-list?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/linkedin-jobs-list) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/linkedin-jobs-list.csv) |
| Apify Store | [Apify Actor linkedin-jobs-scraper](https://apify.com/lentic_clockss/linkedin-jobs-scraper) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source linkedin-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/linkedin-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/linkedin-jobs-list.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/linkedin-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/linkedin-com/](https://kaneliu120.github.io/datasets/linkedin-com/) |

## Overview

You get a file with one row per job posting, read from public LinkedIn job search and posting pages.

You can read job titles and descriptions, see company names and logos, and follow company, job and application links. You can compare locations, remote work, employment type and experience level, with job functions, industries and listed skills. You can see disclosed pay, Easy Apply availability and applicant counts, with details left empty if the posting does not publish them. You get posting and collection dates to compare when jobs appeared and when the pages were read.

Coverage is roughly 45 hiring markets, including the US, UK, EU hubs, Japan, India, Brazil and the UAE, or remote roles.

### What the file contains

- **Jobs and employers.** You can read job titles and descriptions, see company names and logos, and follow company, job and application links.
- **Work and requirements.** You can compare locations, remote work, employment type and experience level, with job functions, industries and listed skills.
- **Pay and application details.** You can see disclosed pay, Easy Apply availability and applicant counts, with details left empty if the posting does not publish them.
- **Posting and collection dates.** You get posting and collection dates to compare when jobs appeared and when the pages were read.

### What does LinkedIn Scraper do?

LinkedIn Scraper collects information available from LinkedIn pages and saves one entity per dataset row. Job search supports the country choices in the form, including the United States, United Kingdom, Canada, Germany, India, and Japan, plus free-text locations.

- **Jobs:** search with `keyword`, scope an employer with `company`, or supply `detailUrls` or `jobIds`.
- **Posts:** supply `postUrls` for text and published engagement counts.
- **Profiles and companies:** use `profileUrls`; use `orgUrls` for companies, schools, or showcase pages.
- **Discovery:** use `discoverKeyword` or `discoverSeeds` to find profile and company targets.
- **Additional rows:** `enrichProfiles` is off by default. Enabling it can add profile/company rows to job searches or up to five recent posts for a profile. Each added row costs the same and shares that input's row limit.

### What data can you extract from LinkedIn?

Every row has `rowType`, a stable `id`, and `scrapedAt`. Fields depend on the target and what LinkedIn exposes. Discovery returns the corresponding profile, organization, or post rows, not a guaranteed separate discovery summary.

#### Job rows (`rowType=job`)

| Field | Description | Example |
| --- | --- | --- |
| `jobId` | Posting identifier | `4012345678` |
| `jobTitle` | Role title | `Python Developer` |
| `companyName` | Employer name | `Example Company` |
| `companyUrl` | LinkedIn employer page | `https://www.linkedin.com/company/example-company` |
| `location` | Advertised job location | `London, England` |
| `jobUrl` | Posting URL | `https://www.linkedin.com/jobs/view/4012345678` |
| `postedAt` | Posting date when available | `2026-10-20` |
| `jobDescription` | Description with details enabled | `Build data applications.` |
| `employmentType` | Published employment type | `FULL_TIME` |
| `experienceLevel` | Published seniority | `Associate` |
| `jobFunction` | Published function | `Engineering` |
| `industry` | Published industry | `Software Development` |
| `salary` | Disclosed amount, currency, period | `GBP 60000-80000 YEAR` |
| `isRemote` | Remote signal; unknown stays null | `true` |
| `workplaceType` | Published workplace category | `TELECOMMUTE` |
| `skills` | Keywords matched in description, not verified qualifications | `["Python", "SQL"]` |
| `easyApply` | Easy Apply availability when shown | `true` |
| `applyUrl` | Application link when shown | `https://example.com/jobs/apply` |
| `applicantsCount` | Exact count; bounds stay null | `25` |
| `datePosted` | Date published in posting details | `2026-10-20` |
| `validThrough` | Published expiry, when available | `2026-11-20` |
| `externalId` | Your supplied database identifier | `record-001` |
| `emails` | Public employer emails; not verified inboxes | `[]` |
| `address` | Employer address or job-location fallback | `{"locality": "London"}` |
| `geo` | Published job coordinates, not headquarters | `{"lat": null, "lng": null}` |
| `web` | Employer website and available social links | `{"website": "https://example.com", "socials": []}` |
| `leadAbsences` | Explanations for missing contact fields | `{}` |

#### Post rows (`rowType=post`)

| Field | Description | Example |
| --- | --- | --- |
| `postUrl` | Source post URL | `https://www.linkedin.com/posts/example-activity-1234567890123456789` |
| `postText` | Published text | `Our team is hiring.` |
| `author` | Author information | `{"name": "Jane Doe"}` |
| `datePublished` | Publication date | `2026-10-20` |
| `reactionCount` | Published reactions | `12` |
| `commentCount` | Published comment count | `2` |
| `repostCount` | Published repost count | `1` |

#### Profile rows (`rowType=profile`)

| Field | Description | Example |
| --- | --- | --- |
| `profileUrl` | Source profile | `https://www.linkedin.com/in/jane-doe` |
| `name` | Display name | `Jane Doe` |
| `headline` | Professional headline | `Data Engineer` |
| `about` | Public introduction | `Building data applications.` |
| `experiences` | Visible work history | `[]` |
| `education` | Visible education | `[]` |
| `followerCount` | Count when shown | `100` |

#### Organization rows (`rowType=org`)

| Field | Description | Example |
| --- | --- | --- |
| `orgName` | Organization name | `Example Company` |
| `orgGuestUrl` | Source organization page | `https://www.linkedin.com/organization-guest/company/example-company` |
| `entity` | Organization page type | `company` |
| `website` | External website | `https://example.com` |
| `employeeCount` | Published employee count | `100` |
| `specialties` | Published specialties | `["Software"]` |
| `jobCount` | Links found on an organization jobs page, not total vacancies | `9` |

### How to scrape LinkedIn

1. Open LinkedIn Scraper in Apify Console.
2. Fill one target field, such as `keyword`.
3. Set `maxResults` to `3` for a small first run.
4. Click **Start** and wait for completion.
5. Download the dataset or read its rows through the API.

Empty input starts an example search for `python developer`, limited to three rows. This is a billed run, not a free preview. A target field selects what to collect automatically; there is no `mode` field to fill. Prefer one target type per run.

#### Keyword search

Fill `keyword`; add `country` and `location`. `scrapeDetails=false` skips job-description enrichment. A location alone is not a search target.

#### Employer jobs

Use a company ID or company page URL in `company`, or a numeric `companyId`. Set `keyword` to an empty string for an employer-only search.

#### Known jobs

Use `detailUrls` or `jobIds`; these can be combined. Full LinkedIn job URLs are preferable when available. `externalIds` follows the order of URLs, then IDs.

#### Posts

Use `postUrls` with LinkedIn post URLs or activity URNs. Available text and counts vary by post.

#### Profiles and company pages

Use `profileUrls` with `/in/` or `/company/` URLs. Recent posts require `enrichProfiles=true` and enough remaining row allowance.

#### Organizations

Use `orgUrls`, for example `company:microsoft` or `school:stanford-university`. These return organization records; organization jobs pages are not a substitute for complete employer job search.

#### Discovery

Use `discoverKeyword` or seed tokens such as `company:microsoft` in `discoverSeeds`. Set a small `discoverLimit`; candidates may be unavailable or unrelated, so review the returned rows.

### What you can do with it

- Filter to Easy Apply links for a quick apply list.
- Sort by posted date to keep only fresh openings.
- Group by company to see hiring waves at a glance.

### Why use this LinkedIn scraper?

- **Row-based billing:** after the start fee, charges apply to delivered rows, not pages tried.
- **Keep delivered results:** a run that reaches its timeout delivers the rows collected so far and gives you a `nextCursor` to continue.
- **Inspect failures:** `ERROR_SUMMARY` explains failures; `RUN_SUMMARY` can include partial-result reasons and warnings even when a run succeeds.
- **Missing stays missing:** undisclosed salaries and unavailable counts are not invented. Job skills are explicitly derived from description text.
- **Several inputs:** URL and ID arrays let you submit multiple targets together.
- **No proxy setup:** you do not need to set up proxies.

## 中文说明

每条是一则公开的 LinkedIn 职位信息，无需个人 LinkedIn 账户即可读取。填写“职位名称或关键词”和“城市、州或国家”，还可选择发布时间范围、办公方式和雇佣类型。

你会得到一份文件，每条是一则职位信息，来自 LinkedIn 公开职位搜索和招聘页面。

你可以阅读职位名称和描述，查看公司名称和标志，并打开公司、职位和申请链接。你可以比较地点、远程工作、雇佣类型和经验要求，以及职能、行业和列出的技能。你可以查看已公开的薪资、是否支持 Easy Apply 及申请人数；职位未公布的详情留空。文件含发布和采集日期，方便比较职位何时出现、页面何时读取。

覆盖约 45 个招聘市场，包括美国、英国、欧盟主要城市、日本、印度、巴西和阿联酋，以及远程职位。

- **职位与雇主**：你可以阅读职位名称和描述，查看公司名称和标志，并打开公司、职位及申请链接。
- **工作与要求**：你可以比较地点、远程工作、雇佣类型和经验要求，以及职能、行业和列出的技能。
- **薪资与申请详情**：你可以查看已公开的薪资、是否支持 Easy Apply 及申请人数；职位未公布的详情留空。
- **发布与采集日期**：你会得到发布和采集日期，方便比较职位何时出现、页面何时读取。

**用法**

- 筛选 Easy Apply 链接，整理快速申请清单。
- 按发布日期排序，只保留新发布的职位。
- 按公司分组，一眼看出集中招聘的情况。

**限制**

- 覆盖约 45 个招聘市场，包括美国、英国、欧盟主要城市、日本、印度、巴西和阿联酋，以及远程职位。
- 访客搜索可能在几十至两百个左右职位后停止；宽泛搜索可按城市、办公方式或雇佣类型拆分。
- 公司、行业、资历和 Easy Apply 需在文件中筛选，不是表单选项；约 30% 的职位公开薪资。
- 每笔订单可要 1 至 100,000 条；不含会员资料或 InMail，邮箱仅在职位信息写出时提供。

## Input parameters

All 34 parameters of the Apify Actor `lentic_clockss/linkedin-jobs-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `keyword` | Search keyword | string | — | Job title or search phrase, such as python developer. Leave empty when collecting only a supplied employer or URL target. |
| `detailUrls` | Job detail URLs | array | — | LinkedIn HTTPS job URLs to collect directly instead of searching. Detail fields are returned when available. |
| `jobIds` | Job IDs | array | — | LinkedIn job posting IDs to collect directly. You can combine these with detailUrls. |
| `company` | Company | string | — | LinkedIn company IDs or company page URLs to filter job search. Separate multiple companies with commas. |
| `companyId` | Company ID (direct) | string | — | Numeric LinkedIn company ID for employer job search, such as 1035 for Microsoft. Set keyword to an empty string for an employer-only search. |
| `orgUrls` | Organization URLs | array | — | Company, school, or showcase organization URLs or tokens such as company:microsoft and school:stanford-university. Organization jobs pages provide an organization summary, not a guaranteed complete vacancy list. |
| `postUrls` | Post URLs | array | — | LinkedIn post URLs or activity URNs. Returns available post text and published engagement counts. |
| `profileUrls` | Profile and company URLs | array | — | LinkedIn profile or company URLs to collect, such as https://www.linkedin.com/in/jane-doe. Available fields vary by page; replace example names with your target. |
| `location` | Location | string | — | City, state, or region, such as London. Combine with country and a search target; results may extend outside the exact city. |
| `country` | Country | string | default `""`; one of ``, `us`, `gb`, `ca`, `au`, `de`, `fr`, `in`, `sg`, `ph`, `jp`, `kr`, `nl`, `es`, `it`, `br`, `mx`, `ae`, `nz`, `ie`, `se`, `ch`, `pl`, `id`, `my` … | Choose a country for job search. The remote option selects remote jobs when no other workplace filter is supplied. |
| `industry` | Industry | string | default `""`; one of ``, `software`, `it_services`, `technology`, `financial_services`, `banking`, `healthcare`, `pharmaceuticals`, `biotech`, `manufacturing`, `retail`, `construction`, `real_estate`, `education`, `higher_education`, `advertising`, `telecommunications`, `staffing`, `consulting`, `legal`, `government`, `nonprofit`, `media`, `entertainment`, `automotive` … | Choose a LinkedIn industry category to narrow job search. |
| `jobFunction` | Job function | string | default `""`; one of ``, `accounting`, `administrative`, `arts_design`, `business_development`, `community_social`, `consulting`, `education`, `engineering`, `entrepreneurship`, `finance`, `healthcare`, `human_resources`, `information_technology`, `legal`, `marketing`, `media_communication`, `military_protective`, `operations`, `product_management`, `project_management`, `purchasing`, `quality_assurance`, `real_estate`, `research` … | Choose a LinkedIn job function to narrow job search. |
| `jobType` | Job type | string | default `""`; one of ``, `F`, `P`, `C`, `T`, `I`, `V`, `O` | Choose the employment type to include, such as full-time or contract. |
| `datePosted` | Date posted | string | default `""`; one of ``, `r86400`, `r604800`, `r2592000` | Choose jobs posted within the past day, week, or month. Leave empty for any posting date. |
| `experienceLevel` | Experience level | string | default `""`; one of ``, `1`, `2`, `3`, `4`, `5`, `6` | Choose the seniority level to include, from internship to executive. |
| `remoteFilter` | Remote filter | string | default `""`; one of ``, `2`, `1`, `3` | Choose remote, on-site, or hybrid jobs. Leave empty to include any workplace type. |
| `easyApplyOnly` | Easy Apply only | boolean | default `false` | Return only jobs LinkedIn marks as supporting Easy Apply. |
| `under10Applicants` | Under 10 applicants only | boolean | default `false` | Return only jobs LinkedIn marks as having fewer than ten applicants. |
| `sortBy` | Sort order | string | one of ``, `relevance`, `recent` | Sort search results by relevance or most recent posting date. |
| `maxResults` | Max results per keyword, URL, ID, or profile | integer | default `70`; 1–1000 | Maximum rows for each keyword, URL, ID, profile, or organization; a discovery request counts as one input, with all its row types sharing the limit. Default 70, collected in parts of at most 70 for larger requests; the run stops at your maximum total charge, and Free-plan users are limited to 200 rows per run and ten total runs. |
| `rowLayout` | Output layout | string | default `"rows"`; one of `rows` | Keep one job, post, profile, or organization per dataset row. |
| `scrapeDetails` | Scrape full details | boolean | default `true` | Include available job descriptions, salaries, application links, and applicant counts. Turn off for a shorter job-listing response. |
| `workerBaseUrl` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `enrichProfiles` | Enrich profiles | boolean | default `false` | Add related profile or company rows to job searches and up to five recent posts for profile targets. Off by default; each additional row is separately billed and counts toward maxResults for that input. |
| `discoverKeyword` | Discovery keyword | string | — | Search phrase used to find profile and company targets for collection. Review results because candidates may not match your intended subject. |
| `discoverLimit` | Discovery candidate limit | integer | default `20`; 1–200 | Maximum number of discovery candidates to consider, from 1 to 200. Delivered rows also remain subject to maxResults. |
| `discoverSeeds` | Discovery seeds | array | — | Starting profile or company tokens, such as in:jane-doe or company:microsoft. Related targets may also be discovered. |
| `offlineCorpus` | Include indexed discovery candidates | boolean | default `false` | Include candidates from an existing index during discovery. Indexed candidates may be outdated or unrelated to your search. |
| `liAtCookie` | LinkedIn session cookie (optional) | string | — | Optional LinkedIn session cookie for profile fields your account is authorized to view. Not required for public job search; keep this value private and omit it from support requests. |
| `voyagerUrls` | Direct resource URLs (not available) | array | — | Leave empty. Direct resource URL collection is not supported by the current collection modes. |
| `externalIds` | Your record IDs | array | — | Your own record IDs, aligned with detailUrls first and then jobIds. Returned as externalId on corresponding job rows. |
| `knownJobIds` | Known job IDs (incremental dedupe) | array | — | Accepted for compatibility, but not currently applied by the active search path. Deduplicate returned jobId values in your own storage. |
| `dedupeKey` | Deduplication label | string | — | Accepted for compatibility. Currently does not label output rows. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Example input**

```json
{
  "keyword": "python developer",
  "country": "gb",
  "datePosted": "r604800",
  "maxResults": 3
}
```

**Example input**

```json
{
  "companyId": "1035",
  "keyword": "",
  "maxResults": 3
}
```

**Example input**

```json
{
  "jobIds": [
    "4012345678"
  ],
  "externalIds": [
    "record-001"
  ],
  "maxResults": 1
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string | Row type | Entity represented by this row: job, post, profile, org, or discover. Discovery results can use the type of the entity collected. |
| `id` | string | Stable entity ID |  |
| `jobId` | string \| null | Job ID | LinkedIn job posting identifier. |
| `jobTitle` | string \| null | Job title | Title of the job posting. |
| `companyName` | string \| null | Company | Company name shown on the LinkedIn job card. |
| `companyUrl` | string \| null | Company URL | LinkedIn company profile URL when available. |
| `location` | string \| null | Location | Published job location, or the location displayed on a profile row. |
| `postedAt` | string \| null | Posted at | Posting date from LinkedIn when available. |
| `jobUrl` | string \| null | Job URL | Direct LinkedIn job URL. |
| `jobDescription` | string \| null | Job description | Full job description extracted from the detail page when detail scraping is enabled. |
| `employmentType` | string \| null | Employment type | Employment type such as Full-time, Contract, or Internship when available. |
| `experienceLevel` | string \| null | Experience level | Seniority level from the job detail page when available. |
| `jobFunction` | string \| null | Job function | Job function category from the detail page when available. |
| `industry` | string \| null | Industry | Published industry for the job or organization, when available. |
| `salary` | string \| null | Salary | Salary amount, currency, and period published in the job details, when available. |
| `companyLogo` | string \| null | Company logo | Employer logo URL when published in the job details. |
| `isRemote` | boolean \| null | Remote | True when the posting identifies remote work, including a remote signal in its title or location. Null means unknown; it is not a confirmed on-site job. |
| `skills` | array | Skills | For jobs, keywords matched in the description, not a verified LinkedIn skills list. For profiles, skills returned from available profile information. |
| `easyApply` | boolean \| null | Easy Apply | Whether the posting supports LinkedIn Easy Apply when detail scraping is enabled. |
| `applyUrl` | string \| null | Apply URL | External or LinkedIn apply URL extracted from the detail page when available. |
| `applicantsCount` | integer \| null | Applicants | Exact applicant count from the detail page. Null when LinkedIn shows only a bound ("Over 200 applicants") or no count. |
| `scrapedAt` | string | Scraped at | UTC timestamp when the row was collected or saved. |
| `phones` | array \| null | Phones | Empty array: employer phone extraction is not implemented. The listed entry fields do not imply phone availability. |
| `emails` | array \| null | Emails | Public employer email addresses found in available job descriptions or company information. An empty list does not prove no email exists elsewhere. |
| `address` | object \| null | Address | Employer address when available; otherwise a job-location fallback may contain only city or region. It need not match the location represented by geo. |
| `geo` | object \| null | Geo | Job coordinates published in the posting, not employer headquarters coordinates. Missing coordinates are not estimated. |
| `person` | object \| null | Person | Null: hiring-contact extraction is not implemented. The listed name and role fields do not imply contact availability. |
| `org` | object \| null | Organization | Employer name and available LinkedIn company identifier. The identifier may be a slug rather than a numeric ID. |
| `web` | object \| null | Web | External employer website and available social-network links from company information. The company website is separate from the socials list. |
| `leadSource` | string \| null | Lead source | Source category for the contact-related information: current rows use search, detail, or entity. This does not guarantee all contact fields are filled. |
| `leadReveal` | string \| null | Lead reveal | Current rows use visible or absent to describe the available contact information. This does not indicate every contact field is present. |
| `hiringOrganizationName` | string \| null | Hiring organization | Employer name published in job details. Can also fill companyName when the job card has no company name. |
| `hiringOrganizationUrl` | string \| null | Hiring organization URL | Employer URL published in job details, when available. |
| `datePosted` | string \| null | Date posted | Posting date published in the job details. |
| `validThrough` | string \| null | Valid through | Expiry date published in the job details, when available. |
| `workplaceType` | string \| null | Workplace type | Published workplace type, such as TELECOMMUTE, ON_SITE, or HYBRID. |
| `ldpAddress` | object \| null | Job location address | Published job-location address, distinct from the employer headquarters address. |
| `parentOrgId` | string \| null | Parent organization ID | Identifier of the related organization row, when a job row is linked to an organization. |
| `parentOrgUrl` | string \| null | Parent organization URL | Source organization URL associated with the job row, when available. |
| `found` | boolean \| null | Found | Whether organization information was available on the target page. |
| `orgName` | string \| null | Organization name | Name published on the company, school, or showcase page. |
| `orgId` | string \| null | Organization ID | Organization identifier published by LinkedIn, when available. |
| `orgGuestUrl` | string \| null | Organization guest URL | LinkedIn organization URL used for this row. |
| `website` | string \| null | Website | External organization website, when available. |
| `entity` | string \| null | Organization type | Organization page type: company, school, showcase, or company_jobs. |
| `employeeCount` | integer \| string \| null | Employee count | Employee count published on the organization page, when available. |
| `foundingDate` | string \| null | Founding date | Founding date published on the organization page. |
| `specialties` | array \| null | Specialties | Specialties published on the organization page. |
| `description` | string \| null | Description | Organization description published on LinkedIn. |
| `logo` | string \| null | Logo | Organization logo URL, when available. |
| `jobCount` | integer \| null | Bridged job count | Number of job links found on the organization jobs page. This is not a guaranteed count of all open jobs or delivered job rows. |
| `fetchPath` | string \| null | Fetch path | Source-route diagnostic attached to an organization row. It is not a data-completeness indicator. |
| `postUrl` | string \| null | Post URL | LinkedIn URL of the collected post. |
| `postText` | string \| null | Post text | Available text of the post. |
| `author` | object \| null | Author | Published post-author information, such as name and profile URL. |
| `datePublished` | string \| null | Date published | Publication date shown for the post. |
| `dateModified` | string \| null | Date modified | Modification date shown for the post, when available. |
| `commentCount` | integer \| null | Comment count | Comment count published on the post; not a guarantee all comments are returned. |
| `reactionCount` | integer \| null | Reaction count | Reaction count published on the post. |
| `repostCount` | integer \| null | Repost count | Repost count published on the post. |
| `comments` | array \| null | Comments | Comments available on the public post page. This can be incomplete. |
| `profileUrl` | string \| null | Profile URL | LinkedIn URL of the collected profile. |
| `name` | string \| null | Name | Display name published on the profile. |
| `headline` | string \| null | Headline | Professional headline on a profile, or headline of a post. |
| `about` | string \| null | About | Public introduction or description from the profile. |
| `experiences` | array \| null | Experiences | Work history visible on the profile; not guaranteed complete. |
| `education` | array \| null | Education | Education entries visible on the profile. |
| `followerCount` | integer \| null | Follower count | Published follower count, when available. |
| `connectionCount` | integer \| string \| null | Connection count | Published connection count, when available. |
| `leadAbsences` | object \| null | Lead absences | Explanations for missing contact-related fields; current rows describe unverified coverage. These reasons do not prove that information is absent everywhere on LinkedIn. |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/linkedin-jobs-list.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `jobId` | 4234567890 | 4234567891 |
| `jobTitle` | Product Manager | Data Analyst |
| `companyName` | Acme Labs | River Co |
| `companyUrl` | https://www.linkedin.com/company/acme-labs | https://www.linkedin.com/company/river-co |
| `location` | San Francisco, CA | New York, NY (Remote) |
| `postedAt` | 2026-08-10 | 2026-08-12 |
| `employmentType` | Full-time | Full-time |
| `experienceLevel` | Mid-Senior level | Associate |
| `jobFunction` | Product Management | Information Technology |
| `industry` | Software Development | Financial Services |
| `salary` | $160,000-$190,000 | $95,000-$120,000 |
| `isRemote` | false | true |
| `skills` | Python, SQL, Roadmapping | SQL, Tableau, Excel |
| `easyApply` | true | false |
| `applyUrl` | https://boards.example.com/acme/pm | https://www.linkedin.com/jobs/view/4234567891 |
| `applicantsCount` | 47 | 12 |
| `jobUrl` | https://www.linkedin.com/jobs/view/4234567890 | https://www.linkedin.com/jobs/view/4234567891 |

Salary appears only where the posting discloses it, roughly a third of rows, higher in NY/CA.

## Use it from Claude and Gemini

Not on the OpenData MCP server yet; Claude and Gemini can run `lentic_clockss/linkedin-jobs-scraper` through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp).

**Prompt to collect data**

```text
Use the OpenData MCP server to collect LinkedIn Jobs & Hiring Signals data. Request: Job title or keyword: python developer, City, state or country: New York, Posted within: Past 7 days. Return up to 20 rows (one row per entity) as a table with these columns: jobId, jobTitle, companyName, companyUrl, location, postedAt, employmentType, experienceLevel, jobFunction, industry. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of LinkedIn Jobs & Hiring Signals (17 columns, one row per entity). Filter to Easy Apply links for a quick apply list. Sort by posted date to keep only fresh openings. Group by company to see hiring waves at a glance. Use only the values in the file and point out empty columns instead of guessing. Note: Salary appears only where the posting discloses it, roughly a third of rows, higher in NY/CA.
```

## n8n, Clay and Make

All three run `lentic_clockss/linkedin-jobs-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~linkedin-jobs-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keyword": "python developer", "country": "gb", "datePosted": "r604800", "maxResults": 3}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/linkedin-jobs-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/linkedin-jobs-scraper",
  "input": {
    "keyword": "{{Search keyword}}",
    "country": "gb",
    "datePosted": "r604800",
    "maxResults": 3
  }
}
```

**Make**: Apify *Run an Actor* ([integration docs](https://docs.apify.com/platform/integrations/make)) with *Run synchronously* → *Get Dataset Items* (`defaultDatasetId`) → Google Sheets / CRM.

## Pricing, billing and limits

- One delivered row = one billable unit on every channel. A confirmed empty result, an input error, a source failure or a timeout creates no billable rows.
- OpenData Shop: first 1,000 rows $5.00 per 1,000, additional rows $3.00 per 1,000, $1.00 minimum. Missing rows are credited to your account balance automatically ([refund policy](https://shop.opendata.best/pages/refund)).
- Apify: $0.001 per delivered row (Free plan) plus a $0.0001 start event per GB of memory.

### How much does it cost to scrape LinkedIn?

Pricing is pay-per-event. At the default 512 MB memory, starting a run incurs one $0.00005 start event. The start event counts once per GB, with a minimum of one event. Platform usage is included in these prices.

| Apify plan | Start fee at 512 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.00005 | $0.001 | $1.00 |
| Starter | $0.00005 | $0.0009 | $0.90 |
| Scale | $0.00005 | $0.0008 | $0.80 |
| Business | $0.00005 | $0.0007 | $0.70 |
| Platinum | $0.00005 | $0.0007 | $0.70 |
| Diamond | $0.00005 | $0.0007 | $0.70 |

`maxResults` applies to each input, defaults to 70, and accepts up to 1,000. Larger requests are collected in parts of at most 70 rows. All row types for that input share its allowance. Free Apify plan runs are capped at 200 rows, with ten total runs of this Actor. Paid plans remove that ten-run cap.

The whole run stops at your **Maximum cost per run** (`maxTotalChargeUsd` in the API). Limits are ceilings, not guarantees of enough matching data.

Example: five delivered rows at 512 MB cost `5 × $0.001 + $0.00005 = $0.00505`, on any listed plan.

- The Apify Free plan includes **$5.00** in monthly usage credit (about **4,999 rows** at `$0.001` per row across Free-plan runs capped at 200 rows per run).

### Limitations

- Coverage is roughly 45 hiring markets, including the US, UK, EU hubs, Japan, India, Brazil and the UAE, or remote roles.
- Guest search may stop after several dozen to a couple hundred jobs; split broad searches by city, workplace or employment type.
- Company, industry, seniority and Easy Apply are file filters, not form choices; pay is disclosed on roughly 30% of postings.
- Orders can request 1 to 100,000 rows; member profiles and InMail are excluded, and emails appear only if printed in postings.

- Results are not a complete LinkedIn census; narrow filters and unavailable pages can reduce counts.
- Location filtering is not a strict geographic boundary.
- Phone and hiring-contact extraction are not implemented. Public employer emails are neither guaranteed nor verified for deliverability or outreach suitability.
- Employer `address` and job `geo` can refer to different places; city-only addresses do not establish a headquarters street address.
- Profile history, recent posts, and engagement counts can be incomplete. Discovery candidates are not guaranteed matches.
- A plain (not graceful) abort stops the run immediately and delivers nothing.

## FAQ

**What information is in the LinkedIn jobs file?**

Each row describes a job and employer, with locations, descriptions and links to company, job and application pages. Details are read by default: you can compare work arrangements, experience, functions, industries and skills if published. Posting dates, applicant counts and Easy Apply availability add context. Pay appears only if disclosed, on roughly 30% of postings.

**How do I filter LinkedIn jobs by date, company or remote work?**

Fill Job title or keyword and City, state or country, for example python developer and New York. Optionally choose Posted within (Past 24 hours, Past 7 days or Past 30 days), a Workplace type (Remote, Hybrid or On-site) and an Employment type such as Full-time or Contract. Company, industry and seniority are not form choices; filter by company, industry and experience level in the file instead.

**How many LinkedIn jobs can one search return, and what is not included?**

The public guest search often stops after several dozen to a couple hundred jobs, so split larger orders by city, workplace type or employment type; an order may ask for 1 to 100,000 rows. About 45 markets are covered, including the US, UK, EU hubs, Japan, India, Brazil and the UAE, or remote. Member profiles and InMail are not included; an email address appears only when the employer printed one in the job posting.

**Can I use LinkedIn job postings as sales signals?**

Yes. New postings often point to new budget. Order a role such as head of revops for the United States, posted in the past 24 hours, and the file lists the companies hiring for it with company names and links to companies and jobs. Group by company to spot hiring waves and reach out first. To watch one competitor, filter by its company name.

**How fresh is LinkedIn job data, and when does it arrive?**

The search runs after you order, so postings published hours earlier can appear. Most files arrive within 24–48 hours of payment and at the latest within 72 hours. When the search has fewer public matches, or the guest view hits its limit, and you get fewer rows than you paid for, the amount for the missing rows is credited to your account balance automatically.

**Is it legal to scrape LinkedIn?**

Public availability is not permission for every use. You are responsible for LinkedIn's terms and applicable data-protection law. Processing personal data requires a lawful basis; limit collection and retention to your purpose.

**Why did my run end as ABORTED?**

A run no longer pauses as ABORTED when the timeout is too short; it ends SUCCEEDED with partial results and a nextCursor , as described above. ABORTED means the run was aborted. Use Abort gracefully to keep the rows collected so far and get a cursor; a plain abort stops the run without guaranteed delivery.

**How many results can I get?**

Up to 1,000 rows per input, subject to available matches, the run's cost limit, and Free-plan caps. Added profile or post rows reduce the remaining allowance.

**Why are some fields empty?**

LinkedIn may omit them, or a detail page may be unavailable. Salary is only returned when disclosed. Applicant bounds such as "Over 200" are not exact counts and remain null.

**Why do `leadAbsences` reasons look different from earlier runs?**

From November 2026 the reasons are English codes. Earlier runs returned Chinese-language labels; the table shows which new code each one became. stands for the Chinese note in full-width parentheses, now written in English. Field Earlier label (JSON-escaped) New value phones , emails , person , socials , org "\u672a\u9a8c\u8bc1\uff08 \uff09" not_verified ( ) , for example not_verified (no company name was parsed for this row) for org address , geo "\u672a\u9a8c\u8bc1\uff08 \uff09" not_verified ( ) , for example not_verified (this search card gave no coordinates; the job page jobLocation.geo was not read) web on rows that did not use the company page "\u672a\u9a8c\u8bc1\uff08 \uff09" not_verified ( ) , for example not_verified (the external website is in the company JSON-LD sameAs; this row did not use the company page) web on rows whose company page has no external website link "\u672a\u9a8c\u8bc1\uff08 \uff09" , with the web note above not_verified (the company page JSON-LD sameAs and url have no external website link)

**Do I need a LinkedIn account?**

Not for public job search. Optional profile enrichment with liAtCookie uses your authorized session and cannot guarantee access to restricted fields. Never share session values in support requests.

**Can I monitor one company?**

Yes. Supply its LinkedIn URL or ID in company , or use companyId . Compare jobId values in your own storage to identify repeats. Missing rows alone do not prove vacancies closed.

## Related jobs & talent sources

- [Bayt Job Postings | Company, City & Salary Text](bayt-com.md)
- [Fiverr Gigs & Service Pricing](fiverr-com.md)
- [Freelancer.com Projects & Bid Activity](freelancer-com.md)
- [Glassdoor jobs | US UK DE IN](glassdoor-com.md)
- [Indeed Jobs & Salary Research | 60+ Country Sites](indeed-com.md)
- [SEEK Job Listings | Salary Labels, Companies & Dates](seek-com.md)
- [Upwork Jobs & Freelance Demand](upwork-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
