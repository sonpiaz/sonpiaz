---
title: The shuffled hash
slug: the-shuffled-hash
date: 2026-12-25
description: A CMS I run compared its whole database schema again on about half of its starts, and rewrote a default nobody changed. It began with a hash over an order nobody fixed.
problem: A hash that decides whether work runs is only as stable as the order of what goes into it.
quote: 'The schema never changed. Its hash did.'
---

One of my products runs on Strapi 5 over PostgreSQL. On about half of its starts, as the bug report counted them, it rewrote a column default nobody had touched.

## What it did

Each such start sent 8 `ALTER TABLE` statements to two tables that hold reward terms. Every one set the same default the column already had.

No stored value ever changed. But each statement takes an exclusive lock, so a deploy could make reads of those terms wait.

You can see this on your own server by logging the SQL it sends at start. Look for `ALTER TABLE` on a schema you did not change.

The schema never changed. Its hash did.

## Why it compared at all

Strapi skips the full schema comparison when a stored hash of the schema matches. That hash is built from the components in the order Strapi registers them.

Strapi registers them in the order a file search returns the files. That order is not fixed, so from one start to the next the same schema produced a different hash.

A different hash means the full comparison runs, and that alone would alter nothing.

## Why it altered a table

The second bug only shows up once the comparison runs. PostgreSQL reports a text default as `'brand'::character varying`, with the type cast attached.

Strapi compares that with the plain `'brand'` from the model, sees two different strings, and sets the default again. Same value, new lock.

So one bug decided when the comparison ran, and the other turned every comparison into writes.

## The fix

Two small changes, each one aimed at a single cause:

- The components are put in one sorted order before Strapi builds the models from them.
- A text default is read without the cast, so a default that really differs is still changed.

The first start after the fix may compare once more, because the stored hash came from the old order. That start alters nothing.

## What it measured

The fix is in review, not shipped yet. Every number below comes from 13 real server starts on PostgreSQL 16, with the component files loaded in three different orders.

On the old code, a start in the same order as the last one sent 0 statements. A start in another order sent all 8 `ALTER TABLE` statements.

On the new code, every order sent 0. So did the first start on a database the old code had made, and going back to the old code still started.

If a hash decides whether work runs, sort what goes into it. Then compare values in one form, or the work you skipped comes back as writes.
