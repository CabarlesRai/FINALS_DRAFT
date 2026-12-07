# VCT Champions Paris 2025: Predicting Player Rating with Linear Regression

## 1. Group Information

* **Group Name:** _[fill in]_
* **Members:** _[First name]_ Bautista, _[First name]_ Cabarles
* **Topic:** VCT Champions Paris 2025 player performance
* **Video Link:** _[paste the YouTube (unlisted) or Google Drive link here, and check it opens in a private window]_

## 2. Dataset

* **Dataset Title:** VALORANT Champions 2025 (Paris): Detailed Match Player Stats (`detailed_matches_player_stats.csv`)
* **Source (URL or reference):** _[same source URL as in our midterm README]_
* **Where the cleaned file came from:** our midterm project folder. It is the cleaned file saved in Step 10 of the midterm notebook (`vct_paris_cleaned_dataset.csv`), copied here as [`data/cleaned_dataset.csv`](data/cleaned_dataset.csv)
* **Number of rows and columns after cleaning:** 1,220 rows × 27 columns
  * For the model we keep the 880 single-map rows (`stat_type_map = 1`) and 10 columns (9 inputs + the target).

## 3. The Prediction Problem

* **Target column:** `rating`, the player's rating for one map (about 0.2 to 1.8 in this event; 1.0 is an average game)
* **Input columns:** `acs`, `k`, `d`, `a`, `kast`, `adr`, `hs_percent`, `fk`, `fd`
  (Average Combat Score, kills, deaths, assists, KAST %, average damage per round, headshot %, first kills, first deaths)
* **Is this a number or a class?** A **number** (continuous)

## 4. Model

* **Model used:** Multiple Linear Regression (`sklearn.linear_model.LinearRegression`)
* **Why this model fits our target column:** `rating` is a continuous number, not a label, so this is a regression problem and not a classification one. The rating is built from the same kinds of stats we use as inputs (kills, deaths, damage, KAST), and in our midterm correlation heatmap these stats were strongly and roughly linearly related to rating. A linear model also gives one coefficient per stat, so we can explain how much each kill or death moves the rating.
* **Feature scaling used:** **No.** Linear Regression fit by least squares gives the same predictions with or without scaling. The midterm cleaned file was standardized with a scaler fit on the *whole* dataset, so the notebook first reverses that scaling (with the midterm scaler's own mean and standard deviation) to put every stat back into game units. That removes the whole-dataset scaling before the train/test split, makes the coefficients readable, and lets us type new data points as real stats.
* **Why only map rows:** an "overall" row is the sum of the same player's map rows for that series. Keeping both would count the same games twice and could put the same performance in both the training and the test set.

## 5. Results

* **Metrics (test set, 176 rows):**

  | Metric | Value |
  |---|---|
  | R squared | **0.9326** |
  | Adjusted R squared (n = 176, k = 9) | **0.9290** |
  | MAE | 0.068 rating points |
  | RMSE | 0.085 rating points |
  | R squared on the training set | 0.9293 |

* **What the numbers mean for our topic:** the 9 stats explain about 93% of the variation in a player's map rating, and a typical prediction is off by only about 0.07. In VALORANT that is the difference between a 1.00 and a 1.07 game, which is small compared with the gap between a poor game (~0.6) and a great one (~1.5). So the model is good enough to estimate a rating from a stat line, but not to rank two players whose ratings are within about 0.1. Training and test R² are almost equal, so the model is not overfitting.

![Metrics](results/metrics.png)

![Actual vs Predicted](results/actual_vs_predicted.png)

## 6. Testing on New Data

Three made-up map performances (not in the dataset), with realistic values for one pro map:

| # | Who | ACS | K | D | A | KAST % | ADR | HS % | FK | FD | Predicted rating | Makes sense? |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Star duelist game | 290 | 25 | 14 | 4 | 82 | 185 | 30 | 6 | 2 | **1.51** | **Yes.** A standout game. Real rows with a similar stat line have ratings of 1.52 to 1.81. |
| 2 | Average controller game | 180 | 14 | 15 | 9 | 74 | 118 | 27 | 1 | 2 | **0.98** | **Yes.** Inputs are close to the median map row, and the event's average rating is 0.99. |
| 3 | Rough game | 110 | 8 | 19 | 3 | 55 | 75 | 20 | 1 | 4 | **0.39** | **Mostly.** Correctly a bad game, but real rows with similar stats are about 0.49 to 0.60, so it is 0.1 to 0.2 too low. |

Extra check: an impossible stat line (60 kills, 5 deaths, ACS 600) is predicted at **3.68**, far above the highest real rating (1.8). The code runs, but the answer is nonsense, because a straight line keeps going outside the range it was trained on.

## 7. Limitations and Responsible Use

* **What this model should not be used for:** judging, ranking, paying or dropping individual players; comparing players whose ratings are within about 0.1; and any stat line outside the training range (it will extrapolate to impossible ratings, like 3.7). It also does not predict *future* performance; it only explains a rating from stats that already happened.
* **Who could be harmed if the prediction is wrong, and how badly:** players, if a team, coach, fantasy league or betting site treated the predicted rating as a true measure of skill. An error of 0.15 on a rough game (as in test point 3) could make a player look worse than they were. Role matters too: controllers and sentinels get fewer kills by design, and a stats-only number can undervalue them.
* **What in the data could make the model unfair or biased:** it comes from **one event** (Champions Paris 2025, one patch, 7 maps, 16 teams), so it reflects that meta and those teams only. Kill-heavy stats favour duelists. Extreme values were winsorized (capped) in the midterm, so the model has never seen the true best and worst games. Players and teams that played more matches contribute more rows, so they shape the model more.
* **What we would need before anyone could trust this in a real system:** data from many events and patches; a test on a different event than the one it was trained on; role or agent information so supports are not undervalued; a model that handles the curve at the extremes (for example a non-linear model); and a check that refuses or flags inputs outside the training range.

## 8. Key Insights

1. A player's map rating is **very predictable from the basic stat line**: 9 stats explain about 93% of its variation (adjusted R² 0.929).
2. **Deaths hurt as much as kills help.** Each extra death lowers the predicted rating by about 0.04 and each extra kill raises it by about 0.03, so staying alive matters as much as fragging.
3. **Assists and opening duels matter less** once kills and deaths are known: about +0.01 per assist and about −0.01 per first death.
4. **The relationship bends at the ends.** Very low real ratings tend to be predicted a little high and very high ones a little low, so a straight line is least reliable for the most extreme games.
5. **Correct code is not the same as a sensible answer.** The model gives 3.68 for an impossible 60-kill map, so its use must stay inside the range of real pro games.

## 9. How to Run

* Open [`notebooks/VCTParis2025_Final_Bautista_Cabarles.ipynb`](notebooks/VCTParis2025_Final_Bautista_Cabarles.ipynb) in Google Colab.
* Install dependencies from `requirements.txt` (Colab already has them: `numpy`, `pandas`, `matplotlib`, `scikit-learn`).
* Run all cells (**Runtime → Run all**). When the upload prompt appears in Step 1, upload [`data/cleaned_dataset.csv`](data/cleaned_dataset.csv).
* The metric images are saved to `results/` (and downloaded automatically in Colab).
