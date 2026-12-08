# econ5200-lab18-model-evaluation
# Model Evaluation: A Metric That Chose Itself

## Objective

I scored three models four different ways on the same test set to see how the choice of metric can pick the winner, and then put intervals on the results to see which differences hold up.

## Methodology

- Scored logistic regression, a random forest, and gradient boosting on one test set of 3,000 rows.
- Used four metrics: accuracy, ROC AUC, average precision, and expected cost, where a missed case costs 10 times a false alarm.
- Put a bootstrap interval on every score by resampling the test rows and scoring again.
- Used decision curve analysis to compare the models without naming a dollar figure. A threshold of 1/11 stands for the 10 : 1 cost ratio, and I compared each model's net benefit with treating everyone.
- Wrote my own paired bootstrap for the gap between two models. Each resample draws one set of rows and scores both models on it.
- Shipped a module in which every comparison of two models comes with a paired interval.

## Key Findings

- No single model won. Boosting was best on accuracy (0.8923) and average precision (0.7189), the forest was best on ROC AUC (0.8981), and logistic regression was best on expected cost (0.4347).
- The bootstrap intervals show how much uncertainty sits behind each score. The forest's ROC AUC interval ran from 0.8837 to 0.9121.
- At the 1/11 threshold, logistic regression had a net benefit of 0.1339, compared with 0.0954 for treating everyone.
- The forest's ROC AUC lead over boosting was 0.0078, with a paired interval of 0.0020 to 0.0135. Because that interval stays above zero, the lead holds up on this test set.
- The main lesson for me is to choose the metric, and the cost ratio behind it, before looking at the results, and to report an interval on the gap whenever I claim one model beats another.
