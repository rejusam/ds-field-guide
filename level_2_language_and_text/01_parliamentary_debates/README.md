# NZ Parliamentary Debates (Hansard)

---

## Research Question

What topics dominate NZ parliamentary debate, and how has the vocabulary shifted across recent parliamentary terms?

New Zealand is unicameral — there is no upper house — which means the Hansard record of the House of Representatives is the complete official transcript of all legislative debate. Each entry is attributed to a Member of Parliament, has a date and a subject heading, and is written in a formal register that includes procedural phrases unique to parliamentary discourse. This structure makes Hansard both a rich corpus for topic modelling and a case study in domain-specific text cleaning: procedural language (Madam Speaker, the Ayes have it) must be stripped before the substantive vocabulary becomes visible.

---

## Data Sources

### Primary: NZ Parliament Hansard
- URL: https://www.parliament.nz/en/pb/hansard-debates/rhr/
- The official Hansard is available as HTML pages and as bulk downloads
- Community-processed versions with metadata (MP name, party, date, subject) are available at:
  - https://github.com/davel/nz-hansard (plain-text format, CC licence)
  - https://openparliament.nz (structured JSON API)
- Format: plain text or JSON, depending on source; one file or record per debate item or per speech
- Licence: Parliamentary copyright; reproduction for research and educational purposes is permitted

### Alternative
- The New Zealand Parliament also provides XML-formatted transcripts via its bulk download service
- Each XML file covers one sitting day and contains speaker metadata, subject headings, and speech text

---

## Skills Covered

- Text cleaning pipeline: lowercase normalisation, number removal, punctuation stripping, stopword filtering
- Adding domain-specific stopwords for parliamentary English
- Tokenisation and lemmatisation with NLTK
- Vocabulary statistics: vocabulary size, term frequency distribution, hapax legomena
- TF-IDF vectorisation: understanding inverse document frequency weighting
- Latent Dirichlet Allocation (LDA): generative model for topic discovery
- Interpreting topic-word distributions
- Assigning dominant topics to individual speeches
- Visualising topic prevalence over time with metadata
- Choosing the number of topics using perplexity and coherence metrics

---

## NZ Context

NZ parliamentary terms run for three years, with elections typically held in September or October. The 52nd Parliament (2020–2023) was notable for the COVID-19 pandemic response, the Three Waters reform debate, and He Puapua consultations. The 53rd Parliament (2023–present) has focused on Treaty Principles legislation, resource management reform, and cost-of-living policy. Topic modelling across these periods can reveal whether vocabulary — not just stated policy — shifts with government composition.

Parliamentary language has specific characteristics that matter for NLP:
- Members address the House through the Speaker rather than each other directly ("Does the Minister agree that...")
- Procedural interjections are recorded verbatim ("Hear, hear", "Order")
- Te reo Māori terms are increasingly present, particularly in opening karakia and closing remarks
- Party affiliation is always available as metadata, enabling comparison across political positions

---

## Prerequisites

- Level 1 completed
- Level 2 README read
- Python environment with packages in `../../requirements.txt`
- NLTK data packages downloaded: run `nltk.download('stopwords')`, `nltk.download('wordnet')`, `nltk.download('omw-1.4')`

---

## File Structure

```
01_parliamentary_debates/
├── README.md              (this file)
├── notebook.ipynb         (main project notebook)
└── data/                  (create this directory; add downloaded Hansard files here)
    └── hansard/           (one .txt or .json file per sitting day or per speech)
```

---

## Estimated Time

4–6 hours, depending on the size of the corpus loaded and whether the optional pyLDAvis cell is run.

---

## References

- Blei, D.M., Ng, A.Y., & Jordan, M.I. (2003). Latent Dirichlet Allocation. *Journal of Machine Learning Research*, 3, 993–1022.
- Röder, M., Both, A., & Hinneburg, A. (2015). Exploring the Space of Topic Coherence Measures. *WSDM 2015*.
- New Zealand Parliament. (2024). Hansard (Debates). https://www.parliament.nz/en/pb/hansard-debates/rhr/
- Raval, N., & Chakrabarti, D. (2017). Document coherence and topic modelling. *ACL*.
