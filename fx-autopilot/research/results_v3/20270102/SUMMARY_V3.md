# FX AUTOPILOT V3 研究結果（2027-01-02 03:42 UTC、データ〜2026-12-31 21:00:00+00:00）

**PAPER / BACKTEST のみ。利益を保証しません。** 事前登録: `config/research_plan_v3.yaml`

> **検証汚染の申告**: 設計者は v1 と V2 の 2010〜2026 の結果（v2_trend_carry の composite だけが事前登録ゲートを通り、 利益が USDJPY と少数の大きなトレードに集中していたこと）を見たうえで V3 を設計している。 よって V3 の Walk-Forward 成績は「汚染あり」。新規ペア（AUDJPY / GBPJPY）は V1/V2 の設計に使っていないが、期間は同じ。 V3 の最終判断は LOCK 後の PAPER Forward のみ。V2 の LOCK（v2_trend_carry など）は変更しない。

コスト: bid/ask 実効スプレッド（実測と原則固定の大きい方）+ スリッページ + 手数料 + スワップ（政策金利差, 1か月ラグ）+ 1本の執行遅延。
単位: 5 ペアのポートフォリオ（同一パラメータ）。WF: 拡張窓（2010〜Y-1 で選択 → Y 年）、2014〜2026（2026 は部分年）。

## 候補一覧（WF OOS 連結・コスト込み）

| candidate | status | n_trades | net_return | cagr | profit_factor | sharpe | sortino | max_drawdown | expectancy_jpy | cost_per_trade_jpy | cost_ratio | max_consecutive_losses | positive_year_ratio | max_single_year_share | ret_A | ret_B | stress_pf | positive_pairs | max_regime_share | dsr | param_changes | gate_fail |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v3_carry_trend_7p | REJECTED | 129 | +32.3% | +2.2% | 3.12 | 0.58 | 0.81 | -8.3% | 2,752 | 32 | 0.01 | 7 | 85% | 22% | +8.0% | +22.6% | 2.02 | 7 | 46% | 0.81 | 1 | top1_trade_dependence |
| v3_carry_trend_xs | REJECTED | 182 | +53.4% | +3.3% | 1.90 | 0.52 | 0.76 | -13.3% | 3,478 | 92 | 0.03 | 9 | 69% | 29% | +29.4% | +18.5% | 1.68 | 5 | 61% | 0.73 | 3 | top5_trade_dependence, top1_trade_dependence |
| v3_carry_only | REJECTED | 28 | +51.6% | +3.3% | 5.73 | 0.42 | 0.58 | -18.8% | 19,909 | 45 | 0.00 | 14 | 62% | 34% | -4.5% | +58.7% | 3.94 | 6 | 86% | 0.63 | 2 | trades, subperiod_not_positive, single_regime_dependence, top5_trade_dependence, top1_trade_dependence |
| v3_carry_trend_mh | REJECTED | 203 | +17.3% | +1.2% | 2.01 | 0.39 | 0.53 | -8.7% | 1,089 | 28 | 0.03 | 10 | 69% | 22% | +0.2% | +17.1% | 1.29 | 5 | 44% | 0.58 | 3 | sharpe, top5_trade_dependence, top1_trade_dependence |

ret_A = 2014〜2021、ret_B = 2022〜2026（部分年）。max_single_year_share = プラス年の利益に占める最大年の割合（40% 超は単年依存）。

## 診断（報告のみ・ゲート外）: 少数トレードへの利益集中・スワップ依存・直近

| candidate | status | n_trades | diag_top1_share | diag_top5_share | diag_pnl_ex_top5 | diag_pf_ex_top5 | diag_swap_share | diag_ret_2024_2026 |
|---|---|---|---|---|---|---|---|---|
| v3_carry_trend_xs | REJECTED | 182 | 65% | 118% | -115,108 | 0.84 | 1% | +9.2% |
| v3_carry_trend_mh | REJECTED | 203 | 61% | 105% | -11,033 | 0.95 | 27% | +8.8% |
| v3_carry_trend_7p | REJECTED | 129 | 38% | 89% | +39,388 | 1.23 | 18% | +12.7% |
| v3_carry_only | REJECTED | 28 | 55% | 117% | -94,805 | 0.20 | 34% | +30.7% |

