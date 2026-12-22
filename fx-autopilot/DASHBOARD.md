# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-22T00:54 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,003,910 | -5,066 | -5,066 | -4,360 | +3,910 | 1.3% | 0 | 0.00 | 13 | 62% | 1.19 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 968,512 | +0 | -9,602 | -14,691 | -31,488 | 6.8% | 0 | 0.00 | 52 | 44% | 0.75 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,049,124 | +3,710 | +3,308 | +49,841 | +49,124 | 0.3% | 0 | 0.00 | 75 | 52% | 1.30 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | -6,011 | +1,162 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 1,004,635 | +0 | -524 | +2,711 | +4,635 | 1.5% | 0 | 0.00 | 83 | 31% | 1.02 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,010,283 | -3,254 | -11,080 | +15,875 | +10,283 | 2.9% | 1 | 0.41 | 27 | 19% | 1.09 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 960,013 | -8,895 | -11,029 | +1,629 | -39,987 | 4.0% | 1 | 2.36 | 67 | 30% | 0.74 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,078,309 | -2,429 | +5,770 | +31,664 | +78,309 | 0.4% | 2 | 1.40 | 12 | 75% | 9.20 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 990,387 | -579 | +5,104 | -9,380 | -9,613 | 3.6% | 0 | 0.00 | 905 | 48% | 0.96 |
| v12_carry_timed | REJECTED | 1,040,734 | -3,089 | -2,714 | +22,065 | +40,734 | 0.7% | 5 | 2.07 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,028,447 | -566 | +3,812 | +18,821 | +28,447 | 0.2% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,061,532 | -3,250 | +6,484 | +21,775 | +61,532 | 0.6% | 6 | 2.55 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 984,353 | -1,978 | -5,876 | -12,152 | -15,647 | 1.8% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,051,436 | -1,631 | +7,772 | +30,556 | +51,436 | 0.5% | 4 | 1.64 | 0 | — | — |
| v16_equity_rebal | REJECTED | 954,867 | +2,263 | -647 | -16,798 | -45,133 | 4.9% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 992,514 | +1,340 | +322 | +9,494 | -7,486 | 1.5% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,023,314 | -1,657 | +1,001 | +13,820 | +23,314 | 0.5% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,054,095 | -3,291 | +7,867 | +47,594 | +54,095 | 0.7% | 4 | 2.52 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | -316 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 1,001,143 | -1,798 | +2,611 | +3,330 | +1,143 | 1.0% | 1 | 1.44 | 26 | 31% | 1.05 |
| v2_trend_carry | CHALLENGER | 1,019,999 | -1,243 | +586 | +11,340 | +19,999 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,021,290 | -779 | +1,058 | +9,248 | +21,290 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,031,148 | -1,842 | -4,037 | +30,110 | +31,148 | 0.8% | 2 | 1.48 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,010,822 | -841 | -2,303 | +8,465 | +10,822 | 0.4% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,008,479 | -842 | -778 | +8,753 | +8,479 | 0.3% | 3 | 0.44 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,014,551 | -841 | -2,303 | +8,465 | +14,551 | 0.4% | 3 | 0.44 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,086 | -1,243 | -2,137 | +8,642 | +11,086 | 0.4% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,017,344 | -763 | +1,058 | +12,181 | +17,344 | 0.4% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,011,732 | -763 | +1,058 | +13,174 | +11,732 | 0.4% | 4 | 0.64 | 33 | 36% | 0.48 |
| v5_carry_trend_daily_10p | REJECTED | 1,019,292 | -1,041 | +187 | +14,778 | +19,292 | 0.3% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,010,818 | -1,224 | -412 | +9,931 | +10,818 | 0.3% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,015,425 | -678 | +2,416 | +13,485 | +15,425 | 0.2% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,020,008 | -1,240 | +606 | +10,487 | +20,008 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,020,008 | -1,240 | +606 | +10,487 | +20,008 | 0.3% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,044,097 | -3,053 | -1,311 | +25,995 | +44,097 | 0.6% | 5 | 2.02 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,022,767 | -3,171 | +1,031 | +34,588 | +22,767 | 1.0% | 5 | 1.90 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,050,727 | -4,163 | -1,087 | +40,460 | +50,727 | 1.2% | 5 | 1.91 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,064,080 | -3,388 | -1,784 | +26,405 | +64,080 | 1.1% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,064,080 | -3,388 | -1,784 | +26,405 | +64,080 | 1.1% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,027,990 | -5,038 | +1,926 | +37,515 | +27,990 | 1.2% | 6 | 2.23 | 20 | 20% | 0.12 |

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
