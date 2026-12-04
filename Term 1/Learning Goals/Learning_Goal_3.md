# Learning Goal 3

**Title:**
Developing Applied Data Analytics and Geospatial Intelligence for European Urban Mobility

---

## 1. What will you achieve?

My learning goal is to develop and strengthen my practical skills in data analytics by working with real-world, multi-source datasets and applying data processing, exploratory data analysis, statistical analysis, geospatial analysis and data visualisation techniques.

I will achieve this through my European Public Transport Analytics project, which involves a comparative study of public transport systems in five European cities: Amsterdam, Berlin, Paris, Vienna and Helsinki.

The objective is to investigate how these cities differ across five key dimensions of public transport:

1. Accessibility

I will investigate the geographical availability of public transport infrastructure and how easily residents can access it. I will:

Extract public transport stop coordinates from GTFS datasets.

Calculate the total number of stops and stops per square kilometre.

Analyse the approximate geographical coverage of public transport using 400-metre and 800-metre buffers around stops.

Estimate population coverage using available population-grid or city-level datasets.

Examine the percentage of stops identified as wheelchair accessible.

2. Efficiency

I will analyse scheduled public transport service frequency and availability. I will:

Calculate the number of scheduled trips and departures per hour.

Compare service frequency during peak hours (07:00–09:00 and 16:00–18:00) and off-peak hours.

Calculate median scheduled intervals between departures.

Compare operating hours and service availability across the five cities.

3. Affordability

I will investigate how affordable public transport is in relation to residents' income levels. I will:

Collect official adult single-ticket and monthly-pass prices.

Compare equivalent ticket products across the five cities.

Gather suitable disposable-income and price-level indicators.

Calculate the monthly public transport pass cost as a percentage of monthly disposable income.

Identify differences in affordability and document where regional or national income figures are used instead of city-level data.

4. Connectivity

I will examine how different parts of each city are connected through public transport networks. I will:

Analyse the relationship between stops, routes and scheduled connections.

Represent transport networks as graphs, with stops as nodes and connections as edges.

Calculate network indicators such as degree centrality, betweenness centrality and network density.

Identify important interchange stations and highly connected stops.

Compare network structures and connectivity patterns across the five cities.

5. Sustainability

I will investigate the contribution of public transport to sustainable urban mobility. I will:

Collect available public transport and car modal-share indicators.

Examine passenger transport statistics and rail passenger-kilometres where available.

Analyse transport-related greenhouse gas emission indicators.

Compare public transport usage patterns with available environmental indicators.

Distinguish between city-level and national-level statistics to avoid making unsupported city-level conclusions.

In addition to these five dimensions, I want to improve my ability to select appropriate analytical techniques, interpret numerical results, identify data limitations and communicate findings through meaningful visualisations.


**I will be finished when:**

I have collected and processed the required datasets for all five cities, completed comparative exploratory, statistical and geospatial analyses across the five research dimensions, and developed a functional interactive Streamlit dashboard presenting the results through charts, maps and comparative indicators, supported by documented methodology, findings and limitations.

---

## 2. Why do you want to achieve it?

Data Analytics and Visualisation (DAV) is one of the courses I am undertaking during this semester at THUAS. Through this course, I am learning about different data analytics techniques, data processing methods, statistical analysis and visualisation approaches. I want to strengthen my understanding of these concepts by applying them practically through my European Public Transport Analytics project.

Rather than limiting my learning to the theoretical understanding of analytical methods, I want to gain hands-on experience in using them to solve a real-world problem. This project provides an opportunity to apply the concepts covered in the course, work with real-world datasets from multiple sources, perform different types of analysis and present the results through meaningful visualisations.

I also want to improve my ability to independently select appropriate analytical techniques, interpret the results and understand the challenges involved in working with complex and inconsistent datasets. By completing this project, I aim to develop a stronger practical understanding of the data analytics process and become more confident in applying the skills and tools introduced throughout the DAV course.

---

## 3. How will you achieve it?

I will work through the following activities, applying the techniques directly to my European Public Transport Analytics project.

1. Research and data collection
- Finalise the research questions and variables required for the five dimensions of analysis.
- Collect General Transit Feed Specification (GTFS) datasets containing stops, routes, trips, schedules and geographical coordinates for the five cities.
- Use official transport authority portals and the Mobility Database to identify suitable transport feeds.
- Collect supporting datasets from Eurostat, the European Environment Agency and relevant city open-data portals.
- Gather official ticket prices, population information, income indicators and environmental statistics.
- Record the source, collection date, geographical coverage, update period and limitations of each dataset.
Expected output: An organised collection of raw datasets for all five cities, together with a data dictionary and source documentation.

