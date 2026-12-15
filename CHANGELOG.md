# CHANGELOG — India Quant Model Track Record

All corrections are **forward-only**: a sealed artifact is never modified or deleted; a material
revision is sealed as a sibling and noted here. Gaps (a session sealed late) are explained here.

## 2026-08-21 — genesis

- Chain launched. Public repo created; this and every subsequent commit SSH-signed.
- **Sealed spec v1.0** (frozen; any change is a versioned entry here): Indian top-1000 long-only,
  proprietary multi-factor alpha (`alpha_v2_neut`), absolute-mode mean-variance construction with
  per-name cap 5%, position floor 1%, portfolio vol cap 16%, one-sided turnover cap 30% per
  rebalance, cash at 6%/yr, tcost 30 bps round-trip, monthly rebalance solved at the month's last
  session and executed T+2. Model code at `india_quant_model` git `0c0ebde0133d0a8b96f1e5ca7a31861e79319b7e`.
- **Historical shards stamped** (`_historical/`, label `historical-stamped-2026-08-21`): alpha, ledger and
  optimizer per-year 2011–2026-08-20. These prove existence as of 2026-08-21 only — the span (through 2026-08-20) predates this
  chain and its returns were known when sealed. NOT an out-of-sample record.
- The historical book-of-record was materialized by a daily walk engine reconciled against the
  measurement backtest to machine epsilon (max per-cell divergence 0.0) before sealing.
- **Live paper walk begins**: Rs 10 crore flat cash at 2026-08-21; first forward session 2026-08-24.
- Wayback captures of the repo and profile at genesis: profile https://web.archive.org/web/20260821082853/https://github.com/vivekiitv ; repo https://web.archive.org/web/20260821082932/https://github.com/vivekiitv/India_Quant_Model_Track_Record ; commits https://web.archive.org/web/20260821082959/https://github.com/vivekiitv/India_Quant_Model_Track_Record/commits/main.

## 2026-12-15 — disclosed restatement of the live paper walk; two upstream defects noted

Three defects found 2026-12-11/14, all in the FORWARD process; the historical record stamped at
genesis is unaffected. Per the rule above nothing sealed is modified: every `live/` and `alpha/`
shard on the chain stands as the record of what the process actually produced on that night. The
corrected series is sealed alongside, and this entry says exactly how the two differ.

### 1. The sealed paper walk (`live/top1000_long_only/{ledger,optimizer_output}`, 2026-08-24 → 2026-12-11) rebalanced DAILY

- **What happened.** The nightly driver built its data context over a 1–2 session window, so the
  "last session of the month" test returned *every* session as a month-end. The walk therefore
  re-solved and traded the full optimizer target every night: 54 rebalance sessions instead of 4,
  one-sided turnover 40–66% per session, cumulative transaction cost 3.18% (vs 0.44% under the
  sealed monthly spec), mean invested fraction 82%.
- **What was sealed.** `ledger/20260821 → 20261209` (75 shards) and `optimizer_output/20260902 →
  20261211` (55 shards) are that daily-rebalancing walk. Net return 2026-08-21 → 2026-12-09:
  **−6.49%**. It is NOT spec v1.0 and is not the strategy's track record; it is kept, immutable,
  because it is what was published. Two shards under the same tree are NOT from that walk and are
  noted so nobody reads the tree as one series: `ledger/20261210` was sealed on 2026-12-12 from the
  *regenerated* store below (the sealing job was not paused when the walk was), and
  `optimizer_output/20261211` is a daily-walk target that was never executed. The series-1 source
  store is frozen so every one of its shards still reproduces byte-for-byte (verified 75/75 + 55/55
  on 2026-12-15).
- **Correction.** Driver fixed (`india_quant_model` git `abdc58a`); the walk was regenerated from
  genesis (Rs 10 crore flat cash, 2026-08-21) on the SAME daily inputs with the monthly schedule:
  rebalances executed 2026-09-02, 10-05, 11-03, 12-02. Net return 2026-08-21 → 2026-12-09:
  **+3.08%** (→ 12-10: +2.44%). The regenerated series reproduces from the stored inputs to
  3.5e-8 per day. It is sealed as a sibling series, **`live/top1000_long_only/ledger_v2/` and
  `optimizer_output_v2/`** (2026-08-21 → 2026-12-10 sealed with this entry; daily from here), and
  the series-1 folders receive nothing further.
