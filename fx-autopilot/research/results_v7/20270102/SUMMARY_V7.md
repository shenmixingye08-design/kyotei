# FX AUTOPILOT V7 研究結果（2027-01-02 03:44 UTC、データ〜2026-12-31 21:00:00+00:00）

**PAPER / BACKTEST のみ。利益を保証しません。** 事前登録: `config/research_plan_v7.yaml`

> **検証汚染の申告**: 期間（2010〜2026）・コスト・ゲートは既出。設計者は V2〜V6 の結果（トレンド×キャリーは少数トレード依存・2022 年の円安が大きい）を 知った上でこの枠組みを選んでいる。ファクターの定義は文献の標準形をそのまま使い、閾値以外のパラメータは持たない（グリッドは閾値 2 通りのみ）。 文献の数値の多くはコスト抜き・1970〜2000 年代・新興国通貨を含むため、ここで同じ効果が出る保証はない。最終判断は LOCK 後の PAPER Forward。

コスト: bid/ask 実効スプレッド（実測と原則固定の大きい方）+ スリッページ + 手数料 + スワップ（政策金利差, 1か月ラグ）+ 1本の執行遅延。
単位: 5 ペアのポートフォリオ（同一パラメータ）。WF: 拡張窓（2010〜Y-1 で選択 → Y 年）、2014〜2026（2026 は部分年）。

## 候補一覧（WF OOS 連結・コスト込み）

| candidate | status | n_trades | net_return | cagr | profit_factor | sharpe | sortino | max_drawdown | expectancy_jpy | cost_per_trade_jpy | cost_ratio | max_consecutive_losses | positive_year_ratio | max_single_year_share | ret_A | ret_B | stress_pf | positive_pairs | max_regime_share | dsr | param_changes | gate_fail |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v7_cm_monthly | REJECTED | 128 | +27.5% | +1.9% | 1.59 | 0.29 | 0.40 | -21.7% | 2,894 | 129 | 0.06 | 11 | 62% | 27% | -2.1% | +30.2% | 1.31 | 3 | 40% | 0.73 | 1 | sharpe, subperiod_not_positive, few_positive_pairs, top5_trade_dependence, top1_trade_dependence |
| v7_carry_monthly | REJECTED | 57 | +4.3% | +0.3% | 1.40 | 0.08 | 0.11 | -18.6% | 2,232 | 67 | — | 7 | 38% | 33% | -10.2% | +16.1% | 1.03 | 6 | 84% | 0.46 | 2 | trades, sharpe, positive_years, subperiod_not_positive, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence |
| v7_ccv_monthly | REJECTED | 101 | +0.5% | +0.0% | 0.94 | 0.03 | 0.05 | -19.1% | -293 | 96 | — | 10 | 38% | 44% | -8.8% | +10.2% | 0.75 | 5 | 61% | 0.40 | 2 | profit_factor, sharpe, positive_years, single_year_dependence, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, deflated_sharpe, top5_trade_dependence, top1_trade_dependence |

ret_A = 2014〜2021、ret_B = 2022〜2026（部分年）。max_single_year_share = プラス年の利益に占める最大年の割合（40% 超は単年依存）。

## 診断（報告のみ・ゲート外）: 少数トレードへの利益集中・スワップ依存・直近

| candidate | status | n_trades | diag_top1_share | diag_top5_share | diag_pnl_ex_top5 | diag_pf_ex_top5 | diag_swap_share | diag_ret_2024_2026 |
|---|---|---|---|---|---|---|---|---|
| v7_ccv_monthly | REJECTED | 101 | — | — | -282,164 | 0.45 | — | +8.0% |
| v7_cm_monthly | REJECTED | 128 | 44% | 118% | -65,703 | 0.90 | 27% | +17.7% |
| v7_carry_monthly | REJECTED | 57 | 69% | 215% | -146,595 | 0.54 | 108% | +18.8% |

上位 5 トレードを除くと赤字になる候補は、少数の大相場（例: 2022 年の円安）に依存している可能性が高い。

## 年別 Return（WF OOS）

| year | v7_ccv_monthly | v7_cm_monthly | v7_carry_monthly |
|---|---|---|---|
| 2014.0 | -1.0% | +13.0% | -3.9% |
| 2015.0 | -0.3% | -0.4% | -6.9% |
| 2016.0 | +3.4% | +5.0% | +4.5% |
| 2017.0 | -4.9% | -8.8% | -4.0% |
| 2018.0 | -4.4% | +0.7% | +4.9% |
| 2019.0 | -0.4% | -4.2% | -1.0% |
| 2020.0 | -2.6% | -7.9% | -8.0% |
| 2021.0 | +1.3% | +2.2% | +4.7% |
| 2022.0 | -1.3% | +13.7% | -2.2% |
| 2023.0 | +3.3% | -2.7% | -0.0% |
| 2024.0 | -1.8% | +4.8% | +12.0% |
| 2025.0 | +2.0% | +3.5% | -5.8% |
| 2026.0 | +7.9% | +8.5% | +12.6% |