2. Data preprocessing and integration
- Use Python, Pandas and NumPy to inspect and process the collected datasets.
- Identify and handle missing values, duplicate records, invalid geographical coordinates and inconsistent data formats.
- Standardise relevant variables and classifications to make the datasets comparable.
- Process GTFS files to extract information from stops, routes, trips, stop times and service calendars.
- Combine relevant transport, population, fare and environmental indicators into structured analytical datasets.
- Maintain separate raw, processed and external data folders to ensure reproducibility.
Expected output: Cleaned and standardised datasets that can be used consistently for comparative analysis.

3. Exploratory Data Analysis (EDA)
- Examine the structure, distribution and characteristics of the collected datasets.
- Calculate descriptive statistics, including mean, median, standard deviation, minimum, maximum and quartiles.
- Analyse differences in stop counts, route counts, scheduled departures and other relevant transport indicators.
- Identify outliers, unusual patterns and missing information.
- Use histograms, bar charts, box plots and correlation heatmaps to explore relationships between variables.
- Document the initial observations that can guide the subsequent analysis.
Expected output: Exploratory analysis notebooks containing descriptive statistics, visualisations and initial findings for the five cities.

4. Statistical analysis
- Apply descriptive and comparative statistical methods to evaluate differences between the five cities.
- Use Pearson or Spearman correlation analysis, depending on the characteristics of the variables, to investigate relationships such as stop density and population coverage, or public transport modal share and car modal share.
- Formulate research hypotheses for selected indicators, such as differences in stop density and scheduled service frequency.
- Explore suitable statistical tests, including the Kruskal–Wallis test for comparing distributions across cities, where the data supports their use.
- Interpret the results and distinguish between correlation and causation.
- Document assumptions, sample limitations and the reliability of the comparisons.
Expected output: Statistical analysis results, correlation findings and documented interpretations of the selected research questions.

5. Geospatial analysis
- Use GTFS latitude and longitude coordinates to map public transport stops across Amsterdam, Berlin, Paris, Vienna and Helsinki.
- Use GeoPandas to process geographical datasets and analyse the distribution of transport infrastructure.
- Calculate stop density per square kilometre and, where suitable population data is available, stops per 10,000 residents.
- Apply Shapely to create 400-metre and 800-metre geographical buffers around transport stops.
- Combine stop coverage with population-grid data to estimate the percentage of residents living within these approximate distances.
- Examine wheelchair accessibility information available in the GTFS datasets and calculate the proportion of stops marked as wheelchair accessible, reporting missing values separately.
- Identify areas with lower stop density or limited proximity to public transport infrastructure.
- Use Folium to create interactive maps showing stop locations, geographical coverage and accessibility patterns.
Expected output: Geographical maps and comparative indicators showing stop distribution, approximate population coverage and wheelchair accessibility across the five cities.

6. Transport network and connectivity analysis
- Use NetworkX to represent public transport networks as graphs, with transport stops as nodes and connections as edges.
- Analyse the relationships between routes, stops and connections.
- Calculate degree centrality to identify stops with a high number of direct connections.
- Calculate betweenness centrality to identify important interchange points within the network.
- Examine network density and other suitable connectivity indicators.
- Compare the network structures of the five cities and identify differences in their transport connectivity.
Expected output: Transport network graphs, connectivity metrics and comparisons of important interchange points.

7. Data visualisation and dashboard development
- Use Matplotlib and Plotly to create clear and informative visualisations of the analytical results.
- Develop comparative bar charts, line charts, heatmaps, correlation matrices and geographical maps.
- Use Streamlit to build an interactive dashboard that brings together the findings from all five cities.
- Organise the dashboard into six sections:
  - Overview and city comparison.
  - Accessibility analysis.
  - Efficiency and service frequency.
  - Affordability comparison.
  - Transport network connectivity.
  - Sustainability indicators.
- Include suitable filters and interactive visualisations to allow users to explore the results.
- Test the dashboard to ensure that the calculations, charts and displayed information are accurate and understandable.
Expected output: A functional Streamlit dashboard presenting the comparative transport analysis through interactive visualisations and geographical maps.

8. Evaluation and documentation
- Review the results and identify the most important similarities and differences between the five cities.
- Evaluate the quality, completeness and comparability of the collected datasets.
- Document methodological limitations, including missing city-level indicators and differences in data coverage.
- Avoid presenting scheduled service frequency as actual punctuality or national environmental statistics as city-specific results.
- Prepare evidence-based conclusions and recommendations based on the analysis.
- Document the data sources, analytical methods, calculations and key findings.
Expected output: A completed analytical report with documented methodology, visualisations, findings, limitations and recommendations.

