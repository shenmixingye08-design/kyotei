# FX AUTOPILOT V7 研究結果（2026-12-05 04:41 UTC、データ〜2026-12-04 21:00:00+00:00）

**PAPER / BACKTEST のみ。利益を保証しません。** 事前登録: `config/research_plan_v7.yaml`

> **検証汚染の申告**: 期間（2010〜2026）・コスト・ゲートは既出。設計者は V2〜V6 の結果（トレンド×キャリーは少数トレード依存・2022 年の円安が大きい）を 知った上でこの枠組みを選んでいる。ファクターの定義は文献の標準形をそのまま使い、閾値以外のパラメータは持たない（グリッドは閾値 2 通りのみ）。 文献の数値の多くはコスト抜き・1970〜2000 年代・新興国通貨を含むため、ここで同じ効果が出る保証はない。最終判断は LOCK 後の PAPER Forward。

コスト: bid/ask 実効スプレッド（実測と原則固定の大きい方）+ スリッページ + 手数料 + スワップ（政策金利差, 1か月ラグ）+ 1本の執行遅延。
単位: 5 ペアのポートフォリオ（同一パラメータ）。WF: 拡張窓（2010〜Y-1 で選択 → Y 年）、2014〜2026（2026 は部分年）。

## 候補一覧（WF OOS 連結・コスト込み）

| candidate | status | n_trades | net_return | cagr | profit_factor | sharpe | sortino | max_drawdown | expectancy_jpy | cost_per_trade_jpy | cost_ratio | max_consecutive_losses | positive_year_ratio | max_single_year_share | ret_A | ret_B | stress_pf | positive_pairs | max_regime_share | dsr | param_changes | gate_fail |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v7_cm_monthly | REJECTED | 127 | +22.0% | +1.6% | 1.49 | 0.25 | 0.34 | -21.7% | 2,433 | 130 | 0.07 | 11 | 62% | 29% | -2.1% | +24.6% | 1.23 | 3 | 37% | 0.70 | 1 | sharpe, subperiod_not_positive, few_positive_pairs, top5_trade_dependence, top1_trade_dependence |
| v7_carry_monthly | REJECTED | 57 | +1.3% | +0.1% | 1.35 | 0.05 | 0.07 | -18.6% | 1,936 | 67 | — | 7 | 38% | 34% | -10.2% | +12.8% | 0.98 | 6 | 90% | 0.43 | 2 | trades, sharpe, positive_years, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence |
| v7_ccv_monthly | REJECTED | 100 | -3.7% | -0.3% | 0.83 | -0.03 | -0.04 | -19.1% | -853 | 96 | — | 10 | 38% | 26% | -8.8% | +5.5% | 0.65 | 4 | 100% | 0.32 | 2 | profit_factor, sharpe, positive_years, subperiod_not_positive, fragile_to_cost_2x, few_positive_pairs, single_regime_dependence, deflated_sharpe, top5_trade_dependence, top1_trade_dependence |

ret_A = 2014〜2021、ret_B = 2022〜2026（部分年）。max_single_year_share = プラス年の利益に占める最大年の割合（40% 超は単年依存）。

## 診断（報告のみ・ゲート外）: 少数トレードへの利益集中・スワップ依存・直近

| candidate | status | n_trades | diag_top1_share | diag_top5_share | diag_pnl_ex_top5 | diag_pf_ex_top5 | diag_swap_share | diag_ret_2024_2026 |
|---|---|---|---|---|---|---|---|---|
| v7_ccv_monthly | REJECTED | 100 | — | — | -325,536 | 0.37 | — | +3.5% |
| v7_cm_monthly | REJECTED | 127 | 52% | 141% | -127,147 | 0.80 | 32% | +12.6% |
| v7_carry_monthly | REJECTED | 57 | 79% | 248% | -163,248 | 0.48 | 124% | +15.4% |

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
| 2026.0 | +3.3% | +3.8% | +9.3% |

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
| 2022.0 | 1.69 | 1.53 | 3.15 |
| 2023.0 | 0.39 | 1.06 | 0.22 |
| 2024.0 | 0.33 | 0.63 | 0.00 |
| 2025.0 | 3.27 | 20.12 | 1.45 |
| 2026.0 | 2.23 | 1.93 | — |

## 通貨ペア別（WF OOS）

