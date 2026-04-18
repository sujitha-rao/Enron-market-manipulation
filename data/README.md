# Data

The Enron email dataset is **not included** in this repository due to its size (~1.7GB).

## Download Instructions

1. Go to [Kaggle: Enron Email Dataset](https://www.kaggle.com/datasets/wcukierski/enron-email-dataset)
2. Download `emails.csv`
3. Place it in this `data/` directory:

```
data/
└── emails.csv   ← place here
```

## Dataset Details

| Field | Value |
|---|---|
| Source | FERC public release, Docket No. PA02-2-000 |
| Kaggle distribution | Cohen (2015), Carnegie Mellon University |
| Total raw emails | 843,222 |
| After deduplication | 255,001 unique emails |
| Crisis-period window (2000–2001) | 203,278 emails |
| File format | CSV with `file` and `message` columns |

## Pipeline Checkpoints

Intermediate `.pkl` checkpoint files are saved by the pipeline between stages, allowing any individual stage to be re-run without reprocessing the full corpus. These are gitignored due to size but will be created in this directory when you run the notebook.
