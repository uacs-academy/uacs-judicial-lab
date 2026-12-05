---
title: "Algorithmic Evidence Lab demo — Functional specification"
subtitle: "Version 1 · 5 December 2026 · UACS"
---

# Algorithmic Evidence Lab demo — Functional specification

**Version 1 · 5 December 2026 · Client: NGO "Ukrainian Academy of Cybersecurity" (UACS)**

This specification sits under the services contract between UACS and the contractor and its Annex 4 (Terms of Reference). It sets out what each screen of the demo does. If this specification and the contract ever disagree, the contract prevails. The data and the model are specified in a separate *Data and model specification*, acceptance testing in the *Acceptance test plan*, and repository rules in *Contractor onboarding*.

## 1. What the demo is

The demo is a training web app. A judge works through one fictional case against a public authority. First the judge decides what material to order from the authority. Then the judge tests what the outputs of a scoring system can and cannot prove.

The app gives no legal advice, produces no decisions and does not assess the judge. It stores nothing about the user.

**Case in one line.** In the fictional EU Member State of Velmora, the National Benefits Agency uses a fraud-risk scoring system, RISC-B. It flagged Ms A., a single parent, with a score of 0.83 against a threshold of 0.70. Her family benefit was terminated, and she challenges the decision.

**Users.** Administrative judges and judge-trainers, partners in the JUST-2027-JTRA proposal, and evaluators. They are lawyers, not data scientists. They use a current browser on a laptop.

**Interface language.** English. All visible text comes from the content files (section 6), so other languages can be added later without code changes.

## 2. User flow

1. **Start.** The user opens the link and enters the password (section 7.3). The *Introduction* screen opens.
2. **Case file.** The user reads the facts, the decision letter, the "top five risk factors" explanation sent to Ms A., her appeal and the agency's reply.
3. **Disclosure.** The user chooses what to order from the agency. Each ordered item appears in the case file as a document.
4. **Individual analysis.** This opens once the *system documentation* has been ordered. The user changes Ms A.'s inputs and watches the score and each input's points.
5. **Statistical analysis.** This opens once the *validation report* has been ordered. The user moves the threshold and compares errors and selection rates across groups.
6. The user can go back to any screen at any time, order more material, or reset the session.

## 3. Screens

Every screen has:

- a top banner with the text **"Fictional case · Training tool"**, which is the English rendering of the label required by clause 2.4.3 of the contract. The banner cannot be dismissed;
- a navigation bar with *Introduction · Case file · Disclosure · Individual analysis · Statistical analysis · Guide*. A locked screen shows a lock icon and the text "Order the [material] to open this view";
- a *Reset* control that clears all orders and changes after a confirmation step. The confirmation must be an in-page dialog, not a browser `confirm()`.

### 3.1 Introduction (S0)

- What the lab is, in 3–4 sentences.
- How to use it, in 4–5 steps.
- A disclaimer: the country, authority, system, people and data are fictional. The app gives no legal advice and does not assess the user.
- A "Start with the case file" button.

All text comes from `content/ui.json` and `content/intro.md`.

### 3.2 Case file (S1)

- **Facts** (Markdown).
- **Documents the claimant has** (layer 0): the decision letter, the "top five risk factors" explanation, Ms A.'s appeal and the agency's statement of defence. Each opens in a reading panel.
- **Material obtained by disclosure.** This lists the items ordered so far, each with its title and the date "received" (a fixed fictional date from the content file). Each opens in the reading panel. If nothing has been ordered yet, the list says "Nothing ordered yet" with a link to the Disclosure screen.

### 3.3 Disclosure (S2) — task T2

- A list of orderable materials, read from `content/materials.json`. Each item shows its title, a one-line description of what the agency would produce, and, where applicable, which analysis view it opens.
- The user ticks one or more items and presses **"Order from the agency"**. The ordered items become *received* and move to the case file. Ordering is cumulative: the user can order more later. Received items cannot be "un-ordered" except by *Reset*.
- After an order, a short confirmation lists what was received and which views are now open.
- The four items for the demo are:

