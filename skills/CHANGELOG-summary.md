# tall-tale-kevin — Version History (summary)

- **v1.7** (2026-12-14): planning targets from reference benchmark (≥12 prop interactions/60 s, expression 1-2 s, camera continuity, ≥6 set areas, hook timing, pre-build counts + counts pass). Stale ElevenLabs Jay instructions fixed to Gemini Puck.
- **v1.8** (2026-12-15): selective real-SFX integration — Openverse CC0 birds/wind/splash/dirt+grass steps/leaves + Earshot branch-snap/apple-drop in `kit/audio/library/` with LICENSES.json; `place_sfx.py` stem placement with level/layer rules; mix.py sole final mixer.
- **v1.9** (2026-12-15, uploaded by Crist): place_sfx actual-duration layer ceiling enforcement + tests; continuous-improvement contract; score-log.
- **v1.10** (2026-12-15): encode true-peak guard (lowpass 14 kHz + alimiter + AAC 256k) + `check_delivery.py` gate (TP ≤ -1.5 dBTP); voice gap-trim ≤0.4 s + outro cap 0.5 s; sign-safe margin + Kevin ≥25% frame-height pass/fail QA. 12 tests OK.

- **v1.11** (2026-12-15): mandatory Stage 6 `finalize.py` — measured mastering from original mix.wav (-14 LUFS ±0.5, -2.0 dBTP ceiling, AAC 256k), video stream copied, post-encode MP4 verification, auto-correction max 3 attempts, READY TO PUBLISH gate. 19 tests OK.
- **v1.12** (2026-12-15): hardening — SHA256 video-stream integrity failure, multi-point packet-timestamp sync + 0.25 s drift gate (container timing, not lip-sync), adaptive lowpass escalation, hard 3-attempt cap, existing `--out` refused. 25 tests OK.
- **v1.12.1** (2026-12-15): progressive lowpass only None→20k→18k→16k→14k, one step per attempt, stop on measured pass; scratch Church stopped at lp20k (-14.41 LUFS, TP -2.33 dBTP, READY TO PUBLISH). 26 tests OK. Not yet full-production validated.

Protected rules (unchanged): Kevin coral hoodie/mustard cap/red notebook, 2D cut-outs in 3D world, six acts, Gemini Puck voice, topic music + dense SFX, no fades, Kevin every act + named, InstaBox render, never post without Crist.
