# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-31T06:44 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,009,140 | +0 | +5,230 | +3,714 | +9,140 | 1.3% | 0 | 0.00 | 19 | 58% | 1.32 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 970,244 | -5,254 | -3,265 | -16,161 | -29,756 | 6.7% | 0 | 0.00 | 58 | 47% | 0.78 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,047,607 | -4,823 | -1,517 | +12,343 | +47,607 | 0.5% | 2 | 2.96 | 78 | 53% | 1.31 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,003,256 | -4,916 | -4,916 | -16,877 | +3,256 | 2.1% | 0 | 0.00 | 23 | 43% | 1.05 |
| regime_switch_v1 | RESEARCH_ONLY | 987,304 | -5,254 | -11,543 | -15,268 | -12,696 | 3.2% | 0 | 0.00 | 93 | 30% | 0.94 |
| trend_donchian_v1 | RESEARCH_ONLY | 999,722 | +2,722 | -10,703 | +12,353 | -278 | 3.9% | 3 | 1.62 | 30 | 17% | 0.91 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 963,394 | -1,746 | +5,796 | +5,784 | -36,606 | 3.7% | 1 | 1.64 | 71 | 30% | 0.79 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,085,470 | +1,788 | +5,906 | +31,081 | +85,470 | 0.0% | 2 | 1.38 | 13 | 77% | 9.38 |
| v10_carry_vix | REJECTED | 996,856 | -390 | +3,782 | +3,782 | -3,144 | 1.5% | 6 | 2.38 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 976,134 | -4,004 | -8,549 | -30,806 | -23,866 | 5.0% | 5 | 1.95 | 995 | 47% | 0.92 |
| v12_carry_timed | REJECTED | 1,053,830 | +2,893 | +11,781 | +26,106 | +53,830 | 0.0% | 5 | 2.04 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,037,741 | +2,731 | +7,328 | +23,032 | +37,741 | 0.0% | 3 | 1.12 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,072,995 | +3,906 | +9,870 | +35,166 | +72,995 | 0.0% | 6 | 2.53 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 990,157 | +1,369 | +5,788 | -8,733 | -9,843 | 1.3% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,062,448 | +5,761 | +10,062 | +36,035 | +62,448 | 0.0% | 4 | 1.62 | 0 | — | — |
| v16_equity_rebal | REJECTED | 956,593 | -2,053 | -209 | -13,532 | -43,407 | 4.8% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 995,353 | -769 | +1,653 | +6,994 | -4,647 | 1.2% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,027,383 | +1,764 | +4,472 | +16,521 | +27,383 | 0.1% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,073,184 | +6,385 | +16,429 | +53,919 | +73,184 | 0.0% | 4 | 2.47 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,004,641 | -329 | +5,096 | +10,730 | +4,641 | 0.7% | 2 | 1.88 | 29 | 31% | 1.07 |
| v2_trend_carry | CHALLENGER | 1,023,638 | +1,140 | +3,493 | +12,340 | +23,638 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,024,428 | +1,090 | +3,181 | +11,439 | +24,428 | 0.0% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,040,731 | -1,497 | +5,679 | +23,913 | +40,731 | 0.6% | 4 | 2.80 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,014,393 | +1,140 | +3,493 | +8,068 | +14,393 | 0.1% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,012,034 | +1,143 | +3,481 | +8,547 | +12,034 | 0.0% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,017,672 | +977 | +3,042 | +7,618 | +17,672 | 0.1% | 4 | 0.64 | 2 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,014,727 | +1,139 | +3,495 | +8,310 | +14,727 | 0.0% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,021,257 | +977 | +3,750 | +12,974 | +21,257 | 0.0% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,015,256 | +331 | +2,750 | +14,622 | +15,256 | 0.0% | 4 | 0.64 | 37 | 41% | 1.00 |
| v5_carry_trend_daily_10p | REJECTED | 1,023,347 | +1,439 | +4,112 | +14,954 | +23,347 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,014,541 | +848 | +3,614 | +10,980 | +14,541 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,020,453 | +1,751 | +4,357 | +15,277 | +20,453 | 0.0% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,023,671 | +1,150 | +3,506 | +11,762 | +23,671 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,023,671 | +1,150 | +3,506 | +11,762 | +23,671 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,057,273 | +2,345 | +11,245 | +31,742 | +57,273 | 0.0% | 5 | 2.00 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,034,529 | +3,976 | +11,391 | +37,300 | +34,529 | 0.1% | 5 | 1.87 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,063,611 | +4,098 | +13,261 | +43,172 | +63,611 | 0.1% | 5 | 1.89 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,071,027 | +2,241 | +8,219 | +29,951 | +71,027 | 0.4% | 7 | 1.32 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,071,027 | +2,241 | +8,219 | +29,951 | +71,027 | 0.4% | 7 | 1.32 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,042,231 | +6,200 | +14,984 | +46,159 | +42,231 | 0.1% | 6 | 2.21 | 21 | 24% | 0.22 |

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
