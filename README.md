# Did the EU Digital Markets Act change Amazon's private-label launches?

A difference-in-differences study of how many new Amazon-brand products appeared in EU and non-EU marketplaces around the Digital Markets Act (DMA).

**Finding:** we detect no statistically significant change in new listings in EU markets relative to the controls. The parallel-trends test fails, so this is not strong causal evidence either way.

![New listings by country](figures/new_listings_by_country.png)

## Question and design

Article 6(5) of the DMA bans gatekeepers from favouring their own products in rankings. Existing research mostly looks at search visibility. We ask whether Amazon also changed how many private-label products it *launches*.

| | |
|---|---|
| Treated markets | Germany, France, Italy, Spain |
| Control markets | United States, Canada, United Kingdom |
| Cutoff | 6 September 2023, when Amazon was designated a gatekeeper |
| Outcome | log(1 + new products listed) per country and month |
| Baseline sample | June 2021 to May 2024 |
| Model | Country and month fixed effects, standard errors clustered by country |

## Data

Metadata for about 594,000 product listings across seven marketplaces, collected from the [Keepa](https://keepa.com) API by searching for Amazon-owned brands. A product sold in several countries counts once in each.

## Results

| Specification | β | SE | p |
|---|---|---|---|
| Baseline, country × month | −0.06 | 0.26 | 0.82 |
| Country × category × month, 154 shared categories | 0.04 | 0.31 | 0.90 |
| Macro-category fixed effects, 20 clusters | 0.05 to 0.21 | | > 0.25 |

- The macro-category row is a range over ten clustering seeds, because the estimate depends on how K-means groups the categories. Its sample covers all available dates.
- The second row uses category-level data but no category fixed effects in the regression. The matching event study does include them.

![Baseline event study](figures/event_study_baseline.png)

## Limitations

- **Parallel trends are rejected** in the baseline (F = 3.5, p = 0.005).
- **There are only seven countries**, so clustered standard errors are unreliable.
- **Listing counts are one dimension.** We do not observe rankings, Buy Box outcomes or visibility.
- **The post-DMA period is short**, so slower effects would be missed.

## Repository

| Path | Contents |
|---|---|
| `notebooks/01_product_search.ipynb` | Finds Amazon-brand products with Keepa |
| `notebooks/02_product_metadata.ipynb` | Downloads brand, category and listing dates |
| `notebooks/03_descriptive_trends.ipynb` | Plots new listings over time |
| `notebooks/04_did_analysis.ipynb` | Difference-in-differences and event studies |
| `data/asins/` | Product identifiers by country |
| `data/products/` | Product metadata by country |

## Running it

```bash
pip install -r requirements.txt
jupyter lab
```

Notebooks 03 and 04 run on the included data. Notebooks 01 and 02 are only needed to collect the data again; they overwrite files in `data/` and need a Keepa key in the `KEEPA_API_KEY` environment variable.

## Authors

Lorenzo Grivet Talocia, Brian Facundo Morales Condorpocco and Andrea Spinnicchia.
