---
title: "Algorithmic Evidence Lab demo — Contractor onboarding"
subtitle: "Version 1 · 5 December 2026 · UACS"
---

# Algorithmic Evidence Lab demo — Contractor onboarding

**Version 1 · 5 December 2026 · Client: UACS**

This guide explains how the contractor's team works with UACS on the demo: where the code lives, how changes are reviewed, how the site is built and deployed, and what the contract requires day to day. The contract prevails over this guide.

## 1. Documents to read first

1. Services contract and Annexes 1–4. Annex 4 is the Terms of Reference.
2. *Functional specification*: screens and behaviour.
3. *Data and model specification*: inputs, scorecard, targets, file formats.
4. *Acceptance test plan*: how each milestone is checked.
5. This guide.

## 2. Who does what

| Role | Who | Responsibility |
|---|---|---|
| Lab owner (UACS) | GitHub `@profcyberlaw` | Approves every pull request, supplies content, signs off milestones |
| Contractor's team | People listed in Annex 3 | Builds the demo. Any change of people needs UACS's prior written consent (clause 2.4.7) |
| Judge-trainers | Organised by UACS | Format review on the milestone 3 version. They have no contact with the contractor (clause 2.2.5) |

Working language with UACS: Ukrainian or English. Code, comments, commit messages and repository documents are in English.

Contact goes through a GitHub issue for anything about the code or the specs, and through email for contract matters. Hold a 15-minute weekly check-in.

## 3. Repositories

| Repository | Visibility | Contents |
|---|---|---|
| `uacs-academy/uacs-judicial-lab` | **Public** | Code, generator, model files, placeholder content, docs, CI |
| `uacs-academy/uacs-judicial-lab-content` | **Private** (UACS creates it) | The real case text and materials (`content/`), released by UACS later |

The public repository is under UACS's control (clause 2.2.4). Its history is public, so nothing confidential may ever be committed to it. That includes the real case text, unpublished proposal material, passwords, tokens and any personal data. If something is committed by mistake, tell UACS at once. Do not try to fix it by force-pushing.

UACS gives each Annex 3 person access by GitHub username: write access to the public repository and read access to the private content repository. Send the usernames to UACS when the contract is signed.

## 4. Content: placeholder vs real

- The public repo holds `content/` with **placeholder** texts of the same structure, such as "Lorem ipsum" documents with the right tokens. Develop and test against them.
- The real content lives in the private repo, with the same folder layout. The deploy workflow checks it out and copies it over `content/` before building. Nothing from it is committed to the public repo.
- Local development with real content: clone the private repo next to the public one and run `npm run dev -- --content ../uacs-judicial-lab-content/content`. Never copy real content into the public working tree.
- When UACS releases the case text under CC BY 4.0, it will be moved into the public repo by a UACS pull request.

## 5. Branches and pull requests

- `main` is protected. Every change goes through a pull request, needs one approval from the code owner (`@profcyberlaw`), and stale approvals are dismissed after new commits. No direct pushes.
- Branch names: `feature/<short-name>`, `fix/<short-name>`, `milestone/<n>`.
- Keep PRs small and focused. Fill in the PR template. Under "How to check it", give the commands to run and what to look for.
- Each milestone in Annex 1 is delivered as a PR titled `Milestone N: …`, with the acceptance checks for that milestone ticked in the description.
- **Commit and push at least once a week** (clause 2.4.6), even for unfinished work. Open a draft PR so UACS can see progress at any time.
- CI must pass before review: lint, type-check, `verify_targets.py`, `npm run verify`, `check:offline` and the build.

## 6. Repository layout

```
generator/          Python: config.yaml, generate.py, verify_targets.py, reference_cases.json, requirements.txt
model/              risc_b_v2_4.json, population.json, metrics.json   (generated, committed)
content/            placeholder content (real content comes from the private repo at build time)
src/engine/         framework-free TypeScript: scoring, statistics, tokens
src/ui/             React components and screens
tests/              unit tests for the engine; Playwright tests for the rendered page
scripts/            check-offline, licenses, encrypt
docs/               specs (EN/UA), DEPLOY.md, this guide
.github/workflows/  ci.yml (every PR), deploy.yml (main → Pages)
```

## 7. Build and deployment

1. `npm run build` produces a single self-contained `dist/index.html` (Vite with an inline single-file plugin).
2. `deploy.yml` runs on every merge to `main`. It checks out the private content with the secret `CONTENT_REPO_TOKEN`, a read-only fine-grained token, builds, and encrypts `dist/index.html` with StatiCrypt using the secret `LAB_PASSWORD`. It then publishes **only the encrypted file** to GitHub Pages with `actions/deploy-pages`.
3. The workflow must not print content or secrets to the log. It must not upload the unencrypted build as an artifact.
4. **UACS one-time setup:** create the private content repo; add the two secrets; switch *Settings → Pages → Source* to "GitHub Actions"; add the `lab.uacs.academy` custom domain once DNS is ready. The contractor does not change repository settings.
5. Until DNS is in place, the demo is served at `https://uacs-academy.github.io/uacs-judicial-lab/`.

## 8. Rules from the contract that apply every day

- **Synthetic data only.** No analytics, tracking or calls to external services (clause 2.4.2).
- **Banner** "Fictional case · Training tool" on every screen (clause 2.4.3).
- **AI coding tools** are allowed only if the provider does not train on your inputs under your contract with it. You check and answer for what they produce (clause 2.4.10). Do not paste confidential UACS material into any AI or online service that trains on inputs or shares them (clause 2.4.8).
- **Third-party components** must have MIT-compatible licences and no known critical vulnerabilities at hand-over (clauses 2.4.9, 7.3). Prefer few dependencies.
- **Licences.** Code is MIT and training content is CC BY 4.0 (section VII). Add an MIT `LICENSE` file at the start.
- **Delays.** If UACS is late with content, access or comments, tell UACS in writing within 2 working days, so that deadlines can be extended (clause 2.3).

## 9. What UACS provides and when

| Item | When |
|---|---|
| Access to the public repo and the private content repo; hosting (GitHub Pages) | Within 3 working days of signing (clause 2.2.4) |
| List of model inputs and list of orderable materials (*Data and model specification*, section 2; *Functional specification*, section 3.3) | Within 3 working days of signing (clause 2.2.2) |
| Text of the training case (in the private repo) | By 18 December 2026 (clause 2.2.2) |
| Comments on each interim version | Within 3 working days of receipt (clause 2.2.3) |
| Anonymised findings of the format review | After the milestone 3 review |

## 10. Hand-over checklist (clause 2.4.5)

Before submitting the Act, confirm in the milestone 4 PR that each item below is on `main` and tagged `v1.0.0`:

- [ ] Source code
- [ ] Data generator with config and seed
- [ ] Trained model and derived files (`model/`)
- [ ] Python reference calculations (`generator/reference_cases.json` and code)
- [ ] Automatic reconciliation script (`npm run verify`) passing
- [ ] `THIRD_PARTY_LICENSES.md`
- [ ] `docs/DEPLOY.md` (local run, build, secrets, deploy, regenerating data)
- [ ] Demo deployed at the password-protected link
- [ ] All checks in the *Acceptance test plan* passed