上位 5 トレードを除くと赤字になる候補は、少数の大相場（例: 2022 年の円安）に依存している可能性が高い。

## 年別 Return（WF OOS）

| year | v3_carry_trend_xs | v3_carry_trend_mh | v3_carry_trend_7p | v3_carry_only |
|---|---|---|---|---|
| 2014.0 | +14.4% | +0.7% | +4.3% | -0.2% |
| 2015.0 | +10.5% | +1.0% | +0.8% | -2.0% |
| 2016.0 | +4.0% | -0.3% | +1.4% | -0.4% |
| 2017.0 | -0.9% | -1.8% | -0.1% | -3.5% |
| 2018.0 | -1.9% | -1.5% | -1.3% | +3.5% |
| 2019.0 | -1.3% | +0.5% | +0.5% | +0.1% |
| 2020.0 | -1.0% | +1.7% | +0.7% | -6.2% |
| 2021.0 | +3.6% | -0.0% | +1.4% | +4.6% |
| 2022.0 | +4.3% | +3.2% | +3.4% | +6.6% |
| 2023.0 | +4.1% | +4.3% | +5.2% | +13.9% |
| 2024.0 | +5.2% | +4.2% | +6.5% | +19.6% |
| 2025.0 | +1.4% | +2.6% | +0.8% | +4.0% |
| 2026.0 | +2.3% | +1.7% | +4.9% | +5.1% |

## 年別 Profit Factor（WF OOS）

| year | v3_carry_trend_xs | v3_carry_trend_mh | v3_carry_trend_7p | v3_carry_only |
|---|---|---|---|---|
| 2014.0 | 5.87 | 1.56 | 5.21 | 0.00 |
| 2015.0 | 1.51 | 1.17 | 0.61 | 0.55 |
| 2016.0 | 0.26 | 0.94 | 0.81 | 0.00 |
| 2017.0 | 0.47 | 0.57 | 2.27 | 0.00 |
| 2018.0 | 0.72 | 0.63 | 0.86 | 9.62 |
| 2019.0 | 0.14 | 0.05 | 0.46 | — |
| 2020.0 | 1.45 | 6.27 | 2.73 | — |
| 2021.0 | 2.63 | 15.97 | — | — |
| 2022.0 | 0.93 | 0.28 | 0.57 | 29.83 |
| 2023.0 | 48.34 | 26.32 | 192.90 | — |
| 2024.0 | 1.97 | 0.07 | 0.00 | 0.00 |
| 2025.0 | 2.95 | 6.39 | 1.42 | — |
| 2026.0 | 2.22 | 2.02 | — | — |

## 通貨ペア別（WF OOS）

