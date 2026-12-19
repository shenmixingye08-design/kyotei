# FX AUTOPILOT V2 研究結果（2026-12-19 02:32 UTC、データ〜2026-12-18 21:00:00+00:00）

**PAPER / BACKTEST のみ。利益を保証しません。** 事前登録: `config/research_plan_v2.yaml`

> **検証汚染の申告**: 設計者は v1 の 2010〜2026 の結果（Stage1 WF 2014〜2021、TEST 2022〜2025-06、FORWARD 2025-07〜）を既に見ている。 V2 の候補選び（中期トレンド・キャリー・通貨強弱を優先したこと）はその知見の影響を受けている。 したがって V2 の Walk-Forward 成績は、どの年も「完全な未知データ」ではない（"汚染あり WF OOS" と表記する）。 V2 の最終判断は、LOCK 後に新しく到着する足での PAPER Forward のみで行う。

コスト: bid/ask 実効スプレッド（実測と原則固定の大きい方）+ スリッページ + 手数料 + スワップ（政策金利差, 1か月ラグ）+ 1本の執行遅延。
単位: 5 ペアのポートフォリオ（同一パラメータ）。WF: 拡張窓（2010〜Y-1 で選択 → Y 年）、2014〜2026（2026 は部分年）。

## 候補一覧（WF OOS 連結・コスト込み）

| candidate | status | n_trades | net_return | cagr | profit_factor | sharpe | sortino | max_drawdown | expectancy_jpy | cost_per_trade_jpy | cost_ratio | max_consecutive_losses | positive_year_ratio | max_single_year_share | ret_A | ret_B | stress_pf | positive_pairs | max_regime_share | dsr | param_changes | gate_fail |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v2_trend_carry | CHALLENGER | 160 | +23.6% | +1.6% | 2.27 | 0.51 | 0.71 | -7.8% | 1,627 | 33 | 0.02 | 8 | 77% | 23% | +9.4% | +12.9% | 1.96 | 5 | 47% | 0.62 | 1 |  |
| v2_h4_ema | REJECTED | 906 | +3.9% | +0.3% | 1.02 | 0.09 | 0.14 | -13.4% | 41 | 82 | 0.44 | 16 | 46% | 44% | +7.7% | -3.6% | 0.91 | 3 | 73% | 0.12 | 1 | profit_factor, sharpe, positive_years, single_year_dependence, subperiod_not_positive, fragile_to_cost_2x, single_regime_dependence, deflated_sharpe |
| v2_d1_tsmom | REJECTED | 204 | -9.8% | -0.8% | 0.97 | -0.04 | -0.05 | -27.8% | -135 | 119 | 0.20 | 18 | 46% | 43% | -3.1% | -6.9% | 0.90 | 1 | 100% | 0.04 | 4 | profit_factor, sharpe, positive_years, single_year_dependence, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe |
| v2_xpair_strength | REJECTED | 334 | -1.9% | -0.2% | 0.95 | -0.07 | -0.10 | -9.3% | -48 | 31 | 0.89 | 13 | 38% | 50% | +0.8% | -2.7% | 0.86 | 1 | 100% | 0.04 | 2 | profit_factor, sharpe, positive_years, single_year_dependence, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe |
| v2_d1_donchian | REJECTED | 168 | -7.9% | -0.6% | 0.80 | -0.19 | -0.27 | -16.9% | -473 | 42 | — | 12 | 38% | 31% | -2.5% | -5.5% | 0.70 | 0 | 100% | 0.01 | 3 | profit_factor, sharpe, positive_years, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe |
| v2_session_breakout | REJECTED | 2650 | -31.2% | -2.8% | 0.95 | -0.22 | -0.34 | -46.6% | -123 | 132 | 2.89 | 22 | 38% | 37% | -37.9% | +10.7% | 0.86 | 2 | 100% | 0.01 | 4 | profit_factor, sharpe, positive_years, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe |
| v2_ml_d1_logit | REJECTED | 155 | -6.0% | -0.5% | 0.60 | -0.64 | -0.78 | -6.5% | -384 | 30 | — | 6 | 23% | 45% | -4.6% | -1.4% | 0.54 | 0 | 100% | 0.00 | 1 | profit_factor, sharpe, positive_years, single_year_dependence, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, ml_not_better_than_simple |
| trend_tsmom | REFERENCE_V1 | 992 | -14.7% | -1.2% | 0.95 | -0.13 | -0.19 | -28.0% | -140 | 63 | 48.71 | 20 | 54% | 34% | -16.1% | +1.7% | 0.89 | 2 | 100% | 0.02 | 3 | reference_v1 |
| ml_logit | REFERENCE_V1 | 3235 | -17.2% | -1.4% | 0.96 | -0.20 | -0.27 | -19.5% | -62 | 127 | 1.65 | 12 | 31% | 41% | -15.9% | -1.5% | 0.86 | 2 | 83% | 0.01 | 2 | reference_v1 |
| mr_zscore | REFERENCE_V1 | 3312 | -33.8% | -3.1% | 0.94 | -0.33 | -0.45 | -50.5% | -66 | 59 | 5.65 | 17 | 31% | 59% | -42.9% | +15.9% | 0.85 | 2 | 100% | 0.00 | 2 | reference_v1 |
| trend_ema_adx | REFERENCE_V1 | 3706 | -49.0% | -5.1% | 0.91 | -0.41 | -0.63 | -55.3% | -138 | 115 | 11.21 | 28 | 15% | 55% | -32.3% | -24.7% | 0.81 | 1 | 100% | 0.00 | 4 | reference_v1 |
| trend_donchian | REFERENCE_V1 | 2418 | -71.7% | -9.3% | 0.82 | -0.60 | -0.87 | -76.0% | -394 | 92 | — | 27 | 23% | 64% | -56.2% | -35.3% | 0.74 | 1 | 100% | 0.00 | 3 | reference_v1 |
| ml_lgbm | REFERENCE_V1 | 14195 | -70.8% | -9.1% | 0.95 | -0.75 | -1.00 | -72.7% | -51 | 100 | 1.72 | 13 | 15% | 95% | -50.5% | -40.9% | 0.85 | 1 | 100% | 0.00 | 2 | reference_v1 |
| mr_rsi_bb | REFERENCE_V1 | 2697 | -49.4% | -5.1% | 0.88 | -0.79 | -1.07 | -50.0% | -142 | 93 | — | 10 | 8% | 100% | -26.4% | -31.2% | 0.79 | 0 | 100% | 0.00 | 1 | reference_v1 |
| regime_switch | REFERENCE_V1 | 3826 | -68.1% | -8.4% | 0.88 | -0.86 | -1.24 | -71.9% | -135 | 74 | — | 15 | 23% | 63% | -55.4% | -28.6% | 0.80 | 0 | 100% | 0.00 | 2 | reference_v1 |
| mtf_pullback | REFERENCE_V1 | 780 | -39.6% | -3.8% | 0.75 | -1.04 | -1.33 | -42.4% | -507 | 139 | — | 15 | 23% | 55% | -38.0% | -2.6% | 0.67 | 0 | 99% | 0.00 | 2 | reference_v1 |

