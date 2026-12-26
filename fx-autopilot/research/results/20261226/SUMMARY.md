# FX AUTOPILOT 研究結果（2026-12-26 03:21 UTC）

**PAPER / BACKTEST のみ。利益を保証するものではありません。LIVE は本人の明示承認まで開始しません。**

## データ

Dukascopy 公開ヒストリカル（bid / ask 別 H1 足。Mid ではなく bid/ask で約定判定）

| pair | rows | first | last | spread_pips_median | spread_pips_p95 | weekday_gaps_gt_3h | crossed_quotes | abs_ret_gt_2pct |
|---|---|---|---|---|---|---|---|---|
| AUDUSD | 105885 | 2010-01-01 00:00:00+00:00 | 2026-12-25 07:00:00+00:00 | 1.0 | 2.4 | 16 | 20 | 7 |
| EURJPY | 105925 | 2010-01-01 00:00:00+00:00 | 2026-12-25 07:00:00+00:00 | 0.9 | 3.3 | 15 | 0 | 12 |
| EURUSD | 105928 | 2010-01-01 00:00:00+00:00 | 2026-12-25 07:00:00+00:00 | 0.4 | 1.4 | 15 | 0 | 1 |
| GBPUSD | 105917 | 2010-01-01 00:00:00+00:00 | 2026-12-25 07:00:00+00:00 | 1.0 | 3.2 | 16 | 0 | 5 |
| USDJPY | 105925 | 2010-01-01 00:00:00+00:00 | 2026-12-25 07:00:00+00:00 | 0.5 | 1.8 | 15 | 0 | 10 |

## データ分割（事前登録 `config/research_plan.yaml`）

- TRAIN 2010-01-01〜2018-12-31 ／ VALIDATION 2019-01-01〜2021-12-31（Stage 1 はこの 2 区間だけに切り詰めたデータで実行）
- TEST 2022-01-01〜2025-06-30 ／ FORWARD 2025-07-01〜最新（LOCK 後に 1 回だけ評価）
- Walk-Forward: 学習 4 年 → 検証 1 年を 2014〜2021 で繰り返し
- コスト（既定 retail_jp）: 実効スプレッド = max(実測, 国内業者の原則固定) + スリッページ （成行 0.2 pip / 逆指値 0.5 pip）+ スワップ（政策金利差 − 年1%）+ 1 本の執行遅延
- Risk: 1 トレード 0.5%、最大レバレッジ 5.0 倍、日次 2% / 週次 4% 損失で新規停止、DD 15% で全決済 + Kill Switch

## LOCK した仕様

| spec_id | trade_pairs | research_only | locked_at | spec_hash |
|---|---|---|---|---|
| ml_lgbm_v1 | USDJPY EURUSD EURJPY GBPUSD AUDUSD | True | 2026-09-25T12:17 | c5cce5bbf1cc |
| ml_logit_v1 | USDJPY EURUSD EURJPY GBPUSD AUDUSD | True | 2026-09-25T12:17 | 69ea55c68335 |
| mr_rsi_bb_v1 | USDJPY EURUSD EURJPY GBPUSD AUDUSD | True | 2026-09-25T12:17 | 4d6c83db42b9 |
| mr_zscore_v1 | USDJPY EURUSD EURJPY GBPUSD AUDUSD | True | 2026-09-25T12:17 | 633e1d300848 |
| mtf_pullback_v1 | USDJPY EURUSD EURJPY GBPUSD AUDUSD | True | 2026-09-25T12:17 | 14a8d8273c9e |
| regime_switch_v1 | USDJPY EURUSD EURJPY GBPUSD AUDUSD | True | 2026-09-25T12:17 | acd1486f9282 |
| trend_donchian_v1 | USDJPY EURUSD EURJPY GBPUSD AUDUSD | True | 2026-09-25T12:17 | f0784445d365 |
| trend_ema_adx_v1 | USDJPY EURUSD EURJPY GBPUSD AUDUSD | True | 2026-09-25T12:17 | 8fcf2bce96b7 |
| trend_tsmom_v1 | USDJPY EURUSD EURJPY GBPUSD AUDUSD | True | 2026-09-25T12:17 | 12e018ee5dcd |

## Stage 2: TEST / FORWARD（LOCK 後・1 回だけ）ポートフォリオ

