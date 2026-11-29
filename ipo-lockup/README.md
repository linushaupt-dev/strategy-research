# IPO lockup expiry

**Status: Not adopted. Not verified.**

## The idea

After a company lists, some holders may not sell for a while. The question is whether the price
behaves differently around the time they can.

## What was done

* Two main versions and several side studies.

## What the review found

* The later version left out two kinds of trading cost that the first one charged, so the two
  cannot be compared.
* A safety check in one side study could never have switched on, because its input file held no
  values. The code that measured its effect also had a reversed sign.

## What this does and does not tell us

Any improvement from the first version to the second cannot be trusted. This does not settle
whether the effect exists.

## Not checked or not rerun

The review read this strategy's own scripts. Some code that uses their output, charts and some
documents were not read.

* Nothing was rerun. No corrected result exists.
* Other review findings on this work were not checked a second time and are left out.

## Why there is no code or numbers here

The code holds the assets, rules and settings. The old results are not reliable enough to show.

## My role and AI assistance

The strategy, rules and research tests are my design. The code was built with AI assistance.
The review was done by AI, not by me.