ret_A = 2014〜2021、ret_B = 2022〜2026（部分年）。max_single_year_share = プラス年の利益に占める最大年の割合（40% 超は単年依存）。

## 診断（報告のみ・ゲート外）: 少数トレードへの利益集中・スワップ依存・直近

| candidate | status | n_trades | diag_top1_share | diag_top5_share | diag_pnl_ex_top5 | diag_pf_ex_top5 | diag_swap_share | diag_ret_2024_2026 |
|---|---|---|---|---|---|---|---|---|
| v2_d1_donchian | REJECTED | 168 | — | — | -212,013 | 0.47 | — | -4.5% |
| v2_d1_tsmom | REJECTED | 204 | — | — | -506,484 | 0.46 | — | -9.0% |
| v2_h4_ema | REJECTED | 906 | 96% | 398% | -111,246 | 0.93 | -158% | -2.6% |
| v2_trend_carry | CHALLENGER | 160 | 51% | 104% | -9,209 | 0.96 | 11% | +4.1% |
| v2_xpair_strength | REJECTED | 334 | — | — | -77,457 | 0.75 | — | -0.8% |
| v2_session_breakout | REJECTED | 2650 | — | — | -550,180 | 0.92 | — | +4.4% |
| v2_ml_d1_logit | REJECTED | 155 | — | — | -80,085 | 0.46 | — | -1.1% |

上位 5 トレードを除くと赤字になる候補は、少数の大相場（例: 2022 年の円安）に依存している可能性が高い。

## 年別 Return（WF OOS）

| year | v2_d1_donchian | v2_d1_tsmom | v2_h4_ema | v2_trend_carry | v2_xpair_strength | v2_session_breakout | v2_ml_d1_logit | trend_ema_adx | trend_donchian | trend_tsmom | mr_rsi_bb | mr_zscore | regime_switch | mtf_pullback | ml_logit | ml_lgbm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2014.0 | +1.4% | +3.8% | -3.8% | +4.3% | +3.7% | -4.5% | -4.0% | -2.4% | -9.9% | +1.2% | -5.4% | +1.3% | -8.4% | -1.6% | -6.2% | -7.1% |
| 2015.0 | +1.9% | -4.9% | +10.5% | +2.3% | +1.1% | -6.4% | -0.4% | -11.1% | +11.7% | -2.9% | -2.5% | -8.0% | +4.6% | -4.5% | -8.1% | -12.6% |
| 2016.0 | +0.0% | +3.7% | +2.3% | +1.6% | -0.9% | -15.0% | +0.3% | -4.3% | -5.2% | +1.0% | -10.2% | -15.8% | +1.3% | -2.4% | -2.5% | +21.0% |
| 2017.0 | -0.6% | +0.2% | -0.8% | -1.1% | -1.5% | -13.5% | +0.0% | -11.2% | -0.5% | +6.6% | +1.3% | -5.7% | -19.6% | -6.1% | -0.2% | -10.4% |
| 2018.0 | -0.6% | -1.9% | +3.3% | -0.9% | +0.1% | -6.4% | -1.0% | +2.5% | -14.6% | -4.6% | -6.3% | -6.2% | -13.2% | -0.7% | +2.0% | -10.5% |
| 2019.0 | -2.8% | -1.7% | +2.4% | +0.2% | -1.3% | +1.8% | +0.0% | -0.9% | -23.4% | -14.5% | -0.7% | -0.8% | -10.8% | -3.6% | -1.7% | -23.4% |
| 2020.0 | -0.9% | -2.5% | -4.3% | +1.9% | +1.3% | +8.9% | +0.1% | -2.0% | -18.5% | -5.1% | -3.6% | -14.2% | -19.4% | -6.9% | -1.0% | -7.1% |
| 2021.0 | -0.9% | +0.4% | -1.2% | +0.8% | -1.7% | -9.0% | +0.4% | -7.8% | -13.4% | +2.3% | -2.2% | -3.4% | -8.4% | -19.2% | +1.0% | -11.8% |
| 2022.0 | +1.2% | +6.6% | +3.8% | +5.8% | -0.9% | +4.8% | +0.0% | +2.1% | +1.2% | +4.6% | -9.3% | -8.2% | +1.4% | +1.5% | +5.2% | +1.2% |
| 2023.0 | -2.3% | -4.0% | -4.6% | +2.5% | -1.0% | +1.2% | -0.3% | -7.7% | -20.9% | +3.4% | -7.3% | +20.1% | -2.1% | -7.5% | +4.5% | -7.7% |
| 2024.0 | -4.2% | -7.6% | +1.9% | +2.8% | -0.5% | -2.2% | -0.5% | -15.2% | +5.2% | +0.4% | -0.6% | +5.7% | -5.4% | +2.1% | -7.0% | -6.1% |
| 2025.0 | -1.7% | +0.7% | -3.5% | -2.0% | +1.2% | +7.5% | -0.7% | -1.9% | -20.9% | -5.6% | -10.6% | +7.0% | -20.6% | -2.5% | -2.1% | -16.5% |
| 2026.0 | +1.4% | -2.1% | -0.9% | +3.5% | -1.4% | -0.7% | +0.0% | -4.0% | -2.9% | -0.7% | -8.0% | -7.1% | -4.2% | +4.3% | -1.5% | -19.4% |

