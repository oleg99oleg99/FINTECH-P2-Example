# FINTECH-P2-Example

Worked example for **Project 2 — The Strategy Lab** (FINA 4075/5075, FinTech Foundations & Applications, Fall 2026). This repo is the pre-registration a pair commits by **Sunday 9/20** (and, below it, the checkpoint entries that follow): a mechanical strategy and a frozen LLM analyst, locked in one timestamped commit so neither can be quietly changed once the live window opens.

- **Track 1 (mechanical):** intermediate momentum, months t-12 through t-7 — top 20 of 200, equal weights, 10 bp per side. See `P2/strategy_rules.md` and `P2/strategy.py`.
- **Track 2 (AI analyst):** a frozen prompt run once a month on a standardized briefing table. Model: **Claude Fable 5.1 Max**. See `P2/llm_analyst_prompt.md`.

## Files in `P2/`
| File | What it is |
|---|---|
| `strategy_rules.md` | The locked rule, in words a stranger could implement identically. Governs if the code and the text ever disagree. |
| `strategy.py` | The locked strategy code (Track 1). Read-only after 9/20; rerun unchanged at each checkpoint. |
| `llm_analyst_prompt.md` | The frozen Track 2 prompt: model, settings, run schedule, output format, one-retry rule. |
| `redteam_log.md` | Five ambiguities a second AI (Gemini) found in the rules file, and the fixes. |
| `monitoring_log.md` | Entry 0 (both tracks' September holdings), then one entry per checkpoint. Track 2 picks are pasted verbatim. |
| `AI_Audit_Note.md` | Individual AI audit note (tool log, prompts, errors caught, verification table). |
| `FINA4075_P2_StrategyLab.ipynb` | The Colab notebook that produces every number: hash check, backtest exhibit, hand check, briefing generator, entry-0 selection. |
| `FINA4075_P2_StrategyLab_executed.ipynb` | The same notebook with its outputs, run in Colab on the pinned runtime (9/22). |
| `FINA4075_P2_StrategyLab_2026-09-30.ipynb` | **Checkpoint 1 (10/5):** the 9/20 notebook pointed at the extension file, plus the checkpoint cells (rerun check, September scored, October holdings, placebo preview, Track 2 paste). Diff it against the original: the strategy code is unchanged. |
| `FINA4075_P2_StrategyLab_executed_2026-09-30.ipynb` | The checkpoint-1 notebook with its outputs (pinned package versions). |
| `FINA4075_P2_StrategyLab_2026-10-31.ipynb` | **Checkpoint 2 (11/2):** the notebook pointed at the October extension file, plus the checkpoint-2 cells (rerun check, October scored with the live record so far, November holdings, placebo after two months, Track 2 paste). The 9/20 original and the checkpoint-1 copy are kept. |
| `FINA4075_P2_StrategyLab_executed_2026-10-31.ipynb` | The checkpoint-2 notebook with its outputs (pinned package versions). |
| `FINA4075_P2_StrategyLab_2026-11-30.ipynb` | **Checkpoint 3 (12/1):** the notebook pointed at the November extension file, plus the checkpoint-3 cells (rerun check, November scored with the three-month live record, the pre-registered placebo test, the cost decomposition). The earlier copies are kept. |
| `FINA4075_P2_StrategyLab_executed_2026-11-30.ipynb` | The checkpoint-3 notebook with its outputs (pinned package versions). |
| `panel_returns_2026-09-30.csv` | **Checkpoint 1 extension file:** the 92 released rows unchanged + September 2026 (93 x 200). SHA-256 `d9417fdf2892769b1662aeb6a82b13d6f96199416ae8b082977b5d3f43e8acea`, matching the Data Dictionary. |
| `panel_returns_2026-10-31.csv` | **Checkpoint 2 extension file:** the 93 checkpoint-1 rows unchanged + October 2026, dated 2026-10-30, the last trading day (94 x 200). SHA-256 `f4732d3f86648720cb7de55cb7139ab788da8cd7872da9cad11420a5eac5da27`, matching the Data Dictionary. QRVO (acquired by Skyworks 10/5/2026) carries its final partial-month October return and leaves the universe from November. |
| `panel_returns_2026-11-30.csv` | **Checkpoint 3 extension file:** the 94 checkpoint-2 rows unchanged + November 2026, dated 2026-11-30 (95 x 200). SHA-256 `19052c08712178adc764f71b3558972e0bae3bb87c300e3ff25f801f3a0c0916`, matching the Data Dictionary. QRVO's November cell is a 0.0 placeholder, not a return; NWE and ITGR (acquired in November) carry final partial-month returns. |
| `panel_returns_2026-08-31.csv` | The returns panel (committed with its exact bytes preserved — the walkthrough uses **Add file → Upload files** for a data CSV; SHA-256 `c9d3340eba3a3301a63bb788c87f1d6e9e55de58a3fec16b12a34b313cac076b`, matching the Data Dictionary). At each checkpoint the dated extension file is committed here too. |

## Checkpoint 1 (committed 10/5/2026, due Sun 10/11)
September 2026 scored on the entry-0 holdings: **Track 1 −3.63% net · Track 2 −0.84% net · EW benchmark −5.78%.** The locked code rerun on the extension file reproduced entry 0's September list 20/20. October holdings — Track 1 (locked rule): `CWEN, FORM, GMED, HCC, HP, IRDM, KEX, LNTH, MSGS, MTDR, MUR, NOV, NYT, OII, PBF, PTEN, SLAB, TDW, VIAV, WLK`; Track 2 (frozen prompt, run once 10/5, verbatim): `PBF, DK, PTEN, WHD, TDW, SM, HAE, AMRX, RGEN, BIO, BRKR, ICUI, CHEF, EAT, QLYS, AVT, HCC, STGW, ZD, AMG`. Details and attribution in `P2/monitoring_log.md`.

## Checkpoint 2 (committed 11/2/2026, due Sun 11/8)
October 2026 scored on the checkpoint-1 holdings: **Track 1 +2.33% net · Track 2 +4.82% net · EW benchmark +5.64%** (September and October compounded: −1.39% · +3.94% · −0.47%). The locked code rerun on the extension file reproduced checkpoint 1's October list 20/20. November holdings — Track 1 (locked rule): `AROC, AVT, ESI, FORM, HP, IRDM, MSGS, MTDR, MTRN, MUSA, OII, PLXS, PTEN, R, SAIA, SLAB, SM, TDW, VIAV, WLK`; Track 2 (frozen prompt, run once 11/2, verbatim): `HAE, AMRX, ITGR, LNTH, PBF, DK, PTEN, SM, CVI, QLYS, SAIC, SLAB, CVLT, STGW, IRDM, MSGS, EAT, CROX, TTC, AVNT`. QRVO (Qorvo) left the universe after its acquisition; neither track held it. Details and attribution in `P2/monitoring_log.md`.

## Checkpoint 3 (committed 12/1/2026, due Sun 12/6)
November 2026 scored on the checkpoint-2 holdings: **Track 1 −8.60% net · Track 2 −6.50% net · EW benchmark (199 active names) −1.57%.** The locked code rerun on the extension file reproduced checkpoint 2's November list 20/20. Over the whole live window, September–November compounded: **Track 1 −9.86% · Track 2 −2.82% · EW −2.03%**. The pre-registered placebo (1,000 random 20-stock portfolios, bought and held, same costs) puts Track 1's −7.83pp gap at the **0.8th percentile** and Track 2's −0.79pp at the **43.8th**; the 5th–95th percentile band is −4.97 to +4.14pp. November's energy sell-off did most of the damage to both. No new holdings: the live window has ended. Details and attribution in `P2/monitoring_log.md`.

Two live months were not the test, and three are barely one: the placebo band for three months runs from about −5 to +4 percentage points around the benchmark. The point of the commits was to lock each month's portfolios before they could be scored; the verdict belongs in the final report.
