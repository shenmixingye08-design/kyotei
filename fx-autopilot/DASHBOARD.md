# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-07T23:18 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -7,738 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,007,211 | +1,785 | +1,785 | +7,083 | +7,211 | 0.3% | 0 | 0.00 | 6 | 83% | 2.73 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 976,591 | +0 | -9,814 | -21,196 | -23,409 | 6.1% | 0 | 0.00 | 48 | 46% | 0.80 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,031,612 | +407 | -2,063 | +415 | +31,612 | 2.0% | 0 | 0.00 | 62 | 52% | 1.22 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,021,861 | -1,761 | +1,728 | +21,859 | +21,861 | 0.3% | 1 | 1.84 | 16 | 56% | 1.67 |
| regime_switch_v1 | RESEARCH_ONLY | 1,011,722 | +4,531 | +14,839 | +42,020 | +11,722 | 0.6% | 0 | 0.00 | 74 | 32% | 1.07 |
| trend_donchian_v1 | RESEARCH_ONLY | 995,574 | -5,445 | +5,620 | +33,826 | -4,426 | 2.6% | 3 | 2.84 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 966,525 | +145 | +10,828 | +4,361 | -33,475 | 3.3% | 2 | 3.45 | 57 | 30% | 0.74 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,056,310 | -4,150 | +3,825 | +39,134 | +56,310 | 0.8% | 3 | 2.54 | 9 | 78% | 15.87 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 988,294 | -2,619 | -17,631 | -19,293 | -11,706 | 3.8% | 0 | 0.00 | 756 | 47% | 0.94 |
| v12_carry_timed | REJECTED | 1,027,539 | -3,462 | +399 | +18,973 | +27,539 | 0.9% | 6 | 2.51 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,016,413 | -2,150 | +1,650 | +18,143 | +16,413 | 0.6% | 3 | 1.15 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,037,107 | -761 | -2,682 | +32,024 | +37,107 | 1.0% | 6 | 2.61 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 994,387 | +15 | -4,709 | -2,229 | -5,613 | 0.8% | 5 | 1.96 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,030,615 | -2,902 | +3,952 | +26,574 | +30,615 | 0.7% | 4 | 1.67 | 0 | — | — |
| v16_equity_rebal | REJECTED | 961,880 | -213 | -8,245 | -26,762 | -38,120 | 4.2% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 988,350 | +211 | +1,443 | -7,526 | -11,650 | 1.9% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,013,171 | -1,517 | +1,273 | +13,383 | +13,171 | 0.3% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,023,269 | -7,085 | +3,590 | +39,559 | +23,269 | 1.2% | 4 | 2.59 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +2,457 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 997,811 | -3,234 | +7,164 | +15,963 | -2,189 | 1.3% | 1 | 1.22 | 23 | 26% | 1.02 |
| v2_trend_carry | CHALLENGER | 1,013,240 | -1,581 | +1,863 | +11,525 | +13,240 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,013,651 | -977 | +20 | +10,912 | +13,651 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,021,144 | -3,886 | +7,266 | +19,259 | +21,144 | 1.1% | 4 | 2.43 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,007,826 | -1,356 | +1,876 | +7,830 | +7,826 | 0.2% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,004,686 | -1,243 | +1,633 | +5,859 | +4,686 | 0.2% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,011,555 | -1,356 | +1,876 | +9,398 | +11,555 | 0.2% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,007,920 | -1,357 | +1,878 | +7,751 | +7,920 | 0.2% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,010,697 | -1,313 | +2,258 | +10,875 | +10,697 | 0.3% | 4 | 0.65 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 1,003,043 | -1,309 | +2,248 | +4,844 | +3,043 | 0.3% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,012,104 | -1,108 | +3,906 | +15,792 | +12,104 | 0.3% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,004,905 | -986 | +1,389 | +10,289 | +4,905 | 0.3% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,006,545 | -1,689 | +1,238 | +10,395 | +6,545 | 0.3% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,013,224 | -1,575 | +943 | +13,341 | +13,224 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,013,224 | -1,575 | +943 | +13,341 | +13,224 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,027,318 | -2,179 | +2,702 | +22,150 | +27,318 | 0.9% | 6 | 2.47 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,001,469 | -4,777 | +4,991 | +11,702 | +1,469 | 0.9% | 6 | 2.36 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,028,768 | -3,144 | +8,917 | +26,551 | +28,768 | 0.8% | 5 | 1.95 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,047,460 | -1,164 | +5,586 | +35,750 | +47,460 | 0.5% | 7 | 1.35 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,047,460 | -1,164 | +5,586 | +35,750 | +47,460 | 0.5% | 7 | 1.35 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,002,379 | -3,257 | +4,822 | +19,890 | +2,379 | 1.5% | 6 | 2.29 | 20 | 20% | 0.12 |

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