## 年別 Profit Factor（WF OOS）

| year | v2_d1_donchian | v2_d1_tsmom | v2_h4_ema | v2_trend_carry | v2_xpair_strength | v2_session_breakout | v2_ml_d1_logit | trend_ema_adx | trend_donchian | trend_tsmom | mr_rsi_bb | mr_zscore | regime_switch | mtf_pullback | ml_logit | ml_lgbm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2014.0 | 2.07 | 3.66 | 0.82 | 5.63 | 6.31 | 0.98 | 0.58 | 1.09 | 0.97 | 1.29 | 0.86 | 1.02 | 0.86 | 0.85 | 0.97 | 0.97 |
| 2015.0 | 0.18 | 0.33 | 2.03 | 1.02 | 1.36 | 0.91 | 1.05 | 0.68 | 1.16 | 0.72 | 0.95 | 0.87 | 1.05 | 0.66 | 0.83 | 0.94 |
| 2016.0 | 0.50 | 0.12 | 1.21 | 0.76 | 0.56 | 0.66 | — | 0.93 | 0.82 | 1.11 | 0.77 | 0.77 | 1.02 | 0.81 | 0.95 | 1.12 |
| 2017.0 | 1.57 | 2.44 | 0.95 | 1.29 | 0.58 | 0.77 | — | 0.84 | 1.03 | 1.62 | 1.02 | 0.90 | 0.75 | 0.54 | 0.97 | 0.92 |
| 2018.0 | 0.60 | 0.48 | 1.31 | 0.75 | 0.99 | 0.95 | 0.25 | 1.07 | 0.56 | 0.79 | 0.84 | 0.90 | 0.84 | 0.93 | 1.13 | 0.91 |
| 2019.0 | 0.10 | 0.14 | 1.11 | 1.11 | 0.26 | 0.96 | — | 0.93 | 0.27 | 0.20 | 0.98 | 0.99 | 0.78 | 0.69 | 0.79 | 0.78 |
| 2020.0 | 1.05 | 0.44 | 0.72 | 2.81 | 2.33 | 1.20 | — | 0.96 | 0.73 | 0.78 | 0.90 | 0.76 | 0.69 | 0.53 | 0.97 | 0.95 |
| 2021.0 | 0.83 | 11.88 | 0.82 | 175.20 | 0.31 | 0.79 | 1.43 | 0.87 | 0.82 | 1.15 | 0.94 | 0.97 | 0.85 | 0.54 | 2.32 | 0.90 |
| 2022.0 | 1.66 | 0.00 | 1.47 | 3.28 | 0.29 | 1.10 | — | 1.03 | 1.00 | 1.13 | 0.80 | 0.88 | 1.02 | 1.15 | 1.29 | 1.00 |
| 2023.0 | 0.20 | 0.09 | 0.61 | 1.48 | 0.46 | 1.01 | 0.22 | 0.87 | 0.75 | 1.15 | 0.83 | 1.37 | 0.96 | 0.61 | 1.21 | 0.95 |
| 2024.0 | 0.27 | 0.13 | 1.19 | 0.22 | 0.97 | 0.96 | 0.00 | 0.74 | 1.15 | 1.08 | 0.99 | 1.08 | 0.90 | 1.19 | 0.80 | 0.96 |
| 2025.0 | 0.72 | 2.06 | 0.74 | 0.50 | 2.03 | 1.25 | 0.24 | 0.95 | 0.46 | 0.70 | 0.71 | 1.16 | 0.64 | 0.80 | 0.88 | 0.88 |
| 2026.0 | 3.50 | 1.55 | 0.91 | 3.28 | 0.66 | 0.97 | — | 0.88 | 0.91 | 0.99 | 0.74 | 0.85 | 0.92 | 1.59 | 0.88 | 0.86 |

## 通貨ペア別（WF OOS）

