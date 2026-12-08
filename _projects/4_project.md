---
layout: page
title: CKDu in Sri Lanka — prevalence and exposures
description: National survey estimates, a case-control study in women, and pesticide measurements below the detection limit.
importance: 4
category: work
related_publications: true
---

Three strands of the same programme: how common CKDu actually is at national
scale, who in the endemic regions is getting it, and what in the environment
might explain it.

## National prevalence

The Sri Lanka Health and Ageing Study is a nationally representative sample of
6,516 people — the first basis for estimating CKD and possible CKDu prevalence
across the country rather than within known hotspots.

I managed and analyzed the survey data, which meant working with the design
rather than around it: complex survey methods for the sampling weights and
clustering, multiple imputation for missing laboratory values, and age
standardization to the WHO standard population so regions with different age
structures could be compared at all. The analysis examines geographic
differences in prevalence, including the contrast between endemic and
non-endemic regions.

Second author on a manuscript under revision at *The Lancet Global Health*.

## Who is affected: a case-control study in women

CKDu is usually described as a disease of middle-aged male agricultural workers.
Women in the same communities are less studied, and the exposures they
experience — water sources, agricultural tasks — are not identical.

This study integrated survey data from two prospective cohorts: cases drawn from
the Kidney Progression Project and age-matched controls from SPARK (Surveillance
of Persons at Risk for Kidney Disease). I evaluated associations between
agricultural and water-related exposures and CKDu
{% cite contreras2026water %}.

## Exposure measurement: what to do with a non-detect

Working with a chemistry research team, I analyzed 309 water samples for
pesticide concentrations across geography and season.

The methodological problem here is that a large share of measurements fall
**below the analytical detection limit**. A non-detect is not a zero and it is
not missing — it is a known upper bound. Substituting zero, or half the
detection limit, biases both the mean and its variance, and the direction of the
bias depends on how many non-detects you have.

The fix is to recognize left-censored data as the mirror image of
right-censored survival data and borrow the machinery: Kaplan–Meier estimation
for the concentration distribution, Peto–Prentice tests for group comparisons.
It is the same reasoning used for time-to-event data, applied to a reversed
axis.

## The thread

Each strand is a different measurement problem — sampling design, control
selection, detection limits — dressed as a substantive question about kidney
disease. The substantive answers depend on getting those right first.
