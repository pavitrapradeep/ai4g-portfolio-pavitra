# Learning Goal 3

**Title:**
Developing Applied Data Analytics and Geospatial Intelligence for European Urban Mobility

---

## 1. What will you achieve?

My learning goal is to strengthen my practical data analytics skills by working with real-world, multi-source datasets. I will practise data processing, exploratory data analysis, statistical analysis, geospatial analysis, network analysis and data visualisation, and learn to choose the right technique, interpret the results and communicate them clearly.

I will do this through my **European Public Transport Analytics** project, a comparative study of public transport in **five European cities: Amsterdam, Berlin, Paris, Vienna and Helsinki**, across five dimensions:

| Dimension | What I will investigate |
|---|---|
| Accessibility | Number of stops and stops per km², 400 m and 800 m coverage around stops, estimated population coverage, and the percentage of stops marked wheelchair accessible |
| Efficiency | Scheduled trips and departures per hour, peak (07:00 to 09:00, 16:00 to 18:00) versus off-peak frequency, median interval between departures, and operating hours |
| Affordability | Single-ticket and monthly-pass prices, and the monthly pass cost as a percentage of monthly disposable income |
| Connectivity | Each network as a graph (stops and connections), with degree centrality, betweenness centrality, network density and key interchange stations |
| Sustainability | Public transport and car modal share, passenger-kilometres, and transport-related greenhouse gas indicators, keeping city-level and national-level statistics separate |

**I will be finished when** (by 24 December 2026):

- I have collected, documented and cleaned datasets for all five cities, with a source, date and limitations recorded for each dataset.
- I have completed comparative exploratory, statistical and geospatial analyses for the five dimensions.
- I have built a working Streamlit dashboard with six sections (overview, accessibility, efficiency, affordability, connectivity, sustainability) containing charts, maps and comparison indicators for all five cities.
- I have written a short report covering my methodology, findings and limitations.
- I have a learning journal showing what I learned and which technique I used for each question and why.

---

## 2. Why do you want to achieve it?

Data Analytics and Visualisation (DAV) is one of the courses I am taking this semester at THUAS. It introduces data processing, statistical analysis and visualisation, and I want to turn that theory into real skill by using it on a real problem rather than only on course exercises.

Real-world data is messy: city datasets have different formats, gaps and levels of detail. I want to learn how to deal with that, how to decide which analysis fits a question, and how to be honest about what the data can and cannot show. In particular, I want to build my skills in geospatial and network analysis, and in presenting results through a dashboard that other people can understand.

Public transport is also a good topic for me personally: I am an exchange student in The Hague, so I use European public transport myself and I am curious how cities compare.

---

## 3. How will you achieve it?

I will learn this through three things: the DAV course as my foundation, a few short targeted resources for the skills I do not have yet, and regular feedback and reflection to check that I truly understand what I am doing.

### Layer 1: Use the DAV course as my foundation (3 to 24 December)

- I will attend the DAV lectures and labs and take short notes in my own words.
- After each new DAV topic (for example descriptive statistics, correlation, statistical tests, visualisation), I will apply it to my project within the same week, so the learning sticks.
- For every analysis in the project I will write one learning-journal entry: *which technique I chose, why it fits this question, and what the result means in plain language.*

### Layer 2: Learn the new skills I need, one at a time (about 10 hours in total)

I will not try to learn everything. For each new skill I have chosen one specific resource and a time limit, and I will learn it just before I need it:

| When | Skill | Resource | Time |
|---|---|---|---|
| 3 to 4 Dec | Understanding the GTFS data format | The official GTFS reference at gtfs.org, only the sections for stops, routes, trips, stop times and calendar | 1 hour |
| 9 to 13 Dec | Mapping and distance-based analysis | Kaggle's free *Geospatial Analysis* micro-course (GeoPandas, Folium and proximity analysis) | 4 hours |
| 12 to 14 Dec | Choosing statistical tests | My DAV notes plus the SciPy documentation page for the Kruskal–Wallis test | 1 hour |
| 15 to 17 Dec | Network analysis | The official NetworkX tutorial, only the parts on graphs and centrality | 2 hours |
| 18 to 20 Dec | Building a dashboard | The official Streamlit "Get started" tutorial | 2 hours |

After each resource I will explain the main idea to myself in three or four sentences in my journal before I use it in the project. Where I get stuck, I will first read the library documentation and test with one city before asking for help. I may use AI tools to explain concepts or debug, but I will make sure I understand every step and I will interpret the results myself.

### Layer 3: Feedback and reflection

