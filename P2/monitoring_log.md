# monitoring_log.md — FINTECH-P2-Example

Paper-trading log for Project 2, The Strategy Lab (FINA 4075/5075, Fall 2026).
Track 1 = intermediate momentum, months t-12..t-7, top 20 EW, 10 bp/side (strategy_rules.md).
Track 2 = frozen prompt on Claude Fable 5.1 Max (llm_analyst_prompt.md).
One entry is committed with the pre-registration (entry 0) and one at each checkpoint. Track 2 picks
are pasted exactly as the model returned them; the log is Track 2's chain of custody.

================================================================================
ENTRY 0 — committed in the pre-registration commit (target: Sun 9/20/2026)
================================================================================
Data through 8/31/2026 (the released panel, panel_returns_2026-08-31.csv,
SHA-256 c9d3340eba3a3301a63bb788c87f1d6e9e55de58a3fec16b12a34b313cac076b).
Both tracks' September 2026 holdings are chosen from data through August 2026; neither is scored yet.
September is scored at checkpoint 1 (after the 9/30 extension file posts).

TRACK 1 (locked rule) — September 2026 holdings, 20 names, equal weight.
Selected by strategy.py from the released panel; signal window Sep 2025 – Feb 2026 (rows 80–85).
Alphabetical:
AMRX, AROC, BTU, CNX, DY, FLS, FORM, FRPT, GMED, HP, IONS, LUMN, MSGS, MTRN, NOV, OII, PSMT, PTEN, SLAB, VIAV

TRACK 2 (frozen prompt) — run once on the 8/31/2026 briefing table.
Model: Claude Fable 5.1 (effort "Max"), claude.ai, new empty chat, no tools/web/connectors, no files
beyond the pasted table. Run: 9/15/2026 (this instructor example was assembled 9/15; in a student
submission the run happens once in the 9/10–9/20 window and is committed by 9/20). Output parsed on
the first try (exactly 20 valid, distinct tickers; no prose); no retry needed. September picks pasted
verbatim, in the model's order:
PBF, DK, OII, PTEN, AMRX, HAE, LNTH, CHEF, PSMT, MSGS, STGW, CNK, ZD, MTRN, ASH, EAT, ETSY, AMG, AVT, SLAB

Overlap of the two September lists: 7 of 20 (AMRX, MSGS, MTRN, OII, PSMT, PTEN, SLAB). The frozen
analyst leaned harder into the strongest recent movers (energy and refiners — PBF, DK, OII, PTEN — and
high-3-month names like CHEF, EAT, ETSY) than the intermediate-momentum rule, which by construction
ignores the last six months; the divergence is itself a finding to revisit once the live months score.

Nothing is concluded from entry 0: three live months have not happened. The purpose of entry 0 is to
lock both portfolios under the commit hash before the evaluation window opens.

--------------------------------------------------------------------------------
CHECKPOINT 1 — committed Mon 10/5/2026 (due Sun 10/11/2026) — pre-registration commit 293cd99 quoted
--------------------------------------------------------------------------------
(293cd99 is the commit that locked the rules, code, prompt, red-team log and entry 0 on 9/15; the panel
file was added in 111e4f8 and the last pre-deadline commit is 0e9a61c. A student pair quotes its single
9/20 hash here.)

New month added: September 2026. Extension file panel_returns_2026-09-30.csv — 93 rows, the 92 released
rows unchanged plus 2026-09-30; posted 10/5/2026; SHA-256
d9417fdf2892769b1662aeb6a82b13d6f96199416ae8b082977b5d3f43e8acea (matches the Data Dictionary) —
committed with this entry. Rerun the same day the file posted.

1. Rerun check. strategy.py is byte-identical to the 9/20 commit. Run unchanged on the extended panel, it
   selects the same September 2026 portfolio as entry 0: 20/20 names match (window Sep 2025 – Feb 2026,
   rows 80–85). Code and data vintage are intact.

