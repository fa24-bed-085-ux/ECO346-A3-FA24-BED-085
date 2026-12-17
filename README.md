# ECO346 – Assignment 3
## Data Visualization Techniques for Economists

**Registration Number:** 085  
**Focus Country:** Croatia  
**Semester:** Fall 2026  
**Section:** A  

## Introduction

In this assignment, I used Python to study solar electricity share in different countries. I used the given datasets to create world maps, compare map projections, and observe how solar electricity share changed from 2013 to 2023.

My focus country for this assignment is Croatia, selected using my registration number.

## Question 1: Joining Data to a World Map

### 1. Data Cleaning

First, I loaded the solar electricity dataset and selected the data for 2023. I removed rows with missing solar electricity share, missing or empty ISO codes, and regional codes starting with `OWID_`.

After cleaning, **210 rows** remained in the dataset.

### 2. Joining Data

I joined the solar dataset with the world map using three different country codes.

| Join Key | Matched Countries |
|---|---:|
| ISO_A3 | 167 |
| ISO_A3_EH | 169 |
| ADM0_A3 | 167 |

I selected **ISO_A3_EH** because it gave the highest number of matches.

### 3. Anti-Join

The anti-join showed 7 map units without matching solar data:

- Western Sahara
- French Southern and Antarctic Lands
- Lesotho
- Ukraine
- Northern Cyprus
- Somaliland
- Kosovo

There were also 41 solar dataset entries without a matching map unit. Most of these were small islands and territories.

### 4. Focus Country

I selected my focus country using the given registration number formula:

`k = ((N - 1) % 217) + 1`

For registration number 85, the selected country is **Croatia**.

| Detail | Value |
|---|---|
| Country | Croatia |
| ISO Code | HRV |
| Year | 2023 |
| Population | 3,896,023 |
| Electricity Generation | 17.44 |
| Solar Electricity | 0.41 |
| Solar Share | 2.351% |

Croatia was successfully matched with the world map.

### 5. Global Solar Map

Figure 1 shows the solar electricity share of different countries in 2023. The map helps us compare solar electricity use across the world.

**Figure 1: Global Solar Electricity Share (2023)**

## Question 2: Projections Change What a Map Says

### 1. Continent Area Shares

I calculated the area share of each continent using Web Mercator and Equal Earth projections.

The formula used was:

`Area Share = (Continent Area / Total World Area) × 100`

The results are shown below:

| Continent | Web Mercator (%) | Equal Earth (%) |
|---|---:|---:|
| Africa | 10.24 | 22.18 |
| Asia | 14.37 | 23.14 |
| Europe | 31.13 | 17.08 |
| North America | 34.62 | 18.13 |
| Oceania | 3.27 | 6.30 |
| Seven seas (open ocean) | 0.01 | 0.01 |
| South America | 6.36 | 13.15 |

### 2. Comparing Map Projections

Web Mercator and Equal Earth show the world differently.

Web Mercator makes areas near the poles look larger than their actual size. Equal Earth gives a more balanced representation of the areas of continents.

**Figure 2: Web Mercator Map**

**Figure 3: Equal Earth Map**

### 3. Africa and Europe

In Web Mercator, Africa has an area share of 10.24%, while Europe has 31.13%. In Equal Earth, Africa has 22.18%, while Europe has 17.08%.

This shows that Web Mercator makes Europe appear much larger compared with Africa. Equal Earth gives a more realistic comparison of their areas.

## Question 3: Mapping Change

### 1. Change in Solar Share

I compared the solar electricity share of countries in 2013 and 2023.

The formula used was:

`Change = Solar Share in 2023 - Solar Share in 2013`

The results show:

- Countries with an increase: **172**
- Countries with a decrease: **1**
- Countries with no change: **37**

The country with the largest increase was **Cook Islands**.

| Detail | Value |
|---|---|
| Country | Cook Islands |
| ISO Code | COK |
| Solar Share in 2013 | 0.0% |
| Solar Share in 2023 | 50.0% |
| Change | 50.0 percentage points |

### 2. Mapping Change

Figure 4 shows the change in solar electricity share between 2013 and 2023. It helps identify countries where solar electricity use increased or decreased.

**Figure 4: Solar Electricity Share Change (2013–2023)**

### 3. Croatia Comparison

I also compared solar electricity share in my focus country, Croatia.

| Year | Solar Share |
|---|---:|
| 2013 | 0.072% |
| 2023 | 2.351% |

The solar electricity share in Croatia increased by **2.279 percentage points** from 2013 to 2023. This shows that solar electricity became more important in Croatia during this period.

**Figure 5: Croatia Solar Share Comparison**

### 4. Colour Palette

I used a sequential colour palette to show the differences in solar electricity share. Lighter and darker shades make it easier to understand which countries have lower or higher solar electricity shares.

## Bonus: Population Cartogram

For the bonus task, I used population data from the World Development Indicators dataset.

I joined the population data with the world map. The population data matched with **169 map units**.

Figure 6 uses circles to represent population. Larger circles represent countries with larger populations, while smaller circles represent countries with smaller populations.

**Figure 6: Population Proportional-Symbol Map**

## Data Sources and Tools

**Data Sources:**
- Our World in Data
- World Development Indicators
- Natural Earth World Map

**Tools Used:**
- Python
- Google Colab
- Pandas
- GeoPandas
- Matplotlib
- NumPy

## Conclusion

In this assignment, I learned how to clean datasets, join data with world maps, use different map projections, and compare changes in solar electricity share. I also learned how maps and colours can help present data in a simple and understandable way. My focus country was Croatia, where solar electricity share increased between 2013 and 2023.