| spec_id | period | variant | n_trades | net_return | cagr | profit_factor | sharpe | sortino | max_drawdown | win_rate | payoff_ratio | expectancy_jpy | max_consecutive_losses | recovery_factor | exposure_time | avg_leverage | turnover_annual | total_cost_jpy | cost_ratio | halted_at |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ml_lgbm_v1 | FORWARD | portfolio | 453 | -9.7% | -6.6% | 0.87 | -0.89 | -1.12 | -15.0% | 47% | 0.98 | -214 | 12 | -0.61 | 18% | 2.87 | 1039 | 85,878 | — | 2025-10-17 01:00:00+00:00 |
| ml_lgbm_v1 | FORWARD | portfolio_ibkr | 316 | -14.7% | -10.2% | 0.72 | -1.95 | -2.17 | -15.1% | 47% | 0.81 | -466 | 12 | -0.97 | 12% | 2.85 | 690 | 227,724 | 2.69 | 2025-09-08 18:00:00+00:00 |
| ml_lgbm_v1 | FORWARD | portfolio_stress_2x | 419 | -13.5% | -9.3% | 0.81 | -1.38 | -1.72 | -15.0% | 45% | 0.99 | -322 | 12 | -0.88 | 17% | 2.86 | 974 | 162,311 | 4.41 | 2025-10-08 05:00:00+00:00 |
| ml_lgbm_v1 | TEST | portfolio | 1165 | -12.5% | -3.8% | 0.94 | -0.49 | -0.64 | -15.1% | 48% | 1.00 | -107 | 8 | -0.81 | 17% | 2.45 | 903 | 182,009 | 2.31 | 2022-09-06 13:00:00+00:00 |
| ml_lgbm_v1 | TEST | portfolio_ibkr | 253 | -14.3% | -4.3% | 0.70 | -1.21 | -1.36 | -15.0% | 46% | 0.82 | -565 | 6 | -0.94 | 4% | 2.73 | 244 | 150,823 | 9.97 | 2022-03-04 15:00:00+00:00 |
| ml_lgbm_v1 | TEST | portfolio_stress_2x | 572 | -12.9% | -3.9% | 0.88 | -0.73 | -0.93 | -15.1% | 47% | 1.00 | -225 | 8 | -0.83 | 9% | 2.62 | 493 | 182,054 | 2.52 | 2022-05-06 17:00:00+00:00 |
| ml_logit_v1 | FORWARD | portfolio | 116 | -2.9% | -1.9% | 0.86 | -0.48 | -0.58 | -8.0% | 49% | 0.89 | -248 | 7 | -0.36 | 8% | 2.08 | 292 | 16,946 | — | — |
| ml_logit_v1 | FORWARD | portfolio_ibkr | 113 | -9.6% | -6.6% | 0.58 | -1.80 | -1.99 | -10.9% | 42% | 0.78 | -849 | 7 | -0.87 | 8% | 2.07 | 283 | 83,346 | — | — |
| ml_logit_v1 | FORWARD | portfolio_stress_2x | 115 | -5.0% | -3.4% | 0.77 | -0.83 | -0.97 | -9.2% | 46% | 0.90 | -435 | 7 | -0.54 | 8% | 2.10 | 291 | 35,603 | — | — |
| ml_logit_v1 | TEST | portfolio | 514 | +1.5% | +0.4% | 1.02 | 0.11 | 0.15 | -12.7% | 53% | 0.90 | 29 | 9 | 0.10 | 14% | 1.19 | 311 | 69,926 | 0.86 | — |
| ml_logit_v1 | TEST | portfolio_ibkr | 323 | -11.7% | -3.5% | 0.81 | -0.84 | -1.01 | -15.1% | 51% | 0.77 | -362 | 7 | -0.75 | 9% | 1.18 | 201 | 214,242 | 2.20 | 2024-08-02 13:00:00+00:00 |
| ml_logit_v1 | TEST | portfolio_stress_2x | 476 | -8.2% | -2.4% | 0.91 | -0.48 | -0.60 | -15.1% | 51% | 0.89 | -173 | 10 | -0.51 | 13% | 1.21 | 292 | 130,661 | 2.63 | 2025-04-06 22:00:00+00:00 |
| mr_rsi_bb_v1 | FORWARD | portfolio | 331 | -10.8% | -7.4% | 0.84 | -1.07 | -1.44 | -13.1% | 49% | 0.89 | -326 | 12 | -0.81 | 26% | 2.24 | 838 | 68,681 | — | — |
| mr_rsi_bb_v1 | FORWARD | portfolio_ibkr | 135 | -14.3% | -9.9% | 0.56 | -2.23 | -2.55 | -15.1% | 41% | 0.79 | -1,060 | 8 | -0.94 | 11% | 2.16 | 340 | 99,720 | — | 2026-02-17 12:00:00+00:00 |
| mr_rsi_bb_v1 | FORWARD | portfolio_stress_2x | 270 | -14.0% | -9.6% | 0.75 | -1.66 | -2.14 | -15.2% | 47% | 0.84 | -517 | 7 | -0.90 | 20% | 2.20 | 691 | 115,794 | — | 2026-09-16 20:00:00+00:00 |
| mr_rsi_bb_v1 | TEST | portfolio | 387 | -13.9% | -4.2% | 0.84 | -0.75 | -1.00 | -15.4% | 44% | 1.05 | -360 | 9 | -0.89 | 12% | 1.52 | 294 | 63,803 | — | 2023-06-27 14:00:00+00:00 |
| mr_rsi_bb_v1 | TEST | portfolio_ibkr | 116 | -14.2% | -4.3% | 0.55 | -1.41 | -1.67 | -15.4% | 41% | 0.81 | -1,225 | 9 | -0.91 | 4% | 1.64 | 106 | 71,261 | — | 2022-06-10 14:00:00+00:00 |
| mr_rsi_bb_v1 | TEST | portfolio_stress_2x | 281 | -13.9% | -4.2% | 0.79 | -0.85 | -1.15 | -15.2% | 43% | 1.05 | -493 | 9 | -0.90 | 8% | 1.47 | 209 | 88,821 | — | 2023-02-07 15:00:00+00:00 |
| mr_zscore_v1 | FORWARD | portfolio | 291 | -8.8% | -6.0% | 0.88 | -0.70 | -0.90 | -15.1% | 41% | 1.30 | -303 | 15 | -0.54 | 44% | 1.98 | 540 | 47,578 | — | 2026-09-16 11:00:00+00:00 |
| mr_zscore_v1 | FORWARD | portfolio_ibkr | 165 | -11.2% | -7.7% | 0.76 | -1.13 | -1.39 | -15.2% | 41% | 1.08 | -678 | 16 | -0.71 | 24% | 1.96 | 302 | 120,468 | 5.73 | 2026-02-12 02:00:00+00:00 |
| mr_zscore_v1 | FORWARD | portfolio_stress_2x | 283 | -10.2% | -7.0% | 0.86 | -0.83 | -1.06 | -15.0% | 41% | 1.22 | -360 | 15 | -0.64 | 42% | 1.99 | 530 | 93,171 | 5.24 | 2026-09-02 13:00:00+00:00 |
| mr_zscore_v1 | TEST | portfolio | 250 | -11.3% | -3.4% | 0.83 | -0.61 | -0.81 | -15.4% | 40% | 1.27 | -454 | 12 | -0.70 | 15% | 1.44 | 144 | 29,979 | — | 2022-10-26 07:00:00+00:00 |
| mr_zscore_v1 | TEST | portfolio_ibkr | 137 | -11.6% | -3.5% | 0.71 | -0.87 | -1.07 | -15.2% | 40% | 1.05 | -846 | 9 | -0.73 | 8% | 1.53 | 89 | 79,895 | — | 2022-06-10 12:00:00+00:00 |
| mr_zscore_v1 | TEST | portfolio_stress_2x | 208 | -12.1% | -3.6% | 0.78 | -0.74 | -0.94 | -15.0% | 38% | 1.26 | -584 | 12 | -0.78 | 12% | 1.46 | 125 | 50,232 | — | 2022-09-06 14:00:00+00:00 |
| mtf_pullback_v1 | FORWARD | portfolio | 126 | -6.9% | -4.7% | 0.80 | -0.86 | -1.14 | -10.4% | 39% | 1.26 | -544 | 9 | -0.65 | 19% | 2.03 | 319 | 35,859 | — | — |
| mtf_pullback_v1 | FORWARD | portfolio_ibkr | 102 | -14.2% | -9.8% | 0.57 | -2.02 | -2.45 | -15.1% | 37% | 0.95 | -1,393 | 9 | -0.93 | 17% | 2.03 | 264 | 89,116 | — | 2026-09-14 08:00:00+00:00 |
| mtf_pullback_v1 | FORWARD | portfolio_stress_2x | 102 | -13.7% | -9.4% | 0.57 | -2.05 | -2.50 | -15.0% | 31% | 1.24 | -1,341 | 9 | -0.90 | 14% | 1.99 | 263 | 60,128 | — | 2026-09-10 16:00:00+00:00 |
| mtf_pullback_v1 | TEST | portfolio | 134 | -10.7% | -3.2% | 0.74 | -0.92 | -1.23 | -15.0% | 34% | 1.42 | -801 | 19 | -0.68 | 8% | 1.43 | 100 | 26,354 | — | 2023-05-29 11:00:00+00:00 |
| mtf_pullback_v1 | TEST | portfolio_ibkr | 121 | -13.4% | -4.0% | 0.66 | -1.23 | -1.56 | -15.0% | 36% | 1.16 | -1,108 | 12 | -0.88 | 7% | 1.40 | 89 | 83,843 | — | 2023-04-28 01:00:00+00:00 |
| mtf_pullback_v1 | TEST | portfolio_stress_2x | 135 | -12.4% | -3.7% | 0.71 | -1.09 | -1.43 | -15.0% | 34% | 1.37 | -917 | 16 | -0.80 | 7% | 1.43 | 101 | 53,399 | — | 2023-05-29 13:00:00+00:00 |
| regime_switch_v1 | FORWARD | portfolio | 195 | -13.8% | -9.5% | 0.72 | -1.16 | -1.56 | -15.1% | 30% | 1.70 | -707 | 17 | -0.90 | 32% | 2.23 | 427 | 34,702 | — | 2026-02-23 09:00:00+00:00 |
| regime_switch_v1 | FORWARD | portfolio_ibkr | 80 | -14.9% | -10.3% | 0.42 | -1.88 | -2.17 | -15.3% | 22% | 1.46 | -1,864 | 17 | -0.97 | 14% | 2.20 | 182 | 59,424 | — | 2025-09-30 04:00:00+00:00 |
| regime_switch_v1 | FORWARD | portfolio_stress_2x | 152 | -14.8% | -10.2% | 0.63 | -1.51 | -1.89 | -15.1% | 30% | 1.50 | -971 | 12 | -0.97 | 26% | 2.25 | 341 | 62,224 | — | 2025-12-29 08:00:00+00:00 |
| regime_switch_v1 | TEST | portfolio | 410 | -6.5% | -1.9% | 0.94 | -0.19 | -0.27 | -15.1% | 36% | 1.68 | -159 | 10 | -0.39 | 23% | 1.66 | 284 | 68,278 | 4.68 | 2023-03-29 12:00:00+00:00 |
| regime_switch_v1 | TEST | portfolio_ibkr | 261 | -10.5% | -3.1% | 0.85 | -0.40 | -0.57 | -15.4% | 36% | 1.52 | -404 | 10 | -0.65 | 15% | 1.66 | 191 | 170,201 | 2.29 | 2022-11-10 14:00:00+00:00 |
| regime_switch_v1 | TEST | portfolio_stress_2x | 382 | -8.5% | -2.5% | 0.92 | -0.27 | -0.38 | -15.0% | 36% | 1.64 | -221 | 10 | -0.52 | 21% | 1.65 | 265 | 125,316 | 1.98 | 2023-03-01 07:00:00+00:00 |
| trend_donchian_v1 | FORWARD | portfolio | 52 | -13.6% | -9.4% | 0.16 | -1.55 | -1.87 | -15.0% | 17% | 0.76 | -2,616 | 14 | -0.89 | 19% | 1.82 | 70 | 6,821 | — | 2025-10-28 00:00:00+00:00 |
| trend_donchian_v1 | FORWARD | portfolio_ibkr | 41 | -14.0% | -9.7% | 0.07 | -1.72 | -2.02 | -15.1% | 10% | 0.60 | -3,410 | 26 | -0.91 | 15% | 1.87 | 57 | 28,341 | — | 2025-09-30 07:00:00+00:00 |
| trend_donchian_v1 | FORWARD | portfolio_stress_2x | 48 | -13.7% | -9.4% | 0.13 | -1.54 | -1.86 | -15.0% | 12% | 0.88 | -2,849 | 26 | -0.90 | 18% | 1.87 | 64 | 12,404 | — | 2025-10-19 22:00:00+00:00 |
| trend_donchian_v1 | TEST | portfolio | 112 | +16.8% | +4.5% | 1.48 | 0.56 | 0.83 | -15.1% | 34% | 2.89 | 1,496 | 15 | 0.81 | 30% | 1.66 | 44 | 12,359 | 0.06 | 2023-02-02 10:00:00+00:00 |
| trend_donchian_v1 | TEST | portfolio_ibkr | 103 | +12.8% | +3.5% | 1.38 | 0.46 | 0.67 | -15.1% | 33% | 2.81 | 1,247 | 9 | 0.64 | 28% | 1.68 | 41 | 63,232 | 0.30 | 2023-01-06 15:00:00+00:00 |
| trend_donchian_v1 | TEST | portfolio_stress_2x | 106 | +13.5% | +3.7% | 1.41 | 0.48 | 0.70 | -15.0% | 33% | 2.86 | 1,270 | 9 | 0.67 | 28% | 1.68 | 42 | 28,079 | 0.15 | 2023-01-06 15:00:00+00:00 |
| trend_ema_adx_v1 | FORWARD | portfolio | 303 | -3.5% | -2.3% | 0.95 | -0.16 | -0.27 | -15.0% | 30% | 2.18 | -114 | 10 | -0.20 | 57% | 2.50 | 616 | 64,506 | 1.58 | 2026-07-14 07:00:00+00:00 |
| trend_ema_adx_v1 | FORWARD | portfolio_ibkr | 244 | -13.3% | -9.2% | 0.79 | -0.86 | -1.33 | -15.9% | 31% | 1.77 | -545 | 11 | -0.81 | 47% | 2.48 | 487 | 187,664 | 2.59 | 2026-05-10 21:00:00+00:00 |
| trend_ema_adx_v1 | FORWARD | portfolio_stress_2x | 275 | -10.7% | -7.3% | 0.83 | -0.69 | -1.11 | -15.1% | 29% | 2.06 | -387 | 10 | -0.67 | 50% | 2.43 | 551 | 132,833 | 2.50 | 2026-06-05 12:00:00+00:00 |
| trend_ema_adx_v1 | TEST | portfolio | 279 | -5.9% | -1.7% | 0.91 | -0.21 | -0.33 | -15.2% | 29% | 2.20 | -210 | 18 | -0.35 | 22% | 1.66 | 170 | 42,417 | — | 2022-12-19 16:00:00+00:00 |
| trend_ema_adx_v1 | TEST | portfolio_ibkr | 203 | -12.1% | -3.6% | 0.78 | -0.57 | -0.84 | -15.4% | 26% | 2.27 | -595 | 16 | -0.76 | 16% | 1.76 | 136 | 129,475 | 6.15 | 2022-09-20 11:00:00+00:00 |
| trend_ema_adx_v1 | TEST | portfolio_stress_2x | 240 | -7.8% | -2.3% | 0.87 | -0.32 | -0.47 | -15.0% | 28% | 2.20 | -327 | 21 | -0.48 | 18% | 1.67 | 153 | 74,666 | 5.19 | 2022-11-01 21:00:00+00:00 |
| trend_tsmom_v1 | FORWARD | portfolio | 97 | -3.2% | -2.2% | 0.86 | -0.34 | -0.47 | -10.4% | 37% | 1.46 | -330 | 11 | -0.30 | 79% | 1.29 | 83 | 6,466 | — | — |
| trend_tsmom_v1 | FORWARD | portfolio_ibkr | 81 | -14.3% | -9.9% | 0.41 | -1.90 | -2.33 | -15.2% | 31% | 0.93 | -1,769 | 8 | -0.94 | 62% | 1.28 | 71 | 54,138 | — | 2026-09-17 23:00:00+00:00 |
| trend_tsmom_v1 | FORWARD | portfolio_stress_2x | 97 | -5.1% | -3.5% | 0.78 | -0.56 | -0.77 | -11.7% | 36% | 1.38 | -530 | 11 | -0.43 | 79% | 1.28 | 83 | 12,556 | — | — |
| trend_tsmom_v1 | TEST | portfolio | 255 | +10.3% | +2.9% | 1.15 | 0.51 | 0.77 | -7.0% | 38% | 1.91 | 405 | 16 | 1.29 | 83% | 0.96 | 73 | 14,987 | 0.12 | — |
| trend_tsmom_v1 | TEST | portfolio_ibkr | 254 | -3.9% | -1.1% | 0.94 | -0.12 | -0.17 | -8.3% | 36% | 1.69 | -154 | 16 | -0.45 | 83% | 0.96 | 73 | 154,856 | 1.14 | — |
| trend_tsmom_v1 | TEST | portfolio_stress_2x | 255 | +5.9% | +1.6% | 1.09 | 0.32 | 0.48 | -7.2% | 37% | 1.86 | 230 | 16 | 0.73 | 83% | 0.96 | 73 | 32,353 | 0.26 | — |

