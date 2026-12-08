---
layout: about
title: about
permalink: /
subtitle: Biostatistician II, Division of Nephrology · <a href='https://med.stanford.edu'>Stanford School of Medicine</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>Division of Nephrology</p>
    <p>Stanford School of Medicine</p>
    <p>Stanford, CA 94305</p>

selected_papers: true # papers with selected={true} in papers.bib
social: true # icons from _data/socials.yml

announcements:
  enabled: true
  scrollable: true
  limit: 6

latest_posts:
  enabled: false # no blog
  scrollable: true
  limit: 3
---

I am a biostatistician in the Division of Nephrology at Stanford School of
Medicine. I work on developing, evaluating, and improving **clinical prediction
models** built from electronic health records and cohort data — and on the
question underneath that work: how testing frequency, patient selection, and
what the data happen to capture shape what a model learns, and how reliably it
performs once it meets a different population.

That question keeps showing up in concrete forms. Fitting ordinary
individual-level slopes, linear mixed-effects models, and latent class mixed
models to the same kidney-function data moves the share of patients labeled
rapid decliners from 2.8% to 31.0% among women, and from 0.9% to 20.8% among
men — the data never changed, only the model and whether it was fitted
sex-stratified. A generalizability score computed on a national cohort's
aggregate demographics can look reassuring while the subgroup it was supposed to
reach is missing. A water sample below the detection limit is not a zero, and
treating it as one quietly biases an exposure estimate.

Most of this has played out in kidney disease: chronic kidney disease of unknown
etiology in Sri Lankan agricultural communities, kidney care access in the U.S.,
environmental exposure assessment, and RADx-UP, the NIH COVID-19 testing
initiative in underserved communities. More recently I have been building
cohorts in Epic Cosmos and applying causal-inference designs — target trial
emulation, difference-in-differences — to questions about vaccination and health
policy.

Alongside the analysis I build tools. [FlowForm]({{ '/software/' | relative_url }})
is a free, no-code flowchart maker for researchers without programming
experience, with templates for STROBE, CONSORT, PRISMA 2020, and STARD; it runs
entirely in the browser so no study data leave the user's machine. I mentor
medical students each summer through Stanford's REACH-HBMC program and chair the
communications subcommittee of the
[Quantitative Staff Network](https://www.quantitativestaffnetwork.org/).

I trained in biostatistics and epidemiology at Georgetown and in financial
mathematics at Hong Kong Baptist University, and worked at the University of
Mississippi Medical Center before coming to Stanford.

I am glad to hear from people working on related problems — the best way to
reach me is [email](mailto:xueyu@stanford.edu). My publications are
[here]({{ '/publications/' | relative_url }}) and my CV is
[here]({{ '/cv/' | relative_url }}).
