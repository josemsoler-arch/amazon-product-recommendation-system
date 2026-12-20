# Amazon Product Recommendation System

**Jose M. Soler** · Applied AI and Data Science · Independent academic portfolio project

[View Professional Presentation (PDF)](presentation/Amazon_Product_Recommendation_Professional_Portfolio.pdf)

[Explore the executed publication notebook](notebooks/Amazon_Product_Recommendation_V2_GitHub_Publication.ipynb) · [Academic baseline](documentation/academic-baseline.md) · [Version history](documentation/version-history.md)

Which model estimates customer ratings most accurately, and which policy actually retrieves relevant products in the top ten? These are different objectives, and this project evaluates them separately.

## What the research found

An original October 2026 elective project compared popularity, user-user similarity, item-item similarity and matrix factorization. The December 2026 **V2 professional extension** redesigned the validation around time, investigated ranking performance, and evaluated frozen settings against later historical ratings. It is a separate experiment from the assessed report.

| V2 metric                                   | Development validation | Reserved chronological test |
| ------------------------------------------- | ---------------------: | --------------------------: |
| Optimized SVD rating RMSE (lower is better) |               0.908738 |                    0.853073 |
| Smoothed popularity warm NDCG@10            |               0.036208 |                    0.015564 |
| Smoothed popularity warm Recall@10          |                  6.97% |                       2.09% |
| Cold fallback NDCG@10                       |               0.024857 |                    0.017368 |

**Decision:** retain tuned SVD as a conditional rating-estimation benchmark and smoothed popularity as the top-10 ranking benchmark. Lower rating error did not establish better retrieval. Only **2,012 of 1,571,868 reserved ratings (0.128%)** were warm novel eligible pairs; ranking quality is low. Neither benchmark is recommended for commercial deployment without new evidence.

## Data and evaluation design

Historical electronics ratings: 7,824,482 rows with user ID, product ID, 1–5 star rating and Unix timestamp. Split chronologically at January 12, 2014 and derive eligibility using historical data only. The outer training snapshot contains 43,239 eligible ratings from 1,103 users and 4,099 products. Rating history is sparse (99.04% unobserved matrix entries); 82.47% of eligible ratings are four or five stars.

![Eligible historical rating distribution](images/rating-distribution.png)

Nested chronological partitions support the development experiment (1,153 warm novel validation ratings from 487 users). Eligibility uses at least 50 historical ratings per user, then at least 5 ratings per product from those users. The later portion remains reserved from revised tuning. This is not a fresh external dataset or a fully nested cross-validation study.

[Activity and sparsity](images/activity-and-sparsity.png) · [Detailed methodology](documentation/methodology.md)

## Rating model comparison

| V2 development model | Baseline RMSE | Optimized RMSE | Optimized observed-rating F1 |
| -------------------- | ------------: | -------------: | ---------------------------: |
| User–User KNN        |      0.989890 |       0.959152 |                     0.859462 |
| Item–Item KNN        |      1.000020 |       0.976700 |                     0.850876 |
| SVD                  |      0.912441 |   **0.908738** |                     0.863304 |

Grid search evaluated **63 configurations** on the earlier chronological development holdout: 18 per neighborhood family and 27 for SVD. Tuned SVD uses 20 epochs, learning rate 0.005, regularization 0.2 and random state 1. Tuned user-user KNN had the highest observed-rating precision (0.836991); tuned SVD led on RMSE, recall and F1.

![Development RMSE reductions after tuning](images/rmse-improvement.png)

[Full model comparison](images/model-comparison.png) · [SVD tuning landscape](images/svd-tuning-grid.png)

## Retrieval, cold start and business trade-offs

Ranking is evaluated separately over the eligible, unseen product catalog using actual relevant future ratings (four or five stars). NDCG@10 rewards relevant items near the top. A popularity prior with strength 20 was selected on development NDCG; a 25% maximum-weight hybrid had slightly higher recall but no demonstrated NDCG advantage in a paired user bootstrap.

![Catalog ranking model comparison and hybrid policy trade-off](images/ranking-tradeoffs.png)

Smoothed popularity returns recommendations for unknown users but cannot retrieve unknown products. The reserved warm ranking test covers 644 evaluable users; cold ranking covers 227,880 evaluable users outside eligible historical training. These populations differ. Final warm catalog coverage is just 0.366%. The final SVD RMSE 95% customer-bootstrap interval is 0.804506–0.901951; one-star ratings are overpredicted by 2.90 stars on average.

[Ranking coverage](images/ranking-coverage.png) · [Bootstrap intervals](images/ranking-bootstrap.png) · [Final rating bias](images/final-rating-bias.png)

## Explainability and proposed business evaluation

SVD score decomposition explains contributions from a global mean, user bias, product bias and latent interaction plus clipping. Smoothed popularity adds historical product evidence to a global prior. The notebook preserves this model-native explanation code; individual-user outputs are removed. These explanations are not SHAP values or evidence of causation.

A hypothetical scenario with 100,000 sessions/month, 3% baseline conversion, $80 average order value, 25% contribution margin and $2,000 incremental monthly costs has a 3.33% relative-lift break-even point. A 5% relative lift would yield $1,000 incremental monthly contribution under those assumptions. The ratings dataset contains no purchase or revenue measurements to establish such lift.

[Popularity score decomposition](images/popularity-explanation.png) · [Illustrative business sensitivity](images/business-sensitivity.png) · [Model limitations](documentation/model-limitations.md)

## Reproduce privately

Saved aggregate results can be inspected without running the notebook. The raw dataset is excluded. Use the recorded Python 3.12.10 environment and pinned dependencies; obtain an authorized local copy separately. Running all code regenerates individual user examples, so use a private duplicate, not the publication notebook. See [reproduction instructions](documentation/reproduction.md) and [data documentation](data/README.md).

This research prototype is an independent educational project and is not endorsed by, affiliated with or deployed by Amazon. V2 is post-assessment work; the original assessed report and master notebook remain private. No new training or clean-environment reproduction was performed for this GitHub edition.
