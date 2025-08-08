# Titanic-Survival-Analysis
This project performs Exploratory Data Analysis (EDA) on the Titanic dataset to uncover key factors that influenced passenger survival. The analysis uses Python libraries such as Pandas, Matplotlib, and Seaborn to visualize data and test hypotheses about survival outcomes. The entire analysis was conducted in a Google Colab environment.

-----

## 💡 Key Findings & Hypotheses

  * **Gender:** Females had a significantly higher survival rate than males. This supports the "women and children first" policy hypothesis.
  * **Passenger Class:** Passengers in higher classes (Pclass 1) had a much better survival rate than those in lower classes, suggesting that wealth or social status played a role in lifeboat access.
  * **Age:** Children had a higher chance of survival, while older individuals generally had a lower chance.
  * **Family Size:** Passengers with small to medium-sized families (2-4 people) had better survival rates compared to single individuals or very large families.
  * **Fare:** A higher fare paid for a ticket correlated with a higher chance of survival.

-----

## ⚙️ Methodology

The analysis was performed using a Google Colab Notebook. The key steps included:

  * **Data Loading:** Importing the dataset using Pandas.
  * **Data Cleaning:** Handling missing values in the `Age` and `Embarked` columns.
  * **Feature Engineering:** Creating a new `FamilySize` column by combining `SibSp` and `Parch`.
  * **Exploratory Data Analysis:** Visualizing the relationship between survival and various features like `Pclass`, `Sex`, `Age`, and `Fare` using plots from Matplotlib and Seaborn.

-----

## 💻 Technologies Used

  * **Python:** The core programming language for the analysis.
  * **Pandas:** Used for data manipulation and analysis.
  * **NumPy:** Used for numerical operations.
  * **Matplotlib & Seaborn:** Used for data visualization.
  * **Google Colab:** The environment where the analysis was conducted.

-----

## 📁 Repository Structure

```
├── README.md               # Project overview and findings
├── Titanic_EDA.ipynb       # The Google Colab Notebook with all the code and analysis
├── Titanic_data.csv        # The original dataset
```

-----

## 🚀 How to Run the Analysis

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    ```
2.  **Open in Google Colab:** Upload the `Titanic_EDA.ipynb` file to your Google Drive or open it directly in Google Colab.
3.  **Run the notebook:** Follow the cells in the notebook to execute the analysis step by step. The notebook will automatically connect to a runtime environment and run the Python code.
