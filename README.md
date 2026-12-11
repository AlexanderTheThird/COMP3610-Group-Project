# Pokémon VGC Data Analytics Group Project

## 1. Project Overview
Our group project focuses on analysing competitive Pokémon VGC (Video Game Championships) battles to identify patterns in Pokémon usage, win rates, team combinations, and overall competitive performance.

The main idea behind the project is to provide useful information that could help a Pokémon coach prepare a player for an upcoming regional tournament. By looking at previous battles and competitive trends, we want to identify which Pokémon are popular, which ones perform well, and which Pokémon could pose a threat to a particular team.

Some of the main questions we want to investigate are:

- Which Pokémon are commonly used in competitive battles?
- Which Pokémon have higher win rates?
- Are there certain Pokémon combinations that appear together frequently?
- Which Pokémon perform well against commonly used teams?
- What weaknesses might a team have based on its Pokémon typings?
- Can previous battle data help us predict future Pokémon usage and performance?

To answer these questions, we use Python, DuckDB, SQL, data visualization, and machine learning techniques to process and analyse Pokémon battle data.

## 2. Project Development
The project started with an initial collection of Pokémon datasets and supporting files. We have kept the original files separately to show where our group started and how the project developed.

As the project progressed, we moved towards a more organized data-processing pipeline. This involved extracting battle data, parsing battle logs, cleaning the information, calculating Pokémon statistics, and using machine learning to make predictions.

The original files are included for reference and should not be confused with the current project data or final pipeline.

## 3. Project Notebooks
The repository contains the original pipeline, an updated pipeline, and dashboard notebooks. Each notebook has a different purpose.

### 3.1 Original Pipeline Notebook
**File:** `pokemon_vgc_pipeline.ipynb`

This is the first version of our main data-processing notebook. It contains the initial implementation of the pipeline and the steps we used to work with the Pokémon battle data.

Some of the main tasks performed in this notebook include:

- Extracting raw Pokémon battle data.
- Converting the data into Parquet format.
- Parsing Pokémon Showdown battle logs.
- Cleaning and organizing battle information.
- Creating structured tables for battles, team Pokémon, and turn events.
- Calculating Pokémon usage and win rates.
- Training machine learning models.
- Using SHAP to understand which features influence model predictions.
- Analysing Pokémon team combinations and competitive trends.

### 3.2 Updated Pipeline Notebook
**File:** `pokemon_vgc_pipeline_updated_cleanvrs.ipynb`

This is the improved version of our original pipeline. We kept the main processing steps but made changes to improve data handling, validation, and analysis.

Some of the improvements include:

- **ZIP File Detection:** The notebook searches Google Drive for matching ZIP files instead of depending entirely on one fixed filename.
- **Error Handling:** Added clearer error messages and directory listings to help identify missing files.
- **Diagnostic Checks:** Added checks to display available ZIP files and their sizes.
- **Rating Cleaning:** Updated the rating validation to accept values between 100 and 3000 while excluding the known rating value of 1.
- **Outlier Inspection:** Added a query to help investigate unusual rating records.
- **Schema Profiling:** Added a summary showing column data types, missing values, and null percentages.
- **Feature Engineering:** Added information about Pokémon statistics, types, and the strength of their usual teammates.
- **Team Composition Analysis:** Expanded the work on Pokémon combinations and team-level information.

This is the updated version of the original pipeline and should be used instead of the first version when running the main processing workflow.

### 3.3 Top vs Bottom 20 Dashboard
**File:** `pokemon_vgc_dashboard_top_bottom_20.ipynb`

This notebook contains an interactive dashboard that compares the most-used Pokémon against the least-used Pokémon. Users can change the competitive format, rating group, and minimum number of games required for matchup comparisons. When fewer than 40 Pokémon are available, the dashboard uses smaller, non-overlapping groups.

The dashboard includes:

**Usage Comparison**
Shows the Top and Bottom usage groups based on how many team sheets each Pokémon appears on. Usage is calculated as the percentage of team sheets containing that Pokémon.

**Win-Rate Comparison**
Compares the non-mirror win rates of Pokémon in both groups. Mirror matches are excluded because both teams using the same Pokémon would make the comparison less useful. A 50% reference line is included. Pokémon with no non-mirror games have no displayed win rate.