- **Not out-of-sample for its own span.** The regenerated 2026-08-21 → 2026-12-10 series was
  computed on 2026-12-11 with returns already known. It is a *restatement* of the paper book under
  the sealed spec, sealed late; the alpha inputs it used were sealed daily on the chain at the time
  (`alpha/` shards), which is the out-of-sample part. Treat it exactly as the genesis entry treats
  the historical shards. The forward `_v2` shards from 2026-12-15 on carry the full property again.

### 2. Alpha switched `alpha_v2_neut` → `alpha_v3_neut` on 2026-11-03 (spec change, undisclosed at the time)

- The traded book moved to a revised alpha (ownership-sleeve restructure) on 2026-11-03. The
  `alpha/` shards sealed from that date ARE v3, but spec v1.0 above says v2 and this log did not
  record the change. Recorded now: **spec v1.1 = v1.0 with `alpha_v3_neut` from 2026-11-03**; the
  regenerated walk in §1 solves on v2 before that date and v3 from it, which is what was traded.

### 3. Two upstream input defects, disclosed for completeness

- **Insider-filing feed frozen 2026-08-01 → 2026-10-19.** The staged insider-trading store stopped
  receiving new documents on 2026-08-01 (parse step never scheduled; fixed `4fd8b12`, 2026-10-19).
  The `alpha/` shards sealed 2026-08-21 → 2026-10-06 were computed with that stale input, and the
  model refused to build 2026-10-07 → 10-19 (the gap in the alpha chain on those dates; their shards
  were sealed 2026-10-20 after the repair). The production model has since recomputed those dates
  with the real filings, so the current alpha store does NOT reproduce the sealed shards: 31 of the
  77 sealed dates differ, rank correlation to the sealed values falling from 0.9995 (08-21) to 0.992
  (10-06), all of the change in the insider leaves. **The sealed shards stand** — they are what the
  model produced on each night.
  Sensitivity for the regenerated walk in §1, which solved on the *repaired* alpha for its 09-02 and
  10-05 rebalances: re-solving both on the sealed alpha (same book, same risk snapshot) changes the
  targets by Σ|Δw| 5.8% and 4.8%, 26/28 and 31/32 names in common; carried through the whole walk
  the net return 2026-08-21 → 2026-12-10 is +1.95% instead of +2.44% (**−0.49 pp**, of which
  −0.08 pp over the v2 period and the rest path-dependence through the turnover constraint after
  the v3 switch). Daily correlation of the two paths 0.9991.
- **Risk-model frontier snapshot built without style loadings, 2026-09 → 2026-12-11.** The nightly
  job built the risk model BEFORE the style factors, so the newest day's covariance snapshot — the
  one a rebalance solved on — had all six style exposures set to zero; the next night's rebuild
  silently repaired the file. Without style loadings the optimizer can only cut factor risk by
  holding cash, so every solve on a frontier snapshot was under-invested (~85% vs ~96% settled) and
  its reported 16% vol was really ~17%. This affected the daily-rebalancing walk in §1 (every night
  solved on the frontier file) and the live account's monthly rebalances 2026-09-01 → 11-30
  (estimated cost ~0.6 pp since 2026-08-18, ~1.3 pp in November). It does NOT affect the
  regenerated series in §1, which was built on the settled per-session snapshots (byte-identical
  to a rebuild under the fix on 233/234 sessions of 2026; the one difference is the frontier file
  itself), nor the historical backtest. Fixed `1638240` (2026-12-14): build order corrected, the
  loader refuses a session whose style coverage is below 50% rather than filling zeros, and the
  nightly refresh and verifier both fail on a frontier file without styles. First run under the
  fix 2026-12-14: styles present on ≥ 98.7% of names.

Model code at `india_quant_model` git `1638240` (risk fix) and the track-record commit that adds
the `_v2` kinds.
