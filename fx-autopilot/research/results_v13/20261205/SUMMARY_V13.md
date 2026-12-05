# FX AUTOPILOT V13 研究結果（2026-12-05 04:43 UTC、データ〜2026-12-04 21:00:00+00:00）

**PAPER / BACKTEST のみ。利益を保証しません。** 事前登録: `config/research_plan_v13.yaml`

> **検証汚染の申告**: 期間・コスト・ゲートは既出。設計者は V1〜V12 の結果（キャリー系が 2022〜24 の円安に依存）を知っている。 2022〜24 は米国の利上げ・日本の据え置きで、金利モメンタムもドル買い・円売りになるため同じ相場への依存が出る可能性がある。 パラメータは閾値 2 通りのみ（6 か月は登録時に固定）。DSR は V1 からの累積試行数で補正。最終判断は LOCK 後の PAPER Forward。

コスト: bid/ask 実効スプレッド（実測と原則固定の大きい方）+ スリッページ + 手数料 + スワップ（政策金利差, 1か月ラグ）+ 1本の執行遅延。
単位: 5 ペアのポートフォリオ（同一パラメータ）。WF: 拡張窓（2010〜Y-1 で選択 → Y 年）、2014〜2026（2026 は部分年）。

## 候補一覧（WF OOS 連結・コスト込み）

| candidate | status | n_trades | net_return | cagr | profit_factor | sharpe | sortino | max_drawdown | expectancy_jpy | cost_per_trade_jpy | cost_ratio | max_consecutive_losses | positive_year_ratio | max_single_year_share | ret_A | ret_B | stress_pf | positive_pairs | max_regime_share | dsr | param_changes | gate_fail |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v13_carry_ratemom | REJECTED | 107 | -9.4% | -0.8% | 0.94 | -0.11 | -0.15 | -28.2% | -302 | 84 | — | 9 | 46% | 34% | -14.2% | +5.6% | 0.81 | 7 | 94% | 0.11 | 2 | profit_factor, sharpe, positive_years, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence |
| v13_ratemom | REJECTED | 153 | -22.9% | -2.0% | 0.74 | -0.28 | -0.39 | -32.0% | -1,520 | 78 | — | 12 | 46% | 31% | -10.5% | -13.9% | 0.65 | 3 | 100% | 0.03 | 2 | profit_factor, sharpe, positive_years, max_drawdown, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence |

ret_A = 2014〜2021、ret_B = 2022〜2026（部分年）。max_single_year_share = プラス年の利益に占める最大年の割合（40% 超は単年依存）。

## 診断（報告のみ・ゲート外）: 少数トレードへの利益集中・スワップ依存・直近

| candidate | status | n_trades | diag_top1_share | diag_top5_share | diag_pnl_ex_top5 | diag_pf_ex_top5 | diag_swap_share | diag_ret_2024_2026 |
|---|---|---|---|---|---|---|---|---|
| v13_ratemom | REJECTED | 153 | — | — | -407,522 | 0.55 | — | -9.6% |
| v13_carry_ratemom | REJECTED | 107 | — | — | -224,041 | 0.60 | — | +6.3% |

上位 5 トレードを除くと赤字になる候補は、少数の大相場（例: 2022 年の円安）に依存している可能性が高い。

## 年別 Return（WF OOS）

| year | v13_ratemom | v13_carry_ratemom |
|---|---|---|
| 2014.0 | -1.6% | -1.6% |
| 2015.0 | +5.5% | -3.0% |
| 2016.0 | -5.5% | -4.6% |
| 2017.0 | -13.5% | -12.8% |
| 2018.0 | +7.0% | +3.4% |
| 2019.0 | +2.9% | +0.4% |
| 2020.0 | +3.4% | +4.6% |
| 2021.0 | -7.3% | -0.5% |
| 2022.0 | -6.9% | -4.6% |
| 2023.0 | +2.3% | +4.1% |
| 2024.0 | -1.1% | +6.8% |
| 2025.0 | -9.7% | -1.3% |
| 2026.0 | +1.1% | +0.8% |