**Historical Threat**
Calculates a threat score using Pokémon usage multiplied by its non-mirror win rate. This helps identify Pokémon that are both frequently used and successful.

**Opposing Pokémon Performance**
Compares how opposing Pokémon perform against teams containing members of the Top and Bottom usage groups. The dashboard also calculates the difference between the two win rates, in percentage points. Users can set a minimum number of games for these comparisons.

**Most Frequently Used Moves**
Displays the five most frequently logged moves for each Pokémon. It includes the total number of move uses and the number of distinct battles in which each move appeared. Repeated uses of a move within the same battle count separately toward total uses.

### 3.4 Final Dashboard and Team Threat Analysis
**File:** `COMP3610_Group_Dashboard.ipynb`

This is the combined project notebook containing the data pipeline and the final dashboard developed by our group.

Along with the Top vs Bottom usage comparison, it includes an additional feature that allows users to analyse their own Pokémon team.

**Team Selection**
Users can select between one and six Pokémon using searchable input fields. The dashboard also allows users to clear their selections and prevents duplicate Pokémon from being selected.

**Dashboard Filters**
The team analysis can be adjusted using:

- Competitive format.
- Player rating group.
- Opposing Pokémon type.

**Team Type Effectiveness**
The dashboard examines the selected team's type weaknesses using Pokémon type-effectiveness information. It identifies type matchups where an opposing attack could be super effective.

**Historical Threat Analysis**
The dashboard compares the selected team against the Top 20 most-used Pokémon. It displays their historical usage, non-mirror win rates, and threat scores.

It also identifies how many members of the selected team may be vulnerable to the observed moves of these commonly used Pokémon.

**Super-Effective Opposing Moves**
The dashboard examines the five most frequently logged moves of the Top 20 Pokémon and identifies physical or special moves that are super effective against the selected team's typings.

**Utility and Disruption Moves**
It also displays potentially useful moves that may affect a battle through disruption or utility, even when they are not necessarily super effective against the selected team.

This gives the coach another way to examine possible threats and prepare for commonly used Pokémon.

The team analysis is based on historical data and base Pokémon typings. It does not currently model abilities, held items, Terastallization, or exceptional move mechanics, so the results should be treated as a starting point for team preparation rather than a complete battle simulation.

## 4. Data Processing Pipeline
Our main notebook uses a Bronze, Silver, and Gold structure to organize the data as it moves through the pipeline.

**Bronze Layer – Raw Data**
This is where the original battle records are extracted and prepared. The raw records are converted into Parquet files so they can be processed more efficiently.

**Silver Layer – Cleaned Data**
The battle logs are parsed and organized into three main tables:

- **Battles:** Stores information about individual battles, including ratings, formats, winners, and timestamps.
- **Team Pokémon:** Stores the Pokémon used by each player and their related battle information.
- **Turn Events:** Stores events recorded during battles, including moves and other actions.

Player names are replaced with salted hashes in the cleaned data, and Pokémon nicknames are not retained in the cleaned tables.

**Gold Layer – Analytical Data**

The cleaned information is used to calculate Pokémon statistics within different competitive formats. These include:

- Pokémon usage percentages.
- Non-mirror win rates.
- Adjusted win rates.
- Average player ratings.
- Lead rates.
- Terastallization rates.

The results from this layer are used for further analysis, visualizations, and machine learning.

## 5. Machine Learning and Analysis
We use machine learning to investigate whether previous competitive data can help predict future Pokémon performance.

The project includes three main prediction models:

- **Model A – Usage Prediction:** Predicts how frequently a Pokémon may be used in the following week.
- **Model B – Win-Rate Prediction:** Predicts a Pokémon's win rate for the following week.
- **Model C – Combined Threat Prediction:** Combines predicted usage and win rate to estimate a Pokémon's overall threat.

The data is split chronologically, with the earliest 60% of weeks used for training, the next 20% for validation, and the latest 20% for testing. This allows us to evaluate the models using later data rather than randomly mixing the dates.

We also compare the predictions against simpler baselines to check whether the machine learning models actually improve on the results.

### SHAP Analysis
We use SHAP to better understand the machine learning models and identify which features have the greatest influence on their predictions.

It is applied to the usage and win-rate forecasting models, as well as additional models that focus on Pokémon attributes and competitive context.

