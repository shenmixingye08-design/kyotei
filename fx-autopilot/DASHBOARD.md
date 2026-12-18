# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-18T10:02 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,008,977 | +0 | +5,526 | +706 | +8,977 | 0.8% | 0 | 0.00 | 12 | 67% | 1.60 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 968,512 | -4,733 | -9,589 | -24,419 | -31,488 | 6.8% | 0 | 0.00 | 52 | 44% | 0.75 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,044,494 | +1,945 | -4,605 | +32,437 | +44,494 | 0.7% | 2 | 3.50 | 73 | 51% | 1.24 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | -13,319 | -6,011 | +8,533 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 1,004,635 | -7,053 | +6,715 | +24,533 | +4,635 | 1.5% | 0 | 0.00 | 83 | 31% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,012,843 | -19,639 | +10,487 | +25,635 | +12,843 | 2.6% | 2 | 1.28 | 26 | 15% | 0.30 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 972,229 | +1,187 | +1,187 | +18,047 | -27,771 | 2.8% | 1 | 1.66 | 63 | 32% | 0.80 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,077,328 | +652 | +18,043 | +40,358 | +77,328 | 0.3% | 2 | 1.29 | 11 | 73% | 8.13 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 990,933 | +1,071 | +10,855 | -19,204 | -9,067 | 3.6% | 5 | 1.86 | 880 | 48% | 0.95 |
| v12_carry_timed | REJECTED | 1,041,670 | -4,420 | +6,521 | +18,880 | +41,670 | 0.6% | 5 | 2.07 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,026,399 | -626 | +7,475 | +15,886 | +26,399 | 0.2% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,063,587 | +3,017 | +20,615 | +30,143 | +63,587 | 0.4% | 6 | 2.55 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 986,710 | -2,103 | -6,718 | -9,630 | -13,290 | 1.6% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,051,636 | +1,645 | +19,609 | +32,459 | +51,636 | 0.5% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 951,740 | -1,463 | -9,185 | -21,000 | -48,260 | 5.2% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 990,304 | -2,008 | -433 | +1,868 | -9,696 | 1.7% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,023,951 | -1,868 | +8,264 | +17,494 | +23,951 | 0.5% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,052,015 | -2,592 | +22,554 | +46,834 | +52,015 | 0.9% | 4 | 2.52 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | -1,881 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,002,941 | -13 | +6,060 | +5,558 | +2,941 | 0.8% | 0 | 0.00 | 26 | 31% | 1.05 |
| v2_trend_carry | CHALLENGER | 1,019,950 | -1,550 | +4,686 | +12,092 | +19,950 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,021,378 | -1,337 | +5,845 | +11,429 | +21,378 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,030,159 | -7,596 | +1,289 | +20,006 | +30,159 | 0.9% | 3 | 1.99 | 1 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,010,613 | -3,631 | +0 | +7,071 | +10,613 | 0.4% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,008,278 | -1,986 | +1,711 | +7,305 | +8,278 | 0.3% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,014,342 | -3,631 | +0 | +7,071 | +14,342 | 0.4% | 3 | 0.44 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,036 | -3,307 | +328 | +7,404 | +11,036 | 0.4% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,017,091 | -2,007 | +6,217 | +12,874 | +17,091 | 0.4% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,011,480 | -2,006 | +6,216 | +11,757 | +11,480 | 0.4% | 4 | 0.64 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,019,273 | -2,266 | +5,025 | +13,892 | +19,273 | 0.3% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,011,283 | -1,915 | +3,962 | +10,025 | +11,283 | 0.3% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,014,917 | -576 | +6,717 | +13,855 | +14,917 | 0.2% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,019,956 | -1,540 | +4,702 | +11,882 | +19,956 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,019,956 | -1,540 | +4,702 | +11,882 | +19,956 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,044,382 | -3,116 | +7,742 | +20,625 | +44,382 | 0.6% | 5 | 2.02 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,022,705 | -4,376 | +13,837 | +30,187 | +22,705 | 1.0% | 5 | 1.90 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,052,215 | -7,337 | +15,690 | +37,884 | +52,215 | 1.0% | 5 | 1.91 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,066,547 | -5,504 | +12,683 | +32,599 | +66,547 | 0.9% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,066,547 | -5,504 | +12,683 | +32,599 | +66,547 | 0.9% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,031,215 | -3,996 | +22,518 | +41,171 | +31,215 | 0.9% | 6 | 2.22 | 20 | 20% | 0.12 |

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
