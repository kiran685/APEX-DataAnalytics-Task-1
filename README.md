Gaming and Academic Performance Analysis
Introduction
This notebook performs an exploratory data analysis (EDA) on a dataset investigating the relationship between gaming habits and academic performance among students. The primary goal is to understand how various factors, including gaming hours, study hours, sleep, social activity, and addiction scores, correlate with student grades.

Dataset
The dataset used in this analysis is Gaming_Academic_Performance.csv, which includes the following columns:

Column Name	Description
student_id	Unique identifier for each student.
age	Age of the student in years.
gender	Gender of the student (Male/Female/Other).
gaming_hours	Average daily hours spent on gaming.
study_hours	Average daily hours spent on studying.
sleep_hours	Average daily hours of sleep.
attendance	Student's attendance percentage.
gaming_genre	Preferred gaming genre (e.g., FPS, RPG, Casual).
social_activity	Level of social activity (on a scale, presumably 0-5).
device_usage	Daily hours of device usage (e.g., phone, computer, tablet).
reaction_time_ms	Student's reaction time in milliseconds.
addiction_score	Score indicating gaming addiction level.
stress_level	Student's self-reported stress level (e.g., Low, Medium, High).
grades	Student's academic grades.
Analysis Steps
The notebook follows these main steps:

Data Loading and Initial Inspection: The Gaming_Academic_Performance.csv dataset is loaded into a pandas DataFrame. Basic information about the dataset, such as data types and descriptive statistics, is displayed.
Data Quality Assessment and Cleaning:
Duplicate rows are checked and removed.
Negative addiction_score values are identified and capped at 0.
grades values greater than 100 are identified and capped at 100.
Categorical columns (gender, gaming_genre, stress_level) are checked for consistency.
Visualization of Key Distributions: Histograms are generated for grades and addiction_score to visualize their distributions after the cleaning process, confirming the changes made.
