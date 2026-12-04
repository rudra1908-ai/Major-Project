# Cardiovascular Disease Prediction using Machine Learning

**Author:** Rudra Gaywala
**Program:** Corizo Online Internship – Major Project

## About the Project
Heart disease is one of the most serious diseases in India and in the world. This project
uses machine learning to predict whether a person has heart disease or not, based on
patient details like age, blood pressure, cholesterol, weight and lifestyle habits.

## Dataset
- 70,000 patient records and 13 columns
- Target column: `cardio` (1 = heart disease, 0 = no heart disease)
- Input columns: age, gender, height, weight, upper BP (`ap_hi`), lower BP (`ap_lo`),
  cholesterol, glucose, smoking, alcohol and physical activity

## What I Did
1. **Data Pre-processing** – checked missing values, removed repeated rows and wrong
   values, changed age from days to years and added a BMI column.
2. **Data Analysis and Visualization** – made plots to understand the data and find insights.
3. **Correlation Matrix** – checked how the columns are related to each other.
4. **Machine Learning Models** – trained 5 models and compared their accuracy:
   - Support Vector Machine (SVM)
   - K-Nearest Neighbors (KNN)
   - Decision Tree
   - Logistic Regression
   - Random Forest
5. **Final Model** – selected the model with the highest accuracy to detect heart disease.

## Results
| Model | Accuracy |
|---|---|
| Support Vector Machine (SVM) | 73.29% |
| Random Forest | 73.09% |
| Decision Tree | 72.73% |
| Logistic Regression | 72.39% |
| K-Nearest Neighbors | 71.90% |

**Final model: SVM** (highest accuracy, 73.29%)

## Key Insights
- Blood pressure, age and cholesterol are the main factors related to heart disease.
- People with higher BMI (overweight and obese) have more heart disease.
- Gender, smoking, alcohol and physical activity have very little effect in this dataset.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## How to Run
1. Install the libraries:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
2. Put the dataset file in the same folder and update the file name in the code.
3. Open the notebook in Jupyter Notebook or Google Colab and run all cells.
   (Note: the dataset uses `;` as the separator, so use `pd.read_csv("file.csv", sep=";")`.)

## Note
This project is made for learning only. It cannot replace a doctor and should not be used
to diagnose real patients.

## Author
**Rudra Gaywala** – Corizo Online Intern
