# econ5200-lab18-model-evaluation
## Model Evaluation: A Metric That Chose Itself

### Objective
I wanted to find out whether the "best" model depends on how you score it, and to report every score with a measure of its uncertainty.

### Methodology
- I trained three models (logistic regression, random forest, and gradient boosting) and scored all three on the same test set of 3,000 rows.
- I scored each model four ways: accuracy, average precision, ROC AUC, and expected cost. For expected cost, I counted a missed case as 10 times as costly as a false alarm.
- I put a bootstrap interval on every score so I could see how much each number might move with a different sample.
- I ran a decision curve analysis. I used a threshold of 1/11 because that is the threshold a 10 : 1 cost ratio implies. I compared each model's net benefit against the simple rule of treating everyone.
- I wrote my own paired bootstrap for the gap between two models. It resamples the same rows for both models each time, so the interval describes the difference itself rather than each model on its own.
- I packaged the work as a module in which every comparison of two models comes with a paired interval.

### Key Findings
- **The metric picked the winner.** Three different models came out on top depending on the score:
  - Gradient boosting had the best accuracy (0.8923) and the best average precision (0.7185).
  - The random forest had the best ROC AUC (0.8980).
  - Logistic regression had the lowest expected cost (0.4347) when a missed case cost 10 times a false alarm.
- **The scores have real uncertainty.** The forest's ROC AUC of 0.8980 had a bootstrap interval of 0.8837 to 0.9120.
- **Logistic regression beat treating everyone.** At the 1/11 threshold, its net benefit was 0.1339, compared with 0.0954 for treating everyone.
- **A small gap can still be a real one.** The forest's ROC AUC lead over boosting was only 0.0078, but the paired interval ran from 0.0020 to 0.0135. That range does not include zero, so the lead holds up on this test set.
- **What I took away:** Before comparing models, I need to decide which mistakes matter and how much. Otherwise the choice of metric quietly makes the decision for me.
