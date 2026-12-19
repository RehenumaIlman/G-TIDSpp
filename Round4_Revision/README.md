# G-TIDS++: an audited hybrid Transformer style encoder and temporal GNN for IoMT intrusion detection

This repository accompanies the manuscript *"Auditing a hybrid Transformer style encoder and temporal graph neural network for intrusion detection in Internet of Medical Things environments"* (R. Ilman and M. Chowdhury, Discover Applied Sciences, under revision).

G-TIDS++ fuses two branches:
- a flow encoder (the "Transformer style encoder"), which sees one token per flow;
- a protocol-aware temporal graph neural network (TGNN), which works over 10 s device snapshots.

After a line-by-line implementation audit, the paper reports what each component does and does not contribute. **This repository is released as an auditable research baseline, not as a deployable detector.**

## Main results (test split, random flow-level split)

| Model | Accuracy | Balanced acc. | Macro-F1 | Rare-class recall |
|---|---|---|---|---|
| Random Forest | **0.9909** | **0.7450** | **0.7663** | **0.5435** |
| XGBoost | 0.9857 | 0.7332 | 0.7452 | 0.5314 |
| Bi-LSTM | 0.9741 | 0.6797 | 0.6336 | 0.4658 |
| LSTM | 0.9752 | 0.6716 | 0.6326 | 0.4429 |
| Bi-GRU | 0.9723 | 0.6624 | 0.6304 | 0.4503 |
| CNN | 0.9565 | 0.5224 | 0.4975 | 0.2711 |
| G-TIDS++ (mean ± SD of five executions A–E) | 0.9614 ± 0.0002 | 0.5938 ± 0.0215 | 0.5717 ± 0.0046 | 0.3721 ± 0.0401 |
| Flow-only encoder (ablation) | 0.9605 | 0.6203 | 0.5664 | 0.4227 |

What the audit found:

- **Tree ensembles win.** Random Forest and XGBoost beat G-TIDS++ on every aggregate metric. They also train in a fraction of the time.
- **The graph branch adds nothing measurable.** It changes macro-F1 by −0.0006 to +0.0100 across the five executions, which is indistinguishable from zero. Two simpler controls do better:
  - window statistics of the last snapshot add +0.0259;
  - a static single-snapshot graph encoder adds +0.0200.

  Both gains disappear once the five-snapshot history is added (Section 6.15 is the post-mortem).
- **Self-attention is inert.** With one token per flow, attention reduces to an affine map, and the query and key weights receive no gradient. A parameter-matched MLP is better by 0.0412 macro-F1.
- **Random splits are optimistic.** Under chronological and window-grouped splits, the tree ensembles lose 0.13 to 0.28 macro-F1. G-TIDS++ was not retrained under these splits. Its scores must not be used to judge real-world suitability.
- **Calibration.** Temperature scaling lowers the ECE of G-TIDS++ from 0.0799 to 0.0065. Calibrated tree ensembles remain better calibrated.
- **Synthetic minority samples remain distinguishable from real traffic.** The classifier two-sample test gives an AUC of 0.740 to 0.983.
- **Cost.** End-to-end runtime is 7,258 to 9,233 s on a Kaggle GPU, so G-TIDS++ is an offline batch-analysis tool, not a real-time detector.

## Defect ledger (manuscript Table 7)

The audit found eleven implementation defects. C1–C8 were corrected; C9–C11 are disclosed and kept so that every reported number can be reproduced:

| ID | Defect | Status |
|---|---|---|
| C9 | Per-sample protocol and synthetic weights read from a shuffled copy of the training table; scaler fitted on a random 97.3% of rows | Not corrected in the released pipeline. Retraining the encoder with C9 corrected changed the flow-only macro-F1 by −0.0039 [−0.0129, +0.0056] and that of G-TIDS++ by −0.0001 [−0.0095, +0.0106] (Section 6.16; cells R4-05 and R4-05b of the 18 Dec notebook) |
| C10 | Port cardinality assigned outside the node loop, so only one node per snapshot receives it | Not corrected |
| C11 | Pooling mask computed on GRU outputs, so it excludes no sampled device | Not corrected. The sampler already keeps only devices active in the five-snapshot history |

