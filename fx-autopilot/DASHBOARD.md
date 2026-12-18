# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-18T00:50 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,008,977 | +0 | +1,765 | +706 | +8,977 | 0.8% | 0 | 0.00 | 12 | 67% | 1.60 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 978,332 | +5,088 | +231 | -14,599 | -21,668 | 5.9% | 1 | 2.31 | 51 | 45% | 0.78 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,048,968 | +13,861 | +12,395 | +28,540 | +48,968 | 0.3% | 2 | 3.49 | 73 | 51% | 1.24 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | -13,319 | -6,011 | +10,948 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 1,004,635 | -10,963 | +6,715 | +32,794 | +4,635 | 1.5% | 0 | 0.00 | 83 | 31% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,021,466 | -14,903 | +5,374 | +34,720 | +21,466 | 1.8% | 3 | 2.84 | 25 | 12% | 0.19 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 971,099 | +57 | -15,171 | +16,035 | -28,901 | 2.9% | 1 | 1.66 | 63 | 32% | 0.80 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,075,316 | -4,747 | +7,869 | +45,040 | +75,316 | 0.5% | 2 | 1.30 | 11 | 73% | 8.13 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 994,466 | +675 | +6,203 | -12,572 | -5,534 | 3.2% | 0 | 0.00 | 875 | 48% | 0.98 |
| v12_carry_timed | REJECTED | 1,041,061 | -6,881 | -2,926 | +18,558 | +41,061 | 0.7% | 5 | 2.07 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,024,701 | -3,655 | +152 | +15,636 | +24,701 | 0.4% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,061,257 | -3,652 | +11,464 | +35,034 | +61,257 | 0.6% | 6 | 2.56 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 986,445 | -2,636 | -6,892 | -8,639 | -13,555 | 1.6% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,049,565 | -3,783 | +10,255 | +33,359 | +49,565 | 0.7% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 951,782 | -191 | -6,684 | -21,676 | -48,218 | 5.2% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 990,008 | -1,649 | -2,823 | -1,321 | -9,992 | 1.7% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,024,069 | -3,539 | +4,349 | +18,654 | +24,069 | 0.4% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,049,985 | -9,523 | +8,359 | +50,647 | +49,985 | 1.1% | 4 | 2.53 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +3,591 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,002,941 | -1,385 | +6,060 | +13,866 | +2,941 | 0.8% | 0 | 0.00 | 26 | 31% | 1.05 |
| v2_trend_carry | CHALLENGER | 1,019,947 | -2,781 | +1,772 | +12,557 | +19,947 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,021,425 | -2,409 | +3,086 | +12,984 | +21,425 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,030,600 | -8,244 | -3,726 | +16,999 | +30,600 | 0.8% | 3 | 1.99 | 1 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,010,920 | -3,934 | -1,705 | +6,677 | +10,920 | 0.4% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,008,583 | -2,532 | -3 | +7,604 | +8,583 | 0.3% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,014,649 | -3,934 | -1,705 | +6,677 | +14,649 | 0.4% | 3 | 0.44 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,033 | -3,920 | -1,689 | +6,699 | +11,033 | 0.4% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,017,247 | -3,050 | +3,066 | +12,333 | +17,247 | 0.4% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,011,636 | -3,049 | +3,066 | +11,213 | +11,636 | 0.4% | 4 | 0.64 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,019,203 | -3,218 | +936 | +14,224 | +19,203 | 0.3% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,011,369 | -2,634 | +906 | +10,744 | +11,369 | 0.3% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,014,383 | -2,392 | +2,933 | +15,072 | +14,383 | 0.3% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,019,952 | -2,771 | +1,792 | +13,112 | +19,952 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,019,952 | -2,771 | +1,792 | +13,112 | +19,952 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,043,102 | -6,877 | -2,244 | +18,990 | +43,102 | 0.7% | 5 | 2.03 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,022,586 | -8,410 | +4,790 | +30,073 | +22,586 | 1.0% | 5 | 1.90 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,052,328 | -10,037 | +3,190 | +37,826 | +52,328 | 1.0% | 5 | 1.91 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,067,317 | -7,052 | +4,982 | +35,869 | +67,317 | 0.8% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,067,317 | -7,052 | +4,982 | +35,869 | +67,317 | 0.8% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,030,220 | -8,941 | +8,171 | +44,145 | +30,220 | 1.0% | 6 | 2.23 | 20 | 20% | 0.12 |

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
