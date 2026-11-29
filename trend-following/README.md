# Trend following (CTA and TSMOM)

**Status: Not verified.**

## The idea

Follow markets that have been moving steadily in one direction.

## What was done

* Several versions were built, on more than one data source.
* The project notes record that an early version used future information, and that this was fixed.

## What the review found

* Some price series were quoted in a different currency from the one their names suggested.
* One holdout test lost its first stretch to warm up, so it covered less time than stated.

## What this does and does not tell us

These problems mean the old results cannot be relied on. They say nothing either way about
whether trend following works.

## Not checked or not rerun

The review read this strategy's own scripts. Code that only uses their output was read in part,
and charts and some stored data were not read.

* Nothing was rerun, and the size of the effect of these problems is unknown.
* The recorded fix for future information was not checked a second time.
* Other possible data problems were reported and were not checked a second time.

## Why there is no code or numbers here

The code holds the assets, rules and settings. The old results are not reliable enough to show.

## My role and AI assistance

The strategy, rules and research tests are my design. The code was built with AI assistance.
The review was done by AI, not by me.
