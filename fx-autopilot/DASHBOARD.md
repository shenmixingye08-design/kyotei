# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-02T15:22 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -14,932 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,005,426 | +0 | -4,162 | +5,298 | +5,426 | 0.5% | 0 | 0.00 | 5 | 80% | 2.30 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 981,713 | -4,692 | +4,942 | -34,816 | -18,287 | 5.6% | 1 | 2.14 | 45 | 47% | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,032,319 | -6,453 | +8,306 | +7,421 | +32,319 | 1.9% | 1 | 1.53 | 57 | 51% | 1.20 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,015,185 | +0 | +5,788 | +22,306 | +15,185 | 0.5% | 0 | 0.00 | 15 | 53% | 1.45 |
| regime_switch_v1 | RESEARCH_ONLY | 991,967 | -8,431 | -13,451 | +10,611 | -8,033 | 2.6% | 2 | 2.82 | 68 | 29% | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 993,594 | +8,010 | -1,195 | +31,437 | -6,406 | 2.8% | 3 | 2.85 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 970,338 | +13,522 | +18,354 | +27,878 | -29,662 | 3.0% | 1 | 2.30 | 55 | 29% | 0.59 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,062,057 | +7,374 | +11,528 | +44,881 | +62,057 | 0.3% | 1 | 1.05 | 9 | 78% | 15.87 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 994,824 | -8,881 | -5,442 | -23,573 | -5,176 | 3.2% | 0 | 0.00 | 706 | 48% | 0.97 |
| v12_carry_timed | REJECTED | 1,032,052 | +5,685 | +13,122 | +32,052 | +32,052 | 0.4% | 5 | 2.19 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,019,375 | +2,828 | +11,208 | +19,375 | +19,375 | 0.1% | 2 | 0.83 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,034,828 | -2,649 | +272 | +34,828 | +34,828 | 1.3% | 5 | 2.28 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 999,487 | +1,820 | +5,326 | -513 | -513 | 0.3% | 3 | 1.30 | 3 | 0% | 0.00 |
| v14_term_ratemom | REJECTED | 1,028,791 | +1,852 | +5,306 | +28,791 | +28,791 | 0.1% | 2 | 0.93 | 0 | — | — |
| v16_equity_rebal | REJECTED | 970,125 | +0 | +0 | -29,875 | -29,875 | 3.4% | 0 | 0.00 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 992,681 | +4,528 | +7,030 | -7,319 | -7,319 | 1.4% | 2 | 0.74 | 1 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,010,558 | -54 | -731 | +10,558 | +10,558 | 0.2% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,024,197 | +4,188 | +12,574 | +31,187 | +24,197 | 0.2% | 4 | 2.59 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | -3,747 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,008,003 | +13,588 | +19,499 | +32,654 | +8,003 | 0.1% | 0 | 0.00 | 21 | 29% | 1.17 |
| v2_trend_carry | CHALLENGER | 1,012,633 | +1,477 | +2,144 | +13,267 | +12,633 | 0.1% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,012,413 | -379 | -336 | +12,309 | +12,413 | 0.2% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,028,086 | +11,147 | +19,359 | +30,359 | +28,086 | 0.4% | 4 | 2.41 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,008,804 | +2,766 | +4,040 | +9,438 | +8,804 | 0.1% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,005,849 | +2,241 | +4,342 | +6,173 | +5,849 | 0.1% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,012,533 | +2,766 | +4,040 | +12,724 | +12,533 | 0.1% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,008,899 | +2,769 | +4,045 | +10,746 | +8,899 | 0.1% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,010,021 | +1,697 | +3,421 | +10,213 | +10,021 | 0.1% | 4 | 0.65 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 1,002,359 | +1,683 | +3,346 | +1,216 | +2,359 | 0.4% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,011,624 | +2,339 | +7,182 | +18,616 | +11,624 | 0.1% | 4 | 0.58 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,004,781 | +1,455 | +3,616 | +13,549 | +4,781 | 0.1% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,006,466 | +1,025 | +3,082 | +8,840 | +6,466 | 0.1% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,012,595 | +842 | +1,606 | +14,550 | +12,595 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,012,595 | +842 | +1,606 | +14,550 | +12,595 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,032,699 | +6,612 | +18,028 | +32,699 | +32,699 | 0.4% | 5 | 2.15 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,001,742 | +4,589 | +10,150 | +1,742 | +1,742 | 0.2% | 4 | 1.62 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,027,477 | +5,720 | +16,799 | +27,477 | +27,477 | 0.2% | 4 | 1.58 | 1 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,043,390 | +2,318 | +6,149 | +43,390 | +43,390 | 0.3% | 7 | 1.36 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,043,390 | +2,318 | +6,149 | +43,390 | +43,390 | 0.3% | 7 | 1.36 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 997,245 | +876 | +9,269 | +16,153 | -2,755 | 2.0% | 6 | 2.30 | 20 | 20% | 0.12 |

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
