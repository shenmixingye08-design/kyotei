# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-11-30T22:54 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -11,595 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,005,426 | -4,162 | -2,844 | +5,298 | +5,426 | 0.5% | 0 | 0.00 | 5 | 80% | 2.30 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 986,405 | +0 | +10,829 | -27,413 | -13,595 | 5.1% | 0 | 0.00 | 43 | 49% | 0.87 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,033,305 | +2,504 | +17,822 | +8,731 | +33,305 | 1.8% | 2 | 2.99 | 53 | 53% | 1.25 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,020,133 | +1,207 | +5,830 | +27,253 | +20,133 | 0.0% | 0 | 0.00 | 14 | 57% | 1.69 |
| regime_switch_v1 | RESEARCH_ONLY | 996,594 | -4,759 | -17,162 | +17,952 | -3,406 | 2.1% | 3 | 4.77 | 62 | 29% | 0.97 |
| trend_donchian_v1 | RESEARCH_ONLY | 989,641 | +6,190 | -1,979 | +30,175 | -10,359 | 3.2% | 2 | 1.24 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 956,207 | +6,241 | +4,224 | +6,616 | -43,793 | 4.4% | 3 | 3.86 | 52 | 27% | 0.58 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,052,562 | +4,668 | -2,353 | +29,290 | +52,562 | 0.5% | 1 | 1.06 | 9 | 78% | 15.87 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 1,005,926 | +1,801 | -1,571 | -13,819 | +5,926 | 2.1% | 0 | 0.00 | 681 | 49% | 1.03 |
| v12_carry_timed | REJECTED | 1,027,086 | +5,126 | +2,387 | +27,086 | +27,086 | 0.2% | 5 | 2.20 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,014,856 | +4,776 | +1,283 | +14,856 | +14,856 | 0.1% | 2 | 0.83 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,040,211 | +9,123 | -5,488 | +40,211 | +40,211 | 0.7% | 5 | 2.27 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 998,949 | +3,928 | -780 | -1,051 | -1,051 | 0.4% | 3 | 1.30 | 3 | 0% | 0.00 |
| v14_term_ratemom | REJECTED | 1,026,832 | +4,540 | +903 | +26,832 | +26,832 | 0.1% | 2 | 0.93 | 0 | — | — |
| v16_equity_rebal | REJECTED | 970,125 | +0 | +0 | -29,875 | -29,875 | 3.4% | 0 | 0.00 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 986,897 | -1,354 | +3,308 | -13,103 | -13,103 | 2.0% | 2 | 0.75 | 1 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,011,915 | +3,711 | +177 | +11,915 | +11,915 | 0.1% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,020,184 | +9,964 | +2,628 | +21,752 | +20,184 | 0.3% | 4 | 2.60 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | -3,061 | -5,597 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 990,779 | +1,119 | -7,052 | +19,334 | -9,221 | 1.8% | 1 | 1.93 | 20 | 25% | 0.76 |
| v2_trend_carry | CHALLENGER | 1,011,380 | +1,549 | +1,277 | +11,196 | +11,380 | 0.1% | 3 | 0.44 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,013,676 | +2,269 | +179 | +11,837 | +13,676 | 0.1% | 3 | 0.46 | 0 | — | — |
| v3_carry_only | REJECTED | 1,014,122 | +852 | +7,799 | +16,430 | +14,122 | 0.3% | 4 | 2.44 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,005,937 | +790 | +2,325 | +5,753 | +5,937 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,003,117 | +1,070 | +1,494 | +2,623 | +3,117 | 0.0% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,009,667 | +790 | +2,325 | +9,040 | +9,667 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,006,029 | +790 | +2,327 | +7,057 | +6,029 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,008,465 | +2,445 | +958 | +7,838 | +8,465 | 0.1% | 4 | 0.65 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 1,000,820 | +2,444 | +1,039 | -585 | +820 | 0.5% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,008,204 | +2,645 | +1,445 | +13,191 | +8,204 | 0.1% | 4 | 0.58 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,003,527 | +1,939 | +528 | +10,180 | +3,527 | 0.2% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,005,433 | +2,722 | +532 | +6,073 | +5,433 | 0.1% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,012,336 | +2,364 | +878 | +12,557 | +12,336 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,012,336 | +2,364 | +878 | +12,557 | +12,336 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,024,653 | +4,740 | +1,077 | +24,653 | +24,653 | 0.3% | 5 | 2.16 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 996,696 | +3,015 | +3,750 | -3,304 | -3,304 | 0.7% | 4 | 1.63 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,019,791 | +5,671 | +4,667 | +19,791 | +19,791 | 0.1% | 4 | 1.59 | 1 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,041,750 | +5,891 | +307 | +41,750 | +41,750 | 0.2% | 7 | 1.36 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,041,750 | +5,891 | +307 | +41,750 | +41,750 | 0.2% | 7 | 1.36 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 997,656 | +10,638 | -1,197 | +14,265 | -2,344 | 1.9% | 6 | 2.30 | 20 | 20% | 0.12 |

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
