# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-10T18:59 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -5,140 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,007,211 | +0 | +1,785 | -1,059 | +7,211 | 0.3% | 0 | 0.00 | 6 | 83% | 2.73 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 978,101 | +214 | -2,630 | -14,058 | -21,899 | 5.9% | 0 | 0.00 | 49 | 47% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,040,500 | +5,170 | +6,793 | -4,498 | +40,500 | 1.1% | 3 | 2.92 | 63 | 52% | 1.29 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,014,183 | +0 | -5,107 | +19,301 | +14,183 | 1.0% | 0 | 0.00 | 18 | 50% | 1.33 |
| regime_switch_v1 | RESEARCH_ONLY | 1,007,459 | -2,560 | -3,179 | +36,482 | +7,459 | 1.1% | 3 | 4.40 | 77 | 32% | 1.07 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,011,101 | +10,784 | +14,357 | +44,984 | +11,101 | 1.1% | 3 | 2.97 | 24 | 12% | 0.20 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 980,453 | +475 | +10,645 | +35,655 | -19,547 | 2.0% | 2 | 2.49 | 60 | 32% | 0.79 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,065,270 | +7,876 | +4,263 | +45,565 | +65,270 | 0.2% | 2 | 1.70 | 10 | 70% | 6.29 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 990,989 | +4,126 | -3,258 | -16,788 | -9,011 | 3.6% | 5 | 1.93 | 796 | 47% | 0.96 |
| v12_carry_timed | REJECTED | 1,042,915 | +7,638 | +8,125 | +33,659 | +42,915 | 0.2% | 6 | 2.47 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,023,788 | +4,356 | +2,185 | +23,443 | +23,788 | 0.2% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,046,731 | +12,089 | +4,501 | +36,834 | +46,731 | 0.1% | 6 | 2.59 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 994,808 | -2,054 | -5,295 | -42 | -5,192 | 0.8% | 5 | 1.96 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,035,706 | +12,046 | +494 | +31,503 | +35,706 | 0.2% | 4 | 1.66 | 0 | — | — |
| v16_equity_rebal | REJECTED | 961,541 | -7,919 | -5,352 | -28,468 | -38,459 | 4.3% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 994,290 | -703 | +3,569 | -2,899 | -5,710 | 1.3% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,017,681 | +6,620 | +3,807 | +17,441 | +17,681 | 0.0% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,036,702 | +15,295 | +4,153 | +55,400 | +36,702 | 0.1% | 4 | 2.56 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +8,652 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 996,881 | +0 | -11,304 | +22,700 | -3,119 | 1.4% | 0 | 0.00 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,016,846 | +3,911 | +2,360 | +14,688 | +16,846 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,017,114 | +4,419 | +2,668 | +14,876 | +17,114 | 0.0% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,033,719 | +2,727 | +7,571 | +28,905 | +33,719 | 0.2% | 4 | 2.40 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,012,022 | +1,702 | +3,365 | +11,508 | +12,022 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,008,045 | +1,943 | +1,732 | +8,930 | +8,045 | 0.0% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,015,751 | +1,702 | +3,365 | +13,151 | +15,751 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,012,119 | +1,703 | +3,367 | +11,432 | +12,119 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,013,379 | +2,784 | +1,473 | +13,343 | +13,379 | 0.1% | 3 | 0.44 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,007,305 | +4,376 | +3,060 | +10,740 | +7,305 | 0.0% | 4 | 0.65 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,017,301 | +4,577 | +3,948 | +20,269 | +17,301 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,009,623 | +3,893 | +3,212 | +15,205 | +9,623 | 0.0% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,010,149 | +4,411 | +1,295 | +14,265 | +10,149 | 0.0% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,016,829 | +3,916 | +2,371 | +16,947 | +16,829 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,016,829 | +3,916 | +2,371 | +16,947 | +16,829 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,044,748 | +6,831 | +10,617 | +33,749 | +44,748 | 0.3% | 6 | 2.43 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,014,175 | +11,357 | +8,768 | +25,203 | +14,175 | 0.1% | 6 | 2.33 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,046,042 | +15,215 | +13,098 | +44,197 | +46,042 | 0.1% | 5 | 1.92 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,059,799 | +12,269 | +11,481 | +45,950 | +59,799 | 0.0% | 7 | 1.34 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,059,799 | +12,269 | +11,481 | +45,950 | +59,799 | 0.0% | 7 | 1.34 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,017,616 | +18,900 | +10,176 | +45,191 | +17,616 | 0.0% | 6 | 2.25 | 20 | 20% | 0.12 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.91 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.7% | 0.86 | -0.47 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -10.7% | 0.84 | -1.10 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.71 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -5.5% | 0.83 | -0.72 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.18 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.58 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.17 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -4.9% | 0.78 | -0.59 | 1.09 |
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
