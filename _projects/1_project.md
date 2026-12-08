---
layout: page
title: Prediction models and causal designs in EHR data
description: Target trial emulation and difference-in-differences studies built in Epic Cosmos.
importance: 1
category: work
related_publications: false
---

Electronic health records are not a study. They are the residue of care — who
came in, how often they were tested, what someone chose to write down. A
prediction model fitted to that residue learns the care pattern as much as the
disease, and the gap between those two things is where most of my current work
sits.

## Target trial emulation: herpes zoster vaccination

Patients with end-stage kidney disease and kidney transplant recipients are
immunosuppressed and at elevated risk of herpes zoster, but they are also
systematically underrepresented in vaccine trials. A randomized trial in this
population would be slow and, in parts, ethically fraught.

Target trial emulation asks what trial you *would* have run, then builds that
design explicitly out of observational data — eligibility, treatment assignment,
time zero, follow-up, outcome — rather than regressing an outcome on an exposure
and hoping. The discipline of writing the protocol first is what rules out the
immortal time and prevalent-user biases that quietly sink naïve EHR analyses.

I am the primary biostatistician on this study: I construct the cohorts in SQL
against Epic Cosmos and write the analysis code.

## Difference-in-differences: sugar-sweetened beverage taxes

Several U.S. jurisdictions introduced soda taxes; neighboring ones did not.
That is the shape of a natural experiment, and the question is whether the tax
moved rates of kidney stones, chronic kidney disease, and diabetes.

Difference-in-differences compares the change in taxed areas against the change
in untaxed ones, so anything trending the same way in both — a secular shift in
diagnosis, a coding change — cancels out. What it cannot absorb is a difference
in *trend* that predates the policy, which is why the parallel-trends check is
the analysis rather than a footnote to it.

Presented at the Western Section of the American Urological Association 2026
annual meeting; manuscript in preparation. I am the sole biostatistician on the
accompanying pilot grant.

## Why this line of work

Both studies are built on the same data substrate, and both are exercises in
asking what a design can and cannot recover from records collected for a
different purpose. That is the question I want to keep working on: how testing
frequency, patient selection, and what gets captured shape what a model learns —
and whether it survives contact with a population it was not fitted on.