| candidate | pair | trades | pnl_jpy | profit_factor | win_rate | avg_cost_jpy | swap_jpy |
|---|---|---|---|---|---|---|---|
| v3_carry_trend_xs | AUDJPY | 29 | +21,809 | 1.21 | 41% | 108 | +15,015 |
| v3_carry_trend_xs | AUDUSD | 33 | -59,296 | 0.50 | 45% | 100 | -380 |
| v3_carry_trend_xs | EURJPY | 30 | +22,443 | 1.27 | 27% | 64 | +1,350 |
| v3_carry_trend_xs | EURUSD | 20 | +502,791 | 16.11 | 65% | 78 | -13,225 |
| v3_carry_trend_xs | GBPJPY | 21 | +106,289 | 1.67 | 33% | 162 | +8,573 |
| v3_carry_trend_xs | GBPUSD | 26 | +65,487 | 1.93 | 46% | 74 | -11,003 |
| v3_carry_trend_xs | USDJPY | 23 | -26,513 | 0.80 | 35% | 64 | +8,961 |
| v3_carry_trend_mh | AUDJPY | 38 | +357 | 1.01 | 39% | 36 | +11,041 |
| v3_carry_trend_mh | AUDUSD | 39 | -2,522 | 0.93 | 28% | 38 | -1,656 |
| v3_carry_trend_mh | EURJPY | 26 | +26,685 | 1.84 | 35% | 24 | +5,004 |
| v3_carry_trend_mh | EURUSD | 30 | +43,749 | 2.91 | 47% | 18 | +561 |
| v3_carry_trend_mh | GBPJPY | 15 | -5,604 | 0.80 | 27% | 37 | +10,370 |
| v3_carry_trend_mh | GBPUSD | 27 | +7,399 | 1.29 | 48% | 25 | -2,957 |
| v3_carry_trend_mh | USDJPY | 28 | +151,081 | 6.44 | 46% | 17 | +37,237 |
| v3_carry_trend_7p | AUDJPY | 18 | +4,079 | 1.18 | 44% | 45 | +10,333 |
| v3_carry_trend_7p | AUDUSD | 25 | +8,597 | 1.31 | 40% | 38 | -1,719 |
| v3_carry_trend_7p | EURJPY | 16 | +25,094 | 2.28 | 50% | 27 | +4,445 |
| v3_carry_trend_7p | EURUSD | 21 | +110,503 | 4.87 | 43% | 24 | +653 |
| v3_carry_trend_7p | GBPJPY | 12 | +34,441 | 2.35 | 25% | 50 | +19,593 |
| v3_carry_trend_7p | GBPUSD | 15 | +22,156 | 2.91 | 60% | 31 | -3,982 |
| v3_carry_trend_7p | USDJPY | 22 | +150,098 | 5.70 | 27% | 19 | +35,680 |
| v3_carry_only | AUDJPY | 2 | -23,160 | 0.00 | 0% | 54 | +4,287 |
| v3_carry_only | AUDUSD | 6 | +3,892 | 1.23 | 33% | 49 | +965 |
| v3_carry_only | EURJPY | 1 | +45,491 | — | 100% | 59 | +4,700 |
| v3_carry_only | EURUSD | 5 | +126,118 | 8.50 | 20% | 17 | +30,796 |
| v3_carry_only | GBPJPY | 1 | +308,779 | — | 100% | 108 | +95,091 |
| v3_carry_only | GBPUSD | 4 | +42,814 | 4.22 | 25% | 47 | +1,749 |
| v3_carry_only | USDJPY | 9 | +53,513 | 2.13 | 22% | 47 | +50,643 |

## レジーム別（WF OOS、エントリー時点の 4H レジーム / 月次の方向・ボラ）

| candidate | dimension | state | trades | pnl_jpy | win_rate | profit_factor |
|---|---|---|---|---|---|---|
| v3_carry_trend_xs | regime4h | HIGH_VOL | 14 | +62,429 | 64% | 2.49 |
| v3_carry_trend_xs | regime4h | NEUTRAL | 67 | +272,762 | 37% | 2.14 |
| v3_carry_trend_xs | regime4h | RANGE | 67 | +104,709 | 45% | 1.35 |
| v3_carry_trend_xs | regime4h | TREND | 112 | +679,450 | 38% | 2.27 |
| v3_carry_trend_xs | month_dir | DOWN | 66 | -29,638 | 41% | 0.92 |
| v3_carry_trend_xs | month_dir | FLAT | 136 | +1,005,513 | 37% | 2.80 |
| v3_carry_trend_xs | month_dir | UP | 58 | +143,475 | 50% | 1.74 |
| v3_carry_trend_xs | month_vol | HIGH_VOL | 76 | +230,472 | 42% | 1.53 |
| v3_carry_trend_xs | month_vol | LOW_VOL | 184 | +888,878 | 40% | 2.32 |
| v3_carry_trend_mh | regime4h | HIGH_VOL | 27 | +13,144 | 33% | 1.39 |
| v3_carry_trend_mh | regime4h | NEUTRAL | 50 | +107,423 | 50% | 3.16 |
| v3_carry_trend_mh | regime4h | RANGE | 72 | +115,835 | 35% | 2.40 |
| v3_carry_trend_mh | regime4h | TREND | 122 | +27,750 | 41% | 1.22 |
| v3_carry_trend_mh | month_dir | DOWN | 64 | +12,491 | 36% | 1.16 |
| v3_carry_trend_mh | month_dir | FLAT | 142 | +184,048 | 39% | 2.23 |
| v3_carry_trend_mh | month_dir | UP | 65 | +67,612 | 46% | 2.08 |
| v3_carry_trend_mh | month_vol | HIGH_VOL | 79 | -2,507 | 35% | 0.97 |
| v3_carry_trend_mh | month_vol | LOW_VOL | 192 | +266,659 | 42% | 2.35 |
| v3_carry_trend_7p | regime4h | HIGH_VOL | 9 | +13,221 | 56% | 2.63 |
| v3_carry_trend_7p | regime4h | NEUTRAL | 32 | +162,794 | 47% | 5.71 |
| v3_carry_trend_7p | regime4h | RANGE | 29 | +118,516 | 38% | 3.81 |
| v3_carry_trend_7p | regime4h | TREND | 59 | +60,438 | 37% | 1.73 |
| v3_carry_trend_7p | month_dir | DOWN | 30 | +32,396 | 53% | 1.79 |
| v3_carry_trend_7p | month_dir | FLAT | 71 | +264,862 | 35% | 4.07 |
| v3_carry_trend_7p | month_dir | UP | 28 | +57,709 | 43% | 2.43 |
| v3_carry_trend_7p | month_vol | HIGH_VOL | 35 | +2,224 | 37% | 1.04 |
| v3_carry_trend_7p | month_vol | LOW_VOL | 94 | +352,744 | 43% | 4.22 |
| v3_carry_only | regime4h | HIGH_VOL | 8 | +475,767 | 50% | 21.32 |
| v3_carry_only | regime4h | NEUTRAL | 3 | -13,033 | 0% | 0.00 |
| v3_carry_only | regime4h | RANGE | 5 | -23,310 | 0% | 0.00 |
| v3_carry_only | regime4h | TREND | 18 | +75,165 | 22% | 1.74 |
| v3_carry_only | month_dir | DOWN | 8 | -45,847 | 0% | 0.00 |
| v3_carry_only | month_dir | FLAT | 18 | +29,974 | 22% | 1.33 |
| v3_carry_only | month_dir | UP | 8 | +530,462 | 50% | 24.20 |
| v3_carry_only | month_vol | HIGH_VOL | 20 | +451,492 | 35% | 6.58 |
| v3_carry_only | month_vol | LOW_VOL | 14 | +63,097 | 7% | 1.79 |

