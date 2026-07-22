Paths answers a different question than a funnel. A funnel scores a sequence you already picked;
Paths reconstructs the sequence actors actually took. Pick a start event and the screen shows, for
every actor who fired it inside the window, their real ordered path from there.

## Reading the screen

Each row is one actor. The chips are that actor's events in the order they happened, and the label
under each connector is the time between the two steps. The row links to that actor's
[[The Dashboard|Subject Timeline]], so you can go from the pattern to the individual case in one
click. Page-view events are never part of a path.

## The cohort

The start event anchors the cohort: only actors who fired it inside the selected window appear, most
recent starter first. The path begins at that actor's **last** occurrence of the start event, not the
first - a row is ordered by its most recent start, so anchoring on an earlier occurrence would show a
stale journey under a recency-ordered row. Anything the actor did before that occurrence is not part
of the path.

Repeated events always fold into a single step: a run of the same event fired several times
in a row collapses so noisy tracking does not push the interesting tail of a journey off the end of
the row. This interacts with the anchor rule above - if the start event itself fired several times in
a row, the anchor walks back over that immediately preceding run and dates the path at the start of
the run, not at its last firing. The walk-back only spans a consecutive run; it stops at the first gap,
so an earlier, separate occurrence of the start event still loses to the last-occurrence rule.

Setting an end event narrows further. Paths are cut at the first time they reach it, and actors who
never get there are dropped entirely. Clearing it goes back to every path, however it ended. A start
and end event can never be the same: picking an end event equal to the current start clears the
terminus instead of showing a degenerate one-step path.

## Two truncation markers

A path can run longer than the screen renders. Which marker you see depends on whether an end event
is set:

- **No end event.** A path cut at the step cap renders an open-ended marker after the last step -
  there's more, but the screen doesn't know how much or when it ends.
- **An end event is set.** The engine keeps scanning past the cap looking for the terminus. If it
  finds it, the row survives as converted, and a counted marker (for example, "+3 events") appears
  between the last shown step and the terminus. The count is of distinct consecutive event *runs*
  that were skipped, not raw events - a run of the same event dropped between the cap and the
  terminus counts once, the same way a rendered run counts as a single step.

The two markers are mutually exclusive: the counted marker only ever appears on a path that reached
its terminus, and the open-ended marker only ever appears on one that didn't.

## Empty states

Two different empty states can show up, and they mean different things:

- **The window has no events at all.** There's nothing to pick a start event from, so there's nothing
  to reconstruct.
- **No actor completed this path.** A start (and optional end) event is selected, but no actor's
  events in the window matched it.

## Bounds

Two caps bound a single read, and hitting either one raises the same warning above the results:

- **At most 1,000 actors.** Which actors make the cut is decided by their most recent start, so a
  busy window keeps the freshest cohort.
- **At most 20,000 events read for that cohort.** Rows come back grouped by actor, so hitting this
  ceiling drops whole trailing actors rather than cutting anyone's path short.

When you see the warning, narrow the window or pick a more specific start event to get a complete
picture.

Rows are listed by when each journey started, newest first. That is a different key from the one the
cohort cap uses, so an actor can make the cut on a recent start and still appear far down the list if
the anchor rule above walked their path back to an earlier firing.

Each path renders at most 8 steps before either truncation marker kicks in. When an end event is set
and the terminus sits past that limit, the engine scans up to 1,000 of that actor's in-window events
looking for it before giving up.

The time window is one of `today`, `7d` (the default) or `30d`, the same segmented control used on
the other screens.