- **Rik Boss** will give feedback at each of the four milestones (8, 13, 19 and 24 December), mainly on whether my choice of method and my interpretation of the results make sense.
- I will explain my findings out loud to a classmate once during the project and ask them to tell me what is unclear. I will also ask a classmate to test the dashboard before I finish.
- I will update my dated progress log (section 6) at least twice a week.
- At the end of each milestone I will write a short reflection: what I understood well, what I am still unsure about and what I will do differently next time.

### Staying on track

The timeline is short (three weeks), so I will check my progress against the four milestones every few days. If I fall behind, I will protect the core analyses (accessibility, efficiency and connectivity) and simplify the sustainability part first, because it has the least city-level data. I will tell Rik Boss early, instead of waiting until the deadline.

---

## 4. Who or what do you need?

**People:**

- **Rik Boss:** feedback on methodology, choice of techniques, interpretation of results and overall progress.


**Tools & software:**

| Tool | Use |
|---|---|
| Python and Jupyter Notebook | Main programming language and analysis notebooks |
| Pandas, NumPy, SciPy | Data cleaning, calculations and statistical tests |
| GeoPandas, Shapely, Folium | Geospatial analysis and maps |
| NetworkX | Network and connectivity analysis |
| Matplotlib and Plotly | Charts and interactive visualisations |
| Streamlit | Interactive dashboard |
| Partridge | Reading GTFS transport feeds |
| Git and GitHub | Version control and portfolio evidence |

**Data & learning resources:**

- GTFS feeds for the five cities, found through official transport portals and the Mobility Database.
- Eurostat and European Environment Agency datasets for transport, price-level and emission indicators.
- Population-grid datasets, and official operator websites for ticket prices.
- My DAV course materials, plus the five learning resources listed in section 3.

**Possible obstacles, and what I will do about them:**

| Obstacle | What I will do |
|---|---|
| Different data formats across cities | Standardise the key variables first and test with one city before repeating for the other four. |
| Missing data, for example wheelchair accessibility or city-level emissions | Record the gaps, look for another official source and report the limitation openly instead of guessing. |
| Transport systems that are hard to compare | Define comparable indicators (such as the same type of ticket) and explain where a direct comparison is not possible. |
| Technical errors with large files and several libraries | Work in small steps, test each step and read the documentation. |
| Unsure which statistical method to use | Revisit my DAV notes and ask Rik Boss. |
| Only three weeks available | Follow the milestones, protect the core analyses and simplify the sustainability part first if needed. |
| Dashboard problems when combining the parts | Build and test each dashboard section separately before combining them. |

---

## 5. Timeline

**Start date:** December 3, 2026 (upon approval)

**Target completion date:** December 24, 2026

| Milestone | What is done by then | Deadline |
|---|---|---|
| 1 | Research questions finalised and datasets collected and documented for all five cities. GTFS format understood | 8 December 2026 |
| 2 | Data cleaned and standardised, and explored through descriptive statistics and first visualisations. Geospatial course completed | 13 December 2026 |
| 3 | Statistical comparison, maps and network metrics completed. Statistics and NetworkX learning finished | 19 December 2026 |
| 4 | Streamlit dashboard tested, findings interpreted, report and learning journal finished | 24 December 2026 |

### Gantt chart

```mermaid
%%{init: {'theme': 'dark', 'gantt': {'fontSize': 12, 'barHeight': 26, 'barGap': 6, 'leftPadding': 90, 'sectionFontSize': 12}}}%%
gantt
    title European Public Transport Analytics - Learning Goal
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    inclusiveEndDates
    todayMarker off

    section Learning
    GTFS reference       :l1, 2026-12-03, 2026-12-04
    Geospatial course    :l2, 2026-12-09, 2026-12-13
    Statistics tests     :l3, 2026-12-12, 2026-12-14
    NetworkX tutorial    :l4, 2026-12-15, 2026-12-17
    Streamlit tutorial   :l5, 2026-12-18, 2026-12-20

    section Project
    Data collection      :a1, 2026-12-03, 2026-12-08
    Preprocessing        :a2, 2026-12-09, 2026-12-11
    EDA                  :a3, 2026-12-12, 2026-12-13
    Statistics           :a4, 2026-12-14, 2026-12-17
    Geospatial           :a5, 2026-12-15, 2026-12-18
    Network              :a6, 2026-12-17, 2026-12-19
    Dashboard            :a7, 2026-12-20, 2026-12-22
    Testing and report   :a8, 2026-12-23, 2026-12-24
```

---

## 6. Progress log

_Update this as you go through Term 2. Short entries are fine, but date them._

| Date | What I did | Where I am now |
|---|---|---|
|  |  |  |
