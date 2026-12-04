# Social Media Impact Prediction

## Project Overview

This project uses machine learning to investigate and predict the impact of social media usage on students.

The project uses a dataset containing information about students' social media habits, sleep patterns, mental health, stress levels and academic performance.

The objective is to predict the overall impact of social media usage using three categories:
- Beneficial
- Neutral
- Negative

## Dataset

The project uses the **Impact of Social Media on Life** dataset by Harish Yadav, obtained from Kaggle.

The dataset contains 4,500 records and 16 columns.

Dataset source: https://www.kaggle.com/datasets/harishyadav0506/impact-of-social-media-on-life

## Machine Learning Models

Two classification algorithms were developed:
- Logistic Regression
- Random Forest

The models were evaluated using accuracy, precision, recall, F1-score, confusion matrices and stratified 5-fold cross-validation.

## Project Files

| File | Description |
|---|---|
| `Social_Media_Impact_Analysis.ipynb` | Google Colab notebook containing the Python code, analysis and machine learning models. |
| `Social_media_impact_on_life.csv` | Dataset used in the project. |
| `README.md` | Project overview and instructions. |

## How to Run the Project

1. Open the Google Colab website: https://colab.research.google.com/
2. Select **File → Upload notebook**.
3. Upload `Social_Media_Impact_Analysis.ipynb` from this repository.
4. In the notebook, locate the dataset loading section.
5. Upload `Social_media_impact_on_life.csv` when prompted, if the notebook uses a file upload cell.
6. Run the notebook cells in order, starting from the top.
7. The notebook will perform data exploration, preprocessing, model training, evaluation and cross-validation.

## Requirements

The notebook uses Python and the following libraries:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

These libraries can be installed in Google Colab if they are not already available.

## Author

Machine Learning Coursework Project