## 年別 Profit Factor（WF OOS）

| year | v13_ratemom | v13_carry_ratemom |
|---|---|---|
| 2014.0 | 2.38 | 0.32 |
| 2015.0 | 0.79 | 0.32 |
| 2016.0 | 0.32 | 0.14 |
| 2017.0 | 0.00 | 0.09 |
| 2018.0 | 4.35 | 4.37 |
| 2019.0 | 0.65 | 0.89 |
| 2020.0 | 2.94 | 4.13 |
| 2021.0 | 0.25 | 0.72 |
| 2022.0 | 1.30 | 1.84 |
| 2023.0 | 0.35 | 0.65 |
| 2024.0 | 0.46 | 1.72 |
| 2025.0 | 0.12 | 0.25 |
| 2026.0 | 1.69 | 1.73 |

## 通貨ペア別（WF OOS）

| candidate | pair | trades | pnl_jpy | profit_factor | win_rate | avg_cost_jpy | swap_jpy |
|---|---|---|---|---|---|---|---|
| v13_ratemom | AUDJPY | 9 | -26,701 | 0.60 | 22% | 75 | -4,769 |
| v13_ratemom | AUDUSD | 15 | +28,499 | 1.40 | 47% | 109 | -14,907 |
| v13_ratemom | EURJPY | 9 | -135 | 1.00 | 33% | 63 | -2,930 |
| v13_ratemom | EURUSD | 22 | +10,252 | 1.08 | 32% | 46 | -15,227 |
| v13_ratemom | GBPJPY | 13 | -45,926 | 0.45 | 23% | 86 | -4,093 |
| v13_ratemom | GBPUSD | 19 | -39,780 | 0.65 | 37% | 50 | -9,066 |
| v13_ratemom | NZDUSD | 15 | -67,754 | 0.31 | 27% | 128 | -4,057 |
| v13_ratemom | USDCAD | 22 | -72,735 | 0.37 | 32% | 89 | -8,209 |
| v13_ratemom | USDCHF | 14 | +16,118 | 1.24 | 36% | 116 | -15,123 |
| v13_ratemom | USDJPY | 15 | -34,400 | 0.68 | 33% | 31 | -5,030 |
| v13_carry_ratemom | AUDJPY | 16 | -76,043 | 0.36 | 12% | 69 | +11,811 |
| v13_carry_ratemom | AUDUSD | 16 | +16,264 | 1.27 | 44% | 95 | -4,218 |
| v13_carry_ratemom | EURJPY | 3 | +7,821 | 1.39 | 33% | 93 | +4,051 |
| v13_carry_ratemom | EURUSD | 13 | +18,334 | 1.31 | 46% | 33 | +8,564 |
| v13_carry_ratemom | GBPJPY | 5 | +10,206 | 1.40 | 20% | 61 | +8,476 |
| v13_carry_ratemom | GBPUSD | 9 | +5,990 | 1.11 | 33% | 44 | +367 |
| v13_carry_ratemom | NZDUSD | 9 | -37,120 | 0.46 | 33% | 120 | +143 |
| v13_carry_ratemom | USDCAD | 15 | -13,267 | 0.75 | 53% | 112 | -3,425 |
| v13_carry_ratemom | USDCHF | 15 | +26,062 | 1.45 | 47% | 135 | +26,884 |
| v13_carry_ratemom | USDJPY | 6 | +9,392 | 1.28 | 50% | 33 | +8,939 |

## レジーム別（WF OOS、エントリー時点の 4H レジーム / 月次の方向・ボラ）

