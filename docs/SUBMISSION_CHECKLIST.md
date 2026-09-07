# DataForge PS-1 submission checklist

## Verified locally

- [x] Interactive artifact opens with a live preset; no blank-state gate.
- [x] Three deterministic, real-computation labs with sub-second controls.
- [x] Fixed-state and explicit-history equality is numerically tested.
- [x] Softmax is labeled as a contrast, not an equivalent operation.
- [x] Limitations, live/synthetic/precomputed labels, and model boundary are visible.
- [x] Six recent primary papers plus the official Pathway derivation are mapped to claims.
- [x] Source/license record and AI-assistance disclosure are present.
- [x] One-page concept summary (~770 words) renders as one page.
- [x] Four-page technical blog PDF is generated.
- [x] README includes setup, architecture, evidence ledger, limitations, and deployment instructions.
- [x] `npm run check` passes 19 tests, strict typechecking, production build, asset checks, and mandatory-file validation.
- [x] Desktop production preview and live controls were inspected.
- [x] Focus trapping, focus restoration, Escape/arrow navigation, canvas alternatives, reduced-motion handling, and responsive CSS are implemented.
- [x] Scoped security/privacy review found no validated vulnerabilities or secrets.
- [x] CI workflow (`.github/workflows/ci.yml`) and Pages deploy workflow (`.github/workflows/deploy.yml`) are committed; they activate on the next push to `main`.
- [x] Lab 3 renders the shared `engine/retrieval.ts` experiment (single source of truth; no duplicated statistics).

## Must be completed by the team before submission

- [x] Public GitHub repository published: https://github.com/ISHPREET0101/synapse-memory-lab-dataforge-2026
- [ ] Enable GitHub Pages once (repo Settings → Pages → Source: **GitHub Actions**); `.github/workflows/deploy.yml` then deploys `dist/` to a public, no-sign-in URL on every push to `main`.
- [ ] Verify both URLs in a signed-out/private browser window.
- [ ] Run a real 390 px mobile smoke test on the deployed URL.
- [ ] Replace the “not deployed yet” status in `README.md` with verified URLs.
- [ ] Re-run `npm ci && npm run check` from a clean public checkout.
- [ ] Add final team-member names and any additional reused assets/AI tools to the disclosure.
- [ ] Upload the concept-summary PDF and blog PDF to the exact fields requested by Unstop.
- [ ] Rehearse `docs/DEMO_SCRIPT.md` and the adversarial questions in `docs/JUDGE_DEFENSE.md`.
- [ ] Submit before the live Unstop deadline; capture the confirmation screen.

## Release contents

- Source and tests
- Rebuilt static `dist/`
- `output/pdf/Synapse_Memory_Lab_Concept_Summary.pdf`
- `output/pdf/Synapse_Memory_Lab_Blog.pdf`
- README, architecture, evidence, provenance, defense, and demo materials

Do not claim an official BDH run, reproduced ARC score, public URL, public repository, or mobile verification until each is actually complete.
