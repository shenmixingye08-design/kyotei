# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-18T18:04 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,008,977 | +0 | -1,442 | +706 | +8,977 | 0.8% | 0 | 0.00 | 12 | 67% | 1.60 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 968,512 | -11,915 | -9,589 | -23,463 | -31,488 | 6.8% | 0 | 0.00 | 52 | 44% | 0.75 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,047,020 | -934 | -2,028 | +36,302 | +47,020 | 0.5% | 1 | 1.65 | 74 | 51% | 1.28 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | -3,085 | -6,011 | +8,533 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 1,004,635 | +0 | +6,715 | +23,715 | +4,635 | 1.5% | 0 | 0.00 | 83 | 31% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,012,148 | -13,042 | +6,381 | +23,896 | +12,148 | 2.7% | 2 | 1.28 | 26 | 15% | 0.30 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 968,908 | -2,134 | -2,134 | +14,725 | -31,092 | 3.1% | 0 | 0.00 | 64 | 31% | 0.78 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,079,374 | +2,507 | +15,432 | +41,999 | +79,374 | 0.2% | 2 | 1.29 | 11 | 73% | 8.13 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 991,436 | +356 | +10,264 | -18,979 | -8,564 | 3.5% | 5 | 1.92 | 885 | 48% | 0.96 |
| v12_carry_timed | REJECTED | 1,043,076 | -234 | +4,191 | +20,267 | +43,076 | 0.5% | 5 | 2.06 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,028,821 | +3,005 | +5,706 | +17,973 | +28,821 | 0.1% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,063,936 | +1,403 | +15,471 | +30,082 | +63,936 | 0.3% | 6 | 2.55 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 986,245 | -1,315 | -7,146 | -10,365 | -13,755 | 1.6% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,052,078 | +841 | +14,601 | +32,967 | +52,078 | 0.4% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 953,267 | +1,550 | -7,791 | -19,644 | -46,733 | 5.1% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 991,847 | +1,429 | -820 | +3,433 | -8,153 | 1.5% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,024,261 | -882 | +6,509 | +17,627 | +24,261 | 0.4% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,055,592 | +2,647 | +18,358 | +50,844 | +55,592 | 0.5% | 4 | 2.51 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | -1,737 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,002,941 | +0 | +6,060 | +6,060 | +2,941 | 0.8% | 0 | 0.00 | 26 | 31% | 1.05 |
| v2_trend_carry | CHALLENGER | 1,020,700 | -6 | +3,993 | +12,764 | +20,700 | 0.2% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,021,668 | -504 | +4,538 | +11,742 | +21,668 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,033,197 | +919 | +1,849 | +23,087 | +33,197 | 0.6% | 3 | 1.99 | 1 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,011,267 | -297 | +66 | +7,679 | +11,267 | 0.4% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,008,925 | -298 | +1,208 | +7,983 | +8,925 | 0.3% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,014,996 | -297 | +66 | +7,679 | +14,996 | 0.4% | 3 | 0.44 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,787 | +125 | +489 | +8,109 | +11,787 | 0.3% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,017,670 | -469 | +4,932 | +13,406 | +17,670 | 0.3% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,012,059 | -469 | +4,932 | +12,289 | +12,059 | 0.3% | 4 | 0.64 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,020,010 | -168 | +3,671 | +14,448 | +20,010 | 0.3% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,011,682 | -476 | +2,963 | +10,408 | +11,682 | 0.3% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,015,673 | +502 | +5,293 | +14,674 | +15,673 | 0.2% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,020,704 | -3 | +4,009 | +12,632 | +20,704 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,020,704 | -3 | +4,009 | +12,632 | +20,704 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,046,697 | +1,666 | +5,375 | +22,227 | +46,697 | 0.4% | 5 | 2.02 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,024,398 | -673 | +11,185 | +32,252 | +24,398 | 0.8% | 5 | 1.89 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,053,753 | -1,666 | +11,243 | +39,321 | +53,753 | 0.9% | 5 | 1.90 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,066,597 | -2,870 | +9,005 | +32,015 | +66,597 | 0.9% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,066,597 | -2,870 | +9,005 | +32,015 | +66,597 | 0.9% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,031,559 | -1,820 | +15,962 | +41,423 | +31,559 | 0.9% | 6 | 2.22 | 20 | 20% | 0.12 |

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
