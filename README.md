# Undervisited Radar

A small offline program that reads one snapshot of Roblox game
records and names the games most likely to break out: the ones still
under 25,000 visits today that look set to pass 100,000 visits within
the next thirty days.

## Running it

`main.py`, Python 3 standard library only, no arguments. The grader
places one snapshot at `/input/<id>.in`; the program writes
`{"ranked": [...]}` to `/output/<id>.out` — at most ten eligible ids,
surest first, and possibly none at all. A run takes well under a
fifth of a second, and the output is deterministic: the same snapshot
always produces the same bytes.

## How a snapshot becomes a ranking

Every eligible game (visits under 25,000) is reduced to 29 numbers.

**Nineteen describe the game's own last two weeks.** Two projections
continue the log-linear trend of its daily visits across the next
thirty days, with the daily growth factor capped (at 1.04 for the
cautious one, 1.08 for the bolder) and the excess growth decaying
each day; a third projection simply holds the last three days flat.
Around those sit the trend itself (whole window, last week, and the
acceleration between the two), the convexity of the log series, the
second half of the window against the first, the recent level against
the daily rate the game still needs, and the spike anatomy — the peak
day's share of the fortnight, the last day against that peak, the
best three-day burst, the last day's share of the last week. Two
fields carry the staying-power signal the brief points at: favorites
as a share of visits, and average session length. Size, age, a
just-released flag, and the count of active days complete the set.

**Four numbers give the game its standing among the snapshot's
eligible games**: its average-rank percentile on the cautious
projection, the flat projection, the trend, and the favorites share.

**Six describe the week.** Total daily traffic's drift between the
first and second halves of the window — across all games, across
established games, and across eligible ones — plus the share of
eligible games trending steeply up, the 90th-percentile trend, and
the share whose last week beat their first. Whether the week is
quiet, normal, viral, or one where nothing breaks out is never
written down; these numbers are where it shows.

A gradient-boosted ensemble of 150 depth-3 trees, fitted with
logistic loss on the twelve public practice snapshots (2,298 eligible
games whose thirty-day outcomes are known), turns the 29 numbers
into a breakout probability. The fitted trees are embedded in
`main.py` as data and applied by a short tree-walking function.

**The list length is chosen, not fixed**, because the score divides
by the longer of the list and the true breakout count: padding the
list costs points, and on a week where nothing breaks out any pick
at all scores zero. The probabilities are summed into an expected
count; a small regression on that sum and the week's drift and
climber share estimates the week's breakout count, and the list
stops at seven tenths of the estimate. A week whose platform drift
stays under 1.08 while its expected count stays under 1.7 is answered
with an empty list.

## Fitting and validation

The fitting pipeline lives in `work/` (`train.py` fits the ensemble
and the count regression, `diag.py` compares policy variants on
held-out weeks, `embed.py` splices the fitted model into `main.py`,
`validate.py` re-runs the shipped program against the kit's
checker). The gate and list-scale constants were picked on
leave-one-week-out pipeline scores, not on the fitted weeks
themselves: the full pipeline, retrained twelve times with one week
held out each time, totals 7.58 of 12, with all three dead weeks
called correctly. On the public examples, scored with the kit's own
checker, the brief's example scores 1.0 with exactly `["g114"]` and
the twelve practice weeks score 0.47–1.0 against a bar of 0.4.

The honest weakness is the one the brief warns about: a few games
sit flat in the snapshot and only start rising afterwards, and no
feature can see them. In held-out validation one quiet week's two
breakouts both sat outside the model's top ten and that week scored
zero; quiet weeks at a high bar are where this entry is likeliest to
drop points.

## Layout

- `main.py` — the program, fitted model included.
- `work/` — the offline fitting and validation pipeline.
- `.makefun/owner.json` — the entrant wallet claim file.
- `LICENSE` — MIT.
