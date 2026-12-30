# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-30T06:56 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,009,140 | -4,946 | +5,230 | -448 | +9,140 | 1.3% | 0 | 0.00 | 19 | 58% | 1.32 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 975,498 | +299 | +6,986 | -10,907 | -24,502 | 6.2% | 1 | 2.13 | 57 | 47% | 0.81 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,052,429 | +7,184 | +3,306 | +21,628 | +52,429 | 0.0% | 0 | 0.00 | 78 | 53% | 1.31 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | +0 | -11,961 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 992,557 | +2,465 | -7,384 | -11,956 | -7,443 | 2.7% | 1 | 2.09 | 92 | 30% | 0.96 |
| trend_donchian_v1 | RESEARCH_ONLY | 997,000 | -10,620 | -13,813 | +11,490 | -3,000 | 4.1% | 2 | 0.76 | 30 | 17% | 0.91 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 965,141 | -3,800 | +10,452 | +14,815 | -34,859 | 3.5% | 0 | 0.00 | 71 | 30% | 0.79 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,083,682 | +1,774 | +3,646 | +33,452 | +83,682 | 0.1% | 2 | 1.39 | 13 | 77% | 9.38 |
| v10_carry_vix | REJECTED | 997,245 | -2,465 | +4,171 | +4,171 | -2,755 | 1.5% | 6 | 2.37 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 980,138 | -9,639 | -3,791 | -23,408 | -19,862 | 4.6% | 5 | 1.95 | 980 | 48% | 0.93 |
| v12_carry_timed | REJECTED | 1,050,937 | +3,252 | +8,746 | +27,323 | +50,937 | 0.1% | 5 | 2.05 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,035,010 | +1,462 | +5,227 | +23,193 | +35,010 | 0.1% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,069,089 | +9,685 | +4,807 | +34,886 | +69,089 | 0.1% | 6 | 2.54 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 988,788 | +1,605 | +4,326 | -7,408 | -11,212 | 1.4% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,056,687 | +7,621 | +2,085 | +33,081 | +56,687 | 0.1% | 4 | 1.63 | 0 | — | — |
| v16_equity_rebal | REJECTED | 958,646 | -3,560 | +4,693 | -11,479 | -41,354 | 4.6% | 3 | 1.20 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 996,121 | -2,729 | +4,364 | +8,401 | -3,879 | 1.1% | 4 | 1.31 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,025,619 | +2,948 | +1,094 | +16,144 | +25,619 | 0.3% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,066,799 | +7,874 | +8,310 | +53,265 | +66,799 | 0.1% | 4 | 2.49 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +0 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,004,970 | -4,726 | +7,024 | +15,911 | +4,970 | 0.7% | 0 | 0.00 | 29 | 31% | 1.07 |
| v2_trend_carry | CHALLENGER | 1,022,498 | +1,661 | +1,584 | +12,233 | +22,498 | 0.1% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,023,338 | +1,764 | +1,294 | +11,049 | +23,338 | 0.1% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,042,228 | -3,875 | +11,694 | +29,259 | +42,228 | 0.5% | 4 | 2.79 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,013,254 | +1,661 | +1,584 | +7,887 | +13,254 | 0.2% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,010,892 | +1,665 | +1,565 | +8,603 | +10,892 | 0.1% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,016,695 | +1,373 | +1,296 | +7,599 | +16,695 | 0.2% | 4 | 0.64 | 2 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,013,588 | +1,661 | +1,587 | +8,131 | +13,588 | 0.2% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,020,279 | +1,576 | +2,157 | +13,620 | +20,279 | 0.1% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,014,925 | +918 | +2,839 | +15,908 | +14,925 | 0.1% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,021,908 | +877 | +1,991 | +15,446 | +21,908 | 0.1% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,013,692 | +1,179 | +2,354 | +11,532 | +13,692 | 0.1% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,018,702 | +2,211 | +2,143 | +15,135 | +18,702 | 0.0% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,022,520 | +1,666 | +1,594 | +11,715 | +22,520 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,022,520 | +1,666 | +1,594 | +11,715 | +22,520 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,054,928 | +3,504 | +9,524 | +33,448 | +54,928 | 0.1% | 5 | 2.00 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,030,553 | +5,932 | +4,922 | +35,697 | +30,553 | 0.2% | 5 | 1.88 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,059,513 | +3,645 | +6,953 | +43,173 | +59,513 | 0.4% | 5 | 1.89 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,068,786 | +3,523 | +3,656 | +31,058 | +68,786 | 0.7% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,068,786 | +3,523 | +3,656 | +31,058 | +68,786 | 0.7% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,036,031 | +5,579 | +5,676 | +45,280 | +36,031 | 0.4% | 6 | 2.22 | 21 | 24% | 0.22 |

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