## 年別 Profit Factor（WF OOS）

| year | v7_ccv_monthly | v7_cm_monthly | v7_carry_monthly |
|---|---|---|---|
| 2014.0 | 0.00 | 8.41 | 0.00 |
| 2015.0 | 0.19 | 0.00 | 1.94 |
| 2016.0 | 2.79 | 1.69 | 0.77 |
| 2017.0 | 0.02 | 0.07 | 0.20 |
| 2018.0 | 0.00 | 1.45 | 5.32 |
| 2019.0 | 0.16 | 0.31 | 0.00 |
| 2020.0 | 0.42 | 0.16 | 0.07 |
| 2021.0 | 2.00 | 20.14 | 0.27 |
| 2022.0 | 1.69 | 1.53 | 3.16 |
| 2023.0 | 0.39 | 1.06 | 0.22 |
| 2024.0 | 0.33 | 0.63 | 0.00 |
| 2025.0 | 3.42 | 20.12 | 1.77 |
| 2026.0 | 4.43 | 3.61 | — |

## 通貨ペア別（WF OOS）

| candidate | pair | trades | pnl_jpy | profit_factor | win_rate | avg_cost_jpy | swap_jpy |
|---|---|---|---|---|---|---|---|
| v7_ccv_monthly | AUDJPY | 10 | -63,374 | 0.24 | 10% | 46 | +16,037 |
| v7_ccv_monthly | AUDUSD | 12 | -44,456 | 0.36 | 17% | 138 | -7,953 |
| v7_ccv_monthly | EURJPY | 9 | +4,689 | 1.08 | 33% | 136 | +9,965 |
| v7_ccv_monthly | EURUSD | 10 | +98,408 | 4.03 | 40% | 52 | +1,097 |
| v7_ccv_monthly | GBPJPY | 10 | +34,281 | 1.70 | 40% | 100 | +774 |
| v7_ccv_monthly | GBPUSD | 8 | -24,739 | 0.28 | 25% | 65 | -5,333 |
| v7_ccv_monthly | NZDUSD | 15 | -62,248 | 0.36 | 20% | 123 | -4,006 |
| v7_ccv_monthly | USDCAD | 8 | -39,542 | 0.19 | 25% | 98 | -1,774 |
| v7_ccv_monthly | USDCHF | 8 | +28,076 | 2.53 | 38% | 136 | +14,522 |
| v7_ccv_monthly | USDJPY | 11 | +39,295 | 2.76 | 45% | 55 | +15,823 |
| v7_cm_monthly | AUDJPY | 16 | -58,668 | 0.55 | 25% | 158 | +20,028 |
| v7_cm_monthly | AUDUSD | 12 | -29,935 | 0.41 | 42% | 120 | -1,776 |
| v7_cm_monthly | EURJPY | 12 | -13,931 | 0.80 | 42% | 89 | +3,428 |
| v7_cm_monthly | EURUSD | 8 | +265,395 | 15.64 | 62% | 72 | +10,077 |
| v7_cm_monthly | GBPJPY | 15 | +180,666 | 9.70 | 80% | 161 | +15,911 |
| v7_cm_monthly | GBPUSD | 12 | -39,229 | 0.40 | 33% | 69 | -372 |
| v7_cm_monthly | NZDUSD | 12 | -14,080 | 0.80 | 42% | 223 | +2,095 |
| v7_cm_monthly | USDCAD | 12 | -48,464 | 0.28 | 42% | 184 | -517 |
| v7_cm_monthly | USDCHF | 15 | -32,636 | 0.63 | 27% | 115 | +24,969 |
| v7_cm_monthly | USDJPY | 14 | +161,282 | 4.22 | 43% | 78 | +26,770 |
| v7_carry_monthly | AUDJPY | 5 | -46,622 | 0.00 | 0% | 46 | +7,761 |
| v7_carry_monthly | AUDUSD | 9 | -2,880 | 0.93 | 44% | 89 | +2,073 |
| v7_carry_monthly | EURJPY | 6 | -6,323 | 0.88 | 17% | 76 | +5,878 |
| v7_carry_monthly | EURUSD | 6 | +43,744 | 2.01 | 17% | 60 | +14,902 |
| v7_carry_monthly | GBPJPY | 4 | +65,579 | 8.10 | 75% | 73 | +20,889 |
| v7_carry_monthly | GBPUSD | 4 | +8,355 | 1.36 | 25% | 40 | +1,913 |
| v7_carry_monthly | NZDUSD | 5 | +18,690 | 1.68 | 40% | 85 | +1,427 |
| v7_carry_monthly | USDCAD | 7 | -19,140 | 0.57 | 43% | 53 | +1,547 |
| v7_carry_monthly | USDCHF | 7 | +13,146 | 1.90 | 29% | 79 | +54,387 |
| v7_carry_monthly | USDJPY | 4 | +52,695 | 4.84 | 50% | 43 | +26,758 |