---

## 4. Who or what do you need?

Rik Boss : Guidance and feedback on the research methodology, selection of analytical techniques, interpretation of results and overall project progress.

**Tools & software:**

Python: Main programming language for data processing and analysis.

Jupyter Notebook: Developing and documenting analytical workflows.

Pandas and NumPy: Data cleaning, manipulation and numerical calculations.

Matplotlib and Plotly: Statistical charts and interactive visualisations.

GeoPandas and Shapely: Geographical data processing, spatial joins and buffer analysis.

Folium: Interactive geographical maps.

NetworkX: Transport network and connectivity analysis.

SciPy: Statistical calculations and hypothesis testing.

Streamlit: Development of the interactive dashboard.

Partridge: Processing and analysing GTFS transport feeds.

**Data & resources:**

GTFS datasets containing transport stops, routes, trips and timetables for the five selected cities.

Mobility Database for locating and accessing public transport feeds.

Official transport authority open-data portals for additional city-specific information.

Eurostat datasets for transport statistics, modal split and price-level indicators.

European Environment Agency datasets for environmental and transport-emission indicators.

Population-grid and geographical datasets for spatial accessibility analysis.

Official transport operator websites for ticket prices and fare information.

**Possible obstacles, and what I will do about them:**
1. Inconsistent data formats across cities: The five cities may provide GTFS datasets with different structures, formats and levels of detail. I will standardise the relevant variables and use a common data structure to make comparisons more consistent.

2. Missing or incomplete data: Some datasets may not contain all the required information, particularly wheelchair accessibility, population coverage and environmental indicators. I will identify missing values, look for alternative official data sources and clearly document any gaps rather than making assumptions.

3. Difficulty comparing different transport systems: Ticket prices, route classifications and service schedules may differ between cities. I will define comparable indicators and use consistent criteria wherever possible. Where direct comparisons are not possible, I will explain the differences.

4. Technical challenges during data processing and analysis: Working with large GTFS files, geographical datasets and multiple Python libraries may involve technical errors or processing difficulties. I will break the workflow into smaller tasks, test the code at each stage and refer to documentation when needed.

5. Challenges with statistical and geospatial methods: Selecting appropriate statistical tests, interpreting correlations and calculating geographical coverage may be challenging. I will revisit the relevant DAV course concepts and seek guidance from my project supervisor when necessary.

6. Limited time to complete the project: Completing data collection, analysis and dashboard development within three weeks may be challenging. I will follow the planned milestones, prioritise the essential analyses and allocate sufficient time for testing and documentation.

7. Dashboard development and integration: Combining results from different analytical stages into one interactive Streamlit dashboard may require additional debugging. I will develop and test each dashboard section separately before integrating them into the final application.
---

## 5. Timeline

**Start date:**

**Target completion date:**
| Milestone | What is done by then | Deadline |
|---|---|---|
| 1 | Research questions finalised and required datasets collected and documented for all five cities | 8 December 2026 |
| 2 | Data cleaned, standardised and explored through descriptive statistics and initial visualisations | 13 December 2026 |
| 3 | Comparative statistical analysis, geographical maps and transport connectivity metrics completed | 19 December 2026 |
| 4 | Interactive Streamlit dashboard tested, findings interpreted and project documentation completed | 24 December 2026 |

### Gantt chart

_Replace the example below with your own. See [GANTT_CHART_GUIDE.md](GANTT_CHART_GUIDE.md).
GitHub renders this automatically - you do not need any extra software._

```mermaid
%%{init: {'theme': 'dark', 'gantt': {'fontSize': 12, 'barHeight': 26, 'barGap': 6, 'leftPadding': 90, 'sectionFontSize': 12}}}%%
gantt
    title European Public Transport Analytics - Learning Goal
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    inclusiveEndDates
    todayMarker off

    section Research
    Data collection      :a1, 2026-12-03, 2026-12-08
    Preprocessing        :a2, 2026-12-09, 2026-12-11
    EDA                  :a3, 2026-12-12, 2026-12-13

    section Analysis
    Statistics           :a4, 2026-12-14, 2026-12-17
    Geospatial           :a5, 2026-12-15, 2026-12-18
    Network              :a6, 2026-12-17, 2026-12-19

    section Final
    Dashboard            :a7, 2026-12-20, 2026-12-22
    Testing              :a8, 2026-12-23, 2026-12-24
```
```

---

## 6. Progress log

_Update this as you go through Term 2. Short entries are fine - but date them._

| Date | What I did | Where I am now |
|---|---|---|
|  |  |  |
