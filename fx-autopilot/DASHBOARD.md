# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-30T17:15 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,009,140 | +0 | +5,230 | +3,714 | +9,140 | 1.3% | 0 | 0.00 | 19 | 58% | 1.32 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 970,244 | -4,954 | -101 | -16,161 | -29,756 | 6.7% | 0 | 0.00 | 58 | 47% | 0.78 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,050,062 | +2,534 | +938 | +20,427 | +50,062 | 0.2% | 1 | 1.48 | 78 | 53% | 1.31 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,003,256 | -4,916 | -4,916 | -16,877 | +3,256 | 2.1% | 0 | 0.00 | 23 | 43% | 1.05 |
| regime_switch_v1 | RESEARCH_ONLY | 987,304 | -4,954 | -14,410 | -5,087 | -12,696 | 3.2% | 0 | 0.00 | 93 | 30% | 0.94 |
| trend_donchian_v1 | RESEARCH_ONLY | 998,817 | -7,212 | -12,449 | +7,278 | -1,183 | 4.0% | 2 | 0.76 | 30 | 17% | 0.91 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 970,050 | +1,398 | +12,677 | +10,869 | -29,950 | 3.0% | 1 | 1.63 | 71 | 30% | 0.79 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,085,015 | +1,099 | +4,527 | +31,621 | +85,015 | 0.0% | 2 | 1.39 | 13 | 77% | 9.38 |
| v10_carry_vix | REJECTED | 995,160 | -4,250 | +2,086 | +2,086 | -4,840 | 1.7% | 6 | 2.38 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 978,167 | -5,246 | -5,945 | -24,919 | -21,833 | 4.8% | 5 | 1.95 | 990 | 48% | 0.94 |
| v12_carry_timed | REJECTED | 1,052,978 | +1,763 | +8,932 | +24,215 | +52,978 | 0.0% | 5 | 2.04 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,035,499 | +110 | +4,725 | +19,494 | +35,499 | 0.1% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,073,033 | +7,626 | +7,523 | +30,526 | +73,033 | 0.0% | 6 | 2.53 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 989,637 | +458 | +3,939 | -10,539 | -10,363 | 1.3% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,061,340 | +6,889 | +6,189 | +33,235 | +61,340 | 0.0% | 4 | 1.62 | 0 | — | — |
| v16_equity_rebal | REJECTED | 955,583 | -4,955 | +319 | -14,542 | -44,417 | 4.9% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 993,738 | -4,301 | +722 | +6,805 | -6,262 | 1.3% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,027,944 | +3,203 | +3,357 | +15,022 | +27,944 | 0.1% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,071,992 | +7,012 | +12,297 | +49,144 | +71,992 | 0.0% | 4 | 2.47 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,009,597 | +4,627 | +10,211 | +17,394 | +9,597 | 0.2% | 2 | 1.87 | 29 | 31% | 1.07 |
| v2_trend_carry | CHALLENGER | 1,023,872 | +1,820 | +2,873 | +11,970 | +23,872 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,024,644 | +1,710 | +2,355 | +10,448 | +24,644 | 0.0% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,038,611 | -6,436 | +5,427 | +23,367 | +38,611 | 0.8% | 4 | 2.80 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,014,628 | +1,820 | +2,873 | +8,280 | +14,628 | 0.0% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,012,268 | +1,827 | +2,860 | +8,714 | +12,268 | 0.0% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,017,882 | +1,345 | +2,398 | +7,805 | +17,882 | 0.1% | 4 | 0.64 | 2 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,014,961 | +1,819 | +2,875 | +8,522 | +14,961 | 0.0% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,021,467 | +1,421 | +2,934 | +12,173 | +21,467 | 0.0% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,015,218 | +213 | +2,450 | +13,569 | +15,218 | 0.0% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,022,913 | +727 | +2,673 | +13,989 | +22,913 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,014,632 | +979 | +2,868 | +10,518 | +14,632 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,020,091 | +1,882 | +3,138 | +13,901 | +20,091 | 0.0% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,023,896 | +1,826 | +2,886 | +10,925 | +23,896 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,023,896 | +1,826 | +2,886 | +10,925 | +23,896 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,055,987 | +1,180 | +8,593 | +29,685 | +55,987 | 0.0% | 5 | 2.00 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,035,040 | +5,959 | +8,783 | +37,430 | +35,040 | 0.0% | 5 | 1.87 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,063,042 | +3,093 | +9,247 | +41,788 | +63,042 | 0.0% | 5 | 1.89 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,071,797 | +3,356 | +5,933 | +28,290 | +71,797 | 0.4% | 7 | 1.32 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,071,797 | +3,356 | +5,933 | +28,290 | +71,797 | 0.4% | 7 | 1.32 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,040,959 | +5,197 | +10,026 | +40,707 | +40,959 | 0.0% | 6 | 2.21 | 21 | 24% | 0.22 |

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
