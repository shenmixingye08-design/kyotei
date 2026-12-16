# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-16T17:39 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,008,977 | +0 | +1,765 | +706 | +8,977 | 0.8% | 0 | 0.00 | 12 | 67% | 1.60 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 974,636 | -3,406 | -3,076 | -18,295 | -25,364 | 6.3% | 1 | 2.31 | 50 | 46% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,038,022 | -8,371 | +2,041 | +9,387 | +38,022 | 1.3% | 3 | 4.56 | 70 | 51% | 1.28 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,021,491 | +7,308 | +7,308 | +26,609 | +21,491 | 0.3% | 0 | 0.00 | 19 | 53% | 1.50 |
| regime_switch_v1 | RESEARCH_ONLY | 1,018,101 | +9,047 | +6,258 | +47,644 | +18,101 | 0.1% | 3 | 4.98 | 80 | 31% | 0.99 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,037,975 | +13,124 | +39,044 | +51,357 | +37,975 | 0.0% | 3 | 2.79 | 25 | 12% | 0.19 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 971,042 | +0 | -7,418 | +10,335 | -28,958 | 2.9% | 0 | 0.00 | 63 | 32% | 0.80 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,079,705 | +10,193 | +22,913 | +49,482 | +79,705 | 0.0% | 2 | 1.29 | 11 | 73% | 8.13 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 994,216 | +8,349 | +6,866 | -13,830 | -5,784 | 3.3% | 5 | 1.91 | 855 | 48% | 0.98 |
| v12_carry_timed | REJECTED | 1,046,933 | +5,532 | +12,064 | +23,438 | +46,933 | 0.0% | 5 | 2.06 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,027,940 | +3,839 | +8,728 | +18,098 | +27,940 | 0.0% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,066,101 | +12,627 | +31,193 | +39,212 | +66,101 | 0.0% | 6 | 2.54 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 988,327 | +1,462 | -8,769 | -8,565 | -11,673 | 1.4% | 4 | 1.65 | 5 | 20% | 0.16 |
| v14_term_ratemom | REJECTED | 1,054,277 | +12,305 | +30,484 | +37,941 | +54,277 | 0.0% | 4 | 1.63 | 0 | — | — |
| v16_equity_rebal | REJECTED | 951,835 | -3,795 | -17,437 | -24,127 | -48,165 | 5.2% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 991,606 | -2,188 | -3,015 | -1,596 | -8,394 | 1.5% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,028,078 | +5,998 | +17,104 | +23,096 | +28,078 | 0.0% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,059,726 | +15,864 | +38,583 | +62,110 | +59,726 | 0.0% | 4 | 2.50 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +3,805 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,004,268 | +4,202 | +7,388 | +16,519 | +4,268 | 0.6% | 2 | 1.94 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,022,763 | +3,736 | +9,925 | +15,550 | +22,763 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,024,217 | +3,946 | +11,613 | +16,385 | +24,217 | 0.0% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,038,201 | +2,171 | +7,953 | +24,311 | +38,201 | 0.0% | 4 | 2.39 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,014,633 | +1,336 | +4,539 | +10,161 | +14,633 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,011,185 | +1,936 | +5,231 | +9,807 | +11,185 | 0.0% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,018,363 | +1,336 | +4,539 | +10,707 | +18,363 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,014,733 | +1,336 | +4,542 | +10,084 | +14,733 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,020,679 | +4,192 | +10,245 | +16,379 | +20,679 | 0.0% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,015,068 | +4,192 | +12,298 | +14,827 | +15,068 | 0.0% | 4 | 0.64 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,022,330 | +3,251 | +9,786 | +17,841 | +22,330 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,013,822 | +3,076 | +8,196 | +13,335 | +13,822 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,016,971 | +4,418 | +11,299 | +17,603 | +16,971 | 0.0% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,022,750 | +3,737 | +9,933 | +16,399 | +22,750 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,022,750 | +3,737 | +9,933 | +16,399 | +22,750 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,049,423 | +4,708 | +11,960 | +24,332 | +49,423 | 0.0% | 5 | 2.01 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,031,715 | +10,417 | +29,346 | +38,497 | +31,715 | 0.0% | 5 | 1.88 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,061,864 | +10,966 | +31,502 | +47,437 | +61,864 | 0.0% | 5 | 1.89 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,074,664 | +8,834 | +27,414 | +43,641 | +74,664 | 0.0% | 7 | 1.32 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,074,664 | +8,834 | +27,414 | +43,641 | +74,664 | 0.0% | 7 | 1.32 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,039,038 | +15,535 | +40,424 | +54,584 | +39,038 | 0.0% | 6 | 2.21 | 20 | 20% | 0.12 |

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
