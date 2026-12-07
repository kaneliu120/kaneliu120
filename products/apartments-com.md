# Apartments.com Rentals | US & Canada Apartments & Houses

**Apartments.com 租赁表｜美加公寓与独栋出租**

Real estate / 房产 · Source: apartments.com · Full web page: [https://kaneliu120.github.io/datasets/apartments-com/](https://kaneliu120.github.io/datasets/apartments-com/)

Public Apartments.com rental listings for the US or Canadian place you name, apartments and houses, one property per row with its rent range and contact phone, as a CSV file.

| | |
|---|---|
| Coverage | US Apartments.com rental listings, floorplans, available units, fee schedules, amenities and reviews, one row per entity. |
| Collection modes | Location search, URL input |
| Markets (4) | Auto-detect (default), United States (US), Canada (CA), All North America (US + CA) |
| Row contract | 1 row = 1 entity. Each row is one public Apartments.com rental property, with rent ranges and details to compare homes. |
| Output fields | 206 documented; free sample has 10 columns |
| Order size | 1–100,000 rows per shop order (default 200) |

## Where to get it

| Channel | Link |
|---|---|
| OpenData Shop | [Order as CSV or Excel (English product page)](https://shop.opendata.best/products/apartments-rentals) |
| OpenData Shop | [中文商品页](https://shop.opendata.best/products/apartments-rentals?lang=zh) |
| Free sample | [Online sample preview](https://shop.opendata.best/samples/apartments-rentals) |
| Free sample | [Download the sample CSV (no login)](https://shop.opendata.best/samples/apartments-rentals.csv) |
| Claude | [Connect Claude to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-claude) |
| Gemini | [Connect Gemini CLI to the OpenData MCP server](https://shop.opendata.best/pages/ai#ai-client-gemini) |
| MCP gateway | [OpenAPI description of this source's MCP tool](https://ai.opendata.best/s/apartments-com/openapi.json) |
| Apify Store | [Apify Actor apartments-com-rental-scraper](https://apify.com/lentic_clockss/apartments-com-rental-scraper) |
| x402 (USDC on Base) | [OpenAPI description, pay per row without an account](https://x402.opendata.best/s/apartments-com/openapi.json) |
| RapidAPI | [RapidAPI listing (Global Real Estate Data team)](https://rapidapi.com/opendata-best-global-real-estate-data/api/apartments-com-us-rentals-units-and-fees) |
| APIHub.io gateway | [OpenAPI 3.0 description of the APIHub.io gateway](https://ah-apartments-com.opendata.best/s/apartments-com/openapi.json) |
| n8n | [n8n-nodes-opendata-actors (OpenData Catalog node, source apartments-com)](https://www.npmjs.com/package/n8n-nodes-opendata-actors) |
| Wiki | [Encyclopedia article for this Actor / Worker](https://kaneliu120.github.io/wiki/actors/apartments-com/) |
| Wiki | [Directory of all public Apify Actors and Workers](https://kaneliu120.github.io/wiki/apify-actors/) |
| Hugging Face | [Sample CSV on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/samples/apartments-rentals.csv) |
| Hugging Face | [Product documentation on Hugging Face](https://huggingface.co/datasets/kane120/opendata-best-public-samples/blob/main/products/apartments-com.md) |
| Web page | [https://kaneliu120.github.io/datasets/apartments-com/](https://kaneliu120.github.io/datasets/apartments-com/) |

MCP endpoint for this source: `https://ai.opendata.best/s/apartments-com/mcp` · all sources: `https://ai.opendata.best/mcp` (MCP clients only).

x402 pay-per-call endpoint: `https://x402.opendata.best/s/apartments-com/v1/search` (402 quote, USDC on Base).

## Overview

You get a file with one row per rental property, read from public Apartments.com listings for your chosen place. You can compare apartment communities and individual homes.

You can see property names and locations, with listing links to review homes. Rent ranges include the lowest and highest listed amounts and the wording on the listing. Floor plan and unit counts help you compare building sizes. Published contact numbers let you contact the leasing office or, for some privately rented homes, the owner.

The file covers residential apartments, houses, condos, townhomes and rooms in the United States and Canada.

### What the file contains

- **Properties and locations.** You can identify each property by name and city or state, with a link to its public rental listing.
- **Rent ranges.** You get the lowest and highest listed rents, along with the rent range as written on the listing.
- **Building size and choice.** You can compare the number of floor plans and units to see how much choice each property offers.
- **Contact numbers.** You get the phone number published on the listing, usually a leasing office but sometimes the private owner.

### What does Apartments.com Scraper do?

Apartments.com Scraper collects current US and Canada rental listings from apartments.com, returning one entity per row.

- **Location, country, language, or URLs:** enter one place (`location`) or up to 25 places (`locations`), optionally set `country` (`US`, `CA`, or `ALL`) and `language` (`en`, `fr`, or `es`), or supply search, listing, or sitemap URLs in `startUrls` (`startUrls` wins).
- **25+ search filters:** rent, bedrooms, bathrooms, square feet, pets, 82 amenities, ratings, schools, move-in date, rental term, year built, keywords, excluded keys, and radius.
- **Child rows & enrichments:** `includeUnits` adds floorplans and available units; `includeReviews` adds reviews (each billed as a row). Optional switches add fees, photos, attachments, scores, features, maps, rent calendars, submarkets, similar listings, disclaimers, market stats, and tours.

### What data can you extract from Apartments.com?

The tables show the main fields; availability varies by listing, and missing values are left empty. Every row has `rowType`, `id`, `listingUrl`, `source`, and `scrapedAt`. Join child rows to listings with `parentId`.

#### Core identity, pricing and size

| Field | Description |
| --- | --- |
| `rowType`, `id`, `listingKey` | Entity (`listing`, `floorplan`, `unit`, `review`), stable ID, and short key |
| `propertyName`, `listingUrl` | Property name and Apartments.com listing link |
| `price`, `priceHigh`, `currency` | Lower and upper advertised monthly rent, plus `USD` or `CAD` |
| `rentRange`, `priceRange` | Rent and price range text as shown |
| `allInPricing`, `hasFeeTransparency` | All-in pricing and full fee-breakdown flags |
| `beds`, `bedsHigh`, `bedRange` | Bedroom range (`0` = studio) and summary text |
| `baths`, `sqft` | Bathroom count and floor area in sq ft |
| `specialOffer`, `status` | Move-in special and listing availability status |

#### Property profile, terms and policies

| Field | Description |
| --- | --- |
| `yearBuilt`, `lastRenovationDate`, `isNewConstruction` | Build year, last renovation date, and new-construction flag |
| `unitCount`, `availableUnitCount`, `storyCount` | Total building units, available units, and story count |
| `description`, `freshText` | Property description and freshness label |
| `leaseTerms`, `minLeaseTermMonths`, `maxLeaseTermMonths`, `standardLeaseTerm` | Rental term range, min/max/standard contract months |
| `isFurnished`, `isMultifamily`, `profileType` | Furnished, multifamily, and profile type (code or label) |
| `amenities`, `amenitiesRaw`, `amenityDetails` | Flat, raw, and structured amenity records |
| `popularAmenities`, `amenityCategories`, `highlightsRules` | Highlighted amenities, grouped categories, and highlight rules |
| `petPolicies`, `parkingPolicies`, `storagePolicies` | Pet, parking, and storage rules and fees |
| `includedUtilities`, `openingHours`, `languagesSpoken` | Included utilities, office hours, and languages spoken |
| `profileFees`, `detailCustomFees` | Profile fee schedule and property custom fees |
| `detailOnetimeExpenses`, `detailRecurringExpenses` | One-time and recurring property expenses |
| `specialty`, `specialties`, `specialtiesText` | Specialty housing object, bitmask, and labels |
| `apartmentStyle`, `listingStyle`, `listingSetting` | Building style, layout style, and setting code |
| `isPlusAdLevel`, `isFromFeed`, `lastFeedProcessedDate` | Premium ad tier, feed source flag, and last feed timestamp |
| `lastModifiedDate`, `showVerifiedBadge`, `uiFlags`, `partial` | Update timestamp, verified badge, display flags, and partial marker |

#### Location, schools, transit and scores

| Field | Description |
| --- | --- |
| `streetAddress`, `city`, `state`, `postalCode`, `country` | Street address, city, state, ZIP, and country code |
| `neighborhood`, `submarket`, `submarketId` | Neighborhood and submarket details |
| `latitude`, `longitude` | Coordinates when available |
| `schoolsList`, `colleges`, `transits` | Nearby schools, colleges, and transit stops |
| `walkScore`, `transitScore`, `bikeScore` | Walk, transit, and cycling scores |
| `walkLongDesc`, `transitLongDesc`, `bikeLongDesc` | Detailed walk, transit, and bike summaries |
| `carFriendlyScore`, `carFriendlyDesc`, `carFriendlyLongDesc` | Car-friendly score, label, and summary |
| `quietScore`, `quietDesc`, `quietLongDesc` | Quiet score, label, and summary |
| `soundScore`, `soundScoreCategory`, `soundScoreDetail` | Overall soundscore, noise category, and full breakdown |
| `soundTrafficCategory`, `soundAirportCategory`, `soundBusinessesCategory` | Traffic, airport, and business noise categories |

Score summaries, car-friendly, quiet, and soundscore fields are added by `includeWalkscore`.

#### Management, verified contacts and `leadAbsences`

| Field | Description |
| --- | --- |
| `telephone`, `phone` | Main listing phone number |
| `managementCompany`, `managementCompanyId`, `companyKey` | Management company name, ID, and key |
| `managementCompanyLogo`, `propertyLogo` | Management company and property logo URLs |
| `propertyWebsite`, `finderSiteUri`, `listHubUri` | Property website, finder link, and partner listing URI |
| `multimediaUrl`, `threeDScanUrl` | Video tour stream and 3D virtual-tour links |
| `hasLeadEmail`, `hasEmail`, `hasText` | Email inquiry, email contact, and SMS availability flags |
| `phones`, `org`, `web`, `address`, `geo` | Structured contact, organization, web, address, and geo records |
| `leadAbsences` | Reason each missing contact key is empty |

`leadAbsences` audits six keys: `phones`, `emails`, `person`, `org`, `web`, and `geo` using English codes (`not_on_list_page`, `gated`, `not_verified`, `not_collected`). Recipient emails and individual agent names are never collected.

#### Row types and optional enrichment

- **`listing`:** one property. **`floorplan`:** `modelName`, `beds`, `baths`, `sqft`, `price`. **`unit`:** `unitNumber`, `price`, `availabilityDate`. **`review`:** `reviewId`, `rating`, `text`, `submissionDate`.
- Optional switches: `includeFees` (`feesProperty`, `feesModels`), `includeRentCalendar` (`rentCalendar`), `includeTours` (`tourAvailability`), `includePhotos` (`images`), `includeAttachments` (`attachments`), `includeSimilar` (`similarListings`), `includePmcDisclaimer` (`pmcDisclaimer`), `includePlacards`, and `includeMarketStats` (`RUN_SUMMARY.marketStats`).
- Cross-run tracking: set `incrementalMode` to `emitChanged` or `newOnly` (with `stateKey`, `emitUnchanged`, `emitExpired`) to add `changeType` and `previousValue`.
- Rating fields: `rating`, `preciseBlendedRating`, `preciseRenterRating`, `communityRating`, `reviewCount`, `reviewsEmbedded`, `latestReview`.

### How to scrape Apartments.com

1. Open Apartments.com Scraper in Apify Console.
2. Enter `location`, or paste Apartments.com links into `startUrls`.
3. Set `maxItems` to `5` for a small first run.
4. Optionally add filters such as `maxRent` or `petPolicy`.
5. Click **Start** and wait for completion, then download the rows or read them through the API.

Empty input starts an example run for `Austin, TX` with at most 3 rows; normal charges apply. Filling a target field selects its input automatically.

#### Location search

Enter one city and state, such as `Austin, TX`. Add `radiusMiles` to widen the search around that place.

```json
{
  "location": "Austin, TX",
  "maxItems": 5,
  "maxRent": 2000,
  "minBeds": 1,
  "petPolicy": "dogs"
}
```

#### URL input

Supply one or more search, listing, or sitemap URLs in `startUrls`, as strings or objects with `url`. Apartments.com subdomains are accepted; `location` is then only a summary label. `sitemapSince` limits sitemap entries by reported modification date, not rental availability.

```json
{
  "startUrls": [{"url": "https://www.apartments.com/austin-tx/"}],
  "maxItems": 5
}
```

### What you can do with it

- Sort by the lowest listed rent to compare starting costs.
- Compare rent ranges for properties in the same city.
- Sort by the number of units to compare building sizes.

### Why use Apartments.com Scraper?

- **Row-based charges:** pay for delivered rows plus the start fee, not pages attempted.
- **Separate entities:** analyze properties, floorplans, units, and reviews as individual rows.
- **Server-side filters:** narrow by rent, beds, pets, amenities, ratings, schools, and move-in date before paying for rows.
- **Partial results & clear errors:** A run that reaches its timeout delivers the rows collected so far and gives you a cursor to continue. Failures write structured details to `ERROR_SUMMARY`.
- **Audited contacts:** unavailable contact fields are never invented; `leadAbsences` explains every omission.
- **Multi-URL & zero setup:** pass multiple supported URLs in one run with no proxy configuration needed.

## 中文说明

每条是一处 Apartments.com 公开出租物业，附租金区间和详情，方便比较住房。填写“城市、街区或邮编”，还可选择预算、卧室数和“房产类型”。

你会得到一份文件，每条是一处出租物业，来自所选地点在 Apartments.com 上的公开房源。你可以比较公寓社区和单独出租的住宅。

你可以查看物业名称和位置，通过房源链接了解住房。租金区间包括页面所列的最低与最高租金，以及页面上的原文。户型数量和住宅套数方便你比较楼盘规模。公开的联系电话可用于联系租赁办公室；部分私人出租住宅的电话则可联系业主。

文件覆盖美国和加拿大的住宅公寓、独栋、产权公寓、联排和单间。

- **物业与位置**：你可以通过名称、城市或州辨认各处物业，并查看其公开出租房源链接。
- **租金区间**：你会得到页面所列的最低与最高租金，以及按页面原文保留的租金区间。
- **楼盘规模与选择**：你可以比较户型数量和住宅套数，了解各处物业提供多少选择。
- **联系电话**：你会得到房源公开的电话号码，通常属于租赁办公室，有时属于私人业主。

**用法**

- 按页面所列的最低租金排序，比较起租价格。
- 比较同一城市各处物业的租金区间。
- 按住宅套数排序，比较楼盘规模。

**限制**

- 每笔订单覆盖美国或加拿大的一个地点；无法识别的地点会返回空文件。
- 不包含办公及商业租赁、直接邮箱和预约看房。
- 可要 1 至 100,000 条，缺失的信息保持为空。

## Input parameters

All 72 parameters of the Apify Actor `lentic_clockss/apartments-com-rental-scraper` (from its input schema).

| Parameter | Title | Type | Default / allowed | What it does |
|---|---|---|---|---|
| `location` | Location | string | — | Enter a US or Canada city, state/province, ZIP code, or Canadian postal code/FSA (such as Austin, TX; Toronto, ON; Montréal, QC; or M5V 2T6). Start URLs or Locations list take priority when supplied. |
| `locations` | Locations (batch) | array | — | Optional list of multiple US or Canada cities, states/provinces, ZIP codes, or Canadian postal codes/FSAs (up to 25 places). Used instead of Location when supplied. |
| `country` | Country market | string | default `""`; one of ``, `US`, `CA`, `ALL` | Optional country market override: US, CA, or ALL (searches both US and Canada). Leave empty to infer automatically from Location, Locations, or Start URLs. |
| `language` | Listing language | string | default `""`; one of ``, `en`, `fr`, `es` | Optional language for localized listing descriptions (en, fr, or es). Leave empty to use English or infer from /fr/ and /es/ Start URLs. |
| `startUrls` | Start URLs | array | — | Enter Apartments.com US, Canada, /fr/, or /es/ search, listing, or sitemap URLs, including URLs on its subdomains. These are used instead of Location. |
| `maxItems` | Maximum rows per location or URL | integer | default `70`; 1–200 | Maximum rows per location or Start URL, from 1 to 200; default 70. Listings, floorplans, units, and reviews count together, subject to your total cost limit and the free-plan limit of 200 rows per run and 10 runs. |
| `propertyType` | Property type | string | default `"apartments"`; one of `apartments`, `apartments_only`, `houses`, `condos`, `townhomes`, `rooms`, `all` | Select a rental property category. The default ('apartments') returns all rental types in the area; choose 'apartments_only', 'houses', 'condos', 'townhomes', or 'rooms' to filter by category. |
| `maxPages` | Maximum search pages | integer | default `1`; 1–18 | Optional page limit from 1 to 18. Leave at the default for normal runs; increasing this does not increase the row allowance. |
| `scrapeDetails` | Apply detail-failure threshold | boolean | default `false` | Basic listing details are already requested in normal runs. Enable this to apply maxDetailFailRatio after at least two detail attempts. |
| `includeUnits` | Include floorplans and available units | boolean | default `false` | Add separate floorplan and available unit rows with parent listing identity and location. Each row is billed and counts toward maxItems. |
| `minRent` | Minimum monthly rent | integer | 0–… | Only return listings with monthly rent at or above this amount in US dollars. |
| `maxRent` | Maximum monthly rent | integer | 0–… | Only return listings with monthly rent at or below this amount in US dollars. |
| `minBeds` | Minimum bedrooms | integer | 0–10 | Minimum number of bedrooms, from 0 to 10. Use 0 for Studio. |
| `maxBeds` | Maximum bedrooms | integer | 0–10 | Maximum number of bedrooms, from 0 to 10. |
| `minBaths` | Minimum bathrooms | number | 0–10 | Minimum number of bathrooms, from 0 to 10. Half baths such as 1.5 are allowed. |
| `maxBaths` | Maximum bathrooms | number | 0–10 | Maximum number of bathrooms, from 0 to 10. |
| `minSqft` | Minimum square feet | integer | 0–… | Minimum floor area in square feet. |
| `maxSqft` | Maximum square feet | integer | 0–… | Maximum floor area in square feet. |
| `petPolicy` | Pet policy | string | one of `dogs`, `cats`, `dogs_and_cats`, `no_pets` | Only return listings that match this pet policy. |
| `amenities` | Amenities | array | — | Amenity codes that listings must offer. Examples: "WASHER_DRYER", "AIR_CONDITIONING", "DISHWASHER", "BALCONY", "POOL", "GYM", "PARKING", "GARAGE_PARKING", "HARDWOOD_FLOORS", "EV_CHARGING", "FURNISHED", "GATED", "WALK_IN_CLOSETS", "DOG_PARK". |
| `optionFlags` | Listing option flags | array | — | Named listing flags to require. Examples: "noBrokerFee", "isNew", "isForRentByOwner", "isNewConstruction", "rentByRoom", "acceptingApplications", "hasVideo", "has3DTour", "hasInPersonTour", "hasSelfGuidedLiveVideoTour". |
| `homeStyles` | Building styles | array | — | Building style codes. Examples: "DUPLEX", "NEW_CONSTRUCTION", "FEWER_THAN_50_UNITS", "WALK_UP", "BROWNSTONE", "PRE_WAR". |
| `minRating` | Minimum property rating (1-5) | integer | 1–5 | Minimum overall property rating, from 1 to 5. |
| `renterRating` | Minimum renter review rating (1-5) | integer | 1–5 | Minimum renter review rating, from 1 to 5. |
| `schoolRatingMin` | Minimum school rating (1-10) | integer | 1–10 | Minimum rating of nearby schools, from 1 to 10. |
| `schoolLevels` | School levels | array | — | School levels to apply the school rating to: "elementary", "middle", "high". |
| `specialty` | Specialty housing | array | — | Specialty housing types: "senior", "military", "student", "corporate", "short_term", "income_restricted". |
| `dealType` | Pricing and deal filters | array | — | Pricing and deal filters: "rent_special", "best_value", "top_deal", "luxury", "cheap". |
| `moveInDate` | Latest move-in date | string | — | Latest move-in date, in YYYY-MM-DD format. |
| `availableOnMin` | Earliest availability date | string | — | Earliest date a unit becomes available, in YYYY-MM-DD format. |
| `availableOnMax` | Latest availability date | string | — | Latest date a unit becomes available, in YYYY-MM-DD format. |
| `minLeaseMonths` | Minimum contract months | integer | 1–60 | Minimum rental term in months, from 1 to 60. |
| `maxLeaseMonths` | Maximum contract months | integer | 1–60 | Maximum rental term in months, from 1 to 60. |
| `minYearBuilt` | Minimum year built | integer | 1800–2100 | Earliest year the building was built. |
| `maxYearBuilt` | Maximum year built | integer | 1800–2100 | Latest year the building was built. |
| `keywords` | Keywords | string | — | Free-text keywords to match in listing text. |
| `radiusMiles` | Search radius (miles) | number | 0.1–100 | Search radius around the location in miles, from 0.1 to 100. |
| `rowLayout` | Row layout | string | default `"rows"`; one of `rows`, `legacy` | This Actor always returns one entity per row. Keep rows selected; nested output is not available. |
| `maxDetailFailRatio` | Maximum detail failure ratio | number | default `0.5`; 0–1 | With scrapeDetails enabled, fail if failed detail attempts divided by all detail attempts exceeds this value, after at least two attempts. Use a value from 0 to 1. |
| `requestDelayMillis` | Pause between requests (milliseconds) | integer | default `500`; 0–10000 | Pause between listing requests, from 0 to 10000 milliseconds. The default is 500. |
| `blockImages` | Reduce image loading | boolean | default `true` | Leave at the default for normal runs. Use includePhotos to request image information in the output. |
| `deepCoverage` | Broader area coverage | boolean | default `false` | Request broader coverage when a large area has more listings than a normal search returns. This can take longer and does not guarantee complete inventory. |
| `optionMask` | Advanced search filter | integer | — | Optional numeric search-filter value. Leave empty unless you know the Apartments.com value needed for your search. |
| `sitemapSince` | Earliest sitemap modification date | string | — | For sitemap Start URLs, keep entries whose reported modification date is on or after this date. Use YYYY-MM-DD; this is not the rental availability date. |
| `includePhotos` | Include photos and additional listing information | boolean | default `false` | Request listing photos and available neighborhood, language, and other listing information. Some listings may not provide these fields. |
| `includeAttachments` | Include high-resolution media attachments | boolean | default `false` | Attach structured high-resolution gallery photos, captions, and video tour stream links. |
| `includePlacards` | Recover summary cards when detail fails | boolean | default `false` | Request summary placard cards as a fallback if individual listing details are unavailable. |
| `includeFees` | Include fees | boolean | default `false` | Request property, floorplan, and unit fees when available. Also enables available floorplan and unit rows, each billed and counted toward maxItems. |
| `includeWalkscore` | Include walking, transit, and cycling scores | boolean | default `false` | Request available walking, transit, and cycling scores and their descriptions. |
| `includeReviews` | Include review rows | boolean | default `false` | Add separate review rows with parent listing identity and location. Each review row is billed and counts toward maxItems. |
| `includeFeatures` | Include property and unit features | boolean | default `false` | Request available community and unit feature lists. |
| `includePropertyMap` | Include property-map information | boolean | default `false` | Request available property-map information. Not every listing supplies a map. |
| `includeRentCalendar` | Include rent calendars | boolean | default `false` | Request available move-in rent-calendar information for up to rentCalendarMaxUnits units per listing. Also enables floorplan and unit rows, each billed and counted toward maxItems. |
| `includeSubmarket` | Include submarket information | boolean | default `false` | Request available submarket names, identifiers, and geographic information. |
| `includeTours` | Include tour information | boolean | default `false` | Request available tour types, settings, dates, and unit virtual-tour links. Also enables floorplan and unit rows, each billed and counted toward maxItems. |
| `includeSimilar` | Include similar nearby listings | boolean | default `false` | Attach nearby comparable rental cards and count on each listing row. |
| `includePmcDisclaimer` | Include management company disclaimer | boolean | default `false` | Request state or province fee/pricing disclaimer text from the property management company when available. |
| `includeMarketStats` | Include search market statistics | boolean | default `false` | Record authoritative total listing count, newly listed count, and search facets in RUN_SUMMARY.marketStats. |
| `incrementalMode` | Incremental collection mode | string | default `"off"`; one of `off`, `emitChanged`, `newOnly`, `diff_only`, `state_track` | Track listings, floorplans, units, and reviews across runs in a named key-value store snapshot. Choose emitChanged to output only new or changed rows, or newOnly to output only newly seen rows. |
| `stateKey` | Incremental state key | string | — | Optional custom key for cross-run incremental state storage. Leave empty to derive automatically from the search target. |
| `emitUnchanged` | Emit unchanged rows | boolean | default `false` | When incremental mode is enabled, also emit unchanged rows with changeType set to unchanged. |
| `emitExpired` | Emit expired rows | boolean | default `false` | When incremental mode is enabled and a full target completes, emit previously tracked rows no longer present with changeType set to expired. |
| `rentCalendarMaxUnits` | Maximum units for rent calendars | integer | default `3`; 1–10 | Maximum units per listing to request rent-calendar information for, from 1 to 10. Only applies when rent calendars are requested. |
| `fields` | Output fields | array | — | Optional output field names, such as propertyName, telephone, and walkScore; requested fields can enable additional data requests. Leave empty or use ["*"] for all available fields; required row identifiers are retained. |
| `commute` | Approximate commute area | object | — | Optional object with latitude, longitude, commuteMinutes, and transportationMethod (1 car, 2 transit, 3 bicycle, 4 walking). Filtering uses an enclosing area rather than an exact travel-time boundary, and listings without coordinates can remain. |
| `geog` | Advanced geographic search | object | — | Optional Apartments.com geographic object with type, id, box, and c values. Leave empty to search by Location or Start URLs. |
| `geogSlice` | Developer test setting | string | — | Leave empty. Used only by the developer for testing. |
| `harvestSeeds` | Developer test collection setting | boolean | default `false` | Leave disabled. Used only by the developer for testing. |
| `excludeListingKeys` | Exclude listing keys | array | — | Optional list of 5-to-8-character Apartments.com listing keys to exclude from search results. |
| `sort` | Sort order | string | — | Optional sort order. Supported values: "default", "lowest_rent", "newest", "highest_rent", "has_video", "has_3d_tour", "recently_updated". Leave empty for the source order. |
| `workerBaseUrl` | Developer test URL | string | — | Leave empty. Used only by the developer for testing. |
| `cursor` | Continue from cursor | string | — | Continue a run that stopped at its time limit or was aborted gracefully: paste RUN_SUMMARY.nextCursor from that run and keep the rest of the input the same. A cursor works once and is valid for 6 hours. Usually leave empty. |

### Example input

**Optional data and output**

```json
{
  "location": "Denver, CO",
  "maxItems": 20,
  "minRent": 1200,
  "maxRent": 2500,
  "amenities": [
    "WASHER_DRYER",
    "POOL"
  ],
  "includeFees": true
}
```

## Output fields

| Field | Type | Title | Description |
|---|---|---|---|
| `rowType` | string | Row type |  |
| `id` | string | Stable row ID |  |
| `parentId` | string | Parent listing ID |  |
| `parentName` | string | Parent property name |  |
| `parentUrl` | string | Parent listing URL |  |
| `listingId` | string | Listing ID |  |
| `listingKey` | string | Listing key (7-char opaque) |  |
| `propertyName` | string | Property name |  |
| `listingUrl` | string | Listing URL |  |
| `source` | string | Source |  |
| `sourceLayer` | string | Source detail |  |
| `price` | number \| integer | Price |  |
| `lowPrice` | number | Alternative lower rent | Alternative lower advertised rent when supplied; price is the usual lower-rent field. |
| `highPrice` | number | Alternative upper rent | Alternative upper advertised rent when supplied; priceHigh is the usual upper-rent field. |
| `priceHigh` | number | High price |  |
| `enrichErrors` | array | Enrichment errors |  |
| `city` | string | City |  |
| `state` | string | State |  |
| `postalCode` | string | Postal code |  |
| `country` | string | Country |  |
| `currency` | string | Currency code (USD / CAD) |  |
| `attachments` | array | Media attachments |  |
| `attachmentCount` | integer | Media attachment count |  |
| `multimediaUrl` | string | Video tour URL |  |
| `threeDScanUrl` | string | 3D virtual tour URL |  |
| `similarListings` | array | Similar nearby listings |  |
| `similarCount` | integer | Similar listings count |  |
| `pmcDisclaimer` | string | Management company disclaimer |  |
| `changeType` | string | Incremental change type |  |
| `previousValue` | object | Incremental previous value |  |
| `streetAddress` | string | Street address |  |
| `telephone` | string | Phone |  |
| `phone` | string | Phone number |  |
| `floorplanCount` | integer | Floorplan count |  |
| `unitCount` | integer | Units in building |  |
| `availableUnitCount` | integer | Units available |  |
| `floorplanId` | string | Floorplan row ID |  |
| `modelKey` | string | Model key |  |
| `modelName` | string | Floorplan name |  |
| `rentalKey` | string | Rental key |  |
| `unitId` | string | Unit row ID |  |
| `unitKey` | string | Unit key |  |
| `unitNumber` | string | Unit number |  |
| `beds` | number | Beds (low) |  |
| `bedsHigh` | number | Beds (high; Studio=0) |  |
| `baths` | number | Baths |  |
| `sqft` | number | Sqft (low) |  |
| `sqftHigh` | number | Sqft (high) |  |
| `availabilityText` | string | Availability text |  |
| `availabilityDate` | string | Availability date |  |
| `floorPlanImage` | string | Floorplan image |  |
| `bestValueText` | string | Best value text |  |
| `deposit` | string \| number | Unit deposit |  |
| `rentPricingType` | integer \| string | Rent pricing type |  |
| `showApplyExternal` | boolean | Show external apply |  |
| `matchType` | integer \| string | Availability match type |  |
| `virtualTourUri` | string | Virtual tour URI |  |
| `domFloorplans` | array | Floorplans (legacy layout) |  |
| `units` | array | Units (legacy layout) |  |
| `bedRange` | string | Bed range |  |
| `rentRange` | string | Rent range |  |
| `priceRange` | string | Price range |  |
| `leaseTerms` | string | Rental terms |  |
| `reviewId` | string | Review ID |  |
| `title` | string | Review title |  |
| `text` | string | Review text |  |
| `rating` | number | Rating |  |
| `preciseBlendedRating` | number | Precise blended rating |  |
| `preciseRenterRating` | number | Precise renter rating |  |
| `communityRating` | number | Community rating |  |
| `reviewCount` | integer | Review count |  |
| `latestReview` | object | Latest review |  |
| `reviewsEmbedded` | array | Embedded reviews (detail) |  |
| `reviews` | array \| object | Reviews (enrichment) |  |
| `submissionDate` | string | Review submission date |  |
| `positiveFeedbackCount` | integer | Review helpful votes |  |
| `isOwner` | boolean | Review by owner |  |
| `detailError` | string | Detail fetch error |  |
| `scrapedAt` | string | Scraped at |  |
| `description` | string | Description |  |
| `managementCompany` | string | Management company |  |
| `managementCompanyId` | integer \| string | Management company ID |  |
| `propertyWebsite` | string | Property website |  |
| `finderSiteUri` | string | Finder site URI |  |
| `submarket` | string | Submarket |  |
| `submarketId` | integer \| string | Submarket ID |  |
| `submarketDetail` | object | Submarket detail |  |
| `yearBuilt` | integer | Year built |  |
| `storyCount` | integer | Story count |  |
| `adLevel` | integer \| string | Ad level (int) |  |
| `isPlusAdLevel` | boolean | Is plus ad level |  |
| `isFromFeed` | boolean | Is from feed |  |
| `lastModifiedDate` | string | Last modified date |  |
| `lastFeedProcessedDate` | string | Last feed processed date |  |
| `hasLeadEmail` | boolean | Has lead email |  |
| `hasEmail` | boolean | Has email |  |
| `hasText` | boolean | Has text |  |
| `isFurnished` | boolean | Is furnished |  |
| `isMultifamily` | boolean | Is multifamily |  |
| `status` | integer \| string | Status |  |
| `hasFeeTransparency` | boolean | Has fee transparency |  |
| `freshText` | string | Fresh text |  |
| `listingStyle` | string | Listing style |  |
| `apartmentStyle` | integer \| string | Apartment style |  |
| `specialty` | object | Specialty |  |
| `specialOffer` | object | Special offer |  |
| `listingSetting` | object | Listing setting |  |
| `uiFlags` | object \| integer | UI flags |  |
| `allInPricing` | integer \| boolean | All-in pricing flag |  |
| `companyKey` | string | Management company key |  |
| `openingHours` | array | Opening hours |  |
| `schoolsList` | array | Schools |  |
| `colleges` | array | Colleges |  |
| `amenities` | array | Amenities |  |
| `amenitiesRaw` | array | Amenities raw |  |
| `amenityDetails` | array | Amenity details |  |
| `highlightsRules` | object | Highlights rules |  |
| `listHubUri` | string | ListHub URI |  |
| `showVerifiedBadge` | boolean | Show verified badge |  |
| `languagesSpoken` | array | Languages spoken |  |
| `petPolicies` | array | Pet policies |  |
| `parkingPolicies` | array | Parking policies |  |
| `transits` | array | Transits |  |
| `profileFees` | array | Profile fees |  |
| `detailCustomFees` | array | Detail custom fees |  |
| `detailOnetimeExpenses` | array | Detail one-time expenses |  |
| `detailRecurringExpenses` | array | Detail recurring expenses |  |
| `feesProperty` | object | Property fees |  |
| `feesModels` | array | Model fees |  |
| `feesUnits` | array | Unit fees |  |
| `feesModelCount` | integer | Model fee count |  |
| `feesUnitCount` | integer | Unit fee count |  |
| `onetimeExpenses` | array | One-time expenses |  |
| `recurringExpenses` | array | Recurring expenses |  |
| `customFees` | array | Custom fees |  |
| `walkScore` | number | Walk score |  |
| `transitScore` | number | Transit score |  |
| `bikeScore` | number | Bike score |  |
| `walkScoreDesc` | string | Walk score description |  |
| `transitDesc` | string | Transit description |  |
| `bikeDesc` | string | Bike description |  |
| `features` | object | Features |  |
| `propertyMap` | object | Property map |  |
| `tourAvailability` | object | Tour availability |  |
| `rentCalendar` | array | Rent calendar |  |
| `virtualTourUnits` | object | Virtual tour units |  |
| `images` | array | Images |  |
| `imageUrl` | string | Image URL |  |
| `neighborhood` | string | Neighborhood |  |
| `county` | string | County |  |
| `feedType` | string | Feed type |  |
| `profileType` | integer \| string | Profile type |  |
| `isGreystar` | boolean | Is Greystar |  |
| `isTierTwo` | boolean | Is tier two |  |
| `minBeds` | number | Min beds |  |
| `leadFormConfig` | object | Lead form config |  |
| `partial` | boolean | Partial record |  |
| `channel` | string | Collection method |  |
| `sitemapLastmod` | string | Sitemap lastmod |  |
| `seed` | object \| null | Search reference | Additional search reference metadata when present. |
| `phones` | array | Phones |  |
| `emails` | array | Emails |  |
| `address` | object \| null | Address |  |
| `geo` | object \| null | Geo coordinates |  |
| `person` | object \| null | Contact person |  |
| `org` | object \| null | Organization |  |
| `web` | object \| null | Web presence |  |
| `leadSource` | string \| null | Lead source |  |
| `leadReveal` | string \| null | Lead reveal mechanism |  |
| `leadAbsences` | object \| null | Lead absences (reasons for missing lead fields) |  |
| `priceText` | string \| null | Price text |  |
| `latitude` | number \| null | Latitude |  |
| `longitude` | number \| null | Longitude |  |
| `hasVirtualTour` | boolean \| null | Has virtual tour |  |
| `minLeaseTermMonths` | integer \| null | Minimum contract months |  |
| `maxLeaseTermMonths` | integer \| null | Maximum contract months |  |
| `standardLeaseTerm` | string \| integer \| null | Standard rental term |  |
| `managementCompanyLogo` | string \| null | Management company logo |  |
| `hasReviews` | boolean | Has reviews |  |
| `jsonLdFloorplans` | array | JSON-LD floorplans (legacy layout) |  |
| `parentLocation` | string | Parent location |  |
| `reviewRatingStarAverage` | number | Review average star rating |  |
| `popularAmenities` | array | Popular amenities |  |
| `amenityCategories` | array | Amenity categories |  |
| `specialties` | integer | Specialties bitmask |  |
| `specialtiesText` | string | Specialties |  |
| `isNewConstruction` | boolean | Is new construction |  |
| `lastRenovationDate` | string | Last renovation date |  |
| `storagePolicies` | array | Storage policies |  |
| `includedUtilities` | array | Included utilities |  |
| `propertyLogo` | string | Property logo |  |
| `carFriendlyScore` | number | Car-friendly score |  |
| `carFriendlyDesc` | string | Car-friendly description |  |
| `carFriendlyLongDesc` | string | Car-friendly summary |  |
| `quietScore` | number | Quiet score |  |
| `quietDesc` | string | Quiet description |  |
| `quietLongDesc` | string | Quiet summary |  |
| `walkLongDesc` | string | Walk score summary |  |
| `transitLongDesc` | string | Transit score summary |  |
| `bikeLongDesc` | string | Bike score summary |  |
| `soundScore` | number | Soundscore |  |
| `soundScoreCategory` | integer | Soundscore category |  |
| `soundTrafficCategory` | integer | Traffic noise category |  |
| `soundAirportCategory` | integer | Airport noise category |  |
| `soundBusinessesCategory` | integer | Business noise category |  |
| `soundScoreDetail` | object | Soundscore detail |  |

## Sample preview

All 2 rows of the free sample, one column per line; personal contact columns removed and emails masked. [Full sample CSV](https://shop.opendata.best/samples/apartments-rentals.csv)

| Column | Row 1 | Row 2 |
|---|---|---|
| `propertyName` | 3 bed terrace near the river | 2 bed apartment near the park |
| `city` | Austin | Austin |
| `state` | TX | TX |
| `price` | $685,000 | $2,150/mo |
| `lowPrice` | $685,000 | $2,150/mo |
| `highPrice` | $685,000 | $2,150/mo |
| `telephone` | +1-555-0100 | +1-555-0100 |
| `floorplanCount` | 87 | 87 |
| `unitCount` | 87 | 87 |
| `listingUrl` | https://www.apartments.com/listing/10481234 | https://www.apartments.com/listing/20489901 |

Direct email addresses are not included; published phones can belong to a leasing office or a private owner.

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
Use the OpenData MCP server to collect Apartments.com Rentals data. Request: City, neighborhood or ZIP code: Chicago, IL. Return up to 20 rows (one row per entity) as a table with these columns: propertyName, city, state, price, lowPrice, highPrice, telephone, floorplanCount, unitCount, listingUrl. Tell me how many rows were delivered and what they cost before showing them.
```

**Prompt to analyse the CSV**

```text
I attached a CSV export of Apartments.com Rentals (10 columns, one row per entity). Sort by the lowest listed rent to compare starting costs. Compare rent ranges for properties in the same city. Sort by the number of units to compare building sizes. Use only the values in the file and point out empty columns instead of guessing. Note: Direct email addresses are not included; published phones can belong to a leasing office or a private owner.
```

## n8n, Clay and Make

All three run `lentic_clockss/apartments-com-rental-scraper` with your Apify token; cap spending with `maxTotalChargeUsd`.

**Apify API**

```bash
curl -X POST "https://api.apify.com/v2/acts/lentic_clockss~apartments-com-rental-scraper/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"location": "Denver, CO", "maxItems": 20, "minRent": 1200, "maxRent": 2500, "amenities": ["WASHER_DRYER", "POOL"], "includeFees": true}'
```

**n8n**: Apify node ([integration docs](https://docs.apify.com/platform/integrations/n8n)) → *Run an Actor and get dataset* → Actor `lentic_clockss/apartments-com-rental-scraper` → paste the example input. Or the [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) community node with *Max Total Charge (USD)* (`maxTotalChargeUsd`, default $1).

**Clay**: *Run Apify Actor* ([Clay × Apify](https://www.clay.com/integrations/data-provider/apify)); replace the `{{…}}` placeholder with a column reference.

```json
{
  "actorId": "lentic_clockss/apartments-com-rental-scraper",
  "input": {
    "location": "{{Location}}",
    "maxItems": 20,
    "minRent": 1200,
    "maxRent": 2500,
    "amenities": [
      "WASHER_DRYER",
      "POOL"
    ],
    "includeFees": true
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

### How much does it cost to scrape Apartments.com?

The Actor uses pay-per-event pricing. The start event costs $0.005 per allocated GB, minimum one event; at the default 256 MB the start fee is $0.005. Platform usage is included.

| Apify plan | Start fee at 256 MB | Price per row | Price per 1,000 rows |
| --- | --- | --- | --- |
| Free | $0.005 | $0.0030 | $3.00 |
| Starter | $0.005 | $0.0030 | $3.00 |
| Scale | $0.005 | $0.0026 | $2.60 |
| Business | $0.005 | $0.0022 | $2.20 |
| Platinum | $0.005 | $0.0020 | $2.00 |
| Diamond | $0.005 | $0.0016 | $1.60 |

`maxItems` applies to each location or Start URL, defaults to 70, and accepts up to 200. All row types share that allowance: five rows with units enabled does not mean five properties plus free child rows.

Free Apify plan runs are capped at 200 rows, and free users have 10 runs of this Actor. The whole run also stops at **Maximum cost per run** (`maxTotalChargeUsd` in the API).

Example: five delivered rows on the Free plan at 256 MB cost $0.005 + 5 × $0.003 = **$0.020**. A listing, two floorplans, and two units are five billed rows.

The Apify Free plan includes **$5.00** in monthly usage credit (about **1,666 rows** at `$0.003` per row).

### Limitations

- One order covers one US or Canadian place; an unknown place returns an empty file.
- Office and commercial leases, direct email addresses and tour scheduling are not included.
- You can request 1 to 100,000 rows, and missing information stays empty.

- Covers US and Canada rentals on Apartments.com only (not property sales, zero-inventory territories such as PR/VI/GU, or external sites).
- Does not guarantee complete city inventory, even with `deepCoverage`.
- Child rows share `maxItems`; attribute lists cap at 50; commute filters use an enclosing box; keep `rowLayout` at `rows`.
- Plain (non-graceful) aborts stop immediately and deliver nothing.

## FAQ

**What information is in the Apartments.com rentals file?**

Each row describes a rental property, with its name, location and listing link. You can compare the lowest and highest listed rents, with the rent range kept as written. Floor plan and unit counts help you compare building sizes. The published contact number usually reaches a leasing office but can belong to a private owner. Missing details stay empty.

**How do I set the city, budget and bedrooms for an Apartments.com order?**

Type a US or Canadian place into City, neighborhood or ZIP code, for example Chicago, IL, Austin, TX or Toronto, ON. Use the Maximum monthly rent in US dollars and Minimum bedrooms choices to narrow the list, and pick a Property type, such as Houses, or an Order of results, such as Lowest rent first, if you like. The location is required; the other choices are optional. Then set a whole-number maximum of rows.

**Does Apartments.com data include commercial leases or landlord emails?**

No. The file covers residential apartments and single-family rentals by default; office and commercial leases are not included. Direct emails are not collected; rows hold the contact phone the listing shows, which for a home let by a private owner can be the owner's own number. Tour scheduling is not part of the product. An order can ask for 1 to 100,000 rows.

**How can I compare rent ranges for apartments in Austin and Chicago?**

Place one Apartments.com order for Austin and one for Chicago with the same bedroom count and budget. Compare rent ranges, floor plan counts and numbers of units between cities. Keep the published contact numbers so you can call about properties on your shortlist.

**When is an Apartments.com rentals file delivered?**

Most orders arrive within 24–48 hours of payment and at the latest within 72 hours. Listings are read after you order, so rents and unit counts are those shown on that day. If the city and filters give fewer properties than the rows you paid for, the amount for the missing rows is credited to your account balance automatically. Download the CSV from your order page.

**Is it legal to scrape Apartments.com?**

This Actor collects public listing information. You are responsible for Apartments.com terms and applicable data-protection law; personal data requires a lawful basis.

**Why did my run end as ABORTED?**

Timeout runs end SUCCEEDED with partial results. ABORTED means manual abort; use Abort gracefully to keep collected rows and a cursor.

**How many results can I get?**

Request 1–200 rows per location or URL via maxItems (free-plan cap: 200 rows per run).

**Why are some fields empty?**

Listings omit unpublished attributes, and recipient emails or agent names are never collected; see leadAbsences .

**Can I request only houses, condos, or townhomes?**

Yes: set propertyType to houses , condos , townhomes , rooms , or apartments_only ( apartments returns all types).

**Why did my free-plan run stop after 10 runs?**

Free-plan users have a 10-run allowance on this Actor, noted in the run status message.

**What happens when listing details fail?**

Incomplete rows are skipped or carry detailError ; with scrapeDetails enabled, exceeding maxDetailFailRatio fails the run.

## Related real estate sources

- [99.co Singapore Property Listings | Prices, Area & Type](ninetynine-co-sg.md)
- [Bayut Listings | UAE, Saudi Arabia, Egypt & Gulf Property](bayut-com.md)
- [Booli Sweden Homes | List Prices, Sold Prices & Agencies](booli-se.md)
- [Craigslist Housing | City Site Rentals & For-Sale Posts](craigslist-com.md)
- [Daft.ie Irish Listings | Ireland Residential Sale & Rent](daft-ie.md)
- [Dot Property Listings | Price, Beds & Indoor Area](dotproperty-com.md)
- [FINN.no Norway Property Listings | Sale & Rent](finn-no.md)
- [Funda Netherlands Listings | Koop & Huur Home Prices](funda-nl.md)
- [Hepsiemlak Turkey Property Listings | Sale & Rent](hepsiemlak-com.md)
- [Idealista Listings | Spain, Italy & Portugal Real Estate](idealista-com.md)
- [Immobiliare.it Listings | Italy Real Estate & Energy Class](immobiliare-it.md)
- [ImmoScout24 & Fotocasa Listings | Prices, Rooms & Area](immobilienscout24-com.md)
- [Metrocuadrado Colombia Listings | Prices, Area & Estrato](metrocuadrado-com.md)
- [Naver Land Listings | South Korea Real Estate & Jeonse](naver-com.md)
- [OpenSooq Listings | 20 MENA Markets Real Estate Classifieds](opensooq-com.md)
- [Otodom Poland Property Listings | Sale & Rent](otodom-pl.md)
- [Properati Colombia Sale & Rent Listings | Prices & Area](properati-com-co.md)
- [Property Finder Listings | Gulf Real Estate & Agent Contacts](propertyfinder-ae.md)
- [PropertyGuru Listings | Singapore & Malaysia Real Estate](propertyguru-com.md)
- [realestate.com.au Listings | AU Sale, Rent & Sold Properties](ealestate-com-au.md)
- [Realtor.ca Canadian Listings | MLS Residential Sale & Rent](realtor-ca.md)
- [Realtor.com Agents | Directory Profiles & Office Phone](realtor-com-agents.md)
- [Realtor.com US Listings | Sale & Rent Prices, Beds & MLS](realtor-com.md)
- [Rightmove UK Listings | UK Residential Sale & Rent](rightmove-com.md)
- [SeLoger France Property Listings | Prices, Rooms & DPE](seloger-com.md)
- [SUUMO Japan Property Listings | Rent & Sale Homes](suumo-com.md)
- [Zillow US Home Listings | Prices, Comps & Zestimates](zillow-com.md)
- [Zonaprop Argentina Listings | Prices, Expensas & Area](zonaprop-com-ar.md)
- [Zoopla UK Property Listings | Sale, Rent & Sold Prices](zoopla-co-uk.md)
- [Zumper US Rental Listings | Rent Ranges, Beds & Phones](zumper-com.md)

_Generated 2026-11-30 from the live shop catalog, the Actor schemas and README, and the channel configs. Every link returned HTTP 200 when generated._
