# Pokémon VGC Data Analytics Group Project

## 1. Project Overview

This group project analyses competitive Pokémon VGC (Video Game
Championships) battles to identify patterns in Pokémon usage, win rates,
team combinations, and competitive performance.

The project is designed around a coaching scenario: a coach preparing a
player for a regional tournament wants to understand which Pokémon are
commonly used, which perform well, what threats they may face, and how
historical battle data can support preparation.

The project investigates questions such as:

-   Which Pokémon are commonly used in competitive battles?
-   Which Pokémon have higher win rates?
-   Which Pokémon combinations frequently appear together?
-   Which Pokémon perform well against commonly used teams?
-   What weaknesses might a team have based on its Pokémon typings?
-   Can historical battle data help predict future Pokémon usage and
    performance?

The project uses Python, DuckDB, SQL, data visualization, and machine
learning.

## 2. Repository Contents

The repository contains the original pipeline, an updated pipeline, and
dashboard notebooks.

### 2.1 Original Pipeline

**File:** `pokemon_vgc_pipeline.ipynb`

This is the first version of the main data-processing notebook. It
documents the initial implementation of the pipeline and the group's
early work with the Pokémon battle data.

It includes raw data extraction, Parquet conversion, battle-log parsing,
data cleaning, structured battle/team/event tables, Pokémon usage and
win-rate calculations, machine learning, SHAP analysis, and
team-composition analysis.

### 2.2 Updated Pipeline

**File:** `pokemon_vgc_pipeline_updated_cleanvrs.ipynb`

This is the improved version of the original pipeline and should be used
for the main data-processing workflow.

Changes include improved ZIP-file detection and error messages,
diagnostic checks, rating validation and outlier inspection, schema
profiling, additional feature engineering, and expanded team-composition
analysis.

### 2.3 Top vs Bottom 20 Dashboard

**File:** `pokemon_vgc_dashboard_top_bottom_20.ipynb`

This notebook contains an interactive dashboard comparing the most-used
Pokémon with the least-used Pokémon. Users can change the competitive
format, rating group, and minimum number of games required for matchup
comparisons.

The dashboard includes usage and non-mirror win-rate comparisons,
historical threat scores, opposing Pokémon performance, and the most
frequently logged moves.

### 2.4 Final Dashboard and Team Threat Analysis

**File:** `COMP3610_Group_Dashboard.ipynb`

This notebook contains the combined project pipeline and final
dashboard, including a feature for analysing a user's selected Pokémon
team.

Users can select between one and six Pokémon and filter the analysis by
competitive format, player rating group, and opposing Pokémon type. The
dashboard examines team type effectiveness, historical threats from
commonly used Pokémon, super-effective opposing moves, and utility or
disruption moves.

The team analysis uses historical data and base Pokémon typings. It does
not currently model every battle mechanic, including abilities, held
items, and Terastallization. Results should therefore be treated as a
starting point for preparation rather than a complete battle simulation.

## 3. Data Processing Pipeline

The main pipeline uses a Bronze, Silver, and Gold structure.

### Bronze Layer -- Raw Data

The Bronze layer extracts and standardises the original replay records.
The notebook reads supported CSV, compressed CSV, Parquet, and JSONL
inputs in batches, checks required fields, removes duplicate battle IDs,
and writes the retained replay rows as Parquet files.

### Silver Layer -- Parsed Data

The replay logs are parsed into three main datasets:

-   **`battles`:** Information about individual battles, including
    outcomes, ratings, formats, and timestamps.
-   **`team_pokemon`:** Pokémon recorded for each player in a battle,
    including species and related team information.
-   **`turn_events`:** Events extracted from battle logs, including turn
    numbers, event types, and associated Pokémon.

The datasets are connected through `battle_id`. Player names are
replaced with salted hashes in the cleaned data, and Pokémon nicknames
are not retained in the cleaned tables.

### Gold Layer -- Analytical Data

The Gold layer's main function is to aggregate qualifying battles by competitive format,
regulation, week, and Pokémon species. Its metrics include usage,
non-mirror win rates, adjusted win rates, average player ratings, bring
rates, lead rates, and Terastallization rates.

The Gold layer contains the reference tables used for further analysis. These include battles, moves, pokemon, pokemon_weaknesses, team_pokemon, turn_events, type_chart, and usable.

It also aggregates qualifying battles by competitive format, regulation, week, and Pokémon species. Its calculated metrics include usage, non-mirror win rates, adjusted win rates, average player ratings, bring rates, lead rates, and Terastallization rates.

The Gold outputs are used for further analysis, visualizations, and
machine learning.                                                                    

## 4. Machine Learning and Analysis

The project includes three weekly forecasting models:

-   **Model A -- Usage Prediction:** Estimates a Pokémon's usage in the
    following week.
-   **Model B -- Win-Rate Prediction:** Estimates a Pokémon's win rate
    in the following week.
-   **Model C -- Combined Threat Prediction:** Combines predicted usage
    and win rate to estimate an overall threat measure.

The forecasting data is split chronologically: the earliest 60% of weeks
are used for training, the next 20% for validation, and the latest 20%
for testing. Model predictions are compared with simpler baselines to
assess whether machine learning improves the results.

Other analysis includes:

-   **SHAP analysis:** Helps explain which features influence model
    predictions. SHAP explanations do not establish cause and effect.
-   **Match-win prediction:** Predicts individual battle outcomes using
    information available before a battle, including player rating
    differences and team Pokémon. Results are compared with a
    rating-based baseline.
-   **Team-composition analysis:** Uses co-occurrence analysis and a
    network graph to explore Pokémon combinations and changes in team
    patterns over time.
-   **Coach view:** Summarises commonly used Pokémon, frequently
    occurring pairs, and performance against popular Pokémon, including
    game counts and confidence ranges.

