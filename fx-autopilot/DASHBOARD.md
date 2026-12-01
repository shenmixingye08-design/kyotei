# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-01T16:18 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -11,595 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,005,426 | +0 | -3,276 | +5,298 | +5,426 | 0.5% | 0 | 0.00 | 5 | 80% | 2.30 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 986,405 | +0 | +10,829 | -27,413 | -13,595 | 5.1% | 0 | 0.00 | 43 | 49% | 0.87 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,037,550 | +5,470 | +8,891 | +12,976 | +37,550 | 1.4% | 1 | 1.17 | 54 | 54% | 1.32 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,015,185 | -4,948 | +882 | +22,306 | +15,185 | 0.5% | 0 | 0.00 | 15 | 53% | 1.45 |
| regime_switch_v1 | RESEARCH_ONLY | 1,002,661 | +8,417 | +818 | +24,019 | +2,661 | 1.5% | 1 | 1.90 | 64 | 30% | 0.97 |
| trend_donchian_v1 | RESEARCH_ONLY | 987,337 | -2,652 | +2,932 | +27,871 | -12,663 | 3.5% | 2 | 1.25 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 961,702 | +4,020 | +9,719 | +12,111 | -38,298 | 3.8% | 1 | 2.32 | 54 | 30% | 0.59 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,057,126 | +3,894 | +12,889 | +33,854 | +57,126 | 0.0% | 1 | 1.06 | 9 | 78% | 15.87 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 1,003,705 | -1,544 | +4,192 | -16,040 | +3,705 | 2.3% | 0 | 0.00 | 691 | 48% | 1.02 |
| v12_carry_timed | REJECTED | 1,029,069 | +2,378 | +8,498 | +29,069 | +29,069 | 0.0% | 5 | 2.19 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,017,263 | +1,873 | +9,157 | +17,263 | +17,263 | 0.0% | 2 | 0.83 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,037,850 | -2,370 | +5,244 | +37,850 | +37,850 | 1.0% | 5 | 2.28 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 999,195 | +718 | +3,273 | -805 | -805 | 0.4% | 3 | 1.30 | 3 | 0% | 0.00 |
| v14_term_ratemom | REJECTED | 1,027,859 | +557 | +7,803 | +27,859 | +27,859 | 0.0% | 2 | 0.93 | 0 | — | — |
| v16_equity_rebal | REJECTED | 970,125 | +0 | +0 | -29,875 | -29,875 | 3.4% | 0 | 0.00 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 989,465 | +2,396 | +2,786 | -10,535 | -10,535 | 1.8% | 2 | 0.75 | 1 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,011,119 | -1,045 | +3,197 | +11,119 | +11,119 | 0.2% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,021,938 | +972 | +16,637 | +23,506 | +21,938 | 0.1% | 4 | 2.60 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | -5,597 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 998,603 | +6,675 | +10,099 | +27,158 | -1,397 | 1.0% | 1 | 1.92 | 20 | 25% | 0.76 |
| v2_trend_carry | CHALLENGER | 1,011,866 | +319 | +2,893 | +11,682 | +11,866 | 0.0% | 3 | 0.44 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,012,967 | -741 | +1,828 | +11,128 | +12,967 | 0.1% | 3 | 0.46 | 0 | — | — |
| v3_carry_only | REJECTED | 1,020,503 | +5,625 | +12,795 | +22,811 | +20,503 | 0.0% | 4 | 2.43 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,007,056 | +972 | +3,115 | +6,872 | +7,056 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,004,383 | +1,050 | +3,694 | +3,888 | +4,383 | 0.0% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,010,785 | +972 | +3,115 | +10,158 | +10,785 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,007,149 | +974 | +3,118 | +8,177 | +7,149 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,009,198 | +383 | +4,142 | +8,571 | +9,198 | 0.0% | 4 | 0.65 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 1,001,545 | +375 | +4,214 | +140 | +1,545 | 0.5% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,010,010 | +1,491 | +5,840 | +14,997 | +10,010 | 0.0% | 4 | 0.58 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,004,069 | +577 | +3,061 | +10,722 | +4,069 | 0.1% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,005,962 | +259 | +4,514 | +6,602 | +5,962 | 0.0% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,012,273 | -188 | +3,087 | +12,494 | +12,273 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,012,273 | -188 | +3,087 | +12,494 | +12,273 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,028,486 | +3,650 | +9,419 | +28,486 | +28,486 | 0.0% | 5 | 2.16 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 998,651 | +1,769 | +8,137 | -1,349 | -1,349 | 0.5% | 4 | 1.63 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,023,544 | +3,394 | +12,816 | +23,544 | +23,544 | 0.0% | 4 | 1.59 | 1 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,042,630 | +610 | +6,874 | +42,630 | +42,630 | 0.1% | 7 | 1.36 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,042,630 | +610 | +6,874 | +42,630 | +42,630 | 0.1% | 7 | 1.36 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 997,668 | -22 | +11,595 | +14,277 | -2,332 | 1.9% | 6 | 2.30 | 20 | 20% | 0.12 |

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