| candidate | pair | trades | pnl_jpy | profit_factor | win_rate | avg_cost_jpy | swap_jpy |
|---|---|---|---|---|---|---|---|
| v7_ccv_monthly | AUDJPY | 10 | -62,858 | 0.25 | 10% | 45 | +15,591 |
| v7_ccv_monthly | AUDUSD | 12 | -44,456 | 0.36 | 17% | 138 | -7,953 |
| v7_ccv_monthly | EURJPY | 8 | -2,325 | 0.96 | 25% | 148 | +10,484 |
| v7_ccv_monthly | EURUSD | 10 | +83,725 | 3.58 | 40% | 52 | +660 |
| v7_ccv_monthly | GBPJPY | 10 | +34,281 | 1.70 | 40% | 100 | +774 |
| v7_ccv_monthly | GBPUSD | 8 | -24,739 | 0.28 | 25% | 65 | -5,333 |
| v7_ccv_monthly | NZDUSD | 15 | -67,516 | 0.30 | 20% | 123 | -4,016 |
| v7_ccv_monthly | USDCAD | 8 | -47,723 | 0.02 | 12% | 98 | -1,960 |
| v7_ccv_monthly | USDCHF | 8 | +19,143 | 2.04 | 38% | 136 | +13,773 |
| v7_ccv_monthly | USDJPY | 11 | +27,195 | 2.19 | 36% | 54 | +15,082 |
| v7_cm_monthly | AUDJPY | 16 | -58,650 | 0.55 | 25% | 158 | +20,047 |
| v7_cm_monthly | AUDUSD | 12 | -29,935 | 0.41 | 42% | 120 | -1,776 |
| v7_cm_monthly | EURJPY | 11 | -20,944 | 0.70 | 36% | 93 | +3,947 |
| v7_cm_monthly | EURUSD | 8 | +245,817 | 14.56 | 62% | 72 | +9,494 |
| v7_cm_monthly | GBPJPY | 15 | +180,666 | 9.70 | 80% | 161 | +15,911 |
| v7_cm_monthly | GBPUSD | 12 | -39,229 | 0.40 | 33% | 69 | -372 |
| v7_cm_monthly | NZDUSD | 12 | -20,402 | 0.71 | 42% | 223 | +2,084 |
| v7_cm_monthly | USDCAD | 12 | -53,918 | 0.20 | 33% | 184 | -641 |
| v7_cm_monthly | USDCHF | 15 | -46,035 | 0.48 | 27% | 115 | +23,845 |
| v7_cm_monthly | USDJPY | 14 | +151,587 | 3.99 | 36% | 78 | +26,163 |
| v7_carry_monthly | AUDJPY | 5 | -46,622 | 0.00 | 0% | 46 | +7,761 |
| v7_carry_monthly | AUDUSD | 9 | -2,880 | 0.93 | 44% | 89 | +2,073 |
| v7_carry_monthly | EURJPY | 6 | -6,323 | 0.88 | 17% | 76 | +5,878 |
| v7_carry_monthly | EURUSD | 6 | +43,744 | 2.01 | 17% | 60 | +14,902 |
| v7_carry_monthly | GBPJPY | 4 | +67,733 | 8.33 | 75% | 73 | +20,780 |
| v7_carry_monthly | GBPUSD | 4 | +8,355 | 1.36 | 25% | 40 | +1,913 |
| v7_carry_monthly | NZDUSD | 5 | +16,391 | 1.60 | 40% | 85 | +1,423 |
| v7_carry_monthly | USDCAD | 7 | -24,562 | 0.45 | 43% | 53 | +1,424 |
| v7_carry_monthly | USDCHF | 7 | +4,213 | 1.29 | 29% | 79 | +53,638 |
| v7_carry_monthly | USDJPY | 4 | +50,281 | 4.66 | 50% | 43 | +26,615 |

## レジーム別（WF OOS、エントリー時点の 4H レジーム / 月次の方向・ボラ）

| candidate | dimension | state | trades | pnl_jpy | win_rate | profit_factor |
|---|---|---|---|---|---|---|
| v7_ccv_monthly | regime4h | HIGH_VOL | 10 | +36,122 | 20% | 1.62 |
| v7_ccv_monthly | regime4h | NEUTRAL | 27 | -93,119 | 22% | 0.43 |
| v7_ccv_monthly | regime4h | RANGE | 30 | -17,725 | 30% | 0.87 |
| v7_ccv_monthly | regime4h | TREND | 33 | -10,551 | 27% | 0.93 |
| v7_ccv_monthly | month_dir | DOWN | 19 | -27,814 | 21% | 0.79 |
| v7_ccv_monthly | month_dir | FLAT | 57 | -19,085 | 25% | 0.93 |
| v7_ccv_monthly | month_dir | UP | 24 | -38,374 | 33% | 0.70 |
| v7_ccv_monthly | month_vol | HIGH_VOL | 22 | +29,066 | 18% | 1.33 |
| v7_ccv_monthly | month_vol | LOW_VOL | 78 | -114,339 | 28% | 0.73 |
| v7_cm_monthly | regime4h | HIGH_VOL | 13 | +110,244 | 62% | 3.89 |
| v7_cm_monthly | regime4h | NEUTRAL | 26 | -39,511 | 38% | 0.67 |
| v7_cm_monthly | regime4h | RANGE | 35 | +129,685 | 46% | 1.88 |
| v7_cm_monthly | regime4h | TREND | 53 | +108,538 | 34% | 1.33 |
| v7_cm_monthly | month_dir | DOWN | 26 | +143,312 | 38% | 1.76 |
| v7_cm_monthly | month_dir | FLAT | 70 | -32,702 | 37% | 0.89 |
| v7_cm_monthly | month_dir | UP | 31 | +198,346 | 52% | 2.46 |
| v7_cm_monthly | month_vol | HIGH_VOL | 36 | -8,942 | 31% | 0.95 |
| v7_cm_monthly | month_vol | LOW_VOL | 91 | +317,898 | 45% | 1.72 |
| v7_carry_monthly | regime4h | HIGH_VOL | 13 | +161,014 | 46% | 3.12 |
| v7_carry_monthly | regime4h | NEUTRAL | 15 | -72,340 | 13% | 0.10 |
| v7_carry_monthly | regime4h | RANGE | 17 | -7,582 | 24% | 0.93 |
| v7_carry_monthly | regime4h | TREND | 30 | +17,128 | 40% | 1.12 |
| v7_carry_monthly | month_dir | DOWN | 11 | +43,688 | 36% | 1.69 |
| v7_carry_monthly | month_dir | FLAT | 42 | -45,901 | 26% | 0.83 |
| v7_carry_monthly | month_dir | UP | 22 | +100,433 | 41% | 2.25 |
| v7_carry_monthly | month_vol | HIGH_VOL | 36 | +92,028 | 36% | 1.48 |
| v7_carry_monthly | month_vol | LOW_VOL | 39 | +6,192 | 28% | 1.03 |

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
