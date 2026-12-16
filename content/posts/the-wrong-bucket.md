---
title: The wrong bucket
slug: the-wrong-bucket
date: 2026-12-15
description: A guard on my night job read its weekly limit from a usage screen. A fix made it print a number again, from a row the job never spends.
problem: A job that gates itself on a number scraped from a CLI screen can read a confident number from the wrong row, and nothing fails.
quote: 'Before the fix, the guard was off. After it, it was wrong.'
---

At 04:31 on December 12, a night job on my Mac mini ran with its safety check off. Its log said the pool guard was not applied, because the number it needed read as unavailable.

## The guard

The job writes talk pages with Claude Code and runs three times a day. Before each run, a small guard checks how much of the weekly limit is left.

If less than 15% is left, the guard skips that run and logs the number it read. It did not ask Claude Code; it read a table my terminal app prints, one row per login.

## The new row

By December 11, the usage screen had a new `day N of 7` segment in its all-models line. My terminal app's parser wanted `resets` right after `% used`, so it dropped that line without a word.

For three of my four logins, the table showed only a per-model row like `Weekly · Fable 98%`. The guard's pattern expected a percent right after `Weekly`, so it found no number at all.

So it logged the pool as unavailable, and the job started without its 15% floor. That part is by design: when the guard cannot read the number, the job runs anyway.

## The fix that read the wrong row

One of my agents rewrote the pattern that night, and it went live after the 04:31 run. The version read the number after `Weekly · Fable` and passed 11 of 11 tests and a review.

The next morning the same agent checked its fix against the real usage screen. Fable is a per-model bucket, and the job runs Opus, which spends the all-models week.

On one login the guard now said 96% left, while the all-models week had 77%. On a second login it said 86% left, while the all-models week had only 62%.

Before the fix, the guard was off. After it, it was wrong.

A visible warning that the guard is off beats a confident number that nobody will question. With the wrong row, the 15% floor could pass a login whose real week was almost gone.

The fix also had a second gap, one its own tests had hidden from the start. They used the default config folder; the real job passes an empty one and still got unavailable.

## The same drop, on my screen

The same drop showed up in my terminal app's fuel panel, the one I read by eye. It showed the Fable row alone: 97% left on one login, on a week that was 93% used.

## What changed

The guard now asks Claude Code directly, under the exact login and settings the job will run with. It reads one line, `Current week (all models): N% used`, and ignores every other row on the screen.

A test against the real screen that morning read 7% left on one login; the guard said skip. The other two logins read 60% and 77% left, and for both the guard said run.

The login picker that chooses which login a job spends now ranks by the all-models week too. My terminal app's parser fix is merged, not installed yet, so the panel still drops that line.

The guard's tests now hold the real December 12 text; a copy reading the Fable row fails 10. A copy that skips the job whenever it cannot read the screen fails as well.

If your job trusts a number from a screen made for people, check which bucket it counts. Then read it from the same login, with the same settings, that the job will actually spend.
