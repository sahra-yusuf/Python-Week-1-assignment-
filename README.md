# Python-Week-1-assignment-
Features  proof 

import numpy as np

# Student data for 10 students
hours = np.array([1, 3, 2, 5, 7, 4, 8, 6, 9, 2])
scores = np.array([40, 55, 48, 66, 80, 60, 88, 72, 93, 45])

# Question 1: Calculate statistics
print("Mean:", np.mean(scores))
print("Median:", np.median(scores))
print("Standard Deviation:", np.std(scores))
print("Minimum:", np.min(scores))
print("Maximum:", np.max(scores))

# Question 2: Print scores of students who passed
passed_scores = scores[scores >= 50]
print("Students who passed:", passed_scores)

# Question 3: Count students who passed
passed_count = np.sum(scores >= 50)
print("Number of students who passed:", passed_count)

# Question 4: Add 5 bonus marks to every score
new_scores = scores + 5
print("New scores after bonus:", new_scores)

# Question 5: Calculate correlation
correlation = np.corrcoef(hours, scores)[0, 1]
print("Correlation:", correlation)

# Explanation
print("There is a very strong positive relationship between study hours and student scores.")
Mean: 64.7
Median: 63.0
Standard Deviation: 17.395689121158725
Minimum: 40
Maximum: 93

Students who passed: [55 66 80 60 88 72 93]
Number of students who passed: 7

New scores after bonus: [45 60 53 71 85 65 93 77 98 50]

Correlation: 0.9981110610259559

There is a very strong positive relationship between study hours and student scores.