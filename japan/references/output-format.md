# Output format — Japan Swing Judgment

Write the report in this order. State the as-of date of every price and
series, and give U.S. event times in JST.

## Conclusion

One or two lines. Hold long, hold short through an inverse ETF, hold
defensive, or stay in cash — and the single primary candidate if its
condition is met.

## Why cash is the default (or why this window is holdable)

Two to four bullets, each tied to an input:

- the U.S. binary nights inside the window and which Tokyo closes
  precede them
- the yen regime and Japan 10Y level, with numbers
- Nikkei and TOPIX versus their 200-day averages
- the asymmetry count — independent downside triggers versus what the
  upside needs

## Candidate table

| Rank | Candidate | Price (as of) | Buy condition | Invalidation | Exit deadline |
|---|---|---|---|---|---|
| 1 | Cash | — | Default, kept unless a condition below is met | — | — |
| 2 | ... | ... | Observable at a Tokyo close or open | Level from its own structure or regime variable | Earlier of window end and pre-binary Tokyo close |

Rejected candidates go below the table with a one-line reason each —
for example thin volume, a U.S. binary event landing on the sector, or
the gold ETF's currency leg working against the hedge.

## Scenario table

| Scenario | Subjective probability | Action | Instrument |
|---|---|---|---|
| U.S. events pass, yen stable | ...% | Hold the primary candidate | ... |
| U.S. event surprises hawkish | ...% | Flat before the night, re-judge after | Cash |
| Yen strengthens sharply | ...% | Inverse ETF on confirmation | 1357 |

Probabilities are labelled subjective and sum to about 100 percent.

## Execution timeline

One line per date: entry window, each pre-binary Tokyo close where the
position goes flat, re-judgment points, exit deadline last.

## Limits and next step

State what the judgment does not know — capital, risk tolerance, existing
holdings — that there is no Japan event calendar input by design, which
data are substituted, and which series were unavailable. Name the next
re-judgment point.