2. Entry-0 holdings scored on September 2026 (equal weights; the first live month counts as a full
   purchase for both tracks, cost = 2 x 0.0010 x 1.0 = 0.20%; benchmark = equal-weighted panel, no costs):
   Mechanical (Track 1): gross -3.43%, net -3.63%, gap vs benchmark +2.15pp  |  LLM (Track 2): gross
   -0.64%, net -0.84%, gap vs benchmark +4.94pp  |  Benchmark (EW, 200 names): -5.78% (month).
   Biggest movers inside the lists: FORM +48.4%, VIAV +15.5%, AMRX +15.3%, MTRN +14.2% up; IONS -26.0%,
   BTU -17.9%, FRPT -17.6%, OII -15.7%, EAT -15.3%, HP -14.8% down.

3. October 2026 holdings, chosen from data through 9/30/2026:
   TRACK 1 (locked rule) — signal window Oct 2025 – Mar 2026 (rows 81–86); 20 names, equal weight,
   alphabetical:
   CWEN, FORM, GMED, HCC, HP, IRDM, KEX, LNTH, MSGS, MTDR, MUR, NOV, NYT, OII, PBF, PTEN, SLAB, TDW, VIAV, WLK
   11 of 20 names replaced versus September (October one-way turnover 0.55; cost 0.11%, charged when
   October is scored). Dropped: AMRX, AROC, BTU, CNX, DY, FLS, FRPT, IONS, LUMN, MTRN, PSMT.
   TRACK 2 (frozen prompt) — run once on the 9/30/2026 briefing table: Mon 10/5/2026, 12:55 AM Central.
   Claude Fable 5.1 (effort "Max"), claude.ai, new empty chat, web search and memory off, no files beyond
   the pasted table; the message was the committed prompt, one blank line, the table unedited. Output
   parsed on the first try (exactly 20 valid, distinct tickers; no prose); no retry. October picks pasted
   verbatim, in the model's order:
   PBF, DK, PTEN, WHD, TDW, SM, HAE, AMRX, RGEN, BIO, BRKR, ICUI, CHEF, EAT, QLYS, AVT, HCC, STGW, ZD, AMG
   Overlap of the two October lists: 4 of 20 (HCC, PBF, PTEN, TDW).

4. Attribution. Both tracks beat the equal-weighted panel in a month when the panel itself fell 5.8%,
   and the frozen analyst beat the rule. The rule's energy names (BTU, CNX, HP, NOV, OII, PTEN) led its
   losses while FORM, VIAV, AMRX and MTRN offset most of them; the analyst had skipped the coal and gas
   names, held AMRX, MTRN and AVT, and its refiners (PBF, DK) held up. Run on September alone, the
   pre-registered placebo (1,000 random 20-stock portfolios, same costs) puts Track 1's +2.15pp at the
   90th percentile and Track 2's +4.94pp at the 99.6th — an unusual month for the analyst, but the 5th to
   95th percentile band of one-month gaps is -2.8pp to +3.1pp, so one month distinguishes nothing; the
   three-month test in December is the evidence, and nothing in the rules, the code or the prompt changes.

--------------------------------------------------------------------------------
CHECKPOINT 2 — committed Mon 11/2/2026 (due Sun 11/8/2026) — pre-registration commit 293cd99 quoted
--------------------------------------------------------------------------------
(293cd99 is the commit that locked the rules, code, prompt, red-team log and entry 0 on 9/15. A student
pair quotes its single 9/20 hash here.)

New month added: October 2026. Extension file panel_returns_2026-10-31.csv: 94 rows, the 93 rows of the
checkpoint-1 file unchanged plus October 2026, dated 2026-10-30 (the last trading day; 10/31 was a
Saturday); posted 11/2/2026; SHA-256
f4732d3f86648720cb7de55cb7139ab788da8cd7872da9cad11420a5eac5da27 (matches the Data Dictionary),
committed with this entry. Rerun the same day the file posted.
Universe change: QRVO (Qorvo) was acquired by Skyworks (merger closed 10/5/2026, last trade 10/2). The
file carries its final partial-month October return (-0.27%), so it counts in October's benchmark, and
it leaves the universe from November (Data Dictionary, Section 4). Neither track held it.

1. Rerun check. strategy.py is byte-identical to the 9/20 commit. Run unchanged on the extended panel, it
   selects the same October 2026 portfolio as checkpoint 1: 20/20 names match (window Oct 2025 - Mar 2026,
   rows 81-86). Code and data vintage are intact.

