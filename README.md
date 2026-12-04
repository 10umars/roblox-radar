# Undervisited Radar

An offline program that reads one snapshot of Roblox game records and
ranks the games under 25,000 visits that are likeliest to pass 100,000
visits within the next 30 days.

## Entry point

`main.py` (Python 3, standard library only). For each test it reads the
snapshot from `/input/<id>.in` and writes `{"ranked": [...]}` to
`/output/<id>.out` — at most 10 eligible ids, surest first, possibly
none. It runs in about a tenth of a second and is deterministic: two
runs over the same snapshot write the same bytes.

## How the model works

Every eligible game becomes a 29-number feature vector:

- **Trajectory (19).** Two damped-exponential projections of the next
  30 days (the log-linear trend of the last 14 days, extrapolated with
  the daily growth factor capped at 1.04 and 1.08 and its premium
  decaying), a flat projection at the last-3-days level, the recent
  level against the daily rate the game still needs, trend slopes
  (whole window, last week, acceleration between them), convexity of
  the log series, second-half vs first-half growth, favorites share and
  average session length (the noisy staying-power signals), spike shape
  (peak-day share, last day vs peak, best 3-day burst, last day's share
  of the week), size, age, youth, and active days.
- **Standing (4).** The game's percentile among the snapshot's eligible
  games on the gentler projection, the flat projection, the trend and
  the favorites share.
- **The week (6).** Platform-wide drift of total daily visits (second
  half of the window vs first) over all games, over established games
  and over eligible ones; the share of eligible games trending up; the
  90th-percentile trend; the share whose last week beat their first.
  The kind of week — quiet, normal, viral, or one where nothing breaks
  out — is not written in the snapshot; it shows in these numbers.

A gradient-boosted ensemble of 150 depth-3 decision trees turns the
vector into a breakout probability. It was fitted offline on the
contest's twelve public practice snapshots (2,298 eligible games with
known 30-day outcomes) with logistic loss; the trees ship in `main.py`
as data and are applied by a small tree-walking function.

List length is chosen, not fixed, because the score divides by the
longer of the list length and the true breakout count. The
probabilities are summed into an expected count S; a small regression
on S, the platform drift and the grower share estimates the week's
breakout count; the list runs to 0.8 of that estimate (never more than
10). A week with drift under 1.08 and expected count under 1.7 is
answered with an empty list — on a week where nothing breaks out, that
is the only answer that scores.

## Validation

On the contest's 13 public examples, scored with the kit's own
checker: the brief's example scores 1.0 with exactly `["g114"]`, the
nine breakout practice weeks score 0.47–1.0 (bar 0.4), and the three
dead weeks score 1.0 with empty lists. Leave-one-week-out cross-
validation of the same pipeline (each week's model trained without it)
totals 7.2 of 12, with the dead weeks still called correctly; the one
clear miss is a quiet week whose two breakouts sit outside the held-out
model's top ten.

## Layout

- `main.py` — the whole program, model included.
- `.makefun/owner.json` — the entrant wallet claim file.
- `LICENSE` — MIT.
