# Airbnb Pricing in Broward County, Florida (R)

**Exploring and modeling nightly prices for 17,167 Airbnb listings in Fort Lauderdale and surrounding cities**

![R](https://img.shields.io/badge/R-4.4-276DC3?logo=r&logoColor=white)
![tidyverse](https://img.shields.io/badge/tidyverse-2.0-1A162D)
![caret](https://img.shields.io/badge/caret-ML-8A2BE2)
![XGBoost](https://img.shields.io/badge/XGBoost-gradient%20boosting-1f77b4)
![Jupyter](https://img.shields.io/badge/Jupyter-IRkernel-F37626?logo=jupyter&logoColor=white)

What drives the price of an Airbnb stay in South Florida? This project cleans the Inside Airbnb snapshot for Broward County, maps where listings cluster, and compares a linear regression with XGBoost for predicting nightly price.

📓 **[Analysis notebook](notebooks/airbnb_broward_analysis.ipynb)** · 🌐 **[Notebook with all outputs (HTML)](reports/airbnb_broward_analysis.html)**

> See also: [DataPrep](https://github.com/katesprin/DataPrep), a Python follow-up on a newer snapshot (September 2026) that adds listing size from the detailed file, leak-free preprocessing, cross-validated XGBoost (test R² 0.80 on log price) and SHAP explanations.

---

## Key findings

| Question | Answer |
|---|---|
| **How does room type affect price?** | Entire homes cost the most. Holding other factors fixed, a private room is about **$252 cheaper** per night and a shared room about **$430 cheaper** (both *p* < 0.05). |
| **Where are the listings?** | K-means on location splits the county into three markets: the northern beach strip (Fort Lauderdale to Pompano Beach), the southern beach strip (Hollywood, Hallandale Beach) and inland neighborhoods. |
| **Is price related to availability?** | Only weakly: the trend between days available per year and price is nearly flat. |
| **Which model predicts price better?** | XGBoost cut test RMSE from **$583** (linear regression) to **$536**, an 8% improvement. Host portfolio size and review count were its most important features. |

<p align="center">
  <img src="figures/location_clusters.png" width="48%" alt="Listings clustered by location">
  <img src="figures/xgboost_feature_importance.png" width="48%" alt="XGBoost feature importance">
</p>

## Data

[Inside Airbnb](https://insideairbnb.com/get-the-data/) listings for Broward County, Florida, scraped 25 December 2024. Included in [`data/listings.csv`](data/listings.csv).

| | Count |
|---|---|
| Listings | 17,167 |
| With a valid price (> $0) | 15,983 |
| Median nightly price | $207 |
| Room type mix | 85.2% entire home · 13.5% private room · 0.9% hotel · 0.4% shared |

## Methods

- **Cleaning:** parse prices, convert review dates, set missing `reviews_per_month` to 0, drop listings with no price
- **Exploratory analysis:** log-scale price distribution, price by room type, price vs availability
- **Clustering:** K-means (k = 3) on standardized latitude and longitude
- **Modeling:** 70/30 train/test split; multiple linear regression vs XGBoost (20 rounds, depth 6, learning rate 0.2), compared on test RMSE

## Selected results

| Model | Features | Test RMSE |
|---|---|---|
| Linear regression | room type, minimum nights, reviews, availability, host listings | $583.46 |
| **XGBoost** | same + reviews per month | **$536.38** |

<p align="center">
  <img src="figures/price_distribution.png" width="48%" alt="Price distribution, log scale">
  <img src="figures/price_by_room_type.png" width="48%" alt="Price by room type">
</p>

## Repository structure

```
.
├── notebooks/
│   └── airbnb_broward_analysis.ipynb   # cleaning, EDA, clustering, regression, XGBoost
├── reports/
│   └── airbnb_broward_analysis.html    # executed notebook with all outputs
├── figures/                            # key figures exported from the notebook
├── data/
│   └── listings.csv                    # Inside Airbnb, Broward County, Dec 2024
├── LICENSE
└── README.md
```

## Reproducing the analysis

The notebook uses the R kernel for Jupyter ([IRkernel](https://irkernel.github.io/)).

```r
install.packages(c("tidyverse", "caret", "xgboost", "IRkernel"))
IRkernel::installspec()
```

Then open `notebooks/airbnb_broward_analysis.ipynb` and run all cells. The data is read from `../data/listings.csv`. Random seed 123 is used for clustering and the train/test split.

## Limitations

- Prices are heavily skewed, with a few listings priced in the tens of thousands per night. Both models were fit on raw price, so RMSE is dominated by these outliers; modeling log price or capping extremes would likely help (this is done in the [DataPrep](https://github.com/katesprin/DataPrep) follow-up).
- Listing size (bedrooms, bathrooms, guests) is not in this summary file, which limits how much price variation the models can explain.
- A single snapshot taken on Christmas Day, so prices reflect peak-season listings.

## Author

**Kate Nikitina**

## License

Code is released under the [MIT License](LICENSE). Inside Airbnb data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
