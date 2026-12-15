Student Engagement Data Pipeline

Project Description
This project uses python and pandas to load, clean, and analyze student engagement logs from tutoring patform.

Dataset
The dataset is stored in datasets/student_engagement.csv

It contais 40 student records with these columns
student_id
session_date
subject
duration_minutes
quiz_score
attendance_status

Data Cleaning
The script:
Loads the CSV using pandasConverts session dates into datetime format.
Standardizes attendance attendance_status.
Handles missing quiz scores and duration values.

Summary Statistics
The script calculates mean, minimum, and maximum values of quiz scores and session duration.

How to run
Install pandas:
pip install pandas

Run the script:
python main.py
