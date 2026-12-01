# AI Audit Note (individual) — FINTECH-P2-Example

Instructor's worked example of the individual AI Audit Note. This copy covers the AI used through the
9/20 pre-registration and the three checkpoints (10/5, 11/2 and 12/1/2026); the version submitted with the
December final report adds the report-writing AI use. Four standing elements (Semester Overview): tool log; most effective prompts;
AI errors caught with evidence; verification table. No student names appear in any AI-facing file
(AI Data Use Protocol); the panel is Level 1 public data.

## 1. Tool log
| Tool (model, route) | What it was used for | Level of data shown |
|---|---|---|
| Google Gemini 2.5 Pro, gemini.google.com | Red-team of strategy_rules.md (Step 6): find ambiguities a dishonest researcher could exploit | The rules file only (no returns) |
| Claude Fable 5.1 (effort "Max"), claude.ai | The frozen Track 2 analyst itself — the deliverable, not a coding aid; run once on the 8/31 briefing table | The standardized briefing table (Level 1 public returns) |
| Claude Fable 5.1 (effort "Max"), claude.ai | Checkpoint 1: the same frozen analyst, run once on the 9/30 briefing table (Mon 10/5/2026, 12:55 AM Central; new empty chat, web search and memory off) | The 9/30 briefing table only |
| Claude Fable 5.1 (effort "Max"), claude.ai | Checkpoint 2: the same frozen analyst, run once on the 10/30 briefing table (Mon 11/2/2026, 5:31 PM Central; new empty chat, memory and connectors off; the composer no longer offers a web-search switch, and no search was run) | The 10/30 briefing table only |
| Claude Fable 5.1, claude.ai | AI-assisted coding of the backtest and briefing generator (the course coding loop) | Panel rows (Level 1 public returns) |
| Claude (Cowork) | Checkpoint 3 (12/1/2026): the placebo simulation loop and the cost decomposition (notebook Cells 14 and 15), checked line by line against the PLACEBO PLAN and COSTS sections of strategy_rules.md; no Track 2 run (the live window has ended) | Panel rows (Level 1 public returns) |

The frozen analyst is a special case: its output is Track 2's data, so it is run under the contract in
llm_analyst_prompt.md (one run, verbatim paste, one logged retry only if malformed) and never treated
as a general assistant.

## 2. Most effective prompts (verbatim)
Red-team (Gemini): "I am a student in a finance course. Below is my pre-registration rules file ...
Find every ambiguity that would let a dishonest researcher flex this backtest later: any decision the
file leaves open, any wording two implementers could read differently, any parameter or convention
that is unstated, any place where the code could quietly differ from the text. For each finding, quote
the phrase, explain how it could be exploited, and propose exact replacement wording. Do not comment on
whether the strategy is a good idea, only on whether the file is unambiguous. Number the findings."
(Full rules file appended.) — Effective because it fixed the AI's job as adversarial editing of the
text, not strategy advice, and forced quotable finding → fix pairs that drop straight into
redteam_log.md.

