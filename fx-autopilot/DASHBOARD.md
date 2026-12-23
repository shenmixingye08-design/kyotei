# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-23T10:31 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,003,910 | +0 | -5,066 | -4,360 | +3,910 | 1.3% | 0 | 0.00 | 13 | 62% | 1.19 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 968,512 | +0 | -9,530 | -14,691 | -31,488 | 6.8% | 0 | 0.00 | 52 | 44% | 0.75 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,049,124 | +0 | +4,227 | +37,197 | +49,124 | 0.3% | 0 | 0.00 | 75 | 52% | 1.30 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | -13,319 | +1,162 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 999,941 | -1,393 | -16,252 | -2,466 | -59 | 1.9% | 0 | 0.00 | 84 | 31% | 1.00 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,010,567 | +548 | -21,973 | +23,753 | +10,567 | 2.8% | 1 | 0.41 | 27 | 19% | 1.09 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 955,639 | -2,050 | -15,403 | +3,656 | -44,361 | 4.4% | 1 | 2.88 | 69 | 29% | 0.71 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,079,638 | +2,244 | +5,617 | +36,181 | +79,638 | 0.2% | 2 | 1.39 | 12 | 75% | 9.20 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 982,340 | -1,173 | -10,114 | -20,773 | -17,660 | 4.4% | 5 | 1.87 | 925 | 47% | 0.94 |
| v12_carry_timed | REJECTED | 1,042,391 | +3,278 | -1,656 | +20,604 | +42,391 | 0.5% | 5 | 2.07 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,029,824 | +2,364 | +4,169 | +20,484 | +29,824 | 0.1% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,063,114 | +1,929 | +2,689 | +28,449 | +63,114 | 0.4% | 6 | 2.55 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 984,846 | +1,135 | -2,969 | -12,414 | -15,154 | 1.8% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,053,243 | +2,502 | +4,915 | +33,226 | +53,243 | 0.3% | 4 | 1.63 | 0 | — | — |
| v16_equity_rebal | REJECTED | 954,810 | +496 | +1,171 | -16,895 | -45,190 | 4.9% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 992,625 | +849 | -69 | +5,875 | -7,375 | 1.4% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,024,016 | +1,277 | -1,248 | +16,387 | +24,016 | 0.5% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,057,244 | +5,179 | +5,782 | +52,228 | +57,244 | 0.4% | 4 | 2.51 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +744 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 998,162 | -2,073 | -4,034 | +8,830 | -1,838 | 1.3% | 1 | 1.94 | 27 | 30% | 0.97 |
| v2_trend_carry | CHALLENGER | 1,020,643 | +1,152 | -207 | +11,797 | +20,643 | 0.2% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,021,769 | +938 | -646 | +10,858 | +21,769 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,031,664 | +2,269 | -5,112 | +23,815 | +31,664 | 0.7% | 4 | 2.82 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,011,399 | +1,085 | -2,469 | +7,588 | +11,399 | 0.4% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,009,055 | +1,079 | -867 | +8,355 | +9,055 | 0.2% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,015,128 | +1,085 | -2,469 | +7,588 | +15,128 | 0.4% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,731 | +1,153 | -2,236 | +7,830 | +11,731 | 0.3% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,017,915 | +1,208 | -848 | +12,936 | +17,915 | 0.3% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,012,018 | +1,122 | -1,133 | +12,022 | +12,018 | 0.3% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,019,909 | +1,314 | -801 | +14,905 | +19,909 | 0.3% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,011,325 | +1,053 | -1,047 | +10,010 | +11,325 | 0.3% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,016,214 | +1,313 | +1,442 | +14,811 | +16,214 | 0.1% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,020,655 | +1,152 | -184 | +11,671 | +20,655 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,020,655 | +1,152 | -184 | +11,671 | +20,655 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,045,727 | +3,120 | -1,244 | +24,684 | +45,727 | 0.5% | 5 | 2.02 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,024,686 | +3,509 | -1,794 | +34,387 | +24,686 | 0.8% | 5 | 1.89 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,052,555 | +3,921 | -4,074 | +39,979 | +52,555 | 1.0% | 5 | 1.91 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,064,973 | +2,165 | -5,886 | +28,086 | +64,973 | 1.0% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,064,973 | +2,165 | -5,886 | +28,086 | +64,973 | 1.0% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,029,413 | +3,075 | -2,305 | +41,731 | +29,413 | 1.1% | 5 | 1.76 | 21 | 24% | 0.22 |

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
