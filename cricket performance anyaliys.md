# IPL Player Performance Analysis

How do scoring speed and time at the crease relate to a player's total runs? This project explores batting performance across 605 Indian Premier League (IPL) player records using Python, visualizations, and two regression models.

**[Open the main notebook](./Internship2.ipynb)** · [Browse the cleaned dataset](./cleaned_ipl_player_performance.csv)

## Reading the batting statistics

In this dataset, V Kohli scored **6,634 runs** from 5,266 balls, while DA Warner scored **5,883 runs** from 4,313 balls. Kohli scored more runs overall, but Warner scored faster at **136.40 runs per 100 balls** compared with Kohli's **125.98**.

The main notebook plots batting average against strike rate and labels the ten leading run scorers. This makes it easier to compare players who reached similar totals at different scoring rates.

## Models and results

Both models use balls faced, boundaries, batting strike rate, and matches played. The table summarizes the saved test results in [Internship2.ipynb](./Internship2.ipynb).

| Model | Question | Saved result |
| --- | --- | --- |
| Linear regression | How many total runs did the player score? | Mean squared error of 1,307.81 runs² and R² of 1.00 after rounding |
| Logistic regression | Did the player score more than 500 total runs? | 121 of 121 test records classified correctly, including 28 above the threshold |

**Why are the scores so high?** Strike rate already contains information about the target. Multiplying strike rate by balls faced and dividing by 100 approximately recovers total runs. For example, Warner's figures give `136.40 × 4,313 ÷ 100 ≈ 5,883`.

This target leakage limits what the scores tell us. The models reconstruct historical totals. Testing future performance would require statistics available before a match or season and a separate, later evaluation period.

## Run locally

Install Python 3 and Git, then run the following commands from a terminal.

```bash
git clone https://github.com/PallaviGawai31/PlayersPerformanceAnalysis.git
cd PlayersPerformanceAnalysis
python -m pip install jupyterlab pandas numpy matplotlib seaborn scikit-learn
python -m jupyterlab
```

Open **Internship2.ipynb** in JupyterLab and select **Run → Run All Cells**. Keep the CSV files beside the notebooks so the relative paths resolve. The cleaned CSV is included, so you can start directly with the analysis.

## Repository guide

| File | Contents |
| --- | --- |
| [Internship2.ipynb](./Internship2.ipynb) | Batting visualizations, regression, classification report, and confusion matrix |
| [cleaned_ipl_player_performance.csv](./cleaned_ipl_player_performance.csv) | 605 player records with 11 batting, bowling, and participation fields |
| [players.csv](./players.csv) | Source statistics including runs conceded, catches, and stumpings |
| [Untitled.ipynb](./Untitled.ipynb) | Data inspection and missing-value checks |
| [InternshipProject.ipynb](./InternshipProject.ipynb) | Earlier regression experiments using the source CSV. The saved final cell shows a `NameError` because `y_test` was undefined. |

## Author

[Pallavi Gawai](https://github.com/PallaviGawai31)
