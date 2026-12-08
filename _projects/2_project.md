---
layout: page
title: Measuring who a cohort actually represents
description: A generalizability score for RADx-UP, and what aggregate scores hide.
importance: 2
category: work
related_publications: false
---

RADx-UP is the NIH's COVID-19 testing initiative for underserved communities —
more than 350,000 participants across 144 projects. It was designed to reach
populations that research usually misses. Did it?

## Aggregates hide the thing you are checking for

The standard move is to compare the cohort's demographics against census
benchmarks, one variable at a time, and report how close they are. A
similarity-based generalizability score does this formally and returns a single
number.

The trouble is that a cohort can match well on every margin and still be wrong
in every joint category. Matching on sex and separately on age says nothing
about whether you reached older men. Computing the score on **intersectional**
strata rather than marginal ones is what makes the gap visible — and the gap is
usually where the underserved subgroup lives.

## What I did

I implemented the generalizability score against 2020 U.S. Census benchmarks
across geographic and intersectional demographic strata, and showed that
aggregate scores can mask subgroup differences.

I also designed the visual presentation — radar charts and maps — that the study
team adopted. A score is only useful if the people running the study can see
where it comes from; a number alone invites either over-trust or dismissal.

Separately, I derived and computed an alternative **power-weighted**
aggregation, on the reasoning that a subgroup's contribution to a score should
reflect what it contributes to the study's ability to detect anything. That
analysis is ongoing.

## Output

First-author poster at the Joint Statistical Meetings 2025, re-presented at the
Stanford SRP Poster Symposium after JSM feedback with the method rather than the
cohort as the focus. First-author manuscript in preparation.

## Why it generalizes

Nothing here is specific to RADx-UP or to COVID-19. Any study claiming to speak
for a population faces the same question, and most answer it with a table of
marginal distributions. The useful output is not a verdict on one cohort — it is
a procedure, and a picture, that a study team can run on itself.
