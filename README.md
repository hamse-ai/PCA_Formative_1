# README: Principal Component Analysis (PCA) Implementation

## Project Title: Formative Assignment: Advanced Linear Algebra (PCA)

## Overview
This project implements Principal Component Analysis (PCA) from scratch using Python and NumPy to reduce the dimensionality of a dataset. PCA is a fundamental technique in data science used for feature extraction and dimensionality reduction, aiming to transform a high-dimensional dataset into a lower-dimensional one while retaining as much variance as possible. This implementation covers data standardization, covariance matrix calculation, eigendecomposition, and data projection onto principal components.

## Dataset

The dataset used is `children anemia.csv`, which is an Africanized dataset focused on factors affecting children's anemia levels. It contains both numerical and non-numerical features, and importantly, includes missing values (`NaN`), which are handled during the preprocessing stage.

**Data Characteristics:**
*   **Source:** Africanized data related to children's anemia levels.
*   **Columns:** Contains more than 10 columns, including various demographic, health, and environmental factors.
*   **Missing Values:** The dataset originally contained `NaN` values, which were addressed through mean imputation for numerical features.
*   **Non-Numeric Data:** Includes several categorical columns (e.g., 'Type of place of residence', 'Anemia level', etc.).

## Methodology
The PCA implementation follows a standard pipeline:

1.  **Data Loading and Preprocessing:**
    *   The `children anemia.csv` file is loaded into a Pandas DataFrame.
    *   Non-numerical columns are identified and excluded for PCA. Only numerical columns are selected.
    *   Missing values (`NaN`) in the selected numerical features are handled using mean imputation.
    *   The numerical data is converted to a NumPy array.

2.  **Data Standardization:**
    *   The selected numerical data is standardized (mean-centered and scaled to unit variance) using NumPy. This ensures that features with larger scales do not disproportionately influence the PCA results.

3.  **Covariance Matrix Calculation:**
    *   The covariance matrix of the standardized data is computed. This matrix describes the variance within each feature and the covariance between pairs of features, forming the basis for understanding data relationships.

4.  **Eigendecomposition:**
    *   Eigendecomposition is performed on the covariance matrix to obtain its eigenvalues and eigenvectors. Eigenvalues represent the amount of variance explained by each principal component, and eigenvectors are the principal components themselves.

5.  **Sorting Principal Components:**
    *   Eigenvalues are sorted in descending order, and the corresponding eigenvectors are reordered accordingly. This ranks the principal components by their significance in explaining the data's variance.

6.  **Data Projection:**
    *   The standardized data is projected onto the sorted eigenvectors (principal components). This transforms the data from its original feature space into a new, lower-dimensional space defined by the principal components.

7.  **Visualization:**
    *   Scatter plots are generated to visually compare the data before and after PCA, specifically focusing on the first two features/principal components. This helps illustrate the effect of dimensionality reduction.

## Results

*   **Standardized Data:** The data was successfully standardized, ensuring a mean of 0 and standard deviation of 1 for each feature, which is critical for PCA.
*   **Covariance Matrix:** A 4x4 covariance matrix was calculated, indicating the relationships among the four selected numerical features.
*   **Eigenvalues and Eigenvectors:** Four eigenvalues and their corresponding eigenvectors were computed, representing the principal components and the variance they explain.
*   **Reduced Data:** The original data was projected onto the principal components, resulting in a lower-dimensional representation (`reduced_data`) that captures the most significant variance.
*   **Visualization:** The visual comparison of the data before and after PCA demonstrates how the data is transformed and potentially compressed into a new coordinate system defined by the principal components.

## How to Run
To run this PCA implementation:

1.  **Open the Google Colab Notebook:** Access the provided Colab notebook file.
2.  **Ensure Dataset Availability:** Make sure the `children anemia.csv` file is accessible in the specified `path` within the Colab environment.
3.  **Execute Cells Sequentially:** Run each code cell in the notebook from top to bottom. The notebook is structured to guide you through each step of the PCA process.
4.  **Review Outputs:** Observe the printed outputs and visualizations for each step to understand the transformation of the data.
