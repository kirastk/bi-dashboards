# BI Dashboards

Business intelligence and data visualisation work in **Power BI**, built during
business analytics case seminars at HSE University.

---

## Restaurant Ratings

An interactive dashboard exploring how restaurant ratings relate to venue features
and customer demographics.

### Data

Public academic dataset — **[Restaurant & Consumer Data (UCI)](https://archive.ics.uci.edu/dataset/232/restaurant+consumer+data)**:
restaurant attributes (cuisine, payment methods, parking, alcohol service) joined
with consumer profiles and ratings. Ratings are scored 0–2 across three dimensions:
food, service and overall.

Source files are in [`restaurant-ratings/data/`](restaurant-ratings/data).

### Page 1 — Ratings by segment

![Restaurant ratings dashboard](restaurant-ratings/screenshots/ratings.png)

- Average food / service / overall ratings per venue, driven by a rating-type selector
- Rating distribution by alcohol service, parking type and marital status

### Page 2 — Cuisines and visit patterns

![Cuisines and visits dashboard](restaurant-ratings/screenshots/cuisines.png)

- Top 10 cuisines by number of visits
- Average visits per person segmented by customer weight category (BMI)

### Findings

- **Marital status tracks strongly with ratings.** Married customers rate highest
  (food ≈ 1.61), single customers sit mid-range (≈ 1.19), and widowed customers rate
  lowest (≈ 0.71) — a spread wider than any venue feature in the dataset.
- **Valet parking** venues score higher across all three rating dimensions than
  venues with public, none, or unspecified parking.
- **Venues serving alcohol** rate slightly higher on average than those that do not.
- **Mexican cuisine** dominates visit counts, ahead of American and pizzeria by a
  wide margin — worth remembering that the dataset was collected in Mexico, so this
  reflects the sample, not a general preference.

### Tech stack

`Power BI` · `Excel / Power Query` · `CSV`

### Structure

```
restaurant-ratings/
├── screenshots/
│   ├── ratings.png     # page 1: ratings by segment
│   └── cuisines.png    # page 2: cuisines and visit patterns
└── data/               # source CSVs (public UCI dataset)
```
