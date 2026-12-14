# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-14T14:56 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,011,603 | +1,185 | +3,852 | +3,333 | +11,603 | 0.5% | 2 | 4.95 | 10 | 80% | 2.67 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 977,291 | -810 | +700 | -16,847 | -22,709 | 6.0% | 1 | 2.98 | 49 | 47% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,047,855 | -2,433 | +16,243 | +20,358 | +47,855 | 0.4% | 2 | 2.94 | 66 | 53% | 1.35 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,014,183 | +0 | -8,600 | +19,301 | +14,183 | 1.0% | 0 | 0.00 | 18 | 50% | 1.33 |
| regime_switch_v1 | RESEARCH_ONLY | 1,000,554 | +2,633 | -11,168 | +37,464 | +554 | 1.7% | 2 | 2.99 | 80 | 31% | 0.99 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,016,636 | +10,077 | +21,133 | +33,589 | +16,636 | 0.6% | 3 | 2.85 | 25 | 12% | 0.19 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 971,042 | +0 | +4,662 | +12,801 | -28,958 | 2.9% | 0 | 0.00 | 63 | 32% | 0.80 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,070,524 | +6,007 | +14,019 | +45,686 | +70,524 | 0.0% | 2 | 1.30 | 11 | 73% | 8.13 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 985,932 | +5,555 | -2,257 | -23,627 | -14,068 | 4.1% | 0 | 0.00 | 826 | 47% | 0.94 |
| v12_carry_timed | REJECTED | 1,044,276 | +4,381 | +18,096 | +22,277 | +44,276 | 0.1% | 6 | 2.47 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,024,794 | +1,278 | +8,125 | +15,061 | +24,794 | 0.1% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,052,403 | +3,948 | +16,332 | +30,004 | +52,403 | 0.0% | 6 | 2.58 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 992,847 | -94 | -532 | -2,518 | -7,153 | 1.0% | 5 | 1.96 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,040,111 | +2,919 | +9,370 | +25,706 | +40,111 | 0.0% | 4 | 1.65 | 0 | — | — |
| v16_equity_rebal | REJECTED | 959,539 | -1,113 | -3,405 | -18,625 | -40,461 | 4.5% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 993,695 | +886 | +4,766 | -1,858 | -6,305 | 1.3% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,020,226 | +2,408 | +7,175 | +16,376 | +20,226 | 0.0% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,043,126 | +5,557 | +19,631 | +48,377 | +43,126 | 0.0% | 4 | 2.54 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +6,706 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 998,884 | +2,003 | +1,291 | +15,817 | -1,116 | 1.2% | 2 | 1.95 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,018,444 | +1,562 | +5,277 | +11,921 | +18,444 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,018,946 | +1,807 | +5,298 | +12,191 | +18,946 | 0.0% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,036,394 | +4,421 | +14,919 | +21,967 | +36,394 | 0.1% | 4 | 2.39 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,013,055 | +1,578 | +5,258 | +8,836 | +13,055 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,009,127 | +1,297 | +4,343 | +7,595 | +9,127 | 0.0% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,016,784 | +1,578 | +5,258 | +9,819 | +16,784 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,013,153 | +1,579 | +5,263 | +8,758 | +13,153 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,015,050 | +2,267 | +4,293 | +11,441 | +15,050 | 0.0% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,009,439 | +2,266 | +6,337 | +9,890 | +9,439 | 0.0% | 4 | 0.65 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,018,197 | +1,558 | +6,171 | +14,533 | +18,197 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,010,671 | +1,670 | +6,197 | +11,194 | +10,671 | 0.0% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,012,010 | +1,617 | +5,361 | +12,617 | +12,010 | 0.0% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,018,429 | +1,557 | +5,282 | +13,124 | +18,429 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,018,429 | +1,557 | +5,282 | +13,124 | +18,429 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,046,603 | +4,027 | +20,442 | +22,278 | +46,603 | 0.1% | 6 | 2.42 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,019,208 | +5,548 | +17,766 | +25,294 | +19,208 | 0.0% | 6 | 2.32 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,049,060 | +5,507 | +21,364 | +34,971 | +49,060 | 0.1% | 5 | 1.91 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,062,909 | +4,727 | +16,457 | +35,165 | +62,909 | 0.0% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,062,909 | +4,727 | +16,457 | +35,165 | +62,909 | 0.0% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,021,812 | +5,499 | +20,950 | +41,698 | +21,812 | 0.1% | 6 | 2.24 | 20 | 20% | 0.12 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.91 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.3% | 0.88 | -0.39 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -10.6% | 0.84 | -1.08 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.71 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -6.3% | 0.81 | -0.82 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.17 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.57 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.17 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -4.5% | 0.80 | -0.52 | 1.09 |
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
