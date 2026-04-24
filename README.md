# Experiment 17: Data Visualization Using Matplotlib and Seaborn

**Name:** Arhan Nair  
**PRN:** 25070123169  


---

## 1. Theory

### Importance of Data Visualization
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data. In the Python ecosystem, **Matplotlib** and **Seaborn** are the two most widely used libraries for this purpose.

### Libraries Used
* **Matplotlib**: A low-level library that provides a high degree of control over every element of a figure, such as line styles, font properties, and axes.
* **Seaborn**: A high-level interface built on top of Matplotlib that provides a more aesthetically pleasing default style and specialized plot types for statistical analysis.

---

## 2. Implementation Overview

### Plot Types and Applications
The experiment demonstrates the creation and customization of several fundamental plot types:

* **Line Plot**: Used for showing trends over time or continuous intervals. It was used to visualize the relationship between "Study Hours" and "Marks".
* **Scatter Plot**: Essential for observing the correlation between two numeric variables. This was implemented to identify the distribution and potential relationship between study time and performance.
* **Bar Chart**: Best suited for comparing categorical data. The experiment utilized bar charts to compare "Marks" across different "Students".
* **Histogram**: Used to visualize the distribution of a single numeric variable by dividing the data into "bins". This was used to show the frequency distribution of student marks.
* **Box Plot (Whisker Plot)**: A standardized way of displaying the distribution of data based on a five-number summary (minimum, first quartile, median, third quartile, and maximum). It was used to identify the spread of student marks.
* **Pie Chart**: Used to represent the proportional distribution of categories within a whole.

### Customization Techniques
The notebook explores various ways to enhance plot readability:
* Adding **Labels** and **Titles** using `plt.xlabel()`, `plt.ylabel()`, and `plt.title()`.
* Incorporating **Legends** to distinguish between multiple data series.
* Enabling **Grids** for better alignment and value estimation.
* Adjusting **Colors**, **Markers**, and **Line Styles** (e.g., `color='red'`, `marker='o'`, `linestyle='--'`).

---

## 3. Conclusion

This experiment demonstrates that data visualization is a powerful tool for storytelling and insight generation. Choosing the correct type of plot depends on the nature of the data (categorical vs. numerical) and the specific question being asked of the dataset.

**Key Takeaways:**
* **Pattern Recognition**: Plots like scatter and line graphs allow for the immediate identification of positive or negative correlations between variables.
* **Distribution Insight**: Histograms and box plots are superior for understanding data variance and identifying skewness.
* **Comparative Clarity**: Bar charts and pie charts effectively communicate differences between distinct groups or categories.
* **Library Synergy**: Combining the precise control of Matplotlib with the statistical sophistication of Seaborn allows for the creation of publication-quality visuals.

---
