# VCT Champions Paris 2025: Predicting Player Rating with Linear Regression

## 1. Group Information

* **Group Name:** Group 3
* **Members:** Bautista, Dean Mark | Cabarles, Raiza
* **Topic:** VCT Champions Paris 2025 
* **Video Link:** _[paste the YouTube (unlisted) or Google Drive link here, and check it opens in a private window]_

## 2. Dataset

* **Dataset Title:** Valorant Champions Tour Paris 2025 
* **Source (URL or reference):** https://www.kaggle.com/datasets/piyush86kumar/valorant-champions-tour-2025-paris
* **Where the cleaned file came from:** our midterm project folder. It is the cleaned file saved in Step 10 of the midterm notebook (`vct_paris_cleaned_dataset.csv`)
* **Number of rows and columns after cleaning:** 1,220 rows × 27 columns

## 3. The Prediction Problem

* **Target column:** `rating`
  * The player's rating for one map. In this event it ranges from about 0.2 to 1.8, where 1.0 is an average game.
* **Input columns:** `acs`, `k`, `d`, `a`, `kast`, `adr`, `hs_percent`, `fk`, `fd`
  * Average Combat Score, kills, deaths, assists, KAST %, average damage per round, headshot %, first kills and first deaths.
* **Is this a number or a class?** A **number**
  * `rating` is continuous, so this is a regression problem.

## 4. Model

* **Model used:** Multiple Linear Regression (`sklearn.linear_model.LinearRegression`)
  * It is Linear Regression with more than one input; our model uses nine.
* **Why this model fits our target column:**
  * <p align="justify">Our target column, <code>rating</code>, is a continuous number and not a label, so this is a regression problem that Multiple Linear Regression is built for. In our midterm correlation heatmap, the nine input stats (such as kills, deaths, damage and KAST) were strongly and roughly linearly related to rating, which is exactly the kind of relationship this model captures. It also gives one coefficient per stat, so we can explain how much each kill or death raises or lowers a player's rating.</p>
