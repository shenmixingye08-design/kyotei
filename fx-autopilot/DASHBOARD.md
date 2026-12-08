# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-08T11:12 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -7,738 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,007,211 | +1,560 | +1,785 | +7,083 | +7,211 | 0.3% | 0 | 0.00 | 6 | 83% | 2.73 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 976,591 | +0 | -9,814 | -21,196 | -23,409 | 6.1% | 0 | 0.00 | 48 | 46% | 0.80 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,031,612 | +13 | -11,242 | +415 | +31,612 | 2.0% | 0 | 0.00 | 62 | 52% | 1.22 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,022,936 | +1,401 | +7,751 | +22,935 | +22,936 | 0.2% | 1 | 1.84 | 16 | 56% | 1.67 |
| regime_switch_v1 | RESEARCH_ONLY | 1,011,722 | +0 | -2,776 | +42,020 | +11,722 | 0.6% | 0 | 0.00 | 74 | 32% | 1.07 |
| trend_donchian_v1 | RESEARCH_ONLY | 999,989 | +7,168 | +15,468 | +38,240 | -11 | 2.2% | 3 | 2.83 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 962,894 | -3,486 | +8,234 | +730 | -37,106 | 3.7% | 2 | 3.46 | 57 | 30% | 0.74 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,059,531 | +3,018 | +5,926 | +42,355 | +59,531 | 0.5% | 3 | 2.53 | 9 | 78% | 15.87 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 991,478 | +2,810 | -11,273 | -16,109 | -8,522 | 3.5% | 5 | 2.04 | 761 | 47% | 0.95 |
| v12_carry_timed | REJECTED | 1,029,421 | +3,521 | +3,704 | +20,855 | +29,421 | 0.7% | 6 | 2.50 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,018,160 | +1,491 | +5,791 | +19,890 | +18,160 | 0.4% | 3 | 1.15 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,038,517 | +2,164 | +5,276 | +33,434 | +38,517 | 0.9% | 6 | 2.61 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 993,089 | -1,227 | -4,640 | -3,526 | -6,911 | 1.0% | 5 | 1.96 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,031,371 | +590 | +7,621 | +27,330 | +31,371 | 0.6% | 4 | 1.67 | 0 | — | — |
| v16_equity_rebal | REJECTED | 962,010 | -1,311 | -8,116 | -26,633 | -37,990 | 4.2% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 989,778 | +1,404 | +882 | -6,098 | -10,222 | 1.7% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,013,976 | +1,315 | +5,030 | +14,188 | +13,976 | 0.3% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,026,100 | +2,689 | +12,675 | +42,390 | +26,100 | 1.0% | 4 | 2.59 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +2,457 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 996,881 | -1,679 | +4,314 | +15,033 | -3,119 | 1.4% | 0 | 0.00 | 24 | 25% | 0.95 |
| v2_trend_carry | CHALLENGER | 1,014,009 | +1,001 | +3,583 | +12,295 | +14,009 | 0.2% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,014,165 | +844 | +2,349 | +11,425 | +14,165 | 0.2% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,023,419 | +2,725 | +7,718 | +21,534 | +23,419 | 0.9% | 4 | 2.42 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,008,718 | +1,221 | +2,883 | +8,721 | +8,718 | 0.1% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,005,340 | +723 | +2,574 | +6,513 | +5,340 | 0.2% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,012,447 | +1,221 | +2,883 | +10,290 | +12,447 | 0.1% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,008,812 | +1,222 | +2,885 | +8,644 | +8,812 | 0.1% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,011,466 | +1,143 | +4,576 | +11,644 | +11,466 | 0.3% | 4 | 0.65 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 1,003,808 | +1,139 | +4,565 | +5,609 | +3,808 | 0.3% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,013,079 | +1,456 | +5,856 | +16,767 | +13,079 | 0.2% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,005,430 | +1,169 | +2,752 | +10,813 | +5,430 | 0.2% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,007,260 | +706 | +3,672 | +11,110 | +7,260 | 0.3% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,013,991 | +1,001 | +3,367 | +14,108 | +13,991 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,013,991 | +1,001 | +3,367 | +14,108 | +13,991 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,030,429 | +4,612 | +7,035 | +25,261 | +30,429 | 0.6% | 6 | 2.46 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,004,099 | +3,436 | +8,771 | +14,332 | +4,099 | 0.6% | 6 | 2.35 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,031,278 | +4,715 | +13,020 | +29,061 | +31,278 | 0.6% | 5 | 1.94 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,049,062 | +3,713 | +10,441 | +37,352 | +49,062 | 0.4% | 7 | 1.35 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,049,062 | +3,713 | +10,441 | +37,352 | +49,062 | 0.4% | 7 | 1.35 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,004,144 | +3,900 | +12,774 | +21,655 | +4,144 | 1.3% | 6 | 2.28 | 20 | 20% | 0.12 |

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
