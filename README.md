# Forecasting Premier League results

My Brown DATA 1030 study asked how much pre-match information could tell us about a home win, away win or draw. I combined bookmaker odds with team ratings derived from Fantasy Premier League players’ influence, creativity and threat scores. The dataset covers 457 Premier League matches during 2021/22 and 2022/23.

[Read the illustrated report](https://nikolaitennant.com/reports/premier-league/) · [Original course report (PDF)](report/final%20report.pdf) · [Analysis notebook](src/Premier%20League%20Result%20Projections-Final%20Project.ipynb)

## What the model got right

I kept fixtures in date order so a forecast could use only earlier matches. I compared logistic regression, support vector machines, random forests and gradient boosting. In one 150-match test, LightGBM correctly called 55 of 61 home wins, 34 of 59 away wins and just two of 30 draws. Its overall accuracy of 60.7% hides how rarely it recognised a draw.

## Data and reproduction

I combined [historical results and odds](https://www.football-data.co.uk/englandm.php), [Fantasy Premier League player data](https://github.com/vaastav/Fantasy-Premier-League) and FIFA team ratings. The [project data](data/) and [notebook](src/Premier%20League%20Result%20Projections-Final%20Project.ipynb) preserve the inputs and modelling steps.

The original analysis used Python 3.10.5, NumPy 1.22.4, pandas 1.4.2, scikit-learn 1.1.1, LightGBM 3.3.3, XGBoost 1.5.1, SHAP 0.40.0 and Matplotlib 3.5.2. [Cite the report](CITATION.cff)
