# Agent instructions — Patchkite EN

## Project and boundaries
- This is a static browser-based CVE game with an English interface and a Russian language switch. Runtime reads local `assets/cve/*.json`; there is no backend or runtime request to CVE.org/NVD. The personal best is stored in `localStorage` for the current origin. Preserve both localizations in UI changes.
- The paired Russian project is `de1ayer/delayer.ru`. Preserve functional and test parity for shared changes while localizing user-facing text.
- Do not change DNS, domains, TLS, Pages settings, Actions secrets, CVE sources, or classification outside an explicitly scoped task. Never commit secrets or ephemeral state.

## Structure
- `index.html` is the entry page; `src/app.mjs` handles the DOM, input, rendering, and game loop; `src/rules.mjs` contains game rules and calculations.
- `styles.css` and `arcade.css` contain styling; `about/` contains the localized About page.
- `assets/cve/index.json` contains the index/metadata/checksums; `assets/cve/<year>.json` contains game records.
- `tools/build_assets.py`, `tools/normalize.py`, and `tools/package_archive.py` build, normalize, and package data. `tests/` contains Python unittest and Node `node:test`; `checks/` contains Playwright smoke/audit checks.

## CVE data
- The pinned baseline is CVE List V5 snapshot `cve_2026-11-27_1200Z`. The year comes from the CVE ID; `datePublished` separately records the source publication date. Include `PUBLISHED`; exclude `REJECTED`.
- For new builds, get CVSS only from CNA metrics in CVE List V5, preferring versions 4.0 → 3.1 → 3.0 → 2.0. The pinned assets were built before the metric-entry priority fix and were not rebuilt afterward, so their values may differ from the current parser's output. If no metric exists, keep the score `null`; do not infer a score from the description or substitute NVD data.
- The 2026 slice is incomplete (cutoff 2026-11-27). Do not mix snapshots/releases or rebuild pinned assets as a side effect of UI work. A separately approved data update must use a new immutable release and verify the diff, duplicates, ID/year, metadata, and checksums.
- An unknown CVE status does not by itself mean “not reflected”; follow the application's explicit schema and rules.

## Development and checks
- For local viewing, serve the repository root over HTTP (for example, `python3 -m http.server 8000 --bind 127.0.0.1`); do not use `file://`. Browser smoke defaults to port 8768; set `PATCHKITE_PORT` if using another port. Port 8000 above is only a local-viewing example.
- Checks: `python3 -m unittest discover -s tests -v`; `node --test tests/rules.test.mjs tests/about.test.mjs`; `node --check src/app.mjs`; `node --check src/rules.mjs`.
- Browser smoke: `npm ci`, install Playwright Chromium, then run `npm run test:browser` against a server on `127.0.0.1:8768` by default (`PATCHKITE_PORT` can override it). Verify exact commands in `package.json` and `.github/workflows/pages.yml`; CI uses Node 22. The PR job `checks` is validation-only; Pages deployment is skipped for pull requests.
- Add regression tests for new rules. Do not report a test as passing without its actual output.

## PRs and publishing
- Work on a separate branch and open a PR against `main`; direct pushes to `main` are prohibited. Do not run `workflow_dispatch`.
- Wait for CI to pass on the exact PR head and address Copilot review findings before merge. Do not bypass failed checks or add unverified status contexts.
- The current primary GitHub check context is `checks`; branch protection requires an up-to-date branch. Change branch protection only within an explicitly scoped task and read back the actual settings after writing them.
- When structure, tests, data, or deployment behavior changes, update the verified context in the paired RU/EN project as well. Do not document assumptions as facts.
