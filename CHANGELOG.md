# Changelog

## 1.1.0 — 2026-12-27

What running a brain every day for five weeks taught us: it wrote good proposals and then waited, because each one needed its own answer; its search slipped while nobody compared it with last week; and a broken-off run looked like a day without news.

**Added**
- `scripts/brain check --save` and `--gate`: a change that loses an answer the search had is noticed and put back.
- `00_Brain/SYSTEM/LESSONS.md`: corrections as short rules with evidence, a limit of ten and an expiry.
- `00_Brain/SYSTEM/SEARCH_WORDS.md`: the words people use for a file.
- `00_Brain/SYSTEM/HANDOFF.md`: a one-page note so a fresh session can continue long work.
- `self_improvement` in `brain.config.json`: `propose` (default, as before) or `safe` (three small reversible kinds of change apply themselves behind the gate).
- One answer for a whole page of proposals: `all yes`, `all yes except 3, 5`, `all no`.

**Changed**
- The search lifts the file that owns a fact, read from `SYSTEM_OF_RECORDS.md`. Measured: `docs/SEARCH_AND_EMBEDDINGS.md`.
- Old versions of rule files under `00_Brain/SYSTEM/history/` count as archive.
- Daily run, version 2: a `started` line in the routine log; a source not read for three days is among the first three actions; dates instead of counters; bank totals by booking date; the released state of software read from `origin/main`.

**To update an older copy**
1. Take over `scripts/brain`, `tools/index/hybrid.py` and `tools/index/migrate.py`.
2. Add the three new files in `00_Brain/SYSTEM/`; merge the changes in `00_Brain/SCHEDULES/`, `AGENTS.md` and `IMPROVEMENTS.md` with your own wording.
3. `python3 tools/index/refresh.py --full`, then `scripts/brain check --save`.

## 1.0.0 — 2026-11-19

First public version, with the hybrid search and `scripts/brain find` added on 2026-11-20.
