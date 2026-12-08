# Output format — U.S. Day Trade Judgment

Write the report in this order. State the as-of time of every price and
series, and give session times in both ET and JST.

## Conclusion

One or two lines. Trade long, trade short through inverse ETFs, trade only
after the event, or no trade today — and the single primary setup if its
condition is met.

## Why flat is the default (or why today is tradable)

Two to four bullets, each tied to an input:

- the day's binary events and how they split the session, with times
- the overnight gap versus the average daily range, and what has already
  travelled
- the macro regime from the dashboard, with numbers
- the asymmetry count — independent downside triggers versus what the
  upside needs

## Candidate table

| Rank | Candidate | Price (as of) | Entry condition | Invalidation | Time stop |
|---|---|---|---|---|---|
| 1 | Cash (flat) | — | Default, kept unless a condition below is met | — | — |
| 2 | ... | ... | Observable intraday level plus volume | Level from its own structure | Clock time ET/JST |

Rejected candidates go below the table with a one-line reason each — for
example leveraged decay with no confirmed downtrend, a binary event
landing directly on the sector, or a gap already travelled.

## Scenario table

| Scenario | Subjective probability | Action | Instrument |
|---|---|---|---|
| Release passes, opening range holds | ...% | Trade the primary setup | ... |
| Release surprises hawkish | ...% | Flat, or inverse ETF on confirmation | ... |
| Choppy, no range break | ...% | No trade | Cash |

Probabilities are labelled subjective and sum to about 100 percent.

## Session timeline

One line per decision point: premarket check, open, opening-range
completion, each binary event, time stops, hard exit before the close.
End with the flat-by time for leveraged and inverse ETFs.

## Limits and next step

State what the judgment does not know — capital, risk tolerance, account
type and its day-trading constraints, existing holdings — which data are
delayed or substituted, and which series were unavailable. Name the next
decision point inside the session.
