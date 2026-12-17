# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-17T00:26 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,008,977 | +0 | +1,765 | +706 | +8,977 | 0.8% | 0 | 0.00 | 12 | 67% | 1.60 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 973,245 | -4,798 | -2,868 | -19,686 | -26,755 | 6.4% | 0 | 0.00 | 51 | 45% | 0.78 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,035,107 | -14,193 | +2,650 | +13,866 | +35,107 | 1.6% | 2 | 3.01 | 71 | 51% | 1.25 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,021,491 | +5,408 | +7,308 | +26,609 | +21,491 | 0.3% | 0 | 0.00 | 19 | 53% | 1.50 |
| regime_switch_v1 | RESEARCH_ONLY | 1,015,599 | +6,198 | +11,449 | +42,955 | +15,599 | 0.4% | 2 | 2.95 | 81 | 31% | 0.97 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,036,369 | +11,332 | +35,861 | +49,362 | +36,369 | 0.3% | 3 | 2.79 | 25 | 12% | 0.19 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 971,042 | +0 | -4,812 | +10,372 | -28,958 | 2.9% | 0 | 0.00 | 63 | 32% | 0.80 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,080,063 | +9,814 | +24,315 | +48,719 | +80,063 | 0.1% | 2 | 1.29 | 11 | 73% | 8.13 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 993,791 | +6,214 | +6,351 | -13,900 | -6,209 | 3.3% | 0 | 0.00 | 860 | 48% | 0.97 |
| v12_carry_timed | REJECTED | 1,047,943 | +7,280 | +14,538 | +25,492 | +47,943 | 0.0% | 5 | 2.05 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,028,356 | +5,019 | +10,136 | +18,979 | +28,356 | 0.1% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,064,908 | +10,224 | +31,861 | +37,740 | +64,908 | 0.2% | 6 | 2.55 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 989,081 | +2,397 | -7,138 | -6,844 | -10,919 | 1.4% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,053,348 | +10,662 | +31,313 | +36,762 | +53,348 | 0.2% | 4 | 1.63 | 0 | — | — |
| v16_equity_rebal | REJECTED | 951,974 | -2,131 | -17,498 | -22,801 | -48,026 | 5.2% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 991,657 | -706 | -3,135 | -175 | -8,343 | 1.5% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,027,608 | +4,990 | +17,252 | +22,185 | +27,608 | 0.1% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,059,508 | +15,409 | +41,013 | +61,090 | +59,508 | 0.2% | 4 | 2.50 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +2,970 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,004,325 | +5,602 | +7,445 | +14,359 | +4,325 | 0.6% | 2 | 1.94 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,022,728 | +3,469 | +10,400 | +15,374 | +22,728 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,023,834 | +3,362 | +11,598 | +15,526 | +23,834 | 0.1% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,038,844 | +4,050 | +8,952 | +26,001 | +38,844 | 0.1% | 4 | 2.38 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,014,854 | +1,652 | +4,884 | +10,502 | +14,854 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,011,114 | +2,053 | +5,431 | +10,034 | +11,114 | 0.0% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,018,583 | +1,652 | +4,884 | +10,786 | +18,583 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,014,953 | +1,653 | +4,888 | +10,426 | +14,953 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,020,297 | +3,731 | +10,309 | +15,736 | +20,297 | 0.1% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,014,685 | +3,731 | +12,287 | +14,299 | +14,685 | 0.1% | 4 | 0.64 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,022,421 | +3,456 | +10,304 | +17,838 | +22,421 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,014,003 | +3,209 | +8,830 | +13,534 | +14,003 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,016,775 | +4,159 | +11,739 | +17,318 | +16,775 | 0.1% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,022,724 | +3,473 | +10,408 | +16,014 | +22,724 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,022,724 | +3,473 | +10,408 | +16,014 | +22,724 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,049,978 | +6,079 | +13,760 | +26,244 | +49,978 | 0.1% | 5 | 2.01 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,030,996 | +9,363 | +29,924 | +38,451 | +30,996 | 0.2% | 5 | 1.88 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,062,366 | +11,491 | +33,496 | +48,360 | +62,366 | 0.1% | 5 | 1.89 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,074,369 | +8,012 | +27,924 | +42,973 | +74,369 | 0.1% | 7 | 1.32 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,074,369 | +8,012 | +27,924 | +42,973 | +74,369 | 0.1% | 7 | 1.32 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,039,161 | +14,788 | +42,784 | +54,065 | +39,161 | 0.1% | 6 | 2.21 | 20 | 20% | 0.12 |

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
