# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2027-01-02T03:47 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,009,140 | +0 | +5,230 | +3,714 | +9,140 | 1.3% | 0 | 0.00 | 19 | 58% | 1.32 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 970,244 | +0 | -5,317 | -6,501 | -29,756 | 6.7% | 0 | 0.00 | 58 | 47% | 0.78 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,038,441 | -11,060 | -10,683 | +6,969 | +38,441 | 1.3% | 1 | 1.49 | 81 | 51% | 1.21 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,009,571 | +6,315 | +1,399 | -5,614 | +9,571 | 1.5% | 1 | 1.88 | 23 | 43% | 1.05 |
| regime_switch_v1 | RESEARCH_ONLY | 988,874 | +1,571 | -16,634 | -4,013 | -11,126 | 3.0% | 2 | 2.83 | 93 | 30% | 0.94 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,003,306 | +4,843 | -5,590 | +8,304 | +3,306 | 3.5% | 3 | 1.62 | 30 | 17% | 0.91 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 962,828 | -6,121 | +5,984 | -5,570 | -37,172 | 3.7% | 0 | 0.00 | 72 | 29% | 0.77 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,091,525 | +6,587 | +13,511 | +30,553 | +91,525 | 0.0% | 2 | 1.38 | 13 | 77% | 9.38 |
| v10_carry_vix | REJECTED | 1,001,099 | +6,571 | +8,674 | +8,025 | +1,099 | 1.1% | 6 | 2.37 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 970,746 | -7,178 | -12,606 | -29,215 | -29,254 | 5.6% | 0 | 0.00 | 1010 | 47% | 0.90 |
| v12_carry_timed | REJECTED | 1,061,491 | +9,144 | +20,902 | +27,700 | +61,491 | 0.0% | 5 | 2.03 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,041,837 | +6,334 | +12,704 | +23,421 | +41,837 | 0.0% | 3 | 1.12 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,077,120 | +4,775 | +17,370 | +39,048 | +77,120 | 0.0% | 6 | 2.52 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 994,161 | +5,096 | +10,338 | -7,828 | -5,839 | 0.9% | 3 | 1.31 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,065,912 | +4,633 | +16,618 | +36,915 | +65,912 | 0.0% | 4 | 1.61 | 0 | — | — |
| v16_equity_rebal | REJECTED | 957,675 | +2,186 | +286 | -12,450 | -42,325 | 4.7% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 997,572 | +3,893 | +3,781 | +5,893 | -2,428 | 1.0% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,029,742 | +2,002 | +7,858 | +18,182 | +29,742 | 0.0% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,081,435 | +9,744 | +28,321 | +57,181 | +81,435 | 0.1% | 4 | 2.45 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,005,787 | -3,015 | +6,537 | +592 | +5,787 | 0.6% | 2 | 1.87 | 30 | 30% | 1.00 |
| v2_trend_carry | CHALLENGER | 1,025,664 | +1,950 | +6,211 | +12,707 | +25,664 | 0.0% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,026,178 | +1,600 | +5,578 | +13,269 | +26,178 | 0.0% | 3 | 0.48 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,045,898 | +7,466 | +10,743 | +19,679 | +45,898 | 0.1% | 4 | 2.78 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,016,420 | +1,950 | +6,211 | +7,766 | +16,420 | 0.0% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,014,048 | +1,938 | +6,187 | +8,485 | +14,048 | 0.0% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,019,961 | +2,143 | +6,022 | +7,578 | +19,961 | 0.0% | 4 | 0.64 | 2 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,016,755 | +1,952 | +6,214 | +8,006 | +16,755 | 0.0% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,023,546 | +2,144 | +6,714 | +13,183 | +23,546 | 0.0% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,017,419 | +2,206 | +5,539 | +14,717 | +17,419 | 0.0% | 4 | 0.63 | 38 | 42% | 1.01 |
| v5_carry_trend_daily_10p | REJECTED | 1,026,022 | +3,142 | +7,439 | +14,866 | +26,022 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,016,977 | +2,515 | +6,521 | +11,669 | +16,977 | 0.0% | 4 | 0.57 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,022,557 | +2,492 | +7,458 | +16,000 | +22,557 | 0.0% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,025,695 | +1,948 | +6,218 | +12,774 | +25,695 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,025,695 | +1,948 | +6,218 | +12,774 | +25,695 | 0.0% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,064,880 | +9,424 | +20,490 | +31,973 | +64,880 | 0.0% | 5 | 1.99 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,040,771 | +6,035 | +19,991 | +39,846 | +40,771 | 0.0% | 5 | 1.86 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,072,417 | +9,755 | +23,994 | +45,949 | +72,417 | 0.0% | 5 | 1.87 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,076,678 | +5,305 | +15,128 | +31,617 | +76,678 | 0.0% | 7 | 1.32 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,076,678 | +5,305 | +15,128 | +31,617 | +76,678 | 0.0% | 7 | 1.32 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,050,364 | +9,542 | +26,011 | +50,782 | +50,364 | 0.0% | 6 | 2.19 | 21 | 24% | 0.22 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.89 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.4% | 0.89 | -0.38 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -11.3% | 0.83 | -1.12 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.69 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -6.7% | 0.81 | -0.83 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.15 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.54 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.16 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -2.9% | 0.87 | -0.30 | 1.09 |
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
