# Detecting California Energy Market Manipulation in the Enron Email Corpus

**INTA 6450 DAS — Team Project**  
Bryan Ding · Dhairya Thakkar · Khushi Patel · Sujitha Suresh Rao

---

## Overview

This project applies a **15-stage data analytics pipeline** to detect evidence of California electricity market manipulation within the 843,222-email Enron corpus released by the Federal Energy Regulatory Commission (FERC).

In the summer of 2000, California's electricity prices rose to more than twenty times their historical average. Behind that crisis, internal Enron documents revealed a set of deliberately engineered trading strategies — **Ricochet**, **Death Star**, and **Fat Boy** — designed to evade federally mandated price caps and extract hundreds of millions of dollars from California ratepayers.

### Key Results

| Metric | Result |
|---|---|
| Emails analyzed | 843,222 |
| Final candidate emails | 6 |
| Corpus reduction | 99.9999% |
| Lift over random baseline | **206×** |
| Ground truth validation (HIGH) | 6 / 6 (100%) |
| Perfect validation score (1.00) | 4 / 6 |
| Strongest finding | John Forney's Nov 6, 2000 Ricochet instructions |

---

## Repository Structure

```
├── notebooks/
│   └── Enron_California_Market_Manipulation_Pipeline.ipynb   # Full 15-stage pipeline
├── docs/
│   └── Enron_Paper.pdf                                        # Project paper
├── data/
│   └── README.md                                              # Data download instructions
├── outputs/
│   └── README.md                                              # Pipeline output descriptions
├── requirements.txt
├── .gitignore
└── README.md
```

---

## The 15-Stage Pipeline

| Stages | Description | Output |
|---|---|---|
| 1–2 | Data loading, deduplication, POI mapping, keyword flagging | 203,278 emails |
| 3–5 | Network construction, centrality metrics, subgraph extraction | 8,018 emails |
| 5b | Email thread reconstruction | 6,327 threads |
| 6–6b | Temporal scoring with EIA anchors, velocity/burst detection | 8,018 emails scored |
| 7–7c | Keyword/entity scoring, role-weighted entity score, noise removal | 8,018 emails scored |
| 8–8c | Composite suspicion scoring, role-gated centrality, hard floor rules | 56 candidates |
| 9 | TF-IDF vectorization, near-duplicate removal | 51 candidates |
| 10–10b | BERTopic topic modeling | 51 candidates scored |
| 11 | Sentiment analysis, deception detection, phone avoidance signal | 51 candidates scored |
| 12–12b | Named entity recognition, Ricochet geography bonus | 51 candidates scored |
| 13–13b | False positive classifier, manual review | **6 emails** |
| 14 | Ground truth validation against FERC/DOJ records | 6/6 validated |
| 15 | EIA market context analysis | Market context report |

---

## Documented Manipulation Strategies

- **Ricochet (Megawatt Laundering):** Exported power to Pacific Northwest control areas exempt from California's price caps, then re-imported at uncapped prices — exploiting a 116.5% California-Oregon retail price differential.
- **Death Star:** Submitted fictitious transmission congestion schedules to collect CAISO payments for grid relief that never occurred.
- **Fat Boy:** Overscheduled energy loads in the day-ahead market to collect CAISO imbalance payments for load reductions that were never real.

---

## Six Final Candidate Emails

| # | Sender | Date | Evidence | Score |
|---|---|---|---|---|
| 1 | John Forney (indicted) | Nov 6, 2000 | **STRONG** — Explicit Ricochet instructions | 0.5502 |
| 2 | Holden Salisbury | Feb 20, 2001 | MODERATE — BPA Malin routing account numbers | 0.5299 |
| 3 | Tim Belden (convicted) | Aug 17, 2000 | MODERATE — FERC investigation steering | 0.4268 |
| 4 | James Steffes | Jul 9, 2001 | MODERATE — FERC settlement liability assessment | 0.3464 |
| 5 | James Steffes | Jul 11, 2000 | WEAK-MODERATE — Cal ISO price cap monitoring | 0.2421 |
| 6 | James Steffes | Mar 12, 2001 | WEAK-MODERATE — FERC order and refund risk | 0.3353 |

---

## Getting Started

### 1. Get the Data

Download the Enron email dataset from Kaggle:  
[https://www.kaggle.com/datasets/wcukierski/enron-email-dataset](https://www.kaggle.com/datasets/wcukierski/enron-email-dataset)

Place `emails.csv` in the `data/` directory.

### 2. Run in Google Colab (Recommended)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/13hsJ_MgU3O0UE_y4WDapkBXrEv7mA61k?usp=sharing)

### 3. Run Locally

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/enron-market-manipulation.git
cd enron-market-manipulation

# Install dependencies
pip install -r requirements.txt

# Download spaCy model
python -m spacy download en_core_web_sm

# Launch Jupyter
jupyter notebook notebooks/Enron_California_Market_Manipulation_Pipeline.ipynb
```

---

## Requirements

See `requirements.txt` for the full list. Key libraries:

- `pandas`, `numpy` — data processing
- `networkx` — social network analysis
- `nltk`, `spacy` — NLP and named entity recognition
- `scikit-learn` — TF-IDF, logistic regression classifier
- `bertopic` — topic modeling
- `vaderSentiment` — sentiment analysis

---

## References

- FERC Final Report on Price Manipulation in Western Markets, Docket No. PA02-2-000 (2003)
- Comnes, A. "Amusingly Named Strategies." Internal Enron memorandum (2000)
- U.S. DOJ, *United States v. John Forney* (2002); *United States v. Timothy Belden* (2004)
- EIA State Electricity Profiles 2001, DOE/EIA-0629(2001)
- Cohen, W. Enron Email Dataset, Carnegie Mellon University (2015)
- Keila & Skillicorn, "Structure in the Enron Email Dataset," *Computational & Mathematical Organization Theory* (2005)

---

## Citation

```bibtex
@misc{enron-pipeline-2026,
  author    = {Ding, Bryan and Thakkar, Dhairya and Patel, Khushi and Suresh Rao, Sujitha},
  title     = {Detecting California Energy Market Manipulation in the Enron Email Corpus},
  year      = {2026},
  note      = {INTA 6450 DAS Team Project},
  url       = {https://colab.research.google.com/drive/13hsJ_MgU3O0UE_y4WDapkBXrEv7mA61k}
}
```
