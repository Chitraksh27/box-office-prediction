# Box Office Revenue Prediction Project

This project uses machine learning to predict a movie's domestic box office revenue. By analyzing various features like budget, distributor, MPAA rating, and genre, the project developes a predictive model to estimate a movie's financial performance.

## Project Overview

The goal of this project is to build a regression model that can predict a movie's `domestic_revenue`. The analysis involves several key steps:

- **Data Loading and Exploration**: The project begins by loading a dataset from a CSV file named `boxoffice.csv`. It then explores the data's size, types, and descriptive statistics to understand the dataset's characteristics.

- **Data Preprocessing**: The notebook performs data cleaning by handling missing values. It also transforms key numerical features using a log transformation to normalize their distributions. Categorical data, such as `distributor`, `MPAA`, and `genres`, are converted into a numerical format suitable for machine learning.

- **Feature Engineering**: The notebook uses a `CountVectorizer` to create a numerical representation of movie genres, treating each genre as a separate feature. Rare genres are removed to improve model efficiency.

- **Model Training**: An **XGBoost Regressor** model is trained on the prepared data. The data is split into training and validation sets to ensure the model's performace can be accurately evaluated on unseen data.

- **Model Evaluation**: The model's performance is evaluated using the Mean Absolute Error (MAE) on both the training and validation sets. This metric helps assess how well the model's prediction aligns with the align with the actual domestic revenue.

## Files in this Repository

- `Box_Office_Revenue_Prediction_Project.ipynb`: The Jupyter Notebook containing all the code for the project.

- `boxoffice.csv`: The dataset used for training and evaluating the model.

## Setup Instructions

To run this notebook, you will need to have Python and the following libraries installed:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `xgboost`
- `IPython.display` (for Google Colab file upload)

**You can install these dependencies using `pip`:**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost ipython
```

## How to Use

1. Clone this repository to your local machine.

2. Open the `Box_Office_Revenue_Prediction_Project.ipynb` file in a Jupyter environment (such as Jupyter Notebook, JupyterLab, or Google Colab).

3. Run the cells in the notebook sequentially.

4. The notebook will guide you through the data loading, preprocessing, and model training steps.

5. The final cells will output the model's performance on the training and validation data.