# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-28T20:25 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,013,851 | +9,941 | +9,941 | +4,263 | +13,851 | 0.9% | 2 | 4.29 | 16 | 69% | 1.89 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 975,199 | -1,450 | +6,687 | -11,207 | -24,801 | 6.2% | 0 | 0.00 | 57 | 47% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,048,122 | -1,002 | -1,002 | +17,320 | +48,122 | 0.4% | 2 | 3.35 | 76 | 51% | 1.26 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | +0 | -10,754 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 993,793 | -888 | -10,843 | -7,560 | -6,207 | 2.5% | 2 | 4.55 | 90 | 30% | 0.95 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,005,584 | +1,845 | -4,667 | +22,133 | +5,584 | 3.3% | 3 | 3.38 | 28 | 18% | 1.02 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 966,706 | +14,943 | +3,001 | +16,740 | -33,294 | 3.3% | 1 | 2.84 | 70 | 29% | 0.70 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,081,217 | +4,827 | +2,769 | +33,323 | +81,217 | 0.1% | 3 | 2.03 | 12 | 75% | 9.20 |
| v10_carry_vix | REJECTED | 998,149 | +8,722 | +5,075 | +5,075 | -1,851 | 1.4% | 6 | 2.37 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 988,331 | +4,979 | -2,096 | -15,793 | -11,669 | 3.8% | 5 | 1.94 | 960 | 48% | 0.96 |
| v12_carry_timed | REJECTED | 1,046,625 | +9,206 | +5,272 | +24,665 | +46,625 | 0.1% | 5 | 2.06 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,032,744 | +5,398 | +4,427 | +22,665 | +32,744 | 0.0% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,060,175 | +6,495 | -2,228 | +29,086 | +60,175 | 0.7% | 6 | 2.56 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 986,514 | +4,647 | +1,505 | -8,507 | -13,486 | 1.6% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,050,055 | +4,797 | -1,824 | +27,763 | +50,055 | 0.6% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 961,334 | +5,087 | +7,156 | -8,792 | -38,666 | 4.3% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 997,693 | +5,397 | +5,754 | +9,443 | -2,307 | 0.9% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,022,920 | +2,898 | -635 | +14,715 | +22,920 | 0.6% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,059,005 | +10,116 | +4,551 | +48,785 | +59,005 | 0.2% | 4 | 2.51 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,008,694 | +10,548 | +7,660 | +19,035 | +8,694 | 0.3% | 1 | 1.92 | 27 | 30% | 0.97 |
| v2_trend_carry | CHALLENGER | 1,020,808 | +2,452 | +673 | +10,977 | +20,808 | 0.2% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,021,675 | +2,277 | +319 | +10,268 | +21,675 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,044,326 | +13,165 | +13,288 | +31,057 | +44,326 | 0.2% | 4 | 2.79 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,011,564 | +2,452 | +732 | +6,416 | +11,564 | 0.3% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,009,200 | +2,434 | +709 | +7,153 | +9,200 | 0.2% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,015,293 | +2,452 | +732 | +6,416 | +15,293 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,898 | +2,455 | +676 | +6,659 | +11,898 | 0.3% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,018,676 | +3,134 | +1,338 | +12,656 | +18,676 | 0.2% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,013,886 | +3,026 | +2,159 | +15,510 | +13,886 | 0.2% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,020,631 | +2,892 | +1,290 | +15,072 | +20,631 | 0.2% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,012,238 | +2,629 | +1,224 | +10,650 | +12,238 | 0.2% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,016,578 | +2,694 | +1,092 | +13,867 | +16,578 | 0.1% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,020,824 | +2,444 | +682 | +10,851 | +20,824 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,020,824 | +2,444 | +682 | +10,851 | +20,824 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,050,047 | +8,543 | +5,550 | +30,134 | +50,047 | 0.1% | 5 | 2.01 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,024,794 | +7,888 | +1,716 | +31,114 | +24,794 | 0.8% | 5 | 1.89 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,054,695 | +9,218 | +3,440 | +40,575 | +54,695 | 0.8% | 5 | 1.90 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,064,827 | +5,998 | +230 | +28,969 | +64,827 | 1.0% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,064,827 | +5,998 | +230 | +28,969 | +64,827 | 1.0% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,030,169 | +9,629 | +1,087 | +43,150 | +30,169 | 1.0% | 6 | 2.23 | 21 | 24% | 0.22 |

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
