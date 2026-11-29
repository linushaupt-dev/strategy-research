# Pairs trading

**Status: Did not work as tested.** Research only, never traded.

## The idea

Find two things that tend to move together, and bet on the gap closing when they drift apart.

## What was done

* A walk forward backtest: pairs and their settings are chosen on one period and then tried on
  the next.
* A second, separate version of the same idea with a different design.
* In an AI review, the first version was rerun without changing any setting. It reproduced the
  saved results.

## Main takeaways

* The walk forward version lost money, and it was still not positive with trading costs set
  to zero.
* Passing a statistical test on past data did not mean the relationship held afterwards.
* With many pairs tested, a few will look related by chance.

## Mistakes found in review

All of the pairs scripts were read in the review.

* First version: a position still open at the end of a test window was never charged its exit
  cost. Also, log returns were used as if they were simple returns. Correcting both did not
  change the conclusion.
* Second version: the stop loss never did anything. It was meant to close a trade when the gap
  kept widening against it, but it checked the opposite direction, where the normal exit had
  already closed the trade. A losing trade had no limit. A corrected copy changed the results
  only slightly, and the conclusion stayed the same.
* Second version: the final settings were picked after looking at the whole period, so that
  period is not a clean test. Pairs were also chosen by hand with hindsight.
* Second version: it spreads each period's return evenly across days, which makes the daily
  series look smoother than it was.

## Limits

* Free public data, which can be revised.
* Fills, borrow costs and short availability were not modelled in a realistic way.

## Why there is no code or numbers here

The code holds the asset list, the rules and the settings, which are private. No performance
numbers are published here.

## My role and AI assistance

The strategy, rules and research tests are my design. The code was built with AI assistance.
The review was done by AI, not by me.
