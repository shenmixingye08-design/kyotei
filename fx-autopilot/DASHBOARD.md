# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-30T23:56 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,009,140 | +0 | +5,230 | +3,714 | +9,140 | 1.3% | 0 | 0.00 | 19 | 58% | 1.32 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 970,244 | -4,961 | +411 | -16,161 | -29,756 | 6.7% | 0 | 0.00 | 58 | 47% | 0.78 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,049,001 | +1,642 | -123 | +15,325 | +49,001 | 0.3% | 2 | 2.96 | 78 | 53% | 1.31 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,003,256 | -4,916 | -4,916 | -16,877 | +3,256 | 2.1% | 0 | 0.00 | 23 | 43% | 1.05 |
| regime_switch_v1 | RESEARCH_ONLY | 987,304 | -4,961 | -8,697 | -9,579 | -12,696 | 3.2% | 0 | 0.00 | 93 | 30% | 0.94 |
| trend_donchian_v1 | RESEARCH_ONLY | 998,432 | -6,389 | -12,367 | +8,478 | -1,568 | 4.0% | 3 | 1.63 | 30 | 17% | 0.91 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 968,510 | +317 | +12,561 | +12,814 | -31,490 | 3.1% | 1 | 1.63 | 71 | 30% | 0.79 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,084,845 | +395 | +4,918 | +32,360 | +84,845 | 0.0% | 2 | 1.39 | 13 | 77% | 9.38 |
| v10_carry_vix | REJECTED | 994,705 | -3,851 | +1,631 | +1,631 | -5,295 | 1.7% | 6 | 2.38 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 977,923 | -4,314 | -7,024 | -28,002 | -22,077 | 4.9% | 0 | 0.00 | 995 | 47% | 0.92 |
| v12_carry_timed | REJECTED | 1,052,403 | +589 | +9,827 | +25,263 | +52,403 | 0.1% | 5 | 2.05 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,035,706 | +81 | +5,404 | +20,944 | +35,706 | 0.0% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,072,104 | +5,035 | +7,894 | +32,315 | +72,104 | 0.1% | 6 | 2.53 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 989,156 | -168 | +4,532 | -9,940 | -10,844 | 1.4% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,061,098 | +5,390 | +6,955 | +34,435 | +61,098 | 0.1% | 4 | 1.62 | 0 | — | — |
| v16_equity_rebal | REJECTED | 955,512 | -4,180 | +663 | -14,613 | -44,488 | 4.9% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 993,757 | -3,483 | +1,417 | +6,850 | -6,243 | 1.3% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,027,637 | +2,289 | +3,634 | +15,739 | +27,637 | 0.1% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,071,562 | +4,952 | +13,201 | +51,883 | +71,562 | 0.1% | 4 | 2.48 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,008,261 | +3,291 | +9,880 | +17,614 | +8,261 | 0.4% | 2 | 1.87 | 29 | 31% | 1.07 |
| v2_trend_carry | CHALLENGER | 1,023,683 | +1,256 | +3,000 | +12,307 | +23,683 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,024,486 | +1,181 | +2,629 | +10,855 | +24,486 | 0.0% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,038,434 | -5,664 | +6,278 | +24,556 | +38,434 | 0.9% | 4 | 2.80 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,014,439 | +1,256 | +3,000 | +8,489 | +14,439 | 0.1% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,012,080 | +1,263 | +2,986 | +9,027 | +12,080 | 0.0% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,017,705 | +899 | +2,537 | +8,026 | +17,705 | 0.1% | 4 | 0.64 | 2 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,014,772 | +1,255 | +3,002 | +8,731 | +14,772 | 0.0% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,021,290 | +899 | +3,269 | +12,850 | +21,290 | 0.0% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,015,132 | -49 | +2,726 | +14,337 | +15,132 | 0.0% | 3 | 0.53 | 36 | 42% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,022,876 | +547 | +3,119 | +14,677 | +22,876 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,014,424 | +523 | +3,113 | +10,908 | +14,424 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,020,000 | +1,358 | +3,449 | +14,694 | +20,000 | 0.0% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,023,716 | +1,268 | +3,012 | +11,435 | +23,716 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,023,716 | +1,268 | +3,012 | +11,435 | +23,716 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,055,542 | +100 | +9,413 | +30,926 | +55,542 | 0.1% | 5 | 2.00 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,034,521 | +4,178 | +9,503 | +38,043 | +34,521 | 0.1% | 5 | 1.87 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,062,595 | +1,997 | +10,500 | +42,744 | +62,595 | 0.1% | 5 | 1.89 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,071,205 | +2,121 | +6,737 | +29,331 | +71,205 | 0.4% | 7 | 1.32 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,071,205 | +2,121 | +6,737 | +29,331 | +71,205 | 0.4% | 7 | 1.32 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,040,688 | +3,932 | +11,334 | +43,131 | +40,688 | 0.1% | 6 | 2.21 | 21 | 24% | 0.22 |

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
