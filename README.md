# Task-3:Label Quality Audit and Clean-Up

About the Task

In this task, I worked with an annotation dataset to check whether different inspectors gave the same labels to the same images.

I used Python and Pandas to organise the data, compare the inspectors' labels, and find out how often they agreed or disagreed.

What I Did

- Loaded the "annotations.csv" file using Pandas.
- Checked how many annotations were provided by each inspector.
- Created a table to compare the labels given by Inspectors A, B, and C.
- Identified images where the inspectors agreed and disagreed.
- Calculated the agreement and disagreement percentages.

Results

- Total images with at least two annotations: 449
- Images with agreement: 308 (68.6%)
- Images with disagreement: 141 (31.4%)

What I Learned

Through this task, I learned how to compare annotations from multiple inspectors using Pandas. I also understood why checking consistency in labelled data is important, especially when preparing data for machine learning.

Note

The dataset was provided as part of an internship task and is not included in this repository.