## Data

The flow records are the **CIC-BCCC-NRC IoMT-2024** version of CICIoMT2024, part of the CIC-BCCC-NRC TabularIoTAttack-2024 collection of the Canadian Institute for Cybersecurity: <https://www.unb.ca/cic/datasets/tabular-iot-attack-2024.html>. This version was extracted with CICFlowMeter and includes timestamps and source and destination addresses, which the graph branch needs. The original CICIoMT2024 dataset is at <https://www.unb.ca/cic/datasets/iomt-dataset-2024.html>. Please cite Sasi et al. (2024), doi:10.1016/j.jiixd.2024.09.001, when using it.

All experiments use a cleaned 15-class file, `CIC_BCCC_IoMT_cleaned.csv`, with 2,548,473 flows.
> **TODO (authors):** describe the cleaning steps here (columns dropped, rows removed, class relabelling), or add the cleaning script as `data/clean_cic_bccc_iomt.py`.

`results/split_indices.npz` holds the row positions of the training, validation and test flows (70/15/15, stratified, seed 42) in the cleaned file.

## Repository layout

```text
Notebooks/
  reviewer-squery(reviewer1&7).ipynb      corrected pipeline (C1–C8 fixed) and revision suite R3-00 to R3-16,
                                          executed as execution D of manuscript Table 8
  reviewer-squery-round4-16Dec.ipynb      round 4, part 1: pipeline, R3-01 and R4-00 to R4-03, executed in a
                                          further run (16 December 2026)
  reviewer-squery-round4-18Dec.ipynb      round 4, part 2: pipeline, R3-01, R4-05, R4-05b and R4-06, executed
                                          in a further run (18 December 2026)
  all-the-baseline-performances.ipynb     tree ensembles and deep baselines under one protocol
  journalmodels (4).ipynb                 pipeline as originally submitted (superseded; produces gtids_production/)
  journalmodels.ipynb, journalmodels-3.ipynb, reviewers-query.ipynb
                                          earlier notebooks, kept for the record
results/
  split_indices.npz                       row positions of the training, validation and test flows
  execution_A/ ... execution_E/           executed notebook and result files of each execution of Table 8
  r4/                                     round-4 outputs (see "Executions" below)
gtids_production/                         figures and summary of the originally submitted run (superseded)
```

The two round-4 notebooks contain only the setup cells, the pipeline, R3-01 and the round-4 cells. The round-3 analyses (R3-02 to R3-16) are in `reviewer-squery(reviewer1&7).ipynb`.

The API key that the original notebooks hard-coded for the explanation layer has been removed from every released notebook and revoked. To run the explanation layer, set `OPENAI_API_KEY` as a Kaggle secret.

## Reproducing

1. Open a notebook on Kaggle with a GPU, and attach the dataset that holds `CIC_BCCC_IoMT_cleaned.csv`.
2. **Full run (about 2 h 10 min):** in `reviewer-squery(reviewer1&7).ipynb` or a round-4 notebook, set `R3_MODE = "RERUN"` in R3-00a and run the pipeline cell. The data split, the flow encoder, the baselines and the retrained encoders of R4-05 reproduce exactly. The TGNN does not, because its GPU scatter operations are not deterministic, so a new run trains a new TGNN. Every number that uses its window posteriors therefore differs from run to run: the fused macro-F1 of G-TIDS++ (0.5657 to 0.5764 in executions A to E), and the fused outputs of R4-02 and R4-05.
3. **Reuse a saved execution (about 1 h, mostly the graph rebuild):**
   - set `R3_MODE = "REUSE"` and `R3_SAVED_DIR` to a saved `gtids_production` folder that contains `revision_ctx/`, `best_transformer_model.pth` and `best_tgnn_model.pth`;
   - run R3-00a, R3-00b, the pipeline cell (which then only defines the classes) and R3-01;
   - then run any R3 or R4 cell.
