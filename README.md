# Mood AI

Predicting daily mood from personal activity and habit data using machine learning.

For the full writeup with methodology, analysis, and results, see **[Mood AI.pdf](Mood%20AI.pdf)**.

## Overview

This project explores whether daily activities and habits can predict mood. Using self-tracked journal data (sleep, exercise, productivity, phone usage, etc.), it trains both linear regression and CNN models to predict mood scores.

## Results

| Model | MSE | R² |
|---|---|---|
| Linear Regression | 1.37 | 0.64 |
| CNN (best variant) | 1.30 | 0.66 |

Both approaches achieve an RMSE of ~1.2-1.3 on a mood scale, with R² around 0.65, indicating that mood can be roughly predicted from daily activities.

## Repository Structure

```
├── Mood AI.pdf          # Full project writeup
├── Mood AI.ipynb        # Main analysis notebook (data processing, models, visualizations)
├── Journals/            # Daily activity tracking data (Excel spreadsheets)
├── Final522.pdf         # Accompanying research paper
└── .gitignore
```

## Features Used

- **Time-based**: Sleep (hrs), Phone Usage (hrs), Productivity (hrs), Exercise (hrs)
- **Habit-based**: Solitude, Exercise, Leetcode, Journal, Productivity, Media, Duolingo
- **Lag features**: Previous 1-2 days' mood scores

## Methods

1. **Data Preprocessing** - Consolidates and normalizes inconsistent habit labels across 10 seasonal journal spreadsheets
2. **Linear Regression** - Baseline model with default, no-intercept, and normalized variants
3. **1D CNN** - Three architecture variants using Conv1D layers with varying depth and filter sizes

## Requirements

- Python 3
- pandas, numpy, scikit-learn, matplotlib
- TensorFlow / Keras
