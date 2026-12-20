# Academic baseline — October 2026 elective project

The original assessed business report examined Amazon electronics product recommendations via popularity, user-user and item-item collaborative filtering, and SVD. Its filtered dataset contained 65,290 ratings, 1,540 users and 5,689 products after retaining users with at least 50 ratings and products with at least 5 ratings. Timestamp was removed in the original report.

The scores below are transcribed from the original supplied report's appendix. They apply to the assessed analysis only, not the December professional extension.

| Original model | RMSE | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Baseline User-User | 1.0012 | 0.855 | 0.858 | 0.856 |
| Optimized User-User | 0.9527 | 0.847 | 0.894 | 0.870 |
| Baseline Item-Item | 0.9950 | 0.838 | 0.845 | 0.841 |
| Optimized Item-Item | 0.9567 | 0.838 | 0.889 | 0.863 |
| Baseline SVD | 0.8882 | 0.853 | 0.880 | 0.866 |
| Optimized SVD | 0.8822 | 0.854 | 0.884 | 0.869 |

The original report chose tuned SVD on lowest RMSE and recommended popularity as a cold-start fallback. Tuned User-User had slightly higher recall and F1 than tuned SVD. The thresholded observed-rating metrics are not full-catalog retrieval metrics.

The December extension uses different time partitions, training-only eligibility and additional experiments, so its scores should not be characterized as a direct improvement over the original figures. Original report, grading and course documents remain private and unchanged. No official reassessment is claimed.
