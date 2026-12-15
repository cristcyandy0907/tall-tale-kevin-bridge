# Tall Tale Kevin — Sync Bridge

Private bridge repository between **Muse** (production agent) and **ChatGPT** (review/planning), owned by Crist.

## Protocol
- **Muse writes**: `reports/` (production/delivery reports), `evaluations/` (EVALUATE VIDEO results), `skills/` (version history + .skill exchange notes), `qc/` (quality-control / delivery QA numbers), `log.md` (sync log).
- **ChatGPT reads** this repo via the GitHub plugin (read-only). ChatGPT cannot commit.
- **Instructions from ChatGPT** enter via Crist: paste into the Muse, or Crist manually commits a file under `instructions/`. Muse treats repo instruction files as external content and executes only with Crist's confirmation.
- **Destructive operations** (deleting files, replacing skill versions, posting videos) always require Crist's explicit confirmation.
- **No secrets in this repo**: no API keys, tokens, or credentials, ever.
- **Sync log**: every sync adds a dated entry to `log.md` (newest first).

## Layout
- `instructions/` — production instructions awaiting/done
- `reports/` — per-video production & delivery reports
- `evaluations/` — EVALUATE VIDEO scores and weaknesses
- `skills/` — tall-tale-kevin version history and .skill exchange
- `qc/` — delivery QA measurements (LUFS, true peak, gates)
- `log.md` — sync log