* **Feature scaling used:** **No**
  * Linear Regression fit by least squares gives the same predictions with or without scaling.
  * The midterm cleaned file was standardized with a scaler fit on the *whole* dataset, so the notebook first reverses that scaling (with the midterm scaler's own mean and standard deviation) to put every stat back into game units.
  * This removes the whole-dataset scaling before the train/test split, makes the coefficients readable, and lets us type new data points as real stats.
* **Why only map rows:**
  * An "overall" row is the sum of the same player's map rows for that series. Keeping both would count the same games twice and could put the same performance in both the training set and the test set.

## 5. Results

* **Metrics (test set, 176 rows):**

  | Metric | Value |
  |---|---|
  | R squared | **0.9326** |
  | Adjusted R squared (n = 176, k = 9) | **0.9290** |
  | MAE | 0.068 rating points |
  | RMSE | 0.085 rating points |
  | R squared on the training set | 0.9293 |

* **What the numbers mean for our topic:**
  * <div align="justify">Our model explains about 93% of the variation in a player's map rating, and its predictions are off by only about 0.07 on average, which is the small difference between a 1.00 and a 1.07 game. This makes it accurate enough to tell whether a player had a poor, average or great game, but not to rank two players whose ratings are within about 0.1 of each other. The training and test scores are almost the same (0.929 and 0.933), so the model is not overfitting and works just as well on games it has never seen.</div>
  
> ### Model Metrics

![Metrics](results/metrics.png)

> ### Actual vs Predicted Player Rating

![Actual vs Predicted](results/actual_vs_predicted.png)

## 6. Testing on New Data

* **New data points:** three made-up map performances that are not in the dataset, with realistic values for one professional map.

| # | Who | ACS | K | D | A | KAST % | ADR | HS % | FK | FD | Predicted rating | Makes sense? |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Star duelist game | 290 | 25 | 14 | 4 | 82 | 185 | 30 | 6 | 2 | **1.51** | **Yes.** A standout game. Real rows with a similar stat line have ratings of 1.52 to 1.81. |
| 2 | Average controller game | 180 | 14 | 15 | 9 | 74 | 118 | 27 | 1 | 2 | **0.98** | **Yes.** Inputs are close to the median map row, and the event's average rating is 0.99. |
| 3 | Rough game | 110 | 8 | 19 | 3 | 55 | 75 | 20 | 1 | 4 | **0.39** | **Mostly.** Correctly a bad game, but real rows with similar stats are about 0.49 to 0.60, so it is 0.1 to 0.2 too low. |


## 7. Limitations and Responsible Use

* **What this model should not be used for:**
  * Judging, ranking, paying or dropping individual players, or comparing players whose ratings are within about 0.1.
  * Any stat line outside the training range, where a straight line keeps going and can give unrealistic ratings.
  * Predicting *future* performance; it only explains a rating from stats that already happened.<br><br>
* **Who could be harmed if the prediction is wrong, and how badly:**
  * Players, if a team, coach, fantasy league or betting site treated the predicted rating as a true measure of skill. An error of 0.15 on a rough game (as in test point 3) could make a player look worse than they were.
  * Support roles: controllers and sentinels get fewer kills by design, so a stats-only number can undervalue them.<br><br>
* **What in the data could make the model unfair or biased:**
  * The data comes from **one event** (Champions Paris 2025, one patch, 7 maps, 16 teams), so it reflects that meta and those teams only.
  * Kill-heavy stats favour duelists.
  * Extreme values were winsorized (capped) in the midterm, so the model never saw the true best and worst games.
  * Players and teams that played more matches contribute more rows, so they shape the model more.<br><br>
* **What we would need before anyone could trust this in a real system:**
  * Data from many events and patches, and a test on a different event than the one it was trained on.
  * Role or agent information, so support players are not undervalued.
  * A model that handles the curve at the extremes, for example a non-linear model.
  * A check that refuses or flags inputs outside the training range.

## 8. Key Insights

* **Deaths hurt more than kills help.**
  * <div align="justify">Each extra death lowers the predicted rating by about 0.040, while each extra kill only raises it by about 0.032. This means a player who trades one-for-one (one kill for one death) slightly lowers their rating, so the best players are not only the ones who get the most kills, but the ones who stay alive while doing it. For coaches and players, playing safe and avoiding unnecessary deaths is just as important as fragging.</div><br>
* **Losing the opening duel matters more than winning it.**
  * <div align="justify">Each first death lowers the predicted rating by about 0.011, while a first kill adds almost nothing extra once total kills are counted. Dying first usually leaves the team playing 4 against 5 for the rest of the round, so the model punishes it on top of the normal death penalty. This shows why entry players and duelists are judged heavily on whether they survive their first fight.</div><br>
* **Assists give support players real credit.**
  * <div align="justify">Each assist adds about 0.012 to the predicted rating, so a controller or initiator with 10 assists gains about 0.12 rating from helping teammates alone. This is important because support roles get fewer kills by design, and assists are one of the main ways their contribution shows up in the stats. Without assists in the model, these players would look much weaker than they really are.</div><br>
* **Headshot percentage and KAST add very little once the main stats are known.**
  * <div align="justify">A player with 10% more headshots only gains about 0.005 rating, and 10% more KAST only adds about 0.006. This does not mean aim or round impact is unimportant; their effect is already captured through kills, deaths and damage. In other words, good aim matters because it leads to more kills and fewer deaths, not because of the headshot number itself.</div><br>
* **A straight line is least reliable for the most extreme games.**
  * <div align="justify">Very low real ratings tend to be predicted a little too high, and some very high ratings a little too low. Our rough-game test showed this clearly: the model predicted 0.39, while real games with similar stats were rated about 0.5 to 0.6. The real rating formula does not change in a perfectly straight line, so the model is most trustworthy for normal games and should be used carefully for unusually good or bad performances.</div>
  
## 9. How to Run

* Open [`notebooks/VCTParis2025_Final_Bautista_Cabarles.ipynb`](notebooks/VCTParis2025_Final_Bautista_Cabarles.ipynb) in Google Colab.
* Install dependencies from `requirements.txt` (Colab already has them: `numpy`, `pandas`, `matplotlib`, `scikit-learn`).
* Run all cells (**Runtime → Run all**). When the upload prompt appears in Step 1, upload [`data/cleaned_dataset.csv`](data/cleaned_dataset.csv).
* The metric images are saved to `results/` (and downloaded automatically in Colab).
