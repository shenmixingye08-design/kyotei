# FX AUTOPILOT V8 研究結果（2026-12-12 13:00 UTC、データ〜2026-12-11 21:00:00+00:00）

**PAPER / BACKTEST のみ。利益を保証しません。** 事前登録: `config/research_plan_v8.yaml`

> **検証汚染の申告**: 期間・コスト・ゲートは既出。設計者は V2〜V7 の結果（2022 年の円安・ドル高で利益が集中）を知っている。 ドル・キャリーは 2022 年にドル買い（米金利 > 外国平均）になる規則なので、同じ相場への依存が出る可能性がある。 規則は論文どおりで調整パラメータはない（グリッド 1 通り × 2 候補）。最終判断は LOCK 後の PAPER Forward。

コスト: bid/ask 実効スプレッド（実測と原則固定の大きい方）+ スリッページ + 手数料 + スワップ（政策金利差, 1か月ラグ）+ 1本の執行遅延。
単位: 5 ペアのポートフォリオ（同一パラメータ）。WF: 拡張窓（2010〜Y-1 で選択 → Y 年）、2014〜2026（2026 は部分年）。

## 候補一覧（WF OOS 連結・コスト込み）

| candidate | status | n_trades | net_return | cagr | profit_factor | sharpe | sortino | max_drawdown | expectancy_jpy | cost_per_trade_jpy | cost_ratio | max_consecutive_losses | positive_year_ratio | max_single_year_share | ret_A | ret_B | stress_pf | positive_pairs | max_regime_share | dsr | param_changes | gate_fail |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v8_dollar_carry | REJECTED | 44 | +3.5% | +0.3% | 2.18 | 0.08 | 0.11 | -17.3% | 3,263 | 28 | 0.01 | 11 | 46% | 25% | -11.2% | +16.5% | 1.42 | 5 | 59% | 0.18 | 1 | trades, sharpe, positive_years, subperiod_not_positive, deflated_sharpe, top5_trade_dependence, top1_trade_dependence |
| v8_dollar_carry_trend | REJECTED | 125 | -3.2% | -0.3% | 0.92 | -0.04 | -0.05 | -21.2% | -165 | 53 | — | 20 | 46% | 42% | -5.4% | +2.2% | 0.74 | 3 | 100% | 0.10 | 1 | profit_factor, sharpe, positive_years, single_year_dependence, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence |

ret_A = 2014〜2021、ret_B = 2022〜2026（部分年）。max_single_year_share = プラス年の利益に占める最大年の割合（40% 超は単年依存）。

## 診断（報告のみ・ゲート外）: 少数トレードへの利益集中・スワップ依存・直近

| candidate | status | n_trades | diag_top1_share | diag_top5_share | diag_pnl_ex_top5 | diag_pf_ex_top5 | diag_swap_share | diag_ret_2024_2026 |
|---|---|---|---|---|---|---|---|---|
| v8_dollar_carry | REJECTED | 44 | 54% | 135% | -49,601 | 0.59 | 8% | +8.7% |
| v8_dollar_carry_trend | REJECTED | 125 | — | — | -115,189 | 0.55 | — | -3.2% |

上位 5 トレードを除くと赤字になる候補は、少数の大相場（例: 2022 年の円安）に依存している可能性が高い。

## 年別 Return（WF OOS）

| year | v8_dollar_carry | v8_dollar_carry_trend |
|---|---|---|
| 2014.0 | -7.5% | -3.0% |
| 2015.0 | -6.0% | +0.0% |
| 2016.0 | +7.5% | +4.7% |
| 2017.0 | -6.9% | -3.3% |
| 2018.0 | +5.4% | +1.0% |
| 2019.0 | -0.6% | -1.4% |
| 2020.0 | -5.9% | -3.7% |
| 2021.0 | +3.4% | +0.5% |
| 2022.0 | +7.8% | +7.9% |
| 2023.0 | -0.6% | -2.1% |
| 2024.0 | +10.0% | +1.7% |
| 2025.0 | -7.1% | -7.7% |
| 2026.0 | +6.4% | +3.2% |

## 年別 Profit Factor（WF OOS）

| year | v8_dollar_carry | v8_dollar_carry_trend |
|---|---|---|
| 2014.0 | 0.00 | 0.32 |
| 2015.0 | 1.47 | — |
| 2016.0 | 6.12 | 2.31 |
| 2017.0 | 0.00 | — |
| 2018.0 | 28.18 | 1.09 |
| 2019.0 | — | 1.05 |
| 2020.0 | 0.00 | 0.03 |
| 2021.0 | — | 12.30 |
| 2023.0 | 0.00 | 0.38 |
| 2024.0 | 0.00 | 0.13 |
| 2025.0 | 0.00 | 0.05 |
| 2026.0 | 5.77 | 2.30 |

## 通貨ペア別（WF OOS）

