# FX AUTOPILOT V4 研究結果（2026-12-05 04:39 UTC、データ〜2026-12-04 21:00:00+00:00）

**PAPER / BACKTEST のみ。利益を保証しません。** 事前登録: `config/research_plan_v4.yaml`

> **検証汚染の申告**: 設計者は v1〜V3 の 2010〜2026 の結果（週次のトレンド×キャリーだけが残り、1 時間足の高頻度戦略はコスト負け）を見たうえで V4 を設計している。V4 の Walk-Forward 成績は「汚染あり」。最終判断は LOCK 後の PAPER Forward のみ。V1〜V3 の LOCK は変更しない。

コスト: bid/ask 実効スプレッド（実測と原則固定の大きい方）+ スリッページ + 手数料 + スワップ（政策金利差, 1か月ラグ）+ 1本の執行遅延。
単位: 5 ペアのポートフォリオ（同一パラメータ）。WF: 拡張窓（2010〜Y-1 で選択 → Y 年）、2014〜2026（2026 は部分年）。

## 候補一覧（WF OOS 連結・コスト込み）

| candidate | status | n_trades | net_return | cagr | profit_factor | sharpe | sortino | max_drawdown | expectancy_jpy | cost_per_trade_jpy | cost_ratio | max_consecutive_losses | positive_year_ratio | max_single_year_share | ret_A | ret_B | stress_pf | positive_pairs | max_regime_share | dsr | param_changes | gate_fail |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v4_carry_trend_daily | REJECTED | 254 | +27.7% | +1.9% | 2.38 | 0.53 | 0.73 | -7.6% | 1,187 | 37 | 0.04 | 18 | 69% | 23% | +3.8% | +23.0% | 1.51 | 6 | 83% | 0.87 | 2 | single_regime_dependence, top1_trade_dependence |
| v4_carry_trend_h4 | REJECTED | 1975 | -1.9% | -0.1% | 0.98 | -0.03 | -0.05 | -8.5% | -6 | 15 | — | 21 | 46% | 39% | -5.7% | +4.0% | 0.94 | 2 | 100% | 0.19 | 2 | profit_factor, sharpe, positive_years, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence |
| v4_carry_trend_daily_fast | REJECTED | 508 | -2.2% | -0.2% | 0.99 | -0.05 | -0.06 | -9.8% | -11 | 35 | — | 16 | 54% | 32% | -6.0% | +4.0% | 0.82 | 4 | 80% | 0.18 | 2 | profit_factor, sharpe, positive_years, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence |

ret_A = 2014〜2021、ret_B = 2022〜2026（部分年）。max_single_year_share = プラス年の利益に占める最大年の割合（40% 超は単年依存）。

## 診断（報告のみ・ゲート外）: 少数トレードへの利益集中・スワップ依存・直近

| candidate | status | n_trades | diag_top1_share | diag_top5_share | diag_pnl_ex_top5 | diag_pf_ex_top5 | diag_swap_share | diag_ret_2024_2026 |
|---|---|---|---|---|---|---|---|---|
| v4_carry_trend_daily | REJECTED | 254 | 43% | 91% | +28,011 | 1.13 | 21% | +11.1% |
| v4_carry_trend_daily_fast | REJECTED | 508 | — | — | -80,329 | 0.78 | — | +3.8% |
| v4_carry_trend_h4 | REJECTED | 1975 | — | — | -67,972 | 0.90 | — | +1.4% |

上位 5 トレードを除くと赤字になる候補は、少数の大相場（例: 2022 年の円安）に依存している可能性が高い。

## 年別 Return（WF OOS）

| year | v4_carry_trend_daily | v4_carry_trend_daily_fast | v4_carry_trend_h4 |
|---|---|---|---|
| 2014.0 | +1.8% | +1.3% | +0.1% |
| 2015.0 | +1.7% | -0.4% | -0.7% |
| 2016.0 | +2.8% | +0.2% | +1.1% |
| 2017.0 | -0.4% | -3.1% | -1.5% |
| 2018.0 | -2.1% | +0.0% | -0.1% |
| 2019.0 | -0.7% | -1.0% | -1.4% |
| 2020.0 | -0.7% | -2.5% | -2.5% |
| 2021.0 | +1.5% | -0.7% | -0.8% |
| 2022.0 | +5.4% | -0.9% | +1.5% |
| 2023.0 | +5.0% | +1.1% | +1.0% |
| 2024.0 | +6.5% | +2.0% | +2.8% |
| 2025.0 | +2.5% | +1.6% | +0.5% |
| 2026.0 | +1.7% | +0.1% | -1.9% |

