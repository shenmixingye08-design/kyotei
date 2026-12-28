# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-28T07:01 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,008,401 | +4,490 | -576 | -1,187 | +8,401 | 0.8% | 0 | 0.00 | 14 | 64% | 1.42 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 976,649 | +0 | +8,137 | -9,757 | -23,351 | 6.1% | 0 | 0.00 | 55 | 47% | 0.82 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,049,124 | +0 | +1,520 | +18,323 | +49,124 | 0.3% | 0 | 0.00 | 75 | 52% | 1.30 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | +0 | -10,754 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 994,680 | +0 | -9,955 | -6,672 | -5,320 | 2.4% | 0 | 0.00 | 89 | 30% | 0.97 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,005,637 | +1,899 | -6,936 | +22,186 | +5,637 | 3.3% | 1 | 0.41 | 28 | 18% | 1.02 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 964,190 | +12,427 | -4,487 | +14,224 | -35,810 | 3.6% | 1 | 2.85 | 70 | 29% | 0.70 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,080,405 | +4,015 | +850 | +32,511 | +80,405 | 0.2% | 2 | 1.39 | 12 | 75% | 9.20 |
| v10_carry_vix | REJECTED | 995,218 | +5,790 | +2,144 | +2,144 | -4,782 | 1.7% | 6 | 2.38 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 988,359 | +5,007 | -2,842 | -15,765 | -11,641 | 3.8% | 5 | 1.93 | 950 | 48% | 0.94 |
| v12_carry_timed | REJECTED | 1,045,062 | +7,642 | +1,390 | +23,101 | +45,062 | 0.3% | 5 | 2.06 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,031,287 | +3,941 | +2,191 | +21,208 | +31,287 | 0.0% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,060,294 | +6,614 | -3,157 | +29,206 | +60,294 | 0.7% | 6 | 2.56 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 985,718 | +3,851 | -451 | -9,303 | -14,282 | 1.7% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,050,660 | +5,401 | -1,726 | +28,367 | +50,660 | 0.6% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 959,591 | +3,344 | +5,508 | -10,535 | -40,409 | 4.5% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 996,410 | +4,114 | +4,256 | +8,160 | -3,590 | 1.1% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,023,585 | +3,564 | -887 | +15,381 | +23,585 | 0.5% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,057,996 | +9,107 | +1,214 | +47,776 | +57,996 | 0.3% | 4 | 2.51 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,006,918 | +8,772 | +3,978 | +17,259 | +6,918 | 0.4% | 1 | 1.93 | 27 | 30% | 0.97 |
| v2_trend_carry | CHALLENGER | 1,020,830 | +2,475 | -105 | +10,999 | +20,830 | 0.2% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,022,009 | +2,611 | +85 | +10,602 | +22,009 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,040,763 | +9,602 | +7,673 | +27,493 | +40,763 | 0.0% | 4 | 2.80 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,011,586 | +2,475 | +16 | +6,439 | +11,586 | 0.3% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,009,226 | +2,460 | +1 | +7,179 | +9,226 | 0.2% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,015,315 | +2,475 | +16 | +6,439 | +15,315 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,920 | +2,477 | -103 | +6,681 | +11,920 | 0.3% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,018,866 | +3,324 | +785 | +12,846 | +18,866 | 0.2% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,013,334 | +2,473 | +864 | +14,957 | +13,334 | 0.2% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,020,594 | +2,855 | +421 | +15,035 | +20,594 | 0.2% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,012,053 | +2,444 | +176 | +10,465 | +12,053 | 0.2% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,016,450 | +2,566 | +442 | +13,739 | +16,450 | 0.1% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,020,848 | +2,468 | -93 | +10,875 | +20,848 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,020,848 | +2,468 | -93 | +10,875 | +20,848 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,048,296 | +6,793 | +1,564 | +28,384 | +48,296 | 0.2% | 5 | 2.02 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,025,360 | +8,454 | +121 | +31,680 | +25,360 | 0.7% | 5 | 1.89 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,054,552 | +9,075 | +354 | +40,433 | +54,552 | 0.8% | 5 | 1.90 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,065,711 | +6,882 | -1,009 | +29,853 | +65,711 | 0.9% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,065,711 | +6,882 | -1,009 | +29,853 | +65,711 | 0.9% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,030,245 | +9,706 | -1,413 | +43,227 | +30,245 | 1.0% | 6 | 2.23 | 21 | 24% | 0.22 |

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
