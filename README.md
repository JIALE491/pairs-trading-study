# Do mean-reversion rankings pick better pairs?

Pairs trading bets that two similar stocks which have drifted apart will come back together. Pairs are usually picked
because their prices stayed close. In this study I ask whether it pays to also rank them by how well their gap
returned to its mean, and to trade only the best fifth. The data are US stocks from 1963 to 2025: 149,938 pair
selections, 45,691 different pairs and 750 monthly formations.

The rankings find pairs that trade more often, but since 2003 I can't show that this pays. Before 2003 only one of the
three rankings, the speed of mean reversion (ρ̂), has a measurable gain: 17.3 basis points a month (95% interval 4.0
to 30.7), before costs. That gain is fragile, and a simple count of past trades did about as well †.

The full study, with its tables, figures and code, is in [`pairs_trading_study.ipynb`](pairs_trading_study.ipynb).

† marks results I added after the main results were known. They are exploratory, so treat them as hints.

## Motivation

The standard method picks pairs by how close their prices stayed. But closeness says little about how reliably a gap
closes, and that is what a trade earns its money from. Ranking pairs by mean reversion is the natural next step, and
it is also easy to make such a ranking look good by accident.

Most of the design is there to avoid that. The sample covers 63 years and keeps delisted stocks, and it is split at
2002, where the data of the original study end. Volatile gaps earn more per closed trade, so pairs are ranked inside
volatility groups to stop a ranking from winning that way. Every trade waits a day, because a trade at the closing
price that gave the signal earns part of the bid–ask spread, which nobody could have earned. And since the question is
whether ranking adds anything, each ranking is compared with all pairs rather than with zero, and also with simple
rules † and random picks.

## Method

The strategy follows Gatev, Goetzmann and Rouwenhorst (2006), "GGR". Each month I take US ordinary shares on the NYSE,
NYSE American or Nasdaq that traded every day of the past 12 months, with a price of at least $5 and a market value of
at least the NYSE's 20th percentile. From these I form up to 200 pairs with the smallest sum of squared daily gaps
between their log price paths, dividends included. Both stocks share a two-digit industry, each stock is used once,
and an industry has at most 10 pairs.

The pairs are sorted into five equal groups by the volatility of their gap and ranked inside each group. The best
fifth of every group is traded. There are three rankings:

- ρ̂ (speed) is the AR(1) slope of the gap, or how much of today's gap is left tomorrow. Smallest is best.
- E (unit root) is the augmented Dickey–Fuller t-statistic. Most negative is best.
- M (frequency) is the number of times the gap crossed its mean. Largest is best.

Trading lasts six months. A trade opens when the gap is more than 2 standard deviations from its mean, with $1 long
and $1 short, and closes at the mean, at a delisting or when the six months end. Orders fill one day after the signal.
The gain of a ranking is the monthly return of its best fifth minus that of all pairs, before costs, per $1 on each
side.

Overlapping sets of pairs and long memory make ordinary t-statistics too confident. The intervals therefore use a
block t-test (Ibragimov and Müller, 2010) with critical values simulated for long memory. I call a gain measurable
when its 95% interval lies above zero.

## Results

Gain of the best fifth over all pairs, in basis points (0.01%) a month:

| Ranking | 1963–2002 | 2003–2025 | 1963–2025 |
| :--- | :--- | :--- | :--- |
| **ρ̂** (speed) | **17.3 (4.0 to 30.7)** | −1.2 (−6.5 to 4.2) | 10.6 (−2.0 to 23.1) |
| **E** (unit root) | 12.0 (−0.2 to 24.1) | −3.6 (−15.8 to 8.6) | 6.2 (−6.2 to 18.6) |
| **M** (frequency) | 11.1 (−6.9 to 29.1) | 0.5 (−13.0 to 14.1) | 7.2 (−5.3 to 19.8) |
| *Mean return of all pairs* | *54.5* | *10.3* | *38.2* |

<p align="center"><img src="figures/cumulative_gain.png" width="80%" alt="Cumulative gain of each ranking over all pairs, 1963 to 2025: all three rise until about 2003 and are flat or falling afterwards"></p>

The choice of test matters. The usual Newey–West test accepts all three gains in 1963–2002 and over the whole sample,
while the stricter block test accepts only ρ̂'s, and only in 1963–2002. In 2003–2025 neither finds a gain. No ranking
measurably beats another either: in 1963–2002 ρ̂ gained 5.4 bp more than E and 6.3 bp more than M, and both intervals
include zero †.

Most of ρ̂'s early gain came from trading more often. In 1963–2002 a pair in ρ̂'s best fifth made 1.76 round trips in
six months, against 1.48 for all pairs, and the extra trades added 11.9 bp a month (6.5 to 17.3). The extra profit per
trade isn't measurable. Trades that never close are no rarer in the best fifths †, so the rankings don't find gaps
that are safer to trade.

