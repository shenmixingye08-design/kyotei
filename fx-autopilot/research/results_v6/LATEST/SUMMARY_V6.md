# FX AUTOPILOT V6 研究結果（2026-12-12 12:59 UTC、データ〜2026-12-11 21:00:00+00:00）

**PAPER / BACKTEST のみ。利益を保証しません。** 事前登録: `config/research_plan_v6.yaml`

> **検証汚染の申告**: 規則・パラメータ・期間はすべて既出（v2_trend_carry / v3_carry_trend_7p / v4_carry_trend_daily と同一）。 新しいのは金利データだけ。したがって V6 は「新しい優位性の探索」ではなく「既存結果の頑健性チェック」。最終判断は LOCK 後の PAPER Forward。

コスト: bid/ask 実効スプレッド（実測と原則固定の大きい方）+ スリッページ + 手数料 + スワップ（政策金利差, 1か月ラグ）+ 1本の執行遅延。
単位: 5 ペアのポートフォリオ（同一パラメータ）。WF: 拡張窓（2010〜Y-1 で選択 → Y 年）、2014〜2026（2026 は部分年）。

## 候補一覧（WF OOS 連結・コスト込み）

| candidate | status | n_trades | net_return | cagr | profit_factor | sharpe | sortino | max_drawdown | expectancy_jpy | cost_per_trade_jpy | cost_ratio | max_consecutive_losses | positive_year_ratio | max_single_year_share | ret_A | ret_B | stress_pf | positive_pairs | max_regime_share | dsr | param_changes | gate_fail |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v6_carry_trend_daily_mkt_7p | REJECTED | 235 | +27.0% | +1.9% | 2.32 | 0.51 | 0.70 | -8.1% | 1,239 | 39 | 0.04 | 10 | 69% | 24% | +5.4% | +20.5% | 1.71 | 5 | 76% | 0.95 | 1 | single_regime_dependence, top1_trade_dependence |
| v6_carry_trend_mkt_7p | REJECTED | 143 | +23.3% | +1.6% | 2.42 | 0.46 | 0.64 | -8.6% | 1,857 | 34 | 0.02 | 9 | 77% | 18% | +6.1% | +16.2% | 1.96 | 5 | 48% | 0.94 | 1 | top1_trade_dependence |
| v6_trend_carry_mkt_5p | REJECTED | 167 | +18.4% | +1.3% | 1.92 | 0.41 | 0.57 | -8.2% | 1,252 | 33 | 0.03 | 8 | 69% | 25% | +7.3% | +10.3% | 1.69 | 4 | 54% | 0.91 | 1 | few_positive_pairs, top5_trade_dependence, top1_trade_dependence |

ret_A = 2014〜2021、ret_B = 2022〜2026（部分年）。max_single_year_share = プラス年の利益に占める最大年の割合（40% 超は単年依存）。

## 診断（報告のみ・ゲート外）: 少数トレードへの利益集中・スワップ依存・直近

| candidate | status | n_trades | diag_top1_share | diag_top5_share | diag_pnl_ex_top5 | diag_pf_ex_top5 | diag_swap_share | diag_ret_2024_2026 |
|---|---|---|---|---|---|---|---|---|
| v6_trend_carry_mkt_5p | REJECTED | 167 | 62% | 126% | -54,736 | 0.76 | 12% | +2.2% |
| v6_carry_trend_mkt_7p | REJECTED | 143 | 48% | 99% | +3,066 | 1.02 | 17% | +7.6% |
| v6_carry_trend_daily_mkt_7p | REJECTED | 235 | 44% | 95% | +15,130 | 1.07 | 19% | +8.2% |

上位 5 トレードを除くと赤字になる候補は、少数の大相場（例: 2022 年の円安）に依存している可能性が高い。

## 年別 Return（WF OOS）

| year | v6_trend_carry_mkt_5p | v6_carry_trend_mkt_7p | v6_carry_trend_daily_mkt_7p |
|---|---|---|---|
| 2014.0 | +4.7% | +4.4% | +2.0% |
| 2015.0 | +2.2% | +1.0% | +1.9% |
| 2016.0 | +1.6% | +1.3% | +3.1% |
| 2017.0 | -0.7% | -0.2% | -0.6% |
| 2018.0 | -1.5% | -1.8% | -0.9% |
| 2019.0 | +0.1% | +0.6% | -0.4% |
| 2020.0 | -0.0% | -0.7% | -1.2% |
| 2021.0 | +0.8% | +1.4% | +1.5% |
| 2022.0 | +5.6% | +3.6% | +6.4% |
| 2023.0 | +2.2% | +4.3% | +4.6% |
| 2024.0 | +2.4% | +4.4% | +6.6% |
| 2025.0 | -2.4% | +0.3% | +0.9% |
| 2026.0 | +2.2% | +2.7% | +0.7% |

