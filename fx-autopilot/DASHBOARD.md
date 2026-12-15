# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-15T12:21 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,008,977 | -5,117 | +1,765 | +706 | +8,977 | 0.8% | 0 | 0.00 | 12 | 67% | 1.60 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 978,042 | +2,317 | +1,451 | -16,096 | -21,958 | 5.9% | 0 | 0.00 | 50 | 46% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,042,565 | -3,422 | +10,952 | +15,067 | +42,565 | 0.9% | 3 | 2.99 | 67 | 52% | 1.30 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,014,183 | +0 | -8,609 | +19,301 | +14,183 | 1.0% | 0 | 0.00 | 18 | 50% | 1.33 |
| regime_switch_v1 | RESEARCH_ONLY | 1,008,936 | +7,839 | -2,785 | +45,846 | +8,936 | 0.9% | 2 | 2.97 | 80 | 31% | 0.99 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,025,495 | +8,072 | +24,542 | +42,448 | +25,495 | 0.0% | 3 | 2.82 | 25 | 12% | 0.19 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 971,042 | +0 | +8,887 | +12,801 | -28,958 | 2.9% | 0 | 0.00 | 63 | 32% | 0.80 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,073,345 | +2,997 | +12,546 | +48,507 | +73,345 | 0.0% | 2 | 1.30 | 11 | 73% | 8.13 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 985,271 | -686 | -6,561 | -24,288 | -14,729 | 4.1% | 5 | 1.88 | 836 | 47% | 0.93 |
| v12_carry_timed | REJECTED | 1,043,983 | -295 | +13,084 | +21,984 | +43,983 | 0.2% | 6 | 2.47 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,025,647 | -124 | +6,786 | +15,914 | +25,647 | 0.0% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,057,510 | +5,631 | +18,561 | +35,111 | +57,510 | 0.0% | 6 | 2.56 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 989,217 | -3,000 | -4,513 | -6,149 | -10,783 | 1.3% | 5 | 1.97 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,045,832 | +5,439 | +14,039 | +31,426 | +45,832 | 0.0% | 4 | 1.65 | 0 | — | — |
| v16_equity_rebal | REJECTED | 955,280 | -5,157 | -7,043 | -22,884 | -44,720 | 4.9% | 4 | 1.54 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 992,950 | -1,984 | +2,992 | -2,604 | -7,050 | 1.4% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,023,375 | +3,149 | +9,210 | +19,525 | +23,375 | 0.0% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,048,923 | +5,301 | +21,558 | +54,173 | +48,923 | 0.0% | 4 | 2.53 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +6,706 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,000,580 | +694 | +3,699 | +17,512 | +580 | 1.0% | 2 | 1.95 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,019,972 | +1,533 | +5,694 | +13,450 | +19,972 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,021,104 | +2,037 | +6,755 | +14,349 | +21,104 | 0.0% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,036,282 | -767 | +11,453 | +21,855 | +36,282 | 0.1% | 4 | 2.39 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,013,403 | +309 | +4,335 | +9,183 | +13,403 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,009,736 | +435 | +4,092 | +8,205 | +9,736 | 0.0% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,017,132 | +309 | +4,335 | +10,167 | +17,132 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,013,501 | +309 | +4,339 | +9,106 | +13,501 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,017,322 | +2,064 | +5,613 | +13,714 | +17,322 | 0.0% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,011,711 | +2,064 | +7,661 | +12,162 | +11,711 | 0.0% | 4 | 0.64 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,019,789 | +1,153 | +6,420 | +16,126 | +19,789 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,011,681 | +1,028 | +5,881 | +12,204 | +11,681 | 0.0% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,013,882 | +1,682 | +6,364 | +14,489 | +13,882 | 0.0% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,019,959 | +1,535 | +5,701 | +14,654 | +19,959 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,019,959 | +1,535 | +5,701 | +14,654 | +19,959 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,046,529 | -502 | +14,882 | +22,205 | +46,529 | 0.2% | 6 | 2.42 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,023,663 | +4,263 | +18,683 | +29,749 | +23,663 | 0.0% | 6 | 2.31 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,053,710 | +3,937 | +21,374 | +39,621 | +53,710 | 0.0% | 5 | 1.90 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,067,575 | +4,480 | +18,083 | +39,831 | +67,575 | 0.0% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,067,575 | +4,480 | +18,083 | +39,831 | +67,575 | 0.0% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,028,227 | +6,281 | +23,139 | +48,113 | +28,227 | 0.0% | 6 | 2.23 | 20 | 20% | 0.12 |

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
