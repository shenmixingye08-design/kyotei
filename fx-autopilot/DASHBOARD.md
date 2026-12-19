# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-19T02:40 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,008,977 | +0 | -1,442 | +706 | +8,977 | 0.8% | 0 | 0.00 | 12 | 67% | 1.60 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 968,512 | -10,310 | -9,589 | -22,798 | -31,488 | 6.8% | 0 | 0.00 | 52 | 44% | 0.75 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,044,464 | -4,514 | -5,824 | +33,745 | +44,464 | 0.7% | 1 | 1.65 | 74 | 51% | 1.28 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | -6,011 | +8,533 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 1,004,635 | +0 | +6,715 | +25,204 | +4,635 | 1.5% | 0 | 0.00 | 83 | 31% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,013,974 | -7,439 | +7,416 | +25,439 | +13,974 | 2.5% | 2 | 1.28 | 26 | 15% | 0.30 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 968,908 | -1,691 | -2,134 | +14,725 | -31,092 | 3.1% | 0 | 0.00 | 64 | 31% | 0.78 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,081,985 | +6,289 | +17,468 | +45,511 | +81,985 | 0.0% | 2 | 1.29 | 11 | 73% | 8.13 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 990,966 | -3,500 | +10,588 | -18,680 | -9,034 | 3.6% | 0 | 0.00 | 890 | 48% | 0.96 |
| v12_carry_timed | REJECTED | 1,044,970 | +3,574 | +5,075 | +22,557 | +44,970 | 0.3% | 5 | 2.06 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,029,912 | +4,769 | +6,396 | +19,212 | +29,912 | 0.0% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,066,101 | +4,541 | +17,646 | +33,525 | +66,101 | 0.1% | 6 | 2.54 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 986,751 | +255 | -6,191 | -9,563 | -13,249 | 1.6% | 3 | 1.32 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,054,415 | +4,646 | +17,222 | +35,608 | +54,415 | 0.2% | 4 | 1.63 | 0 | — | — |
| v16_equity_rebal | REJECTED | 952,477 | +507 | -8,176 | -20,566 | -47,523 | 5.2% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 991,338 | +1,114 | -1,471 | +2,505 | -8,662 | 1.6% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,025,488 | +1,415 | +7,670 | +19,116 | +25,488 | 0.3% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,059,415 | +8,797 | +21,846 | +55,878 | +59,415 | 0.2% | 4 | 2.50 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | -641 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,002,941 | +0 | +6,060 | +8,283 | +2,941 | 0.8% | 0 | 0.00 | 26 | 31% | 1.05 |
| v2_trend_carry | CHALLENGER | 1,021,610 | +1,585 | +4,728 | +13,749 | +21,610 | 0.1% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,022,478 | +1,019 | +5,339 | +13,005 | +22,478 | 0.2% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,034,797 | +3,822 | +2,823 | +23,968 | +34,797 | 0.4% | 3 | 1.98 | 1 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,011,928 | +956 | +451 | +8,282 | +11,928 | 0.3% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,009,584 | +950 | +1,754 | +8,655 | +9,584 | 0.2% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,015,658 | +956 | +451 | +8,282 | +15,658 | 0.3% | 3 | 0.44 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,012,697 | +1,586 | +1,123 | +8,960 | +12,697 | 0.2% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,018,556 | +1,242 | +5,773 | +14,304 | +18,556 | 0.3% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,012,945 | +1,241 | +5,773 | +13,120 | +12,945 | 0.3% | 4 | 0.64 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,020,801 | +1,502 | +4,163 | +15,217 | +20,801 | 0.2% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,012,422 | +975 | +3,421 | +11,277 | +12,422 | 0.2% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,016,652 | +2,119 | +6,259 | +15,904 | +16,652 | 0.1% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,021,615 | +1,586 | +4,743 | +13,880 | +21,615 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,021,615 | +1,586 | +4,743 | +13,880 | +21,615 | 0.1% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,048,443 | +4,777 | +5,868 | +23,978 | +48,443 | 0.2% | 5 | 2.02 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,027,259 | +4,472 | +13,600 | +35,514 | +27,259 | 0.6% | 5 | 1.89 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,056,325 | +3,755 | +12,772 | +42,045 | +56,325 | 0.7% | 5 | 1.90 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,068,342 | +1,034 | +10,160 | +34,081 | +68,342 | 0.7% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,068,342 | +1,034 | +10,160 | +34,081 | +68,342 | 0.7% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,034,821 | +4,401 | +18,507 | +45,662 | +34,821 | 0.6% | 6 | 2.22 | 20 | 20% | 0.12 |

## バックテスト（LOCK 後に 1 回だけ評価。コスト込み・retail_jp）

| 戦略 | 状態 | TEST 取引 | TEST 収益 | TEST PF | TEST Sharpe | TEST MaxDD | FWD 収益 | FWD PF | FWD Sharpe | 2倍コスト PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY | 1,165 | -12.5% | 0.94 | -0.49 | -15.1% | -9.7% | 0.87 | -0.90 | 0.88 |
| ml_logit_v1 | RESEARCH_ONLY | 514 | +1.5% | 1.02 | 0.11 | -12.7% | -2.4% | 0.88 | -0.40 | 0.91 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 387 | -13.9% | 0.84 | -0.75 | -15.4% | -11.4% | 0.83 | -1.15 | 0.79 |
| mr_zscore_v1 | RESEARCH_ONLY | 250 | -11.3% | 0.83 | -0.61 | -15.4% | -8.8% | 0.88 | -0.70 | 0.78 |
| mtf_pullback_v1 | RESEARCH_ONLY | 134 | -10.7% | 0.74 | -0.92 | -15.0% | -6.9% | 0.80 | -0.87 | 0.71 |
| regime_switch_v1 | RESEARCH_ONLY | 410 | -6.5% | 0.94 | -0.19 | -15.1% | -13.8% | 0.72 | -1.16 | 0.92 |
| trend_donchian_v1 | RESEARCH_ONLY | 112 | +16.8% | 1.48 | 0.56 | -15.1% | -13.6% | 0.16 | -1.56 | 1.41 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 279 | -5.9% | 0.91 | -0.21 | -15.2% | -3.5% | 0.95 | -0.16 | 0.87 |
| trend_tsmom_v1 | RESEARCH_ONLY | 255 | +10.3% | 1.15 | 0.51 | -7.0% | -2.5% | 0.89 | -0.26 | 1.09 |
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
