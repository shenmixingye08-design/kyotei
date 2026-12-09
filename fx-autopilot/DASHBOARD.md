# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-09T00:01 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -8,356 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,007,211 | +0 | +1,785 | +7,083 | +7,211 | 0.3% | 0 | 0.00 | 6 | 83% | 2.73 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 976,591 | +0 | -154 | -21,196 | -23,409 | 6.1% | 0 | 0.00 | 48 | 46% | 0.80 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,031,612 | +0 | +139 | -1,151 | +31,612 | 2.0% | 0 | 0.00 | 62 | 52% | 1.22 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,019,300 | -2,561 | +4,114 | +19,298 | +19,300 | 0.5% | 1 | 1.84 | 16 | 56% | 1.67 |
| regime_switch_v1 | RESEARCH_ONLY | 1,011,722 | +0 | +18,642 | +42,020 | +11,722 | 0.6% | 0 | 0.00 | 74 | 32% | 1.07 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,000,687 | +5,112 | +5,683 | +37,290 | +687 | 2.1% | 3 | 2.83 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 966,964 | +439 | -962 | +3,490 | -33,036 | 3.3% | 2 | 4.11 | 58 | 29% | 0.73 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,057,687 | +1,377 | -3,103 | +40,511 | +57,687 | 0.7% | 3 | 2.54 | 9 | 78% | 15.87 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 991,457 | +3,163 | -8,504 | -16,130 | -8,543 | 3.5% | 0 | 0.00 | 771 | 47% | 0.96 |
| v12_carry_timed | REJECTED | 1,029,288 | +1,749 | -4,307 | +22,676 | +29,288 | 0.8% | 6 | 2.50 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,018,120 | +1,707 | -79 | +20,784 | +18,120 | 0.5% | 3 | 1.15 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,035,537 | -1,570 | -2,296 | +29,545 | +35,537 | 1.2% | 6 | 2.62 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 991,929 | -2,458 | -9,988 | -2,972 | -8,071 | 1.1% | 5 | 1.97 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,028,157 | -2,458 | -797 | +24,223 | +28,157 | 0.9% | 4 | 1.67 | 0 | — | — |
| v16_equity_rebal | REJECTED | 963,536 | +1,655 | -6,589 | -25,867 | -36,464 | 4.1% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 991,105 | +2,755 | -444 | -3,936 | -8,895 | 1.6% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,012,905 | -266 | +1,291 | +12,727 | +12,905 | 0.4% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,023,407 | +139 | -646 | +40,829 | +23,407 | 1.2% | 4 | 2.59 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +2,633 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 996,881 | -930 | -8,002 | +15,445 | -3,119 | 1.4% | 0 | 0.00 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,013,522 | +282 | +575 | +11,701 | +13,522 | 0.2% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,013,593 | -58 | +662 | +10,733 | +13,593 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,025,500 | +4,356 | -425 | +24,173 | +25,500 | 0.7% | 4 | 2.41 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,009,188 | +1,362 | +578 | +9,272 | +9,188 | 0.1% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,005,406 | +720 | -81 | +6,854 | +5,406 | 0.2% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,012,918 | +1,362 | +578 | +10,654 | +12,918 | 0.1% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,009,283 | +1,364 | +578 | +9,195 | +9,283 | 0.1% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,011,025 | +328 | +665 | +11,290 | +11,025 | 0.3% | 4 | 0.65 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 1,003,365 | +322 | +666 | +5,254 | +3,365 | 0.3% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,012,883 | +779 | +1,812 | +16,923 | +12,883 | 0.2% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,005,102 | +196 | -161 | +10,779 | +5,102 | 0.2% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,006,426 | -119 | -85 | +10,566 | +6,426 | 0.4% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,013,505 | +281 | +595 | +13,690 | +13,505 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,013,505 | +281 | +595 | +13,690 | +13,505 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,031,119 | +3,801 | -1,247 | +27,441 | +31,119 | 0.6% | 6 | 2.46 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,003,147 | +1,678 | +2,409 | +14,799 | +3,147 | 0.7% | 6 | 2.36 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,030,216 | +1,449 | +3,873 | +29,811 | +30,216 | 0.7% | 5 | 1.95 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,047,912 | +452 | +2,916 | +36,436 | +47,912 | 0.5% | 7 | 1.35 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,047,912 | +452 | +2,916 | +36,436 | +47,912 | 0.5% | 7 | 1.35 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,000,863 | -1,516 | +1,394 | +19,239 | +863 | 1.6% | 6 | 2.29 | 20 | 20% | 0.12 |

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