## 5. How to Run the Project

The main pipeline is designed to run in **Google Colab**. You do not
need to run it locally in VS Code.

### 5.1 Prepare Google Drive

1.  Sign in to the Google account you intend to use for Colab.

2.  Open [Google Drive](https://drive.google.com).

3.  Create a folder in **My Drive** named `Pokemon_ML_Project`.

4.  Upload the original project dataset ZIP into that folder. The
    expected file used during development is:

    `Pokemon_ML_Project_Starting_Point.zip`

    The ZIP should be placed in:

    `My Drive/Pokemon_ML_Project/`

5.  Do not upload the private `salt.txt` file or raw data archives to
    the public GitHub repository.

The updated pipeline searches Google Drive for a matching Pokémon ZIP
archive. If more than one matching ZIP is present, check the path
printed by the notebook to confirm that it selected the intended
archive.

### 5.2 Open the Updated Pipeline in Google Colab

1.  Open [Google Colab](https://colab.research.google.com/).
2.  Open `pokemon_vgc_pipeline_updated_cleanvrs.ipynb`. You can open it
    from the repository using Colab's **GitHub** tab, or upload/open the
    notebook from your computer or Google Drive.
3.  Confirm that you are signed in to the same Google account where you
    uploaded the dataset ZIP.
4.  Run the notebook's Google Drive mounting cell when prompted. It
    should connect Drive at `/content/drive`.

### 5.3 Run the Pipeline

1.  Start with the updated pipeline notebook:
    `pokemon_vgc_pipeline_updated_cleanvrs.ipynb`.
2.  Use **Runtime → Run all** to execute the notebook from top to
    bottom. You can also run cells individually in order.
3.  For the first run, leave `SAMPLE = 0.10`. This processes a 10%
    sample so you can check that the pipeline runs successfully.
4.  After confirming that the sample run works, change `SAMPLE = 1.0` in
    the notebook's configuration cell and run the notebook again from
    the beginning to process the full available dataset.
5.  Allow the notebook to finish. Processing the full dataset may take
    longer and requires more Colab memory and runtime.

The notebook extracts and processes data in its Colab working directory.
It saves persistent outputs to the `pokemon_pipeline` folder in Google
Drive, including the DuckDB database and analytical outputs generated by
the pipeline.

### 5.4 Run the Dashboards

After the required pipeline data has been generated:

1.  Open `pokemon_vgc_dashboard_top_bottom_20.ipynb` or
    `COMP3610_Group_Dashboard.ipynb` in Google Colab, depending on which
    dashboard you want to use.
2.  Make sure Google Drive is mounted in the notebook.
3.  Run the notebook cells from top to bottom.
4.  Use the dashboard controls to select the competitive format, rating
    group, Pokémon team, or other available filters.

The final dashboard notebook includes the team's Pokémon threat-analysis
features. If a dashboard reports that a required data file or database
is missing, run the updated pipeline first and check that its outputs
were saved in `My Drive/pokemon_pipeline`.

### 5.5 Where the Outputs Are Saved

The pipeline uses temporary working folders in the Colab environment for
extraction and processing. Persistent outputs are saved in:

`My Drive/pokemon_pipeline/`

The exact outputs depend on which notebook cells have been run. They may
include the DuckDB database, weekly analytical Parquet data, forecast
results, and SHAP outputs.

**Important:** Colab's local runtime storage is temporary. Keep the
persistent results in Google Drive if you need them after the Colab
session ends.

## 6. Technologies Used
  Technology                          How it is used
  
  Python                              Main programming language for the
                                      project and data pipeline.

  Google Colab                        Runs the notebooks and connects to
                                      files stored in Google Drive.

  Pandas and NumPy                    Data cleaning, transformation, and
                                      calculations.

  DuckDB and SQL                      Querying and analysing structured
                                      battle data.

  Parquet                             Storing processed data in a
                                      column-oriented format.

  LightGBM                            Building prediction models.

  Scikit-learn                        Data preparation, model training,
                                      and evaluation.

  SHAP                                Explaining model predictions.

  Matplotlib and Seaborn              Creating visualizations.

  NetworkX                            Exploring Pokémon co-occurrence and
                                      team relationships.

  IPywidgets                          Providing interactive dashboard
                                      controls.

  Pytest                              Testing parts of the
                                      data-processing pipeline.
  
## 7. Limitations and Data Privacy

The results should be interpreted with the following limitations in
mind:

-   Pokémon Showdown replays are submitted voluntarily and may not
    represent every competitive battle.
-   Some records may contain missing ratings or incomplete information.
-   The pipeline applies filtering rules to exclude battles that do not
    meet the project's analysis requirements.
-   Gaps in the available dates can affect weekly forecasting.
-   A Pokémon's win rate may be affected by its teammates and player
    decisions, not only by the Pokémon itself.
-   Predictions use historical data and cannot guarantee future
    competitive performance.
-   The team threat dashboard uses base typings and observed moves; it
    does not account for every battle mechanic.
-   SHAP helps explain model predictions but does not prove that a
    feature causes a particular outcome.

Player names are replaced with salted hashes in the cleaned Silver data.
However, raw ZIP archives and Bronze-layer files may still contain
player names. Do not commit or publicly share raw archives, Bronze
files, or the private `salt.txt` file.

## 8. Project Development and Documentation

The repository retains the original pipeline to show the group's
starting point and development process. The updated pipeline should be
used for the main workflow. The dashboard notebooks provide additional
ways to explore Pokémon usage, performance, team combinations, and
potential threats.

The notebooks and supporting documentation together describe the
project's development from the initial data-processing implementation to
the updated pipeline and coach-focused dashboard.
