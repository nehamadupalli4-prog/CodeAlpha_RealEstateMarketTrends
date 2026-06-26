# Real Estate Market Trends Dashboard – Power BI

## Overview

This project was developed as part of the **CodeAlpha Power BI Internship**. The dashboard provides insights into real estate market trends by analyzing property prices, property characteristics, geographical distribution, and market demand. It enables users to explore housing data through interactive visualizations and supports informed real estate decisions.

## Objective

The objective of this project is to develop an interactive Power BI dashboard that helps analyze:

- Property prices
- Market demand and supply
- Property characteristics
- Geographic distribution of properties
- Price trends over time
- Data-driven real estate insights

## Dataset

**Dataset Used:** King County House Sales Dataset (kc_house_data)

The dataset contains:
- Property Price
- Bedrooms
- Bathrooms
- Floors
- Living Area
- Lot Area
- Property Grade
- Property Condition
- Waterfront Information
- View Rating
- Geographic Coordinates (Latitude & Longitude)
- Sale Date

## Dashboard Features

### Key Performance Indicators (KPIs)

- Total Properties
- Average Property Price
- Maximum Property Price
- Average Living Area
- Average Bedrooms

### Property Price Analysis

- Average Property Price by Bedrooms
- Property Price by Condition
- Property Price Trend

### Market Analysis

- Property Distribution by Grade
- Living Area vs Property Price Analysis
- Property Feature Comparison

### Geographic Analysis

- Property Location Map
- Geographic Price Distribution

### Interactive Filters

- Bedrooms
- Bathrooms
- Floors
- Waterfront
- View

## Tools & Technologies

- Power BI Desktop
- DAX
- Data Modeling
- Data Visualization
- Geographic Map Visualizations

## DAX Measure Used

### Total Properties

```DAX
Total Properties =
COUNT(kc_house_data[id])

Dashboard Insights
Identified average and maximum property prices.
Compared property prices based on bedrooms and property condition.
Visualized the relationship between living area and property prices.
Analyzed geographical distribution of properties using map visualizations.
Explored market demand through property grade distribution.

Note: The selected dataset does not contain rental income information. Therefore, rental yield analysis could not be performed. The dashboard focuses on property prices, market distribution, location analysis, and market trends.

Project Deliverables
Power BI Dashboard (.pbix)
Interactive Market Analysis Report
Geographic Visualization
Property Trend Dashboard
Learning Outcomes

Through this project, I gained experience in:

Real Estate Data Analysis
Power BI Dashboard Design
Interactive Visualizations
Geographic Mapping
KPI Development
Business Intelligence Reporting
Dashboard Screenshots

Include:

Dashboard Overview
Property Price Analysis
Geographic Map
Trend Analysis
Interactive Filters
Author

Neha Madupalli

Internship: CodeAlpha Power BI Internship

Repository Structure

CodeAlpha_RealEstateMarketTrends/
│
├── Real_Estate_Market_Trends.pbix
├── kc_house_data.csv
├── README.md
├── screenshots/
│ ├── dashboard.png
│ ├── map.png
│ ├── trends.png
│ └── filters.png
