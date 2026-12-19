# Train Schedule Analysis and Interactive Route Enquiry System Using Python

## Project Overview
This project focuses on analyzing Indian train schedule data using Python. It includes data inspection, cleaning, validation, exploratory data analysis, visualization, and an interactive system to find direct trains between two stations.

## Objectives
- Understand and inspect the train schedule dataset.
- Clean and validate train schedule records.
- Analyze train routes, station frequency, and journey durations.
- Identify high-traffic railway stations.
- Create visualizations to communicate key findings.
- Develop an interactive direct train enquiry system.

## Dataset Information
- **Dataset:** Dataset1.csv
- **Total Records:** 186,074
- **Total Attributes:** 12
- **Unique Train Numbers:** 11,113
- **Unique Station Codes:** 8,147
- **Unique Station Names:** 8,099

The original and verified CSV datasets are not included in this public repository.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Project Tasks Completed

### Level 1 – Basic Data Review
- Dataset overview
- Column identification
- Dataset information
- Train route analysis

### Level 2 – Simple Data Processing
- Train-wise station analysis
- Number of stops per train
- Maximum and minimum stops

### Level 3 – Data Quality Checks
- Missing value checks
- Duplicate record checks
- Station sequence validation
- Verified dataset creation

### Level 4 – Basic Analysis and Visualization
- Journey duration calculation
- Journey classification into Short, Medium, and Long
- Average journey duration analysis
- High-traffic station analysis

### Level 5 – Advanced Analysis and Visualization
- Station-wise pivot table
- Station and route frequency cross-tabulation
- Train distribution analysis
- Key insights and observations

### Level 6 – Final Capstone Project
Developed an interactive train enquiry system that accepts source and destination station names and displays available direct trains with departure time, arrival time, and estimated journey duration.

## Key Findings

- Total train records: **186,074**
- Total unique train numbers: **11,113**
- Unique station codes: **8,147**
- Unique station names: **8,099**
- Highest train frequency station: **CSMT – CST-MUMBAI**
- Trains at CSMT: **1,027**

### Average Journey Duration

| Journey Type | Average Duration |
|---|---:|
| Short | 1.31 hours |
| Medium | 4.98 hours |
| Long | 14.27 hours |

### Journey Type Distribution

| Journey Type | Number of Trains |
|---|---:|
| Short | 6,531 |
| Medium | 2,459 |
| Long | 2,123 |

**Observation:** The dataset contains only one unique Route_Number, so meaningful comparisons between different route numbers are limited.

## Project Visualizations

### 1. Average Journey Duration by Route Type
![Average Journey Duration](Visualizations/journey_duration.png)

### 2. Top 10 High-Traffic Railway Stations
![High-Traffic Stations](Visualizations/station_traffic.png)

### 3. Top 10 Station Distribution
![Station Distribution](Visualizations/station_distribution.png)

### 4. Train Distribution by Route Number
![Train Distribution](Visualizations/route_distribution.png)

## Interactive Train Enquiry System

The Python program accepts:
- Source station
- Destination station

It displays:
- Available direct trains
- Train numbers
- Departure times
- Arrival times
- Estimated journey durations

**Example tested:** SAWANTWADI R to MADGOAN JN. returned 10 direct trains.

*Note: Results are based on the supplied static dataset and do not represent live railway schedules.*

## Repository Structure

```text
Train-Schedule-Analysis/
│
├── README.md
├── Train_Schedule_Analysis.ipynb
│
└── Visualizations/
    ├── journey_duration.png
    ├── station_traffic.png
    ├── station_distribution.png
    └── route_distribution.png
```

## Conclusion

This project provided practical experience in Python-based data analysis, data cleaning, data validation, exploratory analysis, visualization, and basic application development through an interactive train enquiry system.

## Author
**Harshitha Vaddella**

GitHub: [Harshitha-Vaddella](https://github.com/Harshitha-Vaddella)