| candidate | pair | trades | pnl_jpy | profit_factor | win_rate | avg_cost_jpy | swap_jpy |
|---|---|---|---|---|---|---|---|
| v2_d1_donchian | AUDUSD | 38 | -23,864 | 0.77 | 32% | 61 | -10,329 |
| v2_d1_donchian | EURJPY | 27 | -4,046 | 0.92 | 41% | 41 | -2,408 |
| v2_d1_donchian | EURUSD | 34 | -7,817 | 0.90 | 29% | 27 | -10,749 |
| v2_d1_donchian | GBPUSD | 36 | -22,060 | 0.73 | 31% | 42 | -9,646 |
| v2_d1_donchian | USDJPY | 33 | -21,719 | 0.75 | 33% | 34 | -110 |
| v2_d1_tsmom | AUDUSD | 56 | -23,322 | 0.84 | 36% | 155 | -30,662 |
| v2_d1_tsmom | EURJPY | 36 | -101,199 | 0.45 | 22% | 142 | -10,012 |
| v2_d1_tsmom | EURUSD | 34 | +191,218 | 1.95 | 32% | 62 | -41,385 |
| v2_d1_tsmom | GBPUSD | 36 | -5,703 | 0.98 | 42% | 183 | -42,167 |
| v2_d1_tsmom | USDJPY | 42 | -88,549 | 0.46 | 26% | 44 | -3,441 |
| v2_h4_ema | AUDUSD | 158 | -6,868 | 0.98 | 35% | 122 | -8,446 |
| v2_h4_ema | EURJPY | 189 | -26,541 | 0.93 | 36% | 74 | -13,502 |
| v2_h4_ema | EURUSD | 188 | +4,295 | 1.01 | 31% | 69 | -13,873 |
| v2_h4_ema | GBPUSD | 180 | +7,938 | 1.02 | 33% | 91 | -11,144 |
| v2_h4_ema | USDJPY | 191 | +58,514 | 1.17 | 36% | 63 | -12,137 |
| v2_trend_carry | AUDUSD | 44 | +19,327 | 1.51 | 36% | 50 | -3,609 |
| v2_trend_carry | EURJPY | 26 | +14,034 | 1.36 | 38% | 27 | +2,368 |
| v2_trend_carry | EURUSD | 34 | +71,856 | 2.39 | 35% | 22 | +1,078 |
| v2_trend_carry | GBPUSD | 33 | +4,801 | 1.11 | 45% | 36 | -6,337 |
| v2_trend_carry | USDJPY | 23 | +150,252 | 5.37 | 39% | 21 | +34,843 |
| v2_xpair_strength | AUDUSD | 95 | -14,964 | 0.80 | 42% | 39 | -4,767 |
| v2_xpair_strength | EURJPY | 54 | -6,965 | 0.87 | 43% | 34 | -1,368 |
| v2_xpair_strength | EURUSD | 72 | -1,803 | 0.97 | 43% | 20 | -6,964 |
| v2_xpair_strength | GBPUSD | 61 | -1,460 | 0.98 | 46% | 34 | -6,251 |
| v2_xpair_strength | USDJPY | 52 | +9,318 | 1.18 | 44% | 22 | +2,163 |
| v2_session_breakout | AUDUSD | 521 | -279,935 | 0.79 | 32% | 185 | -23,338 |
| v2_session_breakout | EURJPY | 572 | -247,610 | 0.84 | 33% | 136 | -12,964 |
| v2_session_breakout | EURUSD | 543 | +103,373 | 1.08 | 35% | 95 | -30,217 |
| v2_session_breakout | GBPUSD | 506 | -111,363 | 0.92 | 32% | 140 | -29,853 |
| v2_session_breakout | USDJPY | 508 | +210,691 | 1.17 | 37% | 106 | +617 |
| v2_ml_d1_logit | AUDUSD | 15 | -2,070 | 0.85 | 60% | 40 | -701 |
| v2_ml_d1_logit | EURJPY | 27 | -8,416 | 0.70 | 44% | 33 | -777 |
| v2_ml_d1_logit | EURUSD | 33 | -21,065 | 0.41 | 33% | 22 | -2,001 |
| v2_ml_d1_logit | GBPUSD | 41 | -18,845 | 0.52 | 41% | 34 | -1,185 |
| v2_ml_d1_logit | USDJPY | 39 | -9,114 | 0.70 | 51% | 25 | -486 |
| trend_ema_adx | AUDUSD | 828 | -228,362 | 0.83 | 31% | 168 | -24,032 |
| trend_ema_adx | EURJPY | 807 | -141,522 | 0.90 | 30% | 113 | -29,361 |
| trend_ema_adx | EURUSD | 723 | -17,819 | 0.98 | 33% | 78 | -23,665 |
| trend_ema_adx | GBPUSD | 654 | -173,227 | 0.83 | 30% | 116 | -23,171 |
| trend_ema_adx | USDJPY | 694 | +49,998 | 1.05 | 32% | 93 | -21,748 |
| trend_donchian | AUDUSD | 540 | -495,642 | 0.59 | 23% | 133 | -30,526 |
| trend_donchian | EURJPY | 524 | -40,782 | 0.97 | 25% | 89 | -41,818 |
| trend_donchian | EURUSD | 443 | -220,205 | 0.75 | 23% | 62 | -31,378 |
| trend_donchian | GBPUSD | 443 | -253,054 | 0.74 | 23% | 95 | -39,590 |
| trend_donchian | USDJPY | 468 | +58,189 | 1.06 | 27% | 76 | -18,592 |
| trend_tsmom | AUDUSD | 187 | +18,111 | 1.04 | 39% | 95 | -15,936 |
| trend_tsmom | EURJPY | 192 | -112,701 | 0.77 | 34% | 56 | -9,942 |
| trend_tsmom | EURUSD | 209 | -22,618 | 0.96 | 36% | 52 | -24,795 |
| trend_tsmom | GBPUSD | 193 | +17,220 | 1.04 | 33% | 68 | -22,513 |
| trend_tsmom | USDJPY | 211 | -39,041 | 0.93 | 31% | 48 | -4,293 |
| mr_rsi_bb | AUDUSD | 452 | -1,012 | 1.00 | 51% | 138 | -3,940 |
| mr_rsi_bb | EURJPY | 505 | -81,282 | 0.86 | 48% | 90 | -7,431 |
| mr_rsi_bb | EURUSD | 562 | -35,463 | 0.94 | 49% | 67 | -7,957 |
| mr_rsi_bb | GBPUSD | 568 | -47,699 | 0.92 | 49% | 103 | -7,599 |
| mr_rsi_bb | USDJPY | 610 | -218,554 | 0.72 | 42% | 76 | -11,914 |
| mr_zscore | AUDUSD | 680 | -93,249 | 0.88 | 42% | 88 | -8,891 |
| mr_zscore | EURJPY | 671 | +34,891 | 1.05 | 46% | 53 | -11,361 |
| mr_zscore | EURUSD | 649 | +18,707 | 1.03 | 44% | 44 | -12,836 |
| mr_zscore | GBPUSD | 613 | -84,389 | 0.88 | 41% | 63 | -10,093 |
| mr_zscore | USDJPY | 699 | -94,572 | 0.89 | 41% | 46 | -15,487 |
| regime_switch | AUDUSD | 791 | -71,987 | 0.92 | 36% | 114 | -12,271 |
| regime_switch | EURJPY | 741 | -162,242 | 0.81 | 35% | 66 | -12,961 |
| regime_switch | EURUSD | 735 | -13,766 | 0.98 | 35% | 52 | -11,628 |
| regime_switch | GBPUSD | 721 | -61,593 | 0.92 | 36% | 77 | -12,411 |
| regime_switch | USDJPY | 838 | -205,055 | 0.78 | 32% | 60 | -13,439 |
| mtf_pullback | AUDUSD | 158 | -81,666 | 0.76 | 42% | 212 | -2,897 |
| mtf_pullback | EURJPY | 142 | -66,956 | 0.77 | 43% | 131 | -2,000 |
| mtf_pullback | EURUSD | 153 | -94,108 | 0.68 | 39% | 100 | -2,978 |
| mtf_pullback | GBPUSD | 169 | -146,202 | 0.62 | 37% | 155 | -3,194 |
| mtf_pullback | USDJPY | 158 | -6,898 | 0.98 | 47% | 95 | -308 |
| ml_logit | AUDUSD | 576 | +44,983 | 1.05 | 51% | 193 | -13,772 |
| ml_logit | EURJPY | 755 | +103,525 | 1.09 | 54% | 123 | -2,413 |
| ml_logit | EURUSD | 674 | -136,143 | 0.86 | 46% | 93 | -10,186 |
| ml_logit | GBPUSD | 367 | -139,796 | 0.75 | 46% | 133 | -4,134 |
| ml_logit | USDJPY | 863 | -72,382 | 0.95 | 50% | 111 | -7,474 |
| ml_lgbm | AUDUSD | 2895 | -406,588 | 0.87 | 47% | 156 | -28,328 |
| ml_lgbm | EURJPY | 2696 | -15,473 | 0.99 | 50% | 97 | -20,457 |
| ml_lgbm | EURUSD | 2893 | -192,256 | 0.93 | 49% | 66 | -37,910 |
| ml_lgbm | GBPUSD | 2505 | -231,368 | 0.91 | 49% | 109 | -21,860 |
| ml_lgbm | USDJPY | 3206 | +122,533 | 1.04 | 51% | 76 | -19,736 |

