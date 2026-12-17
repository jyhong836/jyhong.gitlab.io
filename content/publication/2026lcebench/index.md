---
title: "Revisiting LLMs as Context Engineers"

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
- Junrui Zhang
- Zeyu Xu
- Runchuan Zhu
- Jie Peng
- Long Zhang
- Zixin Ding
- Jiaxin Lin
- Kai Wang
- Jianmin Ji
- admin

date: "2026-11-23T00:00:00Z"
doi: ""

# Schedule page publish date (NOT publication's date).
publishDate: "2026-11-23T00:00:00Z"

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["1"]

# Publication name and optional abbreviated publication name.
publication: "In *The Fifteenth International Conference on Learning Representations*"
publication_short: ICLR

abstract: "As large language models (LLMs) are used in more and more new tasks, context engineering becomes a fundamental method to efficiently steer LLMs by constructing instruction prompts or metadata without intensive training. A growing number of LLM context engineering (LCE) approaches automate the task by casting the LLM itself as the engineer that draws generalizable instructions or experiences from offline trials as context. Although these methods resemble how humans learn from experiences, it remains unclear **when and how** LLMs can engineer effective context from data. To answer the question, we first establish a benchmark composed of datasets with different reasoning patterns. We compared different LCE methods with different LLM families in 8B size, showing that there is no single winner for all tasks, even compared with simple baselines like chain-of-thought. Even when scaling model capabilities via more parameters or generation iterations, LCEs do not consistently boost existing performance. Across all datasets and models, the performance gains of LCEs are negatively correlated ($r=-0.5, p\\le 0.05$) with the diversity of the failure modes of reasoning trajectories. Investigating how LCEs work, we find that (1) the improvement in instruction adherence can explain some success of LCEs; (2) one major bottleneck is whether LLMs can extract effective experiences out of natively diverse failures. Through this study, we uncover the limited capabilities of LCEs in abstracting principled contexts from diverse failure modes and understand how LCEs work, providing guidelines for future work."

# Summary. An optional shortened abstract.
summary: ""

tags: ["LLM", "Reasoning"]

# Display this page in the Featured widget?
featured: false

url_pdf: 'https://arxiv.org/abs/2611.30494'
url_code: 'https://github.com/costa-nus/LCEBench'
url_dataset: ''
url_poster: ''
url_project: 'https://costa-nus.github.io/LCEBench/'
url_slides: ''
url_source: ''
url_video: ''

projects: []

slides: ""

math: true
---
