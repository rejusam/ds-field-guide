# Te Reo Māori — Language Patterns

---

## Research Question

What distinguishes te reo Māori text statistically from English, and how prevalent is code-switching in NZ public documents?

---

## Data Sources

**Primary: Te Hiku Media corpus**
- URL: https://github.com/TeHikuMedia/corpora
- Licence: Kaitiakitanga Licence (educational use; read the terms before using)
- Contents: Transcribed speech, written te reo Māori text in multiple genres

**Secondary: Wikipedia te reo Māori**
- URL: https://dumps.wikimedia.org/miwiki/latest/miwiki-latest-pages-articles.xml.bz2
- Freely usable under Creative Commons; good source of written te reo across many topics

**Tertiary: NZ Government bilingual documents**
- Many NZ government agency websites publish bilingual content
- Te Ara (The Encyclopedia of New Zealand): https://www.teara.govt.nz/en — has te reo and English versions

---

## Skills Covered

- Character n-gram frequency analysis (reveals language-specific phonological patterns)
- Type-token ratio as a vocabulary richness metric
- Zipf's law: verifying it holds for te reo Māori
- Language detection at sentence level (langdetect library)
- Code-switching frequency: quantifying how often documents mix languages
- Chi-squared test: are character n-gram distributions statistically different between languages?
- PCA of document vectors to visualise language separation

---

## NZ Context

Te reo Māori is one of New Zealand's three official languages (alongside English and NZ Sign Language), formalised under the Maori Language Act 1987. The 2023 Census recorded approximately 185,000 people who spoke te reo Māori well or very well. Government agencies have obligations under Te Tiriti o Waitangi to promote te reo, which is reflected in increasing use of te reo in official communications.

Linguistically, te reo Māori is notable for:
- A small phoneme inventory (5 vowels, 10 consonants, 2 digraphs: ng, wh)
- No consonant clusters — syllables always end in a vowel
- The macron (tohutō) over long vowels: ā, ē, ī, ō, ū — critical for meaning
- Subject-Verb-Object order, but Verb-Subject-Object in many constructions

---

## A Note on Ethical Data Use

Te reo Māori data carries cultural obligations beyond standard open data licensing. The Te Hiku Media Kaitiakitanga Licence reflects the principle that language data collected from a community should benefit that community. Review the licence terms and give appropriate attribution. Do not use this data for commercial purposes without explicit permission.