## Stage 2: 通貨ペア別（retail_jp コスト）

| spec_id | variant | period | n_trades | net_return | profit_factor | sharpe | max_drawdown | cost_ratio |
|---|---|---|---|---|---|---|---|---|
| ml_lgbm_v1 | AUDUSD | FORWARD | 348 | -11.7% | 0.83 | -1.23 | -15.1% | 5.25 |
| ml_lgbm_v1 | AUDUSD | TEST | 185 | -13.4% | 0.67 | -1.56 | -15.0% | — |
| ml_lgbm_v1 | EURJPY | FORWARD | 313 | -13.5% | 0.77 | -1.62 | -15.0% | — |
| ml_lgbm_v1 | EURJPY | TEST | 439 | -8.8% | 0.90 | -0.50 | -15.1% | — |
| ml_lgbm_v1 | EURUSD | FORWARD | 725 | -9.6% | 0.93 | -0.66 | -15.0% | 2.46 |
| ml_lgbm_v1 | EURUSD | TEST | 1110 | +2.3% | 1.01 | 0.15 | -15.1% | 0.73 |
| ml_lgbm_v1 | GBPUSD | FORWARD | 237 | -0.9% | 0.98 | -0.09 | -8.9% | 1.08 |
| ml_lgbm_v1 | GBPUSD | TEST | 529 | -14.5% | 0.85 | -0.86 | -15.0% | — |
| ml_lgbm_v1 | USDJPY | FORWARD | 350 | -2.4% | 0.96 | -0.16 | -10.4% | 3.71 |
| ml_lgbm_v1 | USDJPY | TEST | 892 | +0.4% | 1.00 | 0.05 | -12.4% | 0.93 |
| ml_logit_v1 | AUDUSD | FORWARD | 12 | -2.6% | 0.35 | -1.24 | -3.3% | — |
| ml_logit_v1 | AUDUSD | TEST | 24 | -1.1% | 0.77 | -0.30 | -3.2% | — |
| ml_logit_v1 | EURJPY | FORWARD | 30 | +1.1% | 1.30 | 0.53 | -1.2% | 0.29 |
| ml_logit_v1 | EURJPY | TEST | 275 | +10.7% | 1.23 | 0.92 | -7.5% | 0.27 |
| ml_logit_v1 | EURUSD | FORWARD | 24 | -0.7% | 0.86 | -0.29 | -2.9% | — |
| ml_logit_v1 | EURUSD | TEST | 77 | -3.3% | 0.79 | -0.50 | -6.2% | — |
| ml_logit_v1 | GBPUSD | FORWARD | 12 | +0.0% | 1.01 | 0.01 | -1.2% | 0.89 |
| ml_logit_v1 | GBPUSD | TEST | 31 | -2.4% | 0.63 | -0.65 | -4.4% | — |
| ml_logit_v1 | USDJPY | FORWARD | 43 | -1.6% | 0.81 | -0.53 | -3.3% | — |
| ml_logit_v1 | USDJPY | TEST | 114 | -0.4% | 0.98 | -0.05 | -4.8% | 2.31 |
| mr_rsi_bb_v1 | AUDUSD | FORWARD | 75 | +3.9% | 1.28 | 0.80 | -2.6% | 0.39 |
| mr_rsi_bb_v1 | AUDUSD | TEST | 224 | +10.2% | 1.21 | 0.73 | -5.2% | 0.41 |
| mr_rsi_bb_v1 | EURJPY | FORWARD | 62 | +1.0% | 1.07 | 0.10 | -2.7% | 0.58 |
| mr_rsi_bb_v1 | EURJPY | TEST | 157 | -14.5% | 0.65 | -1.30 | -15.1% | — |
| mr_rsi_bb_v1 | EURUSD | FORWARD | 84 | +4.1% | 1.21 | 0.70 | -3.8% | 0.29 |
| mr_rsi_bb_v1 | EURUSD | TEST | 210 | -2.6% | 0.95 | -0.18 | -7.2% | 2.35 |
| mr_rsi_bb_v1 | GBPUSD | FORWARD | 66 | -4.6% | 0.72 | -0.95 | -7.1% | — |
| mr_rsi_bb_v1 | GBPUSD | TEST | 172 | +3.4% | 1.09 | 0.25 | -4.0% | 0.50 |
| mr_rsi_bb_v1 | USDJPY | FORWARD | 66 | -8.9% | 0.50 | -1.79 | -9.2% | — |
| mr_rsi_bb_v1 | USDJPY | TEST | 97 | -15.1% | 0.49 | -1.63 | -15.1% | — |
| mr_zscore_v1 | AUDUSD | FORWARD | 84 | -8.5% | 0.66 | -1.50 | -9.7% | — |
| mr_zscore_v1 | AUDUSD | TEST | 207 | +6.6% | 1.12 | 0.46 | -5.5% | 0.40 |
| mr_zscore_v1 | EURJPY | FORWARD | 80 | +3.2% | 1.16 | 0.53 | -4.7% | 0.24 |
| mr_zscore_v1 | EURJPY | TEST | 202 | +8.9% | 1.17 | 0.56 | -7.3% | 0.21 |
| mr_zscore_v1 | EURUSD | FORWARD | 81 | -2.2% | 0.90 | -0.34 | -7.9% | — |
| mr_zscore_v1 | EURUSD | TEST | 209 | +13.1% | 1.24 | 0.76 | -6.7% | 0.15 |
| mr_zscore_v1 | GBPUSD | FORWARD | 91 | -3.9% | 0.85 | -0.56 | -7.5% | — |
| mr_zscore_v1 | GBPUSD | TEST | 206 | -0.6% | 0.99 | -0.02 | -5.5% | 0.97 |
| mr_zscore_v1 | USDJPY | FORWARD | 73 | +1.2% | 1.06 | 0.19 | -3.7% | 0.29 |
| mr_zscore_v1 | USDJPY | TEST | 208 | +0.0% | 1.00 | 0.02 | -9.6% | 0.58 |
| mtf_pullback_v1 | AUDUSD | FORWARD | 40 | -9.2% | 0.39 | -2.07 | -10.0% | — |
| mtf_pullback_v1 | AUDUSD | TEST | 111 | -9.2% | 0.73 | -0.77 | -13.7% | — |
| mtf_pullback_v1 | EURJPY | FORWARD | 37 | +0.3% | 1.03 | 0.08 | -2.8% | 0.83 |
| mtf_pullback_v1 | EURJPY | TEST | 102 | +3.8% | 1.13 | 0.36 | -6.0% | 0.40 |
| mtf_pullback_v1 | EURUSD | FORWARD | 19 | -1.0% | 0.84 | -0.29 | -3.0% | — |
| mtf_pullback_v1 | EURUSD | TEST | 40 | -7.0% | 0.50 | -1.13 | -8.7% | — |
| mtf_pullback_v1 | GBPUSD | FORWARD | 14 | +0.8% | 1.28 | 0.39 | -1.7% | 0.29 |
| mtf_pullback_v1 | GBPUSD | TEST | 44 | -4.1% | 0.67 | -0.68 | -5.8% | — |
| mtf_pullback_v1 | USDJPY | FORWARD | 17 | +2.3% | 1.59 | 0.67 | -2.6% | 0.06 |
| mtf_pullback_v1 | USDJPY | TEST | 42 | +3.6% | 1.34 | 0.49 | -3.8% | 0.14 |
| regime_switch_v1 | AUDUSD | FORWARD | 98 | +6.1% | 1.26 | 0.78 | -8.1% | 0.35 |
| regime_switch_v1 | AUDUSD | TEST | 256 | -8.5% | 0.88 | -0.46 | -14.9% | — |
| regime_switch_v1 | EURJPY | FORWARD | 120 | -7.7% | 0.78 | -0.82 | -12.0% | — |
| regime_switch_v1 | EURJPY | TEST | 273 | -10.8% | 0.85 | -0.54 | -12.5% | — |
| regime_switch_v1 | EURUSD | FORWARD | 117 | -3.5% | 0.89 | -0.38 | -6.1% | — |
| regime_switch_v1 | EURUSD | TEST | 258 | +3.7% | 1.05 | 0.21 | -9.4% | 0.44 |
| regime_switch_v1 | GBPUSD | FORWARD | 94 | -3.9% | 0.86 | -0.39 | -10.1% | — |
| regime_switch_v1 | GBPUSD | TEST | 212 | -5.1% | 0.91 | -0.29 | -7.1% | 7.65 |
| regime_switch_v1 | USDJPY | FORWARD | 89 | -13.6% | 0.48 | -1.90 | -15.3% | — |
| regime_switch_v1 | USDJPY | TEST | 273 | -3.6% | 0.96 | -0.12 | -13.0% | 272.55 |
| trend_donchian_v1 | AUDUSD | FORWARD | 55 | -8.5% | 0.59 | -0.96 | -13.6% | — |
| trend_donchian_v1 | AUDUSD | TEST | 75 | -14.6% | 0.43 | -0.96 | -15.1% | — |
| trend_donchian_v1 | EURJPY | FORWARD | 63 | -5.0% | 0.67 | -0.69 | -8.1% | — |
| trend_donchian_v1 | EURJPY | TEST | 137 | +0.3% | 1.01 | 0.04 | -10.0% | 0.64 |
| trend_donchian_v1 | EURUSD | FORWARD | 44 | -3.9% | 0.75 | -0.41 | -11.3% | — |
| trend_donchian_v1 | EURUSD | TEST | 80 | -10.4% | 0.63 | -0.57 | -15.0% | — |
| trend_donchian_v1 | GBPUSD | FORWARD | 34 | -1.8% | 0.77 | -0.29 | -5.5% | — |
| trend_donchian_v1 | GBPUSD | TEST | 80 | -1.0% | 0.95 | -0.06 | -8.9% | 0.77 |
| trend_donchian_v1 | USDJPY | FORWARD | 37 | -1.3% | 0.89 | -0.13 | -6.3% | — |
| trend_donchian_v1 | USDJPY | TEST | 101 | +13.4% | 1.34 | 0.48 | -11.9% | 0.10 |
| trend_ema_adx_v1 | AUDUSD | FORWARD | 88 | +7.8% | 1.38 | 0.84 | -4.2% | 0.27 |
| trend_ema_adx_v1 | AUDUSD | TEST | 146 | -10.1% | 0.72 | -0.70 | -15.0% | — |
| trend_ema_adx_v1 | EURJPY | FORWARD | 117 | -3.0% | 0.89 | -0.26 | -11.0% | 7.47 |
| trend_ema_adx_v1 | EURJPY | TEST | 245 | -14.9% | 0.73 | -0.83 | -15.0% | — |
| trend_ema_adx_v1 | EURUSD | FORWARD | 80 | -2.6% | 0.87 | -0.30 | -9.8% | — |
| trend_ema_adx_v1 | EURUSD | TEST | 184 | -7.7% | 0.83 | -0.43 | -10.2% | — |
| trend_ema_adx_v1 | GBPUSD | FORWARD | 64 | +2.3% | 1.15 | 0.33 | -5.4% | 0.35 |
| trend_ema_adx_v1 | GBPUSD | TEST | 153 | -5.6% | 0.84 | -0.34 | -10.9% | — |
| trend_ema_adx_v1 | USDJPY | FORWARD | 115 | -1.1% | 0.96 | -0.08 | -6.8% | 2.22 |
| trend_ema_adx_v1 | USDJPY | TEST | 245 | +17.9% | 1.29 | 0.77 | -8.1% | 0.16 |
| trend_tsmom_v1 | AUDUSD | FORWARD | 12 | +1.3% | 1.58 | 0.50 | -1.8% | 0.14 |
| trend_tsmom_v1 | AUDUSD | TEST | 47 | +1.8% | 1.17 | 0.24 | -3.4% | 0.18 |
| trend_tsmom_v1 | EURJPY | FORWARD | 26 | -3.6% | 0.44 | -1.06 | -4.9% | — |
| trend_tsmom_v1 | EURJPY | TEST | 59 | -2.9% | 0.82 | -0.29 | -4.7% | — |
| trend_tsmom_v1 | EURUSD | FORWARD | 29 | +1.8% | 1.25 | 0.46 | -2.6% | 0.07 |
| trend_tsmom_v1 | EURUSD | TEST | 71 | +4.8% | 1.26 | 0.45 | -4.8% | 0.06 |
| trend_tsmom_v1 | GBPUSD | FORWARD | 18 | +2.4% | 1.83 | 0.67 | -1.5% | 0.07 |
| trend_tsmom_v1 | GBPUSD | TEST | 46 | +0.2% | 1.02 | 0.09 | -5.0% | 0.31 |
| trend_tsmom_v1 | USDJPY | FORWARD | 29 | -4.2% | 0.48 | -1.15 | -5.2% | — |
| trend_tsmom_v1 | USDJPY | TEST | 74 | +5.6% | 1.27 | 0.50 | -4.4% | 0.06 |

