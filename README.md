# Antananarivo Rental Market Analysis

##  Project Overview

This project cleans and analyzes rental housing listings in **Antananarivo, Madagascar**.
The dataset was created by scraping rental listings and extracting structured information from raw HTML content.

The goal is to better understand the **rental market**, including:

* Average rent prices
* Price differences between neighborhoods (quarters)
* Price differences by housing type
* Housing amenities (electricity, water, vehicle access)

---

# Dataset Description

The final cleaned dataset contains **3710 rental listings** with the following features:

| Column              | Description                                      |
| ------------------- | ------------------------------------------------ |
| `rent`              | Monthly rent price                               |
| `city`              | City where the property is located               |
| `quarter`           | Neighborhood                                     |
| `house_type`        | Type of property (apartment, house, villa, etc.) |
| `number_pieces`     | Number of rooms                                  |
| `access_motorcycle` | Motorcycle access available                      |
| `access_car`        | Car access available                             |
| `with_electricity`  | Electricity availability                         |
| `with_water`        | Water availability                               |
| `currency`          | Currency used for the rent                       |
| `rent_frequency`    | Rent payment frequency (e.g. per month)          |
| `url`               | Source link                              |

---

# Data Pipeline

The notebook follows several steps to transform raw data into a usable dataset.

## Combine Multiple CSV Files

All scraped datasets are combined into a single dataframe.

```python
files = glob.glob('datasets/*.csv')
```

---

##  HTML Parsing

The property details stored in HTML are parsed using **BeautifulSoup** to extract structured information.

Example extracted information:

* property type
* number of rooms
* housing amenities (electricity, water, vehicle access)
* vehicle access

---

## Feature Extraction

Custom functions extract useful information using **regular expressions** or **split function**:

* house type detection
* electricity availability
* water availability
* motorcycle or car access
* number of rooms
* rent value and currency

Example:

```python
def extract_price(house_info):
    pattern = re.compile(r'\b\d+\b')
```

---

## Data Cleaning

Cleaning steps include:

* Standardizing house type names
* Removing listings without prices
* Removing duplicate listings by urls

---

## Final Dataset

After cleaning:

* **Initial rows:** 18,026
* **Final rows:** 3,710

The cleaned dataset is saved as:

```
datasets/clean_dataset/final_dataset.csv
```

---

# Exploratory Data Analysis

Several visualizations were created using **Matplotlib**.

### Average Cheapest Rent by Quarter

Shows neighborhoods containing the lowest rental listings.

### Average Most Expensive Rent by Quarter

Highlights areas with luxury or high-end housing.

### Average Rent by House Type

Compares rental prices between:

* apartments
* houses
* villas
* studios
* commercial spaces

### House Type Distribution in a Quarter

Example analysis of specific neighborhoods such as:

* Antsahameva
* Ambohipo

This helps identify the **housing composition of each area**.

---

# Libraries Used

* Pandas
* NumPy
* Matplotlib
* BeautifulSoup
* Regular Expressions
* Glob2

---

# Project Structure

```
rent_price_analysis/
│
├── datasets/
│   ├── *.csv
│   └── clean_dataset/
│       └── final_dataset.csv
│
├──  rent_pricing_analysis.ipynb
│   
│
└── README.md
```

---

# Possible Future Improvements

* Improve house type classification
* Build a rental price prediction model


