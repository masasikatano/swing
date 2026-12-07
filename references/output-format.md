# Output format — Weekly Swing Judgment

Write the report in this order. State the as-of date of every price and series.

## Conclusion

One or two lines. The default position for the window, and the single ranked first candidate if conditions are met.

## Why nothing is bought in advance

Two to four bullets, each tied to an input:

- event concentration inside the window, with dates and times
- what the market already prices in, and therefore what would actually be a surprise
- the macro headwind or tailwind, with the numbers from the dashboard
- the asymmetry count — how many independent downside triggers versus what the upside needs

## Candidate table

| Rank | Candidate | Price (as of) | Buy condition | Invalidation |
|---|---|---|---|---|
| 1 | Cash | — | Default, kept unless a condition below is met | — |
| 2 | ... | ... | Observable, after the events | Level from its own support or yield level |

Rejected candidates go below the table with a one-line reason each — for example duration too large for a one-week window, or a binary event landing directly on the sector.

## Scenario table

| Scenario | Subjective probability | Action | Instrument |
|---|---|---|---|
| Hawkish surprise | ...% | Buy nothing | Cash |
| Priced-in outcome, releases pass | ...% | Buy on the condition | ... |
| Growth scare deepens | ...% | Hedge only | ... |

Probabilities are labelled subjective and sum to about 100 percent.

## Execution timeline

One line per date in the window: what is watched, what is decided, and the last entry window. End with the exit deadline, set before the next event cluster after the window.

## Limits and next step

State what the judgment does not know — position size, risk tolerance, existing holdings — which data sources were substituted, and which series were unavailable. Name the next re-judgment point, when the event outcomes are known and the buy conditions can be checked.