| ID | Material | Opens |
|---|---|---|
| M1 | System documentation (inputs, points table, threshold policy) | Individual analysis |
| M2 | Validation report (accuracy, error counts, figures by group) | Statistical analysis |
| M3 | Version history | — (document only) |
| M4 | Operating logs summary (overrides, review times) | — (document only) |

The list, the texts and the unlock rules are content, not code. UACS can add, remove or rename items, and change which view an item opens, by editing `materials.json`. An item may open zero, one or several views. A view opens when **all** items listed as its prerequisites have been received.

### 3.4 Individual analysis (S3) — task T6

Opens when M1 has been received.

- A header paragraph, *"The legal question this helps with"*, from content.
- **Ms A.'s inputs.** One control for each of the six model inputs, pre-set to Ms A.'s values. Categorical inputs use radio buttons or a select. If an ordered band input is used, it uses a slider with labelled steps. Changed inputs are marked, and each input has its own "reset" link.
- **Score.** A large number to two decimals (e.g. "0.83"), with a horizontal 0–1 bar that marks the threshold of 0.70. The status reads *"Above threshold: sent for investigation"* or *"Below threshold: not flagged"*. The threshold here is fixed at the policy value of 0.70 and cannot be changed on this screen.
- **Points per input.** A table and a horizontal bar chart. Each row shows the input, its current value, and the points it adds, which may be negative, plus the base points and the total. Changing any input updates the score, table and chart immediately, with a target under 100 ms and a hard limit of 1 s.
- **Original vs current.** A small panel shows Ms A.'s original score next to the current one, and lists the inputs that differ.
- A link "How the score is calculated" opens a reading panel with the formula from the system documentation (section 3 of the *Data and model specification*).

The screen must not use the word "probability" for the score. It calls it a "risk score".

### 3.5 Statistical analysis (S4) — tasks T5, T7, T8

Opens when M2 has been received.

- A header paragraph, *"The legal question this helps with"*, from content.
- **Threshold slider** from 0.00 to 1.00 in steps of 0.01. It starts at 0.70, with a marker showing the policy threshold and a "Back to 0.70" button.
- **Overall figures at the chosen threshold**, for the full population of about 20,000 recipients: number flagged and share flagged; accuracy; share of flagged cases that are true irregularities (precision); share of true irregularities that were flagged (recall); false positives; false negatives. Each figure has a one-line plain-language label taken from content, for example *"Of every 100 people flagged, how many had an irregularity"*.
- **Counts table.** A 2×2 table: flagged / not flagged against irregularity / no irregularity.
- **Comparison between groups.** A group selector with *Nationality group* (default), *Sex* and *Household type*. For each group, a grouped bar chart shows the selection rate (share flagged), false positive rate and false negative rate. Next to it is a data table with the group size, number flagged, selection rate, precision, false positive rate and false negative rate.
- Everything updates immediately when the threshold or the group selector changes.
- A note from content explains that *nationality group* and *sex* are **not** model inputs. They are recorded in the synthetic population only so that outcomes can be compared.

The screen does not judge whether the gaps are lawful, and it shows no verdict such as "biased" or "fair".

### 3.6 Guide (S5)

- A short user guide (from `content/guide.md`).
- Glossary entries for the terms used on screens.
- Licences: code under MIT, training content under CC BY 4.0 (once UACS releases it), and a list of third-party components.
- Version and build date.

## 4. Behaviour rules

- **Session state** consists of the ordered materials and the changed inputs, plus the threshold and the selected group. It lives in memory and may be mirrored to `sessionStorage` so it survives a page refresh. No cookies, no `localStorage`, nothing sent anywhere.
- **Determinism.** The same inputs always give the same numbers. There is no randomness at runtime.
- **Number formats.** Scores are shown to two decimals. Rates are shown as percentages with one decimal. Counts are shown with a thin space or comma as thousands separator, set in `ui.json`.
- **Locked views.** Navigating to a locked view by URL shows the lock message, not the content.
- **No hidden features** (clause 2.4.9): no debug panels, no telemetry, no developer back doors in the production build.

