# Privacy-Preserving NLP

M2 Computational Linguistics — Université Paris Cité (2026–2027)

## Project 08 — Attribute inference from blog posts, and a defence by representation scrubbing (Blog Authorship Corpus)

*Privacy-Preserving NLP · Université Paris Cité · project in pairs 

**Links to the course.** Session 1 (inference risk, WP29); Session 2 (quasi-identifiers in text); Session 3 (attribute inference, Staab et al. 2024).

**Compute.** CPU (≈2 GB RAM for the CSV).

**Notebook.** `P08-blog-attribute-inference.ipynb` (baseline + tasks + report questions).

## Context

The WP29 opinion lists *inference* as one of the three risks of a data release. Text is a strong carrier of such inferences: gender, age, region or occupation can be guessed from word choice even when none is stated. Staab et al. (2024) showed that LLMs do this at scale; even a linear classifier is already a capable attacker. On the defence side, *Iterative Null-space Projection* (INLP; Ravfogel et al., 2020) removes the linear information about an attribute from a representation.

## Research question

How much do posts reveal about their authors' gender and age, how does this grow with the amount of text, and can the attribute be removed while keeping the topic?

## Dataset

**Blog Authorship Corpus** (Schler, Koppel, Argamon & Pennebaker, 2006): 681,288 posts from 19,320 bloggers (2004), with self-reported gender, age, industry and astrological sign. Kaggle CSV version (`blogtext.csv`: `id, gender, age, topic, sign, date, text`): <https://www.kaggle.com/datasets/rtatman/blog-authorship-corpus>. Licence: non-commercial research use only.

Put the files under `data/` next to the notebook, or set the environment variable `PRIVNLP_DATA` to your data folder. If the files are missing, the notebook runs on a small synthetic stand-in with the same schema (`SMOKE_TEST = True`), which only shows that the code runs. All reported results must come from the real data.

## What the baseline does

A random sample of bloggers, split *by author*. TF-IDF + logistic regression attackers for gender and age group: accuracy per post and per author (log-probabilities pooled over the author's posts), accuracy as a function of the number of posts known, and the most predictive features.

## Your tasks

- **Core:** stronger attackers and the `topic` attribute.
- **Core:** a text-level defence (removing predictive words), evaluated with an adaptive attacker.
- **Core:** INLP on SVD representations, evaluated against fresh linear and non-linear attackers, with topic accuracy as utility.
- **Improvement:** fairness of exposure across groups.
- **Improvement:** an LLM attacker on a sample (see project 9).
- **Stretch:** adversarial training with gradient reversal.

Core tasks are required. Then choose at least one improvement task. The notebook gives a skeleton cell for each task and more detail on what is expected.

## Questions to answer in the report

1. These bloggers never wrote their gender or age explicitly in most posts. Is the inferred attribute personal data? Is it a special category (GDPR Art. 9) when the inferred attribute is, e.g., health or religion?
2. Why does inference accuracy grow with the number of posts? Connect to composition in differential privacy.
3. Why does a defence that fools a linear attacker not necessarily fool a non-linear one? Show it with your INLP results.
4. What is the cost of your defences in utility? Would you deploy any of them on a blogging platform? What would you tell users?

## Suggested 10-hour plan

| Hours | Step |
|---|---|
| 1 | Download the data, run the baseline end to end on the real data, read the two main references |
| 4 | Core tasks (all of them) |
| 3 | One or two improvement tasks (stretch tasks only if time allows) |
| 2 | Report, figures, clean notebook, slides |

## Deliverables

1. The notebook executed on the real data, with your code for the tasks.
2. A report of at most 4 pages (PDF): problem, method, results (tables and figures), answers to the questions, limits, and who did what.
3. A 10-minute presentation (5–6 slides).

**Grading:** experimental correctness and rigour 40 %, analysis and privacy reasoning 40 %, clarity of report and code 20 %.

## Pitfalls and data ethics

These are real people's posts: never try to identify bloggers, and do not quote long passages in the report. The corpus has only three age bands (13–17, 23–27, 33–48): report it, and be careful with conclusions about age.

## References

- J. Schler, M. Koppel, S. Argamon, J. Pennebaker (2006). Effects of age and gender on blogging. *AAAI Spring Symposium on Computational Approaches to Analyzing Weblogs*.
- S. Ravfogel, Y. Elazar, H. Gonen, M. Twiton, Y. Goldberg (2020). Null it out: guarding protected attributes by iterative nullspace projection. *ACL*.
- R. Staab, M. Vero, M. Balunović, M. Vechev (2024). Beyond memorization: violating privacy via inference with large language models. *ICLR*.
- Y. Elazar, Y. Goldberg (2018). Adversarial removal of demographic attributes from text data. *EMNLP*.
