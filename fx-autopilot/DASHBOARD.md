# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-23T01:51 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,003,910 | +0 | -5,066 | -4,360 | +3,910 | 1.3% | 0 | 0.00 | 13 | 62% | 1.19 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 968,512 | +0 | -9,530 | -14,691 | -31,488 | 6.8% | 0 | 0.00 | 52 | 44% | 0.75 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,049,124 | +0 | -279 | +41,871 | +49,124 | 0.3% | 0 | 0.00 | 75 | 52% | 1.30 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | -7,743 | +1,162 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 999,941 | -4,694 | -8,664 | -802 | -59 | 1.9% | 0 | 0.00 | 84 | 31% | 1.00 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,009,973 | -345 | -14,465 | +21,388 | +9,973 | 2.9% | 1 | 0.41 | 27 | 19% | 1.09 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 956,131 | -3,602 | -14,911 | +1,179 | -43,869 | 4.4% | 1 | 2.37 | 68 | 29% | 0.73 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,078,638 | +129 | +8,434 | +35,278 | +78,638 | 0.3% | 2 | 1.39 | 12 | 75% | 9.20 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 982,517 | -7,165 | -4,743 | -16,897 | -17,483 | 4.4% | 5 | 1.94 | 920 | 47% | 0.93 |
| v12_carry_timed | REJECTED | 1,039,465 | -1,244 | -1,228 | +19,439 | +39,465 | 0.8% | 5 | 2.07 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,028,820 | +148 | +5,523 | +19,225 | +28,820 | 0.1% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,062,030 | +0 | +7,620 | +25,424 | +62,030 | 0.5% | 6 | 2.55 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 982,944 | -1,259 | -4,077 | -13,647 | -17,056 | 2.0% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,051,725 | -143 | +8,916 | +31,727 | +51,725 | 0.5% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 954,667 | -6 | +498 | -17,597 | -45,333 | 5.0% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 992,022 | -363 | -293 | +6,500 | -7,978 | 1.5% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,023,022 | -408 | +504 | +15,293 | +23,022 | 0.5% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,054,676 | +53 | +10,662 | +50,105 | +54,676 | 0.6% | 4 | 2.52 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +349 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 997,946 | -3,322 | -555 | +5,284 | -2,054 | 1.3% | 0 | 0.00 | 27 | 30% | 0.97 |
| v2_trend_carry | CHALLENGER | 1,019,991 | -102 | +821 | +11,492 | +19,991 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,021,025 | -322 | +598 | +10,108 | +21,025 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,030,525 | -817 | -4,013 | +25,209 | +30,525 | 0.9% | 4 | 2.83 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,010,747 | -94 | -2,315 | +7,690 | +10,747 | 0.4% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,008,406 | -93 | -608 | +8,147 | +8,406 | 0.3% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,014,476 | -94 | -2,315 | +7,690 | +14,476 | 0.4% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,078 | -102 | -2,083 | +7,932 | +11,078 | 0.4% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,017,003 | -378 | +501 | +12,233 | +17,003 | 0.4% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,011,425 | -334 | +534 | +12,177 | +11,425 | 0.4% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,018,865 | -453 | -62 | +14,028 | +18,865 | 0.4% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,010,376 | -434 | -404 | +9,424 | +10,376 | 0.4% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,015,478 | -75 | +2,867 | +14,096 | +15,478 | 0.2% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,020,005 | -98 | +843 | +11,221 | +20,005 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,020,005 | -98 | +843 | +11,221 | +20,005 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,043,503 | -728 | -62 | +23,130 | +43,503 | 0.7% | 5 | 2.03 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,022,355 | -677 | +1,014 | +33,272 | +22,355 | 1.0% | 5 | 1.90 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,048,975 | -1,755 | -1,831 | +37,518 | +48,975 | 1.4% | 5 | 1.91 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,062,420 | -1,616 | -3,790 | +25,662 | +62,420 | 1.2% | 7 | 1.34 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,062,420 | -1,616 | -3,790 | +25,662 | +62,420 | 1.2% | 7 | 1.34 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,026,435 | -1,771 | +1,994 | +38,500 | +26,435 | 1.4% | 5 | 1.77 | 21 | 24% | 0.22 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.90 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.4% | 0.88 | -0.40 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -11.4% | 0.83 | -1.15 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.70 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -6.9% | 0.80 | -0.87 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.16 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.56 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.16 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -2.5% | 0.89 | -0.26 | 1.09 |
| v10_carry_vix | REJECTED | — | — | — | — | — | — | — | — | — |
| v11_intraday_region | REJECTED | — | — | — | — | — | — | — | — | — |
| v12_carry_timed | REJECTED | — | — | — | — | — | — | — | — | — |
| v13_carry_ratemom | REJECTED | — | — | — | — | — | — | — | — | — |
| v13_ratemom | REJECTED | — | — | — | — | — | — | — | — | — |
| v14_term | REJECTED | — | — | — | — | — | — | — | — | — |
| v14_term_ratemom | REJECTED | — | — | — | — | — | — | — | — | — |
| v16_equity_rebal | REJECTED | — | — | — | — | — | — | — | — | — |
| v16_equity_rebal_carry | REJECTED | — | — | — | — | — | — | — | — | — |
| v2_d1_donchian | REJECTED | — | — | — | — | — | — | — | — | — |
| v2_d1_tsmom | REJECTED | — | — | — | — | — | — | — | — | — |
| v2_h4_ema | REJECTED | — | — | — | — | — | — | — | — | — |
| v2_ml_d1_logit | REJECTED | — | — | — | — | — | — | — | — | — |
| v2_session_breakout | REJECTED | — | — | — | — | — | — | — | — | — |
| v2_trend_carry | CHALLENGER | — | — | — | — | — | — | — | — | — |
| v2_xpair_strength | REJECTED | — | — | — | — | — | — | — | — | — |
| v3_carry_only | REJECTED | — | — | — | — | — | — | — | — | — |
| v3_carry_trend_7p | REJECTED | — | — | — | — | — | — | — | — | — |
| v3_carry_trend_mh | REJECTED | — | — | — | — | — | — | — | — | — |
| v3_carry_trend_xs | REJECTED | — | — | — | — | — | — | — | — | — |
| v4_carry_trend_daily | REJECTED | — | — | — | — | — | — | — | — | — |
| v4_carry_trend_daily_fast | REJECTED | — | — | — | — | — | — | — | — | — |
| v4_carry_trend_h4 | REJECTED | — | — | — | — | — | — | — | — | — |
| v5_carry_trend_daily_10p | REJECTED | — | — | — | — | — | — | — | — | — |
| v5_carry_trend_weekly_10p | REJECTED | — | — | — | — | — | — | — | — | — |
| v6_carry_trend_daily_mkt_7p | REJECTED | — | — | — | — | — | — | — | — | — |
| v6_carry_trend_mkt_7p | REJECTED | — | — | — | — | — | — | — | — | — |
| v6_trend_carry_mkt_5p | REJECTED | — | — | — | — | — | — | — | — | — |
| v7_carry_monthly | REJECTED | — | — | — | — | — | — | — | — | — |
| v7_ccv_monthly | REJECTED | — | — | — | — | — | — | — | — | — |
| v7_cm_monthly | REJECTED | — | — | — | — | — | — | — | — | — |
| v8_dollar_carry | REJECTED | — | — | — | — | — | — | — | — | — |
| v8_dollar_carry_trend | REJECTED | — | — | — | — | — | — | — | — | — |
| v9_tsmom_multi | REJECTED | — | — | — | — | — | — | — | — | — |

詳細: `research/results/LATEST/SUMMARY.md` ／ 台帳: `paper_forward/<spec>/ledger.jsonl`（ハッシュチェーン）
