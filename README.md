# Data Cleaning Agent (OpenEnv)

## 🧠 Project Overview
This project simulates a real-world data cleaning task where an AI agent cleans messy datasets step by step.

The agent interacts with the environment using:
- reset()
- step(action)

---

## 🎯 Objective
Clean datasets by:
- Handling missing values
- Removing duplicates
- Improving data quality

---

## 🧩 Tasks

### Easy
- Small dataset
- Few missing values

### Medium
- Missing values + text data

### Hard
- Missing values + duplicates + mixed data

---

## 🎮 Actions

- fill_mean → Fill missing values using mean
- fill_median → Fill missing values using median
- drop_missing → Remove rows with missing values
- remove_duplicates → Remove duplicate rows
- done → Finish cleaning

---

## 👀 Observation

Agent receives:
- Data preview
- Missing values count
- Duplicate count
- Difficulty level

---

## 🎁 Reward Function

- Rewards reduction in missing values
- Rewards removal of duplicates
- Provides gradual feedback (not just final score)

---

## ⚙️ How to Run

```bash
python inference.py
