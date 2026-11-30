# Machine Learning-Based Classification of Colour Accessibility in Scientific Figures Using Image-Derived Features

## Project Overview

This research explores the use of machine learning to classify the colour accessibility of scientific figures. It aims to identify figures that may present colour-accessibility problems using numerical features extracted from images.

The study compares three machine learning models and uses article-level validation to reduce data leakage between training and testing.

## Research Objectives

- Develop a machine learning approach for classifying colour accessibility in scientific figures.
- Evaluate and compare different classification models.
- Use image-derived features to identify potentially problematic colour combinations.
- Apply article-level data splitting to reduce data leakage.
- Examine the importance of individual features in model predictions.

## Dataset Description

The dataset contains:

- **4,483** scientific figure records
- **3,576** unique scientific articles
- **3,847** figures labelled as "Definitely okay" (Class 0)
- **636** figures labelled as "Definitely problematic" (Class 1)

## Image-Derived Features

The study uses five numerical features:

1. Maximum colour ratio
2. Number of high-ratio colour pairs
3. Proportion of high-ratio pixels
4. Mean colour difference
5. Euclidean distance metric

## Machine Learning Models

Three classification models are evaluated:

- Logistic Regression
- Decision Tree
- Random Forest

## Evaluation Methodology

To reduce data leakage, figures from the same scientific article are kept within the same data split.

The evaluation includes:

- Repeated article-level grouped cross-validation using StratifiedGroupKFold.
- Five folds repeated three times, resulting in 15 evaluation folds.
- A separate article-level holdout evaluation.
- 3,601 training images and 882 testing images in the holdout split, with no articles shared between the two sets.
- Feature-importance analysis using Random Forest impurity-based importance and permutation importance.
- Permutation importance evaluated using balanced accuracy with 20 repeats.

## Repository Contents

| File | Description |
|---|---|
| `Color_Accessibility_Research.ipynb` | Jupyter Notebook containing the research implementation |
| `README.md` | Project description and documentation |

## How to Run

1. Open the notebook `Color_Accessibility_Research.ipynb`.
2. Open it using Google Colab or a compatible Jupyter Notebook environment.
3. Make sure the dataset and any required input files are available in the locations expected by the notebook.
4. Run the notebook cells in order.

## Research Focus

This project focuses on interpretable machine learning, colour accessibility, scientific figure analysis, and reliable model evaluation using article-level data splitting.

## Author

**Noushin Jahan Nabila**  
Department of Computer Science and Engineering  
State University of Bangladesh
