# customer_segmentation
# Customer Segmentation with K-Means

## Goal
# Customer Segmentation with K-Means

## Introduction

Not all customers shop the same way, so treating them all alike wastes
marketing effort. The goal of this project is to group customers into
distinct segments based on their income and spending behaviour, so a
business can decide where to focus.

I use the Mall Customers dataset (200 customers with age, gender, annual
income and spending score). After exploring the data, I apply k-means
clustering to find the segments, choose the number of groups using the
elbow method and silhouette score, and profile each segment.

The notebook ends with a description of each segment and a recommendation
on which one to prioritise.

## Dataset
Mall Customers dataset (Kaggle): 200 customers, with age, gender,
annual income and spending score.

## Method

- **Explored the data:** checked the size, data types, and missing values (there were none), then looked at the distributions of age, income and spending score and at income vs spending in a scatter plot.
- **Scaled the features:** standardised annual income and spending score with `StandardScaler`, so that neither one dominates the distance calculations in k-means.
- **Chose the number of clusters:** compared k = 1 to 10 with the elbow method and silhouette score. The elbow flattens after k = 5, and the silhouette score peaks at k = 5 (0.555).
- **Profiled the segments:** fitted k-means with k = 5 on income and spending score, then described each segment by its average age, income and spending score, and checked the gender split.

## Results

The model found five customer segments:

![Customer segments](segments.png)

| Segment | Customers | Avg. age | Avg. income (k$) | Avg. spending score |
|---|---|---|---|---|
| Mainstream | 81 | 42.7 | 55.3 | 49.5 |
| Big spenders (VIP) | 39 | 32.7 | 86.5 | 82.1 |
| Wealthy savers | 35 | 41.1 | 88.2 | 17.1 |
| Budget-conscious | 23 | 45.2 | 26.3 | 20.9 |
| Young enthusiasts | 22 | 25.3 | 25.7 | 79.4 |

Age and gender were not used for clustering. Afterwards I found that the two high-spending segments are younger on average, though the overall correlation between age and spending score is weak (-0.33). Gender is spread fairly evenly across all segments.

## Recommendations

**Focus first on the Wealthy savers.** These 35 customers earn about $88k on average but score only 17 on spending, so they can afford to buy but are not doing so here. I would start by finding out why (for example with a short survey, or by testing premium offers on a small group) before running a wider campaign.

Other segments:
- **Big spenders (VIP):** protect them with loyalty rewards and early access.
- **Young enthusiasts:** keep them engaged with trend-led products and small rewards, since they spend a lot despite a low income.
- **Budget-conscious:** use low-cost promotions only, as their spending is limited by income.

## Limitations

- The dataset is small (200 customers), so the segments may not hold for a larger customer base.
- The spending score was supplied with the dataset, not calculated from real purchases, so the recommendations are illustrative rather than proven.
- The data contains no information on which products customers buy or where, so product-level recommendations would need more data.
- The segments are unusually clean compared with real-world data, which is usually messier.

## Tools
Python, pandas, seaborn, matplotlib, scikit-learn
