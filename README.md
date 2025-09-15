# TITLE : Titanic Dataset Analysis

## Description
This project analyzes the Titanic dataset to understand passenger survival patterns.
The dataset includes information like age, gender, ticket class, and whether the passenger survived.
I use Seaborn and Matplotlib to create visualizations and gain insights.

## Dataset
- Name of the dataset: Titanic: Machine Learning from Disaster
- Source: [Kaggle](https://www.kaggle.com)
- File format: CSV
- All screenshots of plots are in the `images/` folder.

## Visualizations

### 1. Age Distribution by Class
![violinplot of Age Distribution by Class](images/Age Distribution by Class.png)


**Insight:** 1st class passengers are older; 3rd class mostly young.
3rd class has many children, 1st class has higher median age.

### 2. Age Distribution by Gender
![kdeplot of Age Distribution by Gender](images/Age Distribution by Gender.png)


**Insight:** Males dominate most age groups; females slightly more among children.
Age range for males is broader than females.

### 3. Age Distribution (Overall)
![histplot of Age Distribution (Overall)](images/Age Distribution.png)


**Insight:** Most passengers are aged 20–40 years.
Very few children or elderly; distribution slightly right-skewed.

### 4.Age vs Fare (Colored by Class)
![scatterplot of Age vs Fare (Colored by Class)](images/Age vs Fare (Colored by Class).png)


**Insight:** 1st class paid higher fares; 3rd class fares mostly low.
Fare slightly increases with age for higher classes.

### 5.Age vs Passenger Class 
![Swarm Plot of Age vs Passenger Class](images/Age vs Passenger Class (Swarm Plot).png)


**Insight:** 1st class passengers mostly older; 3rd class younger.
Age-class segmentation is clear; outliers visible in 1st class.

### 6. Average Fare by Passenger Class
![barplot of Average Fare by Passenger Class](images/Average Fare by Passenger Class.png)


**Insight:** 1st class fare is highest, 2nd moderate, 3rd lowest.
Shows clear socio-economic ticket price hierarchy.

### 7. Correlation Heatmap
![heatmap of Correlation Heatmap](images/Correlation Heatmap.png)


**Insight:** Age has weak correlation with Fare and Class.
SibSp and Parch moderately correlated; Fare and Pclass negatively correlated.

### 8.Fare Distribution by Class 
![stripplot of Fare Distribution by Class ](images/Fare Distribution by Class (Strip Plot).png)


**Insight:**1st class fares spread widely; 3rd class mostly low.
Some 3rd class passengers paid unusually high fares.

### 9. Fare Distribution by Class 
![boxplot of Fare Distribution by Class (Histogram/Box Plot)](images/Fare Distribution by Class.png)


**Insight:**Median fare rises with class: 1st > 2nd > 3rd.
1st class has extreme high-fare outliers; 3rd class mostly below 20 units.

### 10.Gender Distribution
![countplot of Gender Distribution](images/Gender Distribution.png)


**Insight:** More male passengers than female; ratio ~2:1.
Shows male dominance in Titanic demographics.

### 11. Pairwise Relationships (Pair Plot)
![pairplot of Pairwise Relationships](images/Pairwise Relationships.png)


**Insight:** Fare vs Class and Age vs Fare show class clustering.
SibSp and Parch concentrated at low numbers; hints for survival features.



## How to Run
Instructions to run your notebook/script:
1. Open the notebook in Jupyter Notebook / VS Code.
2. Run all cells to see the visualizations.
