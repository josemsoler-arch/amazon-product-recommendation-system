# V2 professional extension methodology

## Chronological design

A raw 7,824,482-row, four-column table is split by its 80th timestamp percentile (January 12, 2014), retaining ties on the reserved side. The outer history has 6,252,614 rows and the reserved period has 1,571,868. Filter historical users with at least 50 ratings, then products with at least 5 ratings from those users. The filtered outer historical snapshot has 43,239 ratings, 1,103 users and 4,099 products.

The inner fitting partition comes from the earlier 80% of the raw outer history (cutoff July 27, 2013). Inner eligibility is independently derived before fitting. The fit set has 29,860 ratings, and development evaluation has 1,153 novel warm-start ratings across 487 users; EDA describes the outer historical eligibility snapshot, which includes the inner development period.

## Rating prediction

Surprise KNNBasic (cosine, user-based or item-based) and SVD baselines are compared using an observed-rating metric function on development data.
- KNN grids: k = 10/20/30, min_k = 3/6/9, similarity = MSD/cosine. 18 candidates per family.
- SVD grid: n_epochs = 10/20/30, lr_all = 0.001/0.005/0.01, reg_all = 0.2/0.4/0.6. 27 candidates.
- Select by unrounded development RMSE, then grid order. Best user-user: k=30, min_k=6, cosine; best item-item: k=10, min_k=3, cosine; best SVD: 20 epochs, learning rate 0.005, regularization 0.2, seed 1.
- Rating-model selection compares all six baseline/tuned configurations by lowest RMSE, then F1. This is a single chronological development holdout, not three-fold grid-search cross-validation.

Observed-rating Precision@10 and Recall@10 are macro-averaged over known validation pairs with actual and predicted relevance threshold 3.5, with zero denominators set to zero. F1 is computed from unrounded macro precision and recall.

## Ranking and cold start

Rank the unseen eligible catalog for users with at least one novel relevant future item (rating >=4). Catalog Precision@10 divides hits by ten, Recall@10 by the number of observed relevant items; NDCG discounts rank using log2. Unknown/nonrated items count as offline non-hits, not confirmed dislikes. Coverage is the fraction of eligible products recommended.

Compare raw product-mean popularity and six rating models. Subsequently compare six ranking policies: five maximum blend weights (0, .25, .5, .75, 1) and pure personalization. The smoothed popularity formula combines the product rating evidence with a global rating prior of strength 20; personalization weight increases with eligible user activity (scale 10). Select by development NDCG, then recall and lower weight. Weight zero wins. Cold users are absent from the eligible history; their known-product fallback is smoothed popularity.

## Frozen evaluation and uncertainty

Freeze optimized SVD and zero-personalization popularity, refit on the full outer historical eligible snapshot, and report separate conditional rating/ranking results. The implementation asserts the frozen settings. No further tuning on the reserved period is proposed.
- Warm novel rating rows: 2,012 across 690 users.
- Warm ranking: 644 users with relevant unseen eligible products.
- Cold ranking: 227,880 evaluable users out of 1,046,265 cold users.
- Paired user bootstrap (2,000 draws) compares popularity and 25% blend in development; final customer-cluster bootstrap quantifies conditional uncertainty.

The exact additive SVD and smoothed-popularity decomposition are model-specific explanations, not SHAP. The business simulation and operating plans are hypothetical.

See [the publication notebook](../notebooks/Amazon_Product_Recommendation_V2_GitHub_Publication.ipynb) for the saved results and preserved code.
