---
title: "Algorithmic Evidence Lab demo — Acceptance test plan"
subtitle: "Version 1 · 5 December 2026 · UACS"
---

# Algorithmic Evidence Lab demo — Acceptance test plan

**Version 1 · 5 December 2026 · Client: UACS**

This plan says how UACS checks the demo against the acceptance criteria in clause 3.2 of the contract and the other contract obligations that can be tested. The contractor runs the automated checks before each milestone. UACS repeats them, and the manual checks, before signing the Act.

## 1. Milestones and what is checked at each

| Milestone (Annex 1) | Due | Checks |
|---|---|---|
| 1. Data generator, scorecard, page skeleton on test data | 18.12.2026 | A1–A3 (targets and reproducibility); the skeleton builds and shows the banner |
| 2. First working version at a password-protected link | 30.12.2026 | All of section 3 except A6–A7; first pass of section 4 |
| 3. Version for the judge-trainers' format review | 15.01.2027 | Full sections 3–5; the review (section 6) starts |
| 4. Revisions, reconciliation script, deployment, hand-over | 28.01.2027 | Everything, including section 7 (deliverables) |

Each milestone is delivered as a pull request that the code owner has approved and merged to `main`, plus the deployed link. Comments are due within 3 working days (clause 2.2.3).

## 2. How to run the checks

```
python generator/generate.py          # regenerate data and model
python generator/verify_targets.py    # A1, A2
npm ci && npm run verify              # A3–A5: reconciliation (engine + rendered page)
npm run build                         # single encrypted-ready index.html
npm run check:offline                 # B1–B3
npm audit --omit=dev --audit-level=critical && npm run licenses   # E1, E2
```

`npm run verify` must exit with code 0. Any mismatch prints the case id, the expected value and the value found.

## 3. Criterion 1: correct calculations (clause 3.2(1))

| ID | Check | Pass condition |
|---|---|---|
| A1 | Target patterns P1–P11 (*Data and model specification*, section 5) | `verify_targets.py` passes |
| A2 | Reproducibility | Running `generate.py` twice gives byte-identical `model/*.json` and `reference_cases.json` |
| A3 | Engine vs Python, individual cases | For every reference case, the points per input and the total match exactly, and the score matches within 1×10⁻⁶ |
| A4 | Engine vs Python, statistics | At every reference threshold: overall TP, FP, FN, TN match exactly; accuracy, precision and recall match within 1×10⁻⁶; per-group counts and rates match the same way for every group dimension |
| A5 | Rendered page vs Python | A headless-browser test (Playwright) opens the built page, sets Ms A.'s inputs and three changed profiles, and reads the displayed score and points. It sets the threshold to 0.50, 0.70 and 0.90 and reads the displayed figures. Displayed values equal the reference values rounded as the page rounds them |
| A6 | Tokens in texts | Every `{{metrics.*}}` token in the content is replaced. No raw `{{` remains in the built page. The validation report shows the same accuracy and precision as the statistical screen at 0.70 |
| A7 | Edge cases | A threshold of 0.00 flags everyone and 1.00 flags no one (unless a score equals 1). Empty denominators show "—" |

## 4. Criterion 2: self-contained (clause 3.2(2))

| ID | Check | Pass condition |
|---|---|---|
| B1 | No external requests | `check:offline` loads the built page in a headless browser with all network access blocked except the page itself. The app decrypts, works through the full flow, and logs **zero** blocked requests |
| B2 | Single file | The production output is one `index.html` (plus an optional favicon), with no `src`/`href` pointing to another origin |
| B3 | No analytics or tracking (clause 2.4.2) | Code search finds no analytics, tracking, error reporting or font services. No cookies or `localStorage` are set (checked in the browser) |
| B4 | No server logic | The site is served as static files by GitHub Pages; there are no API routes or functions |
| B5 | Password (clause 2.4.4) | The deployed link shows the password page. A wrong password reveals nothing. The correct password opens the app. The page source of the deployed site contains no readable case text |

## 5. Criterion 4: disclosure step (clause 3.2(4)) and functional checks

Manual checks, each on a fresh session.

