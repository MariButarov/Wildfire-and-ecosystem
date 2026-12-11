# Wildfires and Biodiversity: Analyzing Ecological Impacts Across the U.S. West Coast

> This project investigates the relationship between wildfire activity and bird observations in California, Oregon, and Washington. By integrating historical wildfire records with eBird observation data, we explore wildfire patterns and changes in reported bird counts before and after selected major wildfire events.

---

## Project Overview

This project explores the ecological impacts of increasingly intense wildfires across California, Oregon, and Washington by analyzing historical wildfire records and bird observations. It aims to answer the following research question: **What are the ecological impacts of increasingly intense wildfires in the western United States, and how can their effects on bird populations be modeled?** Through exploratory data analysis and Interrupted Time Series (ITS) regression, the project examines wildfire trends and compares bird observations before and after major wildfire events to identify immediate and long-term changes and regional patterns in biodiversity.

- **Objective:** Examine wildfire frequency, burned acreage, and potential ecological impacts using temporal and geospatial data.
- **Domain:** Environmental Science and Data Science.
- **Key Techniques:** Exploratory data analysis (EDA), spatial joins, temporal aggregation, interrupted time series (ITS) regression, and statistical inference.

---

## Project Structure

```
Wildfire-and-ecosystem/
├── Data/
│   ├── clean/
│   └── raw/
│       ├── California_fires_with_counties.csv
│       ├── California_Historic_Fire_Perimeters.csv
│       ├── DNR_Fire_Statistics_2008_-_Present.csv
│       └── ODF_Fire_Occurrence_2000-2025_20261019.csv
├── Code/
├── Reports/
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## Requirements and Installation

This project was developed using Python 3.12.14 and the following libraries. Using the same versions is recommended to ensure reproducibility.

| Library | Version |
|---------|---------|
| Python | 3.12.14 |
| Pandas | 2.2.2 |
| NumPy | 1.26.4 |
| GeoPandas | 1.2.0 |
| Matplotlib | 3.8.4 |
| Seaborn | 0.13.2 |
| SciPy | 1.13.1 |
| Statsmodels | 0.14.2 |
| Scikit-learn | 1.4.2 |
| Shapely | 2.2.0 |
| PyProj | 3.8.0 |

### Environment Setup

To ensure reproducibility and avoid dependency conflicts, we recommend creating a dedicated Conda environment.

Run the following commands from the project's root directory:

```bash
conda create -n wildfires python=3.12.14
conda activate wildfires
pip install -r requirements.txt
```

Alternatively, if you already have a compatible Python environment, install the required dependencies directly:

```bash
pip install -r requirements.txt
```

---

## Data

### Data Sources

**California Wildfire Data:** CAL FIRE – [California Fire Perimeters](https://data.ca.gov/@cal-fire/california-fire-perimeters-all?)

**Washington Wildfire Data:** [WA DNR – Fire Statistics (2008–Present)](https://geo.wa.gov/datasets/wadnr::dnr-fire-statistics-2008-present/about)

**Oregon Wildfire Data:** ODF – [Fire Occurrence (2000–2025)](https://data.oregon.gov/Natural-Resources/ODF-Fire-Occurrence-2000-2025/fa7z-shhx/about_data)

**Federal Wildfire Data:** USDA Forest Service – [Spatial Wildfire Occurrence Data for the United States (1992–2024), 7th Edition](https://doi.org/10.2737/RDS-2013-0009.7)

**California County Boundaries:** [California County Boundaries and Identifiers](https://publish.data.ca.gov/dataset/california-county-boundaries-and-identifiers)

**Bird Observation Data:** [eBird](https://ebird.org/home)

### Description

The project combines historical wildfire records from state and federal agencies with bird observation data from eBird across California, Oregon, and Washington. The datasets include wildfire dates, locations, causes, burned acreage, bird species, and reported observation counts.

The data is cleaned, standardized, and integrated using Python, Pandas, and GeoPandas. The processed datasets are organized by date, state, and species, with monthly aggregation to support comparisons of bird observations before and after major wildfire events.

### Data Availability

Some original datasets are not included in the repository due to file size limitations. These datasets can be obtained from the sources listed above, subject to their respective providers' usage terms.

---

## Analysis

### Exploratory Data Analysis

Exploratory data analysis was conducted to investigate wildfire frequency, burned acreage, causes, and geographic distribution across California, Oregon, and Washington. Data visualizations were used to identify historical trends, seasonal patterns in bird observations, and potential relationships between wildfire activity and biodiversity.

### Interrupted Time Series Modeling

Interrupted Time Series (ITS) regression was used to estimate immediate and long-term changes in bird observations following major wildfire events. A total of 12 models were fitted across three states and four selected bird species. The models incorporate baseline trends, wildfire intervention indicators, post-wildfire trends, and seasonal adjustments. Logarithmic transformation and Heteroskedasticity and Autocorrelation Consistent (HAC) standard errors were applied to address characteristics of the time series data.

### Model Evaluation

Model performance was evaluated using SSE, MSE, RMSE, NRMSE, and R². Residual analysis was conducted to assess model assumptions and autocorrelation, while p-values and confidence intervals were used to evaluate the statistical significance and uncertainty of immediate and long-term changes.

### Sensitivity Analysis

Sensitivity analysis was performed by excluding the wildfire month and shifting the intervention to the following month. This approach evaluates the robustness of the model estimates and determines whether the findings are sensitive to the selected intervention period.

---

## Results

The analysis examines historical wildfire patterns across California, Oregon, and Washington and evaluates immediate and long-term changes in reported bird observations following selected major wildfire events.

The Interrupted Time Series models distinguish pre-existing trends and seasonal patterns from changes associated with wildfire events. Model estimates, statistical significance, residual diagnostics, and sensitivity analyses provide a basis for comparing responses across states and bird species.

The results provide insight into the potential ecological impacts of wildfires. However, statistical associations should not be interpreted as direct evidence of causation or changes in actual bird population size.

---

## Limitations

Bird observation data from eBird may be influenced by sampling effort, species detectability, and seasonal migration, meaning that reported observations do not necessarily reflect actual population sizes. Additionally, differences in wildfire reporting practices and data coverage across states may affect the consistency of the analysis.

The state-level analysis does not account for direct exposure of birds or their habitats to individual wildfire events. Other environmental factors may also influence observed trends. Although the Interrupted Time Series models identify potential relationships between wildfire events and changes in bird observations, they do not establish causation. Model performance was evaluated using in-sample data and does not establish predictive accuracy on unseen data.

---

## Reproducing the Analysis

### Step 1: Clone the Repository

```bash
git clone https://github.com/MariButarov/Wildfire-and-ecosystem.git
cd Wildfire-and-ecosystem
```

### Step 2: Set Up the Environment

Follow the instructions in the Requirements and Installation section to create the Conda environment and install the required dependencies.

### Step 3: Obtain the Data

Download any missing datasets from the sources listed in the Data section and place them in the appropriate directories.

### Step 4: Run the Notebooks

Open the Jupyter notebooks located in the `Code/` directory and select the `wildfires` Python environment as the notebook kernel.

Run the notebooks in the following order:

1. Wildfire Data Processing
2. Wildfire Exploratory Data Analysis
3. Bird Observation Data Processing
4. Wildfire and Bird Data Integration
5. Wildfire and Biodiversity Analysis

Run all cells in each notebook before proceeding to the next one, as subsequent notebooks depend on the datasets generated during the previous steps.

---

## Authors

- Mariana Butarov - [@MariButarov](https://github.com/MariButarov)
- Sophie Akin - [@sophsophiea](https://github.com/sophsophiea)

---

## License

This project was developed for educational purposes as part of the DATA 5100 – Foundations of Data Science course at Seattle University.

All third-party datasets are subject to their respective providers' licensing and usage terms.

---

## Acknowledgements

This project was created as a final project for DATA 5100 – Foundations of Data Science at Seattle University. We acknowledge the organizations that provide wildfire and bird observation datasets, making this research possible.

In addition to course materials, the following resource was referenced:

- Some modified code was adapted from the [GeeksforGeeks Geopy Tutorial](https://www.geeksforgeeks.org/python/find-the-location-with-specified-latitude-and-longitude-using-python/).