## レジーム別（WF OOS、エントリー時点の 4H レジーム / 月次の方向・ボラ）

| candidate | dimension | state | trades | pnl_jpy | win_rate | profit_factor |
|---|---|---|---|---|---|---|
| v2_d1_donchian | regime4h | NEUTRAL | 43 | -38,500 | 35% | 0.58 |
| v2_d1_donchian | regime4h | RANGE | 28 | -24,701 | 29% | 0.68 |
| v2_d1_donchian | regime4h | TREND | 195 | +3,992 | 34% | 1.01 |
| v2_d1_donchian | month_dir | DOWN | 58 | +50,359 | 41% | 1.45 |
| v2_d1_donchian | month_dir | FLAT | 141 | -115,937 | 28% | 0.69 |
| v2_d1_donchian | month_dir | UP | 67 | +6,369 | 40% | 1.05 |
| v2_d1_donchian | month_vol | HIGH_VOL | 51 | -10,598 | 33% | 0.91 |
| v2_d1_donchian | month_vol | LOW_VOL | 215 | -48,611 | 34% | 0.90 |
| v2_d1_tsmom | regime4h | HIGH_VOL | 16 | -45,989 | 25% | 0.49 |
| v2_d1_tsmom | regime4h | NEUTRAL | 81 | -87,008 | 31% | 0.77 |
| v2_d1_tsmom | regime4h | RANGE | 89 | -58,759 | 34% | 0.85 |
| v2_d1_tsmom | regime4h | TREND | 192 | +219,203 | 35% | 1.23 |
| v2_d1_tsmom | month_dir | DOWN | 72 | +891 | 25% | 1.00 |
| v2_d1_tsmom | month_dir | FLAT | 222 | -91,664 | 34% | 0.91 |
| v2_d1_tsmom | month_dir | UP | 84 | +118,220 | 38% | 1.32 |
| v2_d1_tsmom | month_vol | HIGH_VOL | 106 | -177,285 | 29% | 0.62 |
| v2_d1_tsmom | month_vol | LOW_VOL | 272 | +204,733 | 35% | 1.16 |
| v2_h4_ema | regime4h | HIGH_VOL | 76 | +71,678 | 42% | 1.63 |
| v2_h4_ema | regime4h | NEUTRAL | 356 | -60,216 | 33% | 0.91 |
| v2_h4_ema | regime4h | TREND | 474 | +25,876 | 34% | 1.03 |
| v2_h4_ema | month_dir | DOWN | 163 | +315,777 | 41% | 2.21 |
| v2_h4_ema | month_dir | FLAT | 617 | -437,719 | 31% | 0.63 |
| v2_h4_ema | month_dir | UP | 126 | +159,280 | 41% | 1.71 |
| v2_h4_ema | month_vol | HIGH_VOL | 283 | +167,735 | 40% | 1.37 |
| v2_h4_ema | month_vol | LOW_VOL | 623 | -130,397 | 31% | 0.89 |
| v2_trend_carry | regime4h | HIGH_VOL | 10 | +17,524 | 50% | 2.83 |
| v2_trend_carry | regime4h | NEUTRAL | 36 | +19,842 | 36% | 1.48 |
| v2_trend_carry | regime4h | RANGE | 35 | +122,881 | 46% | 3.89 |
| v2_trend_carry | regime4h | TREND | 79 | +100,024 | 35% | 1.89 |
| v2_trend_carry | month_dir | DOWN | 32 | +35,651 | 47% | 1.83 |
| v2_trend_carry | month_dir | FLAT | 97 | +211,322 | 35% | 2.66 |
| v2_trend_carry | month_dir | UP | 31 | +13,299 | 42% | 1.37 |
| v2_trend_carry | month_vol | HIGH_VOL | 35 | +6,010 | 40% | 1.15 |
| v2_trend_carry | month_vol | LOW_VOL | 125 | +254,261 | 38% | 2.55 |
| v2_xpair_strength | regime4h | HIGH_VOL | 33 | -4,677 | 48% | 0.89 |
| v2_xpair_strength | regime4h | NEUTRAL | 90 | -25,069 | 40% | 0.72 |
| v2_xpair_strength | regime4h | RANGE | 135 | +13,735 | 47% | 1.12 |
| v2_xpair_strength | regime4h | TREND | 220 | -38,844 | 42% | 0.83 |
| v2_xpair_strength | month_dir | DOWN | 94 | +34,822 | 51% | 1.41 |
| v2_xpair_strength | month_dir | FLAT | 271 | -114,241 | 38% | 0.60 |
| v2_xpair_strength | month_dir | UP | 113 | +24,566 | 51% | 1.23 |
| v2_xpair_strength | month_vol | HIGH_VOL | 123 | -37,958 | 40% | 0.74 |
| v2_xpair_strength | month_vol | LOW_VOL | 355 | -16,896 | 45% | 0.95 |
| v2_session_breakout | regime4h | HIGH_VOL | 260 | +30,949 | 35% | 1.04 |
| v2_session_breakout | regime4h | NEUTRAL | 806 | -94,766 | 33% | 0.96 |
| v2_session_breakout | regime4h | RANGE | 1374 | -8,637 | 34% | 1.00 |
| v2_session_breakout | regime4h | TREND | 1498 | -328,754 | 33% | 0.92 |
| v2_session_breakout | month_dir | DOWN | 785 | +413,902 | 39% | 1.22 |
| v2_session_breakout | month_dir | FLAT | 2303 | -1,250,606 | 30% | 0.80 |
| v2_session_breakout | month_dir | UP | 850 | +435,497 | 37% | 1.21 |
| v2_session_breakout | month_vol | HIGH_VOL | 1476 | +1,564 | 34% | 1.00 |
| v2_session_breakout | month_vol | LOW_VOL | 2462 | -402,771 | 33% | 0.94 |
| v2_ml_d1_logit | regime4h | HIGH_VOL | 15 | -9,447 | 40% | 0.45 |
| v2_ml_d1_logit | regime4h | NEUTRAL | 45 | -28,587 | 40% | 0.46 |
| v2_ml_d1_logit | regime4h | RANGE | 34 | +4,552 | 59% | 1.21 |
| v2_ml_d1_logit | regime4h | TREND | 61 | -26,028 | 41% | 0.53 |
| v2_ml_d1_logit | month_dir | DOWN | 40 | -40,389 | 30% | 0.26 |
| v2_ml_d1_logit | month_dir | FLAT | 99 | -27,636 | 45% | 0.67 |
| v2_ml_d1_logit | month_dir | UP | 16 | +8,516 | 75% | 2.05 |
| v2_ml_d1_logit | month_vol | HIGH_VOL | 22 | -11,198 | 41% | 0.55 |
| v2_ml_d1_logit | month_vol | LOW_VOL | 133 | -48,311 | 45% | 0.61 |
| trend_ema_adx | regime4h | HIGH_VOL | 274 | -88,138 | 30% | 0.81 |
| trend_ema_adx | regime4h | NEUTRAL | 1002 | -115,057 | 33% | 0.92 |
| trend_ema_adx | regime4h | RANGE | 2226 | -91,283 | 31% | 0.97 |
| trend_ema_adx | regime4h | TREND | 796 | -233,664 | 29% | 0.82 |
| trend_ema_adx | month_dir | DOWN | 830 | +263,960 | 33% | 1.20 |
| trend_ema_adx | month_dir | FLAT | 2714 | -825,829 | 30% | 0.81 |
| trend_ema_adx | month_dir | UP | 754 | +33,727 | 34% | 1.03 |
| trend_ema_adx | month_vol | HIGH_VOL | 1453 | -429,876 | 31% | 0.82 |
| trend_ema_adx | month_vol | LOW_VOL | 2845 | -98,266 | 31% | 0.98 |
| trend_donchian | regime4h | HIGH_VOL | 214 | -69,796 | 22% | 0.87 |
| trend_donchian | regime4h | NEUTRAL | 726 | -737,507 | 21% | 0.60 |
| trend_donchian | regime4h | RANGE | 1151 | -60,305 | 26% | 0.98 |
| trend_donchian | regime4h | TREND | 827 | -21,853 | 26% | 0.99 |
| trend_donchian | month_dir | DOWN | 568 | +242,429 | 30% | 1.20 |
| trend_donchian | month_dir | FLAT | 1819 | -1,729,789 | 20% | 0.61 |
| trend_donchian | month_dir | UP | 531 | +597,899 | 31% | 1.55 |
| trend_donchian | month_vol | HIGH_VOL | 921 | -267,573 | 25% | 0.88 |
| trend_donchian | month_vol | LOW_VOL | 1997 | -621,889 | 24% | 0.86 |
| trend_tsmom | regime4h | HIGH_VOL | 86 | -11,139 | 36% | 0.94 |
| trend_tsmom | regime4h | NEUTRAL | 174 | -47,751 | 34% | 0.90 |
| trend_tsmom | regime4h | RANGE | 224 | +170,165 | 39% | 1.33 |
| trend_tsmom | regime4h | TREND | 586 | -123,364 | 33% | 0.92 |
| trend_tsmom | month_dir | DOWN | 252 | +357,060 | 48% | 1.69 |
| trend_tsmom | month_dir | FLAT | 584 | -908,810 | 23% | 0.49 |
| trend_tsmom | month_dir | UP | 234 | +539,659 | 50% | 2.16 |
| trend_tsmom | month_vol | HIGH_VOL | 383 | +86,012 | 36% | 1.09 |
| trend_tsmom | month_vol | LOW_VOL | 687 | -98,102 | 34% | 0.95 |
| mr_rsi_bb | regime4h | HIGH_VOL | 132 | -1,357 | 53% | 0.99 |
| mr_rsi_bb | regime4h | NEUTRAL | 541 | -34,280 | 48% | 0.94 |
| mr_rsi_bb | regime4h | RANGE | 1165 | -234,302 | 46% | 0.83 |
| mr_rsi_bb | regime4h | TREND | 859 | -114,071 | 48% | 0.88 |
| mr_rsi_bb | month_dir | DOWN | 564 | -128,557 | 47% | 0.81 |
| mr_rsi_bb | month_dir | FLAT | 1563 | -112,525 | 49% | 0.93 |
| mr_rsi_bb | month_dir | UP | 570 | -142,929 | 45% | 0.79 |
| mr_rsi_bb | month_vol | HIGH_VOL | 923 | -221,152 | 45% | 0.81 |
| mr_rsi_bb | month_vol | LOW_VOL | 1774 | -162,859 | 49% | 0.91 |
| mr_zscore | regime4h | HIGH_VOL | 335 | -55,352 | 42% | 0.85 |
| mr_zscore | regime4h | NEUTRAL | 632 | +30,296 | 47% | 1.05 |
| mr_zscore | regime4h | RANGE | 773 | -136,205 | 42% | 0.84 |
| mr_zscore | regime4h | TREND | 1572 | -57,351 | 42% | 0.97 |
| mr_zscore | month_dir | DOWN | 823 | -262,818 | 38% | 0.75 |
| mr_zscore | month_dir | FLAT | 1831 | +266,790 | 48% | 1.14 |
| mr_zscore | month_dir | UP | 658 | -222,583 | 37% | 0.71 |
| mr_zscore | month_vol | HIGH_VOL | 1202 | -138,232 | 41% | 0.90 |
| mr_zscore | month_vol | LOW_VOL | 2110 | -80,380 | 44% | 0.96 |
| regime_switch | regime4h | HIGH_VOL | 28 | -8,624 | 39% | 0.48 |
| regime_switch | regime4h | NEUTRAL | 127 | -52,549 | 33% | 0.64 |
| regime_switch | regime4h | RANGE | 2897 | -409,001 | 36% | 0.87 |
| regime_switch | regime4h | TREND | 1190 | -125,085 | 32% | 0.91 |
| regime_switch | month_dir | DOWN | 851 | +11,873 | 38% | 1.01 |
| regime_switch | month_dir | FLAT | 2546 | -506,830 | 34% | 0.82 |
| regime_switch | month_dir | UP | 845 | -100,302 | 34% | 0.89 |
| regime_switch | month_vol | HIGH_VOL | 1301 | +64,123 | 37% | 1.04 |
| regime_switch | month_vol | LOW_VOL | 2941 | -659,381 | 34% | 0.80 |
| mtf_pullback | regime4h | HIGH_VOL | 4 | +181 | 50% | 1.02 |
| mtf_pullback | regime4h | NEUTRAL | 145 | +22,905 | 50% | 1.09 |
| mtf_pullback | regime4h | RANGE | 215 | -163,782 | 38% | 0.64 |
| mtf_pullback | regime4h | TREND | 416 | -255,133 | 40% | 0.71 |
| mtf_pullback | month_dir | DOWN | 132 | -70,428 | 42% | 0.73 |
| mtf_pullback | month_dir | FLAT | 484 | -348,724 | 38% | 0.66 |
| mtf_pullback | month_dir | UP | 164 | +23,324 | 52% | 1.08 |
| mtf_pullback | month_vol | HIGH_VOL | 214 | -145,044 | 43% | 0.70 |
| mtf_pullback | month_vol | LOW_VOL | 566 | -250,785 | 41% | 0.77 |
| ml_logit | regime4h | HIGH_VOL | 1236 | +108,129 | 52% | 1.06 |
| ml_logit | regime4h | NEUTRAL | 949 | -76,963 | 49% | 0.95 |
| ml_logit | regime4h | RANGE | 1092 | +22,335 | 52% | 1.01 |
| ml_logit | regime4h | TREND | 2702 | -375,943 | 48% | 0.91 |
| ml_logit | month_dir | DOWN | 1573 | -257,432 | 48% | 0.90 |
| ml_logit | month_dir | FLAT | 3126 | -100,793 | 50% | 0.98 |
| ml_logit | month_dir | UP | 1280 | +35,782 | 51% | 1.02 |
| ml_logit | month_vol | HIGH_VOL | 2389 | +78,771 | 52% | 1.02 |
| ml_logit | month_vol | LOW_VOL | 3590 | -401,213 | 49% | 0.93 |
| ml_lgbm | regime4h | HIGH_VOL | 1960 | +52,005 | 52% | 1.03 |
| ml_lgbm | regime4h | NEUTRAL | 2937 | -428,797 | 47% | 0.87 |
| ml_lgbm | regime4h | RANGE | 4578 | -150,787 | 49% | 0.97 |
| ml_lgbm | regime4h | TREND | 7002 | -236,338 | 50% | 0.97 |
| ml_lgbm | month_dir | DOWN | 3876 | -221,269 | 49% | 0.95 |
| ml_lgbm | month_dir | FLAT | 9203 | -386,920 | 50% | 0.96 |
| ml_lgbm | month_dir | UP | 3398 | -155,729 | 50% | 0.96 |
| ml_lgbm | month_vol | HIGH_VOL | 6408 | +133,129 | 51% | 1.02 |
| ml_lgbm | month_vol | LOW_VOL | 10069 | -897,046 | 48% | 0.92 |