## 比較: sizing（グリッド全点・非 WF・他の次元で平均。事前登録した全候補を表示）

| candidate | sizing | trades | full_ret | full_pf | full_sharpe | A_sharpe | B_sharpe | max_dd |
|---|---|---|---|---|---|---|---|---|
| v3_carry_only | risk_stop | 37 | +9.4% | 1.89 | 0.24 | -0.28 | 0.87 | -10.8% |
| v3_carry_only | vol_target | 32 | +40.8% | 2.34 | 0.27 | -0.24 | 0.86 | -30.3% |
| v3_carry_trend_xs | risk_stop | 205 | +25.8% | 2.06 | 0.53 | 0.22 | 0.90 | -6.1% |
| v3_carry_trend_xs | vol_target | 241 | +147.4% | 1.88 | 0.55 | 0.24 | 0.99 | -25.0% |

## LOCK（V2・PAPER Forward 用）

| spec_id | status | params | sizing | locked_at | spec_hash |
|---|---|---|---|---|---|
| v3_carry_trend_xs | REJECTED | {"sizing": "risk_stop", "top_k": 4} | risk_stop | 2026-09-25T16:24 | 50fc34f2c499 |
| v3_carry_trend_mh | REJECTED | {"threshold": 0.5, "trail": "none"} | risk_stop | 2026-09-25T16:24 | b98a8484c660 |
| v3_carry_trend_7p | REJECTED | {"sizing": "risk_stop"} | risk_stop | 2026-09-25T16:24 | 63611c77fd67 |
| v3_carry_only | REJECTED | {"sizing": "vol_target"} | vol_target | 2026-09-25T16:24 | 596cd352face |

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
USDJPY  4247               0.0216            0.2985             1.156               9             1 2013-06-06
EURUSD  4247               0.0250            0.3170             0.884               9             0 2011-10-07
GBPUSD  4247               0.0251            0.3161             1.817              11             1 2020-03-18
AUDUSD  4247               0.0299            0.3762             1.172              20             3 2020-03-12
NZDUSD  4247               0.0357            0.3961             1.450              23             2 2011-08-05
USDCAD  4247               0.0246            0.2943             0.895               9             0 2020-03-12
USDCHF  4247               0.0272            0.3095             1.041               8             1 2011-10-07