## レバレッジ比較（同一シグナル・TEST 開始〜最新）

| spec_id | leverage_profile | risk_per_trade | max_leverage | n_trades | net_return | cagr | sharpe | max_drawdown | avg_leverage | halted_at |
|---|---|---|---|---|---|---|---|---|---|---|
| ml_lgbm_v1 | none | 0.005 | 1.005516 | 2755 | -15.3% | -3.3% | -0.56 | -15.4% | 0.89 | 2024-08-02 12:00:00+00:00 |
| ml_lgbm_v1 | low | 0.005 | 3.009476 | 755 | -13.6% | -2.9% | -0.54 | -15.2% | 2.21 | 2022-06-13 12:00:00+00:00 |
| ml_lgbm_v1 | medium | 0.01 | 9.978764 | 471 | -13.2% | -2.8% | -0.43 | -15.0% | 4.11 | 2022-05-05 13:00:00+00:00 |
| ml_logit_v1 | none | 0.005 | 0.999535 | 577 | +6.0% | +1.2% | 0.38 | -8.9% | 0.83 | — |
| ml_logit_v1 | low | 0.005 | 3.009394 | 553 | -3.8% | -0.8% | -0.15 | -15.2% | 1.23 | 2026-01-27 16:00:00+00:00 |
| ml_logit_v1 | medium | 0.01 | 5.178212 | 281 | +0.9% | +0.2% | 0.06 | -15.2% | 2.15 | 2024-07-31 06:00:00+00:00 |
| mr_rsi_bb_v1 | none | 0.005 | 1.003965 | 763 | -14.6% | -3.1% | -0.82 | -15.0% | 0.89 | 2025-10-23 06:00:00+00:00 |
| mr_rsi_bb_v1 | low | 0.005 | 2.996777 | 381 | -13.8% | -2.9% | -0.63 | -15.1% | 1.48 | 2023-06-27 12:00:00+00:00 |
| mr_rsi_bb_v1 | medium | 0.01 | 6.755715 | 76 | -13.4% | -2.9% | -0.87 | -15.2% | 2.75 | 2022-04-25 14:00:00+00:00 |
| mr_zscore_v1 | none | 0.005 | 1.005718 | 934 | -0.9% | -0.2% | -0.00 | -12.6% | 0.85 | — |
| mr_zscore_v1 | low | 0.005 | 2.987962 | 244 | -11.3% | -2.4% | -0.52 | -15.2% | 1.41 | 2022-10-21 10:00:00+00:00 |
| mr_zscore_v1 | medium | 0.01 | 8.107955 | 93 | -6.6% | -1.4% | -0.30 | -15.2% | 2.62 | 2022-04-27 14:00:00+00:00 |
| mtf_pullback_v1 | none | 0.005 | 1.007518 | 394 | -6.6% | -1.4% | -0.39 | -12.4% | 0.91 | — |
| mtf_pullback_v1 | low | 0.005 | 2.998631 | 128 | -10.8% | -2.3% | -0.81 | -15.1% | 1.40 | 2023-05-16 14:00:00+00:00 |
| mtf_pullback_v1 | medium | 0.01 | 6.60056 | 110 | -5.1% | -1.1% | -0.16 | -15.3% | 2.57 | 2023-04-10 12:00:00+00:00 |
| regime_switch_v1 | none | 0.005 | 1.007785 | 705 | -8.3% | -1.7% | -0.30 | -15.1% | 0.87 | 2025-05-05 05:00:00+00:00 |
| regime_switch_v1 | low | 0.005 | 3.018153 | 416 | -6.5% | -1.3% | -0.17 | -15.1% | 1.58 | 2023-04-12 13:00:00+00:00 |
| regime_switch_v1 | medium | 0.01 | 9.325208 | 235 | -3.1% | -0.6% | -0.01 | -15.1% | 2.86 | 2022-11-21 08:00:00+00:00 |
| trend_donchian_v1 | none | 0.005 | 1.04737 | 122 | +2.4% | +0.5% | 0.14 | -15.0% | 0.81 | 2023-05-03 20:00:00+00:00 |
| trend_donchian_v1 | low | 0.005 | 3.117194 | 112 | +16.8% | +3.2% | 0.47 | -15.1% | 1.64 | 2023-02-02 10:00:00+00:00 |
| trend_donchian_v1 | medium | 0.01 | 6.742134 | 93 | +20.9% | +3.9% | 0.41 | -15.4% | 2.56 | 2022-12-15 17:00:00+00:00 |
| trend_ema_adx_v1 | none | 0.005 | 1.034141 | 329 | -8.1% | -1.7% | -0.40 | -15.1% | 0.82 | 2023-09-22 08:00:00+00:00 |
| trend_ema_adx_v1 | low | 0.005 | 3.024721 | 277 | -5.3% | -1.1% | -0.16 | -15.1% | 1.57 | 2022-12-19 11:00:00+00:00 |
| trend_ema_adx_v1 | medium | 0.01 | 8.111146 | 183 | -6.2% | -1.3% | -0.12 | -15.1% | 2.89 | 2022-09-19 01:00:00+00:00 |
| trend_tsmom_v1 | none | 0.005 | 1.011968 | 308 | -0.8% | -0.2% | -0.02 | -10.2% | 0.69 | — |
| trend_tsmom_v1 | low | 0.005 | 2.971962 | 351 | +6.2% | +1.2% | 0.24 | -13.5% | 1.06 | — |
| trend_tsmom_v1 | medium | 0.01 | 5.424095 | 260 | +12.6% | +2.4% | 0.30 | -15.0% | 1.94 | 2025-08-07 04:00:00+00:00 |