## 比較: session（グリッド全点・非 WF・他の次元で平均。事前登録した全候補を表示）

| candidate | session | trades | full_ret | full_pf | full_sharpe | A_sharpe | B_sharpe | max_dd |
|---|---|---|---|---|---|---|---|---|
| v2_session_breakout | all | 5325 | +0.9% | 1.00 | 0.07 | -0.15 | 0.32 | -42.6% |
| v2_session_breakout | london | 4212 | +25.7% | 1.02 | 0.17 | 0.02 | 0.49 | -40.9% |
| v2_session_breakout | london_ny | 3020 | -10.8% | 0.98 | -0.02 | -0.14 | 0.03 | -37.0% |
| v2_session_breakout | ny | 3771 | +0.1% | 1.00 | 0.06 | -0.08 | 0.09 | -37.2% |
| v2_session_breakout | tokyo | 3119 | -14.5% | 0.98 | -0.04 | -0.37 | 0.46 | -37.5% |
| v2_session_breakout | tokyo_london | 2282 | +25.3% | 1.04 | 0.19 | 0.15 | 0.46 | -26.9% |

## 比較: sizing（グリッド全点・非 WF・他の次元で平均。事前登録した全候補を表示）

| candidate | sizing | trades | full_ret | full_pf | full_sharpe | A_sharpe | B_sharpe | max_dd |
|---|---|---|---|---|---|---|---|---|
| v2_d1_donchian | fixed_notional | 253 | -38.7% | 0.83 | -0.14 | -0.21 | -0.20 | -55.5% |
| v2_d1_donchian | risk_stop | 261 | +1.7% | 1.07 | 0.03 | 0.03 | -0.22 | -16.7% |
| v2_d1_donchian | vol_target | 263 | -12.7% | 0.94 | -0.05 | -0.17 | -0.17 | -40.7% |
| v2_d1_tsmom | fixed_notional | 283 | -25.0% | 0.89 | -0.02 | -0.08 | -0.17 | -56.5% |
| v2_d1_tsmom | risk_stop | 278 | +7.3% | 1.20 | 0.14 | 0.14 | 0.07 | -13.0% |
| v2_d1_tsmom | vol_target | 285 | +16.7% | 1.10 | 0.13 | 0.08 | -0.03 | -42.2% |
| v2_trend_carry | risk_stop | 128 | +6.8% | 1.13 | 0.06 | 0.00 | 0.12 | -7.4% |
| v2_trend_carry | vol_target | 141 | +20.0% | 1.04 | 0.07 | 0.02 | 0.20 | -26.9% |
| v2_xpair_strength | fixed_notional | 437 | -23.5% | 0.90 | -0.06 | -0.13 | -0.16 | -52.5% |
| v2_xpair_strength | risk_stop | 373 | +1.7% | 1.05 | 0.06 | 0.03 | -0.23 | -8.5% |
| v2_xpair_strength | vol_target | 453 | -4.0% | 0.97 | 0.00 | -0.04 | -0.20 | -35.2% |