2. Checkpoint-1 holdings scored on October 2026 (equal weights; cost = 2 x 0.0010 x turnover versus the
   September portfolio; benchmark = equal-weighted panel, no costs):
   Mechanical (Track 1): gross +2.44%, turnover 0.55, cost 0.11%, net +2.33%, gap vs benchmark -3.31pp
   LLM (Track 2): gross +4.91%, turnover 0.45, cost 0.09%, net +4.82%, gap vs benchmark -0.82pp
   Benchmark (EW, 200 names): +5.64% (month).
   Live record so far, September and October compounded: Track 1 -1.39% (gap -0.91pp)  |  Track 2 +3.94%
   (gap +4.41pp)  |  Benchmark -0.47%.
   Biggest movers inside the lists: STGW +28.6%, PTEN +22.0%, QLYS +19.7%, SM +19.5%, MUR +18.7%,
   MTDR +18.0% up; FORM -41.4%, VIAV -28.6%, BRKR -11.9%, AVT -11.8%, RGEN -8.0% down.

3. November 2026 holdings, chosen from data through 10/30/2026:
   TRACK 1 (locked rule): signal window Nov 2025 - Apr 2026 (rows 82-87); 20 names, equal weight,
   alphabetical:
   AROC, AVT, ESI, FORM, HP, IRDM, MSGS, MTDR, MTRN, MUSA, OII, PLXS, PTEN, R, SAIA, SLAB, SM, TDW, VIAV, WLK
   9 of 20 names replaced versus October (November one-way turnover 0.45; cost 0.09%, charged when
   November is scored). Dropped: CWEN, GMED, HCC, KEX, LNTH, MUR, NOV, NYT, PBF. QRVO ranks 135th on the
   signal, so its exit does not touch this list.
   TRACK 2 (frozen prompt): run once on the 10/30/2026 briefing table, Mon 11/2/2026, 5:31 PM Central.
   Claude Fable 5.1 (effort "Max"), claude.ai, new empty chat, memory and connectors off, no files beyond
   the pasted table; the message was the committed prompt, one blank line, the table unedited (all 200
   rows, QRVO included). The claude.ai composer no longer has a web-search switch; the reply shows no
   search or other tool call. Output parsed on the first try (exactly 20 valid, distinct tickers; no
   prose); no retry. November picks pasted verbatim, in the model's order:
   HAE, AMRX, ITGR, LNTH, PBF, DK, PTEN, SM, CVI, QLYS, SAIC, SLAB, CVLT, STGW, IRDM, MSGS, EAT, CROX, TTC, AVNT
   No exited name picked. 11 of 20 names replaced versus October (turnover 0.55; cost 0.11%, charged in
   November). Overlap of the two November lists: 5 of 20 (IRDM, MSGS, PTEN, SLAB, SM).

4. Attribution. October reversed September: the panel rose 5.6% and both tracks trailed it. The rule's
   two best September names, FORM and VIAV, fell 41% and 29% and cost it 4.1 points against the
   benchmark, more than its whole 3.3-point gap; PTEN, MUR, MTDR and HP added back 2.6 points. The
   analyst's winners and losers nearly cancelled (STGW, PTEN, QLYS and SM +3.4 points; BRKR, AVT, RGEN and
   CHEF -3.1 points). Two months in, the pre-registered placebo (the same 1,000 draws, bought and held,
   same costs) puts Track 1's -0.91pp at the 37th percentile and Track 2's +4.41pp at the 98th; the 5th to
   95th percentile band of two-month gaps is -3.9pp to +3.5pp. The analyst's lead is unusual but rests on
   two months; the three-month test in December is the evidence, and nothing in the rules, the code or
   the prompt changes.

--------------------------------------------------------------------------------
CHECKPOINT 3 — committed Tue 12/1/2026 (due Sun 12/6/2026) — pre-registration commit 293cd99 quoted
--------------------------------------------------------------------------------
(293cd99 is the commit that locked the rules, code, prompt, red-team log and entry 0 on 9/15. A student
pair quotes its single 9/20 hash here.)