## 年別（全期間・研究用設定）

| year | ml_lgbm_v1 | ml_logit_v1 | mr_rsi_bb_v1 | mr_zscore_v1 | mtf_pullback_v1 | regime_switch_v1 | trend_donchian_v1 | trend_ema_adx_v1 | trend_tsmom_v1 |
|---|---|---|---|---|---|---|---|---|---|
| 2010.0 | +0.0% | +0.0% | -2.4% | -9.7% | +2.8% | -2.2% | +5.1% | +13.3% | +11.8% |
| 2011.0 | +0.0% | +0.0% | +0.9% | -4.9% | +0.8% | -22.1% | -9.4% | -22.8% | -3.7% |
| 2012.0 | +0.0% | +0.0% | -17.1% | -21.9% | -1.7% | +1.1% | +8.2% | -2.7% | +11.7% |
| 2013.0 | +0.0% | +0.0% | -13.0% | -6.9% | -2.5% | -4.0% | +0.3% | +2.9% | -1.3% |
| 2014.0 | -1.3% | +11.0% | -5.2% | +10.5% | +4.6% | -6.8% | +10.7% | +8.5% | -1.9% |
| 2015.0 | -26.3% | -8.3% | -0.5% | -9.3% | -1.7% | +7.5% | +9.9% | +2.6% | +5.0% |
| 2016.0 | +17.4% | -3.8% | -10.3% | -16.9% | -7.3% | +1.6% | -5.6% | -6.8% | +3.5% |
| 2017.0 | -17.9% | +0.2% | +0.7% | -4.3% | +3.5% | -18.2% | -4.1% | +9.0% | +1.5% |
| 2018.0 | -0.8% | +2.7% | -11.9% | -11.0% | +6.8% | -11.5% | -6.5% | -0.7% | +5.3% |
| 2019.0 | -48.1% | -1.4% | -2.5% | -5.9% | -4.7% | -20.0% | -20.3% | +2.6% | -5.4% |
| 2020.0 | -30.3% | -1.6% | -9.0% | -16.3% | -6.9% | -20.6% | -14.6% | +0.0% | -9.8% |
| 2021.0 | -30.3% | +1.0% | -7.0% | -0.7% | -14.1% | -16.9% | -9.8% | -10.9% | -1.2% |
| 2022.0 | -22.4% | +5.8% | -6.8% | -11.4% | +1.2% | +1.6% | +23.1% | -4.7% | +2.6% |
| 2023.0 | -13.4% | +5.9% | -9.4% | +18.6% | -14.5% | -6.4% | -12.4% | -8.9% | +10.5% |
| 2024.0 | -28.1% | -8.2% | -0.8% | +10.2% | +2.9% | -2.8% | -4.8% | -11.3% | +0.6% |
| 2025.0 | -11.9% | -2.2% | -10.2% | +8.7% | +1.1% | -22.5% | -21.6% | -5.2% | -2.8% |
| 2026.0 | -21.8% | -2.2% | -5.8% | -10.9% | -6.6% | -7.2% | +1.9% | -2.4% | -1.9% |