## 年別 Profit Factor（WF OOS）

| year | v4_carry_trend_daily | v4_carry_trend_daily_fast | v4_carry_trend_h4 |
|---|---|---|---|
| 2014.0 | 2.66 | 2.01 | 1.22 |
| 2015.0 | 1.04 | 0.80 | 0.74 |
| 2016.0 | 1.34 | 1.06 | 1.28 |
| 2017.0 | 1.11 | 0.38 | 0.80 |
| 2018.0 | 0.47 | 1.01 | 0.91 |
| 2019.0 | 0.42 | 0.55 | 0.67 |
| 2020.0 | 1.37 | 0.72 | 0.68 |
| 2021.0 | 48.63 | 0.78 | 0.85 |
| 2022.0 | 1.92 | 1.14 | 1.51 |
| 2023.0 | 8.11 | 2.17 | 1.61 |
| 2024.0 | 0.00 | 0.60 | 1.60 |
| 2025.0 | 4.67 | 3.70 | 1.29 |
| 2026.0 | 2.01 | 0.84 | 0.67 |

## 通貨ペア別（WF OOS）

| candidate | pair | trades | pnl_jpy | profit_factor | win_rate | avg_cost_jpy | swap_jpy |
|---|---|---|---|---|---|---|---|
| v4_carry_trend_daily | AUDJPY | 37 | +1,406 | 1.04 | 22% | 41 | +10,701 |
| v4_carry_trend_daily | AUDUSD | 48 | -3,834 | 0.91 | 38% | 47 | -1,667 |
| v4_carry_trend_daily | EURJPY | 41 | +40,344 | 2.75 | 39% | 32 | +3,734 |
| v4_carry_trend_daily | EURUSD | 32 | +77,584 | 3.68 | 59% | 19 | +1,217 |
| v4_carry_trend_daily | GBPJPY | 20 | +52,109 | 3.63 | 30% | 55 | +18,824 |
| v4_carry_trend_daily | GBPUSD | 35 | +24,229 | 2.52 | 49% | 43 | -4,173 |
| v4_carry_trend_daily | USDJPY | 41 | +109,712 | 3.19 | 22% | 25 | +36,029 |
| v4_carry_trend_daily_fast | AUDJPY | 66 | +1,819 | 1.03 | 27% | 33 | +8,393 |
| v4_carry_trend_daily_fast | AUDUSD | 112 | -5,760 | 0.91 | 32% | 47 | -1,403 |
| v4_carry_trend_daily_fast | EURJPY | 60 | +1,681 | 1.04 | 35% | 37 | +3,329 |
| v4_carry_trend_daily_fast | EURUSD | 88 | +18,226 | 1.33 | 38% | 21 | +2,457 |
| v4_carry_trend_daily_fast | GBPJPY | 38 | -9,878 | 0.73 | 32% | 61 | +6,669 |
| v4_carry_trend_daily_fast | GBPUSD | 73 | -27,420 | 0.51 | 26% | 32 | -1,995 |
| v4_carry_trend_daily_fast | USDJPY | 71 | +15,765 | 1.31 | 31% | 24 | +10,494 |
| v4_carry_trend_h4 | AUDJPY | 364 | -4,221 | 0.97 | 29% | 14 | +9,112 |
| v4_carry_trend_h4 | AUDUSD | 391 | -8,709 | 0.92 | 34% | 19 | -862 |
| v4_carry_trend_h4 | EURJPY | 286 | -24,768 | 0.76 | 28% | 12 | +1,954 |
| v4_carry_trend_h4 | EURUSD | 341 | +10,083 | 1.09 | 31% | 10 | +2,656 |
| v4_carry_trend_h4 | GBPJPY | 115 | -4,302 | 0.91 | 35% | 20 | +5,470 |
| v4_carry_trend_h4 | GBPUSD | 228 | -14,101 | 0.83 | 29% | 19 | -2,908 |
| v4_carry_trend_h4 | USDJPY | 250 | +34,866 | 1.39 | 28% | 10 | +9,923 |

