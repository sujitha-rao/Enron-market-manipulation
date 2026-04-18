# Outputs

This directory holds pipeline outputs generated when you run the notebook. All files here are gitignored.

## Generated Files

| File | Stage | Description |
|---|---|---|
| `stage2_deduplicated.pkl` | Stage 2 | 255,001 deduplicated emails |
| `stage2_crisis_period.pkl` | Stage 2 | 203,278 crisis-window emails (Jan 2000 – Dec 2001) |
| `stage5_subnetwork.pkl` | Stage 5 | 8,018-email POI subnetwork |
| `stage5b_threads.pkl` | Stage 5b | 6,327 reconstructed email threads |
| `stage8_scored.pkl` | Stage 8 | 56 candidate emails with composite suspicion scores |
| `stage9_tfidf.pkl` | Stage 9 | 51 candidates after near-duplicate removal |
| `stage12_ner.pkl` | Stage 12 | 51 candidates after full NLP scoring |
| `final_6_candidates.csv` | Stage 13b | Six final candidate emails with all scores |
| `eia_market_context.txt` | Stage 15 | EIA market corroboration report |

## Final Candidates Summary

The six final candidate emails are saved to `final_6_candidates.csv` with columns:

- `sender`, `recipients`, `date`, `subject`, `body`
- `composite_score`, `entity_score`, `role_score`, `centrality_score`
- `temporal_score`, `thread_score`, `burst_signal`, `ner_score`
- `validation_score`, `evidence_quality`
