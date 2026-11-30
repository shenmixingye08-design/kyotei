# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-11-30T08:39 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -11,595 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,008,382 | -1,206 | +112 | +8,254 | +8,382 | 0.2% | 1 | 2.85 | 4 | 100% | — |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 986,405 | +0 | +3,202 | -27,413 | -13,595 | 5.1% | 0 | 0.00 | 43 | 49% | 0.87 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,030,801 | +0 | +20,004 | +6,227 | +30,801 | 2.0% | 0 | 0.00 | 53 | 53% | 1.25 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,020,133 | +1,207 | +13,123 | +27,253 | +20,133 | 0.0% | 0 | 0.00 | 14 | 57% | 1.69 |
| regime_switch_v1 | RESEARCH_ONLY | 1,003,417 | +2,064 | +2,835 | +24,775 | +3,417 | 1.5% | 3 | 3.16 | 59 | 31% | 1.01 |
| trend_donchian_v1 | RESEARCH_ONLY | 986,847 | +3,397 | +484 | +27,382 | -13,153 | 3.5% | 2 | 1.25 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 952,154 | +2,189 | -1,797 | +2,563 | -47,846 | 4.8% | 3 | 3.88 | 52 | 27% | 0.58 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,051,329 | +3,435 | +10,575 | +28,057 | +51,329 | 0.6% | 2 | 1.64 | 7 | 71% | 10.47 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 1,003,727 | -397 | +3,268 | -16,018 | +3,727 | 2.3% | 5 | 2.02 | 671 | 48% | 1.02 |
| v12_carry_timed | REJECTED | 1,025,140 | +3,180 | +5,236 | +25,140 | +25,140 | 0.3% | 5 | 2.20 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,012,345 | +2,265 | +4,623 | +12,345 | +12,345 | 0.3% | 2 | 0.84 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,035,122 | +4,034 | +2,759 | +35,122 | +35,122 | 1.2% | 5 | 2.28 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 997,538 | +2,517 | +1,016 | -2,462 | -2,462 | 0.5% | 3 | 1.31 | 3 | 0% | 0.00 |
| v14_term_ratemom | REJECTED | 1,024,200 | +1,908 | +5,628 | +24,200 | +24,200 | 0.3% | 2 | 0.93 | 0 | — | — |
| v16_equity_rebal | REJECTED | 970,125 | +0 | -1,656 | -29,875 | -29,875 | 3.4% | 0 | 0.00 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 987,990 | -260 | +1,468 | -12,010 | -12,010 | 1.9% | 2 | 0.75 | 1 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,009,942 | +1,737 | +3,198 | +9,942 | +9,942 | 0.3% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,014,459 | +4,239 | +13,105 | +16,027 | +14,459 | 0.6% | 4 | 2.62 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +1,193 | -5,597 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 990,763 | +1,104 | +2,292 | +19,319 | -9,237 | 1.8% | 1 | 1.93 | 20 | 25% | 0.76 |
| v2_trend_carry | CHALLENGER | 1,010,625 | +794 | +2,326 | +10,441 | +10,625 | 0.0% | 3 | 0.44 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,012,416 | +1,009 | +2,191 | +10,577 | +12,416 | 0.2% | 3 | 0.46 | 0 | — | — |
| v3_carry_only | REJECTED | 1,014,124 | +854 | +7,866 | +16,432 | +14,124 | 0.3% | 4 | 2.44 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,005,719 | +572 | +2,457 | +5,535 | +5,719 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,002,595 | +549 | +2,466 | +2,101 | +2,595 | 0.0% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,009,448 | +572 | +2,457 | +8,822 | +9,448 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,005,810 | +572 | +2,459 | +6,839 | +5,810 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,007,211 | +1,191 | +2,926 | +6,584 | +7,211 | 0.1% | 4 | 0.65 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 999,566 | +1,190 | +116 | -1,839 | -434 | 0.7% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,006,978 | +1,418 | +2,727 | +11,965 | +6,978 | 0.1% | 4 | 0.58 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,002,633 | +1,045 | +1,940 | +9,286 | +2,633 | 0.3% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,003,878 | +1,167 | +3,370 | +4,518 | +3,878 | 0.2% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,011,072 | +1,100 | +2,887 | +11,293 | +11,072 | 0.1% | 4 | 0.62 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,011,072 | +1,100 | +2,887 | +11,293 | +11,072 | 0.1% | 4 | 0.62 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,022,768 | +2,855 | +4,007 | +22,768 | +22,768 | 0.4% | 5 | 2.17 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 995,142 | +1,461 | +6,717 | -4,858 | -4,858 | 0.8% | 4 | 1.63 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,017,423 | +3,304 | +6,544 | +17,423 | +17,423 | 0.1% | 4 | 1.60 | 1 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,039,131 | +3,273 | +3,492 | +39,131 | +39,131 | 0.5% | 7 | 1.37 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,039,131 | +3,273 | +3,492 | +39,131 | +39,131 | 0.5% | 7 | 1.37 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 992,246 | +5,227 | +7,143 | +8,855 | -7,754 | 2.5% | 6 | 2.31 | 20 | 20% | 0.12 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.92 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.3% | 0.88 | -0.40 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -9.8% | 0.85 | -1.02 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.72 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -5.9% | 0.82 | -0.78 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.19 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.59 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.17 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -5.4% | 0.76 | -0.66 | 1.09 |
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
