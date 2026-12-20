# Formula 1: 2023–2024 Season Analysis 🏎️

An R-based data analysis and visualisation project exploring Formula 1 circuit characteristics, race scheduling, track configurations and geographical distribution across the 2023 and 2024 seasons.

## Project Overview

This project uses Formula 1 calendar and circuit data to explore different aspects of the sport through nine data visualisations.

The analysis covers circuit length comparisons, race calendar timelines, lap records, DRS zones, track characteristics, race distance distributions and Grand Prix events by country.

## Visualisation Gallery

### 1. Circuit Length Comparison
Comparing circuit lengths across the 2023 and 2024 seasons.

![Circuit Length Comparison](visualizations/circuit-length-comparison.png)

### 2. Race Calendar Timeline
Exploring the scheduling of Grand Prix events across both seasons.

![Race Calendar Timeline](visualizations/race-calendar-timeline.png)

### 3. Number of Laps vs Circuit Length
Examining the relationship between circuit length and the number of race laps.

![Circuit Length vs Laps](visualizations/circuit-length-vs-laps.png)

### 4. DRS Zones Analysis
Comparing the distribution of DRS zone counts across seasons.

![DRS Zones Analysis](visualizations/drs-zones-analysis.png)

### 5. Lap Record Age
Exploring the age of circuit lap records relative to the corresponding season.

![Lap Record Age](visualizations/lap-record-age.png)

### 6. Turn Count vs Circuit Length
Examining circuit length and turn count, with race distance represented through point size.

![Turn Count vs Circuit Length](visualizations/turn-count-vs-length.png)

### 7. Circuits by Decade
Grouping circuits according to the decade of their first Grand Prix.

![Circuits by Decade](visualizations/circuits-by-decade.png)

### 8. Race Distance Distribution
Comparing race distance distributions across the two seasons.

![Race Distance Distribution](visualizations/race-distance-distribution.png)

### 9. Grand Prix by Country
Exploring the geographical distribution of Grand Prix events by country.

![Grand Prix by Country](visualizations/grand-prix-by-country.png)

## Dataset

**File:** `data/Formula1_2023_2024_calendar.csv`

The dataset contains 47 records and 16 columns covering the 2023 and 2024 Formula 1 seasons.

It includes race dates, Grand Prix names, circuit information, host countries, circuit lengths, number of laps, race distances, DRS zones and lap record details.

## Tools and Technologies

- **Language:** R
- **Visualisation:** ggplot2
- **Data manipulation:** dplyr, tidyr
- **Date handling:** lubridate
- **Colour palettes:** RColorBrewer
- **Version control:** GitHub

## Analytical Techniques

- Data transformation and preparation
- Comparative analysis
- Grouping and summarisation
- Scatter plots and trend lines
- Density distribution analysis
- Historical categorisation
- Geographical distribution analysis

## Repository Structure

```text
formula-1-season-analysis/
├── data/
│   └── Formula1_2023_2024_calendar.csv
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
├── F1 2023 vs 2024 Analysis.R
├── PROJECT_DOCUMENTATION.md
└── README.md
```

## Running the Analysis

1. Clone or download this repository.
2. Open the project directory in RStudio.
3. Install the required R packages if they are not already installed.
4. Run `F1 2023 vs 2024 Analysis.R` from the repository root directory.

The script loads the dataset from the `data/` folder and generates the nine visualisations.

For detailed information about the dataset, preparation steps and individual visualisations, refer to [PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md).
