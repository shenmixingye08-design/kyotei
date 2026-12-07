# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-07T02:55 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | -7,738 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,005,426 | +0 | -4,162 | +5,298 | +5,426 | 0.5% | 0 | 0.00 | 5 | 80% | 2.30 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 976,591 | +0 | -9,814 | -21,196 | -23,409 | 6.1% | 0 | 0.00 | 48 | 46% | 0.80 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,031,222 | -77 | +421 | +25 | +31,222 | 2.0% | 1 | 0.10 | 61 | 51% | 1.22 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,023,883 | +840 | +3,750 | +23,882 | +23,883 | 0.0% | 1 | 1.83 | 16 | 56% | 1.67 |
| regime_switch_v1 | RESEARCH_ONLY | 1,007,403 | -1,000 | +6,050 | +37,701 | +7,403 | 1.1% | 1 | 1.36 | 73 | 32% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,002,781 | +2,579 | +16,205 | +41,032 | +2,781 | 1.9% | 3 | 2.82 | 22 | 9% | 0.13 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 966,379 | +0 | +14,492 | +4,216 | -33,621 | 3.4% | 0 | 0.00 | 57 | 30% | 0.74 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,061,488 | +1,085 | +9,609 | +44,313 | +61,488 | 0.4% | 1 | 1.05 | 9 | 78% | 15.87 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 992,023 | +1,110 | -11,205 | -15,564 | -7,977 | 3.5% | 5 | 1.93 | 741 | 47% | 0.96 |
| v12_carry_timed | REJECTED | 1,032,695 | +1,308 | +7,925 | +24,129 | +32,695 | 0.4% | 6 | 2.50 | 1 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,019,507 | +747 | +7,235 | +21,237 | +19,507 | 0.3% | 3 | 1.14 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,037,439 | -247 | +836 | +32,356 | +37,439 | 1.0% | 6 | 2.61 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 995,136 | +194 | -1,971 | -1,480 | -4,864 | 0.8% | 5 | 1.96 | 4 | 25% | 0.21 |
| v14_term_ratemom | REJECTED | 1,033,035 | +9 | +8,509 | +28,994 | +33,035 | 0.4% | 4 | 1.67 | 0 | — | — |
| v16_equity_rebal | REJECTED | 963,373 | +579 | -6,752 | -25,270 | -36,627 | 4.1% | 4 | 1.53 | 3 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 989,716 | +1,050 | +2,284 | -6,160 | -10,284 | 1.7% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,014,607 | +285 | +4,426 | +14,819 | +14,607 | 0.2% | 4 | 0.77 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,030,415 | +801 | +14,860 | +46,705 | +30,415 | 0.5% | 4 | 2.57 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | +2,457 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 999,616 | -742 | +10,389 | +17,769 | -384 | 1.1% | 1 | 1.22 | 23 | 26% | 1.02 |
| v2_trend_carry | CHALLENGER | 1,014,835 | +240 | +4,283 | +13,121 | +14,835 | 0.1% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,014,729 | +285 | +1,998 | +11,989 | +14,729 | 0.2% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,026,952 | +1,655 | +13,818 | +25,067 | +26,952 | 0.5% | 4 | 2.41 | 0 | — | — |
| v3_carry_trend_7p | REJECTED | 1,009,600 | +477 | +4,104 | +9,604 | +9,600 | 0.0% | 4 | 0.65 | 2 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,006,251 | +380 | +3,749 | +7,424 | +6,251 | 0.1% | 4 | 0.55 | 2 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,013,330 | +477 | +4,104 | +11,172 | +13,330 | 0.0% | 4 | 0.65 | 0 | — | — |
| v4_carry_trend_daily | REJECTED | 1,009,695 | +478 | +4,109 | +9,527 | +9,695 | 0.0% | 4 | 0.65 | 4 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,012,257 | +439 | +5,131 | +12,435 | +12,257 | 0.2% | 4 | 0.64 | 3 | 0% | 0.00 |
| v4_carry_trend_h4 | REJECTED | 1,004,596 | +438 | +5,113 | +6,397 | +4,596 | 0.2% | 4 | 0.65 | 32 | 34% | 0.43 |
| v5_carry_trend_daily_10p | REJECTED | 1,013,736 | +538 | +7,114 | +17,424 | +13,736 | 0.1% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,006,219 | +332 | +3,636 | +11,602 | +6,219 | 0.1% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,008,253 | +227 | +4,139 | +12,103 | +8,253 | 0.2% | 4 | 0.72 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,014,812 | +239 | +3,551 | +14,929 | +14,812 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,014,812 | +239 | +3,551 | +14,929 | +14,812 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,031,332 | +1,284 | +8,854 | +26,164 | +31,332 | 0.5% | 6 | 2.46 | 1 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,006,790 | +1,110 | +11,326 | +17,023 | +6,790 | 0.4% | 6 | 2.35 | 2 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,033,417 | +1,497 | +16,885 | +31,201 | +33,417 | 0.4% | 5 | 1.94 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,049,418 | +939 | +10,748 | +37,708 | +49,418 | 0.4% | 7 | 1.35 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,049,418 | +939 | +10,748 | +37,708 | +49,418 | 0.4% | 7 | 1.35 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,006,150 | +795 | +13,513 | +23,660 | +6,150 | 1.1% | 6 | 2.28 | 20 | 20% | 0.12 |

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