<p align="center"><img src="figures/trades_by_fifth.png" width="80%" alt="Round trips per pair fall steadily from the best to the worst fifth; profit per round trip is lowest in the worst fifth"></p>

Before 2003 ρ̂ and E did sort pairs †, while for M the difference between the best and the worst fifth isn't
measurable. ρ̂'s best fifth earned 39.9 bp a month more than its worst fifth in 1963–2002 (16.4 to 63.4), but only 1.0
bp more in 2003–2025 (−17.0 to 18.9). For their risk, the best fifths earned about as much as all pairs, though I
haven't tested the difference †: the corrected yearly Sharpe ratio in 1963–2002, before costs, is 2.14 for ρ̂'s best
fifth and 2.10 for all pairs. In 2003–2025 all pairs have 0.40 and the best fifths 0.24 to 0.33.

## Why I wouldn't rely on the early gain

After adjusting for market, size, value and momentum, ρ̂'s gain in 1963–2002 is 15.2 bp and its interval just includes
zero (−0.02 to 30.5). Waiting two days before each trade instead of one cuts it to 10.0 bp (−1.9 to 21.9) †, and
correcting for having tested six gains widens the interval to −3.2 to 37.9 bp †. About half of the gain (49%) was
earned in the 1970s †.

Costs are a problem too. The best fifth's whole return is gone at a one-way cost of 0.60% †, and costs were 1% or more
until 1975 (Jones, 2002).

Nor does ρ̂ clearly beat something much simpler. Picking the pairs with the most completed trades over the past year
gained 14.3 bp (4.1 to 24.5) †. ρ̂ gained 3.0 bp more than that, which isn't measurable (−6.4 to 12.5) †.

How trades end shows what changed †. In 1963–2002 ρ̂'s best fifth earned 43.0 bp a month more than all pairs on gaps
that closed and lost 25.8 bp more on gaps that stayed open. Since 2003 the two cancel out, at 31.8 and 32.3 bp.

The notebook also covers short-term reversal, company size, industries, decades and a placebo with 1,000 random
rankings.

## Checks

By GGR's own trading rule, all pairs earn 0.93 to 0.94 times what GGR report †. The 20 closest pairs earn 1.27 times
as much †, which I can't explain.

A second, separately written program repeated all 299,876 runs of a pair, and no trade differed. In all six months
tested (of 750), the pairs and rankings stay the same when later prices are scrambled, so there is no sign of
look-ahead. Almost all averages and tests were also worked out by separate programs and agreed to within rounding.
Those programs start from the same trades, so this checks the arithmetic and not the trades themselves.

## Limits

Costs, margin and short-selling limits are not in the returns, so the study can't show that trading these pairs made
money. A small gain in 2003–2025 could have been missed: up to 4.2 (ρ̂), 8.6 (E) and 14.1 bp (M) can't be ruled out.
If returns swing slowly, over about ten years or more, the intervals are too narrow. I tested one market and one set
of trading rules. I set the design and the main test before computing any return of the ranked pairs, but that can't
be verified from outside. The notebook's Limits section has the full list.

## Files and data

The notebook holds the summary, method, results, limits and an appendix, and its section O shows eight source files.
The two figures above are in [`figures/`](figures). The code uses Python 3.12, NumPy, pandas, statsmodels, SciPy,
PyArrow and Matplotlib.

The notebook can be read here but not rerun. CRSP data are licensed through WRDS and may not be shared, so no data are
included. The supporting programs and saved results that the notebook loads aren't included either, so the file paths
in its code refer to a project folder that isn't public.

## References

- Gatev, E., Goetzmann, W. N. and Rouwenhorst, K. G. (2006). Pairs trading: performance of a relative-value arbitrage rule. *Review of Financial Studies* 19(3): 797–827.
- Ibragimov, R. and Müller, U. K. (2010). t-Statistic based correlation and heterogeneity robust inference. *Journal of Business and Economic Statistics* 28(4): 453–468.
- Do, B. and Faff, R. (2010). Does simple pairs trading still work? *Financial Analysts Journal* 66(4): 83–95.
- Krauss, C. (2017). Statistical arbitrage pairs trading strategies: review and outlook. *Journal of Economic Surveys* 31(2): 513–545.
- Jones, C. M. (2002). A century of stock market liquidity and trading costs. Working paper, Columbia University.

The full list is in section N of the notebook.

Wharton Research Data Services (WRDS) was used in preparing “Do mean-reversion rankings pick better pairs?”. This service and the data available thereon constitute valuable intellectual property and trade secrets of WRDS and/or its third-party suppliers.

Calculated based on data from CRSP US Stock Databases ©2026 Center for Research in Security Prices, LLC (CRSP).
