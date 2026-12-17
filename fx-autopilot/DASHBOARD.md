# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-17T06:08 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,008,977 | +0 | +1,765 | +706 | +8,977 | 0.8% | 0 | 0.00 | 12 | 67% | 1.60 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 973,245 | -4,798 | -4,857 | -19,686 | -26,755 | 6.4% | 0 | 0.00 | 51 | 45% | 0.78 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,036,711 | -10,482 | +1,485 | +17,680 | +36,711 | 1.5% | 2 | 3.01 | 71 | 51% | 1.25 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,021,491 | +1,751 | +7,308 | +26,609 | +21,491 | 0.3% | 0 | 0.00 | 19 | 53% | 1.50 |
| regime_switch_v1 | RESEARCH_ONLY | 1,013,340 | +582 | +6,634 | +42,227 | +13,340 | 0.6% | 2 | 2.95 | 81 | 31% | 0.97 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,034,219 | +5,616 | +33,924 | +50,684 | +34,219 | 0.6% | 3 | 2.80 | 25 | 12% | 0.19 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 971,042 | +0 | -330 | +10,930 | -28,958 | 2.9% | 0 | 0.00 | 63 | 32% | 0.80 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,079,328 | +7,708 | +22,780 | +49,103 | +79,328 | 0.1% | 2 | 1.29 | 11 | 73% | 8.13 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 993,040 | +4,387 | +5,521 | -13,229 | -6,960 | 3.4% | 5 | 1.92 | 860 | 48% | 0.97 |
| v12_carry_timed | REJECTED | 1,046,947 | +3,478 | +12,485 | +25,364 | +46,947 | 0.1% | 5 | 2.06 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,028,398 | +3,282 | +10,256 | +19,683 | +28,398 | 0.1% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,063,401 | +6,663 | +28,537 | +35,954 | +63,401 | 0.3% | 6 | 2.55 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 988,555 | +939 | -8,533 | -7,257 | -11,445 | 1.4% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,052,370 | +7,731 | +28,172 | +36,262 | +52,370 | 0.3% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 952,362 | -2,352 | -15,831 | -21,599 | -47,638 | 5.2% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 992,103 | -1,471 | -1,550 | +1,651 | -7,897 | 1.5% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,026,934 | +3,401 | +15,610 | +21,736 | +26,934 | 0.2% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,058,136 | +10,793 | +37,221 | +60,335 | +58,136 | 0.3% | 4 | 2.51 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +2,412 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,003,654 | +2,416 | +6,773 | +14,790 | +3,654 | 0.7% | 2 | 1.95 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,022,324 | +2,411 | +9,443 | +15,400 | +22,324 | 0.1% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,023,389 | +2,159 | +10,535 | +15,018 | +23,389 | 0.1% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,038,400 | +1,731 | +8,685 | +28,232 | +38,400 | 0.1% | 4 | 2.38 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,014,601 | +908 | +4,573 | +10,790 | +14,601 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,010,774 | +1,083 | +4,892 | +10,160 | +10,774 | 0.1% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,018,330 | +908 | +4,573 | +10,964 | +18,330 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,014,700 | +908 | +4,576 | +10,715 | +14,700 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,019,804 | +2,282 | +9,476 | +15,922 | +19,804 | 0.1% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,014,192 | +2,282 | +11,458 | +14,228 | +14,192 | 0.1% | 4 | 0.64 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,022,199 | +2,151 | +9,797 | +17,889 | +22,199 | 0.1% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,013,595 | +1,905 | +7,862 | +13,290 | +13,595 | 0.1% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,016,386 | +2,847 | +10,660 | +17,170 | +16,386 | 0.1% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,022,321 | +2,418 | +9,452 | +15,816 | +22,321 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,022,321 | +2,418 | +9,452 | +15,816 | +22,321 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,049,191 | +2,461 | +13,078 | +26,891 | +49,191 | 0.1% | 5 | 2.02 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,029,596 | +5,755 | +27,088 | +38,238 | +29,596 | 0.3% | 5 | 1.88 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,061,277 | +6,942 | +30,907 | +47,955 | +61,277 | 0.2% | 5 | 1.89 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,073,240 | +4,607 | +25,465 | +42,124 | +73,240 | 0.2% | 7 | 1.32 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,073,240 | +4,607 | +25,465 | +42,124 | +73,240 | 0.2% | 7 | 1.32 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,037,607 | +9,716 | +38,471 | +52,173 | +37,607 | 0.3% | 6 | 2.21 | 20 | 20% | 0.12 |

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
