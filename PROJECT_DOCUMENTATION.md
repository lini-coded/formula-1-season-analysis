# Formula 1: 2023–2024 Season Analysis

## 1. Project Overview

This project explores Formula 1 circuit characteristics and race calendar data across the 2023 and 2024 seasons using R and data visualisation techniques.

The analysis focuses on comparing racing circuits, examining race scheduling patterns, exploring relationships between circuit characteristics, and understanding the geographical and historical distribution of Formula 1 events.

Using a structured dataset containing information about Grand Prix events and circuits, the project presents nine visualisations that make different aspects of Formula 1 data easier to explore and interpret.

## 2. Project Objectives

- Compare circuit lengths across the 2023 and 2024 seasons.
- Examine the scheduling and distribution of Grand Prix events across the race calendar.
- Explore the relationship between circuit length and the number of laps.
- Analyse the distribution of DRS zones across circuits.
- Examine the age of existing circuit lap records.
- Investigate the relationship between circuit length and the number of turns.
- Explore the historical distribution of circuits by the decade of their first Grand Prix.
- Compare race distance distributions across seasons.
- Examine the geographical distribution of Grand Prix events by country.

## 3. Dataset Description

**Dataset:** `Formula1_2023_2024_calendar.csv`

The project uses a Formula 1 calendar dataset containing 47 records and 16 columns covering the 2023 and 2024 seasons.

The dataset includes information relating to:

- Season and race round
- Race date
- Grand Prix name
- Circuit name
- Host country and city
- Circuit length
- Number of laps
- Total race distance
- Number of turns
- DRS zones
- First Grand Prix year
- Lap record information
- Record holder and record year

The dataset is stored in the repository's `data/` directory and loaded directly into the R analysis script.

## 4. Tools and Technologies

**Programming Language**
- R

**R Libraries**
- `ggplot2` – Creating charts and data visualisations.
- `dplyr` – Data grouping, transformation and summarisation.
- `tidyr` – Data organisation and manipulation.
- `lubridate` – Working with race dates and extracting year information.
- `scales` – Scale-related visualisation utilities.
- `RColorBrewer` – Colour palettes for charts.

**Development and Version Control**
- GitHub – Repository hosting and project organisation.

## 5. Data Preparation

The dataset is loaded using `read.csv()` from the repository's data directory.

The preparation process includes:

1. Converting race dates into R Date format.
2. Extracting the year from race dates.
3. Converting country, Grand Prix name and season columns into factors.
4. Cleaning Grand Prix names for more readable chart labels.
5. Creating derived variables for lap record age.
6. Grouping and summarising data for DRS zone and country distribution visualisations.
7. Categorising circuits by the decade of their first Grand Prix.

These steps prepare the data for comparison and visual exploration.

## 6. Visualisation and Analysis

### 6.1 Circuit Length Comparison

**Chart:** `circuit-length-comparison.png`

A horizontal grouped bar chart comparing circuit lengths across the 2023 and 2024 seasons.

Circuit names are arranged according to circuit length, while colour distinguishes the two seasons. This allows circuit dimensions to be compared across the available records.

### 6.2 Race Calendar Timeline

**Chart:** `race-calendar-timeline.png`

A timeline showing the dates of Grand Prix events across both seasons.

Race dates are represented along the horizontal axis, while Grand Prix names appear on the vertical axis. Points and connecting lines distinguish the seasonal schedules.

### 6.3 Number of Laps vs Circuit Length

**Chart:** `circuit-length-vs-laps.png`

A scatter plot exploring the relationship between circuit length and the number of laps.

Each point represents a circuit record, with colours indicating the host country and labels identifying the Grand Prix.

### 6.4 DRS Zones Analysis

**Chart:** `drs-zones-analysis.png`

A grouped bar chart examining the distribution of DRS zone counts across the two seasons.

The data is grouped by season and DRS zone count to compare the number of records associated with each category.

### 6.5 Lap Record Age

**Chart:** `lap-record-age.png`

A bar chart examining the age of circuit lap records relative to the corresponding 2023 or 2024 season.

The difference between the season year and the recorded lap record year is calculated and displayed by circuit. Record owners are represented using different colours.

### 6.6 Turn Count vs Circuit Length

**Chart:** `turn-count-vs-length.png`

A scatter plot exploring the relationship between circuit length and the number of turns.

The chart also uses colour to represent the host country and point size to represent total race distance. A linear trend line is included to illustrate the overall relationship between the two variables.

### 6.7 Circuits by Decade

**Chart:** `circuits-by-decade.png`

A bar chart grouping circuits according to the decade in which their first Grand Prix was held.

The first Grand Prix year is converted into decade categories, and distinct circuit counts are calculated for each category.

### 6.8 Race Distance Distribution

**Chart:** `race-distance-distribution.png`

A density plot comparing the distribution of race distances across the 2023 and 2024 seasons.

Separate seasonal distributions allow the spread of race distances to be explored visually.

### 6.9 Grand Prix by Country

**Chart:** `grand-prix-by-country.png`

A grouped horizontal bar chart comparing the number of Grand Prix records associated with each host country across the two seasons.

The data is grouped by season and country before being represented visually.

## 7. Analytical Techniques

The project incorporates several data analysis and visualisation techniques:

- Data cleaning and transformation
- Date conversion and year extraction
- Categorical data handling
- Grouping and summarisation
- Distinct value counting
- Comparative analysis
- Scatter plot analysis
- Distribution analysis using density plots
- Linear trend line visualisation
- Historical categorisation
- Customised chart themes and colour palettes

## 8. Repository Structure

```text
formula-1-season-analysis/
│
├── data/
│   └── Formula1_2023_2024_calendar.csv
│
├── visualizations/
│   ├── circuit-length-comparison.png
│   ├── circuit-length-vs-laps.png
│   ├── circuits-by-decade.png
│   ├── drs-zones-analysis.png
│   ├── grand-prix-by-country.png
│   ├── lap-record-age.png
│   ├── race-calendar-timeline.png
│   ├── race-distance-distribution.png
│   └── turn-count-vs-length.png
│
├── F1 2023 vs 2024 Analysis.R
└── PROJECT_DOCUMENTATION.md
```

## 9. How to Run the Project

1. Clone or download the repository.
2. Open the project directory in RStudio.
3. Ensure the required R libraries are installed.
4. Open `F1 2023 vs 2024 Analysis.R`.
5. Run the script from the repository's root directory.
6. The script loads the dataset from the `data/` folder and generates the nine visualisations.

Install the required libraries using:

```r
install.packages(c(
  "ggplot2",
  "dplyr",
  "tidyr",
  "lubridate",
  "scales",
  "RColorBrewer"
))
```

## 10. Project Outcome

The project brings together nine visualisations covering circuit dimensions, race scheduling, lap records, track characteristics, race distances and the geographical distribution of Grand Prix events.

It demonstrates the use of R for organising structured data, performing transformations and summarisation, and communicating different dimensions of a dataset through graphical representations.

The repository includes the source dataset, R analysis script and visualisation exports to provide an organised reference for exploring the project.

