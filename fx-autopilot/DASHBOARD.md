# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-29T15:24 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,011,734 | -1,631 | +7,824 | +2,146 | +11,734 | 1.1% | 1 | 2.41 | 18 | 61% | 1.59 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 975,199 | -22 | +6,687 | -11,207 | -24,801 | 6.2% | 0 | 0.00 | 57 | 47% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,045,826 | -2,124 | -3,297 | +15,025 | +45,826 | 0.6% | 2 | 3.35 | 76 | 51% | 1.26 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | +0 | -10,754 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 992,258 | -1,988 | -7,683 | -9,095 | -7,742 | 2.7% | 0 | 0.00 | 92 | 30% | 0.96 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,007,131 | +1,728 | -2,518 | +23,680 | +7,131 | 3.2% | 3 | 3.37 | 28 | 18% | 1.02 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 968,193 | +1,589 | +11,778 | +18,227 | -31,807 | 3.2% | 1 | 2.84 | 70 | 29% | 0.70 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,081,506 | +99 | +3,534 | +33,612 | +81,506 | 0.1% | 2 | 1.39 | 13 | 77% | 9.38 |
| v10_carry_vix | REJECTED | 1,000,517 | +3,411 | +7,443 | +7,443 | +517 | 1.1% | 6 | 2.37 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 986,824 | -2,035 | +3,199 | -17,300 | -13,176 | 4.0% | 0 | 0.00 | 975 | 48% | 0.95 |
| v12_carry_timed | REJECTED | 1,048,801 | +2,558 | +10,360 | +26,840 | +48,801 | 0.0% | 5 | 2.05 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,033,594 | +1,114 | +6,070 | +23,514 | +33,594 | 0.1% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,059,748 | -532 | -533 | +28,660 | +59,748 | 0.7% | 6 | 2.56 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 988,529 | +2,463 | +6,063 | -6,492 | -11,471 | 1.4% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,049,239 | -1,119 | -977 | +26,947 | +49,239 | 0.7% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 961,967 | +1,233 | +7,084 | -8,159 | -38,033 | 4.2% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 998,960 | +1,686 | +7,407 | +10,710 | -1,040 | 0.8% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,022,682 | -663 | +78 | +14,478 | +22,682 | 0.6% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,058,630 | -673 | +5,804 | +48,410 | +58,630 | 0.2% | 4 | 2.51 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,004,970 | -3,652 | +7,024 | +15,311 | +4,970 | 0.7% | 0 | 0.00 | 29 | 31% | 1.07 |
| v2_trend_carry | CHALLENGER | 1,020,752 | -270 | +1,064 | +10,922 | +20,752 | 0.2% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,021,577 | -328 | +853 | +10,170 | +21,577 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,045,503 | +2,102 | +15,092 | +32,233 | +45,503 | 0.2% | 4 | 2.79 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,011,508 | -270 | +1,024 | +6,361 | +11,508 | 0.3% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,009,143 | -272 | +999 | +7,096 | +9,143 | 0.2% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,015,237 | -270 | +1,024 | +6,361 | +15,237 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,843 | -269 | +1,068 | +6,604 | +11,843 | 0.3% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,018,663 | -237 | +1,972 | +12,643 | +18,663 | 0.2% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,013,932 | +156 | +2,886 | +15,555 | +13,932 | 0.2% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,021,247 | +478 | +2,920 | +15,688 | +21,247 | 0.1% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,012,785 | +511 | +2,689 | +11,197 | +12,785 | 0.1% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,016,453 | -213 | +1,485 | +13,742 | +16,453 | 0.1% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,020,771 | -267 | +1,072 | +10,798 | +20,771 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,020,771 | -267 | +1,072 | +10,798 | +20,771 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,052,194 | +2,491 | +10,323 | +32,281 | +52,194 | 0.0% | 5 | 2.01 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,024,506 | -986 | +3,237 | +30,826 | +24,506 | 0.8% | 5 | 1.89 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,056,936 | +1,918 | +9,408 | +42,816 | +56,936 | 0.6% | 5 | 1.90 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,066,091 | +759 | +4,473 | +30,232 | +66,091 | 0.9% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,066,091 | +759 | +4,473 | +30,232 | +66,091 | 0.9% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,031,074 | +495 | +6,371 | +44,056 | +31,074 | 0.9% | 6 | 2.23 | 21 | 24% | 0.22 |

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
