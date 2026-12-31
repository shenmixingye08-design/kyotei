# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-31T17:29 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,009,140 | +0 | +5,230 | +3,714 | +9,140 | 1.3% | 0 | 0.00 | 19 | 58% | 1.32 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 970,244 | +0 | -3,923 | -12,897 | -29,756 | 6.7% | 0 | 0.00 | 58 | 47% | 0.78 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,041,664 | -8,398 | -7,460 | +5,350 | +41,664 | 1.0% | 2 | 2.97 | 80 | 51% | 1.25 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,006,173 | +2,917 | -1,999 | -9,012 | +6,173 | 1.8% | 1 | 1.89 | 23 | 43% | 1.05 |
| regime_switch_v1 | RESEARCH_ONLY | 987,304 | +0 | -17,634 | -12,329 | -12,696 | 3.2% | 0 | 0.00 | 93 | 30% | 0.94 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,001,732 | +2,915 | -7,032 | +11,751 | +1,732 | 3.7% | 3 | 1.62 | 30 | 17% | 0.91 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 962,828 | -7,223 | +6,125 | -1,632 | -37,172 | 3.7% | 0 | 0.00 | 72 | 29% | 0.77 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,090,179 | +5,164 | +12,110 | +31,674 | +90,179 | 0.0% | 2 | 1.38 | 13 | 77% | 9.38 |
| v10_carry_vix | REJECTED | 1,001,067 | +5,907 | +7,993 | +7,993 | +1,067 | 1.1% | 6 | 2.37 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 972,537 | -5,630 | -12,078 | -29,394 | -27,463 | 5.4% | 5 | 1.96 | 1005 | 47% | 0.91 |
| v12_carry_timed | REJECTED | 1,059,614 | +6,636 | +19,662 | +29,165 | +59,614 | 0.0% | 5 | 2.03 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,041,186 | +5,687 | +12,353 | +23,318 | +41,186 | 0.0% | 3 | 1.12 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,074,908 | +1,876 | +15,529 | +36,571 | +74,908 | 0.0% | 6 | 2.52 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 993,151 | +3,514 | +9,676 | -6,610 | -6,849 | 1.0% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,064,034 | +2,694 | +15,133 | +35,370 | +64,034 | 0.1% | 4 | 1.62 | 0 | — | — |
| v16_equity_rebal | REJECTED | 958,082 | +2,499 | +589 | -12,043 | -41,918 | 4.6% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 997,687 | +3,949 | +3,925 | +7,559 | -2,313 | 0.9% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,028,721 | +777 | +7,144 | +17,256 | +28,721 | 0.0% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,078,901 | +6,909 | +26,381 | +55,187 | +78,901 | 0.0% | 4 | 2.46 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,002,623 | -6,974 | +3,594 | +1,657 | +2,623 | 0.9% | 2 | 1.88 | 30 | 30% | 1.00 |
| v2_trend_carry | CHALLENGER | 1,025,047 | +1,174 | +5,728 | +12,757 | +25,047 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,025,453 | +809 | +5,129 | +12,303 | +25,453 | 0.0% | 3 | 0.48 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,045,687 | +7,076 | +10,772 | +23,099 | +45,687 | 0.2% | 4 | 2.79 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,015,802 | +1,174 | +5,728 | +8,188 | +15,802 | 0.0% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,013,433 | +1,164 | +5,704 | +8,540 | +13,433 | 0.0% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,019,149 | +1,266 | +5,345 | +7,806 | +19,149 | 0.0% | 4 | 0.64 | 2 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,016,137 | +1,176 | +5,731 | +8,430 | +16,137 | 0.0% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,022,734 | +1,267 | +6,193 | +12,991 | +22,734 | 0.0% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,016,613 | +1,395 | +4,919 | +14,526 | +16,613 | 0.0% | 4 | 0.64 | 38 | 42% | 1.01 |
| v5_carry_trend_daily_10p | REJECTED | 1,025,388 | +2,474 | +7,001 | +14,938 | +25,388 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,016,302 | +1,671 | +6,061 | +11,813 | +16,302 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,021,819 | +1,728 | +6,919 | +15,396 | +21,819 | 0.0% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,025,075 | +1,179 | +5,736 | +12,424 | +25,075 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,025,075 | +1,179 | +5,736 | +12,424 | +25,075 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,063,147 | +7,160 | +19,454 | +33,354 | +63,147 | 0.0% | 5 | 1.99 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,038,503 | +3,462 | +18,397 | +38,730 | +38,503 | 0.0% | 5 | 1.87 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,070,116 | +7,073 | +22,412 | +45,563 | +70,116 | 0.0% | 5 | 1.87 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,074,767 | +2,970 | +13,885 | +31,420 | +74,767 | 0.1% | 7 | 1.32 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,074,767 | +2,970 | +13,885 | +31,420 | +74,767 | 0.1% | 7 | 1.32 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,047,872 | +6,913 | +24,172 | +49,329 | +47,872 | 0.0% | 6 | 2.19 | 21 | 24% | 0.22 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.89 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.9% | 0.86 | -0.48 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -10.8% | 0.84 | -1.07 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.70 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -6.9% | 0.80 | -0.86 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.16 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.55 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.16 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -3.2% | 0.86 | -0.34 | 1.09 |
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
