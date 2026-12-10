# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-10T03:22 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -17,021 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,007,211 | +0 | +1,785 | +3,585 | +7,211 | 0.3% | 0 | 0.00 | 6 | 83% | 2.73 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 978,101 | +1,510 | -3,570 | -19,686 | -21,899 | 5.9% | 0 | 0.00 | 49 | 47% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,035,187 | +3,574 | -472 | -10,666 | +35,187 | 1.6% | 1 | 2.20 | 62 | 52% | 1.22 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,014,183 | -4,030 | -1,003 | +19,301 | +14,183 | 1.0% | 0 | 0.00 | 18 | 50% | 1.33 |
| regime_switch_v1 | RESEARCH_ONLY | 1,006,670 | -5,052 | +5,151 | +36,968 | +6,670 | 1.1% | 1 | 2.09 | 76 | 32% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,000,037 | +841 | +4,620 | +41,846 | +37 | 2.2% | 3 | 3.53 | 23 | 13% | 0.21 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 971,371 | +1,456 | +3,652 | +22,702 | -28,629 | 2.9% | 0 | 0.00 | 60 | 32% | 0.79 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,056,140 | -1,200 | -4,783 | +40,639 | +56,140 | 0.9% | 2 | 1.72 | 10 | 70% | 6.29 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 987,394 | -2,441 | -7,315 | -18,837 | -12,606 | 3.9% | 5 | 1.95 | 786 | 47% | 0.94 |
| v12_carry_timed | REJECTED | 1,034,006 | +5,004 | +798 | +32,144 | +34,006 | 0.3% | 6 | 2.49 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,018,027 | -758 | -2,592 | +21,609 | +18,027 | 0.5% | 3 | 1.15 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,034,588 | -1,031 | -5,957 | +33,157 | +34,588 | 1.3% | 6 | 2.62 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 996,733 | +4,313 | -2,765 | +949 | -3,267 | 0.6% | 5 | 1.96 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,023,997 | -3,007 | -8,830 | +26,272 | +23,997 | 1.3% | 4 | 1.68 | 0 | — | — |
| v16_equity_rebal | REJECTED | 968,028 | +1,866 | +189 | -28,624 | -31,972 | 3.6% | 4 | 1.52 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 993,627 | +1,103 | +2,684 | -4,884 | -6,373 | 1.3% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,011,246 | -781 | -1,665 | +13,104 | +11,246 | 0.5% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,020,467 | -2,156 | -9,208 | +40,447 | +20,467 | 1.5% | 4 | 2.60 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +8,140 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 996,881 | +0 | -11,122 | +22,700 | -3,119 | 1.4% | 0 | 0.00 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,012,804 | -325 | -1,086 | +13,491 | +12,804 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,012,775 | -346 | -1,038 | +12,726 | +12,775 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,029,377 | +2,776 | +3,282 | +30,981 | +29,377 | 0.3% | 4 | 2.41 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,009,951 | +734 | +1,374 | +11,772 | +9,951 | 0.1% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,005,782 | +278 | -257 | +7,946 | +5,782 | 0.1% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,013,680 | +734 | +1,374 | +13,925 | +13,680 | 0.1% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,010,046 | +735 | +1,375 | +11,697 | +10,046 | 0.1% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,010,254 | -385 | -1,007 | +12,006 | +10,254 | 0.4% | 3 | 0.44 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,002,661 | -317 | -939 | +4,605 | +2,661 | 0.4% | 3 | 0.44 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,012,360 | -44 | -207 | +19,018 | +12,360 | 0.2% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,005,612 | +979 | -136 | +13,625 | +5,612 | 0.2% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,005,605 | -584 | -2,448 | +11,130 | +5,605 | 0.4% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,012,791 | -320 | -1,070 | +16,560 | +12,791 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,012,791 | -320 | -1,070 | +16,560 | +12,791 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,035,803 | +3,624 | +2,573 | +31,972 | +35,803 | 0.2% | 6 | 2.45 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,002,232 | -115 | -1,606 | +10,981 | +2,232 | 0.8% | 6 | 2.36 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,030,118 | +1,802 | -203 | +33,511 | +30,118 | 0.7% | 5 | 1.95 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,047,625 | +1,425 | +1,058 | +43,487 | +47,625 | 0.5% | 7 | 1.35 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,047,625 | +1,425 | +1,058 | +43,487 | +47,625 | 0.5% | 7 | 1.35 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 998,828 | +627 | -5,073 | +26,662 | -1,172 | 1.8% | 6 | 2.30 | 20 | 20% | 0.12 |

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
