# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-11T11:14 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,002,696 | -4,515 | -2,730 | -5,574 | +2,696 | 0.8% | 1 | 1.25 | 7 | 71% | 1.26 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 978,101 | +0 | +1,510 | -19,454 | -21,899 | 5.9% | 0 | 0.00 | 49 | 47% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,049,048 | +13,647 | +21,322 | +3,555 | +49,048 | 0.3% | 0 | 0.00 | 66 | 53% | 1.35 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,014,183 | +0 | -8,678 | +19,301 | +14,183 | 1.0% | 0 | 0.00 | 18 | 50% | 1.33 |
| regime_switch_v1 | RESEARCH_ONLY | 997,920 | -8,947 | -8,888 | +32,084 | -2,080 | 2.0% | 0 | 0.00 | 80 | 31% | 0.99 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,003,769 | +5,666 | -4,493 | +37,520 | +3,769 | 1.8% | 2 | 2.47 | 25 | 12% | 0.19 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 971,042 | -330 | +1,890 | +22,474 | -28,958 | 2.9% | 0 | 0.00 | 63 | 32% | 0.80 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,060,073 | +3,182 | -3,100 | +41,288 | +60,073 | 0.8% | 2 | 1.71 | 10 | 70% | 6.29 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 979,384 | -9,675 | -15,662 | -31,960 | -20,616 | 4.7% | 5 | 1.89 | 806 | 47% | 0.95 |
| v12_carry_timed | REJECTED | 1,035,587 | +33 | -398 | +21,993 | +35,587 | 1.0% | 6 | 2.49 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,019,159 | -1,012 | -1,706 | +15,657 | +19,159 | 0.7% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,041,895 | +7,029 | -1,839 | +29,690 | +41,895 | 0.8% | 6 | 2.60 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 993,535 | -2,148 | -3,030 | -4,362 | -6,465 | 0.9% | 5 | 1.96 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,031,227 | +7,087 | -6,314 | +25,775 | +31,227 | 0.8% | 4 | 1.67 | 0 | — | — |
| v16_equity_rebal | REJECTED | 962,360 | -5,704 | -308 | -27,516 | -37,640 | 4.2% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 992,004 | -3,663 | +2,130 | -7,081 | -7,996 | 1.5% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,015,397 | +3,966 | -1,242 | +15,619 | +15,397 | 0.4% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,028,892 | +7,686 | -7,198 | +43,725 | +28,892 | 1.3% | 4 | 2.58 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +8,638 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 996,881 | +0 | -13,420 | +22,700 | -3,119 | 1.4% | 0 | 0.00 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,015,081 | +2,075 | -905 | +12,633 | +15,081 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,015,514 | +2,611 | -792 | +13,244 | +15,514 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,030,133 | -16 | +1,574 | +22,735 | +30,133 | 0.6% | 4 | 2.40 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,010,800 | +585 | +773 | +9,597 | +10,800 | 0.2% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,006,754 | +785 | -352 | +6,721 | +6,754 | 0.2% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,014,529 | +585 | +773 | +11,639 | +14,529 | 0.2% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,010,896 | +586 | +773 | +9,520 | +10,896 | 0.2% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,011,009 | +570 | -3,064 | +10,454 | +11,009 | 0.3% | 4 | 0.65 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,005,399 | +2,716 | -1,010 | +8,336 | +5,399 | 0.3% | 4 | 0.65 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,014,369 | +799 | -356 | +16,204 | +14,369 | 0.4% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,007,332 | +1,322 | -285 | +11,981 | +7,332 | 0.3% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,008,114 | +2,344 | -1,865 | +11,322 | +8,114 | 0.4% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,015,070 | +2,076 | -887 | +14,928 | +15,070 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,015,070 | +2,076 | -887 | +14,928 | +15,070 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,037,152 | -1,639 | +2,740 | +20,817 | +37,152 | 1.0% | 6 | 2.45 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,008,789 | +5,871 | -1,638 | +16,215 | +8,789 | 0.9% | 6 | 2.34 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,036,702 | +3,542 | -808 | +31,341 | +36,702 | 1.3% | 5 | 1.93 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,053,885 | +4,584 | +787 | +38,379 | +53,885 | 0.8% | 7 | 1.35 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,053,885 | +4,584 | +787 | +38,379 | +53,885 | 0.8% | 7 | 1.35 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,007,934 | +6,987 | -4,044 | +35,714 | +7,934 | 1.4% | 6 | 2.28 | 20 | 20% | 0.12 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.91 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.7% | 0.86 | -0.47 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -10.7% | 0.84 | -1.10 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.71 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -5.5% | 0.83 | -0.72 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.18 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.58 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.17 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -4.9% | 0.78 | -0.59 | 1.09 |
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