| candidate | dimension | state | trades | pnl_jpy | win_rate | profit_factor |
|---|---|---|---|---|---|---|
| v13_ratemom | regime4h | HIGH_VOL | 17 | +22,072 | 35% | 1.23 |
| v13_ratemom | regime4h | NEUTRAL | 48 | -137,619 | 29% | 0.57 |
| v13_ratemom | regime4h | RANGE | 60 | -86,881 | 33% | 0.74 |
| v13_ratemom | regime4h | TREND | 64 | -48,249 | 41% | 0.86 |
| v13_ratemom | month_dir | DOWN | 47 | -49,526 | 34% | 0.83 |
| v13_ratemom | month_dir | FLAT | 100 | -206,349 | 33% | 0.64 |
| v13_ratemom | month_dir | UP | 42 | +5,197 | 40% | 1.02 |
| v13_ratemom | month_vol | HIGH_VOL | 65 | -118,220 | 38% | 0.68 |
| v13_ratemom | month_vol | LOW_VOL | 124 | -132,458 | 33% | 0.82 |
| v13_carry_ratemom | regime4h | HIGH_VOL | 18 | +151,146 | 50% | 2.66 |
| v13_carry_ratemom | regime4h | NEUTRAL | 42 | -34,014 | 40% | 0.84 |
| v13_carry_ratemom | regime4h | RANGE | 42 | +9,878 | 43% | 1.05 |
| v13_carry_ratemom | regime4h | TREND | 63 | -143,439 | 32% | 0.57 |
| v13_carry_ratemom | month_dir | DOWN | 37 | -11,980 | 30% | 0.95 |
| v13_carry_ratemom | month_dir | FLAT | 79 | +6,429 | 41% | 1.02 |
| v13_carry_ratemom | month_dir | UP | 49 | -10,877 | 43% | 0.95 |
| v13_carry_ratemom | month_vol | HIGH_VOL | 60 | -24,735 | 35% | 0.93 |
| v13_carry_ratemom | month_vol | LOW_VOL | 105 | +8,305 | 41% | 1.02 |

## LOCK（V2・PAPER Forward 用）

| spec_id | status | params | sizing | locked_at | spec_hash |
|---|---|---|---|---|---|
| v13_ratemom | REJECTED | {"threshold": 0.5} | vol_target | 2026-09-26T09:49 | 46b7a171be92 |
| v13_carry_ratemom | REJECTED | {"threshold": 1.0} | vol_target | 2026-09-26T09:49 | 820965d2eb31 |

CHALLENGER でも自動で Champion にはならない。Champion 昇格は LOCK 後 PAPER Forward（3 か月・20 取引・プラス・乖離）合格が必須。

## データ品質: 政策金利近似表（旧）と FRED 市場金利（3 か月物）の差（2010〜、%ポイント）

```
ccy  months market_last  mean_diff_pp  mean_abs_diff_pp  max_abs_diff_pp
USD     201     2026-10        -0.107             0.133            1.225
EUR     193     2026-01        -0.190             0.223            1.176
JPY     201     2026-09        -0.177             0.178            1.181
GBP     193     2026-01        -0.116             0.154            1.140
AUD     202     2026-10        -0.176             0.207            1.200
NZD     202     2026-10        -0.178             0.186            0.750
CAD     202     2026-10         0.050             0.084            0.422
CHF     202     2026-10         0.034             0.066            0.353
```

## データ品質: Dukascopy と米連銀 H.10 正午レートの突き合わせ（日次）

  pair  days  median_abs_diff_pct  p99_abs_diff_pct  max_abs_diff_pct  days_gt_0_5pct  days_gt_1pct  worst_day
USDJPY  4225               0.0219            0.2986             1.156               9             1 2013-06-06
EURUSD  4225               0.0254            0.3171             0.884               9             0 2011-10-07
GBPUSD  4225               0.0255            0.3171             1.817              11             1 2020-03-18
AUDUSD  4225               0.0303            0.3765             1.172              20             3 2020-03-12
NZDUSD  4225               0.0361            0.3990             1.450              23             2 2011-08-05
USDCAD  4225               0.0248            0.2944             0.895               9             0 2020-03-12
USDCHF  4225               0.0276            0.3098             1.041               8             1 2011-10-07
