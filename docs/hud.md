# hud

A [dbdcx](https://github.com/dbdcx/dbdc-extension-sdk) extension. The public housing buildings and the properties with low-income housing tax credits in the United States, from the Department of Housing and Urban Development.

It is a port of the functions for this source in the DuckDB extension [opendata](https://github.com/am2222/duckdb-opendata),
and keeps their names, arguments and columns.

| Function | |
| --- | --- |
| [`hud_lihtc`](#hud_lihtc) | Properties with low-income housing tax credits |
| [`hud_public_housing`](#hud_public_housing) | Public housing buildings |

An argument that is left out or NULL has its default. Some names are words of SQL and need quotes, e.g. `"where" => …`.

Geometries are WKT. SQL casts them: `geometry::geography`.

A value that does not have the type of its column is NULL.

## Access

The host has to grant the functions the origin `https://services.arcgis.com`. In a browser the source also has to allow requests from other origins (CORS).

## Functions

### hud_lihtc

`hud_lihtc(bbox, where => …, max_allowable_offset => …, page_size => …)`: Properties with low-income housing tax credits.

```sql
SELECT * FROM hud_lihtc(ARRAY[-95.6, 29.6, -95.2, 29.9]) LIMIT 10
```

| Argument | Type | Default | |
| --- | --- | --- | --- |
| `bbox` | double[] | required | `ARRAY[west, south, east, north]` in EPSG:4326 |
| `where` | varchar |  | ArcGIS WHERE clause on the layer's fields (not sent when NULL) |
| `max_allowable_offset` | double | 0.0001 | simplify geometry by this many degrees (0.0001 is about 10 m); 0 for full detail; at least 0 |
| `page_size` | bigint | 1000 | features per request (the service's maxRecordCount is 2000); at least 1 |

| Column | Type | |
| --- | --- | --- |
| `OBJECTID` | bigint | In ArcGIS, a system-managed value that uniquely identifies a record or feature. |
| `HUD_ID` | varchar | Unique Project Identifier for the Database characters 1-3: Allocating agency code (see table below) digits 4-7: Year placed in service (0000 or 0001 if unknown or missing) digits 8-10: Record number within allocating agency and year placed in service |
| `PROJECT` | varchar | Project name |
| `PROJ_ADD` | varchar | Project street address |
| `PROJ_CTY` | varchar | Project city |
| `PROJ_ST` | varchar | Project state |
| `PROJ_ZIP` | varchar | Project zip |
| `STATE_ID` | varchar | State-defined Project ID |
| `CONTACT` | varchar |  |
| `COMPANY` | varchar | Name of contact company |
| `CO_ADD` | varchar | Contact's business address |
| `CO_CTY` | varchar | Contact's city |
| `CO_ST` | varchar | Contact's state |
| `CO_ZIP` | varchar | Contact's zip |
| `CO_TEL` | varchar | Contact's telephone |
| `ALLOCAMT` | double | Annual dollar amount of tax credits allocated |
| `N_UNITS` | bigint | Total number of units |
| `LI_UNITS` | bigint | Total number of low income units |
| `N_0BR` | bigint | Number of efficiencies |
| `N_1BR` | bigint | Number of 1 bedroom units |
| `N_2BR` | bigint | Number of 2 bedroom units |
| `N_3BR` | bigint | Number of 3 bedroom units |
| `N_4BR` | bigint | Number of 4 bedroom units |
| `INC_CEIL` | varchar | Elected rent/income ceiling for low income units |
| `LOW_CEIL` | varchar | Units set aside with rents lower than elected rent/income ceiling |
| `CEILUNIT` | bigint | Number of units set aside with rents lower than elected rent/income ceiling |
| `YR_PIS` | varchar | Year placed in service |
| `YR_ALLOC` | varchar | Allocation year |
| `NON_PROF` | varchar | Non-profit sponsor |
| `BASIS` | varchar | Increase in eligible basis |
| `BOND` | varchar | Tax-exempt bond received |
| `MFF_RA` | varchar | HUD Multi-Family financing/rental assistance |
| `FMHA_514` | varchar | FmHA (RHS) Section 514 loan |
| `FMHA_515` | varchar | FmHA (RHS) Section 515 loan |
| `FMHA_538` | varchar | FmHA (RHS) Section 538 loan |
| `HOME` | varchar | HOME Investment Partnership Program funds |
| `HOME_AMT` | double | HOME Investment Partnership Program funds |
| `TCAP` | varchar | Tax Credit Assistance Program (TCAP) funds |
| `TCAP_AMT` | double | TCAP Amount |
| `CDBG` | varchar | Community Development Block Grant funds |
| `CDBG_AMT` | double | Dollar amount of CDBG funds |
| `FHA` | varchar | FHA-insured loan |
| `HOPEVI` | varchar | Forms part of a HOPEVI development |
| `HPVI_AMT` | double | Dollar amount of HOPEVI funds for development or building costs |
| `TCEP` | varchar | TCEP Funds |
| `TCEP_AMT` | double | TCEP Amount |
| `RENTASSIST` | varchar | Federal or state project-based rental assistance contract |
| `TRGT_POP` | varchar | Targets a specific population with specialized services or facilities |
| `TRGT_FAM` | varchar | Targets a specific population – families |
| `TRGT_ELD` | varchar | Targets a specific population – elderly |
| `TRGT_DIS` | varchar | Targets a specific population – disabled |
| `TRGT_HML` | varchar | Targets a specific population – homeless |
| `TRGT_OTHER` | varchar | Targets a specific population – other |
| `TRGT_SPC` | varchar | Targets a specific population – other as specified |
| `TYPE` | varchar | Type of construction |
| `CREDIT` | varchar | Type of credit percentage |
| `N_UNITSR` | bigint | Total number of units or if total units missing or inconsistent, total low income units |
| `LI_UNITR` | bigint | Total number of low income units or if total low income units missing, total units |
| `DDA` | varchar | Is the census tract in a difficult development area?(DDA status is based on placed in service year.) |
| `QCT` | varchar | Is the census tract a qualified census tract? (For projects placed in service prior to 2003, QCT is based on 1990 Census tract. For projects placed in service since 2003, QCT is based on 2000 Census tract.) |
| `NONPROG` | varchar | No longer monitored for LIHTC program due to expired use or other reason (Status of no longer being monitored for the LIHTC Program is indicated for projects as specified by the allocating agency. This does not indicate whether or not a project remains affordable to low income populations.) |
| `DATANOTE` | varchar | Notes about data record changes processed for database update. |
| `METRO_TRACT` | varchar | Type of construction |
| `STATE2KX` | varchar | Census 2010 FIPS State Code |
| `CNTY_NM2KX` | varchar |  |
| `CNTY2KX` | varchar | Census 2010 FIPS County Code |
| `TRACT2KX` | varchar | Census 2010 Tract |
| `BG2KX` | varchar | Census 2010 Block Group |
| `BLOCK2KX` | varchar | Census 2010 Block ID |
| `CURCNTY_NM` | varchar | Current FIPS County Name |
| `CURCNTY` | varchar | Current FIPS County Code |
| `CURCOSUB` | varchar | Current County Subdivision Code (MCD/CC |
| `CURCOSUB_NM` | varchar | Current County Subdivision Name (MCD/CC |
| `PLACE2KX` | varchar | FIPS Place Code |
| `PLACE_NM2KX` | varchar | FIPS Place name |
| `PLACE_CC2KX` | varchar | FIPS Place Class Code |
| `PLACE_INC2KX` | varchar | FIPS Place Incorporated Flag |
| `MSA` | varchar | Metropolitan Statistical Area Code |
| `MSA_NM` | varchar | MSA/PMSA Name |
| `METRO` | varchar | CBSA Metropolitan Area Indicator |
| `MICRO` | varchar | CBSA Micropolitan Area Indicator |
| `FCD_FIPS91` | varchar | Federal Congressional District (FIPS 9.1 std.) |
| `HLC` | varchar | HUD Locality Code |
| `DPV` | varchar | Delivery Point Validation(DPV) Indicator |
| `DPVRC` | varchar | DPV Return Code |
| `STD_ADDR` | varchar | USPS Standardized Address |
| `URB_OUT` | varchar | Puerto Rico Urbanization Name |
| `STD_CITY` | varchar | USPS Standardized City Name |
| `STD_ST` | varchar | USPS Standardized State Abbreviation |
| `STD_ZIP5` | varchar | USPS Standardized ZIP Code |
| `STD_ZIP9` | varchar | USPS Standardized ZIP+4 Code |
| `ZIP_CLASS` | varchar | Type of Zip Code |
| `ZCTA2KX` | varchar | Census 2010 Zip Code Tabulation Area |
| `DPBC` | varchar | Delivery Point Bar Code |
| `DPBC_CKSUM` | varchar | Delivery Point Bar Code, Check Digit |
| `STD_ZIP11` | varchar | Postnet Bar Code |
| `ADDR_TYPE` | varchar | USPS Address Type "" - no match, "S" - House/Street match, "H" - Highrise, "P" - PO Box, "G" - General Delivery, "R" - Rural Route/Highway Contract |
| `APT_NO` | varchar |  |
| `APT_TYPE` | varchar | Apartment Type; Contains the secondary address type abbreviation (Apt = Apartment, Ste = Suite, # = Apartment, RM = Room, FL = Floor, etc..) |
| `C1PGRC` | varchar | General Return Code |
| `C1PPRB` | varchar | Address Match Probability |
| `C1PDRC` | varchar | Directional Return Code |
| `C1PSRC` | varchar | Suffix Return Code |
| `C1PARC` | varchar | Apartment Return Code |
| `C1PRC9` | varchar | ZIP Return Code |
| `MSGUSPS` | varchar | Postal Matcher Status Message |
| `LAT` | double | Latitude (decimal) |
| `LON` | double | Longitude (decimal) |
| `RC2KX` | varchar | Census 2010 Geocoder General Return Code |
| `STM2KX` | varchar | Census 2010 Geocoder Street Matcher Return Code |
| `LVL2KX` | varchar | Census 2010 Geocoder Lat/Long Geocoding Return Code |
| `UR` | varchar | Urban/Rural Indicator |
| `MSG2KX` | varchar | Census 2010 Geocoder Lat/Long Level Status |
| `CBSA` | varchar | Core Based Statistical Area |
| `CBSA_NM` | varchar | Core Based Statistical Area, Lowest Level N |
| `NECTA` | varchar | New England City and Town Area, Lowest Le |
| `NECTA_NM` | varchar | NECTA Lowest Level Name |
| `COUNTY_LEVEL` | varchar | 5 character combination of state and county FIPS codes |
| `PLACE_LEVEL` | varchar | 7 characters. For CDBG Entitlement Cities, this is the CDBG ID. For Urban Counties and State Nonentitlement Areas, is a concatenation of state and place FIPS codes |
| `TRACT_LEVEL` | varchar | 11 character combination of state, county, and Census Tract codes |
| `BLKGRP_LEVEL` | varchar | 12 character combination of State, county, tract, and block group |
| `geometry` | varchar (WKT) | esriGeometryPoint, EPSG:4326 |

### hud_public_housing

`hud_public_housing(bbox, where => …, max_allowable_offset => …, page_size => …)`: Public housing buildings.

```sql
SELECT * FROM hud_public_housing(ARRAY[-95.6, 29.6, -95.2, 29.9]) LIMIT 10
```

| Argument | Type | Default | |
| --- | --- | --- | --- |
| `bbox` | double[] | required | `ARRAY[west, south, east, north]` in EPSG:4326 |
| `where` | varchar |  | ArcGIS WHERE clause on the layer's fields (not sent when NULL) |
| `max_allowable_offset` | double | 0.0001 | simplify geometry by this many degrees (0.0001 is about 10 m); 0 for full detail; at least 0 |
| `page_size` | bigint | 1000 | features per request (the service's maxRecordCount is 1000); at least 1 |

| Column | Type | |
| --- | --- | --- |
| `OBJECTID` | bigint | In ArcGIS, a system-managed value that uniquely identifies a record or feature. |
| `PARTICIPANT_CODE` | varchar | PHA code of the PHA administering the FSS contract. |
| `FORMAL_PARTICIPANT_NAME` | varchar | Business title of the participant used in addresses and letterhead. |
| `DEVELOPMENT_CODE` | varchar | A code that uniquely identifies a project or a development. |
| `PROJECT_NAME` | varchar | The name of the physical development. |
| `BUILDING_NAME` | varchar | The name of the building. |
| `BUILDING_NUMBER` | varchar | A number, which uniquely identifies the building. |
| `BUILDING_TYPE_CODE` | varchar | A code uniquely identifying the type of building structure and includes ES (Elevator Structure), NDS (Non Dwelling Structure), RW, SD, SF, WU and MX (Mixed Type). |
| `BUILDING_STATUS_TYPE_CODE` | varchar | A code, which uniquely identifies the status of a building entrance. The different building_status_type_codes include (“DDAPRD” – Demo/Dispo Approved "DDDRFT" – Demo/Dispo Draft "DDPROP" – Demo/Dispo Proposed "INAPCP" – Initial Approval Completed "INUPLD" – Initial Upload "RMI" – Removed from Inven… |
| `NATIONAL_BLDG_ID` | varchar | A unique ID assigned to each building. |
| `CONSTRUCT_DATE` | timestamp with time zone | Construction Date of Building |
| `DOFA_ACTUAL_DT` | timestamp with time zone | Actual date the physical development reached the Date of Full Availability (DOFA). |
| `TOTAL_DWELLING_UNITS` | bigint | summ_total_dwelling_unit_count The total number of all the dwelling units within the HA. |
| `ACC_UNITS` | bigint | summ_acc_unit_count The total number of all the acc units within the HA. |
| `TOTAL_OCCUPIED` | bigint | summ_occupied_unit_count The total number of all the occupied units within the HA. |
| `REGULAR_VACANT` | bigint | summ_vacant_unit_count The total number of all the vacant units within the HA. |
| `TOTAL_UNITS` | bigint | total_units_count The number of total units associated with the participant. |
| `PCT_OCCUPIED` | double | Occupied units as the % of units available. |
| `NUMBER_REPORTED` | bigint | Number of households for which reports (Form-50058, From-50059) were received (These are households reported as of 12/2004 with effective dates spanning the prior 18 months.) |
| `PCT_REPORTED` | double | Households for which reports were received, as % of occupied units. (These are households reported as of 12/2004 with effective dates spanning the prior 18 months) |
| `MONTHS_SINCE_REPORT` | bigint | Average number of months since manager reported on household. (Calculations exclude zero values and missing values.) |
| `PCT_MOVEIN` | double | % of reported households who participates in the program for less than a year. The numerator is calculated as the difference between effective date and date of admission . |
| `PEOPLE_PER_UNIT` | double | Average size of household (with decimal point and place, e.g., 2.5). (Excludes zerovalues and missing values.) |
| `PEOPLE_TOTAL` | bigint | Total number of people (shown in thousands). |
| `RENT_PER_MONTH` | bigint | Average gross household contribution towards rent per month (includes payment toward rent and utilities). (Excludes zero values and missing values.) |
| `SPENDING_PER_MONTH` | bigint | Average federal spending per unit per month (not fully comparable across programs). For public housing, sum of the operating subsidy and capital improvement cost is divided by the total number of occupied units (such spending data is available at the PHA level only). For tenant-based Section 8, Sec… |
| `SPENDING_PER_MONTH_PREV_YR` | bigint | Previous Year Spending per Month |
| `HH_INCOME` | bigint | Average total household income per year (shown in thousands of dollars per year with decimal point). (Numerator includes zero income but excludes missing income; denominator includes all households.) |
| `PERSON_INCOME` | bigint | Average household income per person per year (shown in thousands of dollars per year with decimal point). (Numerator includes zero income but excludes missing income; denominator includes all members of households.) |
| `PCT_LT5K` | double | % of housholds with income below $5,000 per year. |
| `PCT_5K_LT10K` | double | % of housholds with income between $5,000-$9,999 per year. |
| `PCT_10K_LT15K` | double | % of housholds with income between $10,000-$14,999 per year. |
| `PCT_15K_LT20K` | double | % of housholds with income between $15,000-$19,999 per year. |
| `PCT_GE20K` | double | % of housholds with income $20,000 or more per year. |
| `PCT_WAGE_MAJOR` | double | % of households where the majority of household income is derived from wages and/or business |
| `PCT_WELFARE_MAJOR` | double | % of households where the majority of household income is derived from welfare (TANF, General Assistance, or Public Assistance). |
| `PCT_OTHER_MAJOR` | double | % of households where the majority of household income is derived from a source other than wage and welfare. |
| `PCT_MEDIAN` | double | Household income as a percent of local area median family income, as defined by HUD, and adjusted for household size. (Numerator includes zero income but excludes missing income; denominator includes all households.) |
| `PCT_LT50_MEDIAN` | double | % of households with income below 50% of local area median family income, as defined by HUD, adjusted for household size (refer to the downloadable file only, not in published report). (Numerator includes zero income but excludes missing income; denominator includes all households.) |
| `PCT_LT30_MEDIAN` | double | % of households with income below 30% of local area median family income, as defined by HUD, adjusted for household size. (Numerator includes zero income but excludes missing income; denominator includes all households.) |
| `PCT_2ADULTS` | double | % with two spouses and 1 or more children under 18 years. |
| `PCT_1ADULT` | double | % where spouse not present and 1 or more children under 18 years. |
| `PCT_FEMALE_HEAD` | double | % of households headed by a female. |
| `PCT_FEMALE_HEAD_CHILD` | double | % of households headed by a female with children. |
| `PCT_DISABLED_LT62` | double | % of households below age 62 where either household head or spouse (or cohead)has a disability. |
| `PCT_DISABLED_GE62` | double | % of households age 62 or older where either household head or spouse (or cohead) has a disability. |
| `PCT_DISABLED_ALL` | double | % of all persons in household with a disability. |
| `PCT_LT24_HEAD` | double | % 24 or less years: household head or spouse (whoever is older). |
| `PCT_AGE25_50` | double | % 25 to 50 years: household head or spouse (whoever is older). |
| `PCT_AGE51_61` | double | % 51 to 61 years: household head or spouse (whoever is older). |
| `PCT_AGE62PLUS` | double | % age 62 and older. |
| `PCT_AGE85PLUS` | double | % age 85 and older. |
| `PCT_MINORITY` | double | % Minority. Percent of reported households that are designated as minority |
| `PCT_BLACK` | double | % Black, non-Hispanic. Percent of reported households who are black and non-Hispanic |
| `PCT_NATIVE_AMERICAN` | double | % Native American, non-Hispanic. Percent of reported households who are Native Amercican and non-Hispanic |
| `PCT_ASIAN` | double | % Asian or Pacific Islander, non-Hispanic. Percent of reported households who are Asian and non-Hispanic |
| `PCT_HISPANIC` | double | % Hispanic (of any race). Percent of reported households who are Hispanic. |
| `MONTHS_WAITING` | bigint | Average number of months on waiting list among admissions. Excludes programs that do not report waiting list dates. (Excludes zero values and missing values.) |
| `MONTHS_FROM_MOVEIN` | bigint | Average number od months since moved in. (Excludes zero values and missing values.) |
| `PCT_UTILITY_ALLOW` | double | % with valid utility allowance ($1 to $1000). This is an estimate of the utilities that the household pays to the utility company. It is zero if all utilities are included in the rent. |
| `AVE_UTIL_ALLOW` | bigint | Average utility allowance among households who have it (in $ per month). (Excludes zero values and missing values.) |
| `PCT_BED1` | double | % of households with 0- or 1-bedroom units (efficiencies and one-bedrooms). |
| `PCT_BED2` | double | % of households with 2-bedroom units. |
| `PCT_BED3` | double | % of households with 3- or more bedroom units. |
| `PCT_OVERHOUSED` | double | % overhoused (households with more bedrooms than people). |
| `TMINORITY` | double | Minorities as % of total population in the census tract where HUD assisted families reside (Census 2000 designation) |
| `TPOVERTY` | double | Percent of the population below poverty level, in census tract where HUD assisted households reside (Census 2000 designation) |
| `TPCT_OWNSFD` | double | % of households who are owner-occupants of single-family detached homes in the census tract that surrounds the project. |
| `CHLDRN_MBR_CNT` | bigint | Total Number of Children |
| `ELDLY_PRCNT` | double | % of household members age 62 or older |
| `PCT_DISABLED_LT62_ALL` | double | % of all household members below age 62 with a disability |
| `PCT_LT80_MEDIAN` | double | % of households with income below 80% of local area median family income, as defined by HUD, adjusted for household size |
| `MEDIAN_INC_AMNT` | bigint | Median of Total Annual Income for the households served |
| `STATE2KX` | varchar | Census 2010 FIPS State Code |
| `CNTY_NM2KX` | varchar | Census 2010 County Name |
| `CNTY2KX` | varchar | Census 2010 FIPS County Code |
| `TRACT2KX` | varchar | Census 2010 Tract |
| `BG2KX` | varchar | Census 2010 Block Group |
| `BLOCK2KX` | varchar | Census 2010 Block ID |
| `DPVACT` | varchar | DPV Vacancy Flag |
| `DPVNOST` | varchar | DPV "No Stat" Flag |
| `CURCNTY_NM` | varchar | Current FIPS County Name |
| `CURCNTY` | varchar | Current FIPS County Code |
| `CURCOSUB` | varchar | Current County Subdivision Code |
| `CURCOSUB_NM` | varchar | Current County Subdivision Name |
| `PLACE2KX` | varchar | FIPS Place Code |
| `PLACE_NM2KX` | varchar | FIPS Place name |
| `PLACE_CC2KX` | varchar | FIPS Place Class Code |
| `PLACE_INC2KX` | varchar | FIPS Place Incorporated Flag |
| `MSA` | varchar | Metropolitan Statistical Area Code |
| `MSA_NM` | varchar | Metropolitan Statistical Area Name |
| `CBSA` | varchar | Core Based Statistical Area |
| `CBSA_NM` | varchar | Core Based Statistical Area, Lowest Level Name |
| `NECTA` | varchar | New England City and Town Area (NECTA) |
| `NECTA_NM` | varchar | NECTA Lowest Level Name |
| `METRO` | varchar | CBSA Metropolitan Area Indicator |
| `MICRO` | varchar | CBSA Micropolitan Area Indicator |
| `FCD_FIPS91` | varchar | Federal Congressional District (FIPS 9.1 std.) |
| `HLC` | varchar | HUD Locality Code |
| `DPV` | varchar | Delivery Point Validation(DPV) Indicator |
| `DPVRC` | varchar | DPV Return Code |
| `STD_ADDR` | varchar | USPS Standardized Address |
| `URB_OUT` | varchar | Puerto Rico Urbanization Name |
| `STD_CITY` | varchar | USPS Standardized City Name |
| `STD_ST` | varchar | USPS Standardized State Abbreviation |
| `STD_ZIP5` | varchar | USPS Standardized ZIP Code |
| `STD_ZIP9` | varchar | USPS Standardized ZIP+4 Code |
| `ZIP_CLASS` | varchar | Type of Zip Code |
| `ZCTA2KX` | varchar | Census 2010 Zip Code Tabulation Area |
| `DPBC` | varchar | Delivery Point Bar Code |
| `DPBC_CKSUM` | varchar | Delivery Point Bar Code, Check Digit |
| `STD_ZIP11` | varchar | Postnet Bar Code |
| `ADDR_TYPE` | varchar | USPS Address Type "" - no match, "S" - House/Street match, "H" - Highrise, "P" - PO Box, "G" - General Delivery, "R" - Rural Route/Highway Contract |
| `APT_NO` | varchar | Apartment Number |
| `APT_TYPE` | varchar | Apartment Type; Contains the secondary address type abbreviation (Apt = Apartment, Ste = Suite, # = Apartment, RM = Room, FL = Floor, etc..) |
| `C1PGRC` | varchar | General Return Code |
| `C1PPRB` | varchar | Address Match Probability |
| `C1PDRC` | varchar | Directional Return Code |
| `C1PSRC` | varchar | Suffix Return Code |
| `C1PARC` | varchar | Apartment Return Code |
| `C1PZRC` | varchar | Not Defined in codebook |
| `MSGUSPS` | varchar | Postal Matcher Status Message |
| `LAT` | double | Latitude (decimal) |
| `LON` | double | Longitude (decimal) |
| `RC2KX` | varchar | Census 2010 Geocoder General Return Code |
| `STM2KX` | varchar | Census 2010 Geocoder Street Matcher Return Code |
| `LVL2KX` | varchar | Census 2010 Geocoder Lat/Long Geocoding Return Code |
| `UR` | varchar | Urban/Rural Indicator |
| `MSG2KX` | varchar | Census 2010 Geocoder Lat/Long Level Status |
| `COUNTY_LEVEL` | varchar | 5 character combination of state and county FIPS codes |
| `PLACE_LEVEL` | varchar | 7 characters. For CDBG Entitlement Cities, this is the CDBG ID. For Urban Counties and State Nonentitlement Areas, is a concatenation of state and place FIPS codes |
| `TRACT_LEVEL` | varchar | 11 character combination of state, county, and Census Tract codes |
| `BLKGRP_LEVEL` | varchar | 12 character combination of State, county, tract, and block group codes |
| `RAD_CHAP_INDR` | varchar | Indicates that the RAD application has reached Commitment to enter into a Housing Assistance Payment (CHAP) |
| `RAD_TYPE` | varchar | Type of RAD conversion - Project Based Vouchers (PBV) or Project-Based Rental Assistance (PBRA) |
| `LAST_UPDT_DTTM` | timestamp with time zone | Not Defined in codebook |
| `ANNL_EXPNS_AMNT` | double | Annual Expenditure amount for the current Fiscal year |
| `ANNL_EXPNS_AMNT_PREV_YR` | double | Annual Expenditure amount for the previous Fiscal year |
| `PHA_TOTAL_UNITS` | bigint | Number of units under contract for federal subsidy and available for occupancy |
| `DEV_BUIL_NU_ENTRANCE` | varchar | Concatenation of development code, building number, building number entrance with the maximum number of ACC units and high quality of address |
| `HA_PHN_NUM` | varchar |  |
| `HA_FAX_NUM` | varchar |  |
| `HA_EMAIL_ADDR_TEXT` | varchar |  |
| `EXEC_DIR_PHONE` | varchar |  |
| `EXEC_DIR_FAX` | varchar |  |
| `EXEC_DIR_EMAIL` | varchar |  |
| `geometry` | varchar (WKT) | esriGeometryPoint, EPSG:4326 |

## How it reads

Planning sends no requests: the columns are part of the extension, and wrong arguments fail there.

One worker asks the ArcGIS server for pages of GeoJSON with only the columns of the function, or with
all fields if their names are too long for a URL. It asks for one page, then for 2
and 4 at a time, until a page is not full and the server does not say that there is more. Features are parsed a few
MB at a time, because they take several times the memory of their text.

Requests are sent up to 3 times if they fail or the server answers 500, 502, 503 or 504. Events for the log of the host are
`read`, with the `rows`, and `retry`, with the `url` and the `status`.

## Build and test

`bazel build //:hud` builds `bazel-bin/hud.wasm`. `bazel test //...` runs the tests, rustfmt and clippy:

- `unit_test` tests the parts of the reader.
- `read_test` runs the compiled extension with `dbdcx-driver`, which answers its requests with short excerpts of real answers
  in `tests/`.
- `hyper_test_chromium` installs the extension in Hyper and plans the functions there. It sends no requests.

### How this repository uses the SDK

The SDK is the Bazel module `dbdcx`, pinned to a commit in `MODULE.bazel`. It brings the rule `dbdcx_rust`, the crate
`dbdcx` with its Arrow crates, the test hosts and the lint tests. Bazel reads some things only from the root module, so
this repository repeats them and has to update them with the pin:

- the Rust toolchain (`MODULE.bazel`)
- `.bazelversion`, and the flags of `.bazelrc`, e.g. for the isolated crates of the SDK
- the SDK workflow commit in `.github/workflows/build.yml` and `.github/workflows/release.yml`

To change the SDK and the extension together, point Bazel to a local checkout in `.bazelrc.user`, which git ignores:

```
common --override_module=dbdcx=/absolute/path/to/dbdc-extension-sdk
```

Afterwards push the SDK, update `commit` in `MODULE.bazel` and in both workflows, and test without the override.

## License

The functions are from [duckdb-opendata](https://github.com/am2222/duckdb-opendata), which is under the
[MIT license](../LICENSE-duckdb-opendata). The data:

| Source | License | Attribution |
| --- | --- | --- |
| [hud_lihtc](https://www.arcgis.com/home/item.html?id=810ccb34dd464ec4ad4697d35fff21a5) | Public Domain (U.S. Government work) | U.S. Department of Housing and Urban Development |
| [hud_public_housing](https://www.arcgis.com/home/item.html?id=52a6a3a2ef1e4489837f97dcedaf8e27) | Public Domain (U.S. Government work) | U.S. Department of Housing and Urban Development |
