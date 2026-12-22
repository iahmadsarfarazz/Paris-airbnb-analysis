# Paris Airbnb Listings Analysis

**Python · pandas · Matplotlib · Seaborn**

Exploring how price varies by neighbourhood and capacity, and how host sign-ups changed over time. Based on a Maven Analytics project.

## Key findings

- **64,690** Paris listings, with an average price of **€113** per night and a median of **€80**.
- **Elysee** is the most expensive neighbourhood (about €211 average) and **Menilmontant** the cheapest (about €75).
- In Elysee, larger listings generally cost more, though some capacities have very few listings.
- Listings whose hosts joined each year **peaked in 2015**, then fell sharply.

![Average price by neighbourhood](images/price_by_neighbourhood.png)
![Average price by capacity in Elysee](images/price_by_capacity.png)
![Listings by host join year](images/new_hosts_by_year.png)

## Limitations

- The data is a snapshot. Prices are current prices grouped by the year the host joined, not historical prices.
- "New hosts" counts listings, so a host with several listings is counted more than once.
- The fall after 2015 coincides with new rental regulations, but this analysis does not show they caused it. 2021 is a partial year.
- Some rows have a price or capacity of 0 and were not removed.

## Data

[Maven Analytics: Airbnb Listings & Reviews](https://mavenanalytics.io/data-playground) (source: Inside Airbnb, public domain). Download `Listings.csv` into a `data/` folder to run the notebook.
