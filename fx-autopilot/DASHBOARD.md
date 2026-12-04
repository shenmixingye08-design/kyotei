# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-04T21:29 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -12,257 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,005,426 | +0 | -4,162 | +5,298 | +5,426 | 0.5% | 0 | 0.00 | 5 | 80% | 2.30 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 976,591 | -3,481 | -9,814 | -26,027 | -23,409 | 6.1% | 0 | 0.00 | 48 | 46% | 0.80 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,031,295 | -2,386 | +494 | +1,190 | +31,295 | 2.0% | 1 | 0.10 | 61 | 51% | 1.22 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,023,013 | +2,661 | +3,570 | +23,011 | +23,013 | 0.0% | 1 | 1.84 | 16 | 56% | 1.67 |
| regime_switch_v1 | RESEARCH_ONLY | 1,008,357 | -2,913 | +7,004 | +38,655 | +8,357 | 1.0% | 1 | 1.36 | 73 | 32% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,000,261 | +2,713 | +16,326 | +35,105 | +261 | 2.2% | 3 | 2.83 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 966,379 | -2,474 | +15,878 | +14,196 | -33,621 | 3.4% | 0 | 0.00 | 57 | 30% | 0.74 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,060,324 | -1,303 | +11,804 | +43,148 | +60,324 | 0.5% | 1 | 1.05 | 9 | 78% | 15.87 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 990,988 | -3,792 | -13,136 | -13,233 | -9,012 | 3.6% | 2 | 1.01 | 739 | 47% | 0.96 |
| v12_carry_timed | REJECTED | 1,030,404 | -5,293 | +8,003 | +27,888 | +30,404 | 0.6% | 6 | 2.50 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,018,596 | -3,302 | +8,136 | +19,139 | +18,596 | 0.4% | 3 | 1.15 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,036,644 | -5,662 | +4,898 | +47,488 | +36,644 | 1.1% | 6 | 2.62 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 994,412 | -6,240 | -850 | -7,570 | -5,588 | 0.8% | 5 | 1.96 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,032,747 | -2,208 | +10,127 | +36,528 | +32,747 | 0.5% | 4 | 1.67 | 0 | — | — |
| v16_equity_rebal | REJECTED | 962,891 | -4,717 | -7,234 | -39,454 | -37,109 | 4.1% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 988,808 | -2,637 | +460 | -17,370 | -11,192 | 1.8% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,014,287 | +495 | +5,776 | +14,287 | +14,287 | 0.2% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,029,098 | -3,428 | +18,028 | +41,050 | +29,098 | 0.7% | 4 | 2.58 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | -3,356 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,000,015 | -7,429 | +10,023 | +22,215 | +15 | 1.1% | 1 | 1.22 | 23 | 26% | 1.02 |
| v2_trend_carry | CHALLENGER | 1,014,516 | +66 | +4,554 | +16,404 | +14,516 | 0.1% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,014,422 | -57 | +2,841 | +16,498 | +14,422 | 0.2% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,025,228 | -1,662 | +11,730 | +22,592 | +25,228 | 0.7% | 4 | 2.42 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,009,106 | +319 | +3,818 | +10,492 | +9,106 | 0.1% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,005,836 | -612 | +3,660 | +6,196 | +5,836 | 0.1% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,012,835 | +319 | +3,818 | +14,281 | +12,835 | 0.1% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,009,200 | +319 | +3,822 | +10,415 | +9,200 | 0.1% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,011,785 | -241 | +5,548 | +11,123 | +11,785 | 0.2% | 4 | 0.65 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 1,004,126 | -239 | +5,533 | +2,344 | +4,126 | 0.2% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,013,163 | -345 | +7,363 | +20,121 | +13,163 | 0.2% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,005,616 | -982 | +3,898 | +15,431 | +5,616 | 0.2% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,007,899 | -978 | +4,956 | +12,187 | +7,899 | 0.2% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,014,491 | +71 | +4,320 | +19,128 | +14,491 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,014,491 | +71 | +4,320 | +19,128 | +14,491 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,029,017 | -6,091 | +8,627 | +26,524 | +29,017 | 0.8% | 6 | 2.47 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,005,529 | -1 | +11,457 | +2,841 | +5,529 | 0.5% | 6 | 2.35 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,031,367 | -2,186 | +16,650 | +29,009 | +31,367 | 0.6% | 5 | 1.94 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,048,077 | -645 | +11,756 | +50,770 | +48,077 | 0.5% | 7 | 1.35 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,048,077 | -645 | +11,756 | +50,770 | +48,077 | 0.5% | 7 | 1.35 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,004,464 | -3,238 | +16,702 | +24,001 | +4,464 | 1.3% | 6 | 2.28 | 20 | 20% | 0.12 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.92 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.3% | 0.88 | -0.40 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -9.8% | 0.85 | -1.02 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.72 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -5.9% | 0.82 | -0.78 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.19 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.59 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.17 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -5.4% | 0.76 | -0.66 | 1.09 |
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
