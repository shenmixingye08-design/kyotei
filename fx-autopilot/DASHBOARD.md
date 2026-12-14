# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-14T09:56 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,014,036 | +3,618 | +8,610 | +5,766 | +14,036 | 0.0% | 1 | 2.87 | 9 | 78% | 2.16 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 978,101 | +0 | +1,510 | -16,037 | -21,899 | 5.9% | 0 | 0.00 | 49 | 47% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,047,324 | -2,964 | +15,734 | +19,827 | +47,324 | 0.5% | 1 | 1.39 | 66 | 53% | 1.35 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,014,183 | +0 | -5,574 | +19,301 | +14,183 | 1.0% | 0 | 0.00 | 18 | 50% | 1.33 |
| regime_switch_v1 | RESEARCH_ONLY | 997,920 | +0 | -14,274 | +34,830 | -2,080 | 2.0% | 0 | 0.00 | 80 | 31% | 0.99 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,014,094 | +7,535 | +18,440 | +31,047 | +14,094 | 0.8% | 3 | 2.86 | 25 | 12% | 0.19 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 971,042 | +0 | +4,662 | +12,801 | -28,958 | 2.9% | 0 | 0.00 | 63 | 32% | 0.80 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,068,958 | +4,441 | +9,660 | +44,120 | +68,958 | 0.0% | 2 | 1.70 | 10 | 70% | 6.29 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 984,475 | +4,097 | -3,702 | -25,084 | -15,525 | 4.2% | 5 | 1.88 | 821 | 47% | 0.92 |
| v12_carry_timed | REJECTED | 1,042,894 | +2,999 | +14,427 | +20,895 | +42,894 | 0.3% | 6 | 2.47 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,025,153 | +1,637 | +7,243 | +15,420 | +25,153 | 0.1% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,050,498 | +2,043 | +15,442 | +28,098 | +50,498 | 0.0% | 6 | 2.58 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 992,442 | -499 | -2,192 | -2,924 | -7,558 | 1.0% | 5 | 1.96 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,039,280 | +2,087 | +8,978 | +24,874 | +39,280 | 0.0% | 4 | 1.66 | 0 | — | — |
| v16_equity_rebal | REJECTED | 960,955 | +302 | -3,333 | -17,209 | -39,045 | 4.3% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 994,473 | +1,664 | +5,286 | -1,080 | -5,527 | 1.3% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,019,442 | +1,624 | +6,655 | +15,592 | +19,442 | 0.0% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,041,897 | +4,328 | +16,567 | +47,147 | +41,897 | 0.1% | 4 | 2.55 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +6,706 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 998,364 | +1,483 | -378 | +15,296 | -1,636 | 1.2% | 2 | 1.96 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,017,975 | +1,093 | +4,440 | +11,453 | +17,975 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,018,477 | +1,339 | +5,069 | +11,722 | +18,477 | 0.0% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,036,004 | +4,030 | +12,228 | +21,576 | +36,004 | 0.0% | 4 | 2.39 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,012,717 | +1,239 | +4,242 | +8,497 | +12,717 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,008,949 | +1,119 | +3,703 | +7,417 | +8,949 | 0.0% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,016,446 | +1,239 | +4,242 | +9,481 | +16,446 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,012,815 | +1,240 | +4,246 | +8,419 | +12,815 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,014,546 | +1,763 | +3,921 | +10,937 | +14,546 | 0.0% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,008,935 | +1,762 | +5,966 | +9,386 | +8,935 | 0.0% | 4 | 0.65 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,017,989 | +1,350 | +5,759 | +14,325 | +17,989 | 0.1% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,010,085 | +1,084 | +5,346 | +10,608 | +10,085 | 0.1% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,011,677 | +1,284 | +4,807 | +12,284 | +11,677 | 0.0% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,017,961 | +1,089 | +4,446 | +12,656 | +17,961 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,017,961 | +1,089 | +4,446 | +12,656 | +17,961 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,045,602 | +3,026 | +17,581 | +21,278 | +45,602 | 0.2% | 6 | 2.43 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,017,814 | +4,154 | +15,275 | +23,899 | +17,814 | 0.1% | 6 | 2.32 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,047,613 | +4,060 | +19,369 | +33,524 | +47,613 | 0.3% | 5 | 1.91 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,061,317 | +3,135 | +15,622 | +33,573 | +61,317 | 0.1% | 7 | 1.34 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,061,317 | +3,135 | +15,622 | +33,573 | +61,317 | 0.1% | 7 | 1.34 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,019,735 | +3,421 | +18,950 | +39,621 | +19,735 | 0.3% | 6 | 2.25 | 20 | 20% | 0.12 |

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