## 5. Look and feel

- A plain, neutral, business-like design with no game elements, scores or badges for the user. The interface is built from scratch (Annex 1, item 2).
- Minimum layout of 1280×720. It must not break at 1920×1080. On a phone it should remain readable, but no mobile layout work is required.
- Basic accessibility: WCAG 2.1 AA colour contrast, full keyboard operation, visible focus, labels on all controls, and text alternatives for charts in the form of the data tables above. A formal accessibility audit comes after the grant award.
- Charts use one colour per series and do not rely on red and green to tell series apart. The policy threshold is marked the same way on every screen.

## 6. Content files

All training text and labels live in `content/`, separately from the code (ToR §3).

| File | Contents |
|---|---|
| `content/ui.json` | Labels, button texts, banner, lock messages, figure explanations, number format |
| `content/intro.md` | Introduction screen |
| `content/case/facts.md` | Facts of the case |
| `content/case/layer0/*.md` | Decision letter, top-five explanation, appeal, statement of defence |
| `content/materials.json` | Orderable materials: id, title, description, document file, `unlocks` list, received date |
| `content/materials/*.md` | Texts of M1–M4 |
| `content/views.json` | For each view: title, "legal question" paragraph, prerequisite material ids |
| `content/guide.md` | Guide and glossary |

**Figures in texts.** A document that quotes model figures, such as the validation report, must not hard-code numbers. It uses tokens such as `{{metrics.accuracy_at_policy}}`, which the build fills from the model's metrics file. This keeps the text and the screens in step. The token list is in the *Data and model specification*, section 6.

**Real vs placeholder content.** The public repository holds placeholder content only. The real case text is kept in a private content repository and merged in at build time (see *Contractor onboarding*, section 4). The app must run correctly on both.

## 7. Technical frame

The binding requirements are in the ToR. This section adds the agreed details.

### 7.1 Stack and build

- TypeScript and React, built with Vite.
- The production build is a **single self-contained `index.html`**, with JavaScript, CSS, the model file, the population summary and the content all inlined. This is needed for password protection (7.3), and it matches "a single web page" in the ToR.
- The scoring and statistics code is a framework-free TypeScript module (`src/engine/`). This lets the reconciliation script test it directly, without the UI.

### 7.2 No external requests

The page makes no network requests after it loads: no CDNs, web fonts, analytics or error reporting. Use system fonts. Add a Content-Security-Policy `<meta>` tag that allows no external sources.

### 7.3 Password protection and hosting

- Hosting is GitHub Pages from the repository `uacs-academy/uacs-judicial-lab`, published at `https://lab.uacs.academy/` once DNS is set (until then, at the `github.io` address).
- Password access (clause 2.4.4) uses client-side encryption of the built page with **StatiCrypt** or an equivalent tool. It uses AES-256 and decrypts in the browser with the Web Crypto API, with no server and no external requests. The password is a GitHub Actions secret set by UACS and never committed. The "remember me" option is off.
- Only the encrypted page is published. The unencrypted build is never deployed or committed.
- This protects a demo, not secrets. The password is shared with partners and evaluators.

## 8. Out of scope

The following are out of scope, as listed in ToR §6: additional scenarios and languages; the version view and the process view; written disclosure orders and agency objections; confidential ("court only") handling; notes and export; trainer mode; offline packaging; Moodle; an accessibility audit; testing with judges. A request for any of these during the demo is handled as a change under clause 3.5 or by a supplementary agreement.

## 9. Link to the training needs assessment

| Screen element | Questionnaire A task |
|---|---|
| Disclosure step | T2 Ordering disclosure |
| Points per input | T6 Score as reasons |
| Threshold, accuracy, errors | T5 Algorithmic outputs as evidence; T8 Remedy for systemic error |
| Comparison between groups; hidden proxy input | T7 Indirect discrimination as evidence |

Tasks T1, T3 and T4 belong to the full lab. The demo is not changed in response to survey answers received during collection.
