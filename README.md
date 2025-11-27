# Credit Card Fraud Detection

This project demonstrates a hybrid approach to credit card fraud detection using **Self-Organizing Maps (SOM)** for unsupervised outlier detection and an **Artificial Neural Network (ANN)** for supervised fraud probability prediction.

## Dataset

The dataset used in this project is the Credit Card Fraud Detection dataset from Kaggle.
You can download it here: [https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

**Note:** The dataset file `Credit_Card_New.csv` is not included in this repository due to its large size. Please download it from the link above and place it in the root directory of the project.

## Methodology

1.  **Unsupervised Learning (SOM):** We use a Self-Organizing Map (SOM) to identify outliers in the dataset, which are potential fraud cases. The SOM maps high-dimensional data onto a 2D grid, clustering similar customers together. Outliers (frauds) typically map to nodes with large mean inter-neuron distances.
2.  **Supervised Learning (ANN):** We label the identified outliers as frauds and train an Artificial Neural Network (ANN) to predict the probability of fraud for all customers. This allows us to rank customers by risk.

## Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/atharva-khachane/credit-card-fraud-detection.git
    cd credit-card-fraud-detection
    ```

2.  Create a virtual environment (optional but recommended):
    ```bash
    python -m venv venv
    # Windows
    .\venv\Scripts\activate
    # macOS/Linux
    source venv/bin/activate
    ```

3.  Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  Ensure you have downloaded the dataset and placed `Credit_Card_New.csv` in the project root.
2.  Run the Jupyter Notebook:
    ```bash
    jupyter notebook "Credit Card Fraud Detection.ipynb"
    ```
3.  Execute the cells in the notebook to train the models and see the results.

## Results

The project identifies potential fraud cases and outputs the top customers with the highest fraud probability.