This helps us investigate whether factors such as Pokémon base stats, types, previous usage, win rates, and teammate information influence the predictions.

SHAP explains how the model makes its predictions, but it does not prove that a particular feature causes a Pokémon to perform better.

### Match-Win Prediction
We also developed a model to predict individual battle outcomes using information available before a battle begins.

The model considers player rating differences and the Pokémon on each player's team. Its results are compared against a simpler baseline that predicts the winner based on which player has the higher rating.

### Team Composition Analysis
Another part of the project looks at Pokémon combinations and how often certain Pokémon appear together on teams.

We use co-occurrence analysis and a network graph to explore these relationships. The analysis also compares team patterns from earlier and later periods to identify possible changes in competitive team styles.

### Coach View
The pipeline includes a coach view that allows users to select a competitive format and rating group.

It provides:

- A list of the most-used Pokémon.
- Frequently occurring Pokémon pairs.
- Pokémon that have performed well against the six most-used Pokémon.
- Win rates with their number of games and 95% confidence ranges.

This gives the coach additional information when deciding which Pokémon to prepare for.

## 6. Technologies Used
Technology	                How We Used It
Python	                    Used to build the project and process the Pokémon battle data.
Google Colab	            Used to run our notebooks and access files stored in Google Drive.
Pandas and NumPy	        Used to clean the data and carry out calculations.
DuckDB and SQL	            Used to store, query, and analyse the battle data.
Parquet	                    Used to save the processed data in a more efficient format.
LightGBM	                Used to build models that predict Pokémon usage and performance.
Scikit-learn	            Used for preparing data, training models, and checking their performance.
SHAP	                    Used to see which factors influenced the models' predictions.
Matplotlib and Seaborn	    Used to create graphs and display the results.
NetworkX	                Used to look at which Pokémon commonly appear together on teams.
IPywidgets	                Used to add dropdowns, filters, and other interactive features to the dashboard.
Pytest	                    Used to test parts of the data processing pipeline.

## 7. How to Run the Project
The main pipeline is designed to run using Google Colab.

1. Open `pokemon_vgc_pipeline_updated_cleanvrs.ipynb` or `COMP3610_Group_Dashboard.ipynb` in Google Colab.
2. Connect your Google Drive when prompted.
3. Make sure the required Pokémon battle data ZIP archive is available in Google Drive.
4. Run the notebook cells from top to bottom.
5. For an initial test, keep `SAMPLE = 0.10` to process a sample of the battles.
6. Once the pipeline has been tested, change `SAMPLE = 1.0` to process the full dataset.
7. Review the generated data, statistics, visualizations, and machine learning results.

The pipeline saves processed data and analytical outputs in a `pokemon_pipeline` directory in Google Drive. These include the DuckDB database, weekly analytical data, forecast results, and SHAP outputs.

The final dashboard is included in `COMP3610_Group_Dashboard.ipynb`. Run the notebook in order so that the required data and database tables are available before using the dashboard.

## 8. Limitations and Data Privacy
There are some limitations to consider when interpreting our results:

- Pokémon Showdown replays are saved by players voluntarily, so they may not represent every competitive battle.
- Some battle records may contain missing ratings or incomplete information.
- Many battles end in forfeits, so the pipeline applies filtering rules when deciding which battles are suitable for analysis.
- There are gaps in the available dates, which can affect predictions for future weeks.
- Pokémon win rates can be affected by teammates and player decisions, not just the individual Pokémon.
- Predictions are based on historical data and cannot guarantee future competitive performance.
- The team threat dashboard uses base typing and observed moves. It does not account for every battle mechanic.
- SHAP helps explain model predictions, but it does not prove cause and effect.

We also take data privacy into consideration. Player names are replaced with salted hashes in the cleaned Silver data. However, raw ZIP archives and Bronze-layer files may still contain player names.

For this reason, raw data archives, Bronze files, and the private `salt.txt` file should not be uploaded to a public repository.

## 9. Project Documentation
The repository includes the original and updated pipeline notebooks, dashboard notebooks, and supporting project documentation.

These files show how our group developed the project, improved the data-processing workflow, and added further analysis and dashboard features.

Together, they provide an overview of the work completed, from the initial data-processing steps to the final dashboard and team threat analysis.