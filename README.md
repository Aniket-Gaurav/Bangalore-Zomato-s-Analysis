# Zomato Bangalore Restaurant Analysis & Visualization

![Project Banner](https://i.imgur.com/your-banner-image-url.png) ### A comprehensive analysis of the Bangalore restaurant scene using Python for data cleaning, EDA, and Power BI for interactive dashboarding.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Tools and Libraries](#tools-and-libraries)
- [Project Workflow](#project-workflow)
- [Key Insights from the Analysis](#key-insights-from-the-analysis)
- [Power BI Dashboard](#power-bi-dashboard)
- [How to Set Up and Run This Project](#how-to-set-up-and-run-this-project)

---

## Project Overview
This project aims to analyze the Zomato dataset for Bangalore to extract meaningful insights about its food industry. The process involves comprehensive data cleaning, exploratory data analysis (EDA) to identify patterns and trends, and finally, the creation of a dynamic, interactive dashboard in Power BI to present the findings in a visually compelling way.

---

## Problem Statement
The primary objective is to answer key business and customer-centric questions, such as:
1.  What are the most popular cuisines and restaurant types in Bangalore?
2.  Which locations have the highest density of restaurants, and which are the most highly-rated?
3.  What is the relationship between restaurant ratings, cost for two, and the availability of online ordering and table booking?
4.  What is the overall distribution of restaurant ratings and what can be considered an average or good rating in the city?

---

## Dataset
The dataset used for this project was sourced from **Kaggle**:
* **Dataset Name**: [Zomato Bangalore Restaurants](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants)
* **Description**: The file `zomato.csv` contains data on approximately 51,000 restaurants, with features including restaurant name, location, cuisine, rating, cost, and more.

---

## Tools and Libraries
- **Programming Language**: `Python 3.x`
- **Data Manipulation**: `Pandas`, `NumPy`
- **Data Visualization**: `Matplotlib`, `Seaborn`
- **Development Environment**: `Jupyter Notebook`
- **Business Intelligence**: `Microsoft Power BI`

---

## Project Workflow
The project followed a structured approach from data acquisition to final presentation:

1.  **Data Sourcing**: The `zomato.csv` dataset was downloaded from Kaggle.

2.  **Data Cleaning and Preprocessing (Jupyter Notebook)**:
    * Loaded the dataset into a Pandas DataFrame.
    * Dropped irrelevant columns (`url`, `phone`, `dish_liked`) that were not needed for the analysis.
    * Handled missing values, primarily by dropping rows where crucial data (`rate`, `location`, `approx_cost(for two people)`) was absent.
    * Cleaned the `rate` column by removing the '/5' suffix, handling 'NEW' and '-' entries, and converting the data type to `float`.
    * Cleaned the `approx_cost(for two people)` column by removing commas and converting the data type to `int`.
    * Renamed columns for better readability and accessibility (e.g., `approx_cost(for two people)` to `cost_for_two`).
    * Saved the cleaned dataset as `zomato_cleaned.csv` for use in Power BI.

3.  **Exploratory Data Analysis (EDA) (Jupyter Notebook)**:
    * Performed statistical analysis to understand the distribution of key numerical columns like `rate` and `cost_for_two`.
    * Created various visualizations (bar charts, histograms, count plots) to identify top locations, popular cuisines, and common restaurant types.
    * Analyzed relationships between different variables, such as the impact of online ordering on restaurant ratings.

4.  **Dashboard Creation (Power BI)**:
    * Imported the `zomato_cleaned.csv` file into Power BI Desktop.
    * Developed an interactive dashboard with slicers for `Location`, `Cuisine`, and `Restaurant Type`.
    * Included key performance indicators (KPIs) like Total Restaurants, Average Rating, and Average Cost.
    * Used a variety of visuals, including bar charts, donut charts, maps, and scatter plots, to present insights effectively.

---

## Key Insights from the Analysis
- **High-Density Locations**: **BTM Layout** and **HSR Layout** have the highest concentration of restaurants in Bangalore.
- **Most Common Restaurant Type**: **Quick Bites** is the most prevalent type of restaurant, indicating a high demand for fast and casual dining.
- **Rating Distribution**: The majority of restaurants in Bangalore have ratings between **3.5 and 4.2**.
- **Online Ordering is Key**: Restaurants that offer online ordering services tend to have a higher number of votes and slightly higher ratings on average.
- **Cost vs. Rating**: There is only a weak positive correlation between the cost of a meal and its rating, suggesting that expensive restaurants are not always the best-rated.

---

## Power BI Dashboard
The final dashboard provides a consolidated view of the entire analysis. It allows users to dynamically filter and explore the data to derive their own insights.

*(**Action Required**: Insert a high-quality screenshot of your final Power BI dashboard here.)*

![Dashboard Screenshot](https://i.imgur.com/your-dashboard-image.png)

---

## How to Set Up and Run This Project
To reproduce this analysis on your own machine, please follow the steps below:

1.  **Clone the Repository**:
    ```bash
    git clone [https://github.com/your-username/Zomato_Analysis.git](https://github.com/your-username/Zomato_Analysis.git)
    cd Zomato_Analysis
    ```

2.  **Create a Virtual Environment (Recommended)**:
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install Required Libraries**:
    ```bash
    pip install pandas numpy matplotlib seaborn jupyter
    ```

4.  **Download the Dataset**:
    * Download `zomato.csv` from the [Kaggle link](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants).
    * Place the `zomato.csv` file inside the `/data` directory.

5.  **Run the Jupyter Notebook**:
    * Launch Jupyter Notebook:
        ```bash
        jupyter notebook
        ```
    * Navigate to the `/notebooks` directory and open the analysis notebook to see the data cleaning and EDA process.

6.  **View the Dashboard**:
    * Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/en-us/desktop/).
    * Open the `.pbix` file (if you have saved one) to view and interact with the dashboard.
