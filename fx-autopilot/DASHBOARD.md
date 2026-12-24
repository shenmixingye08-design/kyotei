# FX AUTOPILOT ダッシュボード（PAPER ONLY）

更新: 2026-12-24T01:49 UTC ／ モード: **PAPER** ／ LIVE: **無効**（本人の明示承認まで開始しない）

**Champion:** CASH（取引しない） — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
**LIVE 候補:** なし

## PAPER 口座（LOCK 後の Forward。各 ¥1,000,000 の仮想口座）

| 戦略 | 状態 | 残高 | 今日 | 7D | 30D | 累計 | DD | 建玉 | Lev | 取引 | 勝率 | PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ml_lgbm_v1 | RESEARCH_ONLY / KILL | 861,913 | +0 | +0 | +0 | -138,087 | 15.2% | 0 | 0.00 | 182 | 41% | 0.61 |
| ml_logit_v1 | RESEARCH_ONLY | 1,003,910 | +0 | -5,066 | -4,360 | +3,910 | 1.3% | 0 | 0.00 | 13 | 62% | 1.19 |
| mr_rsi_bb_v1 | RESEARCH_ONLY | 970,489 | +1,977 | -2,755 | -5,087 | -29,511 | 6.7% | 1 | 2.67 | 52 | 44% | 0.75 |
| mr_zscore_v1 | RESEARCH_ONLY | 1,049,124 | +0 | +13,517 | +31,174 | +49,124 | 0.3% | 0 | 0.00 | 75 | 52% | 1.30 |
| mtf_pullback_v1 | RESEARCH_ONLY | 1,008,172 | +0 | -13,319 | -6,131 | +8,172 | 1.6% | 0 | 0.00 | 22 | 45% | 1.15 |
| regime_switch_v1 | RESEARCH_ONLY | 996,525 | -3,416 | -16,171 | -15,064 | -3,475 | 2.3% | 1 | 2.08 | 85 | 31% | 0.98 |
| trend_donchian_v1 | RESEARCH_ONLY | 1,011,004 | +1,031 | -23,032 | +20,729 | +11,004 | 2.8% | 1 | 0.41 | 27 | 19% | 1.09 |
| trend_ema_adx_v1 | RESEARCH_ONLY | 956,766 | +635 | -14,276 | +4,782 | -43,234 | 4.3% | 1 | 2.87 | 69 | 29% | 0.71 |
| trend_tsmom_v1 | RESEARCH_ONLY | 1,080,323 | +1,685 | +501 | +26,458 | +80,323 | 0.2% | 2 | 1.39 | 12 | 75% | 9.20 |
| v10_carry_vix | REJECTED | 993,074 | +0 | +0 | +0 | -6,926 | 1.9% | 0 | 0.00 | 7 | 57% | 0.45 |
| v11_intraday_region | REJECTED | 984,701 | +2,184 | -7,764 | -21,799 | -15,299 | 4.2% | 5 | 1.94 | 935 | 48% | 0.94 |
| v12_carry_timed | REJECTED | 1,042,863 | +3,398 | -5,044 | +18,774 | +42,863 | 0.5% | 5 | 2.06 | 2 | 0% | 0.00 |
| v13_carry_ratemom | REJECTED | 1,030,529 | +1,710 | +1,908 | +17,360 | +30,529 | 0.0% | 3 | 1.13 | 1 | 0% | 0.00 |
| v13_ratemom | REJECTED | 1,065,184 | +3,154 | +322 | +20,175 | +65,184 | 0.2% | 6 | 2.55 | 1 | 0% | 0.00 |
| v14_term | REJECTED | 984,718 | +1,774 | -4,646 | -14,653 | -15,282 | 1.8% | 3 | 1.33 | 6 | 17% | 0.13 |
| v14_term_ratemom | REJECTED | 1,054,734 | +3,010 | +1,358 | +29,398 | +54,734 | 0.2% | 4 | 1.63 | 0 | — | — |
| v16_equity_rebal | REJECTED | 955,393 | +726 | +3,047 | -14,733 | -44,607 | 4.9% | 3 | 1.21 | 4 | 0% | 0.00 |
| v16_equity_rebal_carry | REJECTED | 992,671 | +649 | +664 | +9,089 | -7,329 | 1.4% | 4 | 1.32 | 2 | 0% | 0.00 |
| v2_d1_donchian | REJECTED | 1,024,085 | +1,063 | -3,034 | +12,794 | +24,085 | 0.4% | 4 | 0.76 | 0 | — | — |
| v2_d1_tsmom | REJECTED | 1,059,076 | +4,401 | +90 | +42,692 | +59,076 | 0.2% | 4 | 2.50 | 3 | 33% | 0.04 |
| v2_h4_ema | REJECTED | 991,763 | +0 | +0 | -2,728 | -8,237 | 1.0% | 0 | 0.00 | 10 | 20% | 0.57 |
| v2_ml_d1_logit | REJECTED | 1,000,000 | +0 | +0 | +0 | +0 | 0.0% | 0 | 0.00 | 0 | — | — |
| v2_session_breakout | REJECTED | 998,957 | +1,011 | -4,654 | +1,288 | -1,043 | 1.2% | 1 | 1.94 | 27 | 30% | 0.97 |
| v2_trend_carry | CHALLENGER | 1,020,757 | +766 | -1,627 | +10,935 | +20,757 | 0.2% | 4 | 0.61 | 1 | 0% | 0.00 |
| v2_xpair_strength | REJECTED | 1,021,947 | +922 | -1,614 | +8,693 | +21,947 | 0.3% | 3 | 0.49 | 1 | 100% | — |
| v3_carry_only | REJECTED | 1,033,274 | +2,749 | -4,812 | +27,533 | +33,274 | 0.6% | 4 | 2.82 | 2 | 0% | 0.00 |
| v3_carry_trend_7p | REJECTED | 1,011,513 | +766 | -2,899 | +8,124 | +11,513 | 0.3% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_mh | REJECTED | 1,009,167 | +761 | -1,600 | +7,767 | +9,167 | 0.2% | 4 | 0.61 | 3 | 0% | 0.00 |
| v3_carry_trend_xs | REJECTED | 1,015,242 | +766 | -2,899 | +8,124 | +15,242 | 0.3% | 4 | 0.61 | 1 | 0% | 0.00 |
| v4_carry_trend_daily | REJECTED | 1,011,845 | +767 | -2,667 | +8,366 | +11,845 | 0.3% | 4 | 0.61 | 5 | 0% | 0.00 |
| v4_carry_trend_daily_fast | REJECTED | 1,018,158 | +1,155 | -1,809 | +11,040 | +18,158 | 0.3% | 4 | 0.64 | 4 | 25% | 0.27 |
| v4_carry_trend_h4 | REJECTED | 1,012,681 | +1,256 | -1,674 | +13,286 | +12,681 | 0.3% | 4 | 0.64 | 35 | 40% | 1.02 |
| v5_carry_trend_daily_10p | REJECTED | 1,019,709 | +844 | -2,520 | +13,201 | +19,709 | 0.3% | 4 | 0.57 | 2 | 0% | 0.00 |
| v5_carry_trend_weekly_10p | REJECTED | 1,011,344 | +968 | -2,466 | +8,588 | +11,344 | 0.3% | 4 | 0.58 | 2 | 0% | 0.00 |
| v6_carry_trend_daily_mkt_7p | REJECTED | 1,016,773 | +1,296 | +104 | +12,189 | +16,773 | 0.1% | 4 | 0.71 | 4 | 0% | 0.00 |
| v6_carry_trend_mkt_7p | REJECTED | 1,020,778 | +773 | -1,603 | +9,623 | +20,778 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v6_trend_carry_mkt_5p | REJECTED | 1,020,778 | +773 | -1,603 | +9,623 | +20,778 | 0.2% | 4 | 0.61 | 3 | 33% | 0.48 |
| v7_carry_monthly | REJECTED | 1,046,459 | +2,957 | -3,499 | +23,329 | +46,459 | 0.4% | 5 | 2.02 | 2 | 0% | 0.00 |
| v7_ccv_monthly | REJECTED | 1,025,355 | +3,000 | -4,704 | +32,830 | +25,355 | 0.7% | 5 | 1.89 | 3 | 0% | 0.00 |
| v7_cm_monthly | REJECTED | 1,051,990 | +3,015 | -9,733 | +37,352 | +51,990 | 1.1% | 5 | 1.91 | 2 | 0% | 0.00 |
| v8_dollar_carry | REJECTED | 1,064,391 | +1,971 | -9,247 | +23,573 | +64,391 | 1.1% | 7 | 1.33 | 0 | — | — |
| v8_dollar_carry_trend | REJECTED | 1,064,391 | +1,971 | -9,247 | +23,573 | +64,391 | 1.1% | 7 | 1.33 | 0 | — | — |
| v9_tsmom_multi | REJECTED | 1,029,603 | +3,168 | -9,137 | +31,620 | +29,603 | 1.1% | 6 | 2.23 | 21 | 24% | 0.22 |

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