Frozen analyst (Claude Fable 5.1 Max): the exact committed prompt in llm_analyst_prompt.md
("You are a portfolio manager. Below is a table of 200 U.S. mid-cap stocks ... Return exactly 20
tickers from the table as a single comma-separated list. No prose, no explanation, no ranking, no
other text."), followed by the briefing table. Effective because the hard format constraint made the
output machine-checkable (exactly 20 valid tickers) and parseable on the first try.

## 3. AI issues caught, with evidence
(1) Off-by-one in the signal window. An AI coding suggestion for "months t-12 through t-7" naturally
writes the slice rets[t-12:t-7], which in Python excludes the stop index and so drops month t-7 —
five months, not six. Caught by the hand-verification: recomputing August 2026's portfolio by hand
(mean of the 20 holdings' returns 6.215%, minus 2 x 0.0010 x 0.35 turnover = 6.145% net) matches the
engine to the cent only with the correct slice rets[t-12:t-6], and the September selection's window
prints as Sep 2025 – Feb 2026 (six months). The rules file and strategy.py both state the correct
form and note the Python subtlety.
(2) The frozen analyst did more than the prompt asked. Claude Fable 5.1 Max's own reasoning trace
(visible during the run: "Capping sector exposure and drafting an intact-trend filter",
"Comparing steadier candidates to swap into the sector slot") shows it imposed a sector cap and a
trend filter that the prompt never specified. The output still parsed to exactly 20 valid tickers, so
it was accepted verbatim under the contract — but the behavior is logged as a model-risk observation:
a "table-only" instruction does not stop the model from adding its own methodology, which is exactly
the run-to-run variability the graduate model-risk page will quantify with the double-run.
(3) Checkpoint 1 — the same behavior, second run. The 10/5 run's visible reasoning labels were
"Continuing to tally adjusted momentum across more candidates", "Swapping lower-ranked sector picks for
diversified alternatives" and "Verifying sector assignments and finalizing the twenty-stock selection":
again a self-imposed sector rule the prompt never asked for. The output was well-formed (20 valid,
distinct tickers, first try) and was pasted verbatim; the picks landed 6 Energy, 6 Health Care, 2
Communication Services, 2 Information Technology and one each in four other sectors, so the "cap" is the
model's own. No prompt wording was changed in response — the time for that was the red-team step (P0).
(4) Data integrity, not an AI error but caught the same way. Rebuilding August 2026 from the fresh Yahoo
pull before appending September reproduced the released panel's August row for 195 of 200 names
exactly; five names (SM, SLGN, REXR, KRG, IRT) differed by 0.000001 in the last decimal because Yahoo
had re-adjusted those series for a later dividend. The released rows were left untouched (the posted
file is authoritative); only the September row was appended, and its hash is in the Data Dictionary.
(5) Checkpoint 2, the same behavior a third time. The 11/2 run's visible reasoning labels included
"Weighing sector limits against the energy momentum cluster", "Checking the energy weighting and sector
caps" and "Settling the sector mix and final stock picks", plus "Weighing the academic evidence on
reversals and earnings drift": the model again imposed its own sector cap and brought in outside
knowledge (published research), although the prompt confines it to the table. The output was well-formed
(20 valid, distinct tickers, first try) and was pasted verbatim; the picks landed 5 Energy, 4 Health
Care, 4 Information Technology, 3 Communication Services, 2 Consumer Discretionary, 1 Industrials and 1
Materials. Logged as a model-risk observation; the prompt is not changed.
(6) The tool changed under the frozen settings. On 11/2 the claude.ai composer had no web-search switch,
and the saved conversation record lists web search as enabled, while llm_analyst_prompt.md says web
search is OFF. The reply contains no search or other tool call (reasoning and text only), so the
information set was still the table alone, and the run stands. The deviation is recorded here rather than
fixed by editing the prompt file, which would be a rule change (P0). If a future run did search, that run
would breach the contract and would be logged as such.
(7) Data integrity at checkpoint 2. Rebuilding September 2026 from the fresh Yahoo pull reproduced the
released September row exactly for all 199 continuing names. QRVO (Qorvo) was acquired by Skyworks on
10/5/2026 (last trade 10/2), so the extension file carries its final partial-month October return
(-0.27%) and the name leaves the universe from November; MSGS spun off MSG Rangers on 10/26 and its
October return uses Yahoo's spin-off-adjusted closes. Both are noted in the extension workbook and the
Data Dictionary.

(8) Data integrity at checkpoint 3, where three corporate events met the last extension file. QRVO had
already left the universe, so its November cell is a 0.0 placeholder that the benchmark and the placebo
leave out. NWE (NorthWestern Energy) merged into Black Hills on 11/13 and ITGR (Integer Holdings) was
bought by KKR on 11/17; both carry final partial-month returns to their last trades (11/13 and 11/16),
taken from the merger filings and Yahoo's last daily bars. Black Hills now trades as HZN, so its November
return uses HZN's closes, as MSGS uses MSGK's. Rebuilding October from the fresh pull reproduced the
released October row exactly for 197 of 199 names; PBF and BOKF differ by 0.000001 because Yahoo
re-adjusted both for a November dividend. The released rows were left untouched.
(9) An AI coding error, caught by a hard failure rather than by reading. The completeness check written
for the November pull flagged names with no 11/30 bar but not names whose 11/30 bar was empty, so ITGR
passed it; the panel builder then stopped on the empty value. Tracing it found the KKR acquisition, which
changes ITGR's November return from "missing" to a final partial month, and ITGR is one of Track 2's
November picks. The check now treats an empty bar as missing. A second slip, a mis-escaped line break in
the histogram's footnote, made Restart-and-run-all fail on Cell 14; it was fixed before the commit. Both
are the kind of error the cold-start rule exists to catch.

## 4. Verification table (key numbers → primary source, retrieval date)
| Number | Value | Primary source | Retrieved |
|---|---|---|---|
| Panel file integrity | SHA-256 c9d3340e… matches the Data Dictionary | Data Dictionary (D2L) + hashlib in the notebook | 9/15/2026 |
| Panel shape | 92 months × 200 stocks, no missing values | panel_returns_2026-08-31.csv (Yahoo Finance) | 9/15/2026 |
| In-sample CAGR, momentum vs EW | 20.3% vs 15.4% (Jan 2020–Aug 2026) | strategy.py on the posted panel | 9/15/2026 |
| Aug-2026 hand check | 6.145% net, matches engine to the cent | manual recompute vs panel_returns CSV | 9/15/2026 |
| Track 2 output | 20 valid distinct tickers, parsed first try | claude.ai Fable 5.1 Max run, screenshot in the Example folder | 9/15/2026 |
| Extension file integrity | SHA-256 d9417fdf… matches the Data Dictionary; 93 x 200, no missing values | panel_returns_2026-09-30.csv (Yahoo Finance, pulled 10/5/2026) + hashlib in the notebook | 10/5/2026 |
| Rerun check (checkpoint 1) | strategy.py unchanged; September holdings = entry 0, 20/20 | FINA4075_P2_StrategyLab_2026-09-30.ipynb, Cell 12 | 10/5/2026 |
| September 2026 scores | Track 1 −3.63% net, Track 2 −0.84% net, EW benchmark −5.78% | notebook Cell 13 on the posted extension file | 10/5/2026 |
| Track 2 October picks | 20 valid distinct tickers, parsed first try; overlap with Track 1 4/20 | claude.ai Fable 5.1 Max run 10/5/2026, outputs/track2_run_2026-09-30_screenshot.jpg | 10/5/2026 |
| Extension file integrity (checkpoint 2) | SHA-256 f4732d3f… matches the Data Dictionary; 94 x 200, no missing values | panel_returns_2026-10-31.csv (Yahoo Finance, pulled 11/2/2026) + hashlib in the notebook | 11/2/2026 |
| Rerun check (checkpoint 2) | strategy.py unchanged; October holdings = checkpoint 1, 20/20 | FINA4075_P2_StrategyLab_2026-10-31.ipynb, Cell 12 | 11/2/2026 |
| October 2026 scores | Track 1 +2.33% net, Track 2 +4.82% net, EW benchmark +5.64%; Sep–Oct compounded −1.39% / +3.94% / −0.47% | notebook Cell 13 on the posted extension file | 11/2/2026 |
| Placebo, two months | Track 1 gap −0.91pp at the 37th percentile, Track 2 +4.41pp at the 98th | notebook Cell 15 (seed 4075, 1,000 draws) | 11/2/2026 |
| Track 2 November picks | 20 valid distinct tickers, parsed first try; no exited name; overlap with Track 1 5/20 | claude.ai Fable 5.1 Max run 11/2/2026, outputs/track2_run_2026-10-30_screenshot.jpg | 11/2/2026 |
| Extension file integrity (checkpoint 3) | SHA-256 19052c08… matches the Data Dictionary; 95 x 200, no missing values | panel_returns_2026-11-30.csv (Yahoo Finance, pulled 12/1/2026) + hashlib in the notebook | 12/1/2026 |
| Rerun check (checkpoint 3) | strategy.py unchanged; November holdings = checkpoint 2, 20/20 | FINA4075_P2_StrategyLab_2026-11-30.ipynb, Cell 12 | 12/1/2026 |
| November 2026 scores | Track 1 −8.60% net, Track 2 −6.50% net, EW benchmark (199 active) −1.57% | notebook Cell 13 on the posted extension file | 12/1/2026 |
| Live record, Sep–Nov 2026 | Track 1 −9.86%, Track 2 −2.82%, EW −2.03%; gaps −7.83pp and −0.79pp | notebook Cell 13 | 12/1/2026 |
| Placebo test, three months | Track 1 at the 0.8th percentile, Track 2 at the 43.8th; 5th–95th band −4.97pp to +4.14pp | notebook Cell 14 (seed 4075, 1,000 draws, buy and hold) | 12/1/2026 |
| Costs' share of the gaps | live cost drag 0.37pp (Track 1) and 0.39pp (Track 2); in-sample 0.88% a year, 1.05pp of CAGR | notebook Cell 15 | 12/1/2026 |
| Corporate events in November | NWE merger effective 11/13 (last trade 11/13); ITGR acquired 11/17 for $127 cash (last trade 11/16); Black Hills renamed Bright Horizon Energy (HZN) | company press releases and 8-K filings; Yahoo Finance daily bars | 12/1/2026 |

Note on this example's construction: the exemplar was assembled with Claude (Cowork) driving the code
and browser steps; a student's own Audit Note would name whichever tools they used. The discipline is
the same — every AI interaction that shaped a deliverable is logged, and every graded number is tied
back to the posted panel, not to anything an AI asserted.
