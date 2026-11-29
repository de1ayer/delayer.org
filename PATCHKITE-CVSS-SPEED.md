# Patchkite: CVSS, colour and speed

Audited against `src/rules.mjs` and `src/app.mjs` (bundled CVE List V5 snapshots).

| CVSS | Target colour | Fall speed |
|---|---|---|
| 9.5–10.0 | crimson (critical pixel) | fixed vertical 272.25 px/s; horizontal drift ±82.5 px/s |
| 9.0–9.4 | orange | random vertical 74.25–113.85 px/s |
| 7.0–8.9 | yellow | random vertical 74.25–113.85 px/s |
| 4.0–6.9 | cyan | random vertical 74.25–113.85 px/s |
| 0.1–3.9 | green | random vertical 74.25–113.85 px/s |
| no CVSS | neutral grey; target label “—” | random vertical 74.25–113.85 px/s |

Colour thresholds are critical ≥9, high ≥7, medium ≥4, low <4; a missing score is handled separately. Cross-colour speed matches are intentional: all ordinary targets share one random interval, so speeds can coincide across colours. Speeds also vary within every ordinary colour band. Only critical-pixel targets with CVSS ≥9.5 receive the special fixed speed. This is not a classification defect, so balance was left unchanged. The palette represents CVSS bands, while special critical treatment applies only to the upper part of the critical band.

Fall tuning remains `45 × 1.65`–`69 × 1.65` px/s; the 1.65 multiplier was already present and is preserved. Keyboard kite speed is exactly one tenth of its previous value: `max(740, width × 1.35)` → `max(74, width × 0.135)`. A missed target still damages a rack by its numeric CVSS score; an unscored target deals 0.

Desktop rack count grows with available width: `max(10, ceil((width − 30 + 8) / 64))`. Racks, per-rack HP and cables use the same layout. Every falling target X coordinate maps to its nearest rack, including both edges. Together, this adds racks on wide screens and prevents gameplay from treating gaps as unprotected.