| candidate | pair | trades | pnl_jpy | profit_factor | win_rate | avg_cost_jpy | swap_jpy |
|---|---|---|---|---|---|---|---|
| v8_dollar_carry | AUDUSD | 6 | +23,561 | 2.30 | 33% | 29 | -8,918 |
| v8_dollar_carry | EURUSD | 7 | +21,027 | 2.12 | 29% | 15 | +7,321 |
| v8_dollar_carry | GBPUSD | 4 | -3,047 | 0.78 | 25% | 23 | -8,441 |
| v8_dollar_carry | NZDUSD | 2 | +34,002 | — | 100% | 41 | -6,341 |
| v8_dollar_carry | USDCAD | 10 | -9,248 | 0.74 | 20% | 32 | -5,254 |
| v8_dollar_carry | USDCHF | 9 | +2,206 | 1.13 | 22% | 40 | +17,784 |
| v8_dollar_carry | USDJPY | 6 | +75,070 | 5.25 | 33% | 17 | +15,565 |
| v8_dollar_carry_trend | AUDUSD | 19 | +3,429 | 1.11 | 47% | 59 | -3,514 |
| v8_dollar_carry_trend | EURUSD | 17 | -4,186 | 0.88 | 35% | 23 | +4,166 |
| v8_dollar_carry_trend | GBPUSD | 15 | -2,255 | 0.94 | 40% | 33 | -3,625 |
| v8_dollar_carry_trend | NZDUSD | 18 | +1,626 | 1.06 | 44% | 85 | -4,278 |
| v8_dollar_carry_trend | USDCAD | 18 | -9,662 | 0.71 | 50% | 52 | -3,309 |
| v8_dollar_carry_trend | USDCHF | 20 | -26,215 | 0.45 | 20% | 85 | +10,660 |
| v8_dollar_carry_trend | USDJPY | 18 | +16,640 | 1.37 | 44% | 24 | +5,015 |

## レジーム別（WF OOS、エントリー時点の 4H レジーム / 月次の方向・ボラ）

| candidate | dimension | state | trades | pnl_jpy | win_rate | profit_factor |
|---|---|---|---|---|---|---|
| v8_dollar_carry | regime4h | HIGH_VOL | 10 | +66,304 | 40% | 3.68 |
| v8_dollar_carry | regime4h | NEUTRAL | 9 | -14,868 | 11% | 0.50 |
| v8_dollar_carry | regime4h | RANGE | 10 | -1,384 | 30% | 0.95 |
| v8_dollar_carry | regime4h | TREND | 15 | +93,519 | 33% | 3.46 |
| v8_dollar_carry | month_dir | DOWN | 10 | +32,882 | 30% | 2.46 |
| v8_dollar_carry | month_dir | FLAT | 23 | +61,019 | 35% | 1.91 |
| v8_dollar_carry | month_dir | UP | 11 | +49,670 | 18% | 2.53 |
| v8_dollar_carry | month_vol | HIGH_VOL | 20 | -7,480 | 25% | 0.87 |
| v8_dollar_carry | month_vol | LOW_VOL | 24 | +151,052 | 33% | 3.43 |
| v8_dollar_carry_trend | regime4h | HIGH_VOL | 4 | -2,655 | 25% | 0.78 |
| v8_dollar_carry_trend | regime4h | NEUTRAL | 40 | -34,762 | 40% | 0.61 |
| v8_dollar_carry_trend | regime4h | RANGE | 36 | +56,037 | 47% | 1.94 |
| v8_dollar_carry_trend | regime4h | TREND | 45 | -39,242 | 36% | 0.58 |
| v8_dollar_carry_trend | month_dir | DOWN | 26 | +13,805 | 42% | 1.27 |
| v8_dollar_carry_trend | month_dir | FLAT | 78 | -49,970 | 36% | 0.70 |
| v8_dollar_carry_trend | month_dir | UP | 21 | +15,542 | 52% | 1.41 |
| v8_dollar_carry_trend | month_vol | HIGH_VOL | 24 | -18,411 | 42% | 0.63 |
| v8_dollar_carry_trend | month_vol | LOW_VOL | 101 | -2,212 | 40% | 0.99 |

## LOCK（V2・PAPER Forward 用）

| spec_id | status | params | sizing | locked_at | spec_hash |
|---|---|---|---|---|---|
| v8_dollar_carry | REJECTED | {"rule": "carry"} | vol_target | 2026-09-26T07:33 | 6118da3a2a7b |
| v8_dollar_carry_trend | REJECTED | {"rule": "carry_and_trend"} | vol_target | 2026-09-26T07:33 | 159d7b75c555 |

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
USDJPY  4233               0.0218            0.2985             1.156               9             1 2013-06-06
EURUSD  4233               0.0252            0.3171             0.884               9             0 2011-10-07
GBPUSD  4233               0.0253            0.3167             1.817              11             1 2020-03-18
AUDUSD  4233               0.0301            0.3764             1.172              20             3 2020-03-12
NZDUSD  4233               0.0360            0.3979             1.450              23             2 2011-08-05
USDCAD  4233               0.0247            0.2944             0.895               9             0 2020-03-12
USDCHF  4233               0.0274            0.3097             1.041               8             1 2011-10-07
