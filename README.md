# Analysis of Space Missions (1957–2022)

An interactive Power BI report that explores space missions launched from 1957 to 2022 by year, country of launch, company, rocket and mission outcome.

**[View the live report](https://app.powerbi.com/view?r=eyJrIjoiYzMwMTRmMzUtZDI4Yi00NmY1LWE1N2ItMGEzNWRhMDMwOTNiIiwidCI6IjkxMWFiMzZiLWVjMGUtNGM5Ny04ZjJlLWVlNWY5NTQ3MzRmMiJ9)**

> [!TIP]
> **▶️ Play the video for a quick tour of the report**


https://github.com/user-attachments/assets/fb5377a5-7bd8-49bb-b886-bf7439474979


## Project overview
Since the launch of Sputnik in 1957, thousands of missions have been sent into space by governments and private companies. This project analyses 4,630 space missions to understand how launch activity and reliability have changed over time. It answers questions such as:

- How has the number of launches changed from year to year?
- How has the mission success rate changed over time?
- Which countries have launched the most missions, and how successful are they?
- Which companies and rockets have been used for the most missions?
- How many missions succeeded, failed or partially failed?

## Key insights derived
- **Overall:** 4,630 missions were launched from 1957 to 2022, and 89.9% of them were successful.
- **Busiest and most reliable years:** 2021 had the most launches in a single year (157), while 1983 had the highest success rate (98.48%).
- **Countries:** More missions were launched from the USA (1,472) than from any other country, followed by Russia (1,419).
- **Companies:** RVSN USSR launched the most missions of any company (1,777).
- **Rockets:** Cosmos-3M (11K65M) was the most frequently launched rocket, with 446 launches.

## Report pages
The report has two pages: a summary of the key insights and a detailed table of the space missions.

**Summary page**

![Summary page](Images/report_screenshot_space_missions_summary.jpg)

**Details page**

![Details page](Images/report_screenshot_space_missions_details.jpg)

## Dataset
[Space Missions](https://mavenanalytics.io/data-playground/space-missions), from Maven Analytics. One flat file with one row per launch, from 1957 to 2022. The country was split out of the launch location, and launches from sea or test-range locations were mapped to their country (for example, Gran Canaria → Spain, Barents Sea → Russia and Yellow Sea → China).

## Data model
The flat file was reshaped into a star schema. The fact table has one row per launch.

- `fact_space_missions`
- `dim_rockets`
- `dim_locations`
- `dim_missions`
- `dim_companies`
- `dim_calendar`

All relationships are one-to-many with single-direction filtering.

**Semantic model**

![Semantic model](Images/semantic_model_screenshot_space_missions.jpg)

## DAX measures
**All Missions:** The total number of missions in the dataset. It ignores all filters, so it always shows the full count.
```dax
All Missions =
CALCULATE (
    COUNT ( fact_space_missions[space_mission_id] ),
    REMOVEFILTERS ()
)
```

**Number Of Companies:** Counts the distinct companies that launched missions, based on the current filters.
```dax
Number Of Companies =
DISTINCTCOUNT ( fact_space_missions[company_id] )
```

**Number Of Missions:** Counts the missions launched, based on the current filters.
```dax
Number Of Missions =
COUNT ( fact_space_missions[space_mission_id] )
```

**Number Of Successful Missions:** Counts the missions with a status of Success, based on the current filters.
```dax
Number Of Successful Missions =
CALCULATE (
    COUNT ( fact_space_missions[space_mission_id] ),
    dim_missions[mission_status] = "Success"
)
```

**Percentage Of Successful missions:** The share of missions that were successful.
```dax
Percentage Of Successful missions =
DIVIDE ( [Number Of Successful Missions], [Number Of Missions] )
```

### Smart narrative measures
The smart narrative uses seven measures that find the top value for each statement. Two examples are below. The other five follow the same `TOPN` pattern for companies, countries, rockets and success rates.

**Most Missions In A Year:** The highest number of missions launched in any single year.
```dax
Most Missions In A Year =
SELECTCOLUMNS (
    TOPN (
        1,
        ADDCOLUMNS (
            SUMMARIZE ( fact_space_missions, dim_calendar[Year] ),
            "Missions", [Number Of Missions]
        ),
        [Missions], DESC,
        [Year], ASC
    ),
    "Missions", [Missions]
)
```

**Year With Most Missions:** The year in which the most missions were launched.
```dax
Year With Most Missions =
SELECTCOLUMNS (
    TOPN (
        1,
        ADDCOLUMNS (
            SUMMARIZE ( fact_space_missions, dim_calendar[Year] ),
            "Missions", [Number Of Missions]
        ),
        [Missions], DESC,
        [Year], ASC
    ),
    "Year", [Year]
)
```

## Report features
**Summary page**
- KPIs: all missions, number of companies, missions launched, successful missions and % successful missions
- Number of missions and success % by launch year
- Top 5 companies and top 5 rockets by missions, and missions by status
- Countries of launch with their successful missions, total missions and success %
- Smart narrative that updates with the filters

**Details page**
- Table of details about each mission such as country of launch, year, company, rocket, rocket status and mission, with mission counts and success %

**Both pages**
- Slicers for country of launch and year range, plus a reset button

## Tools
Power BI Desktop · Power Query · DAX · Power BI Service

---
Created by Rohan Arabatti
