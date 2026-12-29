# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-29T22:12 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,009,140 | -4,946 | +5,230 | -448 | +9,140 | 1.3% | 0 | 0.00 | 19 | 58% | 1.32 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 975,049 | -149 | +6,537 | -11,356 | -24,951 | 6.2% | 1 | 2.13 | 57 | 47% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,047,580 | +1,954 | -1,543 | +16,779 | +47,580 | 0.4% | 1 | 2.02 | 77 | 52% | 1.29 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | +0 | -10,754 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 992,109 | +1,450 | -7,832 | -9,244 | -7,891 | 2.7% | 1 | 2.09 | 92 | 30% | 0.96 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,005,245 | -2,100 | -4,515 | +21,794 | +5,245 | 3.3% | 3 | 2.86 | 29 | 17% | 0.96 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 968,601 | +34 | +13,660 | +18,635 | -31,399 | 3.1% | 1 | 2.84 | 70 | 29% | 0.70 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,084,635 | +3,103 | +6,211 | +36,741 | +84,635 | 0.0% | 2 | 1.39 | 13 | 77% | 9.38 |
| v10_carry_vix | REJECTED | 999,071 | +370 | +5,997 | +5,997 | -929 | 1.3% | 6 | 2.37 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 982,237 | -6,043 | -940 | -21,887 | -17,763 | 4.4% | 0 | 0.00 | 980 | 48% | 0.93 |
| v12_carry_timed | REJECTED | 1,052,164 | +5,227 | +12,604 | +30,204 | +52,164 | 0.0% | 5 | 2.05 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,035,974 | +2,587 | +6,998 | +25,894 | +35,974 | 0.0% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,067,498 | +7,996 | +6,497 | +36,410 | +67,498 | 0.0% | 6 | 2.54 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 989,577 | +3,089 | +6,520 | -5,445 | -10,423 | 1.3% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,056,054 | +6,392 | +5,323 | +33,762 | +56,054 | 0.1% | 4 | 1.63 | 0 | — | — |
| v16_equity_rebal | REJECTED | 959,904 | -2,101 | +4,932 | -10,221 | -40,096 | 4.4% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 997,720 | -858 | +5,141 | +9,469 | -2,280 | 0.9% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,025,428 | +2,643 | +2,576 | +17,224 | +25,428 | 0.3% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,066,937 | +7,730 | +12,947 | +56,717 | +66,937 | 0.0% | 4 | 2.49 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,004,970 | -5,038 | +7,024 | +15,311 | +4,970 | 0.7% | 0 | 0.00 | 29 | 31% | 1.07 |
| v2_trend_carry | CHALLENGER | 1,022,488 | +1,646 | +2,556 | +12,658 | +22,488 | 0.1% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,023,365 | +1,708 | +2,438 | +11,958 | +23,365 | 0.1% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,044,617 | -1,093 | +13,714 | +31,347 | +44,617 | 0.3% | 4 | 2.79 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,013,244 | +1,646 | +2,556 | +8,097 | +13,244 | 0.2% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,010,878 | +1,646 | +2,532 | +8,831 | +10,878 | 0.1% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,016,973 | +1,646 | +2,556 | +8,097 | +16,973 | 0.2% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,013,579 | +1,646 | +2,559 | +8,340 | +13,579 | 0.2% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,020,475 | +1,710 | +3,517 | +14,455 | +20,475 | 0.1% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,015,265 | +1,202 | +3,941 | +16,888 | +15,265 | 0.0% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,022,542 | +1,606 | +3,499 | +16,983 | +22,542 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,014,001 | +1,672 | +3,581 | +12,413 | +14,001 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,018,740 | +2,128 | +3,476 | +16,029 | +18,740 | 0.0% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,022,509 | +1,648 | +2,564 | +12,537 | +22,509 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,022,509 | +1,648 | +2,564 | +12,537 | +22,509 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,055,965 | +5,285 | +12,128 | +36,052 | +55,965 | 0.0% | 5 | 2.00 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,030,564 | +5,748 | +8,537 | +36,883 | +30,564 | 0.2% | 5 | 1.88 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,061,184 | +5,851 | +11,784 | +47,065 | +61,184 | 0.2% | 5 | 1.89 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,069,435 | +4,490 | +6,792 | +33,576 | +69,435 | 0.6% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,069,435 | +4,490 | +6,792 | +33,576 | +69,435 | 0.6% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,037,251 | +6,722 | +11,189 | +50,232 | +37,251 | 0.3% | 6 | 2.22 | 21 | 24% | 0.22 |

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
