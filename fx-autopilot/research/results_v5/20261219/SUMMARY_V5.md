# FX AUTOPILOT V5 研究結果（2026-12-19 02:35 UTC、データ〜2026-12-18 21:00:00+00:00）

**PAPER / BACKTEST のみ。利益を保証しません。** 事前登録: `config/research_plan_v5.yaml`

> **検証汚染の申告**: 期間（2010〜2026）は V1〜V4 と同じで、設計者は既存 7 ペアの結果を見ている。新規 3 ペアの成績だけが 「設計に使っていないデータ」だが、同じ期間の同じ相場環境を共有している点に注意。最終判断は LOCK 後の PAPER Forward のみ。 NZD / CAD / CHF の政策金利は変更月ベースの近似表（fxap/swap.py）。

コスト: bid/ask 実効スプレッド（実測と原則固定の大きい方）+ スリッページ + 手数料 + スワップ（政策金利差, 1か月ラグ）+ 1本の執行遅延。
単位: 5 ペアのポートフォリオ（同一パラメータ）。WF: 拡張窓（2010〜Y-1 で選択 → Y 年）、2014〜2026（2026 は部分年）。

## 候補一覧（WF OOS 連結・コスト込み）

| candidate | status | n_trades | net_return | cagr | profit_factor | sharpe | sortino | max_drawdown | expectancy_jpy | cost_per_trade_jpy | cost_ratio | max_consecutive_losses | positive_year_ratio | max_single_year_share | ret_A | ret_B | stress_pf | positive_pairs | max_regime_share | dsr | param_changes | gate_fail |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v5_carry_trend_daily_10p | REJECTED | 291 | +10.1% | +0.7% | 1.38 | 0.22 | 0.30 | -10.1% | 415 | 45 | 0.16 | 26 | 54% | 29% | -1.2% | +11.4% | 1.06 | 4 | 94% | 0.74 | 1 | sharpe, positive_years, subperiod_not_positive, few_positive_pairs, single_regime_dependence, top5_trade_dependence, top1_trade_dependence |
| v5_carry_trend_weekly_10p | REJECTED | 157 | +2.7% | +0.2% | 1.20 | 0.09 | 0.12 | -8.8% | 289 | 35 | 0.36 | 13 | 62% | 30% | -3.6% | +6.5% | 0.84 | 3 | 40% | 0.57 | 1 | sharpe, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, top5_trade_dependence, top1_trade_dependence |

ret_A = 2014〜2021、ret_B = 2022〜2026（部分年）。max_single_year_share = プラス年の利益に占める最大年の割合（40% 超は単年依存）。

## 診断（報告のみ・ゲート外）: 少数トレードへの利益集中・スワップ依存・直近

| candidate | status | n_trades | diag_top1_share | diag_top5_share | diag_pnl_ex_top5 | diag_pf_ex_top5 | diag_swap_share | diag_ret_2024_2026 |
|---|---|---|---|---|---|---|---|---|
| v5_carry_trend_weekly_10p | REJECTED | 157 | 146% | 310% | -95,331 | 0.59 | 78% | +2.9% |
| v5_carry_trend_daily_10p | REJECTED | 291 | 109% | 196% | -115,838 | 0.64 | 43% | +4.1% |

上位 5 トレードを除くと赤字になる候補は、少数の大相場（例: 2022 年の円安）に依存している可能性が高い。

## 年別 Return（WF OOS）

| year | v5_carry_trend_weekly_10p | v5_carry_trend_daily_10p |
|---|---|---|
| 2014.0 | +1.4% | +3.7% |
| 2015.0 | -2.5% | -0.1% |
| 2016.0 | -0.9% | +1.9% |
| 2017.0 | -2.4% | -1.7% |
| 2018.0 | -1.0% | -2.9% |
| 2019.0 | +0.5% | -2.1% |
| 2020.0 | +0.4% | +0.4% |
| 2021.0 | +0.9% | -0.2% |
| 2022.0 | +2.8% | +5.1% |
| 2023.0 | +0.7% | +1.9% |
| 2024.0 | +3.9% | +5.8% |
| 2025.0 | -3.5% | -2.6% |
| 2026.0 | +2.6% | +1.0% |

## 年別 Profit Factor（WF OOS）

| year | v5_carry_trend_weekly_10p | v5_carry_trend_daily_10p |
|---|---|---|
| 2014.0 | 1.66 | 3.75 |
| 2015.0 | 0.52 | 0.76 |
| 2016.0 | 0.46 | 1.22 |
| 2017.0 | 0.27 | 0.76 |
| 2018.0 | 0.97 | 0.49 |
| 2019.0 | 0.58 | 0.11 |
| 2020.0 | 2.36 | 1.58 |
| 2021.0 | 117.95 | 15.61 |
| 2022.0 | 0.04 | 0.94 |
| 2023.0 | 0.65 | 0.34 |
| 2024.0 | 0.14 | 0.39 |
| 2025.0 | 0.82 | 0.82 |
| 2026.0 | 3.16 | 0.99 |

## 通貨ペア別（WF OOS）

