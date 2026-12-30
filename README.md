# Spark Mini-Project
**Author**: Gianluca Fiorini

**Question**: B - *Which roads and maneuvers are the most dangerous for motorcyclists?*

## Installing And Running The Project
Python version and dependencies are managed with uv. Simply run "uv sync" in your terminal to set up the environment.
All the code, including the one used to fetch the dataset from the internet, is in the jupyter notebook "miniproj_Gianluca_FIORINI.ipynb.

## Pipeline

```mermaid
flowchart TD
    A["Raw CSV files<br>4 tables, one set per year"] --> B["Bronze (Delta)<br>text columns, source file, load date"]
    B --> C["Silver (Delta)<br>typed, cleaned, one key per table"]
    C --> D["Gold (Delta)<br>one row per road user, target 'grave'"]
    C .->
    D --> E["Motorcycle subset"]
    E --> F["3 exploratory analyses"]
    E --> G["MLlib pipeline<br>train 2019-2023, test 2024"]
    H["2025 files and 2024 corrections"] -. MERGE .-> C
    D -. "after refresh" .-> I["MLlib pipeline<br>train 2019-2024, test 2025"]
```

## Technical Choices
- When creating the spark session, for computational reasons, an 8Gb limit was imposed upon the spark java process, and the number of shuffle partitions was set to 32.

- For the lieux table, one row per accident was kept. For each accident, the row corresponding to the row of the higher category was chosen; in case of a tie in category, the one with the highest speed limit was chosen; in case of a tie in both category and speed limit, the road coming earlier in alphabetical order was chosen.

- For the analyses, only observations referring to motorcycles and scooters with over 50cc were retained, all other observations were dropped.

- When fitting the model, mean imputation was used for missing values in numerical regressors. Missing values in categorical regressors were not imputed, and observations with missingness in those regressors were skipped.

## Results 
Maneuvers and road features seem to have an impact on the severity of injuries resulting from an accident for motorcyclists. From our exploratory analyses (run on 2019-2024 data) we found:

- The most dangerous maneuvers in terms of accidents ending in severe injuries are crossing the central reservation (6), with 70% of severe injuries, left swerves (13), with 58% severe injuries, and right swerves (14), with 53% severe injuries.

- The most accidents occurred on category 3 roads, followed by category 4, 1, and 2. On category 3 roads, 52% of accidents ended in severe injuries, on category 4, 25%, on category 1, 20%, on category 2, 43%. The category where the highest percentage of accidents result in severe injuries is category 7, although the absolute number of accidents in such a category is among the lowest.
The speed limit of the road seems to have an impact on the share of severe accidents in each road category. However, the relationship between speed limit and share of severe accidents does not appear to be linear. Across speed limits, roads of category 3 tend to have one of the highest shares of accidents, while roads of category 4 and category 1 tend to have one of the lowest.

- The most accidents occur on flat straight sections, but only 31% of those produce severe injuries. The most dangerous sections are "S" sections at the bottom of a hill, left turns at the top of a hill, and right turns at the top of a hill, respectively leading to 67%, 65%, and 64% severe injuries.

We also fit a logistic regression model including variables concerning maneuver and road features, plus several potential confounding variables. Results were in line with what emerged from the exploratory analyses.

## Limitations
The analyses run here were very simple and were meant to showcase a basic usage of spark features rather than provide an in depth-statistical analysis. Several limitations hinder the generalizability of our results and the effectiveness of our logistic regression model, which is reflected in its poor predictive performance. In particular:

1. A more involved imputation mechanism could be used to fill in missing values in variables of all types, so as to have more data to work with

2. It's likely that there are some nonlinearities in the relationship between the regressors and the response. Interaction terms should probably be introduced in the model and nonlinear relationships should be allowed for the numerical regressors.

3. The logistic model itself may be too simple, non-parametric approaches could potentially provide better results by allowing for more flexibility.

4. Regressors in the model were chosen arbitrarily based on field knowledge. A more structured model selection procedure might lead to a more sensible model.


