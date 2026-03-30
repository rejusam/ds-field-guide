# NZ Health Sentiment Analysis

---

## Research Question

How accurately can rule-based, classical ML, and transformer-based approaches classify sentiment in health-related text, and what are the practical tradeoffs between them?

---

## Data Source

**Option A — HuggingFace `datasets`**
```python
from datasets import load_dataset
ds = load_dataset('medical_questions_pairs')       # medical Q&A pairs
# or
ds = load_dataset('pubmed_qa', 'pqa_labeled')     # biomedical abstracts + yes/no/maybe labels
```

**Option B — NZ Health Quality & Safety Commission**
Patient experience survey results are published at: https://www.hqsc.govt.nz/resources/
Some open-access survey data includes free-text responses with satisfaction categories.

**Option C — Health Reviews (scraped)**
Pharmacy or GP review text from public NZ health directories. Note ethical obligations before scraping: respect robots.txt, do not collect personal identifiers.

---

## Skills Covered

- VADER: rule-based lexicon sentiment scoring (no training required)
- sklearn `TfidfVectorizer` + `LogisticRegression` pipeline
- Precision, recall, F1 per class; macro vs weighted averaging
- Precision-recall tradeoff: varying the classification threshold
- Introduction to transformer inference: HuggingFace `pipeline('sentiment-analysis')`
- Benchmark comparison: all three methods on the same test set
- Bias awareness: pre-trained sentiment models trained on English social media may perform poorly on clinical text or NZ English

---

## NZ Context

The NZ health system (Te Whatu Ora / Health New Zealand) conducts the Health and Disability Commissioner survey and numerous patient experience surveys. Automated sentiment classification could scale qualitative feedback analysis across thousands of DHB (district health board) responses. However, any deployed model would need evaluation against the specific linguistic patterns of NZ patients, including te reo Māori expressions and NZ colloquialisms.
