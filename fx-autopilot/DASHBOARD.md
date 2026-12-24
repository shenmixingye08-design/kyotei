# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-24T19:13 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,003,910 | +0 | -5,066 | -6,412 | +3,910 | 1.3% | 0 | 0.00 | 13 | 62% | 1.19 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 974,619 | +3,512 | -4,267 | -957 | -25,381 | 6.3% | 2 | 2.96 | 53 | 45% | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,049,124 | +0 | +3,084 | +20,464 | +49,124 | 0.3% | 0 | 0.00 | 75 | 52% | 1.30 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | -1,960 | -4,888 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 1,003,923 | +6,904 | -713 | +1,370 | +3,923 | 1.5% | 3 | 4.79 | 86 | 31% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,008,882 | -2,291 | -14,484 | +25,545 | +8,882 | 3.0% | 2 | 1.62 | 27 | 19% | 1.09 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 957,882 | +4,045 | -13,160 | +5,898 | -42,118 | 4.2% | 2 | 4.86 | 69 | 29% | 0.71 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,078,177 | -1,963 | +1,102 | +34,471 | +78,177 | 0.4% | 2 | 1.40 | 12 | 75% | 9.20 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 984,167 | -997 | -8,232 | -14,818 | -15,833 | 4.2% | 5 | 1.94 | 945 | 48% | 0.94 |
| v12_carry_timed | REJECTED | 1,040,284 | -2,562 | -2,425 | +20,398 | +40,284 | 0.7% | 5 | 2.07 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,028,701 | -1,863 | +3,174 | +20,278 | +28,701 | 0.3% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,059,165 | -6,330 | -4,236 | +28,664 | +59,165 | 0.8% | 6 | 2.56 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 983,635 | -1,121 | -3,720 | -10,830 | -16,365 | 1.9% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,048,567 | -6,739 | -3,046 | +28,167 | +48,567 | 0.8% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 957,538 | +2,581 | +6,217 | -12,588 | -42,462 | 4.7% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 993,712 | +1,135 | +3,896 | +6,138 | -6,288 | 1.3% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,021,696 | -2,725 | -3,338 | +14,258 | +21,696 | 0.7% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,052,596 | -6,543 | -148 | +47,840 | +52,596 | 0.8% | 4 | 2.52 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 999,605 | +2,715 | -3,335 | +11,102 | -395 | 1.1% | 1 | 1.94 | 27 | 30% | 0.97 |
| v2_trend_carry | CHALLENGER | 1,019,450 | -1,336 | -1,093 | +10,475 | +19,450 | 0.4% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,020,385 | -1,676 | -1,691 | +9,547 | +20,385 | 0.4% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,035,122 | +2,626 | +3,881 | +25,229 | +35,122 | 0.4% | 4 | 2.81 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,010,206 | -1,413 | -1,034 | +5,790 | +10,206 | 0.5% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,007,859 | -1,414 | -1,043 | +6,737 | +7,859 | 0.4% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,013,935 | -1,413 | -1,034 | +5,790 | +13,935 | 0.5% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,010,538 | -1,412 | -800 | +6,031 | +10,538 | 0.5% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,016,648 | -1,654 | -1,170 | +11,340 | +16,648 | 0.4% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,011,655 | -1,003 | -553 | +14,102 | +11,655 | 0.4% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,018,465 | -1,443 | -1,262 | +14,026 | +18,465 | 0.4% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,010,396 | -994 | -1,492 | +9,560 | +10,396 | 0.4% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,014,885 | -1,990 | -205 | +13,250 | +14,885 | 0.2% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,019,470 | -1,404 | -1,009 | +10,193 | +19,470 | 0.4% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,019,470 | -1,328 | -1,074 | +10,460 | +19,470 | 0.4% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,043,878 | -2,535 | -666 | +25,286 | +43,878 | 0.6% | 5 | 2.03 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,020,368 | -5,447 | -4,063 | +28,951 | +20,368 | 1.2% | 5 | 1.90 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,048,097 | -4,401 | -6,058 | +36,735 | +48,097 | 1.4% | 5 | 1.91 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,061,227 | -3,341 | -7,563 | +26,626 | +61,227 | 1.4% | 7 | 1.34 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,061,227 | -3,341 | -7,563 | +26,626 | +61,227 | 1.4% | 7 | 1.34 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,023,823 | -6,560 | -9,054 | +39,164 | +23,823 | 1.6% | 6 | 2.25 | 21 | 24% | 0.22 |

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