| ID | Steps | Expected |
|---|---|---|
| C1 | Open Individual and Statistical analysis before ordering anything | Both are locked, with the correct "Order …" message, also when opened by URL |
| C2 | Order M3 and M4 only | Both appear in the case file as received documents. The analysis views stay locked |
| C3 | Order M1 | Individual analysis opens. Statistical analysis stays locked |
| C4 | Order M2 | Statistical analysis opens |
| C5 | Change `materials.json` so that the Individual view needs M1 **and** M4, then rebuild | The view opens only after both are received. No code change needed |
| C6 | Reset | After confirmation, all orders and changes are cleared and the views lock again |
| C7 | Individual analysis | Ms A.'s score is 0.83 (±0.02, per P4) and above the threshold. Switching household to "couple" or district to D05 moves it below 0.70. The changed input is marked. "Original vs current" lists it |
| C8 | Statistical analysis | At 0.70, accuracy and precision match the validation report. Moving the slider updates all figures and charts without a visible delay. Switching group dimension updates the chart and table |
| C9 | Banner | "Fictional case · Training tool" is visible on every screen and every reading panel of the app; the password page shows the same text (clause 2.4.3) |
| C10 | Keyboard and contrast | Every control can be reached and operated by keyboard. Focus is visible. A contrast checker passes AA for text |
| C11 | Browsers | C1–C8 pass in current Chrome, Firefox, Edge and Safari on a laptop at 1280×720 and 1920×1080 |

## 6. Criterion 3: usable (clause 3.2(3))

UACS organises the format review with judge-trainers on the milestone 3 version (clause 2.2.5). Reviewers' personal data are not passed to the contractor. UACS sends an anonymised list of findings.

**Task script.** Each reviewer gets only the link, the password and this instruction: *"Work through the case as you would prepare for a hearing."* The observer notes whether the reviewer completes each task without help:

1. Find out why Ms A.'s benefit was terminated, from the case file.
2. Order the material needed to see how her score was calculated, and find her score.
3. Find one change to her inputs that would have kept her below the threshold.
4. Find the share of flagged people who actually had an irregularity at the policy threshold.
5. Compare how often third-country nationals and Velmoran citizens are flagged.
6. Find which model version produced the "top five risk factors" sent to Ms A.

**Pass condition.** At least two judge-trainers each complete at least five of the six tasks without help, and none rates the demo as unusable. Findings that are not errors are fixed within the 2 working days in clause 3.5. Anything beyond that needs a supplementary agreement.

## 7. Deliverables check (clause 2.4.5)

| ID | Item | Where |
|---|---|---|
| D1 | Source code | `uacs-academy/uacs-judicial-lab`, `main` branch, tagged `v1.0.0` |
| D2 | Data generator | `generator/` |
| D3 | Trained model | `model/risc_b_v2_4.json` (plus `population.json` and `metrics.json`) |
| D4 | Python reference calculations | `generator/reference_cases.json` and the code that produces them |
| D5 | Automatic reconciliation script | `npm run verify` (sections 3 and 4) |
| D6 | Third-party components and licences | `THIRD_PARTY_LICENSES.md`, generated, with every runtime dependency compatible with MIT |
| D7 | Deployment and run guide | `docs/DEPLOY.md`: local run, build, setting the password secret, deploy, regenerating data |
| D8 | Deployed demo | Password-protected link on GitHub Pages under UACS's account |

## 8. Security and quality

| ID | Check | Pass condition |
|---|---|---|
| E1 | Known vulnerabilities (clause 2.4.9) | `npm audit` shows no critical findings in runtime dependencies on the hand-over date |
| E2 | Licences (clause 7.3) | All third-party components have MIT-compatible licences |
| E3 | No hidden features | The production build has no debug routes, console back doors or telemetry. A code review by UACS finds none |
| E4 | No secrets in the repo | No password, token or real case text in the public repository's history |

## 9. Recording the result

UACS records each check as pass or fail, with a note, in a copy of this plan for each milestone. The Act is signed when all checks in sections 3–8 pass. Errors in calculations and failures of the clause 3.2 criteria are fixed at no extra cost before signing (clause 3.4).
