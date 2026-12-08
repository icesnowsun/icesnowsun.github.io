---
layout: page
title: Modeling rapid kidney decline in CKDu
description: The same data, three models, and a tenfold difference in who counts as a rapid decliner.
importance: 3
category: work
related_publications: true
---

Chronic kidney disease of uncertain etiology affects agricultural communities in
Sri Lanka without diabetes or hypertension to explain it. Identifying who is
declining fast is the first step toward understanding why — and it turns out to
depend uncomfortably on how you ask.

## The question

"Rapid decline" sounds like an observation. It is a modeling choice.

In the Kidney Progression Project — 292 participants in an endemic area,
followed since 2017 — I proposed and implemented comparisons of three approaches
to the same eGFR trajectories:

- **Individual-level OLS slopes** — one regression per participant
- **Linear mixed-effects models** — individual slopes shrunk toward the
  population mean
- **Latent class mixed models** — participants sorted into distinct trajectory
  classes

Each was fitted both pooled and sex-stratified.

## The result

On identical data, the proportion classified as rapid decliners ranged from
**2.8% to 31.0% among women** and **0.9% to 20.8% among men** — a more than
tenfold spread, driven only by the choice of model and whether it was fitted
pooled or stratified.

The disagreement is not noise. Pooled mixed models over-shrink individual slopes
relative to stratified fits, because they borrow strength across groups whose
trajectories differ. A single reported prevalence of rapid decline therefore
conceals a decision that changes the answer by an order of magnitude.

## Why it matters downstream

This work provided the analytic basis for a subsequent machine-learning study of
CKDu progression in the same cohort, on which I am second author (manuscript in
preparation; World Congress of Nephrology 2026 abstract). A prediction model
inherits whatever definition of the outcome you hand it — so the question of how
"rapid decline" is defined is upstream of every model trained to predict it.

First-author poster, Joint Statistical Meetings 2024; also presented at the 2024
Stanford SRP Poster Symposium.

## Related work in this cohort

The same cohort supports work on natural history and risk factors for kidney
function decline {% cite hewavitharana2023ckdu %}.
