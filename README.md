# Weekly vaccination site selection in an outbreak: data

This repository holds data for the paper "Weekly Vaccination Site Selection in an Outbreak: Structural Results and Phase-Aware Planning" by Ehsan Ardjmand, Shahryar Rahnamayan, and Felipe Aros-Vera (manuscript, 2026).

In a measles outbreak, a health department has a few vaccination teams. The paper asks which sites to open each week, and when the last team-week should wait for new reports. It uses reported cases of 49 states and studies the choice of sites in Indiana.

All seasons in `results/` are simulated. Only the reported cases are real. The paper defines the policies and all terms.

## Files

### Inputs

| File | Content |
|---|---|
| `inputs/measles_reports_by_area_and_week.csv` | New reported measles cases by area and week, January 2025 to December 18, 2026, as used for the fit. Weeks end on a Friday. If an area and week are not listed, the area had no case in this week. Mississippi and New Hampshire had no case and have no row. South Carolina ends on April 24, 2026: its later weeks are missing and not zero. |
| `inputs/counties.csv` | Counties of the 49 states: FIPS code, people in 2025, and center of population in 2020. `area` is the unit of the case reports: the county, or a group of counties in states that report groups. An area name can occur in several states, so use `state` and `area` together. |
| `inputs/indiana_neighborhoods.csv` | The 1,689 census tracts of Indiana that the paper calls neighborhoods: people in 2020 and their center. |
| `inputs/indiana_school_sites.csv` | Places of the 1,821 candidate sites that are schools. |
| `inputs/fitted_numbers.csv` | Table S13: fitted numbers of the weekly law, with 95% intervals, for three versions of the law. |

### Results

| File | Content |
|---|---|
| `results/artificial_problems.csv` | Figure 4 and Table S5: the 75 artificial problems, with the waiting ratio and the averted cases of the policies. |
| `results/states_one_team_week.csv` | Figure 5, Tables S6 and S7: 48 states and three start dates with one team-week left, with the waiting ratio, its side, and the averted cases of the policies. |
| `results/four_states_more_team_weeks.csv` | Table S8: four states with 6 and 24 team-weeks, with the waiting ratio of the last one, and the averted cases of the act-now plan (1,024 futures), the improved plan, and both agents. |
| `results/indiana_policies.csv` | Tables 5, S9, and S16: net averted share of every policy in Indiana, and the lead of phase-aware planning over it. |
| `results/indiana_other_settings.csv` | Table S10: net averted share of phase-aware planning in Indiana with 120 people per team, and its lead over three policies, if one assumption changes. It uses the first 400 seasons of each start, so the main case is 4.8% here and 5.0% in `indiana_policies.csv`. |

### Figures

| File | Content |
|---|---|
| `figures/figure_overview.csv` | Figure 1: the plotted numbers of each part, for Indiana on October 30, 2026. The column `part` names the part of the figure. The `draws of the phase` count the draws of the estimate in each range; the two ranges at the ends also hold all draws beyond them. The `recent cases` are a weighted mean of five weekly counts, in 256 simulated futures. The value of a protected person is given in classes: 0 is under 3, 1 is 3 to 6, 2 is 6 to 10, and 3 is over 10 averted cases for each 100 people at risk whom a clinic reaches. |
| `figures/figure_phase.csv` | Figure 2. Panel a: expected weekly cases and phase of one area with 20 recent cases at a constant spread. Panel b: reported cases in Texas in 2025, with the phase estimated from the reports of earlier weeks. |
| `figures/figure_propositions.csv` | Figure 3. Panel a: averted share in percent by protected week. Panel b: value of a protected person by phase, relative to the value at the threshold with 26 weeks left. |
| `figures/figure_training.csv` | Figure S1: lead of an agent over the expected-cases rule in the check seasons, in points, by training round. |
| `figures/figure_teams.csv` | Figure S2(a): pooled net averted share in percent by number of teams (120 people per team, first 400 seasons of each start). |
| `figures/figure_worth_of_the_phase.csv` | Figure S2(b): lead of phase-aware planning over plain planning by start, in points, with 95% intervals. |
| `figures/figure_model_fit.csv` | Figure S5: reported cases, with the middle value and the 90% range of the model for one week, in the weeks with an open outbreak. |

## Columns

Names that end in `_low` and `_high` are the limits of an interval. It is a 95% interval if no other level is given. Names that end in `_se` are standard errors.

**Artificial problems and states**

