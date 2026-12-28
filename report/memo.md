# Memo: follow every Critical incident until it is solved

Dec 28, 2026 · Khaled Hamed

For the head of IT support. Critical incidents are the most urgent and also the slowest to solve: half of them took more than 3.3 days, against 0.9 days for Moderate. I recommend that one named person follows each Critical incident until it is solved.

## What the data shows

The [log](https://doi.org/10.24432/C57S4H) (Amaral et al., 2018, UCI, CC BY 4.0) covers 24,918 incidents from one IT company, almost all from March to May 2016. The medians leave out 1,556 incidents with no solving time.

| Priority | Incidents | Median days to solve | Marked as on time |
| --- | --- | --- | --- |
| Critical | 270 | 3.3 | 5 (2%) |
| High | 408 | 1.6 | 2 (0.5%) |
| Moderate | 23,466 | 0.9 | 15,145 (65%) |
| Low | 774 | 0.2 | 651 (84%) |

## Recommendation

1. Ask the ServiceNow team when the SLA clock stops: when an incident is solved, or when it is closed.
2. For three months, name one person for each Critical incident. That is about three incidents a day.
3. Aim for a median under 2 days, against 3.3 today. If it gets there, do the same for High.

## What could make this wrong

- The on-time mark may not measure speed. 39 Critical incidents were solved within four hours, and 36 of them are still marked as late. Most incidents are closed about five days after they are solved, so the clock may run until closing.
- The monthly median for Critical already moved between 1.3 and 4.8 days, so one good month would say little. Over three months, chance alone still gives medians between 2.0 and 5.4 days.
- The file does not say what the target time for Critical is. It may be too short to meet.
- The data shows that Critical incidents are slow. It does not show why, and they may simply be harder.
