# swing — Weekly Swing Judgment

A Muse skill that judges a one-week swing trade window from two inputs:

1. a macro and rates dashboard (cycle position, yield curve, real rates, swap spreads)
2. an event calendar for the window (each event with upside, downside, and swing notes)

It decides whether to buy government bonds, a sector security or ETF, or a spot ETF — or to hold cash — and gives every candidate a buy condition, an invalidation line, an entry window, and an exit deadline inside the window.

## Files

- `SKILL.md` — the weekly swing judgment method
- `skill.yaml` — skill metadata
- `references/output-format.md` — the weekly judgment report format
- `day-trade/SKILL.md` — the U.S. day trade judgment method (long index/sector ETFs, short exposure through inverse ETFs, or flat; same-day only)
- `day-trade/skill.yaml` — day trade skill metadata
- `day-trade/references/output-format.md` — the day trade report format
- `japan/SKILL.md` — the Japan swing judgment method (index/sector ETF long, -1x inverse ETF short, JGB/gold ETF, or cash; no Japan event calendar, no leveraged ETFs, no single names)
- `japan/skill.yaml` — Japan swing skill metadata
- `japan/references/output-format.md` — the Japan swing report format

## Related

- Input dashboard shape follows the `macro-rates-monitor` skill (anthropics/financial-services, partner-built/lseg): https://github.com/anthropics/financial-services/blob/main/plugins/partner-built/lseg/skills/macro-rates-monitor/SKILL.md — the producer is source-agnostic. Without an LSEG entitlement, the `macro_dashboard` Muse skill reproduces the same format from free primary sources (FRED, U.S. Treasury par yield curve, masasikatano/dsbd), with swap spreads reported as unavailable and financial-conditions proxies shown instead.
- Event calendars are consumed as dated JSON with `asOf`, `timezone`, `events`, and `unconfirmed`, one file per month as `docs/events-YYYY-MM.json` in [masasikatano/calendar](https://github.com/masasikatano/calendar) — for example [events-2026-12.json](https://github.com/masasikatano/calendar/blob/main/docs/events-2026-12.json), [events-2027-01.json](https://github.com/masasikatano/calendar/blob/main/docs/events-2027-01.json), and [events-2027-02.json](https://github.com/masasikatano/calendar/blob/main/docs/events-2027-02.json). The skill loads every month the holding window overlaps, plus the following month for exit setting.

## Notes

- The skill judges only. It does not place orders and does not size positions unless the user supplies capital, risk tolerance, and existing positions.
- The day trade skill shares the macro dashboard and calendar inputs, adds overnight/premarket context and the ustick Potent Scan, and never holds leveraged or inverse ETFs overnight.
- Unavailable data is reported as unavailable, never as zero or neutral.
