# Level 2 — Language and Text

Text is the most abundant data type in NZ public administration, science, and civic life. Parliamentary Hansard records every word spoken in the House. Clinical notes, patient feedback forms, and public health reports accumulate faster than they can be read. Scientific literature grows at a rate that makes manual review impossible. Government agencies publish bilingual documents under obligations derived from Te Tiriti o Waitangi. All of this material is structured — it follows grammatical rules, topic conventions, and genre norms — but it arrives as raw strings rather than tidy tabular data. NLP provides the tools to impose enough structure on text to make it computationally tractable.

This level moves from classical bag-of-words methods (count vectors, TF-IDF, LDA) through clustering and classification pipelines to transformer-based representations. The progression is deliberate: bag-of-words methods are interpretable and computationally cheap, and understanding why they fail on certain tasks is the clearest motivation for moving to more powerful representations. By the end of this level you will be able to vectorise a corpus, fit a topic model, evaluate a sentiment classifier, and reason about when a pre-trained language model adds genuine value and when it is unnecessary overhead.

---

## Projects

| # | Project | Research question | Data source | Key methods |
|---|---------|-------------------|-------------|-------------|
| 01 | [NZ Parliamentary Debates](01_parliamentary_debates/) | What topics dominate NZ parliamentary debate, and how has the vocabulary shifted over recent terms? | NZ Parliament Hansard — parliament.nz / openparliament.nz | Text cleaning · TF-IDF · LDA topic modelling · topic-over-time visualisation |
| 02 | [Epidemiology Abstracts](02_epidemiology_abstracts/) | Can unsupervised clustering of scientific abstracts reveal subdiscipline structure in infectious disease literature? | PubMed via NCBI E-utilities API | API collection · abstract preprocessing · TF-IDF + cosine similarity · k-means · silhouette score · dendrogram |
| 03 | [NZ Health Sentiment](03_health_sentiment/) | Do patient sentiments in health service reviews vary systematically by service type or region? | HuggingFace `datasets` library | VADER lexicon · TF-IDF + Logistic Regression · DistilBERT pipeline · precision/recall tradeoffs |
| 04 | [Te Reo Māori — Language Patterns](04_te_reo_text/) | What distinguishes te reo Māori text statistically, and how prevalent is code-switching in NZ public documents? | Te Hiku Media corpora · NZ government documents | Character n-grams · language detection · code-switching · type-token ratio · chi-squared test |

---

## Prerequisites

- Level 1 completed: you should be comfortable loading data into pandas, applying functions across columns, and fitting a basic sklearn model
- Comfort with loops and list comprehensions: text processing is iterative, and most cleaning pipelines are written as functions applied to lists of strings
- Familiarity with dictionaries: word counts, vocabulary mappings, and topic-word distributions are all dictionary-like structures
- No prior NLP knowledge is assumed; each notebook introduces the necessary concepts before applying them
