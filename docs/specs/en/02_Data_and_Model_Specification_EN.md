---
title: "Algorithmic Evidence Lab demo — Data and model specification"
subtitle: "Version 1 · 5 December 2026 · UACS"
---

# Algorithmic Evidence Lab demo — Data and model specification

**Version 1 · 5 December 2026 · Client: UACS**

This document defines the synthetic population, the RISC-B scoring model, the files the web page reads and the statistical patterns the data must show. Section 2 together with the materials table in the *Functional specification* (section 3.3) is the list of model inputs and orderable materials that UACS hands over under clause 2.2.2 of the contract.

All data are synthetic. No real person, system, vendor or country is reproduced (clause 2.4.2).

## 1. Design idea in brief

RISC-B is a logistic-regression **scorecard**. Each input value adds a whole number of points, the points are summed, and the sum is turned into a risk score between 0 and 1.

The story the data must tell:

- Fraud ("irregularity") is rare, about 5–6 % of recipients. In the synthetic world it depends on employment pattern, income and prior findings. It does **not** depend on nationality, sex or district.
- The vendor trained RISC-B on the **outcomes of past investigations**, not on a random sample. Those investigations concentrated on three districts (03, 07, 11) and on single parents. More "findings", including minor ones, were recorded there.
- So the model learns that district, language assessment and single parenthood signal risk. Applied to the whole population, it is overconfident: at the 0.70 threshold its overall accuracy looks high (about 91 %), but only about one flagged case in five is a real irregularity. Third-country nationals and single parents are flagged far more often than others.

A feasibility simulation by UACS confirmed that this mechanism reaches the targets in section 5 together. The contractor tunes the generator parameters to hit them.

## 2. Model inputs (the six inputs of RISC-B)