## 年別 Profit Factor（WF OOS）

| year | v6_trend_carry_mkt_5p | v6_carry_trend_mkt_7p | v6_carry_trend_daily_mkt_7p |
|---|---|---|---|
| 2014.0 | 8.03 | 7.01 | 3.38 |
| 2015.0 | 0.88 | 0.61 | 0.87 |
| 2016.0 | 0.84 | 0.80 | 1.64 |
| 2017.0 | 1.98 | 1.14 | 0.95 |
| 2018.0 | 0.57 | 0.71 | 0.78 |
| 2019.0 | 0.38 | 0.22 | 0.56 |
| 2020.0 | 1.26 | 1.67 | 1.06 |
| 2021.0 | 175.16 | 301.56 | 44.06 |
| 2022.0 | 2.44 | 0.63 | 4.18 |
| 2023.0 | 1.54 | 91.35 | 7.31 |
| 2024.0 | 0.16 | 0.00 | 0.00 |
| 2025.0 | 0.33 | 2.41 | 1.76 |
| 2026.0 | 1.85 | — | 0.60 |

## 通貨ペア別（WF OOS）

| candidate | pair | trades | pnl_jpy | profit_factor | win_rate | avg_cost_jpy | swap_jpy |
|---|---|---|---|---|---|---|---|
| v6_trend_carry_mkt_5p | AUDUSD | 46 | -26,026 | 0.53 | 30% | 46 | -2,907 |
| v6_trend_carry_mkt_5p | EURJPY | 26 | +16,226 | 1.44 | 38% | 32 | +1,959 |
| v6_trend_carry_mkt_5p | EURUSD | 32 | +68,673 | 2.40 | 38% | 23 | +1,564 |
| v6_trend_carry_mkt_5p | GBPUSD | 37 | +4,371 | 1.09 | 41% | 35 | -6,745 |
| v6_trend_carry_mkt_5p | USDJPY | 26 | +145,849 | 5.15 | 38% | 22 | +31,401 |
| v6_carry_trend_mkt_7p | AUDJPY | 17 | +6,472 | 1.28 | 53% | 49 | +10,059 |
| v6_carry_trend_mkt_7p | AUDUSD | 30 | -19,632 | 0.48 | 37% | 41 | -1,682 |
| v6_carry_trend_mkt_7p | EURJPY | 17 | +33,043 | 3.01 | 53% | 30 | +3,382 |
| v6_carry_trend_mkt_7p | EURUSD | 22 | +88,430 | 4.29 | 45% | 23 | +755 |
| v6_carry_trend_mkt_7p | GBPJPY | 15 | -15,557 | 0.58 | 20% | 43 | +4,948 |
| v6_carry_trend_mkt_7p | GBPUSD | 18 | +26,681 | 2.70 | 61% | 33 | -4,661 |
| v6_carry_trend_mkt_7p | USDJPY | 24 | +146,168 | 5.99 | 33% | 23 | +31,957 |
| v6_carry_trend_daily_mkt_7p | AUDJPY | 33 | -3,803 | 0.90 | 24% | 44 | +10,213 |
| v6_carry_trend_daily_mkt_7p | AUDUSD | 55 | -8,727 | 0.81 | 40% | 49 | -1,297 |
| v6_carry_trend_daily_mkt_7p | EURJPY | 36 | +22,623 | 1.78 | 44% | 31 | +1,905 |
| v6_carry_trend_daily_mkt_7p | EURUSD | 29 | +85,601 | 3.67 | 62% | 25 | +1,420 |
| v6_carry_trend_daily_mkt_7p | GBPJPY | 17 | +38,550 | 2.93 | 24% | 50 | +15,937 |
| v6_carry_trend_daily_mkt_7p | GBPUSD | 28 | +34,312 | 3.00 | 57% | 47 | -4,915 |
| v6_carry_trend_daily_mkt_7p | USDJPY | 37 | +122,547 | 4.33 | 38% | 30 | +32,902 |

