# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-17T13:49 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,008,977 | +0 | +1,765 | +706 | +8,977 | 0.8% | 0 | 0.00 | 12 | 67% | 1.60 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 973,245 | -5,656 | -4,857 | -19,686 | -26,755 | 6.4% | 0 | 0.00 | 51 | 45% | 0.78 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,037,985 | -6,793 | -55 | +20,366 | +37,985 | 1.4% | 1 | 1.33 | 72 | 50% | 1.21 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,017,443 | -4,048 | +3,260 | +22,561 | +17,443 | 0.7% | 1 | 1.53 | 19 | 53% | 1.50 |
| regime_switch_v1 | RESEARCH_ONLY | 1,004,635 | -12,195 | -4,668 | +31,761 | +4,635 | 1.5% | 0 | 0.00 | 83 | 31% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,020,055 | -13,003 | +20,369 | +35,216 | +20,055 | 1.9% | 3 | 2.84 | 25 | 12% | 0.19 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 971,042 | +0 | -994 | +10,739 | -28,958 | 2.9% | 0 | 0.00 | 63 | 32% | 0.80 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,078,326 | +2,016 | +19,525 | +47,218 | +78,326 | 0.2% | 2 | 1.29 | 11 | 73% | 8.13 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 989,329 | -5,456 | -1,793 | -17,791 | -10,671 | 3.7% | 0 | 0.00 | 870 | 48% | 0.96 |
| v12_carry_timed | REJECTED | 1,040,163 | -3,030 | +3,978 | +19,522 | +40,163 | 0.8% | 5 | 2.07 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,024,027 | -2,118 | +2,666 | +15,618 | +24,027 | 0.5% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,064,339 | +1,454 | +27,793 | +36,640 | +64,339 | 0.3% | 6 | 2.55 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 985,803 | -1,510 | -9,369 | -8,350 | -14,197 | 1.7% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,053,542 | +2,286 | +26,823 | +37,097 | +53,542 | 0.1% | 4 | 1.63 | 0 | — | — |
| v16_equity_rebal | REJECTED | 948,192 | -4,310 | -19,508 | -25,388 | -51,808 | 5.6% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 987,027 | -4,656 | -8,693 | -2,918 | -12,973 | 2.0% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,025,568 | -725 | +13,101 | +20,016 | +25,568 | 0.3% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,052,322 | -2,100 | +27,614 | +53,055 | +52,322 | 0.8% | 4 | 2.52 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +2,092 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,002,941 | +1,187 | +6,060 | +12,283 | +2,941 | 0.8% | 0 | 0.00 | 26 | 31% | 1.05 |
| v2_trend_carry | CHALLENGER | 1,020,512 | -902 | +6,819 | +13,307 | +20,512 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,022,141 | -923 | +8,479 | +13,372 | +22,141 | 0.2% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,028,214 | -7,741 | -2,772 | +17,322 | +28,214 | 1.1% | 3 | 2.00 | 1 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,010,908 | -2,777 | +457 | +6,989 | +10,908 | 0.4% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,008,578 | -1,587 | +2,138 | +7,951 | +8,578 | 0.3% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,014,637 | -2,777 | +457 | +6,989 | +14,637 | 0.4% | 3 | 0.44 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,004 | -2,780 | +457 | +6,995 | +11,004 | 0.4% | 3 | 0.44 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,017,601 | -1,749 | +6,680 | +13,326 | +17,601 | 0.3% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,011,991 | -1,747 | +8,455 | +11,747 | +11,991 | 0.3% | 4 | 0.64 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,019,306 | -1,661 | +5,063 | +14,921 | +19,306 | 0.3% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,011,341 | -1,184 | +4,916 | +11,082 | +11,341 | 0.3% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,015,093 | -529 | +8,338 | +15,631 | +15,093 | 0.2% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,020,518 | -886 | +6,839 | +13,594 | +20,518 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,020,518 | -886 | +6,839 | +13,594 | +20,518 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,041,608 | -4,399 | +2,363 | +19,880 | +41,608 | 0.9% | 5 | 2.03 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,024,810 | -2,763 | +19,892 | +33,186 | +24,810 | 0.8% | 5 | 1.89 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,052,682 | -4,580 | +17,763 | +39,836 | +52,682 | 1.0% | 5 | 1.90 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,068,305 | -3,159 | +17,905 | +37,368 | +68,305 | 0.7% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,068,305 | -3,159 | +17,905 | +37,368 | +68,305 | 0.7% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,033,431 | -342 | +30,130 | +47,999 | +33,431 | 0.7% | 6 | 2.22 | 20 | 20% | 0.12 |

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
