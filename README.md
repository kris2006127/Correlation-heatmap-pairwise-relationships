# Correlation Heatmap & Pairwise Relationship Analysis using MTCARS Dataset

## Overview

This project explores relationships between numerical variables in the MTCARS dataset using correlation analysis and data visualization techniques. The objective is to identify strong positive and negative relationships among vehicle characteristics and understand how different features influence one another.

The analysis includes Pearson correlation computation, correlation heatmap visualization, pairwise relationship exploration, and interpretation of the strongest correlations.

---

## Objectives

* Compute Pearson correlation coefficients between numerical features.
* Visualize correlations using a heatmap with an upper-triangle mask.
* Explore pairwise relationships using scatter plots and pairplots.
* Identify the strongest positive and negative correlations.
* Generate insights from the correlation structure of the dataset.

---

## Dataset

The MTCARS dataset contains technical specifications and performance metrics for various car models.

### Features

| Column | Description             |
| ------ | ----------------------- |
| mpg    | Miles per gallon        |
| cyl    | Number of cylinders     |
| disp   | Engine displacement     |
| hp     | Gross horsepower        |
| drat   | Rear axle ratio         |
| wt     | Vehicle weight          |
| qsec   | Quarter-mile time       |
| vs     | Engine configuration    |
| am     | Transmission type       |
| gear   | Number of forward gears |
| carb   | Number of carburetors   |

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Project Workflow

### 1. Data Loading

* Import dataset into Pandas DataFrame.
* Perform initial inspection and summary statistics.

### 2. Correlation Analysis

* Select numerical features.
* Compute Pearson correlation matrix.
* Analyze relationships between variables.

### 3. Correlation Heatmap

* Create a correlation heatmap using Seaborn.
* Apply an upper-triangle mask to avoid duplicate information.
* Annotate correlation values for easy interpretation.

### 4. Pairwise Relationship Analysis

* Generate pairplots for all numerical features.
* Create focused scatter plots for key variable pairs.
* Observe patterns, trends, and outliers.

### 5. Correlation Interpretation

* Identify strongest positive correlations.
* Identify strongest negative correlations.
* Summarize business and analytical insights.

---

## Key Findings

### Strong Positive Relationships

* Engine displacement and cylinders show a strong positive correlation.
* Vehicle weight is highly correlated with engine displacement.
* Cars with larger engines generally produce higher horsepower.

### Strong Negative Relationships

* MPG and vehicle weight have a strong negative correlation.
* MPG decreases as horsepower increases.
* Cars with more cylinders tend to have lower fuel efficiency.

### Insights

* Heavier vehicles typically consume more fuel.
* Larger engines produce more power but reduce fuel economy.
* Engine size, weight, and horsepower are closely related factors influencing vehicle performance.

---

## Visualizations

### Correlation Heatmap

Displays the strength and direction of relationships between numerical variables using color gradients and correlation coefficients.

### Pairplot

Provides scatter plots for all variable combinations and distribution plots for individual features.

### Scatter Plots

Focused analysis of:

* Horsepower vs MPG
* Weight vs MPG
* Displacement vs Horsepower

---

## Project Structure

```text
Correlation-Heatmap-Analysis/
│
├── mtcars.csv
├── correlation_analysis.ipynb
├── mtcars_correlation_matrix.csv
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/correlation-heatmap-analysis.git
```

Navigate to the project directory:

```bash
cd correlation-heatmap-analysis
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn
```

---

## Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
correlation_analysis.ipynb
```

Run all cells to generate the correlation matrix, heatmaps, pairplots, and analysis results.

---

## Output

* Pearson Correlation Matrix
* Correlation Heatmap
* Pairplot Visualizations
* Scatter Plot Analysis
* Correlation Summary Report

---

## Learning Outcomes

Through this project, you will learn:

* Correlation analysis techniques
* Pearson correlation interpretation
* Heatmap visualization with Seaborn
* Pairwise relationship exploration
* Feature relationship analysis in datasets
* Data visualization best practices

---

## Author
g v grisha

Data Analysis Project using Python, Pandas, NumPy, Matplotlib, and Seaborn.

