# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-25T01:31 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,003,910 | +0 | -5,066 | -5,678 | +3,910 | 1.3% | 0 | 0.00 | 13 | 62% | 1.19 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 976,131 | +5,641 | -74 | +554 | -23,869 | 6.1% | 1 | 2.84 | 54 | 46% | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,049,124 | +0 | +3,300 | +20,464 | +49,124 | 0.3% | 0 | 0.00 | 75 | 52% | 1.30 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | +0 | -1,225 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 995,133 | -1,392 | -9,502 | -7,420 | -4,867 | 2.4% | 1 | 0.17 | 88 | 31% | 0.98 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,008,524 | -2,480 | -10,150 | +25,988 | +8,524 | 3.0% | 2 | 1.62 | 27 | 19% | 1.09 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 956,822 | +56 | -15,807 | +4,839 | -43,178 | 4.3% | 2 | 4.87 | 69 | 29% | 0.71 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,078,344 | -1,979 | +2,638 | +33,257 | +78,344 | 0.4% | 2 | 1.40 | 12 | 75% | 9.20 |
| v10_carry_vix | REJECTED | 991,298 | -1,776 | -1,776 | -1,776 | -8,702 | 2.0% | 6 | 2.39 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 983,352 | -1,349 | -9,175 | -14,381 | -16,648 | 4.3% | 0 | 0.00 | 950 | 48% | 0.94 |
| v12_carry_timed | REJECTED | 1,040,000 | -2,863 | +234 | +20,293 | +40,000 | 0.8% | 5 | 2.07 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,029,013 | -1,517 | +4,513 | +20,249 | +29,013 | 0.2% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,059,740 | -5,444 | -1,588 | +29,115 | +59,740 | 0.7% | 6 | 2.56 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 982,997 | -1,721 | -2,569 | -11,227 | -17,003 | 2.0% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,050,231 | -4,503 | +538 | +29,645 | +50,231 | 0.6% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 957,262 | +1,869 | +6,115 | -12,864 | -42,738 | 4.7% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 993,492 | +821 | +4,135 | +6,124 | -6,508 | 1.4% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,022,167 | -1,919 | -1,628 | +14,668 | +22,167 | 0.6% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,053,907 | -5,170 | +4,407 | +47,271 | +53,907 | 0.7% | 4 | 2.52 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,000,042 | +1,085 | -2,898 | +11,539 | +42 | 1.1% | 1 | 1.94 | 27 | 30% | 0.97 |
| v2_trend_carry | CHALLENGER | 1,019,589 | -1,168 | -163 | +10,575 | +19,589 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,020,847 | -1,099 | -305 | +9,869 | +20,847 | 0.4% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,034,878 | +1,604 | +5,471 | +25,263 | +34,878 | 0.4% | 4 | 2.81 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,010,345 | -1,168 | -251 | +6,172 | +10,345 | 0.5% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,007,998 | -1,170 | -264 | +6,880 | +7,998 | 0.3% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,014,074 | -1,168 | -251 | +6,172 | +14,074 | 0.5% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,010,677 | -1,167 | -161 | +6,414 | +10,677 | 0.4% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,017,146 | -1,011 | +321 | +12,020 | +17,146 | 0.4% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,012,120 | -561 | +905 | +14,754 | +12,120 | 0.3% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,018,636 | -1,073 | -177 | +14,049 | +18,636 | 0.4% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,010,379 | -965 | -559 | +9,560 | +10,379 | 0.4% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,015,377 | -1,396 | +1,158 | +13,614 | +15,377 | 0.2% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,019,612 | -1,165 | -147 | +10,420 | +19,612 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,019,612 | -1,165 | -147 | +10,420 | +19,612 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,043,668 | -2,791 | +1,575 | +25,301 | +43,668 | 0.7% | 5 | 2.03 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,021,478 | -3,876 | -360 | +29,866 | +21,478 | 1.1% | 5 | 1.90 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,048,270 | -3,720 | -2,608 | +36,497 | +48,270 | 1.4% | 5 | 1.91 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,061,489 | -2,902 | -4,695 | +26,862 | +61,489 | 1.3% | 7 | 1.34 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,061,489 | -2,902 | -4,695 | +26,862 | +61,489 | 1.3% | 7 | 1.34 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,024,983 | -4,620 | -4,268 | +39,919 | +24,983 | 1.5% | 6 | 2.24 | 21 | 24% | 0.22 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.90 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.4% | 0.88 | -0.40 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -11.4% | 0.83 | -1.15 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.70 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -6.9% | 0.80 | -0.87 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.16 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.56 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.16 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -2.5% | 0.89 | -0.26 | 1.09 |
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
