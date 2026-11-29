# Patchkite: CVSS, colour and speed

Audited against `src/rules.mjs` and `src/app.mjs` (bundled CVE List V5 snapshots).

| CVSS | Target colour | Fall speed |
|---|---|---|
| ≥9.0 | orange (≥9.5 is a critical pixel) | fixed vertical 272.25 px/s; critical-pixel horizontal drift ±82.5 px/s |
| 7.0–8.9 | yellow | random vertical 100.65–113.85 px/s |
| 4.0–6.9 | cyan | random vertical 84.15–99 px/s |
| 0–3.9 | green | random vertical 75.9–82.5 px/s |
| no CVSS | neutral grey; target label “—” | fixed vertical 74.25 px/s |

Speed ranges do not overlap: unscored uses a fixed 45×1.65; CVSS 0–3.9 uses 46–50×1.65; 4–6.9 uses 51–60×1.65; and 7–8.9 uses 61–69×1.65 px/s. This guarantees strict class ordering for every random value. CVSS ≥9 retains the former upper limit, 165×1.65=272.25 px/s. The existing critical-pixel geometry remains limited to CVSS ≥9.5.

Fall tuning remains `45 × 1.65`–`69 × 1.65` px/s; the 1.65 multiplier was already present and is preserved. Keyboard kite speed is exactly one tenth of its previous value: `max(740, width × 1.35)` → `max(74, width × 0.135)`. A missed target still damages a rack by its numeric CVSS score; an unscored target deals 0.

Desktop rack count grows with available width: `max(10, ceil((width − 30 + 8) / 64))`. Racks, per-rack HP and cables use the same layout. Every falling target X coordinate maps to its nearest rack, including both edges. Together, this adds racks on wide screens and prevents gameplay from treating gaps as unprotected.