- `value_of_acting_now` is the mean number of cases that one team-week averts if it is used today in the best area. `value_of_waiting` is the mean number if new reports choose the week and the area. `waiting_ratio` is the second value divided by the first.
- In the states, a team-week serves 219 people of one area, without travel and moves. The value of waiting comes from our waiting rule there, so the true ratio can be higher.
- In the artificial problems, both values are exact, and one clinic of two weeks takes the place of the team-week. The act-now plan averts `value_of_acting_now`. `recent_cases_today`, `spread_today`, and `phase_today` belong to the only area with cases today. `cases_from_outside` is the mean number for each area and period of two weeks.
- `side` is `wait` or `act` if the 95% interval of the ratio excludes one, and `not clear` otherwise.
- `start` is the last Friday with real reports. `areas` is the number of areas of the state.
- `averted_...` is the mean number of averted cases of a policy. In the states, it comes from 2,000 test seasons of 26 weeks, and `value_of_acting_now` comes from a larger set of other seasons. The two numbers of the act-now plan therefore differ by chance. If `averted_plain_agent` is empty, no plain agent was trained.
- `gain_of_phase_aware_agent` is the mean number of averted cases of the phase-aware agent, over five trainings, minus that of the act-now plan. `gain_p` is the p-value of a two-sided t test of this gain. `trainings_with_a_gain` counts the trainings with a positive gain.
- `agent_better` is 1 if the interval of the gain lies above zero and at least four of the five trainings have a gain.
- `state_had_earlier_agents` is 1 for Texas, California, Indiana, and Pennsylvania. The test of the paper uses only the 132 rows with 0.
- `phase_aware_agent_against_act_now_plan` is `better` or `worse` by the rules of the paper (Section 7.1, and Section S3.12 of the supplement), and `neither` otherwise.
- `trial_not_a_test` is 1 in the two rows of an earlier trial, which the paper does not count as a test.

**Indiana**

- `pooled_share_percent` is the net averted share in percent. We subtract 0.2 cases from the averted cases for every team that arrives at a site, and divide by the cases without clinics. Both sums run over the seasons of all three starts and both travel values. `share_from_` and a date give the share for one start.
- `lead_of_phase_aware_planning` is the share of phase-aware planning minus the share of the policy, in points. One point is 1% of the cases without clinics. `interval_percent` is the level of the interval from `lead_low` to `lead_high`. The lead is empty in the rows of phase-aware planning itself.
- `response_exponent` is `fitted` (0.68, 1,000 seasons for each start) or `one` (400 seasons for each start).
- Three teams work each week if no other number is given.

**Fitted numbers**

- An empty interval means that the number is fixed. An empty value means that the law does not have this number.

## Changes to the case reports

The case reports come from the weekly versions of the county file of the Johns Hopkins University Measles Tracking Team. We made these changes:

1. From January 9, 2026 on, we use the version of each Friday. January 16, 2026 has no version, so we use the dates in the next one. The weeks before January 9, 2026 come from the dates in the version of that day. The weeks of 2025 in Texas come from the dates in the version of December 18, 2026. If a later version has fewer cases, we remove the difference from the most recent earlier weeks. The numbers can therefore differ slightly from what was public in a week.
2. Cases without a known county go to the counties of the state with cases in the same year, in proportion to their cases. If there is no such county, they go to the area with the most people. For this reason, all 18 cases of Oklahoma are in Oklahoma County.
3. For four Fridays in March 2025, the dates of the file differ from the tables that Texas published on these days. We use the tables, as printed in the news reports that Section S4.4 of the supplement cites.
4. South Carolina ends on April 24, 2026, because later versions replace county rows. The cases of its Upstate region count for Spartanburg County.
5. Connecticut is not included, because the case file and the map divide the state into different areas.

## What is not here

`sources.csv` lists every public file that we downloaded, with its address, version, date, and SHA-256 checksum. It does not list the licensed file below or the news reports with the tables of Texas. The following inputs of the paper are not in this repository:

- **Foot traffic and places** (Advan Research, Foot Traffic / Weekly Patterns Plus, Dewey Data, https://doi.org/10.82551/C103-N851). The file is licensed. We may not share it, or the places of the 35 libraries and 8 community centers that come from it.
- **Vaccination by school in Indiana** (Indiana Department of Health). The terms of use of the Indiana Data Hub (https://hub.mph.in.gov/terms-of-use) do not allow redistribution. The file is free at the address in `sources.csv`. The people at risk by neighborhood are not here either, because they come from this file.
- **Vaccination coverage by county** (Johns Hopkins University). The repository of the publisher states no license. The file is free at the address in `sources.csv`.
- **Commuting flows and county borders** (U.S. Census Bureau). They are free at the addresses in `sources.csv`.

We will add the code if the paper is accepted.

## License

The data are under CC BY 4.0. See `LICENSE` for the sources that you need to name.
