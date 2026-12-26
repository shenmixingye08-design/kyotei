# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-26T01:37 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,003,910 | +0 | -5,066 | -5,678 | +3,910 | 1.3% | 0 | 0.00 | 13 | 62% | 1.19 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 976,649 | +3,140 | +8,137 | +3,317 | -23,351 | 6.1% | 0 | 0.00 | 55 | 47% | 0.82 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,049,124 | +0 | +8,918 | +24,439 | +49,124 | 0.3% | 0 | 0.00 | 75 | 52% | 1.30 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | +0 | -1,225 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 994,680 | -4,167 | -9,955 | -13,200 | -5,320 | 2.4% | 0 | 0.00 | 89 | 30% | 0.97 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,003,739 | -6,698 | -8,326 | +6,561 | +3,739 | 3.5% | 1 | 0.42 | 28 | 18% | 1.02 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 951,763 | -6,550 | -22,756 | -220 | -48,237 | 4.8% | 1 | 2.89 | 70 | 29% | 0.70 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,076,390 | -3,204 | -1,204 | +26,218 | +76,390 | 0.5% | 2 | 1.40 | 12 | 75% | 9.20 |
| v10_carry_vix | REJECTED | 989,428 | -3,646 | -3,646 | -3,646 | -10,572 | 2.2% | 6 | 2.39 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 983,352 | -793 | -6,958 | -18,549 | -16,648 | 4.3% | 0 | 0.00 | 950 | 48% | 0.94 |
| v12_carry_timed | REJECTED | 1,037,420 | -5,134 | -2,692 | +14,771 | +37,420 | 1.0% | 5 | 2.08 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,027,347 | -3,330 | +2,303 | +17,520 | +27,347 | 0.4% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,053,680 | -9,052 | -9,566 | +16,578 | +53,680 | 1.3% | 6 | 2.57 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 981,867 | -2,917 | -4,043 | -15,493 | -18,133 | 2.1% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,045,259 | -6,961 | -6,373 | +21,914 | +45,259 | 1.1% | 4 | 1.65 | 0 | — | — |
| v16_equity_rebal | REJECTED | 956,247 | -784 | +5,806 | -13,879 | -43,753 | 4.8% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 992,296 | -1,833 | +3,823 | +6,463 | -7,704 | 1.5% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,020,022 | -2,904 | -3,720 | +8,008 | +20,022 | 0.8% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,048,889 | -7,878 | -2,031 | +36,878 | +48,889 | 1.2% | 4 | 2.53 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 998,146 | -1,903 | -4,794 | +9,643 | -1,854 | 1.3% | 1 | 1.94 | 27 | 30% | 0.97 |
| v2_trend_carry | CHALLENGER | 1,018,355 | -1,815 | -1,364 | +7,477 | +18,355 | 0.5% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,019,398 | -1,884 | -1,667 | +6,082 | +19,398 | 0.5% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,031,161 | -4,310 | +2,882 | +22,315 | +31,161 | 0.8% | 4 | 2.82 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,009,111 | -1,815 | -1,112 | +3,823 | +9,111 | 0.6% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,006,766 | -1,812 | -1,128 | +5,244 | +6,766 | 0.5% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,012,840 | -1,815 | -1,112 | +3,823 | +12,840 | 0.6% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,009,443 | -1,815 | -1,361 | +4,064 | +9,443 | 0.6% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,015,542 | -2,040 | -1,014 | +8,552 | +15,542 | 0.5% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,010,860 | -1,701 | -85 | +11,630 | +10,860 | 0.5% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,017,739 | -1,738 | -804 | +12,387 | +17,739 | 0.5% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,009,609 | -1,461 | -1,221 | +7,580 | +9,609 | 0.5% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,013,885 | -2,217 | -706 | +10,522 | +13,885 | 0.3% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,018,379 | -1,811 | -1,348 | +6,867 | +18,379 | 0.5% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,018,379 | -1,811 | -1,348 | +6,867 | +18,379 | 0.5% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,041,503 | -4,954 | -658 | +22,319 | +41,503 | 0.9% | 5 | 2.03 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,016,906 | -6,318 | -4,894 | +24,614 | +16,906 | 1.6% | 5 | 1.91 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,045,476 | -5,593 | -4,714 | +32,254 | +45,476 | 1.7% | 5 | 1.92 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,058,829 | -4,397 | -6,483 | +18,696 | +58,829 | 1.6% | 7 | 1.34 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,058,829 | -4,397 | -6,483 | +18,696 | +58,829 | 1.6% | 7 | 1.34 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,020,539 | -7,191 | -9,634 | +29,054 | +20,539 | 1.9% | 6 | 2.25 | 21 | 24% | 0.22 |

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
