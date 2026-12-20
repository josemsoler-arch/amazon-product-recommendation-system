# Model limitations and proposed next actions

- **Evaluation scope:** the revised outer holdout was excluded from revised tuning, but comes from the same historical data source previously used in the assessed analysis. It is not new external data. A single chronological development holdout cannot establish stability across periods. Use fresh rolling-origin validation before a pilot.
- **Conditional coverage:** only 2,012 of 1,571,868 reserved rows are eligible warm novel rating pairs. Cold users and warm users have different evaluation denominators. Final warm ranking NDCG@10 is 0.015564 and catalog coverage 0.366%. Unknown items cannot be scored by the current design.
- **Selection and exposure bias:** ratings are self-selected, historical and concentrated toward high values. Nonrated products are not necessarily disliked. The filters favor active users and established products, and popularity may concentrate exposure.
- **Rating bias:** final one-star actual ratings average a prediction of 3.90 (45 observations). RMSE alone can conceal poor negative-preference prediction. Monitor errors by rating and user activity.
- **Ranking versus prediction:** optimized SVD has lower conditional RMSE but did not win ranking selection. The development paired popularity-versus-hybrid interval includes zero; this does not prove equivalence.
- **Commercial evidence:** no impressions, clicks, orders, revenue, costs, experiment assignments or inventory are provided. Hypothetical contribution scenarios do not demonstrate achievable conversion lift. The system has not been deployed.
- **Explainability:** exact model-score reconstruction does not establish causal relationships, semantic latent factors or demographic fairness. Individual-user outputs are excluded from publication. Do not infer protected attributes from identifiers.
- **Privacy and licensing:** use an authorized dataset locally. Do not redistribute raw records, user-level outputs, fitted artifacts or course materials. Code is retained for private reproduction.

## Proposed responsibilities

| Owner | Next action |
|---|---|
| Data scientist | Broaden eligibility, evaluate on new temporal partitions, validate rating and catalog ranking metrics |
| ML engineer | Add metadata or an exploration strategy for unknown products, verify serving parity and fallback |
| Platform engineer | Test latency, errors, caching, versioning and rollback |
| Product manager and analyst | Predefine conversion and contribution outcomes and guardrails for a controlled online experiment |
| Responsible AI and privacy leads | Review exposure concentration, access controls, data retention and monitoring |

Only consider a limited pilot after fresh validation, meaningful ranking/coverage improvements, privacy review and technical readiness. No achieved business lift or Amazon deployment is claimed.
