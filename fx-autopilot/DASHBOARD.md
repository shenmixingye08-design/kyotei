# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-03T17:40 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -18,341 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,005,426 | +0 | -4,162 | +5,298 | +5,426 | 0.5% | 0 | 0.00 | 5 | 80% | 2.30 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 981,588 | -84 | -46 | -31,420 | -18,412 | 5.6% | 1 | 2.76 | 46 | 48% | 0.84 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,035,518 | -168 | +4,716 | +11,387 | +35,518 | 1.6% | 2 | 2.99 | 58 | 52% | 1.27 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,020,249 | +5,064 | +5,304 | +27,370 | +20,249 | 0.0% | 1 | 1.89 | 15 | 53% | 1.45 |
| regime_switch_v1 | RESEARCH_ONLY | 1,013,098 | +15,217 | +11,746 | +35,151 | +13,098 | 0.5% | 3 | 4.63 | 69 | 30% | 1.03 |
| trend_donchian_v1 | RESEARCH_ONLY | 997,189 | +1,442 | +12,371 | +33,344 | -2,811 | 2.5% | 3 | 2.84 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 967,945 | -2,155 | +19,736 | +16,985 | -32,055 | 3.2% | 1 | 1.62 | 56 | 30% | 0.75 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,061,567 | -370 | +16,928 | +44,391 | +61,567 | 0.3% | 1 | 1.05 | 9 | 78% | 15.87 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 994,623 | +2,578 | -11,330 | -20,332 | -5,377 | 3.2% | 5 | 1.92 | 721 | 48% | 0.98 |
| v12_carry_timed | REJECTED | 1,034,568 | +1,173 | +14,987 | +31,149 | +34,568 | 0.1% | 6 | 2.49 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,021,340 | +625 | +13,441 | +20,338 | +21,340 | 0.0% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,040,766 | +2,138 | +11,667 | +44,295 | +40,766 | 0.7% | 6 | 2.61 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 999,907 | -621 | +5,497 | +1,242 | -93 | 0.3% | 5 | 1.95 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,033,987 | +3,415 | +13,639 | +34,175 | +33,987 | 0.3% | 4 | 1.66 | 0 | — | — |
| v16_equity_rebal | REJECTED | 967,797 | -2,328 | -2,328 | -30,599 | -32,203 | 3.6% | 4 | 1.52 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 991,369 | -512 | +3,750 | -11,519 | -8,631 | 1.6% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,013,453 | +1,404 | +5,562 | +13,453 | +13,453 | 0.1% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,031,334 | +3,215 | +26,011 | +42,210 | +31,334 | 0.1% | 4 | 2.57 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | -4,453 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,006,736 | -1,267 | +18,232 | +36,961 | +6,736 | 0.4% | 1 | 1.21 | 21 | 29% | 1.17 |
| v2_trend_carry | CHALLENGER | 1,014,228 | +681 | +4,867 | +14,520 | +14,228 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,014,250 | +922 | +3,314 | +14,438 | +14,250 | 0.0% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,026,848 | -1,065 | +16,595 | +23,343 | +26,848 | 0.5% | 4 | 2.41 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,008,775 | -186 | +4,195 | +9,067 | +8,775 | 0.1% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,006,330 | +153 | +5,209 | +6,312 | +6,330 | 0.0% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,012,504 | -186 | +4,195 | +12,354 | +12,504 | 0.1% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,008,870 | -187 | +4,200 | +9,380 | +8,870 | 0.1% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,011,789 | +869 | +6,317 | +11,062 | +11,789 | 0.0% | 4 | 0.65 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 1,004,127 | +871 | +6,313 | +2,555 | +4,127 | 0.2% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,013,212 | +971 | +8,755 | +18,570 | +13,212 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,006,229 | +839 | +5,446 | +13,542 | +6,229 | 0.0% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,008,547 | +1,011 | +7,022 | +10,736 | +8,547 | 0.0% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,014,199 | +690 | +4,941 | +16,440 | +14,199 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,014,199 | +690 | +4,941 | +16,440 | +14,199 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,033,953 | +195 | +16,812 | +29,754 | +33,953 | 0.2% | 6 | 2.45 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,004,959 | +2,201 | +14,023 | +5,132 | +4,959 | 0.0% | 6 | 2.35 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,032,334 | +3,728 | +20,737 | +29,342 | +32,334 | 0.0% | 5 | 1.94 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,047,840 | +2,678 | +12,665 | +45,778 | +47,840 | 0.0% | 7 | 1.35 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,047,840 | +2,678 | +12,665 | +45,778 | +47,840 | 0.0% | 7 | 1.35 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,005,994 | +5,126 | +21,823 | +26,149 | +5,994 | 1.1% | 6 | 2.28 | 20 | 20% | 0.12 |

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
