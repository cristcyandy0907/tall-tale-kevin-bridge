# EVALUATE VIDEO — The Church That Moved (2026-12-15)

Benchmark: quality-standard.md (measured from 2 Ricks Clips references; n=2, judgment applied).

## Scores
- Hook & curiosity: 8/10 — first word 0.0 s, contradiction 4.1-4.8 s
- Storytelling & payoff: 8/10 — verdict 64.0 s, mechanism demo 38.6-45.2 s
- Animation & acting: 7/10 — expression change ~1/2.4 s (target 1-2 s)
- Camera & composition: 6/10 — Kevin tiny in wides, signs clipped (KIRUNA 7.5-10.5 s, NEW KIRUNA 20.5-23.5 s, 224 WHEELS 44.5-45.5 s)
- Pacing & transitions: 6/10 — 23 hard cuts vs reference 0-1; 14 silence gaps >0.4 s; 1.75 s tail; speech 2.74 w/s
- Audio & SFX: 7/10 — -14.28 LUFS; real-SFX library first use OK (17 placed, 0 duplicates); TP clipping defect
- Character consistency: 9/10 — Kevin look intact, named 0.0/34.4/49.0 s + verdict

**Overall: 7.3/10** (historical Bubble Wrap 7.3 / Monowi 7.4 marked non-comparable)

## Top 3 weaknesses
1. True-peak clipping +2.63 dBTP at encode (mix.wav -1.61) → fixed in skill v1.10 + re-encode.
2. Pacing density: gaps/tail → gap-trim + outro cap in v1.10.
3. Composition at scale: sign clipping + small Kevin → sign-safe/Kevin-size pass/fail QA in v1.10.

## Next priority
Encode true-peak gate (done in v1.10); then gap/tail trimming in next production.
