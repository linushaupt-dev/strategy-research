# strategy-research

> **Incomplete.** Each strategy below has a short write up only. No code is
> included, and most of the work has not been rerun or verified.

These are ideas I researched or looked at, with different levels of testing. No performance
numbers, no data and no private rules or assets are published here.

"Reviewed" means an AI review read the strategy's own scripts. It did not read everything that
uses their output, or all charts, spreadsheets and documents, and only some findings were
checked a second time. "Not verified" means the recorded results should not be relied on, in
either direction. Takeaways come partly from that AI review.

| Strategy | Verified status | Main takeaway | Folder |
| --- | --- | --- | --- |
| ETF momentum | Private version backtested. Reviewed in part. No performance figures published. Not paper or live results | Results are sensitive to signal timing, and the holdout is not clean | [separate repo](https://github.com/linushaupt-dev/etf-momentum) |
| Pairs trading | Reviewed, first version rerun: did not work as tested | Weak even before costs. Two versions of the code each had their own mistakes | [pairs-trading](pairs-trading/) |
| Merger arbitrage | **Unfinished.** Reviewed, not verified | An accounting error and information from after the decision. It needs rebuilding | [merger-arb](merger-arb/) |
| Trend following (CTA and TSMOM) | Reviewed, not verified | Wrong data series and a shorter holdout than stated got through | [trend-following](trend-following/) |
| IPO lockup expiry | Not adopted. Reviewed, not verified | Versions are only comparable when costs match, and here they did not | [ipo-lockup](ipo-lockup/) |
| Mean reversion | Reviewed, not verified | Timing and coverage mistakes can hide inside a test | [mean-reversion](mean-reversion/) |
| Short term mean reversion (second study) | On hold because of an open data bug | A known data error has to be fixed and the tests rerun before any result means anything | [short-term-mean-reversion-2](short-term-mean-reversion-2/) |
| Volatility | Exploratory. Reviewed, not verified | Testing option ideas properly needs real option data, which was not available for this work | [volatility](volatility/) |
| Equity momentum | Not adopted. Reviewed, not verified | A fix needs the same checking as the original code | [equity-momentum](equity-momentum/) |

## Other ideas I looked at

| Idea | What was actually done |
| --- | --- |
| Spin offs | A test script was written. No saved results were found, so there is no conclusion |
| Index changes | A test script was written. No saved results were found, so there is no conclusion |
| Closed end funds | Data was collected and an early backtest was run, with saved results. A review found problems in how the data was set up, so there is no conclusion |
| Insider buying | Not adopted. The saved write up already judged it fragile. A later review found timing and data coverage problems, so I don't present the old figures |
| Supplier bottleneck | Exploratory. Scoped but not backtested because the available data didn't support a proper test |
| Earnings drift | The saved results of the first check don't pass the rule set for that check. Only partly reviewed and not rerun |
| Rates carry | Exploratory and unverified. Only partly reviewed and not rerun. The reviewed code charged no cost for buying or selling and picked its settings using the full period |

The code behind this work was built with AI assistance, and the reviews were done by AI.