## 比較: regime（グリッド全点・非 WF・他の次元で平均。事前登録した全候補を表示）

| candidate | regime | trades | full_ret | full_pf | full_sharpe | A_sharpe | B_sharpe | max_dd |
|---|---|---|---|---|---|---|---|---|
| v2_d1_donchian | no_high_vol | 247 | -12.8% | 0.97 | -0.02 | -0.08 | -0.26 | -36.6% |
| v2_d1_donchian | none | 273 | -20.7% | 0.92 | -0.08 | -0.14 | -0.27 | -39.8% |
| v2_d1_donchian | trend_only | 257 | -16.2% | 0.94 | -0.05 | -0.12 | -0.05 | -36.4% |
| v2_h4_ema | no_high_vol | 971 | -6.5% | 0.94 | -0.11 | -0.12 | -0.28 | -17.4% |
| v2_h4_ema | none | 1097 | -1.1% | 0.97 | -0.04 | 0.02 | -0.31 | -16.9% |
| v2_h4_ema | trend_only | 903 | +0.1% | 0.97 | -0.02 | 0.04 | -0.35 | -16.0% |

## LOCK（V2・PAPER Forward 用）

| spec_id | status | params | sizing | locked_at | spec_hash |
|---|---|---|---|---|---|
| v2_d1_donchian | REJECTED | {"n": 100, "regime": "no_high_vol", "sizing": "risk_stop"} | risk_stop | 2026-09-25T13:17 | ac202f04df06 |
| v2_d1_tsmom | REJECTED | {"lookback": 252, "sizing": "vol_target"} | vol_target | 2026-09-25T13:17 | d0edd4216f33 |
| v2_h4_ema | REJECTED | {"adx_min": 20, "fast_slow": "20_100", "regime": "trend_only"} | risk_stop | 2026-09-25T13:17 | 5c35b7e9b450 |
| v2_trend_carry | CHALLENGER | {"mode": "composite", "sizing": "risk_stop"} | risk_stop | 2026-09-25T13:17 | e239210bb725 |
| v2_xpair_strength | REJECTED | {"lookback": 60, "sizing": "risk_stop", "top_k": 3} | risk_stop | 2026-09-25T13:17 | c6eeaa6cc6e6 |
| v2_session_breakout | REJECTED | {"session": "tokyo_london"} | risk_stop | 2026-09-25T13:17 | 427b10450f14 |
| v2_ml_d1_logit | REJECTED | {"th": 0.55} | risk_stop | 2026-09-25T13:17 | d3bf47a9d351 |

