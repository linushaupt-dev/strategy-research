# Merger arbitrage

**Status: Unfinished. Not verified.**

## The idea

After a takeover is announced, the target often trades below the offer. The question is whether
that gap pays enough for the risk that the deal falls through.

## What was done

* Code to prepare deal data, a model estimating whether a deal completes, and a trading
  simulation. There is saved output for each main stage, from data preparation to the trading
  simulation, but the work was never finished or verified. The review did not rerun it.

## What the review found

* The simulation counts some money twice while certain trades are open, which inflates the
  account value. The code uses that value to set trade sizes, daily returns and risk figures,
  so all three are affected.
* Some inputs and the timing use information that would not have been available when the
  decision was made.

## What this does and does not tell us

The existing results cannot be used in either direction. They do not show that the idea works
and they do not show that it fails. It needs rebuilding and retesting.

## Not checked or not rerun

The review read all of this strategy's scripts. Charts, the stored model and raw data files were
not opened.

* Nothing was rerun. No corrected result exists.
* The underlying deal data is licensed and was not checked field by field for when it became
  known.

## Why there is no code or numbers here

The code holds the assets, rules and settings. The old results are not reliable enough to show.

## My role and AI assistance

The strategy, rules and research tests are my design. The code was built with AI assistance.
The review was done by AI, not by me.
