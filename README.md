# AI Lab: Student Performance Analysis, Recommendation & Assistant System

An end-to-end Python and Google Colab project built on `AI_Lab_Student_Dataset.xlsx` (`Students` worksheet, 120 student records). It combines exploratory data analysis, rule-based academic recommendations, decision tree classification, and a regex-driven student assistant.

## Project Structure & Modules

* **Module 1 — Data Loading & Feature Setup:** Loads the `Students` sheet with `pandas`, inspects records and summary statistics (`head()`, `describe()`), and defines features `X` (`Attendance_Percent`, `Assignment_Marks`, `Test_Marks`, `Study_Hours_Per_Week`) and target `y` (`Performance`: `Poor`, `Average`, `Good`, `Excellent`).
* **Module 2 — Rule-Based Expert System (`get_recommendations`):** Evaluates five `IF-ELSE` rules covering attendance, assignment marks, test marks, weekly study hours, and risk/performance tier to return a list of actionable recommendations.
* **Module 3 — Decision Tree Classification:** Splits the data with `train_test_split(test_size=0.2)` (96 train / 24 test), trains a `DecisionTreeClassifier`, evaluates test accuracy (`79.17%`, 19/24 correct), and plots both the decision tree and confusion matrix.
* **Module 4 — Regex Chatbot & Hybrid Assistant:** Normalizes input text (lowercasing and punctuation removal), matches queries against regex patterns with a default fallback reply, and routes `report <Student_ID>` commands (such as `report AI-006`) to dataset lookup + ML prediction + expert-system advice while sending all other messages to the chatbot.

## Repository Files

* Notebook (`.ipynb`) exported from Google Colab
* `AI_Lab_Student_Dataset.xlsx` — student dataset (`Students` sheet, 120 rows)
* `AI_Lab_Student_Performance_Report-v2.docx` — formatted lab report with embedded screenshots and results
* `AI_Lab_Viva_Preparation_Notes.docx` — quick-reference viva Q&A and comparison table

## How to Run in Google Colab

1. Open the `.ipynb` notebook in **Google Colab**.
2. Open the **Files** sidebar on the left and upload `AI_Lab_Student_Dataset.xlsx`.
3. Run the cells in order from **Module 1** through **Module 4** (**Runtime → Run all** or **Shift + Enter** per cell).
