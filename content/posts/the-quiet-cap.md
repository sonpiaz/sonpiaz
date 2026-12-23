---
title: The quiet cap
slug: the-quiet-cap
date: 2026-12-22
description: My terminal app's file filter said No matches for a file I could open by hand. A safety cap had stopped the search, and nothing on screen said so.
problem: A search with a safety cap that stops without saying so turns "I looked at part of it" into "it is not there".
quote: 'The cap was not the bug. The silence was.'
---

On December 17, I typed a file name into the file filter of my terminal app. It said No matches, while the same file opened fine when I clicked down the folder tree.

## Why the tree found it

The tree lists one folder per click, so it never runs into a limit. The filter walks the whole repo looking for names, and that walk had a safety cap.

It stopped after 20,000 listed entries. The repo has 22,339 entries in its first three levels, and my file sat one level deeper.

So the file could never match. The filter had not looked there.

## Why nothing said so

The filter has two searches: one over file names, one over file text. Only the text search could write a note under the bar saying it had stopped early.

A query that looks like a file name skips the text search. So the name walk hit its cap, and the screen showed a bare No matches.

The cap was not the bug. The silence was.

## Why not a bigger number

The first fix that comes to mind is to raise 20,000 to something larger. One of my agents rejected it: a count of entries is bounded by the shape of the tree.

A wide, shallow repo eats the whole budget before the walk gets one level down. Any fixed number fails on some tree, and you find out only when a person trusts the answer.

So the fix bounds the walk by time instead: 6 seconds, which is what a person typing waits for. The 200-hit cap it already had stays, and now says so.

## What it measured

The fix is merged. Every number below comes from the code on a test machine, not the app I use daily.

The agent rebuilt the repo's exact shape there, with every name but the target's replaced by a hash. A cheaper folder-reading call cut a full walk of its 898,701 entries from 11.5 to 4.3 seconds.

On the old code, the search returned 0 hits in 0.14 seconds and said nothing. On the new code, the file showed up after 0.033 seconds, and the whole walk took 3 seconds.

In that machine's home folder, the old code ran 174 to 176 seconds per query and found nothing. The new code stopped after 10 to 11 seconds and said how long it ran.

Without full disk access, the system blocked one folder listing there for about 5 seconds. A blocked listing cannot be interrupted, so the walk ends only when it returns.

## What the screen says after the fix

Every stop now reaches the screen, whichever search hit it. A bare No matches appears only after a search that covered the whole folder.

Anything less says No matches in the part searched. The next key you type cancels the walk that is still running.

The text search still has its own caps, 400 files and 20,000 entries. It now says so on screen whenever one of them stops it.

If you cap a search, bound it by time, not by a count. Then make it say so every time it fires, where the person reading the answer sees it.
