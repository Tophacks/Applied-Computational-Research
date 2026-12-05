# MergerLab — chronological M&A outcome evaluation

## Research question
Can announcement-time features improve acquisition outcome forecasts relative to a historical-rate baseline without future-information leakage?

## Historical results
The initial outcome-aware prototype comprised 39 deals (28 completed, 11 abandoned). A chronological evaluation of 37 eligible deals produced AUC 0.519 for L2 logistic regression versus 0.426 for the base rate; Brier scores were 0.223 and 0.207 respectively. The model did not establish improved probability forecasts.

A separate SEC tender-offer cohort contained five eligible control acquisitions. All completed, and the registered rule abstained because minimum class and forecast requirements were unmet.

A separate pre-2015 cohort screened 200 offers: 22 verified completions, three verified failures and 175 unresolved outcomes. The registered model abstained on all 200. A relaxed exploratory run issued 61 forecasts, nine with verified outcomes; logistic Brier 0.199625 versus baseline 0.198046. This does not establish predictive improvement.

## Method and limitations
Rolling-origin evaluation admits only outcomes public before the forecast. Missing evidence remains unresolved. Source publication timing and selection bias remain limitations; the initial prototype is outcome-aware. Cohorts are not pooled. Neither a reliable Adobe–Figma prediction nor an investment strategy is established.

Source: internal MergerLab baseline, Cycle 2 and pre-2015 evaluation reports. No transaction-level data or private code is redistributed.