## レジーム別（WF OOS、エントリー時点の 4H レジーム / 月次の方向・ボラ）

| candidate | dimension | state | trades | pnl_jpy | win_rate | profit_factor |
|---|---|---|---|---|---|---|
| v6_trend_carry_mkt_5p | regime4h | HIGH_VOL | 11 | +10,257 | 36% | 1.65 |
| v6_trend_carry_mkt_5p | regime4h | NEUTRAL | 40 | +17,756 | 40% | 1.42 |
| v6_trend_carry_mkt_5p | regime4h | RANGE | 42 | +113,324 | 40% | 2.91 |
| v6_trend_carry_mkt_5p | regime4h | TREND | 74 | +67,755 | 32% | 1.61 |
| v6_trend_carry_mkt_5p | month_dir | DOWN | 40 | -12,964 | 32% | 0.79 |
| v6_trend_carry_mkt_5p | month_dir | FLAT | 98 | +198,158 | 36% | 2.50 |
| v6_trend_carry_mkt_5p | month_dir | UP | 29 | +23,898 | 45% | 1.72 |
| v6_trend_carry_mkt_5p | month_vol | HIGH_VOL | 35 | +4,050 | 40% | 1.10 |
| v6_trend_carry_mkt_5p | month_vol | LOW_VOL | 132 | +205,042 | 36% | 2.10 |
| v6_carry_trend_mkt_7p | regime4h | HIGH_VOL | 11 | +4,900 | 45% | 1.31 |
| v6_carry_trend_mkt_7p | regime4h | NEUTRAL | 31 | +110,841 | 48% | 4.72 |
| v6_carry_trend_mkt_7p | regime4h | RANGE | 37 | +126,610 | 46% | 3.44 |
| v6_carry_trend_mkt_7p | regime4h | TREND | 64 | +23,254 | 38% | 1.26 |
| v6_carry_trend_mkt_7p | month_dir | DOWN | 34 | +5,199 | 41% | 1.11 |
| v6_carry_trend_mkt_7p | month_dir | FLAT | 83 | +252,510 | 41% | 3.55 |
| v6_carry_trend_mkt_7p | month_dir | UP | 26 | +7,896 | 50% | 1.20 |
| v6_carry_trend_mkt_7p | month_vol | HIGH_VOL | 40 | -3,045 | 42% | 0.95 |
| v6_carry_trend_mkt_7p | month_vol | LOW_VOL | 103 | +268,650 | 43% | 3.22 |
| v6_carry_trend_daily_mkt_7p | regime4h | HIGH_VOL | 15 | -15,249 | 27% | 0.41 |
| v6_carry_trend_daily_mkt_7p | regime4h | NEUTRAL | 67 | +233,013 | 45% | 5.40 |
| v6_carry_trend_daily_mkt_7p | regime4h | RANGE | 62 | +23,476 | 48% | 1.44 |
| v6_carry_trend_daily_mkt_7p | regime4h | TREND | 91 | +49,863 | 37% | 1.57 |
| v6_carry_trend_daily_mkt_7p | month_dir | DOWN | 52 | +13,487 | 52% | 1.24 |
| v6_carry_trend_daily_mkt_7p | month_dir | FLAT | 125 | +59,705 | 34% | 1.50 |
| v6_carry_trend_daily_mkt_7p | month_dir | UP | 58 | +217,912 | 48% | 5.96 |
| v6_carry_trend_daily_mkt_7p | month_vol | HIGH_VOL | 62 | +29,301 | 34% | 1.49 |
| v6_carry_trend_daily_mkt_7p | month_vol | LOW_VOL | 173 | +261,803 | 45% | 2.64 |

## LOCK（V2・PAPER Forward 用）

| spec_id | status | params | sizing | locked_at | spec_hash |
|---|---|---|---|---|---|
| v6_trend_carry_mkt_5p | REJECTED | {"mode": "composite", "sizing": "risk_stop"} | risk_stop | 2026-09-26T06:02 | ec40f7329345 |
| v6_carry_trend_mkt_7p | REJECTED | {"sizing": "risk_stop"} | risk_stop | 2026-09-26T06:02 | ceebd60a3757 |
| v6_carry_trend_daily_mkt_7p | REJECTED | {"threshold": 0.5} | risk_stop | 2026-09-26T06:02 | 3945f68170cf |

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