## レジーム別（WF OOS、エントリー時点の 4H レジーム / 月次の方向・ボラ）

| candidate | dimension | state | trades | pnl_jpy | win_rate | profit_factor |
|---|---|---|---|---|---|---|
| v7_ccv_monthly | regime4h | HIGH_VOL | 10 | +36,122 | 20% | 1.62 |
| v7_ccv_monthly | regime4h | NEUTRAL | 27 | -88,367 | 22% | 0.46 |
| v7_ccv_monthly | regime4h | RANGE | 31 | +16,982 | 35% | 1.12 |
| v7_ccv_monthly | regime4h | TREND | 33 | +5,653 | 30% | 1.04 |
| v7_ccv_monthly | month_dir | DOWN | 19 | -7,862 | 21% | 0.94 |
| v7_ccv_monthly | month_dir | FLAT | 57 | +844 | 28% | 1.00 |
| v7_ccv_monthly | month_dir | UP | 25 | -22,593 | 36% | 0.82 |
| v7_ccv_monthly | month_vol | HIGH_VOL | 22 | +29,066 | 18% | 1.33 |
| v7_ccv_monthly | month_vol | LOW_VOL | 79 | -58,676 | 32% | 0.86 |
| v7_cm_monthly | regime4h | HIGH_VOL | 13 | +110,244 | 62% | 3.89 |
| v7_cm_monthly | regime4h | NEUTRAL | 26 | -33,207 | 38% | 0.72 |
| v7_cm_monthly | regime4h | RANGE | 36 | +161,730 | 50% | 2.10 |
| v7_cm_monthly | regime4h | TREND | 53 | +131,633 | 36% | 1.40 |
| v7_cm_monthly | month_dir | DOWN | 26 | +169,213 | 38% | 1.90 |
| v7_cm_monthly | month_dir | FLAT | 70 | -19,690 | 40% | 0.94 |
| v7_cm_monthly | month_dir | UP | 32 | +220,877 | 53% | 2.62 |
| v7_cm_monthly | month_vol | HIGH_VOL | 36 | -8,942 | 31% | 0.95 |
| v7_cm_monthly | month_vol | LOW_VOL | 92 | +379,341 | 48% | 1.86 |
| v7_carry_monthly | regime4h | HIGH_VOL | 13 | +161,275 | 46% | 3.12 |
| v7_carry_monthly | regime4h | NEUTRAL | 15 | -72,340 | 13% | 0.10 |
| v7_carry_monthly | regime4h | RANGE | 17 | -5,283 | 24% | 0.95 |
| v7_carry_monthly | regime4h | TREND | 30 | +31,481 | 40% | 1.22 |
| v7_carry_monthly | month_dir | DOWN | 11 | +46,103 | 36% | 1.72 |
| v7_carry_monthly | month_dir | FLAT | 42 | -40,480 | 26% | 0.85 |
| v7_carry_monthly | month_dir | UP | 22 | +109,511 | 41% | 2.36 |
| v7_carry_monthly | month_vol | HIGH_VOL | 36 | +92,289 | 36% | 1.48 |
| v7_carry_monthly | month_vol | LOW_VOL | 39 | +22,845 | 28% | 1.11 |

## LOCK（V2・PAPER Forward 用）

| spec_id | status | params | sizing | locked_at | spec_hash |
|---|---|---|---|---|---|
| v7_ccv_monthly | REJECTED | {"threshold": 0.5} | vol_target | 2026-09-26T07:01 | 1146711fcbe5 |
| v7_cm_monthly | REJECTED | {"threshold": 1.0} | vol_target | 2026-09-26T07:01 | 8bfedf5a6e2d |
| v7_carry_monthly | REJECTED | {"threshold": 1.0} | vol_target | 2026-09-26T07:01 | c4e84f7cb4ee |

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
