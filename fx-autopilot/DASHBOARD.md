# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-12T13:05 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,010,418 | +3,207 | +4,992 | +2,148 | +10,418 | 0.0% | 0 | 0.00 | 9 | 78% | 2.16 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 978,101 | +0 | +1,510 | -19,454 | -21,899 | 5.9% | 0 | 0.00 | 49 | 47% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,050,288 | +14,412 | +18,989 | +16,152 | +50,288 | 0.2% | 1 | 1.39 | 66 | 53% | 1.35 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,014,183 | +0 | -8,861 | +19,301 | +14,183 | 1.0% | 0 | 0.00 | 18 | 50% | 1.33 |
| regime_switch_v1 | RESEARCH_ONLY | 997,920 | +0 | -10,483 | +43,524 | -2,080 | 2.0% | 0 | 0.00 | 80 | 31% | 0.99 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,006,559 | -7,978 | +6,357 | +29,961 | +6,559 | 1.6% | 2 | 2.46 | 25 | 12% | 0.19 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 971,042 | -13,754 | +4,662 | +10,818 | -28,958 | 2.9% | 0 | 0.00 | 63 | 32% | 0.80 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,064,517 | -2,928 | +4,113 | +44,382 | +64,517 | 0.4% | 2 | 1.70 | 10 | 70% | 6.29 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 980,378 | -7,885 | -10,535 | -31,107 | -19,622 | 4.6% | 0 | 0.00 | 816 | 47% | 0.91 |
| v12_carry_timed | REJECTED | 1,039,895 | -4,025 | +8,508 | +18,306 | +39,895 | 0.5% | 6 | 2.48 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,023,516 | -1,656 | +4,757 | +15,538 | +23,516 | 0.2% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,048,455 | -689 | +10,770 | +33,712 | +48,455 | 0.2% | 6 | 2.59 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 992,941 | -705 | -2,000 | -6,782 | -7,059 | 1.0% | 5 | 1.96 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,037,193 | -1,390 | +4,167 | +27,930 | +37,193 | 0.2% | 4 | 1.66 | 0 | — | — |
| v16_equity_rebal | REJECTED | 960,653 | +782 | -2,141 | -26,029 | -39,347 | 4.4% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 992,810 | -875 | +4,143 | -8,696 | -7,190 | 1.4% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,017,817 | -1,280 | +3,495 | +17,394 | +17,817 | 0.2% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,037,569 | -3,410 | +7,955 | +48,310 | +37,569 | 0.5% | 4 | 2.56 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +8,391 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 996,881 | +0 | -3,478 | +22,700 | -3,119 | 1.4% | 0 | 0.00 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,016,882 | -973 | +2,287 | +12,536 | +16,882 | 0.1% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,017,138 | -886 | +2,694 | +13,797 | +17,138 | 0.1% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,031,974 | -2,619 | +6,678 | +16,913 | +31,974 | 0.4% | 4 | 2.40 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,011,477 | -1,025 | +2,354 | +8,232 | +11,477 | 0.1% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,007,830 | -756 | +1,959 | +6,098 | +7,830 | 0.1% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,015,207 | -1,025 | +2,354 | +10,418 | +15,207 | 0.1% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,011,574 | -1,026 | +2,356 | +8,153 | +11,574 | 0.1% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,012,783 | -1,101 | +965 | +10,672 | +12,783 | 0.2% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,007,173 | -1,100 | +3,014 | +8,367 | +7,173 | 0.2% | 4 | 0.65 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,016,638 | -1,518 | +3,440 | +15,676 | +16,638 | 0.2% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,009,001 | -1,235 | +3,114 | +11,308 | +9,001 | 0.2% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,010,393 | -863 | +2,367 | +11,968 | +10,393 | 0.1% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,016,872 | -968 | +2,300 | +14,910 | +16,872 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,016,872 | -968 | +2,300 | +14,910 | +16,872 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,042,576 | -3,266 | +12,528 | +18,326 | +42,576 | 0.5% | 6 | 2.43 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,013,659 | -3,289 | +7,980 | +17,849 | +13,659 | 0.5% | 6 | 2.33 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,043,553 | -4,919 | +11,632 | +31,501 | +43,553 | 0.6% | 5 | 1.92 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,058,182 | -3,254 | +9,703 | +37,366 | +58,182 | 0.4% | 7 | 1.34 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,058,182 | -3,254 | +9,703 | +37,366 | +58,182 | 0.4% | 7 | 1.34 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,016,313 | -4,530 | +10,959 | +44,409 | +16,313 | 0.6% | 6 | 2.26 | 20 | 20% | 0.12 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.91 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.3% | 0.88 | -0.39 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -10.6% | 0.84 | -1.08 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.71 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -6.3% | 0.81 | -0.82 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.17 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.57 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.17 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -4.5% | 0.80 | -0.52 | 1.09 |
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