New month added: November 2026. Extension file panel_returns_2026-11-30.csv: 95 rows, the 94 rows of the
checkpoint-2 file unchanged plus November 2026, dated 2026-11-30; posted 12/1/2026; SHA-256
19052c08712178adc764f71b3558972e0bae3bb87c300e3ff25f801f3a0c0916 (matches the Data Dictionary),
committed with this entry. Rerun the same day the file posted.
Universe changes: QRVO left the universe in November. Its November cell is a 0.0 placeholder, not a
return, so it is left out of November's benchmark (199 active names) and out of the placebo's November
holdings. Two more names were acquired during November and carry final partial-month returns: NWE
(merged into Black Hills, effective 11/13; last trade 11/13; +6.39%) and ITGR (bought by KKR for $127 a
share in cash; last trade 11/16; +0.30%). Both count in November and leave the universe from December,
after the live window. Black Hills now trades as Bright Horizon Energy (HZN); its BKH column uses HZN's
closes, as the MSGS column uses MSGK's. The frozen analyst held ITGR in November, so its partial month
counts in that track's score; neither track held QRVO or NWE.

1. Rerun check. strategy.py is byte-identical to the 9/20 commit. Run unchanged on the extended panel, it
   selects the same November 2026 portfolio as checkpoint 2: 20/20 names match (window Nov 2025 - Apr 2026,
   rows 82-87). Code and data vintage are intact.

2. Checkpoint-2 holdings scored on November 2026 (equal weights; cost = 2 x 0.0010 x turnover versus the
   October portfolio; benchmark = equal-weighted average of the 199 active names, no costs). The two
   portfolios scored, both recorded at checkpoint 2 before November began:
   TRACK 1 (locked rule), alphabetical:
   AROC, AVT, ESI, FORM, HP, IRDM, MSGS, MTDR, MTRN, MUSA, OII, PLXS, PTEN, R, SAIA, SLAB, SM, TDW, VIAV, WLK
   TRACK 2 (frozen prompt, run once 11/2/2026, 5:31 PM Central), verbatim, in the model's order:
   HAE, AMRX, ITGR, LNTH, PBF, DK, PTEN, SM, CVI, QLYS, SAIC, SLAB, CVLT, STGW, IRDM, MSGS, EAT, CROX, TTC, AVNT
   Mechanical (Track 1): gross -8.51%, turnover 0.45, cost 0.09%, net -8.60%, gap vs benchmark -7.03pp
   LLM (Track 2): gross -6.39%, turnover 0.55, cost 0.11%, net -6.50%, gap vs benchmark -4.93pp
   Benchmark (EW, 199 active names): -1.57% (month).
   Live record, September-November compounded (the three-way comparison): Track 1 -9.86% (gap -7.83pp)
   | Track 2 -2.82% (gap -0.79pp) | Benchmark -2.03%.
   Biggest movers inside the lists: CVI -46.5%, SM -26.7%, DK -26.1%, PBF -23.9%, PTEN -20.2%,
   MTDR -18.5%, OII -15.8% down; STGW +9.1%, CROX +6.9%, AVNT +6.6% up.

3. No new holdings. The live window ends with November: no December portfolio is chosen for either track,
   and the frozen prompt is not run (llm_analyst_prompt.md, RUN: "No run at checkpoint 3").

4. Attribution. November was an energy sell-off (the panel's 18 energy names fell 17.0% on average while
   the benchmark lost 1.6%), and both tracks were caught in it. The rule's seven energy holdings (SM, PTEN,
   MTDR, OII, HP, AROC, TDW) averaged -16.7% and cost it 5.3 points of its 6.9-point gross gap. The
   analyst's five energy and refining picks (CVI, SM, DK, PBF, PTEN) averaged -28.7% and cost it 6.8
   points; its other 15 picks averaged +1.0% and won 2.0 points back. Over the whole live window the
   pre-registered placebo (the same 1,000 draws, bought and held, same costs) puts Track 1's -7.83pp at
   the 0.8th percentile and Track 2's -0.79pp at the 43.8th; the 5th to 95th percentile band of
   three-month gaps is -4.97pp to +4.14pp. Track 1 did worse than all but 8 of the 1,000 random
   portfolios, but most of that is one concentrated sector bet losing in one month; Track 2 is
   indistinguishable from luck. The placebo test, the cost decomposition and the verdict are in the final
   report; nothing in the rules, the code or the prompt changes.
