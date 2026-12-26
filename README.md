# Vegetable Recommender using Content-Based Filtering

## Problem statement
Recommend nutritionally similar vegetables. Nutrient values are cleaned and standardised, then compared with cosine similarity in three engines: macronutrients, micronutrients and all nutrients.

## Summary of findings
- After removing 2 repeated Celery rows, the data has 94 vegetables.
- Missing values (fiber 1, sugars 12, vitamin E 12) are filled with the median.
- Raw/cooked match in the top 5 (56 queries): Macro 46.4%, Micro 82.1%, All 87.5%.
- The all-nutrient engine does best on this check, so it is the suggested default.
- Example: the closest match to red leaf lettuce is green leaf lettuce (0.985).

## Recommendations
- Choose the macro engine for energy and carbohydrate swaps, and the micro engine for vitamin and mineral swaps.
- Show nutrient values with each suggestion, as similarity is not a health rating.

## Limitations
There are no user ratings or preferences, so this finds similar items rather than personalised ones. The raw/cooked check is only a sanity test. Median filling can affect sugar and vitamin E similarity.

## How to run
    pip install pandas numpy matplotlib seaborn scikit-learn jupyter
    jupyter notebook Vegetable_Recommender.ipynb

Keep `vegetables.csv` in the same folder.
