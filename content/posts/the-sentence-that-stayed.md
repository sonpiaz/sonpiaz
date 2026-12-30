---
title: The sentence that stayed
slug: the-sentence-that-stayed
date: 2026-12-29
description: A post on my affiliate directory said it listed programs by commission. One rate went up, three changes touched the data or the post, and the order stayed wrong.
product: open-affiliate
problem: A page that makes a claim about its own data goes wrong quietly when the data changes and the sentence does not.
quote: 'The data changed in one file. The claim lived in another.'
---

OpenAffiliate is my open registry of affiliate programs, with best-of posts built on top of it. Its hosting post says we "ordered them by commission," and on December 29 that stopped being true.

## How it drifted

Each post is one file with a list of programs and a few lines on how we chose them. The rates live somewhere else, in a separate file for every program in the registry.

That morning we read bunny.net's terms again, and its reward went from a flat $20 to up to $125 per referral. By the registry's own ranking, that put bunny.net above hosting.com, which pays 50%.

The data changed in one file. The claim lived in another.

## Three changes, one wrong order

Within about two hours, three changes touched either the data or that post. The first updated the rate file, and the second rewrote the bunny.net paragraph in the hosting post for its new reward.

The second change also removed an old screenshot that still showed the $20 reward. It left bunny.net in third place, below hosting.com, under a line that promised commission order.

The third change refreshed ten other posts and left the hosting post alone. Its review even caught two lists put out of order by that same refresh. None of the three checked that one sentence against the new rate.

## The fix as a test

So the same day we added two tests that read the claim first and then check the data:

- A post that says it is ordered by commission fails if a lower-ranked program stands above a higher one.
- A post or guide that says its programs approve automatically fails if one listed program does not.

The order test caught the hosting post, the one page all three changes had left wrong. Both tests fail on the old wrong copy and pass on the copy that is live now, where bunny.net stands second.

## The rule it set

If a program's rate or approval changes, the post that makes the claim changes in the same pull request. The test is what makes that rule real instead of a note in a style guide.

Each test also counts how many pages still use its wording: at least 4 for approval, at least 5 for order. If someone rewrites the sentence, the test fails instead of quietly checking nothing.

## What a test did not catch

Reading terms again that day also turned up drift in plain copy. Six programs had blog copy that no longer matched their terms, and no test pointed at any of it.

Those were found by reading each brand's own page again. The tests cover claims you can state as a rule; the rest still needs a person.

If your page says something about its own data, write that sentence down as a test too. Otherwise the data moves, the sentence stays, and readers trust the one part that is wrong.
