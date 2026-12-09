---
title: Reopen the old save
slug: reopen-the-old-save
date: 2026-12-08
description: A fix for garbled panes made my terminal app crash at every launch, but only on a save file the installed build writes. The release gate never opened one.
problem: A release gate that launches a new build on fresh state never meets the save files users already have. A crash that only an old save can trigger ships green.
quote: 'The save file does not change between launches, so neither does the crash.'
---

On December 6, two builds of my terminal app crashed at every launch on my Mac mini. The cause was a fix I had merged two days earlier.

## The first fix

My terminal app runs my agents in panes, grouped into tabs. A pane spawned into a tab that was off screen used to start at 80 by 24 cells.

It then got another size while staged off screen, and its real width only when its tab showed. The agent inside drew at three widths, and its history came out garbled.

The fix gave such a pane its expected size before it starts. A small function works out that size from the tab's grid and the active tab's measurements.

## The second read

At launch the app rebuilds every tab and pane from a save file on disk. Until that rebuild finishes, its list of tabs is still empty.

The new size function read the active tab, and restore reached it while the list was empty. Reading an entry from an empty list in Swift does not return nothing; the app traps.

That path only runs when a saved pane has no size at all. The installed build saves a size for every pane that has been on screen once.

## The save that has no size

The installed build saves no size for a pane spawned into a hidden tab and never shown. One agent started that way before a quit was enough.

A test that reopened such a save crashed 4 times in 4 relaunches, all with the same stack. The save file does not change between launches, so neither does the crash.

The next build would have died on its first launch on my main machine. The crash sits inside startup, in the read of that file, so no later code ever ran.

## Why the gate passed

Every build goes through a release gate before it reaches my machine. That gate passed, because no test in it reopened a save the installed build had written.

The gate tested the new code against new state, never against old. The crash only lived in old state, written by the build already installed on my machine.

There was one more miss on the way to the fix. A red test first got called stale, as if the test deck had hung; the deck had crashed.

## What changed

The size function now returns nothing until the tab list holds the active tab. The pane starts at the default size and gets its real one when it is staged or shown.

The bigger change is in the gate. The gate now reopens a save the installed build's own code wrote, and the broken version fails it.

Before calling a red test stale, my agents now list the crash reports macOS wrote for that minute. A crash leaves its report file there within a few seconds.

A separate reviewer agent found gaps in three rounds, each time in the test's own cleanup. A second review of the merged code passed in one round, with only minor notes. The broken builds never reached my main machine.

If your app restores anything at launch, let the build your users run today write a save. Make your next build open that save before it ships.
