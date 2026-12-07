# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-07T08:44 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -7,738 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,005,426 | +0 | -2,956 | +5,298 | +5,426 | 0.5% | 0 | 0.00 | 5 | 80% | 2.30 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 976,591 | +0 | -9,814 | -21,196 | -23,409 | 6.1% | 0 | 0.00 | 48 | 46% | 0.80 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,031,414 | +115 | +613 | +217 | +31,414 | 2.0% | 1 | 0.10 | 61 | 51% | 1.22 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,022,219 | -824 | +2,086 | +22,218 | +22,219 | 0.2% | 1 | 1.84 | 16 | 56% | 1.67 |
| regime_switch_v1 | RESEARCH_ONLY | 1,009,905 | +1,501 | +6,487 | +40,203 | +9,905 | 0.8% | 1 | 1.36 | 73 | 32% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 999,177 | -1,025 | +12,330 | +37,428 | -823 | 2.3% | 3 | 2.83 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 966,379 | +0 | +14,225 | +4,216 | -33,621 | 3.4% | 0 | 0.00 | 57 | 30% | 0.74 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,060,214 | -189 | +8,885 | +43,039 | +60,214 | 0.5% | 1 | 1.05 | 9 | 78% | 15.87 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 991,183 | +270 | -12,544 | -16,404 | -8,817 | 3.6% | 5 | 2.04 | 746 | 47% | 0.96 |
| v12_carry_timed | REJECTED | 1,031,066 | -321 | +5,926 | +22,500 | +31,066 | 0.6% | 6 | 2.50 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,019,434 | +675 | +7,089 | +21,165 | +19,434 | 0.3% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,037,713 | +28 | +2,591 | +32,630 | +37,713 | 1.0% | 6 | 2.61 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 994,832 | -110 | -2,706 | -1,783 | -5,168 | 0.8% | 5 | 1.96 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,032,680 | -346 | +8,479 | +28,638 | +32,680 | 0.5% | 4 | 1.67 | 0 | — | — |
| v16_equity_rebal | REJECTED | 963,417 | +623 | -6,708 | -25,226 | -36,583 | 4.1% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 989,370 | +704 | +1,379 | -6,506 | -10,630 | 1.8% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,014,037 | -285 | +4,095 | +14,249 | +14,037 | 0.3% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,029,257 | -357 | +14,798 | +45,547 | +29,257 | 0.7% | 4 | 2.58 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +2,457 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,000,372 | +14 | +9,609 | +18,525 | +372 | 1.0% | 1 | 1.22 | 23 | 26% | 1.02 |
| v2_trend_carry | CHALLENGER | 1,014,464 | -130 | +3,840 | +12,750 | +14,464 | 0.1% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,014,247 | -197 | +1,831 | +11,507 | +14,247 | 0.2% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,025,316 | +20 | +11,193 | +23,432 | +25,316 | 0.7% | 4 | 2.42 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,009,071 | -52 | +3,352 | +9,074 | +9,071 | 0.1% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,005,851 | -21 | +3,255 | +7,024 | +5,851 | 0.1% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,012,800 | -52 | +3,352 | +10,643 | +12,800 | 0.1% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,009,165 | -53 | +3,355 | +8,997 | +9,165 | 0.1% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,011,594 | -224 | +4,383 | +11,772 | +11,594 | 0.2% | 4 | 0.65 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 1,003,936 | -223 | +4,369 | +5,737 | +3,936 | 0.2% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,013,240 | +42 | +6,262 | +16,928 | +13,240 | 0.1% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,005,667 | -220 | +3,034 | +11,050 | +5,667 | 0.2% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,007,894 | -132 | +4,016 | +11,744 | +7,894 | 0.2% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,014,443 | -130 | +3,370 | +14,560 | +14,443 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,014,443 | -130 | +3,370 | +14,560 | +14,443 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,030,568 | +520 | +7,800 | +25,400 | +30,568 | 0.6% | 6 | 2.46 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,005,297 | -382 | +10,156 | +15,531 | +5,297 | 0.5% | 6 | 2.35 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,031,600 | -321 | +14,177 | +29,383 | +31,600 | 0.6% | 5 | 1.94 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,047,997 | -483 | +8,865 | +36,287 | +47,997 | 0.5% | 7 | 1.35 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,047,997 | -483 | +8,865 | +36,287 | +47,997 | 0.5% | 7 | 1.35 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,004,682 | -672 | +12,436 | +22,193 | +4,682 | 1.2% | 6 | 2.28 | 20 | 20% | 0.12 |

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
