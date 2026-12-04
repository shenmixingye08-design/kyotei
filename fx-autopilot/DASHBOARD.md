# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-04T10:03 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -18,838 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,005,426 | +0 | -4,162 | +5,298 | +5,426 | 0.5% | 0 | 0.00 | 5 | 80% | 2.30 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 979,870 | -496 | +1,462 | -26,359 | -20,130 | 5.8% | 1 | 1.62 | 47 | 47% | 0.83 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,028,425 | -7,166 | -2,376 | +1,233 | +28,425 | 2.3% | 2 | 2.81 | 59 | 51% | 1.25 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,022,861 | +7,676 | +7,866 | +26,101 | +22,861 | 0.0% | 0 | 0.00 | 16 | 56% | 1.67 |
| regime_switch_v1 | RESEARCH_ONLY | 1,010,072 | +6,730 | +8,719 | +33,603 | +10,072 | 0.8% | 3 | 4.15 | 70 | 30% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,006,371 | +11,424 | +27,205 | +40,609 | +6,371 | 1.6% | 3 | 2.81 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 968,558 | -890 | +16,493 | +16,304 | -31,442 | 3.1% | 1 | 1.62 | 56 | 30% | 0.75 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,063,208 | +2,943 | +19,001 | +46,032 | +63,208 | 0.2% | 1 | 1.05 | 9 | 78% | 15.87 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 995,035 | -1,716 | -10,501 | -11,825 | -4,965 | 3.2% | 5 | 2.03 | 731 | 47% | 0.97 |
| v12_carry_timed | REJECTED | 1,035,968 | +2,636 | +16,095 | +36,010 | +35,968 | 0.1% | 6 | 2.49 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,021,371 | +1,038 | +12,354 | +23,647 | +21,371 | 0.1% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,043,576 | +981 | +15,677 | +55,297 | +43,576 | 0.4% | 6 | 2.60 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 997,554 | -3,005 | +4,018 | -2,859 | -2,446 | 0.5% | 5 | 1.95 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,037,533 | +2,487 | +17,319 | +42,377 | +37,533 | 0.0% | 4 | 1.66 | 0 | — | — |
| v16_equity_rebal | REJECTED | 964,197 | -2,521 | -5,929 | -37,732 | -35,803 | 4.0% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 990,715 | +953 | +1,997 | -13,963 | -9,285 | 1.6% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,016,139 | +2,540 | +9,873 | +16,139 | +16,139 | 0.0% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,035,699 | +4,470 | +29,836 | +50,496 | +35,699 | 0.0% | 4 | 2.56 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | -4,183 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,007,316 | -687 | +18,812 | +30,451 | +7,316 | 0.3% | 3 | 2.95 | 21 | 29% | 1.17 |
| v2_trend_carry | CHALLENGER | 1,015,635 | +1,506 | +6,758 | +17,918 | +15,635 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,016,099 | +1,837 | +5,806 | +18,357 | +16,099 | 0.0% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,028,327 | +3,624 | +16,093 | +28,187 | +28,327 | 0.4% | 4 | 2.41 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,009,670 | +1,499 | +5,152 | +11,694 | +9,670 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,007,052 | +1,076 | +5,569 | +8,142 | +7,052 | 0.0% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,013,399 | +1,499 | +5,152 | +15,240 | +13,399 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,009,766 | +1,500 | +5,157 | +11,619 | +9,766 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,013,871 | +2,254 | +9,201 | +13,939 | +13,871 | 0.0% | 4 | 0.64 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 1,006,207 | +2,249 | +9,178 | +4,686 | +6,207 | 0.0% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,014,637 | +2,032 | +9,780 | +22,215 | +14,637 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,007,463 | +1,407 | +6,718 | +17,607 | +7,463 | 0.0% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,009,939 | +1,362 | +8,420 | +14,866 | +9,939 | 0.0% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,015,606 | +1,505 | +6,851 | +20,882 | +15,606 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,015,606 | +1,505 | +6,851 | +20,882 | +15,606 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,034,512 | +2,117 | +15,341 | +34,714 | +34,512 | 0.2% | 6 | 2.45 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,009,456 | +5,247 | +17,111 | +9,411 | +9,456 | 0.0% | 6 | 2.34 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,037,080 | +6,064 | +24,499 | +36,863 | +37,080 | 0.0% | 5 | 1.93 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,052,475 | +5,054 | +18,944 | +55,865 | +52,475 | 0.0% | 7 | 1.35 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,052,475 | +5,054 | +18,944 | +55,865 | +52,475 | 0.0% | 7 | 1.35 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,011,499 | +5,304 | +28,222 | +31,572 | +11,499 | 0.6% | 6 | 2.27 | 20 | 20% | 0.12 |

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