CHALLENGER でも自動で Champion にはならない。Champion 昇格は LOCK 後 PAPER Forward（3 か月・20 取引・プラス・乖離）合格が必須。

## データ品質: 政策金利近似表（旧）と FRED 市場金利（3 か月物）の差（2010〜、%ポイント）

```
ccy  months market_last  mean_diff_pp  mean_abs_diff_pp  max_abs_diff_pp
USD     202     2026-11        -0.109             0.135            1.225
EUR     193     2026-01        -0.190             0.223            1.176
JPY     203     2026-11        -0.188             0.189            1.353
GBP     193     2026-01        -0.116             0.154            1.140
AUD     203     2026-11        -0.182             0.212            1.330
NZD     203     2026-11        -0.181             0.188            0.750
CAD     203     2026-11         0.048             0.086            0.422
CHF     203     2026-11         0.034             0.066            0.353
```

## データ品質: Dukascopy と米連銀 H.10 正午レートの突き合わせ（日次）

  pair  days  median_abs_diff_pct  p99_abs_diff_pct  max_abs_diff_pct  days_gt_0_5pct  days_gt_1pct  worst_day
USDJPY  4238               0.0217            0.2985             1.156               9             1 2013-06-06
EURUSD  4238               0.0252            0.3170             0.884               9             0 2011-10-07
GBPUSD  4238               0.0253            0.3165             1.817              11             1 2020-03-18
AUDUSD  4238               0.0301            0.3763             1.172              20             3 2020-03-12
NZDUSD  4238               0.0359            0.3973             1.450              23             2 2011-08-05
USDCAD  4238               0.0247            0.2944             0.895               9             0 2020-03-12
USDCHF  4238               0.0273            0.3096             1.041               8             1 2011-10-07
