# Machine Learning with Python

Solutions to the practice material of the *Machine Learning with Python* course taught at the **Centro Nacional de Alta Tecnología (CENAT)**, Costa Rica. The notebooks go from loading a dataset to building and evaluating a complete machine learning pipeline.

> The notebooks are written in Spanish, the language of the course.

## Contents

| # | Notebook | Topics | Dataset |
|---|---|---|---|
| 1 | [Data loading](notebooks/01_data_loading.ipynb) | Loading and displaying a CSV file, describing its variables | Disease symptoms and patient profile |
| 2 | [Regression and classification](notebooks/02_regression_and_classification.ipynb) | Linear regression, multinomial and polynomial logistic regression, confusion matrices | Obesity |
| 3 | [Clustering and dimensionality reduction](notebooks/03_clustering_and_dimensionality_reduction.ipynb) | K-means, agglomerative clustering, PCA, NMF, Rand index | Obesity |
| 4 | [Convolutional neural network](notebooks/04_cnn_fashion_mnist.ipynb) | CNN with TensorFlow/Keras, learning curves, saving and loading weights | Fashion-MNIST |
| 5 | [Machine learning pipeline](notebooks/05_machine_learning_pipeline.ipynb) | Exploratory analysis, missing values, scaling, outliers, feature selection, cross-validation | Pima Indians Diabetes |

## Selected results

| Practice | Model | Result |
|---|---|---|
| 2 | Linear regression for weight, using age and height | $R^2 = 0.26$ |
| 2 | Linear regression for weight, using 13 variables | $R^2 = 0.58$ |
| 2 | Obesity level from eating habits (multinomial logistic regression) | Accuracy: 0.46 |
| 2 | Obesity level from physical condition (polynomial logistic regression) | Accuracy: 0.42 |
| 3 | K-means with 7 clusters | Adjusted Rand index: 0.31 |
| 3 | Agglomerative clustering after PCA / NMF | Adjusted Rand index: 0.29 / 0.36 |
| 4 | CNN on Fashion-MNIST, 15 epochs | Validation accuracy: 0.91 |
| 5 | Polynomial logistic regression on the one-hot encoded dataset | Test $F_1$: 0.87 |

The metrics of Practice 2 are computed on the same data used to fit the models.

## Repository structure

```
.
├── data/
│   ├── diabetes.csv
│   ├── disease_symptoms_patient_profile.csv
│   ├── obesity.csv
│   └── obesity_description.txt
├── notebooks/
│   ├── 01_data_loading.ipynb
│   ├── 02_regression_and_classification.ipynb
│   ├── 03_clustering_and_dimensionality_reduction.ipynb
│   ├── 04_cnn_fashion_mnist.ipynb
│   └── 05_machine_learning_pipeline.ipynb
└── README.md
```

## Running the notebooks

The notebooks were written for Google Colab, so they read the data from `/content/`. You can:

- **Use Colab:** open a notebook and upload the file it needs from [`data/`](data) to the session. Notebook 1 expects the original file name, `Disease_symptom_and_patient_profile_dataset.csv`.
- **Run them locally:** change the file paths to `../data/<file>.csv` and skip the cells that use `google.colab`.

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow jupyter
```

Fashion-MNIST is downloaded automatically by Keras. `diabetes.csv` is the [Pima Indians Diabetes Database](https://www.kaggle.com/uciml/pima-indians-diabetes-database) from Kaggle, with a title line added above the header. Notebook 5 reads it from Google Drive (`/content/drive/MyDrive/`).

## Credits

The course lesson included in notebook 5 was written by Jorge Castro and Fabricio Quirós Corella. The solutions are by Dylan Navarro Badilla.