## 相場局面別（エントリー時点の状態・全期間）

| spec_id | dimension | state | trades | pnl_jpy | win_rate | profit_factor |
|---|---|---|---|---|---|---|
| ml_lgbm_v1 | regime4h | HIGH_VOL | 1410 | -171,254 | 49% | 0.87 |
| ml_lgbm_v1 | regime4h | NEUTRAL | 3563 | -287,159 | 48% | 0.90 |
| ml_lgbm_v1 | regime4h | RANGE | 5801 | -178,254 | 48% | 0.96 |
| ml_lgbm_v1 | regime4h | TREND | 7769 | -305,172 | 49% | 0.95 |
| ml_lgbm_v1 | month_dir | DOWN | 4123 | -406,479 | 47% | 0.89 |
| ml_lgbm_v1 | month_dir | FLAT | 10522 | -373,847 | 49% | 0.96 |
| ml_lgbm_v1 | month_dir | UP | 3898 | -161,514 | 49% | 0.95 |
| ml_lgbm_v1 | month_vol | HIGH_VOL | 6293 | -113,704 | 50% | 0.98 |
| ml_lgbm_v1 | month_vol | LOW_VOL | 12250 | -828,136 | 48% | 0.92 |
| ml_logit_v1 | regime4h | HIGH_VOL | 507 | +69,395 | 54% | 1.08 |
| ml_logit_v1 | regime4h | NEUTRAL | 224 | -45,392 | 48% | 0.90 |
| ml_logit_v1 | regime4h | RANGE | 240 | +54,131 | 52% | 1.13 |
| ml_logit_v1 | regime4h | TREND | 893 | -107,155 | 50% | 0.94 |
| ml_logit_v1 | month_dir | DOWN | 545 | -173,644 | 48% | 0.84 |
| ml_logit_v1 | month_dir | FLAT | 799 | +109,178 | 53% | 1.08 |
| ml_logit_v1 | month_dir | UP | 520 | +35,445 | 51% | 1.04 |
| ml_logit_v1 | month_vol | HIGH_VOL | 1097 | -24,117 | 52% | 0.99 |
| ml_logit_v1 | month_vol | LOW_VOL | 767 | -4,904 | 49% | 1.00 |
| mr_rsi_bb_v1 | regime4h | HIGH_VOL | 195 | -34,582 | 51% | 0.85 |
| mr_rsi_bb_v1 | regime4h | NEUTRAL | 811 | -58,912 | 48% | 0.94 |
| mr_rsi_bb_v1 | regime4h | RANGE | 1742 | -264,610 | 47% | 0.88 |
| mr_rsi_bb_v1 | regime4h | TREND | 1338 | -321,135 | 47% | 0.82 |
| mr_rsi_bb_v1 | regime4h | UNKNOWN | 2 | -9,873 | 0% | 0.00 |
| mr_rsi_bb_v1 | month_dir | DOWN | 880 | -326,987 | 46% | 0.73 |
| mr_rsi_bb_v1 | month_dir | FLAT | 2237 | -127,066 | 49% | 0.95 |
| mr_rsi_bb_v1 | month_dir | UP | 971 | -235,059 | 45% | 0.83 |
| mr_rsi_bb_v1 | month_vol | HIGH_VOL | 1284 | -296,890 | 46% | 0.82 |
| mr_rsi_bb_v1 | month_vol | LOW_VOL | 2804 | -392,222 | 48% | 0.89 |
| mr_zscore_v1 | regime4h | HIGH_VOL | 419 | -12,765 | 44% | 0.97 |
| mr_zscore_v1 | regime4h | NEUTRAL | 903 | -203,312 | 43% | 0.84 |
| mr_zscore_v1 | regime4h | RANGE | 1065 | -218,292 | 42% | 0.85 |
| mr_zscore_v1 | regime4h | TREND | 2250 | -176,576 | 42% | 0.94 |
| mr_zscore_v1 | month_dir | DOWN | 1182 | -613,053 | 36% | 0.68 |
| mr_zscore_v1 | month_dir | FLAT | 2456 | +397,576 | 48% | 1.14 |
| mr_zscore_v1 | month_dir | UP | 999 | -395,469 | 37% | 0.75 |
| mr_zscore_v1 | month_vol | HIGH_VOL | 1457 | -192,756 | 41% | 0.90 |
| mr_zscore_v1 | month_vol | LOW_VOL | 3180 | -418,191 | 43% | 0.91 |
| mtf_pullback_v1 | regime4h | HIGH_VOL | 5 | +22,682 | 80% | 5.72 |
| mtf_pullback_v1 | regime4h | NEUTRAL | 310 | -93,007 | 38% | 0.89 |
| mtf_pullback_v1 | regime4h | RANGE | 464 | -113,576 | 40% | 0.91 |
| mtf_pullback_v1 | regime4h | TREND | 848 | -145,577 | 41% | 0.93 |
| mtf_pullback_v1 | month_dir | DOWN | 319 | +119,157 | 46% | 1.15 |
| mtf_pullback_v1 | month_dir | FLAT | 917 | -568,078 | 36% | 0.78 |
| mtf_pullback_v1 | month_dir | UP | 391 | +119,443 | 45% | 1.13 |
| mtf_pullback_v1 | month_vol | HIGH_VOL | 416 | -230,800 | 37% | 0.79 |
| mtf_pullback_v1 | month_vol | LOW_VOL | 1211 | -98,677 | 41% | 0.97 |
| regime_switch_v1 | regime4h | HIGH_VOL | 34 | -13,795 | 47% | 0.43 |
| regime_switch_v1 | regime4h | NEUTRAL | 154 | -97,754 | 30% | 0.59 |
| regime_switch_v1 | regime4h | RANGE | 3449 | -586,996 | 36% | 0.88 |
| regime_switch_v1 | regime4h | TREND | 1853 | -110,652 | 33% | 0.96 |
| regime_switch_v1 | month_dir | DOWN | 1086 | -80,521 | 36% | 0.95 |
| regime_switch_v1 | month_dir | FLAT | 3159 | -705,186 | 34% | 0.83 |
| regime_switch_v1 | month_dir | UP | 1245 | -23,490 | 35% | 0.99 |
| regime_switch_v1 | month_vol | HIGH_VOL | 1572 | -89,140 | 37% | 0.96 |
| regime_switch_v1 | month_vol | LOW_VOL | 3918 | -720,058 | 34% | 0.87 |
| trend_donchian_v1 | regime4h | HIGH_VOL | 110 | +5,709 | 27% | 1.02 |
| trend_donchian_v1 | regime4h | NEUTRAL | 480 | +149,899 | 30% | 1.12 |
| trend_donchian_v1 | regime4h | RANGE | 752 | -439,697 | 26% | 0.78 |
| trend_donchian_v1 | regime4h | TREND | 665 | -178,653 | 24% | 0.91 |
| trend_donchian_v1 | month_dir | DOWN | 391 | +588,166 | 36% | 1.65 |
| trend_donchian_v1 | month_dir | FLAT | 1206 | -2,144,235 | 18% | 0.41 |
| trend_donchian_v1 | month_dir | UP | 410 | +1,093,327 | 40% | 2.19 |
| trend_donchian_v1 | month_vol | HIGH_VOL | 573 | +83,884 | 28% | 1.05 |
| trend_donchian_v1 | month_vol | LOW_VOL | 1434 | -546,626 | 26% | 0.86 |
| trend_ema_adx_v1 | regime4h | HIGH_VOL | 313 | -204,964 | 27% | 0.69 |
| trend_ema_adx_v1 | regime4h | NEUTRAL | 1153 | -30,577 | 32% | 0.99 |
| trend_ema_adx_v1 | regime4h | RANGE | 2474 | +33,209 | 31% | 1.01 |
| trend_ema_adx_v1 | regime4h | TREND | 905 | -156,478 | 31% | 0.92 |
| trend_ema_adx_v1 | month_dir | DOWN | 890 | +636,309 | 35% | 1.35 |
| trend_ema_adx_v1 | month_dir | FLAT | 2999 | -1,121,150 | 30% | 0.82 |
| trend_ema_adx_v1 | month_dir | UP | 956 | +126,031 | 32% | 1.06 |
| trend_ema_adx_v1 | month_vol | HIGH_VOL | 1511 | -398,048 | 30% | 0.88 |
| trend_ema_adx_v1 | month_vol | LOW_VOL | 3334 | +39,238 | 32% | 1.01 |
| trend_tsmom_v1 | regime4h | HIGH_VOL | 77 | -32,499 | 36% | 0.83 |
| trend_tsmom_v1 | regime4h | NEUTRAL | 198 | -51,844 | 37% | 0.92 |
| trend_tsmom_v1 | regime4h | RANGE | 243 | +162,349 | 39% | 1.22 |
| trend_tsmom_v1 | regime4h | TREND | 623 | +161,654 | 38% | 1.08 |
| trend_tsmom_v1 | month_dir | DOWN | 264 | +658,917 | 51% | 2.11 |
| trend_tsmom_v1 | month_dir | FLAT | 601 | -1,126,743 | 28% | 0.50 |
| trend_tsmom_v1 | month_dir | UP | 276 | +707,487 | 48% | 2.00 |
| trend_tsmom_v1 | month_vol | HIGH_VOL | 358 | +104,537 | 37% | 1.10 |
| trend_tsmom_v1 | month_vol | LOW_VOL | 783 | +135,123 | 39% | 1.06 |

