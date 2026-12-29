# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-29T03:59 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,014,086 | +11,796 | +10,176 | +4,498 | +14,086 | 0.9% | 0 | 0.00 | 18 | 61% | 1.59 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 975,199 | -1,450 | +6,687 | -11,207 | -24,801 | 6.2% | 0 | 0.00 | 57 | 47% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,046,427 | -2,696 | -2,696 | +15,626 | +46,427 | 0.5% | 2 | 3.35 | 76 | 51% | 1.26 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | +0 | -10,754 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 991,586 | -3,094 | -13,327 | -9,767 | -8,414 | 2.8% | 2 | 4.56 | 90 | 30% | 0.95 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,006,672 | +1,181 | -4,376 | +23,221 | +6,672 | 3.2% | 3 | 3.38 | 28 | 18% | 1.02 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 967,853 | +9,851 | +6,944 | +17,887 | -32,147 | 3.2% | 1 | 2.84 | 70 | 29% | 0.70 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,081,500 | +1,631 | +2,055 | +33,606 | +81,500 | 0.1% | 2 | 1.39 | 13 | 77% | 9.38 |
| v10_carry_vix | REJECTED | 998,868 | +6,375 | +5,794 | +5,794 | -1,132 | 1.3% | 6 | 2.37 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 989,160 | +3,261 | -1,612 | -14,964 | -10,840 | 3.8% | 5 | 1.94 | 965 | 48% | 0.96 |
| v12_carry_timed | REJECTED | 1,047,034 | +3,896 | +4,063 | +25,074 | +47,034 | 0.1% | 5 | 2.06 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,033,278 | +3,549 | +3,984 | +23,198 | +33,278 | 0.0% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,059,694 | -1,335 | -3,943 | +28,606 | +59,694 | 0.7% | 6 | 2.56 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 986,736 | +1,952 | +1,093 | -8,286 | -13,264 | 1.6% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,049,422 | -2,234 | -4,613 | +27,130 | +49,422 | 0.7% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 961,799 | +4,669 | +7,434 | -8,326 | -38,201 | 4.2% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 998,449 | +4,701 | +6,178 | +10,199 | -1,551 | 0.9% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,022,746 | -986 | -1,714 | +14,542 | +22,746 | 0.6% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,058,816 | +1,595 | +1,514 | +48,597 | +58,816 | 0.2% | 4 | 2.51 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,009,696 | +7,146 | +5,881 | +20,037 | +9,696 | 0.2% | 0 | 0.00 | 28 | 32% | 1.15 |
| v2_trend_carry | CHALLENGER | 1,020,798 | +107 | +114 | +10,967 | +20,798 | 0.2% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,021,597 | -239 | -493 | +10,190 | +21,597 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,045,293 | +9,236 | +12,522 | +32,023 | +45,293 | 0.1% | 4 | 2.79 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,011,554 | +107 | +251 | +6,407 | +11,554 | 0.3% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,009,189 | +94 | +230 | +7,142 | +9,189 | 0.2% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,015,283 | +107 | +251 | +6,407 | +15,283 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,888 | +109 | +117 | +6,650 | +11,888 | 0.3% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,018,664 | +325 | +458 | +12,644 | +18,664 | 0.2% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,013,920 | +1,342 | +1,962 | +15,543 | +13,920 | 0.2% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,020,880 | +1,020 | +832 | +15,321 | +20,880 | 0.2% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,012,345 | +795 | +795 | +10,758 | +12,345 | 0.2% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,016,492 | +254 | +141 | +13,780 | +16,492 | 0.1% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,020,817 | +104 | +124 | +10,844 | +20,817 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,020,817 | +104 | +124 | +10,844 | +20,817 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,050,839 | +5,051 | +5,227 | +30,926 | +50,839 | 0.0% | 5 | 2.01 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,024,616 | -252 | -698 | +30,935 | +24,616 | 0.8% | 5 | 1.89 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,055,320 | +2,780 | +1,956 | +41,201 | +55,320 | 0.8% | 5 | 1.90 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,065,035 | +278 | -1,002 | +29,177 | +65,035 | 1.0% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,065,035 | +278 | -1,002 | +29,177 | +65,035 | 1.0% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,030,213 | +1,089 | -1,375 | +43,195 | +30,213 | 1.0% | 6 | 2.23 | 21 | 24% | 0.22 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.89 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.9% | 0.86 | -0.48 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -10.8% | 0.84 | -1.07 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.70 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -6.9% | 0.80 | -0.86 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.16 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.55 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.16 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -3.2% | 0.86 | -0.34 | 1.09 |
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
