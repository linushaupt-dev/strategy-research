# Volatility

**Status: Exploratory. Not verified.**

## The idea

Earn income by selling protection against large market moves, and separately look at buying
protection against crashes.

## What was done

* Several separate studies.
* One planned test was stopped because real historical option data was not available.

## What the review found

* The studies that were checked priced options with a model, or used published index series,
  not a history of real option quotes.
* In one study the settings were picked using the same years later described as a holdout.
* In one calculation the cost of buying protection was never charged.

## What this does and does not tell us

Modelled prices can be far from what could really be traded, so none of this shows what could
be earned. Testing it properly needs real option quotes.

## Not checked or not rerun

The review read the volatility scripts. Most code that uses their output, and charts, were not
read.

* Nothing was rerun. No corrected result exists.
* Index data quality and the effect of the pricing assumptions were not checked a second time.

## Why there is no code or numbers here

The code holds the assets, rules and settings. The old results are not reliable enough to show.

## My role and AI assistance

The strategy, rules and research tests are my design. The code was built with AI assistance.
The review was done by AI, not by me.