## イベント期間（金融危機・急変相場）

| spec_id | event | return | max_drawdown | trades | pnl_jpy |
|---|---|---|---|---|---|
| ml_lgbm_v1 | EUR_debt_crisis_2011 | +0.0% | 0.0% | 0 | +0 |
| ml_lgbm_v1 | abenomics_2012_2013 | +0.0% | 0.0% | 0 | +0 |
| ml_lgbm_v1 | SNB_shock_2015 | -0.1% | -4.7% | 115 | -254 |
| ml_lgbm_v1 | brexit_vote_2016 | +6.9% | -4.4% | 164 | +49,802 |
| ml_lgbm_v1 | covid_crash_2020 | -2.6% | -8.4% | 389 | -7,236 |
| ml_lgbm_v1 | usd_jpy_surge_2022 | -19.7% | -24.0% | 1157 | -33,191 |
| ml_lgbm_v1 | yen_carry_unwind_2024 | -2.6% | -2.9% | 121 | -2,671 |
| ml_logit_v1 | EUR_debt_crisis_2011 | +0.0% | 0.0% | 0 | +0 |
| ml_logit_v1 | abenomics_2012_2013 | +0.0% | 0.0% | 0 | +0 |
| ml_logit_v1 | SNB_shock_2015 | -1.3% | -3.1% | 20 | -14,096 |
| ml_logit_v1 | brexit_vote_2016 | -1.0% | -3.8% | 69 | -12,518 |
| ml_logit_v1 | covid_crash_2020 | +2.4% | -4.1% | 97 | +23,380 |
| ml_logit_v1 | usd_jpy_surge_2022 | +6.3% | -2.3% | 81 | +62,487 |
| ml_logit_v1 | yen_carry_unwind_2024 | -9.1% | -10.2% | 64 | -99,417 |
| mr_rsi_bb_v1 | EUR_debt_crisis_2011 | +4.1% | -5.3% | 136 | +38,346 |
| mr_rsi_bb_v1 | abenomics_2012_2013 | -13.0% | -15.9% | 145 | -110,726 |
| mr_rsi_bb_v1 | SNB_shock_2015 | +1.4% | -1.1% | 14 | +6,808 |
| mr_rsi_bb_v1 | brexit_vote_2016 | -0.3% | -2.4% | 21 | -7,197 |
| mr_rsi_bb_v1 | covid_crash_2020 | +3.1% | -2.8% | 36 | +18,777 |
| mr_rsi_bb_v1 | usd_jpy_surge_2022 | -5.0% | -8.3% | 176 | -17,304 |
| mr_rsi_bb_v1 | yen_carry_unwind_2024 | -3.0% | -3.3% | 33 | -10,391 |
| mr_zscore_v1 | EUR_debt_crisis_2011 | -4.7% | -6.9% | 144 | -35,429 |
| mr_zscore_v1 | abenomics_2012_2013 | -9.9% | -16.2% | 177 | -74,753 |
| mr_zscore_v1 | SNB_shock_2015 | -0.8% | -1.6% | 14 | -5,162 |
| mr_zscore_v1 | brexit_vote_2016 | -0.7% | -2.7% | 15 | -2,530 |
| mr_zscore_v1 | covid_crash_2020 | -6.3% | -9.0% | 60 | -22,592 |
| mr_zscore_v1 | usd_jpy_surge_2022 | -15.5% | -15.5% | 202 | -55,285 |
| mr_zscore_v1 | yen_carry_unwind_2024 | +0.9% | -5.6% | 43 | +3,617 |
| mtf_pullback_v1 | EUR_debt_crisis_2011 | +6.2% | -2.1% | 46 | +53,921 |
| mtf_pullback_v1 | abenomics_2012_2013 | -1.7% | -5.0% | 57 | -16,475 |
| mtf_pullback_v1 | SNB_shock_2015 | +0.2% | -0.8% | 2 | +2,127 |
| mtf_pullback_v1 | brexit_vote_2016 | +0.8% | -1.0% | 6 | +7,751 |
| mtf_pullback_v1 | covid_crash_2020 | -0.3% | -1.9% | 13 | -2,574 |
| mtf_pullback_v1 | usd_jpy_surge_2022 | +6.1% | -2.5% | 53 | +47,269 |
| mtf_pullback_v1 | yen_carry_unwind_2024 | +1.1% | -1.2% | 8 | +13,810 |
| regime_switch_v1 | EUR_debt_crisis_2011 | -6.2% | -12.2% | 154 | -47,822 |
| regime_switch_v1 | abenomics_2012_2013 | +6.3% | -6.1% | 195 | +53,917 |
| regime_switch_v1 | SNB_shock_2015 | +0.7% | -0.8% | 4 | -3,787 |
| regime_switch_v1 | brexit_vote_2016 | +10.4% | -2.4% | 17 | +55,152 |
| regime_switch_v1 | covid_crash_2020 | -5.5% | -5.6% | 35 | -22,859 |
| regime_switch_v1 | usd_jpy_surge_2022 | +4.1% | -7.9% | 209 | +12,732 |
| regime_switch_v1 | yen_carry_unwind_2024 | -0.4% | -3.3% | 28 | +616 |
| trend_donchian_v1 | EUR_debt_crisis_2011 | +0.5% | -8.6% | 54 | +17,684 |
| trend_donchian_v1 | abenomics_2012_2013 | +11.2% | -9.8% | 68 | +117,197 |
| trend_donchian_v1 | SNB_shock_2015 | +4.0% | -2.7% | 5 | -18,772 |
| trend_donchian_v1 | brexit_vote_2016 | -2.0% | -4.8% | 9 | -24,751 |
| trend_donchian_v1 | covid_crash_2020 | -0.9% | -8.1% | 23 | +973 |
| trend_donchian_v1 | usd_jpy_surge_2022 | +30.8% | -6.9% | 57 | +176,224 |
| trend_donchian_v1 | yen_carry_unwind_2024 | +5.4% | -7.3% | 9 | +57,058 |
| trend_ema_adx_v1 | EUR_debt_crisis_2011 | -13.3% | -17.7% | 147 | -135,614 |
| trend_ema_adx_v1 | abenomics_2012_2013 | +5.0% | -10.9% | 160 | +42,060 |
| trend_ema_adx_v1 | SNB_shock_2015 | +1.2% | -3.3% | 19 | -7,057 |
| trend_ema_adx_v1 | brexit_vote_2016 | +1.6% | -5.0% | 28 | +22,196 |
| trend_ema_adx_v1 | covid_crash_2020 | +0.3% | -6.9% | 60 | -17,305 |
| trend_ema_adx_v1 | usd_jpy_surge_2022 | +3.2% | -12.2% | 185 | +17,725 |
| trend_ema_adx_v1 | yen_carry_unwind_2024 | +1.5% | -4.1% | 16 | +6,583 |
| trend_tsmom_v1 | EUR_debt_crisis_2011 | +3.4% | -3.4% | 28 | +47,141 |
| trend_tsmom_v1 | abenomics_2012_2013 | +6.7% | -4.1% | 40 | +78,966 |
| trend_tsmom_v1 | SNB_shock_2015 | +2.4% | -0.7% | 3 | +6,096 |
| trend_tsmom_v1 | brexit_vote_2016 | +1.1% | -2.2% | 3 | -3,619 |
| trend_tsmom_v1 | covid_crash_2020 | -5.7% | -5.8% | 20 | -63,151 |
| trend_tsmom_v1 | usd_jpy_surge_2022 | +6.3% | -4.9% | 53 | +50,721 |
| trend_tsmom_v1 | yen_carry_unwind_2024 | +1.5% | -2.5% | 9 | +34,832 |


