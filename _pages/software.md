---
layout: page
permalink: /software/
title: software
nav: true
nav_order: 4
description: Tools I build for researchers who don't write code.
---

### FlowForm

A free, no-code flowchart maker for study diagrams.

<a href="https://icesnowsun.github.io/flowform/" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">
  Open FlowForm
</a>
<a href="https://icesnowsun.github.io/flowform/?lang=zh" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">
  中文界面
</a>
<a href="https://github.com/icesnowsun/flowform" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">
  Source on GitHub
</a>

**The problem.** Every cohort paper needs a participant flow diagram, and
building one is a surprisingly bad experience. Drawing tools make you place and
align every box by hand, and the result breaks the moment a number changes.
Clinical fellows — the people who most often need these diagrams — are usually
not the people who want to learn a diagramming tool or a plotting library to get
one.

**What it does.** You fill in a form: how many people you screened, how many you
excluded and why, how many ended up in each arm. FlowForm lays the diagram out
automatically and exports it as PNG or SVG. Templates follow the reporting
guidelines people are actually asked for — STROBE for observational cohorts,
CONSORT for randomized trials, PRISMA 2020 for systematic reviews, STARD for
diagnostic accuracy — plus a few built for the studies I work on, like a CKD
cohort by eGFR stage and an occupational exposure cohort.

**Where the data go: nowhere.** Everything runs in the browser. No account, no
upload, no server. That was a design requirement rather than a feature — the
researchers I built this for are working with patient data, and a tool that
needs them to paste cohort counts into someone else's server is a tool they
cannot use.

The interface is available in English and Chinese. It follows the browser's
language by default, can be switched at any time, and
[`?lang=zh`](https://icesnowsun.github.io/flowform/?lang=zh) opens it directly in
Chinese.

**History.** FlowForm is the successor to the Research Flowchart Generator, a
single-file browser app I wrote for the same purpose; it was used to create over
200 diagrams between June and December 2025. FlowForm rebuilds it with
guideline-based templates, SVG export, and the multilingual interface.

Sole developer.