## レジーム別（WF OOS、エントリー時点の 4H レジーム / 月次の方向・ボラ）

| candidate | dimension | state | trades | pnl_jpy | win_rate | profit_factor |
|---|---|---|---|---|---|---|
| v4_carry_trend_daily | regime4h | HIGH_VOL | 16 | -785 | 38% | 0.95 |
| v4_carry_trend_daily | regime4h | NEUTRAL | 78 | +288,357 | 44% | 6.01 |
| v4_carry_trend_daily | regime4h | RANGE | 75 | +18,800 | 40% | 1.29 |
| v4_carry_trend_daily | regime4h | TREND | 119 | +40,772 | 31% | 1.36 |
| v4_carry_trend_daily | month_dir | DOWN | 57 | +11,279 | 46% | 1.20 |
| v4_carry_trend_daily | month_dir | FLAT | 158 | +73,770 | 32% | 1.53 |
| v4_carry_trend_daily | month_dir | UP | 73 | +262,096 | 42% | 5.35 |
| v4_carry_trend_daily | month_vol | HIGH_VOL | 73 | +33,841 | 30% | 1.49 |
| v4_carry_trend_daily | month_vol | LOW_VOL | 215 | +313,303 | 40% | 2.70 |
| v4_carry_trend_daily_fast | regime4h | HIGH_VOL | 65 | +10,418 | 42% | 1.21 |
| v4_carry_trend_daily_fast | regime4h | NEUTRAL | 164 | +45,243 | 31% | 1.45 |
| v4_carry_trend_daily_fast | regime4h | RANGE | 199 | +920 | 32% | 1.01 |
| v4_carry_trend_daily_fast | regime4h | TREND | 374 | -108,903 | 29% | 0.65 |
| v4_carry_trend_daily_fast | month_dir | DOWN | 193 | +4,603 | 33% | 1.03 |
| v4_carry_trend_daily_fast | month_dir | FLAT | 431 | -157,260 | 26% | 0.53 |
| v4_carry_trend_daily_fast | month_dir | UP | 178 | +100,334 | 41% | 1.82 |
| v4_carry_trend_daily_fast | month_vol | HIGH_VOL | 189 | +50,186 | 35% | 1.31 |
| v4_carry_trend_daily_fast | month_vol | LOW_VOL | 613 | -102,509 | 30% | 0.77 |
| v4_carry_trend_h4 | regime4h | HIGH_VOL | 104 | -3,021 | 28% | 0.93 |
| v4_carry_trend_h4 | regime4h | NEUTRAL | 445 | -6,001 | 30% | 0.96 |
| v4_carry_trend_h4 | regime4h | RANGE | 651 | +13,520 | 35% | 1.06 |
| v4_carry_trend_h4 | regime4h | TREND | 877 | -14,824 | 27% | 0.95 |
| v4_carry_trend_h4 | month_dir | DOWN | 473 | +28,208 | 33% | 1.19 |
| v4_carry_trend_h4 | month_dir | FLAT | 1162 | -122,053 | 27% | 0.69 |
| v4_carry_trend_h4 | month_dir | UP | 442 | +83,520 | 36% | 1.60 |
| v4_carry_trend_h4 | month_vol | HIGH_VOL | 476 | -16,844 | 32% | 0.91 |
| v4_carry_trend_h4 | month_vol | LOW_VOL | 1601 | +6,518 | 30% | 1.01 |

## LOCK（V2・PAPER Forward 用）

| spec_id | status | params | sizing | locked_at | spec_hash |
|---|---|---|---|---|---|
| v4_carry_trend_daily | REJECTED | {"threshold": 0.5} | risk_stop | 2026-09-25T20:26 | 8f8ea5b61317 |
| v4_carry_trend_daily_fast | REJECTED | {"threshold": 1.0} | risk_stop | 2026-09-25T20:26 | e06c9e4506e9 |
| v4_carry_trend_h4 | REJECTED | {"threshold": 1.0} | risk_stop | 2026-09-25T20:26 | 21f421b1286c |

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
