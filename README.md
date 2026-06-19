# Fit App Case Study 🏃‍♂️📊

A NumPy-based exploratory data analysis (EDA) on 200 days of synthetic fitness-tracker data — exploring how activity level, mood, and sleep relate to daily step count.

## 📁 Dataset

Synthetic fitness app data (200 rows) with the following fields:

| Column | Description |
|---|---|
| `date` | Date of the log entry |
| `step_count` | Steps walked that day |
| `mood` | Logged mood (encoded → mapped to Happy / Neutral / Sad) |
| `calories_burned` | Calories burned that day |
| `hours_of_sleep` | Hours slept the previous night |
| `bool_of_active` | Whether the day was flagged Active / Inactive |
| `weight_kg` | Recorded weight (kg) |

## 🎯 Objective

Practice end-to-end EDA using **pure NumPy** (no pandas) — data loading, type conversion, categorical decoding, and statistical analysis using boolean indexing.

## 🔧 What I Did

1. **Data Preprocessing**
   - Loaded raw text data with `np.loadtxt`, handled mixed types by reading as strings first
   - Converted numeric columns (`step_count`, `calories_burned`, `hours_of_sleep`, `weight_kg`) to integers
   - Decoded categorical codes into readable labels (`mood`: 100/200/300 → Sad/Neutral/Happy, `bool_of_active`: 0/500 → Inactive/Active)

2. **Exploratory Data Analysis**
   - Found the day with the highest and lowest step count, and the calorie difference between them
   - Calculated mood frequency distribution across the 200 days
   - Compared average step count across mood categories
   - Compared average step count between Active vs Inactive days
   - Checked whether high/low step count days skew toward a particular mood
   - Compared average sleep hours on Happy vs Sad days

## 💡 Key Insights

- **Activity status, not mood, drives step count.** Days flagged "Active" averaged **6,846 steps** vs just **3,829 steps** on "Inactive" days — a ~79% difference.
- **Mood showed almost no relationship with step count.** Happy (4,364), Neutral (4,473), and Sad (4,467) days had nearly identical average steps — busy or sedentary days didn't clearly predict mood in this dataset.
- **Sleep also didn't differentiate mood much** — average sleep on Happy days (5.94 hrs) and Sad days (5.95 hrs) was nearly the same.
- Highest single-day step count was **10,061**; lowest was just **25** steps.

## 🛠️ Tools Used

- Python
- NumPy (array manipulation, boolean indexing, `np.unique`, type casting)

## 📂 Files

- `fit_app_case_study.ipynb` — full analysis notebook
- `fitness_200_rows_synthetic.txt` — synthetic dataset (200 rows)

## 🚀 How to Run

```bash
git clone https://github.com/<your-username>/fit-app-case-study.git
cd fit-app-case-study
pip install numpy jupyter
jupyter notebook fit_app_case_study.ipynb
```

## 📌 Note

This is a learning project built on a synthetic dataset to practice NumPy-based data analysis — not based on real user data.
