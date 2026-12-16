# Does exercise relate to next-morning mood, stress and sleep? A within-person analysis of PMData

A small, exploratory data-analysis project using the public PMData sports-logging dataset.
I compared each person's exercise days with their rest days and pooled the differences across people.

**Short answer:** I found no clear effect of exercise on next-morning mood or on the same night's sleep score.
Small signals for stress, fatigue and resting heart rate appeared, but the stress and fatigue results were not robust
to reasonable changes in the analysis. The more reliable finding is that effects are small and may differ between people.

## Research questions

1. **RQ1.** Do mood, stress and fatigue reported the morning after exercise differ from those after a rest day?
2. **RQ2.** Does the Fitbit sleep score (and related sleep measures) differ on the night after exercise, and does it depend on how long the exercise was?

Everything is compared **within each person** (exercise days vs. that person's own rest days), then pooled across people.

## Data

- **PMData** (Thambawita et al., 2020): 16 participants, November 2019 to March 2020. Fitbit Versa 2 data plus self-reports through the PMSys app.
- Files used:
  - `pmsys/wellness.csv`: daily self-reported mood, stress and fatigue (1 to 5)
  - `pmsys/srpe.csv`: self-reported training sessions (time, duration, perceived exertion)
  - `fitbit/sleep_score.csv`: Fitbit sleep score, deep sleep minutes, restlessness, resting heart rate
- **The raw data is not included in this repository.** Download it from the official page: <https://datasets.simula.no/pmdata/>
- **License:** the paper and the Hugging Face mirror state CC BY-NC 4.0; the Simula page states CC BY 4.0. I follow the stricter reading: non-commercial use, with attribution.

## Method (in brief)

1. **One row per person per day.** Wellness reports, sleep scores and exercise were merged by person and date (2,094 rows, 21 columns). Times were converted to Europe/Oslo (an assumption; see limitations).
2. **Exercise is linked to the next day.** A session on day D−1 is linked to the morning report and the sleep score of day D, so the cause comes before the outcome.
3. **Cleaning.** Duplicate reports on the same day (23) were resolved before merging; all-zero reports (invalid on a 1 to 5 scale) were treated as missing; empty exercise records were removed. Row counts match Table 1 of the paper.
4. **What counts as a rest day.** Exercise is only recorded when it happens, so a day without a record is treated as a rest day only inside each person's recorded exercise window (first to last session). Days outside the window are not used.
5. **Who is included.** Main analysis: people with at least 20 recorded sessions (11 people). Sensitivity analyses: at least 10 sessions, and everyone with enough days.
6. **Morning window.** Main analysis uses reports made between 05:00 and 11:00 (sensitivity: 06:00 to 11:00). *The main window was chosen from the time-of-day distribution of reports; an earlier 06:00 to 11:00 version gave the same result.*
7. **Statistics.** For each person: difference in means (exercise minus rest) with a standard error. Differences are pooled with a fixed-effect model and a DerSimonian-Laird random-effects model, with 95% confidence intervals, Cochran's Q and I². For exercise length, a within-person slope per 30 minutes was estimated and pooled the same way.

## Results

### RQ1: morning after exercise (5 to 11 am reports, 11 people with 20 or more sessions)

Difference = exercise day minus rest day, on a 1 to 5 scale (higher = better, inferred from correlations).

| Outcome | Fixed effect (95% CI) | Random effects (95% CI) |
|---|---|---|
| Mood | +0.025 (−0.011, +0.061) | +0.021 (−0.022, +0.063) |
| Stress | +0.050 (+0.006, +0.094) | +0.014 (−0.070, +0.097) |
| Fatigue | −0.056 (−0.110, −0.002) | −0.067 (−0.182, +0.048) |

- **Mood:** no clear difference, and the result was stable across all rules I tried. No individual's confidence interval excluded zero.
- **Stress and fatigue:** the fixed-effect intervals just excluded zero, but the stress interval included zero when 10 or more sessions or all people were allowed, and both intervals included zero under the random-effects model. For fatigue, one participant (p01) drove most of the effect (removing p01 moved the estimate from −0.056 to −0.023), and one participant (p02) carried 48% of the weight. Between-person heterogeneity for fatigue was high (I² = 67%).

### RQ2: the night after exercise (11 people, 10 usable)

| Outcome | Random effects (95% CI) |
|---|---|
| Sleep score (0 to 100) | −0.54 (−1.30, +0.22) |
| Deep sleep (minutes) | +0.17 (−3.06, +3.41) |
| Restlessness | −0.001 (−0.003, +0.002) |
| Resting heart rate (bpm) | −0.39 (−0.72, −0.07) |
| Sleep score per 30 min of exercise | −0.04 (−0.39, +0.31) |
| Resting heart rate per 30 min of exercise | −0.10 (−0.21, +0.01) |

Sleep score, deep sleep and restlessness showed no clear difference. Resting heart rate was about 0.4 bpm lower after exercise in every sample definition I tried, but this is smaller than typical wrist-sensor error, it is one of several outcomes examined, and it did not clearly scale with exercise length. I treat it as an exploratory signal only.

## Limitations

- **Small sample.** 16 participants, 11 in the main analysis. Results may not generalize.
- **Observational data.** This cannot show that exercise causes any change; people may exercise on days they already feel well.
- **Self-reported exposure and outcomes.** Mood, stress, fatigue and exercise are self-reported. Unrecorded exercise would be counted as a rest day, which tends to hide real differences.
- **Unknown details.** The direction of the stress and fatigue scales is inferred from correlations with mood; timestamps are assumed to be Europe/Oslo.
- **Many outcomes.** Several outcomes were examined, so small "significant" differences can appear by chance. Stress, fatigue and resting heart rate are exploratory.
- **Weighting.** In the fixed-effect pooling, people with very precise estimates can dominate; random-effects results are reported alongside.

## Reproducing the analysis

1. Open `pmdata_exercise_sleep.ipynb` in Google Colab (or Jupyter).
2. Install if needed: `pandas`, `numpy`, `scipy`, `matplotlib`.
3. Run all cells from top to bottom. The first cell downloads PMData from the official page; the notebook then loads and cleans the three files, builds the analysis tables (`build_rq1`, `build_rq2`), and runs the RQ1, robustness and RQ2 analyses.

## Citation

Thambawita, V., et al. *PMData: A Sports Logging Dataset.* Proceedings of the 11th ACM Multimedia Systems Conference (MMSys '20), 2020. DOI: 10.1145/3339825.3394926

## Author

Nanako Homma, Computer Science undergraduate, Taylor's University.