4. R4-01 recomputes Table 24 exactly, and R4-03 recomputes the graph statistics of Section 6.15. R4-00 identifies the bound execution from its fused macro-F1 (A 0.5764, B 0.5730, C 0.5751, D 0.5681, E 0.5657).

### Printouts that do not match the code

The executed pipeline cell prints `Synthetic weighting: ✓ (down-weighted by 0.4x)` and `Gradient accumulation: ✓ (8 steps)`. The code uses a factor of 0.5, steps the encoder optimiser on every batch, and uses 4 accumulation steps for the TGNN.

R3-08 prints `RULE window statistics: TGNN adds something beyond window statistics`, but that rule only compares the TGNN with the five-snapshot statistics control. The last-snapshot control exceeds the TGNN (manuscript Table 17).

The outputs were kept unchanged as the record of the executions.

Two labels written by the pipeline into `execution_summary.json` are also out of date:
- `"pipeline_version": "G-TIDS++ with ALL bug fixes"` predates the audit. Defects C9–C11 remain (manuscript Table 7).
- `"no_data_leakage": true` refers to label leakage into the features. It does not mean the random flow-level split is free of within-episode optimism (manuscript Sections 6.5 and 6.15).

In `llm_explanations.json`, the `affected_devices` and `graph_evidence` fields are fixed content: every alert lists the same three training devices and the same two phrases. They carry no information about the alert (manuscript Section 6.14).

### Executions

Executions A–E are the five runs of manuscript Table 8. Three further runs of the unchanged pipeline were made while preparing round 4, and none is part of Table 8 (manuscript Section 6.16):

| Run | Fused macro-F1 | Used for |
|---|---|---|
| 16 December 2026 | 0.5682 | R4-00 to R4-03 (C9 weights, prior-shift estimate, graph diagnostics), in `reviewer-squery-round4-16Dec.ipynb` |
| 17 December 2026 | 0.5782 | `results/r4/execution_summary_17Dec.json` |
| 18 December 2026 | 0.5668 | window posteriors for the C9 retraining (R4-05, R4-05b) and R4-06, in `reviewer-squery-round4-18Dec.ipynb` |

The flow encoder is identical in all runs (flow-only macro-F1 0.5664); only the TGNN differs.

#### Where each round-4 number comes from

| Manuscript | Numbers | Source |
|---|---|---|
| Table 24 and Section 6.16 (C9 weights and scaler) | realised/intended factors, within 0.009, 1.29 and 1.71, 0.25 to 0.54 nats, 97.3%, 0.061, 0.50 to 1.01 | R4-00, 16 Dec notebook; `R4_C9_class_weights.csv` |
| Section 6.16, first-order estimate | flow-only −0.0104 [−0.0201, −0.0019] | R4-02, 16 Dec notebook |
| Sections 4.2 and 6.15, Table 23 | 4,709, 1,018 and 1,026 snapshots; 9,425 and 4,688 windows; 418 slots; 1.44 edges per active device; 13.0 and 8.6 devices; 94.4%; 430 s against 120 s; 0.29 | R4-03, 16 Dec notebook; `R4_graph_diagnostics.csv` |
| Section 6.16, Table 7 (C9), future work (v): C9 retraining | flow-only −0.0039 [−0.0129, +0.0056]; G-TIDS++ −0.0001 [−0.0095, +0.0106]; class recall changes (MQTT Malformed −0.053, ...) | R4-05 and R4-05b, 18 Dec notebook; `R4_C9_retrain.csv`, `r4_values.json` |
| Section 6.16 | 1,339 flow and 1,252 fused predictions changed | `encoder_c9_test_probs.npz` and `encoder_fixed_test_probs.npz` (compare the argmax of each array) |
| Section 6.16 | up to 0.05 between the pipeline encoder and the retrained copy (DDoS UDP Flood, 0.0838 against 0.1335) | `recall_fused` in `R4_C9_priorshift_estimate.csv` against `recall_fused_c9` in `R4_C9_retrain.csv` |
| Section 6.16 | fused macro-F1 of the further runs: 0.5668, 0.5682 and 0.5782 | R3-01 of the 18 Dec and 16 Dec notebooks (CHECK 3, mf1); `execution_summary_17Dec.json` |
| Section 6.3 | MQTT Malformed recall 0.69 in a further execution | `recall_fused` of MQTT Malformed in `R4_C9_priorshift_estimate.csv` (0.6944) |

