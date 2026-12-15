---
title: What Survives the Message Limit? Critical-Fact Preservation in Swahili and
  Luganda SMS
abstract: 'SMS length checks reject an overlong message but cannot detect a short
  wrong one: a dose without its interval fits and is sent. We study critical-fact
  preservation in 1,154 languagespecific inputs: 60 author-constructed health and
  agricultural advisories in English, Swahili and Luganda, and 974 real weather alerts
  in Swahili, English and French. We score twelve LLMs with lexical-anchor checks.
  On the alerts, strong models drop extracted place names under budget pressure in
  all three languages; in Luganda a provisional audit finds wrongword substitutions
  the checks miss. We propose select-then-assemble: LLMs supply candidate wordings
  offline, verification filters them, and an exact dynamic program selects one eligible
  wording per critical unit under GSM-7/UCS-2 costs or declares that none fits (a
  coverage-first greedy nearly matches it). A lexical hybrid checks free-form drafts
  and falls back to assembly, cutting GPT-5.5’s checker-detected silent failures by
  20 points at a 120-septet Luganda budget; content-aware retry, the strongest free-form
  baseline, removes most but not all. We separate budget compliance, checked anchor
  presence and semantic fidelity. In a 2$\times$2 ablation, an LLM semantic filter
  drives the rise in panel-judged Luganda fidelity (66–88% to 86–96% of sent messages)
  and pooled wordings mainly restore the delivery it removes; it stays below a strong
  free-form model, accepted messages contain errors, and the judges are not independent
  of the generators and gate. Independent native-language evaluation is the next step.'
openreview: LBLU8XbWXm
section: Contributed Papers
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: aluguvelly26a
month: 0
tex_title: What Survives the Message Limit? Critical-Fact Preservation in Swahili
  and Luganda {SMS}
firstpage: 162
lastpage: 202
page: 162-202
order: 162
cycles: false
bibtex_author: Aluguvelly, Avinash Goutham
author:
- given: Avinash Goutham
  family: Aluguvelly
date: 2026-12-15
address:
container-title: Proceedings of the AI for African Languages Conference 2026
volume: '362'
genre: inproceedings
issued:
  date-parts:
  - 2026
  - 12
  - 15
pdf: https://raw.githubusercontent.com/mlresearch/v362/main/assets/aluguvelly26a/aluguvelly26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
