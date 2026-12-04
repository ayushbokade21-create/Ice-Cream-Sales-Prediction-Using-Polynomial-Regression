# Ice Cream Sales Prediction Using Polynomial Regression 🍦

## 📌 Project Overview

This project explores the relationship between **temperature** and **ice cream sales** using Polynomial Regression.

The analysis uses an ice cream sales dataset to visualize how sales change with temperature and to fit a polynomial regression model.

## 🎯 Objective

To study the relationship between temperature and ice cream sales and visualize the fitted polynomial regression curve.

## 📂 Dataset

The project uses `Ice_cream_selling_data.csv`.

The dataset is expected to contain these columns:

- **Temperature (°C):** The temperature value.
- **Ice Cream Sales (units):** The number of ice cream units sold.

Make sure the CSV file is available in the working folder before running the notebook.

## 🛠️ Tools and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## ⚙️ Project Workflow

1. Import the required Python libraries.
2. Load the ice cream sales dataset.
3. Create a scatter plot to visualize temperature against ice cream sales.
4. Separate the temperature values and sales values for modeling.
5. Transform the temperature data into polynomial features using **degree 19**.
6. Train a Linear Regression model using the transformed features.
7. Plot the predicted regression curve along with the original data points.
8. Calculate the model's score on the training data.

## 📊 Visualizations

The notebook includes:

- A scatter plot showing the relationship between temperature and ice cream sales.
- A plot showing the fitted polynomial regression curve against the original data.

## ▶️ How to Run

1. Download or clone this repository.
2. Keep `Ice_cream_selling_data.csv` in the same working folder as the notebook.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Run the notebook cells in order.

## 🧠 What I Practiced

- Loading and exploring a CSV dataset.
- Visualizing data with scatter plots.
- Preparing input and target variables.
- Creating polynomial features.
- Training a regression model with Scikit-learn.
- Visualizing model predictions.
- Checking the model score.

## ⚠️ Note

This notebook uses a polynomial feature degree of 19. A high-degree polynomial can fit the training data closely and may overfit. The model score shown by the notebook is calculated on the training data, so it does not by itself show how well the model performs on new data.

---

**Created by Ayush Bokade**  
*Data Science and Generative AI Learner — SparrowAI Research and Development Center, Nagpur*