Notes on the 18 December notebook:
- R4-02 and R4-03 were executed in that session, but the saved notebook does not show their outputs, and the output of R4-00 is cut short. The R4-06 printout shows the sentences of R4-02 and R4-03 with the values of that run, and the result files hold their values.
- The values that the manuscript takes from R4-00, R4-02 and R4-03 do not depend on the TGNN and are identical in every run. The 16 December notebook shows their full printouts.
- R4-05 stopped with a NameError after printing its results. R4-05b reads the saved test probabilities and writes the values without retraining.

`results/r4/` holds the files of the 18 December run:
- `r4_values.json` and `r4_values.tex`, the values printed by R4-00 to R4-05;
- `R4_C9_class_weights.csv` (Table 24), `R4_C9_priorshift_estimate.csv` and `R4_graph_diagnostics.csv` (Section 6.15). The class weights and the graph diagnostics are identical in every run;
- the two retrained encoders (`encoder_c9.pth`, `encoder_fixed.pth`) and `R4_C9_retrain.csv` (Section 6.16);
- `encoder_c9_test_probs.npz` (55 MB) and `encoder_fixed_test_probs.npz` (68 MB), the flow-only (`flow`) and fused (`fused`) test probabilities of the two retrained encoders. The flow arrays can be regenerated from the encoders. The fused arrays cannot, because they use the window posteriors of the 18 December TGNN.

`results/split_indices.npz` holds 1,783,931 training, 382,271 validation and 382,271 test row positions, with no row shared between splits.

## Citation

```bibtex
@article{ilman_gtidspp,
  author  = {Ilman, Rehenuma and Chowdhury, Mahfuzulhoq},
  title   = {Auditing a hybrid Transformer style encoder and temporal graph neural network for intrusion detection in Internet of Medical Things environments},
  journal = {Discover Applied Sciences},
  note    = {Under revision},
  year    = {2026}
}
```
```text
G-TIDSpp/
├── Round4_Revision/
│   ├── README.md                               # Maps every round-4 number to its notebook cell or file
│   ├── notebooks/
│   │   ├── reviewer-squery-round4-16Dec.ipynb  # Part 1: pipeline, R3-01, R4-00 to R4-03 (C9 weights, prior-shift estimate, graph diagnostics)
│   │   └── reviewer-squery-round4-18Dec.ipynb  # Part 2: pipeline, R3-01, R4-05/R4-05b (C9 retraining), R4-06 (save)
│   └── results/
│       ├── r4_values.json                      # All round-4 values printed by R4-00 to R4-05 (18 Dec run)
│       ├── r4_values.tex                       # Same values as LaTeX macros
│       ├── R4_C9_class_weights.csv             # Realised vs intended class loss weights (Table 24)
│       ├── R4_C9_retrain.csv                   # Per-class recall change after correcting C9 (Section 6.16)
│       ├── R4_C9_priorshift_estimate.csv       # First-order C9 estimate; fused recall of the 18 Dec run
│       ├── R4_graph_diagnostics.csv            # Per-split snapshot, sampler and history statistics (Section 6.15)
│       ├── encoder_c9.pth                      # Retrained encoder, C9 as executed
│       ├── encoder_fixed.pth                   # Retrained encoder, C9 corrected
│       ├── encoder_c9_test_probs.npz           # Flow and fused test probabilities, C9 as executed (18 Dec)
│       ├── encoder_fixed_test_probs.npz        # Flow and fused test probabilities, C9 corrected (18 Dec)
│       ├── execution_summary_17Dec.json        # Summary of the further run (fused macro-F1 0.5782)
│       └── split_indices.npz                   # Row positions of the train/validation/test flows (70/15/15, seed 42)
```
                                  
