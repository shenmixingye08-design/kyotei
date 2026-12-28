# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-28T01:49 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,003,910 | +0 | -5,066 | -5,678 | +3,910 | 1.3% | 0 | 0.00 | 13 | 62% | 1.19 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 976,649 | +0 | +8,137 | -9,757 | -23,351 | 6.1% | 0 | 0.00 | 55 | 47% | 0.82 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,049,124 | +0 | +2,620 | +18,323 | +49,124 | 0.3% | 0 | 0.00 | 75 | 52% | 1.30 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | +0 | -10,754 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 994,680 | +0 | -9,955 | -6,672 | -5,320 | 2.4% | 0 | 0.00 | 89 | 30% | 0.97 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,004,669 | +930 | -7,479 | +21,218 | +4,669 | 3.4% | 1 | 0.41 | 28 | 18% | 1.02 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 954,364 | +2,601 | -14,544 | +4,398 | -45,636 | 4.6% | 1 | 2.88 | 70 | 29% | 0.70 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,078,195 | +1,805 | -1,573 | +30,301 | +78,195 | 0.4% | 2 | 1.40 | 12 | 75% | 9.20 |
| v10_carry_vix | REJECTED | 992,560 | +3,132 | -514 | -514 | -7,440 | 1.9% | 6 | 2.39 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 983,160 | -192 | -6,929 | -20,964 | -16,840 | 4.3% | 5 | 1.94 | 950 | 48% | 0.94 |
| v12_carry_timed | REJECTED | 1,040,442 | +3,022 | -1,933 | +18,481 | +40,442 | 0.7% | 5 | 2.07 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,028,666 | +1,319 | +159 | +18,586 | +28,666 | 0.3% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,059,091 | +5,411 | -4,346 | +28,003 | +59,091 | 0.8% | 6 | 2.56 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 983,686 | +1,819 | -1,671 | -11,335 | -16,314 | 1.9% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,049,070 | +3,811 | -3,035 | +26,778 | +49,070 | 0.7% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 957,711 | +1,464 | +4,583 | -12,414 | -42,289 | 4.6% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 993,713 | +1,417 | +2,481 | +5,463 | -6,287 | 1.3% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,021,864 | +1,843 | -2,464 | +13,660 | +21,864 | 0.7% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,052,971 | +4,082 | -2,979 | +42,752 | +52,971 | 0.8% | 4 | 2.52 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 999,982 | +1,836 | -2,958 | +10,323 | -18 | 1.1% | 1 | 1.94 | 27 | 30% | 0.97 |
| v2_trend_carry | CHALLENGER | 1,019,477 | +1,122 | -1,346 | +9,646 | +19,477 | 0.4% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,020,573 | +1,175 | -1,104 | +9,166 | +20,573 | 0.4% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,035,535 | +4,375 | +3,355 | +22,266 | +35,535 | 0.4% | 4 | 2.81 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,010,233 | +1,122 | -1,115 | +5,086 | +10,233 | 0.5% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,007,886 | +1,120 | -1,120 | +5,839 | +7,886 | 0.4% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,013,962 | +1,122 | -1,115 | +5,086 | +13,962 | 0.5% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,010,565 | +1,122 | -1,345 | +5,326 | +10,565 | 0.5% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,016,867 | +1,326 | -820 | +10,848 | +16,867 | 0.4% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,011,874 | +1,014 | -202 | +13,498 | +11,874 | 0.4% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,018,508 | +769 | -1,291 | +12,949 | +18,508 | 0.4% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,010,441 | +832 | -1,092 | +8,853 | +10,441 | 0.4% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,015,064 | +1,179 | -663 | +12,353 | +15,064 | 0.2% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,019,500 | +1,121 | -1,329 | +9,528 | +19,500 | 0.4% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,019,500 | +1,121 | -1,329 | +9,528 | +19,500 | 0.4% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,043,619 | +2,116 | -2,095 | +23,707 | +43,619 | 0.7% | 5 | 2.03 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,020,783 | +3,877 | -3,823 | +27,102 | +20,783 | 1.2% | 5 | 1.90 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,048,233 | +2,756 | -4,743 | +34,113 | +48,233 | 1.4% | 5 | 1.91 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,061,395 | +2,566 | -4,584 | +25,537 | +61,395 | 1.3% | 7 | 1.34 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,061,395 | +2,566 | -4,584 | +25,537 | +61,395 | 1.3% | 7 | 1.34 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,024,435 | +3,896 | -6,360 | +37,417 | +24,435 | 1.6% | 6 | 2.25 | 21 | 24% | 0.22 |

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
