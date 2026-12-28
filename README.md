# IT incident analysis: which support tickets take longest?

Critical incidents are the most urgent, and the slowest to solve. Half of them took more than **3.3 days**, against 0.9 days for Moderate and 0.2 for Low.

![The dashboard: Critical incidents take a median of 3.3 days, the longest of the four priorities](images/dashboard.png)

**Interactive version on Tableau Public:** [dashboard](https://public.tableau.com/app/profile/khaled.hamed3036/viz/ITIncidentDashboardandStory/Incidentdashboard) and [story](https://public.tableau.com/app/profile/khaled.hamed3036/viz/ITIncidentDashboardandStory/Incidentstory)

**Recommendation:** name one person to follow each Critical incident until it is solved. That is about three incidents a day. Do it for three months and aim for a median under 2 days. Before that, check how the SLA is measured (see Limits).

- [Tableau workbook](dashboard/it-incidents.twbx): the dashboard, and a story with six questions and what to do about each
- [PowerPoint](report/it-incidents-story.pptx): the same story in eight slides, with likely questions in the notes
- [One-page memo](report/memo.md) for the manager

## Data

- **Source:** Amaral, C., Fantinato, M., & Peres, S. (2018). *Incident management process enriched event log* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C57S4H
- **Licence:** CC BY 4.0. The CSV is not in this repository. The Tableau workbook holds one row for each incident, with the days to solve added.
- **Size:** 141,712 events for 24,918 incidents, 36 columns, anonymised, from one IT company's ServiceNow system.

## Questions and answers

**1. Which priorities and categories take longest?**

![Median days to resolve, by priority](images/median-days-by-priority.png)

| Priority | Solved incidents | Median days | Marked as on time |
|---|---|---|---|
| Critical | 270 | 3.3 | 5 of 270 (2%) |
| High | 408 | 1.6 | 2 of 408 (0.5%) |
| Moderate | 22,010 | 0.9 | 15,145 of 23,466 (65%) |
| Low | 674 | 0.2 | 651 of 774 (84%) |

Among the larger categories, Category 34 is the slowest: 499 solved incidents with a median of 16.9 days. It has 2% of the solved incidents and 16% of all the days spent waiting.

**2. Do incidents that move between teams, or are opened again, take longer?**

Overall, yes. The median is 0.03 days with no move, 1.8 with one, 4.3 with two and 6.1 with three. Inside Critical it goes the other way: 4.0 days with no move and 2.9 with one. So a move goes with a longer time for most incidents, and the data does not show that it causes the delay.

Incidents opened again once have a median of 8.9 days, against 0.9 for the others. There are only 244 of them.

**3. When do incidents open?**

Monday is the busiest day (5,947) and 9:00 the busiest hour (3,014). Saturday and Sunday together have 1,202.

![Incidents opened, by hour of day](images/incidents-by-hour.png)

Busy does not mean slow. Monday's median is 0.9 days, the same as Thursday's. Friday is the slowest day, with 2.7.

**4. What would I change first?**

I first thought of more staff on Monday mornings, because that is when most incidents arrive. Then I checked, and Monday is not slower than other days. Critical incidents are, so I would start there.

**5. How will I know that it worked?**

One good month would say little, because the monthly median for Critical already moved between 1.3 and 4.8 days. Over three months, chance alone still gives medians between 2.0 and 5.4 days. So the target is a median under 2 days. The calculation is in [`3_trial_target.ipynb`](notebooks/3_trial_target.ipynb).

## Method

1. Read `?` as a missing value.
2. Keep the last event of each incident, so that one row is one incident. Counting events would count the same incident several times.
3. Time to solve = `resolved_at` minus `opened_at`, in days.
4. Compare medians, because a few incidents took months. The mean over all is 7.4 days and the median 0.9.

## Limits

- **The on-time mark may not measure speed.** 39 Critical incidents were solved within four hours, and 36 of them are still marked as late. 86% of solved incidents were closed about five days after they were solved, so the clock may run until closing. The file does not say.
- The target time for each priority is not in the file.
- 1,556 incidents have no solving time and are left out of the medians.
- 98% of the incidents were opened in March, April and May 2016, so there is no yearly pattern here.
- Categories are anonymised, so nobody can say what "Category 34" is.

## How to run it

1. Download the CSV from the UCI link above and put it in `notebooks/`.
2. Run [`notebooks/1_prepare.ipynb`](notebooks/1_prepare.ipynb), then [`notebooks/2_analysis.ipynb`](notebooks/2_analysis.ipynb) and [`notebooks/3_trial_target.ipynb`](notebooks/3_trial_target.ipynb). They need Python with pandas and matplotlib.
3. Open the dashboard in Tableau Desktop or in the free Tableau Public app, version 2026.3 or newer. It has its own data.

---

**Author:** Khaled Hamed ([LinkedIn](https://www.linkedin.com/in/khaled--hamed/))