| candidate | pair | trades | pnl_jpy | profit_factor | win_rate | avg_cost_jpy | swap_jpy |
|---|---|---|---|---|---|---|---|
| v5_carry_trend_weekly_10p | AUDJPY | 14 | -11,616 | 0.53 | 29% | 40 | +9,292 |
| v5_carry_trend_weekly_10p | AUDUSD | 27 | -7,175 | 0.72 | 37% | 42 | -1,925 |
| v5_carry_trend_weekly_10p | EURJPY | 12 | +15,257 | 2.32 | 50% | 26 | +424 |
| v5_carry_trend_weekly_10p | EURUSD | 15 | +65,467 | 5.08 | 53% | 22 | +1,437 |
| v5_carry_trend_weekly_10p | GBPJPY | 5 | -20,614 | 0.00 | 0% | 37 | +228 |
| v5_carry_trend_weekly_10p | GBPUSD | 9 | -14,450 | 0.03 | 22% | 40 | -895 |
| v5_carry_trend_weekly_10p | NZDUSD | 15 | -6,900 | 0.66 | 40% | 49 | -47 |
| v5_carry_trend_weekly_10p | USDCAD | 29 | -14,613 | 0.64 | 28% | 38 | -1,738 |
| v5_carry_trend_weekly_10p | USDCHF | 16 | -17,451 | 0.38 | 31% | 35 | +11,739 |
| v5_carry_trend_weekly_10p | USDJPY | 15 | +57,527 | 2.90 | 20% | 16 | +17,144 |
| v5_carry_trend_daily_10p | AUDJPY | 20 | -10,721 | 0.56 | 25% | 42 | +7,077 |
| v5_carry_trend_daily_10p | AUDUSD | 40 | +2,363 | 1.08 | 35% | 46 | -1,537 |
| v5_carry_trend_daily_10p | EURJPY | 25 | +4,978 | 1.24 | 24% | 32 | +242 |
| v5_carry_trend_daily_10p | EURUSD | 27 | +85,404 | 4.56 | 56% | 22 | +96 |
| v5_carry_trend_daily_10p | GBPJPY | 9 | -4,699 | 0.72 | 11% | 53 | +5,646 |
| v5_carry_trend_daily_10p | GBPUSD | 28 | -22,355 | 0.42 | 25% | 43 | -4,133 |
| v5_carry_trend_daily_10p | NZDUSD | 27 | -21,660 | 0.46 | 15% | 77 | -22 |
| v5_carry_trend_daily_10p | USDCAD | 52 | -6,910 | 0.84 | 38% | 46 | -1,919 |
| v5_carry_trend_daily_10p | USDCHF | 30 | -19,927 | 0.49 | 27% | 65 | +10,311 |
| v5_carry_trend_daily_10p | USDJPY | 33 | +114,409 | 3.56 | 24% | 25 | +35,974 |

## レジーム別（WF OOS、エントリー時点の 4H レジーム / 月次の方向・ボラ）

| candidate | dimension | state | trades | pnl_jpy | win_rate | profit_factor |
|---|---|---|---|---|---|---|
| v5_carry_trend_weekly_10p | regime4h | HIGH_VOL | 8 | +18,309 | 38% | 3.87 |
| v5_carry_trend_weekly_10p | regime4h | NEUTRAL | 27 | +7,232 | 37% | 1.22 |
| v5_carry_trend_weekly_10p | regime4h | RANGE | 49 | +16,142 | 29% | 1.17 |
| v5_carry_trend_weekly_10p | regime4h | TREND | 73 | +3,750 | 34% | 1.04 |
| v5_carry_trend_weekly_10p | month_dir | DOWN | 34 | +18,404 | 47% | 1.43 |
| v5_carry_trend_weekly_10p | month_dir | FLAT | 86 | +35,490 | 27% | 1.26 |
| v5_carry_trend_weekly_10p | month_dir | UP | 37 | -8,461 | 35% | 0.84 |
| v5_carry_trend_weekly_10p | month_vol | HIGH_VOL | 42 | -9,354 | 33% | 0.85 |
| v5_carry_trend_weekly_10p | month_vol | LOW_VOL | 115 | +54,787 | 33% | 1.32 |
| v5_carry_trend_daily_10p | regime4h | HIGH_VOL | 18 | +11,923 | 39% | 2.15 |
| v5_carry_trend_daily_10p | regime4h | NEUTRAL | 75 | +189,129 | 33% | 3.74 |
| v5_carry_trend_daily_10p | regime4h | RANGE | 67 | -36,950 | 31% | 0.53 |
| v5_carry_trend_daily_10p | regime4h | TREND | 131 | -43,221 | 27% | 0.74 |
| v5_carry_trend_daily_10p | month_dir | DOWN | 58 | -22,755 | 36% | 0.70 |
| v5_carry_trend_daily_10p | month_dir | FLAT | 168 | +22,447 | 26% | 1.13 |
| v5_carry_trend_daily_10p | month_dir | UP | 65 | +121,189 | 37% | 2.66 |
| v5_carry_trend_daily_10p | month_vol | HIGH_VOL | 80 | -3,881 | 30% | 0.95 |
| v5_carry_trend_daily_10p | month_vol | LOW_VOL | 211 | +124,762 | 30% | 1.53 |

## LOCK（V2・PAPER Forward 用）

| spec_id | status | params | sizing | locked_at | spec_hash |
|---|---|---|---|---|---|
| v5_carry_trend_weekly_10p | REJECTED | {"sizing": "risk_stop"} | risk_stop | 2026-09-26T03:39 | 0a4be932bd57 |
| v5_carry_trend_daily_10p | REJECTED | {"threshold": 0.5} | risk_stop | 2026-09-26T03:39 | 28d7511bea23 |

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