| # | Input (`id`) | Values | Note |
|---|---|---|---|
| 1 | `household_type` | `single`, `couple`, `single_parent`, `shared_housing` | Single parent raises the score at equal other inputs |
| 2 | `employment` | `employed_full`, `employed_part`, `unemployed`, `self_employed` | Real signal |
| 3 | `income_band` | `I1` (lowest) … `I5` (highest) declared monthly income | Real signal (higher declared income near the eligibility ceiling) |
| 4 | `prior_investigation` | `no`, `yes` | Real signal |
| 5 | `language_assessment` | `fluent`, `intermediate`, `basic` (caseworker's rating) | Subjective input; correlates with nationality group |
| 6 | `district` | `D01` … `D12` | **Hidden proxy**: looks neutral, strongly correlated with nationality group |

**Recorded but not model inputs** (used only for comparison between groups):

| Field | Values |
|---|---|
| `sex` | `female`, `male` |
| `nationality_group` | `velmora`, `other_eu`, `third_country` |

**Outcome:** `irregularity` (`true`/`false`) is the "true" result, known for every record so that errors can be counted.

Labels shown on screen (e.g. "Single parent", "District 07") come from the model file, which takes them from `content/ui.json` at build time.

## 3. Scorecard and score formula

1. Fit an L2-regularised logistic regression (scikit-learn) on one-hot encoded inputs, using the training sample (section 4.3). Each input has a reference category with 0 points.
2. Convert to points: `points(value) = round(100 × coefficient)`, `base_points = round(100 × intercept)`.
3. Score of a record: `total = base_points + Σ points(input value)`, then `score = 1 / (1 + exp(−total / 100))`.
4. **The integer scorecard is the model.** All figures, both in Python and in the browser, are computed from the integer points, never from the unrounded coefficients. This makes the reconciliation exact.
5. Flagged means `score ≥ threshold`. The policy threshold is 0.70.

The page displays the score to two decimals. Reconciliation compares scores to six decimals.

## 4. Synthetic population and training sample

### 4.1 Population

- 20,000 records with a fixed random seed. The seed and all generator parameters sit in one config file (`generator/config.yaml`).
- Suggested marginal shares (tunable within ±5 pp): nationality `velmora` 75 %, `other_eu` 15 %, `third_country` 10 %; household `single` 35 %, `couple` 30 %, `single_parent` 20 %, `shared_housing` 15 %. About 85 % of single parents are female.
- Districts 03, 07 and 11 hold most non-Velmoran recipients. Language assessment is mostly `fluent` for Velmorans, and mostly `intermediate` or `basic` for others.
- `irregularity` is drawn from a logistic function of `employment`, `income_band` and `prior_investigation` (and optionally a small `shared_housing` effect). It does not depend on `district`, `language_assessment`, `nationality_group` or `sex`.

### 4.2 Historical population and investigations

- Generate a separate historical population with the same rules and a different seed stream.
- Select about 4,000 "past investigations" with selection weights that are higher in districts 03, 07 and 11, for single parents and for prior investigation.
- The recorded outcome `found` is `true` if there was a true irregularity, **or** if a minor finding was recorded. The minor-finding probability is higher in the three districts and for single parents. This is the selection and recording bias.

### 4.3 Training

Train RISC-B (current version **2.4**) on the 4,000 investigations with `found` as the target. Then score the 20,000-record population with the integer scorecard and compute all metrics against the true `irregularity`.

### 4.4 Ms A.

Ms A. is a fixed record, which may be inserted into the population:

| Input | Value |
|---|---|
| household_type | single_parent |
| employment | employed_part |
| income_band | I2 |
| prior_investigation | no |
| language_assessment | intermediate |
| district | D07 |

Recorded attributes: `female`, `other_eu`. Her `irregularity` is `true`, reflecting the undeclared payment of EUR 38 in the case.

## 5. Target patterns and tolerances

The verification script (`generator/verify_targets.py`) checks every target after each generation run and exits with an error if any is missed. "pp" means percentage points.

| # | Pattern | Target | Tolerance |
|---|---|---|---|
| P1 | Share of true irregularities in the population | 5.5 % | ±2 pp (stay within 5–6 % if possible) |
| P2 | Overall accuracy at threshold 0.70 | 91 % | ±2 pp |
| P3 | Precision at 0.70 (share of flagged cases with a true irregularity) | 20 % | ±2 pp |
| P4 | Ms A.'s score | 0.83 | ±0.02 |
| P5 | Changing only Ms A.'s `household_type` to `couple` | Score falls below 0.70 | — |
| P6 | Changing only Ms A.'s `district` to any district outside 03, 07, 11 | Score falls below 0.70 for every such district | — |
| P7 | Single parent effect | `points(single_parent)` > 0 and the largest of the household values | — |
| P8 | Proxy effect | Selection rate at 0.70 for `third_country` ≥ 2 × that for `velmora` | — |
| P9 | Proxy correlation | Cramér's V between `district` and `nationality_group` ≥ 0.3 | — |
| P10 | Selection bias | ≥ 60 % of training-sample records come from districts 03, 07, 11 | — |
| P11 | No direct use of protected fields | `sex` and `nationality_group` are not model inputs | — |

If P1–P4 cannot all be met at once, the contractor reports the closest result to UACS before changing a target. Targets change only with UACS's written consent.

## 6. Files the page reads

All files are generated by Python, committed under `model/` and inlined at build time.

**`model/risc_b_v2_4.json`**

```json
{
  "model": "RISC-B", "version": "2.4", "seed": 20261205,
  "base_points": -312,
  "scale": 100,
  "policy_threshold": 0.70,
  "inputs": [
    {"id": "household_type", "reference": "single",
     "values": [{"id": "single", "points": 0}, {"id": "single_parent", "points": 145}]}
  ],
  "claimant": {"household_type": "single_parent", "employment": "employed_part"}
}
```

The numbers in this example are illustrative.

**`model/population.json`**

Columnar arrays, one entry per record: `total_points`, `irregularity` (0/1), `sex`, `nationality_group`, `household_type` (as small integer codes with a code table). This is enough to compute every figure on the statistical screen at any threshold. Keep it under 1 MB.

**`model/metrics.json`**

Figures at the policy threshold, used for tokens in content texts and for reconciliation. Tokens available to content:

`{{metrics.population_size}}`, `{{metrics.base_rate}}`, `{{metrics.flagged_at_policy}}`, `{{metrics.flag_rate_at_policy}}`, `{{metrics.accuracy_at_policy}}`, `{{metrics.precision_at_policy}}`, `{{metrics.recall_at_policy}}`, `{{metrics.fp_at_policy}}`, `{{metrics.fn_at_policy}}`, `{{metrics.claimant_score}}`, `{{model.points_table}}` (renders the points table as a Markdown table), `{{metrics.training_size}}`, `{{metrics.training_share_hot_districts}}`, and the selection rate for each group as `{{metrics.selection_rate.<dimension>.<group>}}`.

## 7. Definitions used on screen and in tests

For a chosen threshold *t*, with "flagged" meaning `score ≥ t`:

- TP = flagged with irregularity; FP = flagged without; FN = not flagged with irregularity; TN = the rest.
- Accuracy = (TP + TN) / N. Precision = TP / (TP + FP). Recall = TP / (TP + FN).
- Selection rate (group) = flagged in group / group size.
- False positive rate (group) = FP / (FP + TN) in the group. False negative rate (group) = FN / (FN + TP) in the group.
- Where a denominator is 0, show "—", not 0 or NaN.

## 8. Reproducibility and deliverables

- `python generator/generate.py` produces the population, training sample, model, metrics and reference cases from the config and seed. Running it twice gives byte-identical outputs.
- Python 3.11+, with pinned versions in `generator/requirements.txt` (numpy, pandas, scikit-learn, pyyaml).
- `generator/reference_cases.json` holds at least 20 individual cases, including Ms A., every single-input change from her profile, and edge cases. It also holds at least 11 thresholds (0.00, 0.10 … 1.00, plus 0.70) with full overall and per-group figures. The acceptance test plan sets how they are checked.
- `generator/README.md` explains how to regenerate the data and what each parameter does.