## ランダム売買（ベンチマーク・TRAIN+VALIDATION・10 シード）

| pair | sharpe_mean | sharpe_p95 | net_return_mean | trades | cost_ratio |
|---|---|---|---|---|---|
| AUDUSD | -0.58 | -0.07 | -22.4% | 700 | 4.76 |
| EURJPY | -0.47 | -0.02 | -18.1% | 680 | 1.93 |
| EURUSD | -0.30 | 0.01 | -12.1% | 695 | 10.71 |
| GBPUSD | -0.38 | 0.02 | -14.7% | 692 | 4.72 |
| USDJPY | -0.47 | -0.08 | -18.4% | 682 | 6.01 |


## Market Microstructure（直近 2 年・UTC 時間帯別の実測スプレッド）

| pair | spread_min_hour | spread_min | spread_max_hour | spread_max | best_spread_to_range | worst_spread_to_range |
|---|---|---|---|---|---|---|
| AUDUSD | 0.0 | 0.90 | 21.0 | 3.20 | 0.064 | 0.429 |
| EURJPY | 10.0 | 0.80 | 21.0 | 8.10 | 0.030 | 0.523 |
| EURUSD | 10.0 | 0.30 | 21.0 | 2.30 | 0.017 | 0.348 |
| GBPUSD | 8.0 | 0.60 | 21.0 | 6.45 | 0.026 | 0.592 |
| USDJPY | 7.0 | 0.40 | 21.0 | 4.80 | 0.015 | 0.408 |

スプレッド / 1 時間の値幅 が大きい時間帯（NY クローズ〜オセアニア早朝）はコスト負けしやすい。Risk Engine は実測スプレッドが直近中央値の 3 倍を超える足で新規を禁止する。

## Strategy Tournament

Champion: **CASH（取引しない）** — LOCK 後 PAPER Forward 合格の候補なし → Champion = CASH（取引しない）
LIVE 候補: **なし**（LIVE 開始には本人の明示承認が必須）

| spec_id | status | gate_b_fail | paper_gate_fail |
|---|---|---|---|
| ml_lgbm_v1 | RESEARCH_ONLY | gate_A_failed_all_pairs, test_profit_factor, test_sharpe, test_kill_switch, stress_2x_cost, forward_not_positive | paper_months<3, paper_not_positive, paper_backtest_divergence |
| ml_logit_v1 | RESEARCH_ONLY | gate_A_failed_all_pairs, test_profit_factor, test_sharpe, stress_2x_cost, forward_not_positive | paper_months<3, paper_trades |
| mr_rsi_bb_v1 | RESEARCH_ONLY | gate_A_failed_all_pairs, test_profit_factor, test_sharpe, test_kill_switch, stress_2x_cost, forward_not_positive | paper_months<3, paper_not_positive |
| mr_zscore_v1 | RESEARCH_ONLY | gate_A_failed_all_pairs, test_profit_factor, test_sharpe, test_kill_switch, stress_2x_cost, forward_not_positive | paper_months<3, paper_backtest_divergence |
| mtf_pullback_v1 | RESEARCH_ONLY | gate_A_failed_all_pairs, test_profit_factor, test_sharpe, test_kill_switch, stress_2x_cost, forward_not_positive | paper_months<3, paper_backtest_divergence |
| regime_switch_v1 | RESEARCH_ONLY | gate_A_failed_all_pairs, test_profit_factor, test_sharpe, test_kill_switch, stress_2x_cost, forward_not_positive | paper_months<3, paper_not_positive |
| trend_donchian_v1 | RESEARCH_ONLY | gate_A_failed_all_pairs, test_kill_switch, forward_not_positive, test_forward_divergence | paper_months<3 |
| trend_ema_adx_v1 | RESEARCH_ONLY | gate_A_failed_all_pairs, test_profit_factor, test_sharpe, test_kill_switch, stress_2x_cost, forward_not_positive | paper_months<3, paper_not_positive, paper_backtest_divergence |
| trend_tsmom_v1 | RESEARCH_ONLY | gate_A_failed_all_pairs, forward_not_positive | paper_months<3, paper_trades, paper_backtest_divergence |
| v10_carry_vix | REJECTED | profit_factor, sharpe, positive_years, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_not_positive, paper_backtest_divergence |
| v11_intraday_region | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_not_positive |
| v12_carry_timed | REJECTED | trades, sharpe, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v13_carry_ratemom | REJECTED | profit_factor, sharpe, positive_years, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v13_ratemom | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v14_term | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_not_positive, paper_backtest_divergence |
| v14_term_ratemom | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v16_equity_rebal | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_not_positive, paper_backtest_divergence |
| v16_equity_rebal_carry | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_not_positive |
| v2_d1_donchian | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe | paper_months<3, paper_trades, paper_backtest_divergence |
| v2_d1_tsmom | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, single_regime_dependence, deflated_sharpe | paper_months<3, paper_trades, paper_backtest_divergence |
| v2_h4_ema | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe | paper_months<3, paper_trades, paper_not_positive, paper_backtest_divergence |
| v2_ml_d1_logit | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, ml_not_better_than_simple | paper_months<3, paper_trades, paper_not_positive |
| v2_session_breakout | REJECTED | profit_factor, sharpe, positive_years, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe | paper_months<3, paper_not_positive |
| v2_trend_carry | CHALLENGER |  | paper_months<3, paper_trades, paper_backtest_divergence |
| v2_xpair_strength | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe | paper_months<3, paper_trades, paper_backtest_divergence |
| v3_carry_only | REJECTED | trades, sharpe, subperiod_not_positive, single_regime_dependence, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v3_carry_trend_7p | REJECTED | top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v3_carry_trend_mh | REJECTED | sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v3_carry_trend_xs | REJECTED | top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v4_carry_trend_daily | REJECTED | single_regime_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v4_carry_trend_daily_fast | REJECTED | profit_factor, sharpe, positive_years, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v4_carry_trend_h4 | REJECTED | profit_factor, sharpe, positive_years, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_backtest_divergence |
| v5_carry_trend_daily_10p | REJECTED | sharpe, positive_years, subperiod_not_positive, few_positive_pairs, single_regime_dependence, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v5_carry_trend_weekly_10p | REJECTED | sharpe, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v6_carry_trend_daily_mkt_7p | REJECTED | single_regime_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v6_carry_trend_mkt_7p | REJECTED | top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v6_trend_carry_mkt_5p | REJECTED | sharpe, few_positive_pairs, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v7_carry_monthly | REJECTED | trades, sharpe, positive_years, subperiod_not_positive, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v7_ccv_monthly | REJECTED | profit_factor, sharpe, positive_years, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v7_cm_monthly | REJECTED | sharpe, subperiod_not_positive, few_positive_pairs, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v8_dollar_carry | REJECTED | trades, sharpe, positive_years, subperiod_not_positive, few_positive_pairs, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v8_dollar_carry_trend | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_trades, paper_backtest_divergence |
| v9_tsmom_multi | REJECTED | profit_factor, sharpe, positive_years, single_year_dependence, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence | paper_months<3, paper_backtest_divergence |

