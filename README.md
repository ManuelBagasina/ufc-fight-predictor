# UFC Fight Predictor

Can a fighter's past stats predict who wins their next fight, and can they beat the betting favorite?

This follows up on my 2023 project, [UFC Statistics](https://github.com/ManuelBagasina/UFC), which asked if it is better to be a striker or a grappler.

## Results

Tested on 984 fights from January 2024 to October 2026.

| Model | Accuracy |
|---|---|
| Pick the favorite | 70.9% |
| Stats + odds | 70.3% |
| Logistic Regression | 64.8% |
| Gradient Boosting | 63.9% |
| Random Forest | 63.4% |

Stats alone beat a coin flip but not the betting favorite. Grapplers won 57% of their fights against strikers.

## What is in here

| File | What it is |
|---|---|
| `UFC_Fight_Predictor.ipynb` | The full project: cleaning, charts, models and results |
| `data/ufc_all_fights_wide.csv` | One row per UFC fight, February 2013 to October 2026 |
| `data/codebook_fights_wide.csv` | What each column means |

## How it works

1. Each fighter's stats are calculated using only fights before the one being predicted.
2. The fighter order is shuffled, because the source tends to list the winner first.
3. Models train on 2015 to 2023 and are tested on 2024 onwards.
4. Every model is compared with picking the favorite.

## Run it

```
pip install -r requirements.txt
jupyter notebook UFC_Fight_Predictor.ipynb
```

## Data

Bair, N. (2026). *UFC Data: scorecards, round statistics, and betting odds, 2013 to 2026* (Version 0.1.1). https://doi.org/10.5281/zenodo.23458636

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data files are unchanged. The underlying facts come from ufcstats.com, BestFightOdds, MMA Decisions and the official UFC rankings.

This project is not affiliated with the UFC and is not betting advice.
