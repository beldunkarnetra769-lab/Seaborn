Data Visualization Using Seaborn

Project Overview

This notebook demonstrates data visualization using Python's Seaborn library. It uses the built-in Iris dataset to explore data and create different types of statistical charts. The visualizations help understand distributions, compare categories, identify possible outliers, and examine relationships between numerical features.

Dataset
Dataset: Iris

The Iris dataset contains measurements of iris flowers from three species. The notebook uses the following columns:
Column	Description
sepal_length	Length of the sepal
sepal_width	Width of the sepal
petal_length	Length of the petal
petal_width	Width of the petal
species	Species of the iris flower

The dataset is loaded directly from Seaborn using sns.load_dataset("iris").
Libraries Used
- Seaborn: Creates statistical data visualizations.
- Matplotlib: Displays and customizes charts.
- Pandas: Works with tabular data.
- NumPy: Supports numerical operations.
  
Notebook Contents

1. Data Loading and Exploration
- Import the required libraries.
- Install Seaborn and Matplotlib if they are not already installed.
- View the available built-in Seaborn datasets.
- Load the Iris dataset.
- Display the dataset and its first few rows.
- Find the unique values in the species column.
- Count the number of records for each species.
  
2. Line Plot
A Line Plot displays the relationship between two variables using connected points. The notebook uses it to compare sepal length and sepal width, including a view separated by species.

3. Scatter Plot
A Scatter Plot displays the relationship between two numerical variables. Each point represents one observation.

The notebook creates plots for:
- Sepal length versus sepal width.
- Petal length versus petal width.
The hue parameter separates the points by species.

4. Bar Plot
A Bar Plot compares a numerical value across categories. The notebook uses it to compare sepal length across the three iris species.

5. Count Plot
A Count Plot displays the number of observations in each category. It is used to show the number of records belonging to each species.

6. Box Plot
A Box Plot, also called a box-and-whisker plot, summarizes the distribution of numerical data. It helps identify the median, quartiles, spread, and possible outliers.

The notebook creates box plots for sepal width, sepal length, petal length, and petal width. It also compares sepal width, petal width, and petal length across species.

7. Violin Plot
A Violin Plot combines information from a box plot and a density plot. It shows how numerical values are distributed and where observations are concentrated.

The notebook compares sepal width across species.

8. Strip Plot
A Strip Plot displays individual data points for different categories. The notebook uses it to show petal width for each species.

9. Histogram
A Histogram displays the frequency distribution of numerical data by grouping values into intervals (bins). The notebook uses it to examine petal width.

A second histogram separates the data by species and uses kde=True to add a Kernel Density Estimation (KDE) curve. The KDE curve provides a smooth representation of the distribution.

10. Distribution Plot
The notebook demonstrates distplot() to visualize the distribution of petal width using a histogram and, optionally, a KDE curve.

Note: sns.distplot() is deprecated in newer Seaborn versions. Use sns.histplot() or sns.kdeplot() for new work.

11. Pair Plot
A Pair Plot creates multiple plots to show relationships between numerical columns in a dataset. The notebook uses hue='species' to distinguish the three species.

12. Categorical Plot
The catplot() function creates plots for comparing data across categories. The notebook demonstrates it with violin, swarm, and default categorical plot types.

13. Correlation and Heatmap
The notebook calculates the correlation between numerical columns using df.corr(numeric_only=True).

A Heatmap displays the correlation values using colours. The annot=True parameter displays the values inside the heatmap cells

How to Run the Notebook
1. Install Python and Jupyter Notebook, or use an environment such as JupyterLab or Google Colab.
2. Open seaborn.ipynb.
3. Install the required libraries if needed:
